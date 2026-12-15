<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`crearTarea()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `crearTarea()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `crearTarea()` (lote `L0`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `crearTarea()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearTarea/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Docencia, desde `TAREAS_ABIERTA` | Investigación, desde `TAREAS_ABIERTA` |
|:-:|:-:|
| ![Wireframe de `crearTarea()` de docencia desde el listado de tareas](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearTarea/wireframe.svg) | ![Wireframe de `crearTarea()` de investigación desde el listado de tareas](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearTarea/wireframe-investigacion.svg) |
| **Docencia, desde `ASIGNATURA_ABIERTA`** | **Dato no válido** |
| ![Wireframe de `crearTarea()` desde una asignatura](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearTarea/wireframe-asignatura.svg) | ![Wireframe de `crearTarea()` con un dato no válido](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearTarea/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` (con o sin perfil investigador) / `Admin` (hereda de `Docente`) |
| **Objetivo** | Crear una `Tarea` de docencia o de investigación con sus datos básicos, para poder planificarla después |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita crear Tarea desde `TAREAS_ABIERTA`, o crear Tarea de la Asignatura desde `ASIGNATURA_ABIERTA`. |
| 2 | El sistema presenta la solicitud de datos: título, descriptor corto, tiempo de ejecución, importancia, modalidad, tipo y fecha límite (opcional). La modalidad investigación solo se ofrece si el `Docente` tiene perfil investigador, y los tipos dependen de la modalidad (docencia: general, tutoría; investigación: general, investigación, proyecto, publicación). Si la modalidad es docencia, permite relacionar la Tarea con una Asignatura (opcional). Si se llega desde una Asignatura, presenta esa Asignatura y fija la modalidad en docencia. Cuando la Tarea tiene Asignatura, permite seleccionar el momento respecto a las clases de la Asignatura (antes, durante o después). |
| 3 | `Docente` introduce los datos y solicita crear. |
| 4 | El sistema crea la Tarea como `TAREA NO PLANIFICADA`, con la fecha de creación de hoy, y transiciona a `TAREA_ABIERTA`, donde se puede seguir con `editarTarea()`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (dato obligatorio vacío o no válido) | Si falta el título, el tiempo de ejecución, la importancia o la modalidad, si el tiempo de ejecución no es mayor que 0 o si la fecha límite es anterior a hoy, el sistema presenta el mensaje del dato que falla y vuelve a la solicitud de datos, conservando lo introducido. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no crea la Tarea y vuelve al estado de origen (`TAREAS_ABIERTA` o `ASIGNATURA_ABIERTA`). |

## Notas de diseño y trazabilidad

- **Patrón crear → editar (C→U)**: como en `pyCelda`, al crear se pasa a `TAREA_ABIERTA` y desde ahí se completa o cambia la Tarea con `editarTarea()`, `dividirTarea()` o `planificarTarea()`.
- **Datos obligatorios**: título, tiempo de ejecución e importancia son los datos que el cliente dijo que tiene toda tarea (`RF-11`, `RF-12`, `RF-13`); la modalidad es obligatoria para distinguir docencia e investigación (`RF-26`). La fecha límite es opcional (`RF-14`). La hora de comienzo no se pide aquí: se fija al planificar (`planificarTarea()`, `RF-29`).
- **Tareas de investigación**: no hay un actor `Investigador`: en el modelo v6 es el atributo `perfilInvestigador` del `Docente` (sesión 2, `17:35`, y validado en la sesión 3, `07:27`). Por eso el actor es el `Docente`, y la modalidad investigación solo aparece si tiene perfil investigador. Las tareas de investigación se crean desde `TAREAS_ABIERTA`, nunca desde una asignatura, y sus tipos son los del investigador: investigaciones, proyectos y publicaciones (`RF-25`).
- **Relación con una Asignatura**: la relación de `Tarea` con `Asignatura` y el atributo `momento` solo aplican si la modalidad es docencia (nota del diagrama de clases formal). Desde `TAREAS_ABIERTA`, una tarea de docencia puede relacionarse con una Asignatura de forma opcional; si no se elige ninguna, queda como tarea general sin asignatura (por ejemplo, responder correos). Desde `ASIGNATURA_ABIERTA`, la Asignatura y la modalidad docencia vienen fijadas. Las tareas de investigación nunca se relacionan con una Asignatura.
- **Momento**: indica cuándo se hace la tarea respecto a las clases de la Asignatura: antes (preparar una clase), durante (un examen o una práctica en el aula) o después (corregir). Solo se pide si la Tarea tiene Asignatura (`RF-08`, sesión 1, `08:24`).
- **Estado inicial**: toda tarea nueva empieza como `TAREA NO PLANIFICADA` dentro de `TAREA ACTIVA` ([estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml)).
- **Correspondencia con el wireframe**: los campos y los botones (`Crear`, `Cancelar`) son los de la especificación. El aviso en rojo corresponde a la transición `#red`, que vuelve a la solicitud de datos.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `TAREAS_ABIERTA --> TAREA_ABIERTA : crearTarea()` y `ASIGNATURA_ABIERTA --> TAREA_ABIERTA : crearTarea()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoTareas.puml`](../../01-actores-casos-uso/actoresCasosUsoTareas.puml) — catálogo de casos de uso del bloque `Tareas`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L0`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Tarea` (atributos) y su relación con `Asignatura`
- [Estados de `Tarea`](../../../00-modelo-del-dominio/estados-entidades/tarea.puml) — `[*] --> TAREA ACTIVA (TAREA NO PLANIFICADA) : crearTarea()`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — tarea relacionada con una clase antes, durante o después (`RF-08`, `08:24`), tipos de tarea (`RF-10`, `03:44`), título y descripción (`RF-11`, `19:26`), tiempo estimado (`RF-12`, `17:14`) e importancia (`RF-13`, `19:06`)
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — fecha límite opcional (`RF-14`, `14:35`), tareas de proyectos, investigaciones y publicaciones (`RF-25`, `00:45`), docencia o investigación (`RF-26`, `17:35`) y preparar examen como tarea (`RF-31`, `09:25`)
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — el cliente valida el investigador como atributo del `Docente` y el tipo de tarea para distinguir docencia e investigación (`07:27`, `07:45`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
