# Documentación de la distribución de alertas

Estas páginas explican qué hace el módulo con una alerta ya confirmada, por qué se hizo así y qué garantiza al resto de la
plataforma. Para instalarlo y probarlo, está el [README de la raíz](../README.md).

## Cómo funciona hoy

Siete páginas, en el orden en que conviene leerlas:

1. [Propósito y alcance](01-proposito-y-alcance.md): por qué existe el módulo y dónde termina su
   responsabilidad.
2. [Arquitectura](02-arquitectura.md): componentes, dependencias y maneras de ejecutarlo.
3. [Lógica de distribución](03-logica-de-distribucion.md): cómo se decide el destino de cada
   alerta.
4. [Contratos y artefactos](04-contratos-y-artefactos.md): qué lleva cada mensaje y cada archivo.
5. [Integración con la plataforma](05-integracion-con-la-plataforma.md): cómo lo usa la consola, fuera
   de línea y en vivo.
6. [Decisiones y limitaciones](06-decisiones-y-limitaciones.md): qué garantiza, por qué se hizo así y
   qué no ofrece.
7. [Glosario](glosario.md): el vocabulario de estas páginas.

### La idea central

El distribuidor recibe hechos que el plano de control ya confirmó. No vuelve a interpretar detecciones
ni reglas: decide si corresponde avisar, intenta entregar el aviso por MQTT y deja constancia de cada
resultado.

```text
alerta confirmada + política + historial de entrega
                         ↓
       aviso entregado, suprimido o agotado
```

La misma lógica se ejecuta de tres maneras, con los mismos contratos y los mismos archivos de salida:

- `replay`, fuera de línea (DBE): lee el `alerts.jsonl` de una corrida terminada;
- `live`, en vivo (EBE): lee el bus de alertas mientras la corrida está activa, y puede completar el
  comienzo con un archivo (*backfill*);
- `serve`, el servicio HTTP en `:8082`: lanza corridas `replay` o `live` con `POST /api/runs`. Es el
  camino que usa la consola.

## Decisiones

Están reunidas en [Decisiones y limitaciones](06-decisiones-y-limitaciones.md), cada una con su motivo:

- [Un servicio HTTP propio](06-decisiones-y-limitaciones.md#un-servicio-http-propio): por qué dejó de
  ser solo una línea de comandos.
- [HTTP como único acople con la consola](06-decisiones-y-limitaciones.md#http-como-único-acople-con-la-consola):
  por qué la consola no lo ejecuta como proceso hijo.
- [Una corrida activa a la vez](06-decisiones-y-limitaciones.md#una-corrida-activa-a-la-vez): qué
  resuelve el servicio y qué no.
- [MQTT QoS 1 más ledger local](06-decisiones-y-limitaciones.md#mqtt-qos-1-más-ledger-local): por qué la
  garantía es «al menos una vez».
- [Cooldown en memoria](06-decisiones-y-limitaciones.md#cooldown-en-memoria),
  [retry fijo](06-decisiones-y-limitaciones.md#retry-fijo),
  [ledger por generaciones](06-decisiones-y-limitaciones.md#ledger-jsonl-append-only-por-generaciones) y
  [un solo canal](06-decisiones-y-limitaciones.md#un-canal).

## Archivo

[`superpowers/`](superpowers/README.md) guarda los diseños y los planes con que se construyó el módulo.
Son historia: no describen cómo funciona hoy.

- [Diseño original del módulo](superpowers/specs/2026-07-18-alert-distribution-design.md), anterior al
  servicio HTTP.
- [Plan de construcción del módulo](superpowers/plans/2026-07-18-alert-distribution.md).
- [Diseño del cierre del distribuidor](superpowers/specs/2026-08-12-cierre-distribuidor-design.md).
- [Diseño de esta documentación](superpowers/specs/2026-08-13-documentacion-servicio-distribucion-design.md).
- [Plan de esta documentación](superpowers/plans/2026-08-13-documentacion-servicio-distribucion.md).

## Qué manda si algo no coincide

La referencia es el código de `src/eovrt_distribution/` y sus pruebas en `tests/`. Un cambio de contrato
o de comportamiento tiene que actualizar estas páginas en el mismo paso.
