<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`eliminarDocente()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `eliminarDocente()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `eliminarDocente()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de eliminarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarDocente/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmación de eliminación | Error durante la eliminación |
|:-:|:-:|
| ![Wireframe de confirmación de eliminarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarDocente/eliminarDocente-wireframe-confirmacion.svg) | ![Wireframe de error de eliminarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarDocente/eliminarDocente-wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Eliminar un docente registrado en el sistema para mantener actualizado el listado de docentes. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al confirmar la eliminación (error durante la operación) | Si no se puede eliminar el docente, el sistema presenta un mensaje de error y retorna a `DOCENTES_ABIERTO` sin realizar cambios. |
| Durante la confirmación (cancelación de la operación) | Si el `Admin` solicita cancelar la eliminación, el sistema no aplica cambios y retorna a `DOCENTES_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la eliminación de un docente requiere la confirmación explícita del `Admin`. Si se produce un error durante la operación, el listado de docentes permanece sin cambios.
- **Confirmación de eliminación**: antes de ejecutar la operación, el sistema presenta el nombre y el correo electrónico del docente seleccionado, permitiendo confirmar o cancelar su eliminación.
- **Navegabilidad**: `eliminarDocente()` se ejecuta desde `DOCENTES_ABIERTO`, mediante el botón `Eliminar` del listado presentado en [`consultarDocentes()`](../consultarDocentes/README.md). Tanto si se completa la eliminación como si se produce un error o se cancela la operación, el sistema retorna al listado de docentes.
- **Correspondencia con los wireframes**: la pantalla de confirmación presenta los datos del docente y permite confirmar o cancelar la eliminación. El botón `Confirmar eliminación` corresponde al camino de éxito `#green`, el botón `Cancelar` a la transición `#blue` y el mensaje de error a la transición `#red`.

## Referencias

- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — `DOCENTES_ABIERTO --> DOCENTES_ABIERTO : eliminarDocente()`.
- [Actores y casos de uso](../../01-actores-casos-uso/README.md) — catálogo de casos de uso del planificador docente.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Docente`.
- [`consultarDocentes()`](../consultarDocentes/README.md) — listado desde el que se selecciona el docente que se desea eliminar.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>