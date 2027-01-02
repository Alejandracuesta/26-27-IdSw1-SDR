<div align="right">

<sub>[Inicio](../README.md) · [Estructura](../ESTRUCTURA.md) · **RUP** [ [Modelo del dominio](00-modelo-del-dominio/README.md) · [Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md) · [Priorización](01-requisitos/02-priorizar-casos-uso/README.md) · [Detalle](01-requisitos/03-detalle-casos-uso/README.md) ] · [Documentación](../docs/README.md)</sub>

</div>

# RUP · Planificador docente

<div align="center">

**[Artefactos](#artefactos-concentradores)** &nbsp;·&nbsp; **[Fases](#fases)** &nbsp;·&nbsp; **[Trazabilidad](#trazabilidad-por-caso-de-uso)**

</div>

Página concentradora de los artefactos de ingeniería del proyecto, organizados siguiendo la estructura RUP de `pyCelda`: cada fuente `.puml` vive aquí junto a su ficha `README.md`, y su imagen `.svg` exportada se refleja en [`images/RUP/`](../images/RUP/).

> [!NOTE]
> El encargo de este repositorio se centra en la **disciplina de requisitos**, incluyendo el análisis del dominio y su modelado, sin abordar la implementación. La estructura del repositorio queda preparada para continuar con las posteriores disciplinas de Análisis, Diseño y Desarrollo.

## Artefactos concentradores

<div align="center">

| Modelo del dominio | Actores y casos de uso | Contexto | Priorización | Detalle y prototipado | Fases posteriores |
|:-:|:-:|:-:|:-:|:-:|:-:|
| [Modelo del dominio (v7)](00-modelo-del-dominio/README.md) | [Perfil](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | [Diagramas de contexto (Docente y Admin)](01-requisitos/01-actores-casos-uso/README.md#diagramas-de-contexto) | [Priorización de casos de uso](01-requisitos/02-priorizar-casos-uso/README.md) | [Guía de detalle](01-requisitos/03-detalle-casos-uso/README.md) | Análisis *(fuera de alcance)* |
| [Estados de Sesión](00-modelo-del-dominio/estados-entidades/sesion.puml) | [Tiempo](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | — | — | — | Diseño *(fuera de alcance)* |
| [Estados de Tarea](00-modelo-del-dominio/estados-entidades/tarea.puml) | [Docencia](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | — | — | — | Desarrollo *(fuera de alcance)* |
| — | [Tareas](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | — | — | — | — |

</div>

## Fases

<div align="center">

| Carpeta | Disciplina / actividad | Estado | Contenido |
|-|-|:-:|-|
| [`00-modelo-del-dominio/`](00-modelo-del-dominio/README.md) | Modelo del dominio y estados de entidades | ✅ | `diagramaDeClases.puml` y `diagramaDeClasesFormal.puml` (v7) y máquinas de estados de `Sesión` y `Tarea` |
| [`01-requisitos/01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md) | Actores, casos de uso y diagramas de contexto | ✅ | 4 diagramas de casos de uso (46 CdU), `diagramaContextoDocente.puml` y `diagramaContextoAdmin.puml` |
| [`01-requisitos/02-priorizar-casos-uso/`](01-requisitos/02-priorizar-casos-uso/README.md) | Priorización de casos de uso | ✅ | Lotes `L0`–`L3` para los 46 casos de uso, validados por el cliente en la [sesión 3](../docs/sesiones/sesion03.md) |
| [`01-requisitos/03-detalle-casos-uso/`](01-requisitos/03-detalle-casos-uso/README.md) | Detalle y prototipado de casos de uso | 🟡 | En curso (21 completados, 9 en curso y 16 pendientes de 46) |

</div>

> [!TIP]
> La [priorización de casos de uso](01-requisitos/02-priorizar-casos-uso/README.md) organiza los casos de uso por lotes según su importancia y sus dependencias, siguiendo la estructura de `pyCelda`. Consulta [la guía de estructura](../ESTRUCTURA.md) para ver cómo encaja cada carpeta y las futuras fases `02-analisis/`, `03-diseño/` y `04-desarrollo/`.

## Trazabilidad por caso de uso

Inventario de los **46 casos de uso** recogidos actualmente en los diagramas de [`01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md).

`✅` incluido en el artefacto · `🟡` en curso · `⏳` pendiente de elaborar · `—` fuera del alcance de esta asignatura.

<details open>
<summary><b>Matriz completa por bloque</b> (46 casos de uso)</summary>
<br>

| Bloque | Caso de uso | Actor principal | Actores y CdU | Contexto | Detalle | Análisis / Diseño |
|-|-|-|:-:|:-:|:-:|:-:|
| **Perfil** | `registrarDocente()` | `No Registrado` | ✅ | ⏳ | ⏳ | — |
| **Perfil** | [`iniciarSesion()`](01-requisitos/03-detalle-casos-uso/iniciarSesion/README.md) | `No Registrado` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`cerrarSesion()`](01-requisitos/03-detalle-casos-uso/cerrarSesion/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`abrirInicio()`](01-requisitos/03-detalle-casos-uso/abrirInicio/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`abrirPerfil()`](01-requisitos/03-detalle-casos-uso/abrirPerfil/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`actualizarPerfil()`](01-requisitos/03-detalle-casos-uso/actualizarPerfil/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`eliminarPerfil()`](01-requisitos/03-detalle-casos-uso/eliminarPerfil/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | [`consultarDocentes()`](01-requisitos/03-detalle-casos-uso/consultarDocentes/README.md) | `Admin` | ✅ | ✅ | 🟡 | — |
| **Perfil** | [`eliminarDocente()`](01-requisitos/03-detalle-casos-uso/eliminarDocente/README.md) | `Admin` | ✅ | ✅ | 🟡 | — |
| **Tiempo** | `consultarAgendas()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `crearAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `editarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `eliminarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | [`consultarCalendarioAcademico()`](01-requisitos/03-detalle-casos-uso/consultarCalendarioAcademico/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Tiempo** | [`consultarJornada()`](01-requisitos/03-detalle-casos-uso/consultarJornada/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tiempo** | [`actualizarJornada()`](01-requisitos/03-detalle-casos-uso/actualizarJornada/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tiempo** | `terminarJornada()` | `Docente`, `Tiempo` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | [`definirCalendarioAcademico()`](01-requisitos/03-detalle-casos-uso/definirCalendarioAcademico/README.md) | `Admin` | ✅ | ✅ | 🟡 | — |
| **Tiempo** | [`actualizarCalendarioAcademico()`](01-requisitos/03-detalle-casos-uso/actualizarCalendarioAcademico/README.md) | `Admin` | ✅ | ✅ | ✅ | — |
| **Tiempo** | [`iniciarJornada()`](01-requisitos/03-detalle-casos-uso/iniciarJornada/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Docencia** | [`accederAsignaturas()`](01-requisitos/03-detalle-casos-uso/accederAsignaturas/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Docencia** | [`crearAsignatura()`](01-requisitos/03-detalle-casos-uso/crearAsignatura/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Docencia** | [`accederAsignatura()`](01-requisitos/03-detalle-casos-uso/accederAsignatura/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Docencia** | `editarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | [`borrarAsignatura()`](01-requisitos/03-detalle-casos-uso/borrarAsignatura/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Docencia** | [`consultarSesionesClase()`](01-requisitos/03-detalle-casos-uso/consultarSesionesClase/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Docencia** | [`consultarSesionClase()`](01-requisitos/03-detalle-casos-uso/consultarSesionClase/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Docencia** | `crearSesionClase()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | [`modificarSesionClase()`](01-requisitos/03-detalle-casos-uso/modificarSesionClase/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Docencia** | `cancelarSesionClase()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | [`impartirSesionClase()`](01-requisitos/03-detalle-casos-uso/impartirSesionClase/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | `abrirTareas()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `abrirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | [`crearTarea()`](01-requisitos/03-detalle-casos-uso/crearTarea/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | `editarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `dividirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | [`planificarTarea()`](01-requisitos/03-detalle-casos-uso/planificarTarea/README.md) | `Docente` | ✅ | ✅ | 🟡 | — |
| **Tareas** | `completarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `archivarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | [`consultarRecursos()`](01-requisitos/03-detalle-casos-uso/consultarRecursos/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | [`consultarRecurso()`](01-requisitos/03-detalle-casos-uso/consultarRecurso/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | [`asignarRecurso()`](01-requisitos/03-detalle-casos-uso/asignarRecurso/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | [`editarRecurso()`](01-requisitos/03-detalle-casos-uso/editarRecurso/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | [`borrarRecurso()`](01-requisitos/03-detalle-casos-uso/borrarRecurso/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Tareas** | [`alertarTarea()`](01-requisitos/03-detalle-casos-uso/alertarTarea/README.md) | `Tiempo` | ✅ | — | ✅ | — |

</details>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
