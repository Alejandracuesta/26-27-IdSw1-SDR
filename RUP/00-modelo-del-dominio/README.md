<div align="right">

<sub>[Inicio](../../README.md) · [Estructura](../../ESTRUCTURA.md) · [RUP](../README.md) [ **Modelo del dominio** · [Actores y casos de uso](../01-requisitos/01-actores-casos-uso/README.md) · [Priorización](../01-requisitos/02-priorizar-casos-uso/README.md) · [Detalle](../01-requisitos/03-detalle-casos-uso/README.md) ] · [Documentación](../../docs/README.md)</sub>

</div>

# Modelo del dominio

<div align="center">

**[Diagrama de clases](#diagrama-de-clases-v7)** &nbsp;·&nbsp; **[Diagrama de clases formal](#diagrama-de-clases-formal-v7)** &nbsp;·&nbsp; **[Un día del docente](#un-día-del-docente)** &nbsp;·&nbsp; **[Bloques y entidades](#bloques-y-entidades)** &nbsp;·&nbsp; **[Estados de entidades](#diagramas-de-estados-de-entidades)** &nbsp;·&nbsp; **[Decisiones y evolución](#decisiones-y-evolución)**

</div>

Representación conceptual del dominio del **Planificador docente** (vocabulario común, entidades, atributos y relaciones), independiente de la implementación tecnológica.

El modelo vigente (**v7**) está en dos versiones con las mismas clases y relaciones: una sin atributos, para ver la estructura de un vistazo, y otra formal con todos los atributos. Cada relación lleva su sentido de lectura (`▶`): *Docente consulta Agenda*, *Tarea se planifica en Agenda*…

## Diagrama de clases (v7)

Solo las clases y sus relaciones, sin atributos.

<div align="center">

![Diagrama de clases v7](../../images/RUP/00-modelo-del-dominio/diagramaDeClases.svg)

<sub>Código fuente: [diagramaDeClases.puml](diagramaDeClases.puml)</sub>

</div>

## Diagrama de clases formal (v7)

Todas las clases con sus atributos.

<div align="center">

![Diagrama de clases formal v7](../../images/RUP/00-modelo-del-dominio/diagramaDeClasesFormal.svg)

<sub>Código fuente: [diagramaDeClasesFormal.puml](diagramaDeClasesFormal.puml)</sub>

</div>

## Un día del docente

Diagrama de secuencia de un día normal del docente con el planificador, contado con las palabras del cliente.

<div align="center">

![Diagrama de secuencia de un día normal del docente](../../images/RUP/00-modelo-del-dominio/diaDelDocente.svg)

<sub>Código fuente: [diaDelDocente.puml](diaDelDocente.puml)</sub>

</div>

## Bloques y entidades

El modelo **v7** organiza las entidades del sistema en **tres bloques**:

| Bloque | Entidades | Qué modela |
|-|-|-|
| **Perfil y Tiempo** | `Docente`, `Agenda`, `CalendarioAcademico`, `Jornada` | El perfil del profesor (incluyendo si tiene perfil investigador o rol de administrador), su jornada laboral diaria, el calendario académico con el tipo de cada fecha (`festivo`, `no lectivo`, `lectivo`) y su agenda, que reúne sus días (vista de `día` o `semana`). |
| **Docencia** | `Asignatura`, `Sesión` | Las asignaturas que imparte en un cuatrimestre y sus sesiones (`teórica`, `práctica`, `examen`) con horario y tipo de aula (`proyector`, `ordenadores`, `laboratorio`). |
| **Actividades** | `Tarea`, `Recurso` | Toda actividad planificable (de modalidad `docencia` o `investigación`), su división en subtareas (`se divide en`), sus dependencias de orden (`precede a`) y los recursos asociados (`documento`, `material`, `software`). |

> [!NOTE]
> El atributo `momento` (`antes`, `durante`, `después`) y la relación de `Tarea` con `Asignatura` solo aplican cuando `modalidad = docencia`.

## Diagramas de estados de entidades

Entidades del dominio cuyo ciclo de vida cambia a lo largo del tiempo:

<div align="center">

| Estados de `Sesión` | Estados de `Tarea` |
|:-:|:-:|
| ![Diagrama de estados de Sesión](../../images/RUP/00-modelo-del-dominio/estados-entidades/sesion.svg) | ![Diagrama de estados de Tarea](../../images/RUP/00-modelo-del-dominio/estados-entidades/tarea.svg) |
| <sub>Código fuente: [estados-entidades/sesion.puml](estados-entidades/sesion.puml)</sub> | <sub>Código fuente: [estados-entidades/tarea.puml](estados-entidades/tarea.puml)</sub> |

</div>

| Entidad | Estados modelados |
|-|-|
| **`Sesión`** (de clase) | `PROGRAMADA` · `IMPARTIDA` · `CANCELADA` |
| **`Tarea`** | `TAREA ACTIVA` (`TAREA NO PLANIFICADA` · `TAREA PLANIFICADA` · `EN CURSO` · `TAREA NO TERMINADA`) · `TAREA COMPLETADA` · `TAREA ARCHIVADA` |

## Decisiones y evolución

### Decisiones clave reflejadas en el modelo

- **Integración del investigador en `Docente` (v6)**: en lugar de mantener una clase `Investigador` separada con jerarquía propia para proyectos/publicaciones/investigaciones, la versión v6 consolida el perfil en `Docente` (`perfilInvestigador : sí, no`, `sexenio`, `investigacionesEnCurso`, `administrador : sí, no`) y distingue el trabajo en `Tarea` mediante `modalidad` (`docencia` / `investigación`) y `tipo` (`general`, `tutoría`, `investigación`, `proyecto`, `publicación`). Coincide con la petición del cliente en la [sesión 2](../../docs/sesiones/sesion02.md) (17:35).
- **Planificación directa de `Tarea` y `Sesión` (v6)**: se elimina la entidad intermedia `Hueco` y su diagrama de estados, sin perder el control de `horaComienzo` y `tiempoEjecucion`.
- **Sin la clase `Día` (v7)**: un día es una fecha, no una entidad que se crea o se borra ([reunión 01](../../docs/reuniones/reunion01.md), 00:42:12–00:49:30). El tipo de día (`tipoDia`: `festivo`, `no lectivo`, `lectivo`) pasa a `CalendarioAcademico`, y la `Agenda` (calendario personal del docente) reúne sus días: en ella se planifican las `Tarea` y se programan las `Sesión`.
- **Nombres sin abreviaturas ni alias (v7)**: `CalendarioAcademico` en lugar de `Calendario Acad.`, *package* `Actividades` en lugar de `Tarea` (para no confundirlo con la clase), relaciones con el texto completo y sentido de lectura en lugar de flechas ([reunión 01](../../docs/reuniones/reunion01.md), 00:20:00–00:30:10).
- **Subtareas y precedencias sobre la misma entidad (`Tarea`)**: una `Tarea` puede dividirse en subtareas (`se divide en`) sin jerarquía separada y declarar dependencias secuenciales (`precede a`).
- **Simplificación de estados de `Sesión` (sin `EN CURSO`)**: se elimina el estado intermedio `EN CURSO` y el caso de uso automático `comenzarSesionClase()` (disparado por `Tiempo`), y se sustituye `terminarSesionClase()` por `impartirSesionClase()`. Una sesión `PROGRAMADA` pasa directamente a `IMPARTIDA` o `CANCELADA` por acción del `Docente` (o a `CANCELADA` en días no lectivos); si se interrumpe, permanece en `PROGRAMADA` hasta que el docente la marque como `IMPARTIDA` (pudiendo ajustar `horaFin` con `modificarSesionClase()`; debate `#83`, issue `#84`).
- **Decisiones iniciales documentadas en actas** (`D-01` a `D-04`): prioridad calculada a partir de fecha límite, antigüedad e importancia; recursos tipificados; separación de laboratorio y prácticas con ordenador (véanse las actas de [sesión 1](../../docs/sesiones/sesion01.md) y [sesión 2](../../docs/sesiones/sesion02.md)).

<details>
<summary><b>Historial de versiones y pizarras previas</b> (v1 → v7)</summary>
<br>

| Versión | Qué cambió | Evidencia |
|:-:|-|:-:|
| **v1** | Primer boceto en pizarra tras la sesión 1 | [Ver pizarra](../../images/pizarras/v1.png) |
| **v2** | Bocetos iniciales tras la sesión 2 (investigador, proyectos, publicaciones e investigaciones) | [v2.1](../../images/pizarras/v2.1.png) · [v2.2](../../images/pizarras/v2.2.png) · [v2.3](../../images/pizarras/v2.3.png) |
| **v3** | Incorporación de jornada, agenda y huecos | [Ver pizarra](../../images/pizarras/v3.png) |
| **v4** | Día y examen; revisión de relaciones | [Ver pizarra](../../images/pizarras/v4.png) |
| **v4.1** | Primera versión con atributos en pizarra | [Ver pizarra](../../images/pizarras/v4.1.png) |
| **v5** | Integración de `Docente` con atributos de investigador | [Ver pizarra](../../images/pizarras/v5.png) |
| **v6** | Modelo consolidado en PlantUML: 3 bloques, `Docente` unificado y sin `Hueco` | Sustituido por v7 |
| **v7** | Sin `Día`: `tipoDia` en `CalendarioAcademico` y la `Agenda` reúne los días; *package* `Actividades`; nombres completos y sentido de lectura en las relaciones | [Clases](../../images/RUP/00-modelo-del-dominio/diagramaDeClases.svg) · [Formal](../../images/RUP/00-modelo-del-dominio/diagramaDeClasesFormal.svg) · [Fuente](diagramaDeClasesFormal.puml) |

</details>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
