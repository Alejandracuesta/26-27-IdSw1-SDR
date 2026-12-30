<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`cancelarSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `cancelarSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `cancelarSesionClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de cancelarSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmación de cancelación | Estado no válido |
|:-:|:-:|
| ![Wireframe de confirmación de cancelarSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarSesionClase/wireframe-confirmacion.svg) | ![Wireframe de error de cancelarSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarSesionClase/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Cancelar una sesión de clase en estado `PROGRAMADA` que no va a impartirse o no ha podido impartirse. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al confirmar la cancelación (estado no válido) | Si la sesión de clase se encuentra en estado `IMPARTIDA` o `CANCELADA`, el sistema presenta un mensaje de error y retorna al estado de origen sin realizar cambios. |
| Durante la confirmación (cancelación de la operación) | Si el `Docente` solicita volver sin cancelar, el sistema no aplica cambios y retorna a `SESIONES_CLASE_ABIERTA` o `SESION_CLASE_ABIERTA`, según el estado de origen. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: únicamente se pueden cancelar sesiones de clase en estado `PROGRAMADA`. La cancelación puede realizarse antes, durante o después de su horario previsto, siempre que la sesión permanezca en dicho estado. Las sesiones en estado `IMPARTIDA` o `CANCELADA` no pueden cancelarse.
- **Navegabilidad**: `cancelarSesionClase()` puede ejecutarse desde el listado de sesiones, mediante [`consultarSesionesClase()`](../consultarSesionesClase/README.md), o desde la ficha individual, mediante [`consultarSesionClase()`](../consultarSesionClase/README.md). Al finalizar la operación, el sistema retorna al estado de origen.
- **Correspondencia con los wireframes**: la pantalla de confirmación presenta los datos de la sesión de clase y permite confirmar la cancelación o volver sin cancelar. El botón `Confirmar cancelación` da lugar a la transición `#green` si el estado es válido, el botón `Volver sin cancelar` corresponde a la transición `#blue` y el mensaje de error corresponde a la transición `#red` cuando la sesión está en estado `IMPARTIDA` o `CANCELADA`.
- **Alineación con el issue #84**: el ciclo de vida de la sesión de clase se simplifica a los estados `PROGRAMADA`, `IMPARTIDA` y `CANCELADA`. Las sesiones cuya hora prevista ha finalizado permanecen en estado `PROGRAMADA` hasta que el docente las marque como `IMPARTIDA` o `CANCELADA`. El caso de uso `impartirSesionClase()` únicamente está disponible desde `SESION_CLASE_ABIERTA`, mientras que `cancelarSesionClase()` puede ejecutarse desde el listado o desde la ficha individual.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `cancelarSesionClase()` desde `SESIONES_CLASE_ABIERTA` y `SESION_CLASE_ABIERTA`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`.
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad Sesión de clase.
- [Estados de Sesión](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — `PROGRAMADA --> CANCELADA : cancelarSesionClase()`.
- [`consultarSesionesClase()`](../consultarSesionesClase/README.md) — listado desde el que se puede cancelar una sesión.
- [`consultarSesionClase()`](../consultarSesionClase/README.md) — ficha individual desde la que se puede cancelar una sesión.
- [`impartirSesionClase()`](../impartirSesionClase/README.md) — transición de una sesión `PROGRAMADA` a `IMPARTIDA`.
- [Issue #44](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/44) — validación de las dudas y alternativas con el cliente.
- [Issue #84](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/84) — simplificación de los estados y casos de uso de Sesión.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>