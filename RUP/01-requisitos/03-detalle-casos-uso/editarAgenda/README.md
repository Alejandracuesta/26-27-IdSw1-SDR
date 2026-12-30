<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`editarAgenda()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `editarAgenda()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `editarAgenda()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de editarAgenda()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAgenda/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario de edición | Datos no válidos |
|:-:|:-:|
| ![Wireframe de editarAgenda() con los datos actuales de la agenda](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAgenda/editarAgenda-wireframe.svg) | ![Wireframe de editarAgenda() con mensaje de error por datos no válidos](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAgenda/editarAgenda-wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Modificar la fecha y el tipo de vista de la agenda para adaptar su visualización a las necesidades del docente. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar guardar (fecha no válida) | Si la fecha introducida no es válida, el sistema presenta un mensaje de error y vuelve al formulario de edición, conservando los datos introducidos. |
| Al solicitar guardar (vista no válida) | Si la vista seleccionada no es válida, el sistema presenta un mensaje de error y vuelve al formulario de edición, conservando los datos introducidos. |
| Durante la solicitud de datos (cancelación) | Si el `Docente` solicita cancelar la edición, el sistema no aplica cambios y retorna a `AGENDA_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la fecha y el tipo de vista son obligatorios. La fecha debe ser válida y la vista debe corresponder a una de las opciones disponibles: día o semana.
- **Edición sobre la agenda abierta**: en el diagrama de contexto, `editarAgenda()` es un bucle sobre `AGENDA_ABIERTA`. Tanto si se guardan los cambios como si se cancela la edición, el sistema retorna al mismo estado.
- **Tratamiento de errores**: si alguno de los datos introducidos no es válido, el sistema presenta un mensaje de error y conserva los datos introducidos para permitir su corrección.
- **Correspondencia con los wireframes**: el formulario presenta los datos actuales de la agenda mediante un campo editable para la fecha y un desplegable para seleccionar el tipo de vista. Los botones `Guardar` y `Cancelar` corresponden a las transiciones `#green` y `#blue`, respectivamente, mientras que el mensaje de error corresponde a la transición `#red`, que vuelve al formulario de edición.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `AGENDA_ABIERTA --> AGENDA_ABIERTA : editarAgenda()`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`.
- [Actores y casos de uso](../../01-actores-casos-uso/README.md) — catálogo de casos de uso del planificador docente.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Agenda`.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>