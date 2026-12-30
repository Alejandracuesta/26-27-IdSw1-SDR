<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`alertarTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `alertarTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `alertarTarea()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `alertarTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/alertarTarea/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Resultado visible para el `Docente`: aviso de antigüedad |
|:-:|
| ![Aviso de una tarea no terminada desde hace 30 días](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/alertarTarea/wireframe.svg) |
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Tiempo` (el aviso lo ve el `Docente`) |
| **Objetivo** | Avisar al docente de una tarea no terminada cuando cumple 7, 30, 90 o 180 días, sin cambiar nada de la tarea |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | Una Tarea en `TAREA NO TERMINADA` alcanza una antigüedad de 7, 30, 90 o 180 días, y el `Tiempo` solicita alertar la Tarea. |
| 2 | El sistema presenta al `Docente` el aviso de Tarea pendiente, con el título, la fecha de creación y la antigüedad de la Tarea, y permite solicitar cerrar el aviso. |
| 3 | La Tarea sigue en `TAREA NO TERMINADA`, sin cambios de prioridad, planificación ni estado. |

### Flujos alternativos y excepciones

No tiene: el caso de uso solo se lanza cuando una tarea no terminada cumple uno de los plazos, y no pide datos ni confirmación.

## Notas de diseño y trazabilidad

- **Actor `Tiempo`, sin contexto**: el `Tiempo` no navega por pantallas, así que la entrada y la salida son el estado de la propia Tarea (`TAREA NO TERMINADA`), del [diagrama de estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml).
- **Un aviso por tarea y plazo**: el caso de uso se lanza para cada Tarea cuando cumple 7, 30, 90 o 180 días. Si ninguna los cumple, no se lanza; por eso no hay rama de «sin tareas».
- **Solo avisa**: no cambia la prioridad, la planificación ni el estado de la Tarea (`RN-10`).
- **Wireframe del resultado**: el `Tiempo` no tiene interfaz, pero el aviso es algo observable para el `Docente`. Por eso el wireframe muestra el resultado y no una pantalla del actor. Su único botón, `[Cerrar aviso]`, es el de la especificación.
- **Decisiones pendientes de validación**:
  - La antigüedad se cuenta desde `fechaCreacion`, el único dato de fecha de `Tarea` en el modelo. Si se quiere contar desde que la tarea pasó a no terminada, habría que añadir ese dato al modelo.
  - Después de los 180 días no se vuelve a avisar.

## Referencias

- [Diagrama de estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — `TAREA NO TERMINADA --> TAREA NO TERMINADA : alertarTarea()`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — `Tiempo` asociado a `alertarTarea()`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — atributo `fechaCreacion` de `Tarea`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-15`: avisar de las tareas que llevan mucho tiempo sin hacerse (`18:41`)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — `RN-10`: el aviso de antigüedad no cambia la prioridad, solo informa (`13:55`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
