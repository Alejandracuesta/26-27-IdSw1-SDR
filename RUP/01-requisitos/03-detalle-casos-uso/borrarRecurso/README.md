<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`borrarRecurso()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `borrarRecurso()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `borrarRecurso()` (lote `L3`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `borrarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/borrarRecurso/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmar borrado |
|:-:|
| ![Wireframe de `borrarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/borrarRecurso/wireframe.svg) |
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Quitar un recurso de una tarea o de una sesión de clase |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita borrar un Recurso desde `RECURSOS_ABIERTO` (después de seleccionarlo) o desde `RECURSO_ABIERTO`. |
| 2 | El sistema presenta la descripción y el tipo del Recurso, avisa de que se quitará de la Tarea o de la Sesión de clase y permite solicitar confirmar o cancelar el borrado. |
| 3 | `Docente` solicita confirmar el borrado. |
| 4 | El sistema presenta la confirmación de borrado y transiciona a `RECURSOS_ABIERTO`, con el listado actualizado. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (cancelación) | Si `Docente` solicita cancelar el borrado, el sistema no borra el Recurso y vuelve al estado de origen (`RECURSOS_ABIERTO` o `RECURSO_ABIERTO`), sin cambios. |

## Notas de diseño y trazabilidad

- **Dos entradas**: desde la lista (`RECURSOS_ABIERTO`, seleccionando el Recurso) y desde el Recurso abierto (`RECURSO_ABIERTO`). En los dos casos el borrado termina en `RECURSOS_ABIERTO`, y la cancelación vuelve al estado de origen.
- **Confirmación**: como en `borrarAsignatura()`, se pide confirmar antes de borrar porque no se puede deshacer.
- **Correspondencia con el wireframe**: los botones `[Confirmar borrado]` y `[Cancelar]` son los de la especificación, y el aviso es la advertencia de que el Recurso se quita de la Tarea o de la Sesión de clase.
- **Decisión pendiente**: en la discussion sobre el catálogo se propuso quitar `borrarRecurso()` y hacerlo desde `editarRecurso()` o `editarTarea()` (*«actualización disfrazada de borrado»*, [reunión 01](../../../../docs/reuniones/reunion01.md), 01:05:25). Si se aprueba, este detalle se retira.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `RECURSOS_ABIERTO --> RECURSOS_ABIERTO : borrarRecurso()` y `RECURSO_ABIERTO --> RECURSOS_ABIERTO : borrarRecurso()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Actividades`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L3`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Recurso` (`descripcion`, `tipo`), `Tarea tiene Recurso` y `Sesión necesita Recurso`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-09`: anotar los recursos que necesita una clase o tarea, con enlace a Drive si hace falta (`10:32` · `24:26`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
