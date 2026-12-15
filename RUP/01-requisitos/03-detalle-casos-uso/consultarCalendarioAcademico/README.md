<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarCalendarioAcademico()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarCalendarioAcademico()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarCalendarioAcademico()` (lote `L1`, estado: `✅ completado`).

> [!NOTE]
> Fuentes preparados para revisión. Exportación a SVG y comprobación visual pendientes de ejecutar con PlantUML.

<div align="center">

| ![Especificación de `consultarCalendarioAcademico()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Vista de `Docente` | Vista de `Admin` |
|:-:|:-:|
| ![Calendario académico, vista Docente](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/wireframe.svg) | ![Calendario académico, vista Admin](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/wireframe-admin.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

<div align="center">

| Calendario no definido |
|:-:|
| ![Calendario no definido, ambos actores](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/wireframe-sin-calendario.svg) |
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

<div align="center">

| Calendario sin días (`Docente`) | Calendario sin días (`Admin`) |
|:-:|:-:|
| ![Calendario sin días, vista Docente](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/wireframe-sin-dias.svg) | ![Calendario sin días, vista Admin](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/wireframe-sin-dias-admin.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar el curso del `CalendarioAcad` y las fechas y tipos de los días que lo componen, sin modificar su información. |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El `Docente` solicita consultar el calendario académico desde `SESION_INICIADA` o `DIA_ABIERTO`. |
| 2 | El sistema comprueba si existe un `CalendarioAcad` con días disponibles. |
| 3 | El sistema presenta el curso y muestra las fechas y tipos de `Día` (lectivo, no lectivo o festivo) en orden cronológico y su significado. |
| 4 | El sistema permite solicitar `consultarDia()` de un día mostrado y `abrirInicio()`. Si el actor es `Admin`, también permite solicitar `actualizarCalendarioAcademico()`. La consulta finaliza en `CALENDARIO_ACADEMICO_ABIERTO`, sin cambios. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso `2` (`Calendario no definido`) | Si no existe `CalendarioAcad`, el sistema presenta el mensaje «No hay un calendario académico definido». No muestra días ni permite consultarlos o actualizar un calendario inexistente. Permite solicitar `abrirInicio()` y finaliza en `CALENDARIO_ACADEMICO_ABIERTO`, sin cambios. |
| Paso `2` (`Calendario sin días`) | Si existe `CalendarioAcad` pero no contiene días disponibles, el sistema muestra el curso y el mensaje «El calendario académico no tiene días disponibles». Permite solicitar `abrirInicio()` y, solo para `Admin`, `actualizarCalendarioAcademico()`. Finaliza en `CALENDARIO_ACADEMICO_ABIERTO`, sin cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: `RF-01` exige guardar la clasificación de cada día; `RF-05`, `RN-01C` y `RN-02C` distinguen las restricciones de los días festivos y no lectivos. Esta consulta refleja la clasificación existente; no modifica días, tareas ni sesiones.
- **Estados implicados**: `SESION_INICIADA` y `DIA_ABIERTO` como orígenes; `CALENDARIO_ACADEMICO_ABIERTO` como salida tanto en éxito como en ausencia de datos.
- **Correspondencia con el wireframe**: las únicas acciones ofrecidas corresponden a las transiciones salientes directas del estado destino. `actualizarCalendarioAcademico()` solo aparece para `Admin` si existe un calendario; `consultarDia()` solo se ofrece para fechas disponibles. `definirCalendarioAcademico()` se solicita desde `SESION_INICIADA` y no desde esta pantalla.
- **Decisiones de diseño pendientes de validación**: se propone un listado cronológico de fechas (sin selector de curso ni operaciones de filtrado), y mantener el estado de destino con un mensaje cuando no haya calendario o días. Los diagramas no definen explícitamente el tratamiento de datos ausentes ni el formato visual. Las fechas y tipos de los wireframes son ilustrativos. No hay confirmación intermedia, por lo que no se modela cancelación explícita. Los fallos técnicos de acceso a datos no se especifican en los requisitos revisados.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA` / `DIA_ABIERTO` --> `CALENDARIO_ACADEMICO_ABIERTO` : `consultarCalendarioAcademico()`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones y salida adicional `actualizarCalendarioAcademico()`.
- [`actoresCasosUsoTiempo.puml`](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) — bloque `Tiempo`, generalización `Admin` → `Docente`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Docente`, `CalendarioAcad` y `Día`.
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-01`, `RF-05`, `RN-01C`, `RN-02C` (01:29–05:17).
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — carga del calendario a cargo de `Admin` (03:16).

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
