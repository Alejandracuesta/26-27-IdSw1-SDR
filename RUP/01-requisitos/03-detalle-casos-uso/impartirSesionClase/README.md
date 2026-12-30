<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`impartirSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `impartirSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `impartirSesionClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `impartirSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/impartirSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| ![Wireframe de `impartirSesionClase()` con confirmación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/impartirSesionClase/wireframe.svg) |
|-|
| <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Marcar una sesión de clase `PROGRAMADA` como `IMPARTIDA` una vez se ha dado |
| **Precondición** | La `Sesión` está en estado `PROGRAMADA`. Si está `CANCELADA` o `IMPARTIDA`, la vista `SESION_CLASE_ABIERTA` no muestra el botón `[Impartir sesión]`, por lo que el caso de uso no se puede iniciar |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita marcar la sesión de clase como impartida desde `SESION_CLASE_ABIERTA`. |
| 2 | El sistema presenta los datos de la sesión junto con la advertencia de paso a `IMPARTIDA` y permite solicitar confirmar la impartición o cancelar. |
| 3 | `Docente` solicita confirmar la impartición. |
| 4 | El sistema presenta la confirmación de sesión impartida y vuelve a `SESION_CLASE_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (cancelación explícita) | Si `Docente` solicita cancelar, el sistema no modifica el estado de la sesión y retorna a `SESION_CLASE_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Sustitución de `terminarSesionClase()` y retirada de `EN CURSO`**: conforme al debate `#83` y al issue `#84`, se elimina el estado intermedio `EN CURSO` y el caso de uso automático `comenzarSesionClase()` (disparado por `Tiempo`), y se sustituye `terminarSesionClase()` por `impartirSesionClase()`. El actor `Tiempo` deja de intervenir en las sesiones de clase.
- **Sin rama de error ni pantalla de bloqueo en la especificación**: toda sesión nace en estado `PROGRAMADA` al crearse con `crearSesionClase()`, y cuando pasa a `CANCELADA` o `IMPARTIDA` la vista `SESION_CLASE_ABIERTA` deja de mostrar el botón `[Impartir sesión]` (mismo criterio que [`completarTarea()`](../completarTarea/README.md)). Por tanto, no hace falta rama `#red` ni comprobación de estado dentro del caso de uso: la restricción queda recogida como **precondición** en esta ficha y la especificación solo contempla confirmar (`#green`) y cancelar (`#blue`).
- **Correspondencia con el contexto**: modela únicamente el bucle `SESION_CLASE_ABIERTA --> SESION_CLASE_ABIERTA : impartirSesionClase()` de ambos diagramas de contexto (no se ofrece desde `SESIONES_CLASE_ABIERTA`, según lo acordado en el issue `#84`), preservando el estado de origen al confirmar o cancelar.
- **Transición de estado de `Sesión`**: corresponde a `Programada --> Impartida : impartirSesionClase()` en [estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml). Al ser `IMPARTIDA` un estado final, se incluye una confirmación intermedia (`#blue` para cancelar).
- **Interrupciones y sesiones sin marcar**: si una sesión se interrumpe y se retoma más tarde (`#44`), permanece en `PROGRAMADA` hasta que el docente la marque como `IMPARTIDA` (pudiendo ajustar `horaFin` con `modificarSesionClase()`). Las sesiones cuya hora ya pasó sin marcar quedan en `PROGRAMADA` («pendientes de marcar»).
- **Correspondencia con el wireframe**: no se incluye barra de navegación global porque durante la confirmación solo se permite confirmar o cancelar la impartición. No hay wireframe de acción bloqueada porque la especificación no tiene rama `#red`, ni pantalla intermedia de cancelación (el sistema devuelve directamente a `SESION_CLASE_ABIERTA`).
- **Validación pendiente con el cliente**: este flujo simplificado debe validarse con el cliente en la próxima sesión (junto con `#44`). En la propuesta previa del issue `#81` se valoró también exigir que la hora de inicio estuviera alcanzada y habilitar la entrada desde `SESIONES_CLASE_ABIERTA`; la especificación vigente sigue el alcance del issue `#84`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — bucle `impartirSesionClase()` en `SESION_CLASE_ABIERTA`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — misma transición
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Asignatura`, `Sesión` y `Agenda`
- [Estados de `Sesión`](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — `Programada --> Impartida : impartirSesionClase()`
- [`completarTarea()`](../completarTarea/README.md) — mismo criterio de precondición sin rama `#red`
- [Reunión 01](../../../../docs/reuniones/reunion01.md) — revisión del papel del actor `Tiempo` en sesiones de clase (01:00:25–01:05:10)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
