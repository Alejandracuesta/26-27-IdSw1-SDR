<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarJornada()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarJornada()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarJornada()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `consultarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarJornada/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `consultarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarJornada/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar la `Jornada` del `Día` actual (horario de trabajo) y lo que hay planificado dentro de ella, sin modificar nada. |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El `Docente` solicita consultar la jornada desde `SESION_INICIADA`. |
| 2 | El sistema presenta la `Jornada` del `Día` actual: fecha, tipo de `Día` (lectivo, no lectivo o festivo), hora de inicio y hora de fin. |
| 3 | El sistema presenta la planificación del `Día` actual dentro de la `Jornada`: las `Sesiones` y `Tareas` planificadas, en orden horario. |
| 4 | El sistema permite solicitar `iniciarJornada()`, `actualizarJornada()`, `terminarJornada()` y `abrirInicio()`. La consulta finaliza en `JORNADA_ABIERTA`, sin cambios. |

### Flujos alternativos y excepciones

La especificación no recoge flujos alternativos: es una consulta sin datos de entrada ni confirmaciones, por lo que no hay errores de validación ni cancelación.

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: `RF-03` (cada profesor tiene su horario de trabajo de cada día) da la hora de inicio y fin de la `Jornada`; `RF-19` (ver la agenda del día con las tareas en orden) da el orden horario de la planificación; `RN-04C` (todo se planifica dentro del horario de trabajo) explica que solo se muestre lo que cae dentro de la `Jornada`; `RF-26` justifica que cada `Tarea` indique si es de docencia o de investigación.
- **Estados implicados**: `SESION_INICIADA` como origen y `JORNADA_ABIERTA` como salida.
- **Correspondencia con el wireframe**: los botones son las transiciones salientes de `JORNADA_ABIERTA` en los diagramas de contexto: `Inicio` → `abrirInicio()`, `Iniciar jornada` → `iniciarJornada()` (lo lanza el `Docente`, no el `Tiempo`), `Actualizar jornada` → `actualizarJornada()` y `Terminar jornada` → `terminarJornada()`. Las `Sesiones` y `Tareas` se muestran solo como consulta; no se ofrece abrirlas desde aquí porque el diagrama de contexto no tiene esas transiciones desde `JORNADA_ABIERTA`.
- **Modelo del dominio**: `Jornada` tiene `horaInicio` y `horaFin` y está en un `Día` (`Jornada --> Dia : está`); el `Docente` cumple la `Jornada`. El tipo de `Día` sale del `CalendarioAcad`.
- **Decisiones pendientes de validación**: no se especifica qué mostrar si el `Día` actual no tiene `Jornada` definida (por ejemplo, un festivo o un día sin horario) ni si la jornada ya se ha terminado. Las fechas, horas, sesiones y tareas del wireframe son de ejemplo.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA --> JORNADA_ABIERTA : consultarJornada()` y salidas `abrirInicio()`, `iniciarJornada()`, `actualizarJornada()`, `terminarJornada()`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones.
- [`actoresCasosUsoTiempo.puml`](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) — bloque `Tiempo`, generalización `Admin` → `Docente`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Docente`, `Jornada`, `Día`, `Sesión` y `Tarea`.
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-03` (06:40), `RF-19` (02:56), `RN-04C` (07:12 · 15:00).
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — `RF-26` (17:35) y glosario: *Jornada*.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
