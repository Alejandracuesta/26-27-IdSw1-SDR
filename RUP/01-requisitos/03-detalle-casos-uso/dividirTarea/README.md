<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`dividirTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `dividirTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `dividirTarea()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `dividirTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/dividirTarea/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| División en subtareas | Dato no válido |
|:-:|:-:|
| ![Wireframe de `dividirTarea()` con tres subtareas](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/dividirTarea/wireframe.svg) | ![Wireframe de `dividirTarea()` con el error de tiempo de ejecución que falta](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/dividirTarea/wireframe-error1.svg) |
| **Menos de 2 subtareas** | |
| ![Wireframe de `dividirTarea()` con el error de menos de dos subtareas](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/dividirTarea/wireframe-error2.svg) | |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Dividir una `Tarea` en dos o más subtareas para poder planificarlas y completarlas por separado |
| **Precondición** | La `Tarea` está activa. Si ya está `COMPLETADA` o `ARCHIVADA`, la pantalla de la tarea no muestra la opción de dividirla |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar dividir (dato no válido) | Si falta el título de alguna subtarea o su tiempo de ejecución no es mayor que 0, el sistema presenta el mensaje del dato que falta o no es válido y vuelve a la edición de subtareas, conservando lo introducido. |
| Al solicitar dividir (menos de 2 subtareas) | Si hay menos de dos subtareas, el sistema presenta el mensaje de que hacen falta al menos dos y vuelve a la edición de subtareas. |
| Durante la edición (cancelación) | Si el `Docente` solicita cancelar, el sistema no crea ninguna subtarea y vuelve a `TAREA_ABIERTA` sin cambios. |

## Notas de diseño y trazabilidad

- **Dos o más subtareas**: el sistema empieza presentando dos subtareas vacías, y el `Docente` puede añadir o quitar subtareas tantas veces como quiera antes de solicitar dividir (los dos bucles verdes de la especificación). Hacen falta al menos dos, porque dividir en una sola subtarea no tiene sentido.
- **Subtareas como tareas completas**: cada subtarea es una `Tarea` más, que se puede volver a dividir, planificar y completar por su cuenta (`RN-15`), sin límite de niveles (`RF-16`). Por eso, al terminar, cada subtarea se completa con `abrirTarea()` y `editarTarea()`.
- **Datos heredados**: las subtareas se crean como no planificadas y con la modalidad y la importancia de la tarea original.
- **Sin rama de error inicial**: que la tarea esté activa es una condición de entrada (`[Tarea activa]`), no una rama roja dentro del caso de uso, igual que en [`completarTarea()`](../completarTarea/README.md).
- **Correspondencia con el wireframe**:
  - Los botones `Añadir subtarea` y `Quitar` son los bucles de la especificación, `Dividir` es la transición hacia la comprobación de datos y `Cancelar` es la transición `#blue`.
  - Las dos pantallas de error corresponden a la transición `#red`, que vuelve a la edición de subtareas.
  - El wireframe incluye además la importancia de cada subtarea y la subtarea de la que depende (`RF-27`, relación *precede a* del modelo del dominio).

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `TAREA_ABIERTA --> TAREA_ABIERTA : dividirTarea()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Tareas`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Tarea` y sus relaciones *se divide en* y *precede a*
- [Estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — cada subtarea empieza como `TAREA NO PLANIFICADA`
- [`completarTarea()`](../completarTarea/README.md) — al completar una tarea se completan también sus subtareas
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — dividir una tarea en subtareas con varios niveles (`RF-16`, `20:01` · `21:34`)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — cada subtarea es una tarea completa (`RN-15`, `02:40` · `08:05`) y subtareas en orden o a la vez (`RF-27`, `03:55`–`04:30`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>