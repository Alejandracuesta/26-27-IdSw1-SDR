<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`asignarRecurso()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `asignarRecurso()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `asignarRecurso()` (lote `L3`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `asignarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/asignarRecurso/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Asignar recurso a una tarea | Asignar recurso a una sesión de clase | Falta un dato |
|:-:|:-:|:-:|
| ![Wireframe de `asignarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/asignarRecurso/wireframe.svg) | ![Wireframe de `asignarRecurso()` desde una sesión de clase](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/asignarRecurso/wireframe-sesion.svg) | ![Wireframe de `asignarRecurso()` con un dato que falta](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/asignarRecurso/wireframe-error.svg) |
|  |  | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Añadir un recurso (documento, material o software) a una tarea o a una sesión de clase |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita asignar un Recurso desde `RECURSOS_ABIERTO`. |
| 2 | El sistema presenta la Tarea o la Sesión de clase, permite introducir la descripción, presenta la selección de tipo (documento, material o software) y permite solicitar asignar. |
| 3 | `Docente` introduce la descripción, selecciona el tipo y solicita asignar. |
| 4 | El sistema presenta el Recurso asignado a la Tarea o a la Sesión de clase y transiciona a `RECURSO_ABIERTO`, donde se puede seguir con `editarRecurso()`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (falta un dato) | Si falta la descripción o el tipo, el sistema presenta el mensaje del dato que falta y vuelve a la solicitud de datos, conservando lo introducido. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no asigna el Recurso y vuelve a `RECURSOS_ABIERTO`, sin cambios. |

## Notas de diseño y trazabilidad

- **Patrón crear → editar (C→U)**: como `crearTarea()`, al asignar se pasa a `RECURSO_ABIERTO` y desde ahí se cambia el Recurso con `editarRecurso()`.
- **Siempre de una Tarea o de una Sesión de clase**: el Recurso se crea ya unido a la Tarea o a la Sesión de clase desde la que se abrió la lista (`Tarea tiene Recurso`, `Sesión necesita Recurso`). No hay recursos sueltos.
- **Correspondencia con el wireframe**: los campos (`Descripción`, `Tipo`) y los botones (`Asignar`, `Cancelar`) son los de la especificación. El aviso en rojo corresponde a la transición `#red`.
- **Decisiones pendientes de validación**:
  - `RF-09` habla de un enlace a Drive, pero `Recurso` solo tiene `descripcion` y `tipo`. Por ahora el enlace va dentro de la descripción; si se quiere un campo propio, habría que añadir `enlace` al modelo.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `RECURSOS_ABIERTO --> RECURSO_ABIERTO : asignarRecurso()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Actividades`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L3`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Recurso` (`descripcion`, `tipo`), `Tarea tiene Recurso` y `Sesión necesita Recurso`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-09`: anotar los recursos que necesita una clase o tarea, con enlace a Drive si hace falta (`10:32` · `24:26`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
