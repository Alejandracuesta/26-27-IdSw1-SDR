<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarRecurso()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarRecurso()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarRecurso()` (lote `L3`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `consultarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarRecurso/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Recurso de una tarea |
|:-:|
| ![Wireframe de `consultarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarRecurso/wireframe.svg) |
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar la descripción y el tipo de un recurso de una tarea o de una sesión de clase |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` selecciona un Recurso de la lista y solicita consultarlo desde `RECURSOS_ABIERTO`. |
| 2 | El sistema muestra la Tarea o la Sesión de clase a la que pertenece el Recurso, su descripción y su tipo. |
| 3 | El sistema permite solicitar `editarRecurso()`, `borrarRecurso()` y `consultarRecursos()`, y transiciona a `RECURSO_ABIERTO`. |

### Flujos alternativos y excepciones

No tiene: no pide datos ni confirmación, así que no hay errores ni cancelación.

## Notas de diseño y trazabilidad

- **Patrón de apertura**: como `abrirPerfil()`, no hay condiciones ni salidas de error: solo se muestran los datos y se pasa a `RECURSO_ABIERTO`.
- **Recursos de tareas y de sesiones de clase**: a `RECURSOS_ABIERTO` se llega desde `TAREA_ABIERTA` y desde `SESION_CLASE_ABIERTA` (`consultarRecursos()`), así que el Recurso pertenece a una `Tarea` o a una `Sesión` de clase, como dice el modelo del dominio.
- **Correspondencia con el wireframe**: los botones son las transiciones que salen de `RECURSO_ABIERTO` en el diagrama de contexto: `[Editar recurso]` (`editarRecurso()`), `[Borrar recurso]` (`borrarRecurso()`) y `[Recursos]` (`consultarRecursos()`).
- **Decisiones pendientes de validación**:
  - `RF-09` habla de un enlace a Drive, pero `Recurso` solo tiene `descripcion` y `tipo`. Por ahora el enlace va dentro de la descripción; si se quiere un campo propio, habría que añadir `enlace` al modelo.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `RECURSOS_ABIERTO --> RECURSO_ABIERTO : consultarRecurso()` y salidas `editarRecurso()`, `borrarRecurso()` y `consultarRecursos()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Actividades`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L3`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Recurso` (`descripcion`, `tipo`), `Tarea tiene Recurso` y `Sesión necesita Recurso`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-09`: anotar los recursos que necesita una clase o tarea, con enlace a Drive si hace falta (`10:32` · `24:26`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
