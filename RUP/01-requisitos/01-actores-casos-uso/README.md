<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../README.md) [ [Modelo del dominio](../../00-modelo-del-dominio/README.md) · **Actores y casos de uso** · [Priorización](../02-priorizar-casos-uso/README.md) · [Detalle](../03-detalle-casos-uso/README.md) ] · [Documentación](../../../docs/README.md)</sub>

</div>

# Actores y casos de uso

<div align="center">

**[Actores](#actores)** &nbsp;·&nbsp; **[Diagramas de casos de uso](#diagramas-de-casos-de-uso)** &nbsp;·&nbsp; **[Diagramas de contexto](#diagramas-de-contexto)** &nbsp;·&nbsp; **[Nomenclatura y notas](#nomenclatura-y-criterios)**

</div>

Catálogo de actores, casos de uso agrupados por bloque funcional (**50 casos de uso**) y diagramas de contexto de `Docente` y `Admin`.

## Actores

| Actor | Quién es y qué hace |
|-|-|
| **`No Registrado`** | El usuario antes de tener sesión o cuenta activa: puede registrarse (`registrarDocente()`) e iniciar sesión (`iniciarSesion()`). |
| **`Docente`** | El profesor en su uso diario: gestiona su perfil, consulta su agenda/calendario/jornada, organiza sus asignaturas y sesiones, y crea, planifica o divide tareas y recursos. |
| **`Admin`** | Hereda de `Docente` (`Admin --|> Docente`) y añade la administración del calendario académico y de los días (`definirCalendarioAcademico()`, `actualizarCalendarioAcademico()`, `actualizarDia()`) y de los docentes (`consultarDocentes()`, `eliminarDocente()`). |
| **`Tiempo`** | Actor temporal que dispara acciones automáticas por el paso del tiempo, sin intervención manual (`iniciarJornada()`, `terminarJornada()`, `definirDia()`, `comenzarSesion()`, `finalizarSesion()`, `alertarTarea()`). |

## Diagramas de casos de uso

Organizados en cuatro bloques funcionales (`Perfil`, `Tiempo`, `Docencia` y `Tareas`), coherentes con los paquetes del [modelo del dominio](../../00-modelo-del-dominio/README.md).

### Bloque Perfil

9 casos de uso: registro, inicio y cierre de sesión, vuelta al inicio, perfil del docente y gestión de docentes (Admin).

<div align="center">

![Casos de uso · Perfil](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoPerfil.svg)

<sub>Código fuente: [actoresCasosUsoPerfil.puml](actoresCasosUsoPerfil.puml)</sub>

</div>

### Bloque Tiempo

15 casos de uso: gestión de `Agenda`, `Jornada`, `CalendarioAcad` y `Dia`.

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

## Diagramas de contexto

Modelan los estados de disponibilidad de casos de uso de cada actor (independientes de pantallas concretas o tecnología): cada transición lleva el nombre del caso de uso que la dispara. Pulsa en un diagrama para verlo en grande.

### Docente

<div align="center">

<a href="../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.svg"><img src="../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.svg" width="100%" alt="Diagrama de contexto · Docente"></a>

<sub>Código fuente: [diagramaContextoDocente.puml](diagramaContextoDocente.puml) · [Pizarra](../../../images/pizarras/diagramaContextoDocenteV3.png)</sub>

</div>

### Admin

Hereda todo lo del `Docente` y añade `definirCalendarioAcademico()`, `actualizarCalendarioAcademico()`, `actualizarDia()` y el estado `DOCENTES_ABIERTO` (`consultarDocentes()`, `eliminarDocente()`).

<div align="center">

<a href="../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoAdmin.svg"><img src="../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoAdmin.svg" width="100%" alt="Diagrama de contexto · Admin"></a>

<sub>Código fuente: [diagramaContextoAdmin.puml](diagramaContextoAdmin.puml) · [Pizarra](../../../images/pizarras/diagramaContextoAdmin.png)</sub>

</div>

Estados: `SESION_CERRADA` · `SESION_INICIADA` · `AGENDAS_ABIERTA` · `AGENDA_ABIERTA` · `CALENDARIO_ACADEMICO_ABIERTO` · `DIA_ABIERTO` · `ASIGNATURAS_ABIERTA` · `ASIGNATURA_ABIERTA` · `SESIONES_ABIERTA` · `SESION_ABIERTA` · `TAREAS_ABIERTA` · `TAREA_ABIERTA` · `RECURSOS_ABIERTO` · `RECURSO_ABIERTO` · `JORNADA_ABIERTA` · `PERFIL_ABIERTO` · `DOCENTES_ABIERTO` (solo Admin).

## Nomenclatura y criterios

- **Convención `verboEntidad()`**: cada caso de uso se nombra en camelCase con paréntesis (`crearTarea()`, `consultarAgenda()`, `actualizarJornada()`) usando los nombres de entidad del [modelo del dominio](../../00-modelo-del-dominio/diagramaDeClasesFormal.puml).
- **Un actor `No Registrado` previo al login**: igual que en `pyCelda`, la validación de acceso la solicita un actor previo al rol autenticado (`No Registrado -- iniciarSesion()`), aunque `Docente` también figure asociado hasta consolidar las relaciones de apertura.
- **Unificación de tareas de investigación**: el bloque separado de `Investigación` de la iteración inicial se integró en `Tareas` tras el modelo v6 (`casosDeUsoInvestigacion` fue retirado).

> [!NOTE]
> **Coherencia entre diagramas:** todos los casos de uso de los diagramas de contexto están en los diagramas de casos de uso, y todos los casos de uso de `Docente` y `Admin` aparecen en su diagrama de contexto. Quedan sin diagrama de contexto los de `No Registrado` (`registrarDocente()`) y los del actor `Tiempo`.

<details>
<summary><b>Pizarras y bocetos previos</b></summary>
<br>

| Tema | Iteración 1 | Iteración 2 | Iteración 3 |
|-|-|-|-|
| Lista general de casos de uso | [Ver](../../../images/pizarras/casosDeUso.png) | [Ver](../../../images/pizarras/casosDeUsoV2.png) | — |
| Perfil | [Ver](../../../images/pizarras/casosDeUsoPerfil.png) | [Ver](../../../images/pizarras/casosDeUsoPerfilV2.png) | — |
| Tiempo | [Ver](../../../images/pizarras/casosdeUsoTiempo.png) | [Ver](../../../images/pizarras/casosDeUsoTiempoV2.png) | — |
| Docencia | [Ver](../../../images/pizarras/casosDeUsoDocencia.png) | [Ver](../../../images/pizarras/casosDeUsoDocenciaV2.png) | — |
| Tareas | [Ver](../../../images/pizarras/casosDeUsoTareas.png) | [Ver](../../../images/pizarras/casosDeUsoTareasV2.png) | — |
| Contexto del Docente | [Ver](../../../images/pizarras/diagramaContextoDocenteV1.png) | [Ver](../../../images/pizarras/diagramaContextoDocenteV2.png) | [Ver](../../../images/pizarras/diagramaContextoDocenteV3.png) |
| Contexto del Admin | — | — | [Ver](../../../images/pizarras/diagramaContextoAdmin.png) |

</details>

<div align="center">

[⬅ Modelo del dominio](../../00-modelo-del-dominio/README.md) &nbsp;·&nbsp; [🏠 Inicio](../../../README.md) &nbsp;·&nbsp; [Priorización ➡](../02-priorizar-casos-uso/README.md)

</div>

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
