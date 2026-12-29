<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`planificarTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `planificarTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `planificarTarea()` (lote `L0`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `planificarTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/planificarTarea/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Planificación de la tarea | Tarea archivada |
|:-:|:-:|
| ![Wireframe de `planificarTarea()` con la fecha y la hora de comienzo editables](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/planificarTarea/wireframe.svg) | ![Wireframe de `planificarTarea()` con la tarea archivada que no se puede planificar](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/planificarTarea/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Planificar una `Tarea` fijando su fecha y su hora de comienzo en la agenda, para que pase de no planificada a planificada |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar planificar (tarea archivada) | Si la `Tarea` está archivada, el sistema presenta un mensaje indicando que no se puede planificar y transiciona a `TAREAS_ABIERTA`, sin realizar cambios. |
| Durante la planificación (cancelación) | Si el `Docente` cancela la planificación, el sistema no aplica ningún cambio y transiciona a `TAREAS_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: una tarea archivada no puede planificarse. Al planificar, el `Docente` fija la fecha y la hora de comienzo de la tarea, y la hora de fin se calcula con su tiempo de ejecución (`RF-29`). Todo se planifica dentro del horario de trabajo del docente (`RN-04C`) y nunca en un día festivo (`RN-01C`).
- **Planificación en la agenda**: en el modelo del dominio, `Tarea` *se planifica en* `Agenda`. Por eso el wireframe muestra la agenda del día elegido, para ver el hueco libre donde cae la tarea.
- **Cambio de estado**: la tarea pasa de `TAREA NO PLANIFICADA` a `TAREA PLANIFICADA` ([estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml)).
- **Correspondencia con el wireframe**: la información de la tarea es de solo lectura, y la fecha y la hora de comienzo son editables. Los botones `Confirmar planificación` y `Cancelar` corresponden a las transiciones `#green` y `#blue`. La pantalla de tarea archivada, con el botón `Aceptar`, corresponde a la transición `#red`.
- **Estados implicados**: `TAREA_ABIERTA` como estado de origen y `TAREAS_ABIERTA` como estado de salida.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `TAREA_ABIERTA --> TAREA_ABIERTA : planificarTarea()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Tareas`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L0`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Tarea` (`horaComienzo`, `tiempoEjecucion`) y su relación con `Agenda`
- [Estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — `TAREA NO PLANIFICADA --> TAREA PLANIFICADA : planificarTarea()`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — en un día festivo no se planifica nada (`RN-01C`, `05:17`) y todo se planifica dentro del horario de trabajo (`RN-04C`, `07:12` · `15:00`)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — cada tarea tiene una hora de comienzo y la hora de fin se calcula con el tiempo estimado (`RF-29`, `05:00`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>