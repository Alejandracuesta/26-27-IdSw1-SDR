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
| [Modelo del dominio (v6)](00-modelo-del-dominio/README.md) | [Perfil](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | [Diagramas de contexto (Docente y Admin)](01-requisitos/01-actores-casos-uso/README.md#diagramas-de-contexto) | [Priorización de casos de uso](01-requisitos/02-priorizar-casos-uso/README.md) | [Guía de detalle](01-requisitos/03-detalle-casos-uso/README.md) | Análisis *(fuera de alcance)* |
| [Estados de Sesión](00-modelo-del-dominio/estados-entidades/sesion.puml) | [Tiempo](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | — | — | — | Diseño *(fuera de alcance)* |
| [Estados de Tarea](00-modelo-del-dominio/estados-entidades/tarea.puml) | [Docencia](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | — | — | — | Desarrollo *(fuera de alcance)* |
| — | [Tareas](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | — | — | — | — |

</div>

## Fases

<div align="center">

| Carpeta | Disciplina / actividad | Estado | Contenido |
|-|-|:-:|-|
| [`00-modelo-del-dominio/`](00-modelo-del-dominio/README.md) | Modelo del dominio y estados de entidades | ✅ | `diagramaDeClases.puml` y `diagramaDeClasesFormal.puml` (v6) y máquinas de estados de `Sesión` y `Tarea` |
| [`01-requisitos/01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md) | Actores, casos de uso y diagramas de contexto | ✅ | 4 diagramas de casos de uso (50 CdU), `diagramaContextoDocente.puml` y `diagramaContextoAdmin.puml` |
| [`01-requisitos/02-priorizar-casos-uso/`](01-requisitos/02-priorizar-casos-uso/README.md) | Priorización de casos de uso | ✅ | Lotes `L0`–`L3` para los 50 casos de uso, validados por el cliente en la [sesión 3](../docs/sesiones/sesion03.md) |
| [`01-requisitos/03-detalle-casos-uso/`](01-requisitos/03-detalle-casos-uso/README.md) | Detalle y prototipado de casos de uso | 🟡 | En curso (iniciado el lote `L0` con `abrirInicio()`) |

</div>

> [!TIP]
> La [priorización de casos de uso](01-requisitos/02-priorizar-casos-uso/README.md) organiza los casos de uso por lotes según su importancia y sus dependencias, siguiendo la estructura de `pyCelda`. Consulta [la guía de estructura](../ESTRUCTURA.md) para ver cómo encaja cada carpeta y las futuras fases `02-analisis/`, `03-diseño/` y `04-desarrollo/`.

## Trazabilidad por caso de uso

Inventario de los **50 casos de uso** recogidos actualmente en los diagramas de [`01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md).

`✅` incluido en el artefacto · `⏳` pendiente de elaborar · `—` fuera del alcance de esta asignatura.

<details open>
<summary><b>Matriz completa por bloque</b> (50 casos de uso)</summary>
<br>

| Bloque | Caso de uso | Actor principal | Actores y CdU | Contexto | Detalle | Análisis / Diseño |
|-|-|-|:-:|:-:|:-:|:-:|
| **Perfil** | `registrarDocente()` | `No Registrado` | ✅ | ⏳ | ⏳ | — |
| **Perfil** | `iniciarSesion()` | `No Registrado`, `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `cerrarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | [`abrirInicio()`](01-requisitos/03-detalle-casos-uso/abrirInicio/README.md) | `Docente` | ✅ | ✅ | ✅ | — |
| **Perfil** | `abrirPerfil()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `actualizarPerfil()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `eliminarPerfil()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `consultarDocentes()` | `Admin` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `eliminarDocente()` | `Admin` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarAgendas()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `crearAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `editarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `eliminarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarDia()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarCalendarioAcademico()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarJornada()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `actualizarJornada()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `terminarJornada()` | `Docente`, `Tiempo` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `definirCalendarioAcademico()` | `Admin` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `actualizarCalendarioAcademico()` | `Admin` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `actualizarDia()` | `Admin` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `iniciarJornada()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `definirDia()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Docencia** | `accederAsignaturas()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `crearAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `accederAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `editarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `borrarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `consultarSesiones()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `consultarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `crearSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `modificarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `cancelarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `finalizarSesion()` | `Docente`, `Tiempo` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `comenzarSesion()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Tareas** | `abrirTareas()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `abrirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `crearTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `editarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `dividirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `planificarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `completarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `archivarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `consultarRecursos()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `consultarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `asignarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `editarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `borrarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `alertarTarea()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |

</details>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
