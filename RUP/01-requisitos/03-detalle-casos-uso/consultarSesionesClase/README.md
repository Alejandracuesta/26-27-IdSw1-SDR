<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarSesionesClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarSesionesClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarSesionesClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `consultarSesionesClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionesClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Listado con sesiones | Asignatura sin sesiones |
|:-:|:-:|
| ![Wireframe de `consultarSesionesClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionesClase/wireframe.svg) | ![Wireframe de `consultarSesionesClase()` sin sesiones](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionesClase/wireframe-sinSesiones.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar el listado de sesiones de clase de una asignatura concreta |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Notas de diseño y trazabilidad

- **Correspondencia con el contexto**: modela las transiciones `ASIGNATURA_ABIERTA --> SESIONES_CLASE_ABIERTA : consultarSesionesClase()` y `SESION_CLASE_ABIERTA --> SESIONES_CLASE_ABIERTA : consultarSesionesClase()` de ambos diagramas de contexto.
- **Acciones habilitadas desde el listado**: únicamente las transiciones que salen de `SESIONES_CLASE_ABIERTA` en los diagramas de contexto: `accederAsignatura()` (`[Volver a asignatura]`), `crearSesionClase()` (`[Crear sesión]`), `consultarSesionClase()` (`[Abrir]`) y `cancelarSesionClase()` (`[Cancelar]`). `impartirSesionClase()` se habilita únicamente desde `SESION_CLASE_ABIERTA` (issue `#84`), por lo que el docente debe pulsar `[Abrir]` para marcar una sesión como impartida. No se incluye una barra de navegación global porque no existen salidas directas hacia inicio, agenda, tareas, perfil o cierre de sesión.
- **Visibilidad condicional según el estado de la `Sesión`**: de acuerdo con [estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml), el debate `#83` y el issue `#84` (sin estado `EN CURSO`), `[Cancelar]` solo aparece en sesiones `PROGRAMADA` (antes, durante o después de su hora prevista si no pudo darse, respetando `#44`: no se cancela una sesión ya impartida). Las sesiones cuya hora ya pasó y nadie ha marcado permanecen en `PROGRAMADA` («pendientes de marcar»).
- **Atributos mostrados**: la fecha procede de la asociación de `Sesión` con `Agenda`, el horario (`horaInicio`, `horaFin`), `tipo` y `tipoAula` provienen de `Sesión`, y el estado procede de su máquina de estados (`PROGRAMADA`, `CANCELADA`, `IMPARTIDA`).

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `ASIGNATURA_ABIERTA --> SESIONES_CLASE_ABIERTA` y `SESION_CLASE_ABIERTA --> SESIONES_CLASE_ABIERTA`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura`, `Sesión` y `Agenda`
- [Estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — estados `PROGRAMADA`, `CANCELADA` e `IMPARTIDA`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — requisitos `RF-04` y `RF-07` (horario, tipo de clase y tipo de aula)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — requisitos `RF-31`, `RF-33` y `RN-11` (exámenes, seminarios y días no lectivos)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
