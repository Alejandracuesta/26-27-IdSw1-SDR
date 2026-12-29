<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`accederAsignaturas()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `accederAsignaturas()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `accederAsignaturas()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `accederAsignaturas()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignaturas/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `accederAsignaturas()` con el listado de asignaturas del docente](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignaturas/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframe.puml](wireframe.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Acceder al apartado de asignaturas para visualizar el listado de `Asignatura` disponibles |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

No se contemplan flujos alternativos ni excepciones: la [especificación](especificacion.puml) tiene un único camino, en el que el sistema presenta el apartado de asignaturas con el listado de asignaturas disponibles.

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el caso de uso solo presenta el listado de asignaturas. Consultar una asignatura concreta, crearla o borrarla son casos de uso distintos, a los que se llega desde este listado.
- **Entradas**: según el diagrama de contexto, se entra desde `SESION_INICIADA`, con el módulo `Asignaturas` del wireframe de [`abrirInicio()`](../abrirInicio/README.md), o desde `ASIGNATURA_ABIERTA`, con el botón `Asignaturas` del wireframe de [`accederAsignatura()`](../accederAsignatura/README.md). En ambos casos se llega a `ASIGNATURAS_ABIERTA`.
- **Correspondencia con el wireframe**: el listado muestra el nombre y el cuatrimestre de cada asignatura, que son los atributos de `Asignatura` en el modelo del dominio. Cada botón es una transición de salida de `ASIGNATURAS_ABIERTA` en el diagrama de contexto:
  - `Inicio` → [`abrirInicio()`](../abrirInicio/README.md), a `SESION_INICIADA`.
  - `Crear asignatura` → [`crearAsignatura()`](../crearAsignatura/README.md), a `ASIGNATURA_ABIERTA`.
  - `Acceder` → [`accederAsignatura()`](../accederAsignatura/README.md), a `ASIGNATURA_ABIERTA`.
  - `Borrar` → [`borrarAsignatura()`](../borrarAsignatura/README.md), que vuelve a `ASIGNATURAS_ABIERTA`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA --> ASIGNATURAS_ABIERTA : accederAsignaturas()` y `ASIGNATURA_ABIERTA --> ASIGNATURAS_ABIERTA : accederAsignaturas()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura` (`nombreAsignatura`, `cuatrimestre`) y su relación con `Docente`
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — glosario: la asignatura es una materia impartida en un cuatrimestre que se divide en sesiones y conlleva tareas docentes

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>