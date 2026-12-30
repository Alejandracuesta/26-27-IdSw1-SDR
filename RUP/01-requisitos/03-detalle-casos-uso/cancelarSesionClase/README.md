<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-de-uso/README.md) · [Detalle](../README.md) [ **`cancelarSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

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

| Confirmación | Error |
|:-:|:-:|
| ![Wireframe de confirmación de cancelarSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarSesionClase/wireframe-confirmacion.svg) | ![Wireframe de error de cancelarSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarSesionClase/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` |
| **Objetivo** | Cancelar una sesión de clase programada que no ha podido impartirse. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El `Docente` solicita cancelar una sesión de clase desde `SESIONES_CLASE_ABIERTA` o `SESION_CLASE_ABIERTA`. |
| 2 | El sistema presenta la información de la sesión de clase y permite confirmar la cancelación o volver sin cancelar. |
| 3 | El `Docente` solicita confirmar la cancelación. |
| 4 | Si la sesión está en estado `PROGRAMADA`, el sistema presenta la sesión de clase en estado `CANCELADA`. |
| 5 | El sistema retorna al estado de origen, mostrando la sesión actualizada. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso `4` (Estado no válido) | Si la sesión está en estado `IMPARTIDA` o `CANCELADA`, el sistema presenta un mensaje de error y retorna al estado de origen sin realizar cambios. |
| Paso `3` (Cancelación de la operación) | Si el `Docente` solicita volver sin cancelar, el sistema retorna al estado de origen sin realizar cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**:
  - Únicamente se pueden cancelar sesiones de clase en estado `PROGRAMADA`.
  - La cancelación puede realizarse antes, durante o después de la hora prevista de la sesión, siempre que permanezca en estado `PROGRAMADA`.
  - Las sesiones en estado `IMPARTIDA` o `CANCELADA` no pueden cancelarse.
  - Las sesiones cuya hora prevista ha finalizado permanecen en estado `PROGRAMADA` hasta que el docente las marque como `IMPARTIDA` o `CANCELADA`.

- **Navegabilidad**: el caso de uso puede ejecutarse tanto desde el listado de sesiones (`SESIONES_CLASE_ABIERTA`) como desde la ficha individual (`SESION_CLASE_ABIERTA`). Al finalizar, se retorna al estado de origen.

- **Correspondencia con los wireframes**: se presenta una pantalla de confirmación de cancelación y una pantalla de error cuando el estado de la sesión no permite cancelarla.

- **Alineación con el issue #84**: se adapta el caso de uso al ciclo de vida simplificado de la sesión de clase. Se elimina el estado `EN CURSO` y se mantienen los estados `PROGRAMADA`, `IMPARTIDA` y `CANCELADA`. El caso de uso `impartirSesionClase()` únicamente está disponible desde `SESION_CLASE_ABIERTA`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `cancelarSesionClase()` desde `SESIONES_CLASE_ABIERTA` y `SESION_CLASE_ABIERTA`.
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque de Docencia.
- [Priorización de casos de uso](../../02-priorizar-casos-de-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad Sesión de clase.
- [Estados de Sesión](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — `PROGRAMADA --> CANCELADA : cancelarSesionClase()`.
- [Reunión 01 con el cliente](../../../../docs/reuniones/reunion01.md).
- [Issue #44 — Preparar y validar con el cliente las dudas y alternativas de reunion01](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/44).
- [Issue #84 — Simplificar estados y casos de uso de Sesión](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/84).

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>