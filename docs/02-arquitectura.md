# Arquitectura

Las palabras propias del módulo, como *ledger*, *envelope* y *outcome*, están en el [glosario](glosario.md).

## Vista general

`e-ovrt_alert-distribution` es un paquete de Python 3.11 con dos entradas:

- el **servicio HTTP** `eovrt-distribute serve` (FastAPI/uvicorn, extra `service`): un proceso de vida
  larga en `:8082`. Es el camino que usa la consola: lanza cada corrida con `POST /api/runs` y consulta
  `GET /api/runs/{id}` hasta que termina;
- la **línea de comandos** (CLI) `eovrt-distribute replay|live`: una corrida por proceso. Es el camino
  fuera de línea y de ejecución directa, y el respaldo operativo de la consola
  (`EOVRT_CONSOLE_DISTRIBUTION_TRANSPORT=subprocess`).

Los motivos están en [Decisiones](06-decisiones-y-limitaciones.md#un-servicio-http-propio).

La arquitectura mantiene aisladas cuatro responsabilidades: adquisición, adaptación contractual,
decisión de entrega y transporte.

```mermaid
flowchart LR
    subgraph Entradas[Fronteras de proceso]
        HTTP[API HTTP :8082<br/>POST /api/runs] --> RunManager[RunManager]
        CLI[CLI replay / live]
    end

    RunManager --> Distributor
    CLI --> Distributor

    subgraph Sources[Fuentes]
        JSONL[JsonlReplaySource]
        ZMQ[ZmqSource<br/>backfill + SUB]
    end

    JSONL --> Distributor
    ZMQ --> Distributor

    subgraph Core[Núcleo]
        Distributor[Distributor]
        Adapter[NotificationEnvelope.from_alert]
        Policy[NotificationPolicy]
        Ledger[DeliveryLedger]
        Distributor --> Adapter
        Distributor --> Ledger
        Distributor --> Policy
    end

    Adapter --> Channel[MqttChannel]
    Channel -->|dry_run| Memory[publicación simulada]
    Channel -->|live, QoS 1| Broker[broker MQTT]
    Distributor --> Records[notifications.jsonl]
    Distributor --> Dead[dead_letter.jsonl]
    Distributor --> Summary[distribution_summary.json]
```

## Componentes

### CLI

`src/eovrt_distribution/cli.py` es la frontera pública. Interpreta `replay` o `live`, valida los
argumentos, carga `DistributionConfig`, construye la fuente y conecta las dependencias del
`Distributor`. Al terminar imprime por stdout el mismo objeto que persiste como
`distribution_summary.json`.

La CLI no implementa reglas de negocio: ambos subcomandos convergen en `_build()` y usan el mismo
núcleo. El tercer subcomando, `serve`, no ejecuta corridas por sí mismo: levanta el servicio HTTP
descrito a continuación (falla con un mensaje explícito si falta el extra `service`).

### Servicio HTTP

`src/eovrt_distribution/service/` implementa el servicio de `:8082`:

- `app.py` construye la aplicación FastAPI y monta los routers;
- `routers/health.py` expone `/healthz` y `/readyz`: dicen que el servicio está levantado, no que el broker
  responda;
- `routers/config.py` expone en `GET /api/config` el directorio de corridas del servicio;
- `routers/runs.py` expone las corridas, con los pedidos de la tabla de abajo;
- `run_request.py` valida el pedido; `run_ids.py` genera el `distribution_run_id`;
- `settings.py` lee `EOVRT_DISTRIBUTION_RUNS_DIR`. No decide dónde se guarda una corrida: el servicio crea esa
  carpeta y la muestra en `GET /api/config`, pero cada corrida escribe en el `out_dir` de su pedido;
- `run_manager.py` ejecuta la corrida: compone **el mismo grafo que el CLI** (fuente, política,
  ledger, canal y `Distributor`), admite una corrida activa a la vez y transiciona por los estados
  `running` / `succeeded` / `failed` / `cancelled`.

| Pedido | Qué hace |
|---|---|
| `POST /api/runs` | lanza una corrida y responde `201` con su id; `409` si ya hay una activa, `422` si el pedido o una ruta no son válidos |
| `GET /api/runs` | lista las corridas que el servicio recuerda |
| `GET /api/runs/current` | muestra la corrida activa; `404` si no hay |
| `GET /api/runs/{id}` | da el estado y el resumen |
| `POST /api/runs/{id}/cancel` | pide detener una corrida `live` y responde `202`; una `replay` no se interrumpe, termina sola |
| `DELETE /api/runs/{id}` | la quita del registro en memoria, sin borrar archivos; `409` si está activa |

El pedido lleva `mode`, `out_dir` y la configuración, como ruta (`config_path`) o completa (`config`):
exactamente una de las dos. En `replay` es obligatorio `alerts_path`; en `live`, `endpoint`.

`mode` dice de dónde se leen las alertas: `replay`, de un archivo; `live`, del bus. Si el aviso se publica o se
simula lo decide otra clave, `channel.mode`, en la configuración: `live` o `dry_run`.

### Fuentes

Las fuentes entregan objetos `SourcedAlert` con dos datos:

- `alert`: objeto JSON de la alerta;
- `ts_publish_ms`: instante wall-clock de publicación, disponible en el bus live y ausente en
  replay/backfill.

`JsonlReplaySource` recorre líneas JSON. Ignora líneas vacías, contabiliza JSON malformado en
`skipped_malformed` y deja que la capa contractual decida si un objeto JSON representa una alerta
válida.

`ZmqSource` conecta un socket SUB al endpoint publicado por el control-plane. Puede reproducir
primero un archivo de backfill, luego consume topics `control.alert.v1.<control_run_id>` y
`run.lifecycle.v1.<control_run_id>`. También:

- descarta eventos de otras corridas;
- evita repetir por bus los `alert_id` ya vistos en backfill;
- cuenta huecos de `seq` como `bus_dropped_events`;
- termina al recibir `run_finished`, alcanzar el idle timeout o recibir `request_stop()`;
- crea y cierra el socket en el mismo hilo que lo itera.

### Adaptación contractual

`NotificationEnvelope.from_alert()` valida la entrada con `_AlertInput` y construye una
notificación independiente del formato de transporte. La adaptación:

- conserva las identidades y atributos relevantes de la alerta;
- renombra `state` como `episode_state`;
- renombra `timestamp_ms` como `media_timestamp_ms`;
- usa `ts_publish_ms` como `confirmed_wall_ms` en live;
- deriva `notification_id` mediante SHA-1 truncado de `alert_id`;
- genera un texto breve y determinista en `summary_text`.

El modelo de entrada permite campos adicionales para mantener compatibilidad aditiva con
`control.alert.v1`, pero exige los campos consumidos por la distribución.

### Política

`NotificationPolicy` mantiene en memoria el último instante notificado por la clave configurada.
Por defecto la clave es `(condition_id, source_id)` y el tiempo usado es `media_timestamp_ms`, con
fallback a wall-clock si la alerta no posee tiempo de media.

La política separa consulta y mutación:

- `is_suppressed()` comprueba la ventana;
- `mark_notified()` actualiza el estado únicamente después de una entrega exitosa.

Así, un broker caído no silencia una alerta posterior por haber “consumido” el cooldown sin
notificar.

### Ledger

`DeliveryLedger` usa `notifications.jsonl` como respaldo. La clave idempotente es
`(notification_id, channel)` y solo un registro `delivered` marca la clave como vista. Fallos,
supresiones y dead letters no bloquean una entrega futura exacta.

Al abrir un archivo existente, el ledger lo archiva íntegro como `notifications.<n>.jsonl` y abre
una generación vigente nueva; nada se borra. Las claves ya entregadas se rehidratan leyendo **todas**
las generaciones del directorio, de modo que la idempotencia es acumulativa entre reejecuciones.

### Canal MQTT

`MqttChannel` es el único canal. En `dry_run` serializa el envelope y conserva la publicación en
memoria sin I/O. En `live` crea perezosamente un cliente Paho, conecta al broker, mantiene su loop
durante la ejecución y publica en `<topic_prefix>/<severity>` con QoS 1.

El envío se considera exitoso después del PUBACK. Un timeout de publicación o un fallo de red se
devuelve como `SendResult(ok=False)` para que el `Distributor` aplique retry, y el canal resetea su
cliente para que ese retry reconecte en vez de golpear un cliente muerto. La ausencia de la
dependencia opcional `paho-mqtt` en modo live produce un `ChannelError` explícito.

### Orquestador

`Distributor.run()` es el único lugar que ordena el pipeline. Crea los artefactos, mantiene conteos
y latencias, ejecuta las decisiones por alerta y garantiza `channel.close()` mediante `finally`.
Al final escribe el summary aun cuando todas las alertas hayan sido inválidas, duplicadas o
suprimidas, siempre que no ocurra un fallo fatal de I/O o una excepción no recuperable.

## Dependencias y dirección del acoplamiento

Las capas externas dependen del núcleo, no al revés:

- el CLI conoce configuración, fuentes, política y canal;
- el servicio HTTP no duplica reglas: `RunManager` compone el mismo grafo que el CLI (fuente,
  política, ledger, canal y `Distributor`) y delega toda la lógica de distribución en el núcleo;
- el distribuidor conoce las interfaces concretas recibidas, pero no conoce al runner ni a la
  webconsole;
- los contratos no dependen de MQTT ni de ZeroMQ;
- el reporte consume artefactos; el distribuidor no importa código del reporte.

Esto permite ejecutar la lógica con `DirectSource` y `dry_run` en pruebas, sin broker ni procesos
externos.

## Agregar un canal

Hoy hay un solo canal, MQTT, y cada corrida usa uno. Sumar otro, por ejemplo un correo, toca cuatro lugares de este repositorio y uno
de la consola. La política, el registro, los reintentos y el resumen no cambian: solo usan lo que el canal expone.

1. **La clase**, en `channels/`, con [`mqtt.py`](../src/eovrt_distribution/channels/mqtt.py) de modelo. Necesita dos atributos y dos
   métodos:

   | Qué | Para qué |
   |---|---|
   | `name` | El nombre que queda en cada registro, por ejemplo `"correo"` |
   | `mode` | `"dry_run"`, si simula, o `"live"`, si envía |
   | `send(env)` | Recibe el aviso (`NotificationEnvelope`) y devuelve un `SendResult`. Si el envío falla, devuelve `ok=False` y el motivo en `error`: así el distribuidor lo registra y reintenta. Una excepción corta la corrida |
   | `close()` | Libera la conexión. Se llama siempre, también si algo falló |

2. **La configuración**, en [`config.py`](../src/eovrt_distribution/config.py). `ChannelConfig` solo tiene campos de MQTT: hace falta uno
   que diga qué canal usar, con MQTT por defecto para que las configuraciones de hoy sigan valiendo. Las credenciales van en
   variables de entorno, como las del broker.
3. **Quién la arma.** `MqttChannel` se construye en dos lugares, `_build` en `cli.py` y `start_run` en `service/run_manager.py`: los dos
   tienen que elegir según ese campo.
4. **La prueba**, como `tests/test_channel_mqtt.py`.
5. **El chequeo previo de la consola**, si las corridas se lanzan desde ahí. Antes de empezar,
   [`preflight.py`](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/webconsole/backend/src/eovrt_webconsole/preflight.py)
   le pide `channel.host` y `channel.port` a todo canal en modo `live` y prueba conectarse. Tiene que hacerlo solo con MQTT: a un
   canal de correo le rechaza la corrida.

El registro distingue los canales: que un aviso se haya entregado por MQTT no impide mandarlo por correo. Mandar cada aviso por
varios canales a la vez no está hecho. Mientras tanto, se puede correr una distribución por canal, cada una en su carpeta.

## Modelo de despliegue

Hay dos maneras de ejecutarlo:

```text
# como lo usa la plataforma: servicio HTTP de vida larga
eovrt-distribute serve                       :8082
  └── RunManager (una corrida activa a la vez)
        ├── conexión opcional al bus ZeroMQ
        ├── conexión opcional al broker MQTT
        └── escritura en el out_dir del pedido (runs/exp_<id>/distribution/)

# por línea de comandos: trabajo fuera de línea, o respaldo operativo de la consola
eovrt-distribute replay|live
  ├── conexión opcional al bus ZeroMQ
  ├── conexión opcional al broker MQTT
  └── escritura en --out-dir
```

Por línea de comandos, el proceso termina con la corrida; con `serve`, la corrida termina y el servicio
sigue. El broker es una dependencia aparte.

`infra/docker/Dockerfile` arma la imagen del servicio, con los extras `mqtt` y `service`. La construye y
la levanta [el despliegue de la plataforma completa](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/infra/platform/README.md).
Dentro del contenedor el servicio escucha en todas las interfaces (`--host 0.0.0.0`); por línea de
comandos, el valor por defecto es `127.0.0.1`.

## Estructura del paquete

```text
src/eovrt_distribution/
├── cli.py                 frontera de proceso (replay, live, serve)
├── config.py              configuración estricta
├── distributor.py         orquestación del pipeline
├── ledger.py              idempotencia persistida
├── policy.py              cooldown
├── sources.py             fuentes direct y replay
├── channels/
│   ├── base.py            SendResult y ChannelError
│   └── mqtt.py            transporte MQTT
├── contracts/
│   ├── notification.py    control.notification.v1
│   └── delivery.py        control.delivery.v1
├── service/               servicio HTTP :8082
│   ├── app.py             construcción de la app FastAPI
│   ├── run_manager.py     ciclo de vida de la corrida (una activa a la vez)
│   ├── run_request.py     validación del pedido POST /api/runs
│   ├── run_ids.py         generación de distribution_run_id
│   ├── settings.py        entorno del servicio (EOVRT_DISTRIBUTION_RUNS_DIR)
│   └── routers/
│       ├── health.py      /healthz y /readyz
│       ├── config.py      GET /api/config (directorio de corridas)
│       └── runs.py        POST /api/runs, GET /api/runs/{id}, cancel
└── transport/
    ├── envelope.py        bus.envelope.v1
    └── zmq_source.py      fuente live y backfill
```

## Siguiente lectura

- [Lógica de distribución](03-logica-de-distribucion.md)
- [Contratos y artefactos](04-contratos-y-artefactos.md)
- [Integración con la plataforma](05-integracion-con-la-plataforma.md)
