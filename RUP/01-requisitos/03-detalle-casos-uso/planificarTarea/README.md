<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`planificarTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `planificarTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `planificarTarea()` (lote `0`, estado: `⏳ pendiente`).

<div align="center">

| ![Especificación de `planificarTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/planificarTarea/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Planificar una tarea para que quede planificada dentro del sistema. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita planificar una tarea desde el estado `TAREA_ABIERTA`. |
| 2 | El sistema comprueba que la tarea está disponible para planificar. |
| 3 | El sistema presenta la información de la tarea y permite realizar su planificación. |
| 4 | El `Docente` confirma la planificación. |
| 5 | El sistema registra la tarea como planificada y transiciona al estado `TAREAS_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| Paso `2` (`Tarea archivada`) | Si la tarea está archivada, el sistema presenta un mensaje indicando que no se puede planificar. La planificación queda bloqueada y no se realizan cambios. El sistema transiciona a `TAREAS_ABIERTA`. |
| Paso `4` (`Cancelación`) | Si el `Docente` cancela la planificación, el sistema no aplica ningún cambio y transiciona a `TAREAS_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: Una tarea archivada no puede planificarse.
- **Correspondencia con el wireframe**: La interfaz debe permitir consultar la información de la tarea, confirmar su planificación o cancelarla. Si la tarea está archivada, debe mostrarse un mensaje indicando que no se puede planificar.
- **Estados implicados**: `TAREA_ABIERTA` como estado de origen y `TAREAS_ABIERTA` como estado de salida.
- **Resultados posibles**:
  - Planificación realizada correctamente.
  - Planificación bloqueada porque la tarea está archivada.
  - Planificación cancelada por el docente.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](especificacion.puml) — interacción entre el docente y el sistema.
- [Wireframe](wireframes.puml) — representación de la interfaz de planificación de tareas.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>