# e-ovrt-vdp-alert-distribution

**El último tramo de E-OVRT-VDP: toma cada alerta ya confirmada y la envía como aviso por MQTT, un protocolo de mensajería.**

> Es una parte de **[E-OVRT-VDP](https://github.com/simonll4/e-ovrt-vdp)**, una plataforma experimental que mira video de
> obra y avisa cuando una persona está sin casco o sin chaleco de alta visibilidad.
>
> [Qué es el proyecto](https://github.com/simonll4/e-ovrt-vdp) ·
> [Resultados finales](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/README.md) ·
> [Levantar la plataforma completa](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/infra/platform/README.md) ·
> [El informe](https://github.com/simonll4/e-ovrt-vdp/blob/main/informe/README.md)

Recibe las alertas que el plano de control ya confirmó: persona sin casco (CR-01) o persona sin chaleco (CR-02). Decide si
corresponde avisar o si sería repetir lo mismo, publica el aviso y deja registrado qué pasó con cada uno. No mira video, no
crea alertas y no recalcula su gravedad.

## Cómo funciona

Con cada alerta, en este orden:

1. **Se valida.** Una entrada que no cumple el contrato se cuenta y se saltea; las demás siguen.
2. **¿Ya se entregó?** Si figura en el registro, no se repite (`skipped_duplicate`).
3. **¿Se avisó lo mismo hace poco?** La misma condición en la misma cámara, dentro de los 30 segundos, se anota y no se envía
   (`suppressed_cooldown`). Vale aunque sea otra persona: lo que se avisa es que en esa cámara pasa eso. Si el plano de
   control lee por sujeto, se puede avisar por cada persona sumando `subject_key` a `notification_policy.key`.
4. **Se publica** y se espera el acuse del broker (`delivered`). Cada falla se anota (`failed`) y, si se agotan los intentos,
   la alerta queda como `dead_letter`.

La misma lógica se usa de tres maneras:

| Comando | Cuándo | De dónde lee |
|---|---|---|
| `eovrt-distribute replay` | fuera de línea, sobre una corrida terminada | el archivo `alerts.jsonl` del plano de control |
| `eovrt-distribute live` | en vivo | el bus de alertas del plano de control (`:5558`) |
| `eovrt-distribute serve` | como servicio HTTP en `:8082`; así lo usa la consola | lanza corridas `replay` o `live` a pedido, de a una |

La espera entre avisos, los intentos, el canal y la dirección del broker se cambian en un YAML como
[`configs/example.yaml`](configs/example.yaml). El usuario y la contraseña del broker van solo por variables de entorno
(`EOVRT_MQTT_USERNAME`, `EOVRT_MQTT_PASSWORD`).

### Dónde termina una alerta

Con MQTT, un programa publica mensajes en un canal de un servidor intermediario (el *broker*) y el servidor se los pasa a
quienes estén suscriptos. Este módulo publica cada aviso en `eovrt/alerts/<gravedad>`; con las reglas vigentes, sin casco va
a `eovrt/alerts/high` y sin chaleco, a `eovrt/alerts/medium`. El aviso es un JSON, sin fotos ni video, y dice:

| Qué dice | Campos |
|---|---|
| Qué pasó y con qué gravedad | `condition_id`, `severity` |
| En qué cámara o video, y sobre qué persona o escena | `source_id`, `subject_key` |
| En qué momento del video y, en vivo, a qué hora se publicó la alerta | `media_timestamp_ms`, `confirmed_wall_ms` |
| Un resumen corto, con los códigos del sistema: `[high] CR-01 confirmada en camara-1 (sujeto CR-01:camara-1)` quiere decir gravedad alta, persona sin casco, en la cámara 1 | `summary_text` |
| De qué corrida salió y qué evidencia la sostuvo | `control_run_id`, `media_run_id`, `alert_id`, `evidence_ref` |

`subject_key` dice de quién es la cuenta: `<regla>:<cámara>` si el plano de control mira la escena, y `<regla>:<cámara>:<persona>` si
sigue a cada persona. [El aviso completo, con cada campo](docs/04-contratos-y-artefactos.md#salida-de-canal-controlnotificationv1).

**Ahí termina.** Un celular, una sirena o una pantalla de avisos pueden suscribirse al canal, pero el proyecto no los incluye.
Para comprobar la entrega, la consola web sí se suscribe en sus pantallas de demostración y muestra el mensaje tal como llegó
al broker.

**Qué garantiza.** Un aviso cuenta como entregado recién cuando el broker acusa recibo (QoS 1 de MQTT: «al menos una vez»).
Si no responde, hay tres intentos, separados por medio segundo; si se agotan, queda registrado como no entregado. Un registro
en disco recuerda lo entregado: distribuir otra vez el mismo archivo de alertas en la misma carpeta de salida no repite los
avisos. Volver a correr el plano de control sí, salvo que se repita con el mismo `run.id`: crea alertas nuevas, con otro identificador. «Entregado» quiere decir que el broker lo recibió, no que una persona lo leyó.

## Probarlo

Hace falta Python 3.11 (el paquete no admite otra versión). No necesita cámara, GPU ni broker: la configuración de ejemplo
simula el envío (`dry_run`). Si tu equipo tiene otra versión, [`uv`](https://docs.astral.sh/uv/) la consigue: en lugar de `python3.11 -m venv .venv`,
`uv venv --python 3.11 --seed .venv`.

```bash
git clone https://github.com/simonll4/e-ovrt-vdp-alert-distribution.git e-ovrt_alert-distribution
cd e-ovrt_alert-distribution
python3.11 -m venv .venv
.venv/bin/pip install -e ".[mqtt,dev]"
```

Este ejemplo crea dos alertas, una sin casco y otra sin chaleco, y las distribuye:

```bash
mkdir -p runs/ejemplo
cat > runs/ejemplo/alerts.jsonl <<'FIN'
{"schema_version": "control.alert.v1", "event_type": "alert_event", "control_run_id": "ejemplo", "media_run_id": "ejemplo", "alert_id": "alerta-1", "pattern_id": "CR-01", "condition_id": "CR-01", "source_id": "camara-1", "subject_key": "CR-01:camara-1", "severity": "high", "timestamp_ms": 4000}
{"schema_version": "control.alert.v1", "event_type": "alert_event", "control_run_id": "ejemplo", "media_run_id": "ejemplo", "alert_id": "alerta-2", "pattern_id": "CR-02", "condition_id": "CR-02", "source_id": "camara-1", "subject_key": "CR-02:camara-1", "severity": "medium", "timestamp_ms": 7000}
FIN
.venv/bin/eovrt-distribute replay --alerts runs/ejemplo/alerts.jsonl --out-dir runs/ejemplo/salida --config configs/example.yaml
```

Imprime un resumen con `"counts": {"delivered": 2}`, y cada decisión queda en `runs/ejemplo/salida/notifications.jsonl`. Al
repetir el último comando da `"counts": {"skipped_duplicate": 2}`: el registro recuerda que ya se entregaron. No se borra
nada: el archivo anterior pasa a llamarse `notifications.1.jsonl`.

Con alertas de verdad es igual. Si [e-ovrt_control-plane](https://github.com/Pandulc/e-ovrt_control-plane#probarlo) está clonado al
lado y ya corriste su ejemplo, este comando distribuye las dos alertas que confirmó:

```bash
.venv/bin/eovrt-distribute replay --alerts ../e-ovrt_control-plane/runs/simulated_cr01_cr02_temporal/alerts.jsonl \
  --out-dir runs/desde-control --config configs/example.yaml
```

Lo mismo se puede hacer como lo hace la consola: con el servicio levantado y un pedido HTTP. En una terminal:

```bash
.venv/bin/eovrt-distribute serve
```

En otra, desde la misma carpeta:

```bash
curl -s -X POST http://127.0.0.1:8082/api/runs -H 'Content-Type: application/json' \
  -d '{"mode": "replay", "alerts_path": "runs/ejemplo/alerts.jsonl", "out_dir": "runs/ejemplo/salida-http", "config_path": "configs/example.yaml"}'
curl -s http://127.0.0.1:8082/api/runs
```

El primero responde con el identificador de la corrida (`distribution_run_id`); el segundo, con su estado y el mismo resumen.
Todos los pedidos se pueden ver y probar en `http://127.0.0.1:8082/docs`.

Las pruebas automáticas, con esa misma instalación:

```bash
.venv/bin/python -m pytest -q
```

| Para esto… | Hace falta algo más |
|---|---|
| publicar de verdad | un broker MQTT, `channel.mode: live` en la configuración y una carpeta de salida nueva: el registro no distingue un envío simulado de uno real, y sobre la carpeta de la simulación saltearía todo como ya entregado |
| correr la prueba contra un broker: `.venv/bin/python -m pytest -m integration -q` | un broker en `127.0.0.1:1883`; sin él, la prueba se saltea y dice por qué |
| recibir alertas en vivo: `eovrt-distribute live` | el plano de control corriendo, con su bus de alertas habilitado |
| ver la cadena completa, o levantar un broker | [el despliegue de la plataforma](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/infra/platform/README.md) |

## Dónde encaja

| Repositorio | Qué hace | Puerto |
|---|---|---|
| [e-ovrt-vdp](https://github.com/simonll4/e-ovrt-vdp) | La portada: qué es el proyecto, cómo funciona y qué resultados dio | — |
| [e-ovrt-vdp-media-plane](https://github.com/simonll4/e-ovrt-vdp-media-plane) | Plano de medios: recibe video o imágenes y detecta personas, cascos y chalecos | `:8080` |
| [e-ovrt_control-plane](https://github.com/Pandulc/e-ovrt_control-plane) | Plano de control: aplica las reglas y confirma la alerta cuando la falta se sostiene | `:8081` |
| **[e-ovrt-vdp-alert-distribution](https://github.com/simonll4/e-ovrt-vdp-alert-distribution)** | **Distribución: entrega cada alerta confirmada por MQTT** ← este repositorio | **`:8082`** |
| [e-ovrt-vdp-experimental-setup](https://github.com/simonll4/e-ovrt-vdp-experimental-setup) | Experimentos, resultados, consola web y despliegue de la plataforma completa | `:8090` |
| [e-ovrt_datasets](https://github.com/Pandulc/e-ovrt_datasets) | Datos: bancos de evaluación, anotaciones de referencia y los scripts que los arman | — |

## Qué hay en cada carpeta

| Carpeta | Qué tiene | Estado |
|---|---|---|
| `src/` | El paquete `eovrt_distribution`: lectura de alertas, política de avisos, registro, canal MQTT y servicio HTTP | vigente |
| `configs/` | `example.yaml`, la configuración de ejemplo: envío simulado y sin credenciales | vigente |
| `tests/` | Las pruebas automáticas | vigente |
| `infra/` | `docker/Dockerfile`, la imagen del servicio que usa el despliegue de la plataforma | vigente |
| `docs/` | La documentación técnica | vigente, salvo `docs/superpowers/`, que es archivo |
| `runs/` | Las salidas de cada corrida; git no las versiona | se genera al correr |

## Documentación

| Si querés… | Andá a |
|---|---|
| recorrer todo en orden | [`docs/README.md`](docs/README.md) |
| ver qué lleva cada mensaje y cada archivo | [Contratos y artefactos](docs/04-contratos-y-artefactos.md) |
| saber qué pasa si algo se cae, y cómo se recupera | [Si algo se cae](docs/05-integracion-con-la-plataforma.md#si-algo-se-cae) |
| sumar un dato al aviso | [Cómo sumar un dato al aviso](docs/04-contratos-y-artefactos.md#cómo-sumar-un-dato-al-aviso) |
| avisar por otro medio, por ejemplo un correo | [Agregar un canal](docs/02-arquitectura.md#agregar-un-canal) |
| saber por qué se hizo así y qué no ofrece | [Decisiones y limitaciones](docs/06-decisiones-y-limitaciones.md) |
| ver qué se puede cambiar en toda la plataforma | [Qué se puede cambiar, y qué hay que tocar](https://github.com/simonll4/e-ovrt-vdp/blob/main/plataforma/02-arquitectura.md#qué-se-puede-cambiar-y-qué-hay-que-tocar) |

Para leer el código, en este orden:

1. [`cli.py`](src/eovrt_distribution/cli.py): los tres comandos, y cómo se arman las piezas.
2. [`distributor.py`](src/eovrt_distribution/distributor.py): `Distributor.run()` es el recorrido completo de cada alerta.
3. [`contracts/notification.py`](src/eovrt_distribution/contracts/notification.py): el aviso, y cómo sale de la alerta.
4. [`policy.py`](src/eovrt_distribution/policy.py) y [`ledger.py`](src/eovrt_distribution/ledger.py): cuándo se calla una repetición y
   qué ya se entregó.
5. [`channels/mqtt.py`](src/eovrt_distribution/channels/mqtt.py): el envío.
6. [`service/run_manager.py`](src/eovrt_distribution/service/run_manager.py): lo mismo, pedido por HTTP.

## Licencia

El código y la documentación de este repositorio se distribuyen bajo licencia MIT
(ver [`LICENSE`](LICENSE)).
