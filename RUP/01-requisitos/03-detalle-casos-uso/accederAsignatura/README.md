<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`accederAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `accederAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `accederAsignatura()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `accederAsignatura()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignatura/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `accederAsignatura()` con los datos de la asignatura y sus listados de sesiones de clase y tareas](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignatura/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframe.puml](wireframe.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Acceder a una `Asignatura` concreta para visualizar su información, sus sesiones de clase y sus tareas |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

No se contemplan flujos alternativos ni excepciones: la [especificación](especificacion.puml) tiene un único camino, en el que el sistema presenta la información de la asignatura seleccionada junto con sus sesiones de clase y sus tareas.

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el caso de uso solo presenta la asignatura. Editarla, borrarla, crear una tarea o abrir una sesión de clase o una tarea son casos de uso distintos, a los que se llega desde esta pantalla.
- **Entradas**: según el diagrama de contexto, se entra desde `ASIGNATURAS_ABIERTA`, con el botón `Acceder` del wireframe de [`accederAsignaturas()`](../accederAsignaturas/README.md), o desde `SESIONES_CLASE_ABIERTA`. En ambos casos se llega a `ASIGNATURA_ABIERTA`.
- **Contenido de la pantalla**:
  - **Datos de la asignatura**: nombre y cuatrimestre, que son los atributos de `Asignatura` en el modelo del dominio.
  - **Sesiones de clase**: las sesiones en las que *se divide* la asignatura, con su fecha, horario, tipo, aula y estado.
  - **Tareas**: las tareas que *conlleva* la asignatura, con su momento respecto a las clases (antes, durante o después), tiempo estimado, importancia y estado.
- **Correspondencia con el wireframe**: cada botón es una transición de salida de `ASIGNATURA_ABIERTA` en el diagrama de contexto:
  - `Asignaturas` → [`accederAsignaturas()`](../accederAsignaturas/README.md), a `ASIGNATURAS_ABIERTA`.
  - `Editar` → [`editarAsignatura()`](../editarAsignatura/README.md), que vuelve a `ASIGNATURA_ABIERTA`.
  - `Borrar` → [`borrarAsignatura()`](../borrarAsignatura/README.md), a `ASIGNATURAS_ABIERTA`.
  - `Ver todas las sesiones` → `consultarSesionesClase()`, a `SESIONES_CLASE_ABIERTA`.
  - `Abrir` de una sesión de clase → `consultarSesionClase()`, a `SESION_CLASE_ABIERTA`.
  - `Crear tarea` → [`crearTarea()`](../crearTarea/README.md), a `TAREA_ABIERTA`.
  - `Abrir` de una tarea → `abrirTarea()`, a `TAREA_ABIERTA`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `ASIGNATURAS_ABIERTA --> ASIGNATURA_ABIERTA : accederAsignatura()` y `SESIONES_CLASE_ABIERTA --> ASIGNATURA_ABIERTA : accederAsignatura()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura` (`nombreAsignatura`, `cuatrimestre`) y sus relaciones *se divide en* `Sesión` y *conlleva* `Tarea`
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — glosario: la asignatura es una materia impartida en un cuatrimestre que se divide en sesiones y conlleva tareas docentes

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>