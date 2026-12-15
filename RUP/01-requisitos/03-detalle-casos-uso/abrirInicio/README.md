<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`abrirInicio()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `abrirInicio()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Notas de diseño y trazabilidad](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `abrirInicio()` (lote `L0`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `abrirInicio()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirInicio/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Vista de `Docente` | Vista de `Admin` |
|:-:|:-:|
| ![Wireframe `Docente` de `abrirInicio()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirInicio/wireframe.svg) | ![Wireframe `Admin` de `abrirInicio()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirInicio/wireframe-admin.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Ir al panel principal de inicio (`SESION_INICIADA`) desde cualquier módulo de primer nivel, mostrando los accesos disponibles para el actor y el resumen operativo del día |
| **Tipo** | Primario, esencial |
| **Nivel** | Subfunción |

</div>

## Notas de diseño y trazabilidad

- **Correspondencia con los diagramas de contexto**: `abrirInicio()` modela el retorno hacia `SESION_INICIADA` desde `AGENDAS_ABIERTA`, `CALENDARIO_ACADEMICO_ABIERTO`, `ASIGNATURAS_ABIERTA`, `TAREAS_ABIERTA`, `JORNADA_ABIERTA` y `PERFIL_ABIERTO` (y además `DOCENTES_ABIERTO` en el diagrama de `Admin`). `SESION_INICIADA` es también el estado destino tras `iniciarSesion()` que extiende a `abrirInicio()`.
- **Botones restringidos a las transiciones de `SESION_INICIADA`**: siguiendo la regla de [`03-detalle-casos-uso/README.md`](../README.md), los wireframes solo incluyen botones para las transiciones salientes directas de `SESION_INICIADA`: `consultarAgendas()`, `consultarCalendarioAcademico()`, `accederAsignaturas()`, `abrirTareas()`, `consultarJornada()`, `abrirPerfil()` y `cerrarSesion()` para `Docente`, añadiendo `definirCalendarioAcademico()` y `consultarDocentes()` para `Admin`. Los listados del día y de tareas sin planificar son informativos de solo lectura.
- **Resumen del día, prioridades y avisos**: refleja los requisitos expresados por el cliente: consultar en orden la jornada de hoy combinando sesiones fijas y tareas de docencia o investigación (`RF-19`, `RF-26`, sesión 1 `02:56`), ver las tareas sin planificar ordenadas por prioridad (`RF-20`, `RF-21`, sesión 1 `16:42`) con fecha límite opcional (`RF-14`, sesión 2 `14:25`) y mostrar avisos de antigüedad sin alterar la prioridad (`RF-15`, `RN-10`, sesión 2 `13:55`).

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `AGENDAS_ABIERTA` / `CALENDARIO_ACADEMICO_ABIERTO` / `ASIGNATURAS_ABIERTA` / `TAREAS_ABIERTA` / `JORNADA_ABIERTA` / `PERFIL_ABIERTO --> SESION_INICIADA : abrirInicio()`, `SESION_CERRADA --> SESION_INICIADA : iniciarSesion() extends abrirInicio()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las transiciones de `Docente` y añade `DOCENTES_ABIERTO --> SESION_INICIADA : abrirInicio()`, `definirCalendarioAcademico()` y `consultarDocentes()`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L0` (lote de calibración)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades `Docente`, `CalendarioAcad`, `Día`, `Jornada`, `Sesión`, `Asignatura` y `Tarea`
- [Estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) y [Estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — estados reflejados en la planificación del día y en el listado de pendientes
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — visión diaria del planificador (`02:56`), tareas pendientes (`RF-19`, `RF-20`) y aviso de antigüedad (`RF-15`, `18:41`)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — modalidad docencia/investigación (`RF-26`, `17:35`), fecha límite opcional (`RF-14`, `14:25`) y carácter informativo del aviso (`RN-10`, `13:55`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
