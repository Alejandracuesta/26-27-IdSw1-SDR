<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarCalendarioAcademico()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarCalendarioAcademico()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Notas de diseño y trazabilidad](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación del caso de uso `consultarCalendarioAcademico()` (lote `L1`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `consultarCalendarioAcademico()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` (`Admin` por generalización) |
| **Objetivo** | Consultar el calendario académico. |
| **Tipo** | Primario, esencial |
| **Nivel** | Subfunción |

</div>

## Notas de diseño y trazabilidad

- **Correspondencia con los diagramas de contexto**: acceso a `CALENDARIO_ACADEMICO_ABIERTO` desde `SESION_INICIADA` o `AGENDA_ABIERTA`.
- **Información presentada**: curso del `CalendarioAcademico`, fechas y su `tipoDia` (lectivo, no lectivo o festivo), conforme a `RF-01` y al modelo del dominio.
- **Alcance**: el sistema muestra el calendario académico sin modificarlo. No se modelan las operaciones posteriores ni flujos alternativos específicos. El prototipado queda fuera del alcance de esta revisión.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA` / `AGENDA_ABIERTA` --> `CALENDARIO_ACADEMICO_ABIERTO` : `consultarCalendarioAcademico()`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones de consulta.
- [`actoresCasosUsoTiempo.puml`](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) — bloque `Tiempo`, generalización `Admin` → `Docente`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Docente`, `CalendarioAcad` y `Día`.
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-01` — información del calendario académico.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>