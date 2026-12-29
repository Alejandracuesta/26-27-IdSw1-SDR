<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`completarTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `completarTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `completarTarea()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `completarTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/completarTarea/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `completarTarea()` con la confirmación para completar la tarea y sus subtareas pendientes](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/completarTarea/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframe.puml](wireframe.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Marcar como completada una `Tarea` en curso, junto con sus subtareas pendientes si las tiene |
| **Precondición** | La `Tarea` está en curso. Si ya está `COMPLETADA` o `ARCHIVADA`, la pantalla de la tarea no muestra el botón de completar, por lo que el caso de uso no se puede iniciar |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Durante la confirmación (cancelación) | Si el `Docente` solicita cancelar, el sistema no aplica cambios y vuelve a `TAREA_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Sin rama de error en la especificación**: una tarea `COMPLETADA` o `ARCHIVADA` no se puede completar, pero no se modela como una rama roja dentro del caso de uso. En esos estados la pantalla de la tarea no muestra el botón de completar, así que el caso nunca empieza. Por eso queda recogido como **precondición** en este README, y la especificación solo tiene dos caminos: confirmar (`#green`) y cancelar (`#blue`).
- **Subtareas**: al completar una tarea se completan también sus subtareas pendientes, si las tiene (`RF-17`, `RN-07C`). El sistema lo advierte en la confirmación antes de aplicarlo.
- **Solo lo indica el Docente**: la tarea pasa a completada únicamente cuando el `Docente` lo confirma, nunca por haber pasado su horario previsto.
- **Cambio de estado**: la tarea pasa de `EN CURSO` a `TAREA COMPLETADA` ([estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml)).
- **Correspondencia con el wireframe**: la pantalla presenta la información de la tarea, sus subtareas con su estado y la advertencia en naranja. Los botones `Confirmar` y `Cancelar` corresponden a las transiciones `#green` y `#blue`. No hay wireframe de error, porque la especificación no tiene rama roja.
- **Estados implicados**: `TAREA_ABIERTA` como estado de origen y de salida, ya que en el diagrama de contexto `completarTarea()` es un bucle sobre ese estado.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `TAREA_ABIERTA --> TAREA_ABIERTA : completarTarea()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Tareas`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Tarea` y su relación *se divide en* `Tarea`
- [Estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — `EN CURSO --> TAREA COMPLETADA : completarTarea()`
- [`dividirTarea()`](../dividirTarea/README.md) — creación de las subtareas que se completan junto con la tarea
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — marcar tareas como terminadas, y al terminar una tarea se marcan sus subtareas (`RF-17`, `22:06` · `22:43`; `RN-07C`, `22:43`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>