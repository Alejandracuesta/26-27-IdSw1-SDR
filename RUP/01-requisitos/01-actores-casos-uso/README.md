<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../README.md) [ [Modelo del dominio](../../00-modelo-del-dominio/README.md) · **Actores y casos de uso** · [Detalle](../03-detalle-casos-uso/README.md) ] · [Documentación](../../../docs/README.md)</sub>

</div>

# Actores y casos de uso

<div align="center">

**[Actores](#actores)** &nbsp;·&nbsp; **[Diagramas de casos de uso](#diagramas-de-casos-de-uso)** &nbsp;·&nbsp; **[Diagrama de contexto](#diagrama-de-contexto)** &nbsp;·&nbsp; **[Nomenclatura y notas](#nomenclatura-y-criterios)**

</div>

Catálogo de actores, casos de uso agrupados por bloque funcional (**50 casos de uso**) y diagrama de contexto del actor principal.

## Actores

| Actor | Quién es y qué hace |
|-|-|
| **`No Registrado`** | El usuario antes de tener sesión o cuenta activa: puede registrarse (`registrarDocente()`) e iniciar sesión (`iniciarSesion()`). |
| **`Docente`** | El profesor en su uso diario: gestiona su perfil, consulta su agenda/calendario/jornada, organiza sus asignaturas y sesiones, y crea, planifica o divide tareas y recursos. |
| **`Admin`** | Hereda de `Docente` (`Admin --|> Docente`) y añade la administración del calendario académico y la configuración de días (`definirCalendarioAcademico()`, `actualizarCalendarioAcademico()`, `actualizarDia()`). |
| **`Tiempo`** | Actor temporal que dispara acciones automáticas por el paso del tiempo, sin intervención manual (`iniciarJornada()`, `terminarJornada()`, `definirDia()`, `comenzarSesion()`, `finalizarSesion()`, `alertarTarea()`). |

## Diagramas de casos de uso

Organizados en cuatro bloques funcionales (`Perfil`, `Tiempo`, `Docencia` y `Tareas`), coherentes con los paquetes del [modelo del dominio](../../00-modelo-del-dominio/README.md).

### Bloque Perfil

7 casos de uso: registro, autenticación y mantenimiento del perfil del docente.

<div align="center">

![Casos de uso · Perfil](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoPerfil.svg)

<sub>Código fuente: [actoresCasosUsoPerfil.puml](actoresCasosUsoPerfil.puml)</sub>

</div>

### Bloque Tiempo

17 casos de uso: gestión de `Agenda`, `Jornada`, `CalendarioAcad` y `Dia`.

<div align="center">

![Casos de uso · Tiempo](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTiempo.svg)

<sub>Código fuente: [actoresCasosUsoTiempo.puml](actoresCasosUsoTiempo.puml)</sub>

</div>

### Bloque Docencia

12 casos de uso: gestión de `Asignatura` y ciclo de cada `Sesión` de clase.

<div align="center">

![Casos de uso · Docencia](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoDocencia.svg)

<sub>Código fuente: [actoresCasosUsoDocencia.puml](actoresCasosUsoDocencia.puml)</sub>

</div>

### Bloque Tareas

14 casos de uso: creación, planificación, división en subtareas, alertas y recursos asociados.

<div align="center">

![Casos de uso · Tareas](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTareas.svg)

<sub>Código fuente: [actoresCasosUsoTareas.puml](actoresCasosUsoTareas.puml)</sub>

</div>

## Diagrama de contexto

Modela los estados de disponibilidad de casos de uso para el actor `Docente` (independientes de pantallas concretas o tecnología): cada transición lleva el nombre del caso de uso que la dispara.

<div align="center">

![Diagrama de contexto · Docente](../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.svg)

<sub>Código fuente: [diagramaContextoDocente.puml](diagramaContextoDocente.puml)</sub>

</div>

Estados presentes en el diagrama: `SESION_CERRADA` · `SESION_INICIADA` · `AGENDA_ABIERTA` · `JORNADA_ABIERTA` · `DIA_ABIERTO` · `CALENDARIO_ACADEMICO_ABIERTO` · `ASIGNATURA_ABIERTA` · `DOCENTE_ABIERTO` · `SESION_ABIERTA` · `TAREA_ABIERTA` · `RECURSO_ABIERTO`.

## Nomenclatura y criterios

- **Convención `verboEntidad()`**: cada caso de uso se nombra en camelCase con paréntesis (`crearTarea()`, `consultarAgenda()`, `actualizarJornada()`) usando los nombres de entidad del [modelo del dominio](../../00-modelo-del-dominio/modeloDominio.puml).
- **Un actor `No Registrado` previo al login**: igual que en `pyCelda`, la validación de acceso la solicita un actor previo al rol autenticado (`No Registrado -- iniciarSesion()`), aunque `Docente` también figure asociado hasta consolidar las relaciones de apertura.
- **Unificación de tareas de investigación**: el bloque separado de `Investigación` de la iteración inicial se integró en `Tareas` tras el modelo v6 (`casosDeUsoInvestigacion` fue retirado).

> [!NOTE]
> **Pendiente de alinear antes de pasar a [`03-detalle-casos-uso/`](../03-detalle-casos-uso/README.md):**
> - En `diagramaContextoDocente.puml` aparecen `consultarCalendario()`, `cerrarCalendario()` y `eliminarAgenda()`, mientras que `actoresCasosUsoTiempo.puml` usa `consultarCalendarioAcademico()` y `cerrarCalendarioAcademico()` (sin `eliminarAgenda()`).
> - La transición `DIA_ABIERTO --> SESION_ABIERTA : salirSesion()` apunta en sentido inverso respecto al retorno desde `SESION_ABIERTA`.
> - Casos propios de `Admin` (`definirCalendarioAcademico()`, `actualizarCalendarioAcademico()`, `actualizarDia()`) y `No Registrado` (`registrarDocente()`) o `cancelarSesion()` aún no tienen transición o diagrama de contexto propio (`diagramaContextoAdmin.puml`).

<details>
<summary><b>Pizarras y bocetos previos</b></summary>
<br>

| Tema | Iteración 1 | Iteración 2 |
|-|-|-|
| Lista general de casos de uso | [Ver](../../../images/pizarras/casosDeUso.png) | [Ver](../../../images/pizarras/casosDeUsoV2.png) |
| Perfil | [Ver](../../../images/pizarras/casosDeUsoPerfil.png) | [Ver](../../../images/pizarras/casosDeUsoPerfilV2.png) |
| Tiempo | [Ver](../../../images/pizarras/casosdeUsoTiempo.png) | [Ver](../../../images/pizarras/casosDeUsoTiempoV2.png) |
| Docencia | [Ver](../../../images/pizarras/casosDeUsoDocencia.png) | [Ver](../../../images/pizarras/casosDeUsoDocenciaV2.png) |
| Tareas | [Ver](../../../images/pizarras/casosDeUsoTareas.png) | [Ver](../../../images/pizarras/casosDeUsoTareasV2.png) |
| Contexto del Docente | [Ver](../../../images/pizarras/diagramaContextoDocenteV1.png) | [Ver](../../../images/pizarras/diagramaContextoDocenteV2.png) |

</details>

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
