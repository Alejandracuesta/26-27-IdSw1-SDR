<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarSesionClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `consultarSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Sesión `PROGRAMADA` | Sesión `IMPARTIDA` |
|:-:|:-:|
| ![Wireframe de `consultarSesionClase()` programada](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionClase/wireframe.svg) | ![Wireframe de `consultarSesionClase()` impartida](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarSesionClase/wireframe-impartida.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar el detalle de una sesión de clase concreta |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Notas de diseño y trazabilidad

- **Correspondencia con el contexto**: recoge las tres entradas hacia `SESION_CLASE_ABIERTA` en ambos diagramas de contexto: desde `SESIONES_CLASE_ABIERTA`, desde `AGENDA_ABIERTA` y desde `RECURSOS_ABIERTO` (esta última incorporada en el commit `e90ef78`).
- **Acciones habilitadas desde la ficha**: únicamente las transiciones que salen de `SESION_CLASE_ABIERTA`: `consultarSesionesClase()` (`[Sesiones de clase]`), `consultarAgenda()` (`[Agenda]`), `consultarRecursos()` (`[Ver recursos]`), `modificarSesionClase()` (`[Modificar]`), `impartirSesionClase()` (`[Impartir sesión]`) y `cancelarSesionClase()` (`[Cancelar sesión]`). No se incluye barra de navegación global porque no existen transiciones directas hacia inicio, tareas, perfil o cierre de sesión.
- **Acciones condicionales según el estado de la `Sesión`**: tanto `[Impartir sesión]` (`impartirSesionClase()`, habilitado únicamente desde `SESION_CLASE_ABIERTA`) como `[Cancelar sesión]` (`cancelarSesionClase()`) solo están disponibles en sesiones `PROGRAMADA`, conforme a [estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml), al debate `#83` y al issue `#84`. Sin estado `EN CURSO`, `cancelarSesionClase()` permite cancelar una sesión `PROGRAMADA` antes, durante o después de su hora prevista si no pudo darse (manteniendo el criterio de `#44` de no cancelar una sesión ya impartida). En sesiones `IMPARTIDA` o `CANCELADA` no se muestra ninguna de las dos acciones.
- **Decisión pendiente de validación**: restringir `modificarSesionClase()` únicamente a sesiones en estado `PROGRAMADA` y mantener el horario oficial en solo lectura está pendiente de validación con el cliente (véase issue `#59`). Mientras tanto, `[Modificar]` permanece disponible en ambas variantes del wireframe para mantenerse alineado con los diagramas de contexto vigentes.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — transiciones de entrada y salida de `SESION_CLASE_ABIERTA`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura`, `Sesión` y `Agenda`
- [Estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — estados `PROGRAMADA`, `CANCELADA` e `IMPARTIDA`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — requisito `RF-07` (tipo de clase y tipo de aula)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — requisitos `RF-31`, `RF-33` y `RN-09` (clases fijas, exámenes y seminarios)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
