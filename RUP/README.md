<div align="right">

<sub>[Inicio](../README.md) · [Estructura](../ESTRUCTURA.md) · **RUP** [ [Modelo del dominio](00-modelo-del-dominio/README.md) · [Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md) · [Detalle](01-requisitos/03-detalle-casos-uso/README.md) ] · [Documentación](../docs/README.md)</sub>

</div>

# RUP · Planificador docente

<div align="center">

**[Artefactos](#artefactos-concentradores)** &nbsp;·&nbsp; **[Fases](#fases)** &nbsp;·&nbsp; **[Trazabilidad](#trazabilidad-por-caso-de-uso)**

</div>

Página concentradora de los artefactos de ingeniería del proyecto, organizados siguiendo la estructura RUP de `pyCelda`: cada fuente `.puml` vive aquí junto a su ficha `README.md`, y su imagen `.svg` exportada se refleja en [`images/RUP/`](../images/RUP/).

> [!NOTE]
> El encargo de este repositorio cubre la **disciplina de requisitos** (análisis del dominio y modelado, sin implementación). La estructura deja preparadas las fases de detalle y las posteriores por si el proyecto continúa hacia Análisis, Diseño y Desarrollo.

## Artefactos concentradores

<div align="center">

| Modelo del dominio | Actores y casos de uso | Contexto | Detalle y prototipado | Fases posteriores |
|:-:|:-:|:-:|:-:|:-:|
| [Modelo del dominio (v6)](00-modelo-del-dominio/README.md) | [Perfil](01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) | [Diagrama de contexto (Docente)](01-requisitos/01-actores-casos-uso/README.md#diagrama-de-contexto) | [Guía de detalle](01-requisitos/03-detalle-casos-uso/README.md) | Análisis *(fuera de alcance)* |
| [Estados de Sesión](00-modelo-del-dominio/estados-entidades/sesion.puml) | [Tiempo](01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) | — | — | Diseño *(fuera de alcance)* |
| [Estados de Tarea](00-modelo-del-dominio/estados-entidades/tarea.puml) | [Docencia](01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) | — | — | Desarrollo *(fuera de alcance)* |
| — | [Tareas](01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) | — | — | — |

</div>

## Fases

<div align="center">

| Carpeta | Disciplina / actividad | Estado | Contenido |
|-|-|:-:|-|
| [`00-modelo-del-dominio/`](00-modelo-del-dominio/README.md) | Modelo del dominio y estados de entidades | ✅ | `modeloDominio.puml` (v6) y máquinas de estados de `Sesión` y `Tarea` |
| [`01-requisitos/01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md) | Actores, casos de uso y diagrama de contexto | 🟡 | 4 diagramas de casos de uso (50 CdU) y `diagramaContextoDocente.puml` |
| [`01-requisitos/03-detalle-casos-uso/`](01-requisitos/03-detalle-casos-uso/README.md) | Detalle y prototipado de casos de uso | ⏳ | Pendiente de iniciar (convenciones listas en su `README.md`) |

</div>

> [!TIP]
> El hueco numérico entre `01-actores-casos-uso` y `03-detalle-casos-uso` corresponde a la actividad de **priorización** (`02-`), igual que en `pyCelda`. Consulta [la guía de estructura](../ESTRUCTURA.md) para ver cómo encaja cada carpeta y las futuras fases `02-analisis/`, `03-diseño/` y `04-desarrollo/`.

## Trazabilidad por caso de uso

Inventario de los **50 casos de uso** recogidos actualmente en los diagramas de [`01-actores-casos-uso/`](01-requisitos/01-actores-casos-uso/README.md).

`✅` incluido en el artefacto · `🟡` presente con diferencia de nombre o pendiente de revisar · `⏳` pendiente de elaborar · `—` fuera del alcance de esta asignatura.

<details open>
<summary><b>Matriz completa por bloque</b> (50 casos de uso)</summary>
<br>

| Bloque | Caso de uso | Actor principal | Actores y CdU | Contexto | Detalle | Análisis / Diseño |
|-|-|-|:-:|:-:|:-:|:-:|
| **Perfil** | `registrarDocente()` | `No Registrado` | ✅ | ⏳ | ⏳ | — |
| **Perfil** | `iniciarSesion()` | `No Registrado`, `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `cerrarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `abrirPerfilDocente()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `actualizarDocente()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `eliminarDocente()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Perfil** | `cerrarPerfilDocente()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `crearAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `editarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `cerrarAgenda()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `consultarJornada()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `actualizarJornada()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `cerrarJornada()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `iniciarJornada()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `terminarJornada()` | `Docente`, `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `definirCalendarioAcademico()` | `Admin` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `consultarCalendarioAcademico()` | `Docente` | ✅ | 🟡 | ⏳ | — |
| **Tiempo** | `actualizarCalendarioAcademico()` | `Admin` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `cerrarCalendarioAcademico()` | `Docente` | ✅ | 🟡 | ⏳ | — |
| **Tiempo** | `consultarDia()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `cerrarDia()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tiempo** | `actualizarDia()` | `Admin` | ✅ | ⏳ | ⏳ | — |
| **Tiempo** | `definirDia()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Docencia** | `crearAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `accederAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `editarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `borrarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `cerrarAsignatura()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `crearSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `consultarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `comenzarSesion()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |
| **Docencia** | `finalizarSesion()` | `Docente`, `Tiempo` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `modificarSesion()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Docencia** | `cancelarSesion()` | `Docente` | ✅ | ⏳ | ⏳ | — |
| **Docencia** | `salirSesion()` | `Docente` | ✅ | 🟡 | ⏳ | — |
| **Tareas** | `crearTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `abrirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `editarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `cerrarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `archivarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `asignarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `consultarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `editarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `borrarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `cerrarRecurso()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `completarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `planificarTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `dividirTarea()` | `Docente` | ✅ | ✅ | ⏳ | — |
| **Tareas** | `alertarTarea()` | `Tiempo` | ✅ | ⏳ | ⏳ | — |

</details>

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
