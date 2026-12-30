<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`borrarAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `borrarAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `borrarAsignatura()` (lote `L0`, estado: `✅ completado`).

<div align="center">

| ![Especificación de borrarAsignatura()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/borrarAsignatura/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmación de borrado | Error durante el borrado |
|:-:|:-:|
| ![Wireframe de confirmación de borrarAsignatura()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/borrarAsignatura/borrarAsignatura-wireframe-confirmacion.svg) | ![Wireframe de error de borrarAsignatura()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/borrarAsignatura/borrarAsignatura-wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Borrar una asignatura existente para mantener actualizado el listado de asignaturas del docente. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al confirmar el borrado (error durante la operación) | Si no se puede borrar la asignatura, el sistema presenta un mensaje de error y retorna a `ASIGNATURAS_ABIERTA` sin realizar cambios. |
| Durante la confirmación (cancelación de la operación) | Si el `Docente` solicita cancelar el borrado, el sistema no aplica cambios y retorna a `ASIGNATURAS_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el borrado de una asignatura requiere la confirmación explícita del `Docente`. Si se produce un error durante la operación, el listado de asignaturas permanece sin cambios.
- **Confirmación de borrado**: antes de ejecutar la operación, el sistema presenta la información de la asignatura seleccionada, incluyendo su nombre y cuatrimestre, y permite confirmar o cancelar el borrado.
- **Navegabilidad**: `borrarAsignatura()` puede ejecutarse desde el listado de asignaturas (`ASIGNATURAS_ABIERTA`) o desde la ficha individual de una asignatura (`ASIGNATURA_ABIERTA`). Al finalizar la operación, el sistema presenta nuevamente el listado de asignaturas.
- **Correspondencia con los wireframes**: la pantalla de confirmación presenta los datos de la asignatura seleccionada y permite confirmar o cancelar el borrado. El botón `Confirmar borrado` da lugar al camino de éxito `#green`, el botón `Cancelar` corresponde a la transición `#blue` y el mensaje de error corresponde a la transición `#red`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `borrarAsignatura()` desde `ASIGNATURAS_ABIERTA` y `ASIGNATURA_ABIERTA`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`.
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L0`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Asignatura` y su relación con `Docente`.
- [`accederAsignaturas()`](../accederAsignaturas/README.md) — listado de asignaturas desde el que se puede solicitar el borrado.
- [`accederAsignatura()`](../accederAsignatura/README.md) — ficha individual de la asignatura desde la que se puede solicitar el borrado.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>