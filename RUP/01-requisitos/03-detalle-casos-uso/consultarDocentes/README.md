<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarDocentes()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarDocentes()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarDocentes()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `consultarDocentes()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDocentes/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `consultarDocentes()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDocentes/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Consultar el listado de docentes registrados en el sistema. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Admin` solicita consultar los docentes desde `SESION_INICIADA`. |
| 2 | El sistema comprueba el resultado de la consulta. |
| 3 | El sistema presenta el listado de docentes registrados. |
| 4 | El sistema transiciona a `DOCENTES_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso `2` (`Error durante la consulta`) | Si se produce un error durante la consulta, el sistema presenta un mensaje de error y retorna a `SESION_INICIADA`. |
| Paso `3` (`Listado vacío`) | Si no existen docentes registrados, el sistema presenta un listado vacío y transiciona a `DOCENTES_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la consulta es una operación exclusiva del actor `Admin` y no modifica la información de los docentes registrados.
- **Correspondencia con el wireframe**: el listado permite visualizar los docentes registrados. Si la consulta devuelve un listado vacío, no se considera un error.
- **Cancelación**: no se contempla un flujo de cancelación explícita, puesto que la consulta no requiere introducir datos ni solicitar una confirmación intermedia.

## Referencias

- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — `SESION_INICIADA --> DOCENTES_ABIERTO : consultarDocentes()`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Docente`.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>