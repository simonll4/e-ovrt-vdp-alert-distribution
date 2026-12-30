# Integración con la plataforma

## Dependencias entre planos

El distribuidor se integra mediante contratos y artefactos, no mediante imports cruzados:

| Componente | Relación con distribución |
|---|---|
| control-plane | produce `control.alert.v1`, `alerts.jsonl` y el bus de alertas |
| runner de la consola | lanza la corrida por HTTP (`POST :8082/api/runs`), ordena la secuencia y valida el summary; ejecutarlo como proceso hijo es solo un respaldo |
| broker MQTT | recibe `control.notification.v1` con QoS 1 |
| consolidación | preserva `distribution/` como sibling de `media/` y `control/` |
| generador de reporte | incorpora summary y último outcome por alerta |
| webconsole | muestra conteos, p95, estado y outcome de notificación |

El distribuidor no necesita conocer las APIs HTTP de media-plane o control-plane. Esa coordinación es
del **runner**, la parte de la consola que ejecuta los experimentos. El runner le habla al servicio de
distribución (`eovrt-distribute serve`, `:8082`): antes de empezar comprueba `GET /healthz`, lanza la
corrida con `POST /api/runs` y consulta `GET /api/runs/{id}` hasta que termina. Solo `succeeded` es un
éxito; `failed` y `cancelled` se informan como error.

`succeeded` quiere decir que la corrida terminó de procesar las alertas, no que se hayan entregado. Si el broker
estuvo caído, termina `succeeded` igual, con las alertas en `dead_letter`. Para saber si los avisos salieron hay
que mirar `summary.counts`: `delivered` contra `dead_letter`.

Hay un respaldo operativo, que se activa con `EOVRT_CONSOLE_DISTRIBUTION_TRANSPORT=subprocess`: el
runner ejecuta la línea de comandos como proceso hijo. Los contratos de esta página son los mismos por
los dos caminos: la misma corrida da el mismo `distribution_summary.json`, salvo las latencias. El
motivo de elegir HTTP está en
[Decisiones](06-decisiones-y-limitaciones.md#http-como-único-acople-con-la-consola).

## Dos buses diferentes

La topología live usa dos flujos ZeroMQ con responsabilidades distintas:

```text
media-plane --detecciones--> control-plane --alertas--> alert-distribution
             :5557                         :5558
```

- `control.input.bus`, normalmente `tcp://127.0.0.1:5557`, transporta detecciones hacia el
  control-plane.
- `control.alert_bus`, normalmente publicado en `:5558`, transporta alertas confirmadas hacia el
  distribuidor.

Configurar `eovrt-distribute live --endpoint` con el bus de detecciones es un error de topología: el
consumidor espera topics `control.alert.v1.*` y envelopes de alerta.

Las direcciones de esta página valen en una sola máquina. En el despliegue con contenedores, cada servicio
se busca por su nombre en la red: `tcp://control-plane:5558` para el bus de alertas y `mosquitto` como
host del broker.

## Integración DBE / replay

En replay, la distribución ocurre después de que media y control terminaron y sus artefactos fueron
consolidados.

```mermaid
sequenceDiagram
    participant R as Runner
    participant M as media-plane
    participant C as control-plane
    participant D as servicio de distribución (:8082)
    participant F as Artefactos
    participant P as Reporte

    R->>M: ejecutar/reusar corrida media
    M-->>R: detecciones y summary
    R->>C: replay de detecciones
    C-->>R: alerts.jsonl y summary
    R->>F: consolidar media/ y control/
    R->>D: POST /api/runs (mode replay, alerts control/alerts.jsonl)
    D->>F: escribir distribution/*
    R->>D: polling GET /api/runs/{id}
    D-->>R: estado terminal + summary
    R->>R: validar schema y forma del summary
    R->>P: generar report.json
```

En el respaldo por proceso hijo (`EOVRT_CONSOLE_DISTRIBUTION_TRANSPORT=subprocess`), `POST /api/runs` y
el polling se reemplazan por la ejecución de `eovrt-distribute replay` y la lectura del summary por
stdout. La validación es la misma.

El runner exige que `runs.distribution.mode` coincida con `runs.control.mode`. Si la consolidación o
la distribución solicitada falla, marca el experimento como no exitoso y
`distribution_status: failed`; no presenta un reporte como si el módulo hubiera completado.

Este fragmento muestra cómo se nombran las tres partes. No alcanza para correr: el manifiesto completo está en
[la guía de experimentos](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/docs/experiments.md#2-de-toda-la-plataforma).

```yaml
runs:
  media:
    service: http://127.0.0.1:8080
    config: experiments/demo/media.yaml
    mode: run
  control:
    service: http://127.0.0.1:8081
    config: experiments/demo/control.yaml
    mode: replay
  distribution:
    service: eovrt-alert-distribution
    config: ../e-ovrt_alert-distribution/configs/example.yaml
    mode: replay
```

El campo `service` identifica el plano en el manifiesto. El runner le habla al servicio en la dirección de
`EOVRT_CONSOLE_DISTRIBUTION_SERVICE_URL` (por defecto, `http://localhost:8082`). El ejecutable
`eovrt-distribute` —instalado, o el del `.venv` del repositorio hermano— solo se busca en el respaldo por
proceso hijo. El manifiesto es el mismo por los dos caminos: cuál se usa se elige con la variable de
entorno.

## Integración EBE / live

En live debe existir un suscriptor antes de que media pueda causar alertas, porque PUB/SUB no
retiene eventos enviados antes de la suscripción.

```mermaid
sequenceDiagram
    participant R as Runner
    participant C as control-plane
    participant D as servicio de distribución (:8082)
    participant M as media-plane
    participant B as Broker MQTT

    R->>C: iniciar live con alert_bus habilitado
    C-->>R: control_run_id y suscripción de entrada confirmada
    R->>D: POST /api/runs (mode live, endpoint :5558, control_run_id)
    Note over C,D: el control-plane espera al suscriptor antes de publicar
    R->>M: iniciar media con bus habilitado
    M->>C: detecciones por :5557
    C->>D: control.alert.v1.<run_id> por :5558
    D->>B: control.notification.v1, QoS 1
    B-->>D: PUBACK
    C->>D: run.lifecycle.v1.<run_id> / run_finished
    R->>D: polling GET /api/runs/{id}
    D-->>R: succeeded + summary
```

Cuando existe distribución, el runner habilita `alert_bus` en la configuración efectiva del
control-plane y eleva `wait_for_subscriber_ms` al menos a 10 segundos. Luego lanza la corrida de
distribución y le da una oportunidad explícita de comenzar antes de iniciar media. En el respaldo por
proceso hijo la secuencia es la misma, con `eovrt-distribute live --endpoint :5558
--control-run-id ...` en lugar del `POST`.

El runner pasa `control_run_id` y endpoint, pero no pasa backfill en su secuencia live. La capacidad de
backfill existe para una ejecución directa o una integración que proporcione el archivo; no es una
recuperación automática del runner.

Si media o control fallan, el runner cancela la corrida de distribución: llama a
`POST /api/runs/{id}/cancel` (best-effort) para que el servicio la detenga; en el respaldo, termina el
proceso hijo. Si el distribuidor falla o su summary no valida, `distribution_status` queda en `failed` y
el resultado global no es exitoso.

## Si algo se cae

Cada tramo guarda en un archivo lo que le entrega al siguiente. Por eso, casi todo se recupera volviendo a pasar ese archivo, sin
repetir lo que ya salió:

| Se cae… | Qué se pierde | Cómo se nota | Cómo se recupera |
|---|---|---|---|
| el plano de medios | Los cuadros que faltaban. Lo ya detectado está en su `detections.jsonl` | El plano de control cierra después de cinco minutos sin mensajes (`idle_timeout_s`) y lo anota en su `errors.jsonl`, como `BusIdleTimeout` | `eovrt-control replay` sobre ese archivo |
| el plano de control | Las alertas que no llegó a confirmar y, a veces, las últimas líneas de sus archivos | La distribución no recibe el aviso de fin: cierra con `termination_reason: idle_timeout` o, si no se le puso un límite, **queda esperando** | Cancelar la corrida que espera, `eovrt-control replay` sobre `detections.jsonl` y `eovrt-distribute replay` sobre las alertas nuevas |
| la distribución | Los avisos de lo que se confirmó mientras no estaba | El plano de control no se entera: escribe la alerta y sigue. Quedan alertas de `alerts.jsonl` que no figuran en `notifications.jsonl` | `eovrt-distribute replay` sobre ese `alerts.jsonl`, en la misma carpeta de salida: saltea lo ya entregado |
| el broker | El aviso, después de tres intentos | `dead_letter` en `notifications.jsonl` y en el resumen | Lo mismo, con el broker de vuelta. Solo cuenta como hecho lo que quedó `delivered` |
| quien recibe el aviso | Depende de su suscripción: el aviso se publica sin marca de retención | **No se nota.** «Entregado» quiere decir que lo recibió el broker | El aviso sigue en `alerts.jsonl`; este módulo no sabe quién lo leyó |

Tres cuidados:

- Al distribuir otra vez el mismo archivo no se repite lo ya entregado, pero una alerta que la primera vez se calló por repetida
  puede salir ahora: la espera entre avisos empieza de cero en cada corrida.
- Volver a correr el plano de control crea alertas con otro identificador, y la distribución las toma como nuevas, salvo que la
  corrida se repita con el mismo `run.id`.
- La consola no hace estas recuperaciones sola. Si falla el plano de medios o el de control, cancela la distribución y marca la
  corrida como fallida.

## Topics MQTT

El canal publica un JSON `control.notification.v1` en:

```text
<channel.topic_prefix>/<severity>
```

Con la configuración de ejemplo:

```text
eovrt/alerts/low
eovrt/alerts/medium
eovrt/alerts/high
```

La implementación no restringe el vocabulario de `severity`; utiliza el valor validado como string
por el contrato de alerta. El `topic_prefix` rechaza comodines MQTT `+` y `#` y bytes nulos para no
convertir una publicación concreta en una suscripción ambigua.

Las credenciales se leen exclusivamente de:

- `EOVRT_MQTT_USERNAME`;
- `EOVRT_MQTT_PASSWORD`.

Host, puerto, prefijo y QoS se toman de YAML. El modo live requiere el extra `mqtt`. En una sola máquina,
el broker escucha en `127.0.0.1`; uno sin usuario ni contraseña no debe exponerse fuera de ahí.

El aviso se publica sin marca de retención (*retain*): quien se suscriba después no recibe los
anteriores.

La prueba de integración (`python -m pytest -m integration`) publica contra un broker real en
`127.0.0.1:1883`. Está excluida de la suite por defecto y, si no hay broker, se saltea e informa la
causa: el canal no propaga el error de red, lo devuelve como `SendResult(ok=False, error=...)`. Cómo
levantar un broker, con Docker o sin él, está en
[el README del despliegue](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/infra/platform/README.md).

## Reporte consolidado

El generador de reportes lee los artefactos de forma tolerante:

- `distribution_summary.json` se incorpora como `report["distribucion"]` si es un objeto JSON
  válido;
- `notifications.jsonl` se recorre y el último record por `alert_id` forma
  `report["distribucion_por_alerta"]`;
- líneas corruptas o valores JSON que no sean objetos no rompen el reporte;
- la ausencia de artefactos se representa como distribución no ejecutada.

La métrica `t_alert-notification` usa el p95 `live` como valor operativo `computed`. Si solo existe
`wall_clock_dbe`, se marca `not_interpretable`: el costo de reproceso es útil para diagnóstico, pero
no sustituye la latencia real de una alerta en vivo.

## Webconsole

Durante un experimento, el runner le habla al servicio de distribución por HTTP. Para mostrar una corrida
terminada, en cambio, la consola no consulta al servicio ni al broker: lee el `report.json`
consolidado:

- conteos por outcome;
- p95 y estado de `t_alert-notification`;
- alertas inválidas omitidas;
- último outcome de entrega en la columna “Notificada”.

Por eso una corrida terminada se puede abrir aunque el servicio de distribución y el broker ya no estén
activos. Para correr un experimento con distribución, en cambio, el servicio tiene que estar levantado.

La excepción son las pantallas de demostración: ahí la consola abre un **testigo**, un suscriptor propio
de `eovrt/alerts/#` que muestra el mensaje tal como llegó al broker. No participa de la entrega; sirve
para comprobar que el aviso pasó por ahí.

## Ejecución directa

El runner es el camino de plataforma, pero el mismo contrato puede verificarse directamente:

```bash
eovrt-distribute replay \
  --alerts /ruta/control/alerts.jsonl \
  --out-dir /ruta/experimento/distribution \
  --config configs/example.yaml
```

```bash
eovrt-distribute live \
  --endpoint tcp://127.0.0.1:5558 \
  --control-run-id ctrl-001 \
  --out-dir /ruta/experimento/distribution \
  --config configs/example.yaml \
  --idle-timeout-ms 300000
```

`--idle-timeout-ms` debe ser finito y mayor que cero. En live también puede proporcionarse
`--backfill /ruta/control/alerts.jsonl`.

`configs/example.yaml` simula el envío (`channel.mode: dry_run`), y sin `--config` también se simula: el resumen
dice `delivered`, pero al broker no llega nada. Para publicar, copiar el archivo, poner `channel.mode: live` y la
dirección del broker, y usar un directorio de salida nuevo. En el resumen, `mode` dice cuál de los dos fue.

## Siguiente lectura

- [Contratos que atraviesan estas integraciones](04-contratos-y-artefactos.md)
- [Garantías y capacidades excluidas](06-decisiones-y-limitaciones.md)
