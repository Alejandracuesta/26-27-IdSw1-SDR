<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarDocentes()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarDocentes()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarDocentes()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de consultarDocentes()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDocentes/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe del listado de docentes de consultarDocentes()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDocentes/consultarDocentes-wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Consultar el listado de docentes registrados en el sistema para acceder a su información y gestionar su eliminación. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la consulta del listado de docentes está disponible para el actor `Admin`. La operación es de consulta y no modifica los datos de los docentes registrados.
- **Navegabilidad**: `consultarDocentes()` se ejecuta desde `SESION_INICIADA` y permite acceder al estado `DOCENTES_ABIERTO`.
- **Gestión de docentes**: desde el listado se puede seleccionar un docente y solicitar su eliminación mediante [`eliminarDocente()`](../eliminarDocente/README.md).
- **Correspondencia con el wireframe**: el listado presenta una tabla con el nombre y el correo electrónico de cada docente, junto con un botón `Eliminar` por cada fila y un botón `Volver al inicio`. Estos botones permiten iniciar las operaciones posteriores desde el estado `DOCENTES_ABIERTO`.

## Referencias

- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — `SESION_INICIADA --> DOCENTES_ABIERTO : consultarDocentes()`.
- [Actores y casos de uso](../../01-actores-casos-uso/README.md) — catálogo de casos de uso del planificador docente.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Docente`.
- [`eliminarDocente()`](../eliminarDocente/README.md) — operación de eliminación de un docente seleccionado desde el listado.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>