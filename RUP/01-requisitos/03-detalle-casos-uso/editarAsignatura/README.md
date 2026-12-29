<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`editarAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `editarAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `editarAsignatura()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `editarAsignatura()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAsignatura/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario de edición | Nombre ya usado |
|:-:|:-:|
| ![Wireframe de `editarAsignatura()` con los datos actuales de la asignatura](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAsignatura/wireframe.svg) | ![Wireframe de `editarAsignatura()` con el error de nombre ya usado por otra asignatura](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarAsignatura/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Modificar el nombre y el cuatrimestre de una `Asignatura` existente para mantener sus datos actualizados |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar guardar (dato obligatorio vacío) | Si falta el nombre o el cuatrimestre, el sistema presenta el mensaje del dato que falta y vuelve a la solicitud de datos, conservando lo introducido. |
| Al solicitar guardar (nombre ya usado) | Si el nombre introducido ya lo usa otra `Asignatura`, el sistema presenta el mensaje de que ya existe otra asignatura con ese nombre y vuelve a la solicitud de datos para corregirlo. |
| Durante la solicitud de datos (cancelación) | Si el `Docente` solicita cancelar, el sistema no aplica cambios y vuelve a `ASIGNATURA_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el nombre y el cuatrimestre son obligatorios, porque son los atributos de `Asignatura` en el modelo del dominio. Se aplica la misma validación que en [`crearAsignatura()`](../crearAsignatura/README.md): no puede haber dos asignaturas con el mismo nombre, sin contar la propia asignatura que se edita.
- **Edición sobre la asignatura abierta**: en el diagrama de contexto, `editarAsignatura()` es un bucle sobre `ASIGNATURA_ABIERTA`. Se lanza con el botón `Editar` del wireframe de [`accederAsignatura()`](../accederAsignatura/README.md) y, tanto si se guarda como si se cancela, se vuelve a la misma asignatura.
- **Correspondencia con el wireframe**: el formulario presenta los datos actuales de la asignatura en campos editables, con el nombre como texto y el cuatrimestre como desplegable. Los botones `Guardar` y `Cancelar` corresponden a las transiciones `#green` y `#blue`, y el aviso en rojo a la transición `#red`, que vuelve a la solicitud de datos.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `ASIGNATURA_ABIERTA --> ASIGNATURA_ABIERTA : editarAsignatura()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura` (`nombreAsignatura`, `cuatrimestre`) y su relación con `Docente`
- [`crearAsignatura()`](../crearAsignatura/README.md) — misma validación del nombre de la asignatura
- [`accederAsignatura()`](../accederAsignatura/README.md) — pantalla de la asignatura desde la que se edita
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — glosario: la asignatura es una materia impartida en un cuatrimestre que se divide en sesiones y conlleva tareas docentes

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>