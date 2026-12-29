<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`terminarSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `terminarSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `terminarSesionClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `terminarSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/terminarSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmación de finalización | Acción bloqueada |
|:-:|:-:|
| ![Wireframe de `terminarSesionClase()` con confirmación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/terminarSesionClase/wireframe.svg) | ![Wireframe de `terminarSesionClase()` bloqueada](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/terminarSesionClase/wireframe-bloqueada.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Registrar la finalización de una sesión de clase en curso para que pase a estado `IMPARTIDA` |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` selecciona una sesión de clase y solicita terminarla desde `SESIONES_CLASE_ABIERTA`, o solicita terminarla desde `SESION_CLASE_ABIERTA`. |
| 2 | El sistema comprueba que la sesión está en estado `EN CURSO`, presenta sus datos junto con la advertencia de paso a `IMPARTIDA` y permite solicitar confirmar o cancelar la finalización. |
| 3 | `Docente` solicita confirmar la finalización. |
| 4 | El sistema presenta la confirmación de sesión impartida y vuelve al estado de origen (`SESIONES_CLASE_ABIERTA` con el listado actualizado o `SESION_CLASE_ABIERTA`). |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 2 (sesión no está en estado `EN CURSO`) | Si la sesión se encuentra en estado `PROGRAMADA`, `CANCELADA` o `IMPARTIDA`, el sistema presenta el mensaje de bloqueo («No se puede terminar la sesión de clase. Solo se puede terminar una sesión que esté en estado EN CURSO.») y permite solicitar continuar; al continuar, retorna al estado de origen sin cambios. |
| Paso 3 (cancelación explícita) | Si `Docente` solicita cancelar la finalización, el sistema no modifica el estado de la sesión y retorna al estado de origen (`SESIONES_CLASE_ABIERTA` o `SESION_CLASE_ABIERTA`). |

## Notas de diseño y trazabilidad

- **Correspondencia con el contexto**: modela los bucles `SESIONES_CLASE_ABIERTA --> SESIONES_CLASE_ABIERTA : terminarSesionClase()` y `SESION_CLASE_ABIERTA --> SESION_CLASE_ABIERTA : terminarSesionClase()` de ambos diagramas de contexto, preservando el estado de origen al terminar, bloquear o cancelar.
- **Transición de estado de `Sesión`**: corresponde a `EnCurso --> Impartida : terminarSesionClase()` en [estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml). Al ser `IMPARTIDA` un estado final, se incluye una confirmación intermedia (`#blue` para cancelar) y se bloquea la acción en cualquier otro estado (`#red`).
- **Actor `Tiempo` retirado**: tras la observación del profesor en la [reunión 01](../../../../docs/reuniones/reunion01.md) (00:58:48–01:04:14), la respuesta del cliente en el issue `#44` (*«informe al final»*) y la propuesta del issue `#58` (*«El tiempo ya no se encarga de `terminarSesionClase()`»*), se ha retirado la asociación con `Tiempo` en [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml), [`01-actores-casos-uso/README.md`](../../01-actores-casos-uso/README.md), [`RUP/README.md`](../../../README.md) y [`03-detalle-casos-uso/README.md`](../README.md). La finalización de la sesión queda bajo responsabilidad explícita del `Docente` (y `Admin`).
- **Correspondencia con el wireframe**: no se incluye barra de navegación global porque durante la confirmación solo se permite confirmar o cancelar la finalización. El aviso de error y su botón `[Continuar]` corresponden a la salida `#red` de `especificacion.puml`. No se añade pantalla intermedia de «Finalización cancelada»: el sistema devuelve directamente al estado de origen.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — bucles `terminarSesionClase()` en `SESIONES_CLASE_ABIERTA` y `SESION_CLASE_ABIERTA`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura`, `Sesión` y `Agenda`
- [Estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — `EnCurso --> Impartida : terminarSesionClase()`
- [Reunión 01](../../../../docs/reuniones/reunion01.md) — revisión del papel del actor `Tiempo` en sesiones de clase (00:58:48–01:04:14)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
