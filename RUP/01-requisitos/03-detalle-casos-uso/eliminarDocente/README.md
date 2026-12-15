<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`eliminarDocente()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `eliminarDocente()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `eliminarDocente()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `eliminarDocente()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarDocente/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `eliminarDocente()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarDocente/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Eliminar un docente registrado en el sistema. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Admin` selecciona un docente y solicita su eliminación desde `DOCENTES_ABIERTO`. |
| 2 | El sistema presenta la información del docente y permite solicitar la confirmación o cancelación de la eliminación. |
| 3 | `Admin` solicita confirmar la eliminación. |
| 4 | El sistema realiza la eliminación y comprueba su resultado. |
| 5 | El sistema presenta la confirmación de eliminación. |
| 6 | El sistema retorna a `DOCENTES_ABIERTO` con el listado de docentes actualizado. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso `3` (`Cancelación explícita`) | Si `Admin` solicita cancelar la eliminación, el sistema no aplica cambios y retorna a `DOCENTES_ABIERTO`. |
| Paso `4` (`Error durante la eliminación`) | Si se produce un error durante la eliminación, el sistema presenta un mensaje de error y retorna a `DOCENTES_ABIERTO` sin aplicar cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la eliminación de un docente es una operación exclusiva del actor `Admin` y requiere una confirmación explícita antes de realizarse.
- **Correspondencia con el wireframe**: el sistema presenta la información del docente seleccionado y permite confirmar o cancelar su eliminación.
- **Tratamiento de errores**: si la eliminación no se realiza correctamente, el sistema presenta un mensaje de error y mantiene la información sin cambios.
- **Estado de salida**: tanto en el recorrido esperado como en los flujos de error y cancelación, el sistema retorna a `DOCENTES_ABIERTO`.

## Referencias

- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — `DOCENTES_ABIERTO --> DOCENTES_ABIERTO : eliminarDocente()`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Docente`.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>