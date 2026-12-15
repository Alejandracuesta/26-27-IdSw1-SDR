<div align="right">

<sub>[Inicio](../README.md) · [Estructura](../ESTRUCTURA.md) · **RUP** [ [Modelo del dominio](00-modelo-del-dominio/README.md) · [Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md) · [Priorización](01-requisitos/02-priorizar-casos-uso/README.md) · [Detalle](01-requisitos/03-detalle-casos-uso/README.md) ] · [Documentación](../docs/README.md)</sub>

</div>

# RUP · Planificador docente

<div align="center">

**[Artefactos](#artefactos-concentradores)** &nbsp;·&nbsp; **[Fases](#fases)** &nbsp;·&nbsp; **[Trazabilidad](#trazabilidad-por-caso-de-uso)**

</div>

Página concentradora de los artefactos de ingeniería del proyecto, organizados siguiendo la estructura RUP de `pyCelda`: cada fuente `.puml` vive aquí junto a su ficha `README.md`, y su imagen `.svg` exportada se refleja en [`images/RUP/`](../images/RUP/).

> **Nota:** El encargo de este repositorio se centra en la **disciplina de requisitos**, incluyendo el análisis del dominio y su modelado, sin abordar la implementación. La estructura del repositorio queda preparada para continuar con las posteriores disciplinas de Análisis, Diseño y Desarrollo.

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
| [`01-requisitos/02-priorizar-casos-uso/`](01-requisitos/02-priorizar-casos-uso/README.md) | Priorización de casos de uso | ✅ | Priorización por lotes (`L0`, `L1`, `L2` y `L3`) y evidencia del trabajo realizado en la pizarra |
| [`01-requisitos/03-detalle-casos-uso/`](01-requisitos/03-detalle-casos-uso/README.md) | Detalle y prototipado de casos de uso | ⏳ | Pendiente de iniciar (convenciones listas en su `README.md`) |

</div>

> [!TIP]
> La [priorización de casos de uso](01-requisitos/02-priorizar-casos-uso/README.md) organiza los casos de uso por lotes según su importancia y sus dependencias, siguiendo la estructura de `pyCelda`. Consulta [la guía de estructura](../ESTRUCTURA.md) para ver cómo encaja cada carpeta y las futuras fases `02-analisis/`, `03-diseño/` y `04-desarrollo/`.

## Trazabilidad por caso de uso

Inventario de los **50 casos de uso** recogidos actualmente en los diagramas de [`01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md).

`✅` incluido en el artefacto · `⏳` pendiente de elaborar · `—` fuera del alcance de esta asignatura.

<details open>
<summary><b>Matriz completa por bloque</b> (50 casos de uso)</summary>
<br>

| Bloque | Caso de uso | Actor principal | Actores y CdU | Contexto | Lote | Detalle | Análisis / Diseño |
|-|-|-|:-:|:-:|:-:|:-:|:-:|
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `registrarDocente()` | `No Registrado` | ✅ | ⏳ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `iniciarSesion()` | `No Registrado`, `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `cerrarSesion()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `abrirInicio()` | `Docente` | ✅ | ✅ | [L0](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `abrirPerfil()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `actualizarPerfil()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `eliminarPerfil()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `consultarDocentes()` | `Admin` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Perfil**](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | `eliminarDocente()` | `Admin` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `consultarAgendas()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `consultarAgenda()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `crearAgenda()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `editarAgenda()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `eliminarAgenda()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `consultarDia()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `consultarCalendarioAcademico()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `consultarJornada()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `actualizarJornada()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `terminarJornada()` | `Docente`, `Tiempo` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `definirCalendarioAcademico()` | `Admin` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `actualizarCalendarioAcademico()` | `Admin` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `actualizarDia()` | `Admin` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `iniciarJornada()` | `Tiempo` | ✅ | ⏳ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tiempo**](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | `definirDia()` | `Tiempo` | ✅ | ⏳ | ⏳ | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `accederAsignaturas()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `crearAsignatura()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `accederAsignatura()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `editarAsignatura()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `borrarAsignatura()` | `Docente` | ✅ | ✅ | [L0](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `consultarSesiones()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `consultarSesion()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `crearSesion()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `modificarSesion()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `cancelarSesion()` | `Docente` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `finalizarSesion()` | `Docente`, `Tiempo` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Docencia**](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | `comenzarSesion()` | `Tiempo` | ✅ | ⏳ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `abrirTareas()` | `Docente` | ✅ | ✅ | [L1](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `abrirTarea()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `crearTarea()` | `Docente` | ✅ | ✅ | [L0](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `editarTarea()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `dividirTarea()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `planificarTarea()` | `Docente` | ✅ | ✅ | [L0](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `completarTarea()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `archivarTarea()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `consultarRecursos()` | `Docente` | ✅ | ✅ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `consultarRecurso()` | `Docente` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `asignarRecurso()` | `Docente` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `editarRecurso()` | `Docente` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `borrarRecurso()` | `Docente` | ✅ | ✅ | [L3](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |
| [**Tareas**](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | `alertarTarea()` | `Tiempo` | ✅ | ⏳ | [L2](01-requisitos/02-priorizar-casos-uso/README.md#priorización-por-lotes) | ⏳ | — |

</details>

<div align="center">

[⬅ Sesión 02](../docs/sesiones/sesion02.md) &nbsp;·&nbsp; [🏠 Inicio](../README.md) &nbsp;·&nbsp; [Modelo del dominio ➡](00-modelo-del-dominio/README.md)

</div>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
