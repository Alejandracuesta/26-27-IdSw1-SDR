<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarJornada()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarJornada()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarJornada()` (lote `L1`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `consultarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarJornada/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `consultarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarJornada/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar la `Jornada` del `Día` actual (hora de inicio y de fin) junto con lo que hay planificado dentro de ella |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita consultar jornada desde `SESION_INICIADA`. |
| 2 | El sistema presenta la Jornada del Día actual (fecha, tipo de Día, hora de inicio y hora de fin) y la planificación del Día dentro de ella. |
| 3 | El sistema permite solicitar `actualizarJornada()`, `terminarJornada()` o `abrirInicio()`, y permanece en `JORNADA_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 2 (consulta de solo lectura) | No hay flujo alternativo: el caso solo presenta información y no valida datos introducidos por el `Docente`. |

## Notas de diseño y trazabilidad

- **Solo lectura**: no hay camino `#red` ni cancelación, porque el `Docente` no introduce nada. Sigue el mismo patrón que `abrirInicio()` (`[*] --> [*]`).
- **Botones restringidos a las transiciones de `JORNADA_ABIERTA`**: los botones propios de la pantalla son `Actualizar jornada` y `Terminar jornada`. `abrirInicio()` se solicita con el botón `Inicio` de la cabecera común de la plantilla.
- **Alcance**: solo muestra el `Día` actual. Ver otros días es responsabilidad de `consultarDia()` y `consultarAgenda()`.
- **Reglas aplicadas**: todo se planifica dentro del horario de trabajo del profesor (`RN-04`) y las clases son fijas (`RN-03`), por eso la planificación se presenta dentro de la jornada.
- **Pendiente de confirmar con el grupo**: qué se muestra si el `Docente` todavía no ha definido su jornada para el día (`RF-03`).

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA --> JORNADA_ABIERTA : consultarJornada()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoTiempo.puml`](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) — catálogo de casos de uso del bloque `Tiempo`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Docente`, `Jornada` y `Día`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — horario de trabajo propio de cada profesor (`RF-03`, `06:40`), todo dentro de la jornada (`RN-04`, `07:12`) y clases fijas (`RN-03`, `07:23`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
