<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`crearAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `crearAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `crearAsignatura()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `crearAsignatura()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearAsignatura/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario de creación | Asignatura ya existente |
|:-:|:-:|
| ![Wireframe de `crearAsignatura()` con el formulario para introducir los datos de la asignatura](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearAsignatura/wireframe.svg) | ![Wireframe de `crearAsignatura()` con el aviso de asignatura ya creada](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearAsignatura/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Crear una nueva `Asignatura` introduciendo su nombre y su cuatrimestre, y acceder a su información |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar guardar (asignatura ya existente) | Si el `Docente` introduce una asignatura que ya está creada, el sistema informa de que la asignatura ya existe y solicita modificar los datos. El `Docente` puede corregirlos y volver a solicitar el guardado. |
| Durante la introducción de datos (cancelación) | Si el `Docente` solicita cancelar la creación, el sistema no registra la asignatura y vuelve a `ASIGNATURAS_ABIERTA`, sin realizar cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el nombre y el cuatrimestre son obligatorios, porque son los atributos de `Asignatura` en el modelo del dominio. El sistema comprueba que la asignatura no esté creada previamente para evitar duplicados. [`editarAsignatura()`](../editarAsignatura/README.md) aplica la misma validación.
- **Entrada y salidas**: según el diagrama de contexto, se entra desde `ASIGNATURAS_ABIERTA` con el botón `Crear asignatura` del wireframe de [`accederAsignaturas()`](../accederAsignaturas/README.md). Si se crea, se pasa a `ASIGNATURA_ABIERTA` con la información de la nueva asignatura; si se cancela, se vuelve a `ASIGNATURAS_ABIERTA` sin cambios.
- **Correspondencia con el wireframe**: el formulario presenta el nombre como texto y el cuatrimestre como desplegable. Los botones `Guardar` y `Cancelar` corresponden a las transiciones `#green` y `#blue`, y el aviso en rojo a la transición `#red`, que vuelve a la introducción de datos.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `ASIGNATURAS_ABIERTA --> ASIGNATURA_ABIERTA : crearAsignatura()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura` (`nombreAsignatura`, `cuatrimestre`) y su relación con `Docente`
- [`accederAsignaturas()`](../accederAsignaturas/README.md) — listado de asignaturas desde el que se crea una nueva
- [`editarAsignatura()`](../editarAsignatura/README.md) — misma validación del nombre de la asignatura
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — glosario: la asignatura es una materia impartida en un cuatrimestre que se divide en sesiones y conlleva tareas docentes

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>