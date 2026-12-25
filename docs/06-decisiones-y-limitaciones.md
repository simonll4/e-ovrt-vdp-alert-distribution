# Decisiones y limitaciones

Las palabras propias del módulo, como *ledger*, *envelope* y *outcome*, están en el [glosario](glosario.md).

## Garantías vigentes

### Frontera de dominio

El distribuidor solo consume alertas confirmadas. La validación contractual puede rechazar una
entrada, pero no corrige ni reinterpreta el resultado del control-plane. Esta frontera mantiene la
política de notificación separada de la política que confirma patrones.

### Mismo núcleo para replay y live

Los modos cambian la fuente y el origen temporal de la latencia, no las reglas de distribución.
Ambos usan el mismo adaptador, cooldown, ledger, retry, canal y formatos de salida. Esto reduce la
divergencia entre evaluación DBE y ejecución EBE.

### Evidencia por decisión e intento

Las supresiones y los duplicados no desaparecen: generan records con `attempt: 0`. Cada retry
fallido también se registra. El último outcome permite una vista resumida por alerta, mientras el
JSONL conserva la secuencia que lo produjo durante la ejecución actual.

### Idempotencia recuperable

Una entrega exitosa queda respaldada en disco por `(notification_id, channel)`. Al reabrir el mismo
directorio, la clave se recupera antes de procesar nuevas alertas, y lo ya entregado no se vuelve a
publicar. Vale para lo entregado: una alerta que el cooldown suprimió sí se publica si la corrida se
repite (ver [Reejecución y generaciones](03-logica-de-distribucion.md#7-reejecución-y-generaciones)).

### Fallos de entrada aislados

JSON malformado, envelopes inválidos y alertas incompatibles se contabilizan sin abortar el resto
del lote o stream. Los fallos internos —I/O del ledger, configuración inválida o excepciones no
recuperables— no se disfrazan como un summary exitoso.

### Entrega confirmada por el canal

En MQTT live, `delivered` requiere que Paho informe la publicación confirmada dentro de los
5 segundos (valor fijo, no se configura).
El instante del PUBACK cierra la métrica live. En `dry_run`, el éxito significa que el payload y el
topic se construyeron, no que existió una entrega externa.

## Decisiones

### Un servicio HTTP propio

**Qué se decidió.** El módulo corre como servicio (`eovrt-distribute serve`, `:8082`), con la misma forma
que el plano de control: `POST /api/runs` lanza una corrida y devuelve su id, y el estado se consulta con
`GET /api/runs/{id}`. La corrida es asíncrona porque una en vivo dura minutos y no puede sostener una
conexión abierta. La línea de comandos se conservó para el trabajo fuera de línea.

**Por qué.** Como solo línea de comandos, la consola tenía que ejecutarlo como proceso hijo: compartían
máquina e instalación, y era la única parte de la plataforma que no se podía desplegar por separado.

**Qué se descartó.** Empaquetarlo dentro de la imagen de la consola: era más barato, pero lo dejaba atado
a ella. Y un proceso permanente suscripto al bus, sin API: la consola perdía el control de cada corrida.

**Qué no cambió.** Las alertas llegan por el bus y el aviso sale por MQTT. HTTP solo lanza, consulta y
detiene corridas.

**Qué costo tiene.** `out_dir` es una ruta que elige quien hace el pedido, así que los dos tienen que ver
la misma carpeta. En contenedores, se monta en la misma ruta en ambos.

### HTTP como único acople con la consola

**Qué se decidió.** La consola le habla a la distribución por HTTP, igual que a los otros dos servicios.
Ejecutarla como proceso hijo quedó como respaldo operativo
(`EOVRT_CONSOLE_DISTRIBUTION_TRANSPORT=subprocess`).

**Por qué.** Los dos caminos dan el mismo resultado, y sostener dos maneras de gobernar el mismo módulo no
aportaba nada. La plataforma queda con dos mecanismos: HTTP para gobernar los tres servicios y los buses
de eventos para los datos.

**Qué se descartó.** Borrar el respaldo: sin el servicio levantado no habría distribución, ni siquiera
degradada. Y tratar los dos caminos como equivalentes: era una excepción sin beneficio.

**Qué costo tiene.** Si un experimento pide distribución, el servicio tiene que estar levantado. En el
despliegue con contenedores no hay respaldo: la imagen de la consola no instala `eovrt-distribute`.

### Una corrida activa a la vez

El servicio atiende una corrida por vez: un segundo `POST /api/runs` recibe `409` con el id de la activa.
No hay cola compartida ni administración global. Los artefactos de cada corrida quedan en su `out_dir`.
El registro de corridas vive en memoria: si el servicio se reinicia, `GET /api/runs/{id}` ya no las
encuentra, pero sus archivos siguen en disco.

### MQTT QoS 1 más ledger local

QoS 1 ofrece entrega al menos una vez entre cliente y broker; puede producir duplicados. El ledger
evita que el propio proceso republique una alerta que ya considera entregada, pero un consumidor
debe seguir siendo tolerante a duplicados de red.

La alternativa exactly-once distribuida exigiría coordinación entre productor, broker y
consumidor, además de persistencia transaccional. No forma parte del recorte actual.

### Cooldown en memoria

El plano de control emite una alerta por cada confirmación; cuáles se avisan lo decide este módulo. La
clave es la condición y la cámara, sin importar la persona: para quien recibe el aviso, lo relevante es
que esa condición en esa cámara ya se informó.

El cooldown comienza vacío en cada corrida y usa tiempo de media cuando existe. Esto hace la
política determinista dentro de un replay y evita incorporar una base de estado compartida. Como
contrapartida, la supresión semántica no pasa de una corrida a la siguiente ni se coordina entre procesos: al
distribuir de nuevo el mismo archivo, una alerta callada la primera vez puede salir en la segunda.

La idempotencia sí persiste porque resuelve otro problema: repetición exacta de una entrega.

### Retry fijo

`max_attempts` y `wait_ms` son explícitos y predecibles. La espera fija simplifica la medición y las
pruebas, pero no se adapta a caídas largas ni distribuye carga mediante jitter. Un broker que no se
recupere dentro de la ventana termina en dead letter.

Las alertas se procesan de a una. Con un broker que acepta la conexión y no confirma, una alerta puede ocupar
unos 16 segundos (tres intentos de 5 y dos esperas de medio segundo), y las que siguen esperan ese tiempo.

### Ledger JSONL append-only por generaciones

JSONL mantiene auditoría legible y facilita la consolidación sin una base de datos. Al reabrir un
directorio, la generación previa se archiva como `notifications.<n>.jsonl` en vez de compactarse:
ninguna fila desaparece, y el costo es que el directorio crece con cada reejecución.

No es un journal transaccional multi-writer. Dos procesos que escriban simultáneamente el mismo
`--out-dir` pueden interferir; la plataforma asigna un directorio de distribución por experimento y
un solo proceso propietario.

### Un canal

El único transporte implementado es MQTT. Mantener un canal único permite cerrar contratos,
idempotencia y observabilidad antes de introducir semánticas diferentes de Telegram, webhook o
correo. `channel` permanece en los records para conservar la frontera y permitir evolución futura,
pero esa evolución no está implementada. Qué habría que tocar está en
[Agregar un canal](02-arquitectura.md#agregar-un-canal).

## Alcance de la seguridad

- Las credenciales MQTT no aparecen en YAML: se leen de variables de entorno.
- La configuración de ejemplo apunta a `127.0.0.1`.
- Un broker sin usuario ni contraseña debe escuchar solo en `127.0.0.1`.
- `serve` escucha en `127.0.0.1` y no pide autenticación. La imagen Docker escucha en todas las
  interfaces: la red donde corra tiene que ser de confianza.
- En el respaldo por proceso hijo, el runner tapa el usuario y la contraseña de MQTT en la salida de
  error antes de guardarla o mostrarla.

El servicio no implementa TLS, rotación de secretos, autorización por topic ni almacenamiento
seguro de credenciales. Un despliegue fuera del host local debe aportar esas capacidades en el
broker y en la gestión del entorno.

## Limitaciones explícitas

| Área | No ofrecido actualmente |
|---|---|
| Receptor | un celular, una sirena o una pantalla que reciba el aviso |
| Canales | Telegram, webhook, email o fan-out multicanal |
| Entrega | exactly-once end-to-end |
| Retry | backoff exponencial, jitter o retry indefinido |
| Dead letter | comando de reproceso, scheduler o cola consumible |
| Estado | ledger central, coordinación multi-proceso o locks distribuidos |
| Cooldown | persistencia entre corridas o sincronización entre hosts |
| Operación | dashboard propio, cola de corridas o historial que sobreviva a un reinicio del servicio |
| Seguridad | TLS, autenticación del servicio HTTP y autorización administrados por el paquete |
| Recuperación live | retención propia del bus; el backfill requiere un archivo explícito |
| Métricas | mezcla de latencia DBE con latencia live |

## Consecuencias para consumidores

Un consumidor MQTT debería:

- validar `schema_version` y `event_type`;
- usar `notification_id` como clave idempotente propia;
- aceptar que QoS 1 puede repetir un mensaje;
- no inferir resolución de episodios a partir de ausencia de notificaciones;
- tratar `summary_text` como presentación y los campos estructurados como contrato;
- conservar su propia política de expiración o acknowledgement si la necesita.

El distribuidor confirma publicación al broker, no lectura ni acción humana del consumidor final.

## Consecuencias para operadores e integradores

- Cada corrida debe recibir un `--out-dir` exclusivo.
- Replay y live del distribuidor deben coincidir con el modo del control-plane al usar el runner.
- En live, el endpoint debe ser el bus de alertas, no el de detecciones.
- `dry_run` prueba el pipeline, pero no acredita disponibilidad MQTT. Lo que simuló cuenta como entregado en ese
  directorio: para enviar de verdad, usar otro.
- `dead_letter.jsonl` debe interpretarse junto con los records `failed` y el summary.
- `bus_dropped_events > 0` indica una discontinuidad de transporte que afecta la completitud
  observable, aunque el proceso termine correctamente.

## Evolución compatible

Agregar campos opcionales a los contratos o nuevos agregados al summary puede ser aditivo. Cambiar
la identidad, la clave idempotente, la semántica de un outcome o el origen de una latencia requiere
una nueva versión de schema y actualización coordinada del runner, reporte y webconsole.

## Códigos que aparecen en los comentarios del código

Los comentarios del código, `pyproject.toml`, el `Dockerfile` y la ayuda de `eovrt-distribute` nombran
algunas decisiones por el código que tienen en el cuaderno interno del equipo, que no se publica. No hace
falta leerlo: lo que dicen está en estas páginas.

| Código | De qué trata |
|---|---|
| ADR-005 | MQTT como único canal, con un retry mínimo |
| ADR-009 | la configuración de cada corrida llega con el pedido, por ruta o completa; la del servicio vive con él |
| ADR-011 | el cooldown vive en la distribución y no en el motor de reglas |
| ADR-019 | un servicio HTTP propio |
| spec 45 | el diseño del módulo: contratos, servicio y criterios de terminado |
| doc 06 | los contratos del aviso y del registro de entregas; no es la página 06 de esta carpeta |
| doc 07 | el ledger como forma de no repetir una entrega |
| 92b | el registro de entregas no borra nada: archiva la generación anterior |

Dos comentarios no coinciden con lo que hace el código. El `Dockerfile` dice que `EOVRT_DISTRIBUTION_RUNS_DIR` se
usa cuando el pedido no trae `out_dir`, pero el pedido siempre tiene que traerlo. Y el encabezado de
`distributor.py` nombra la política antes que el registro: primero se consulta el registro.

## Lecturas relacionadas

- [Propósito y frontera](01-proposito-y-alcance.md)
- [Pipeline detallado](03-logica-de-distribucion.md)
- [Contratos y artefactos](04-contratos-y-artefactos.md)
