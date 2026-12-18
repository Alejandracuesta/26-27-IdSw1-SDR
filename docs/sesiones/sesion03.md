<div align="right">

<sub>[Inicio](../../README.md) · [Estructura](../../ESTRUCTURA.md) · [RUP](../../RUP/README.md) · [Documentación](../README.md) [ [Sesion 01](sesion01.md) · [Sesion 02](sesion02.md) · **Sesion 03** [ [Transcript](../transcripts/sesion03.md) ] · [Reunión 01](../reuniones/reunion01.md) · [Uso de IA](../../AI-uso.md) ]</sub>

</div>

# SESIÓN 03 · 15/12/2026

<div align=center>

| | |
|-|-|
| **Tipo** | Revisión del estado del proyecto |
| **Cliente** | Jose Manuel Breñosa |
| **Grupo** | 4 |
| **Coordinación** | @Alejandracuesta |
| **Redacta el acta** | Alejandro De La Peña |
| **Duración** | 00:08:00 (grabación) |
| **Grabación** | Sí · [transcript](../transcripts/sesion03.md) |

</div>

## Índice

1. [Asistencia](#1-asistencia)
2. [Objetivo de la sesión](#2-objetivo-de-la-sesión)
3. [Respuestas a las preguntas pendientes](#3-respuestas-a-las-preguntas-pendientes)
4. [Información nueva del cliente](#4-información-nueva-del-cliente)
5. [Cambios en los requisitos](#5-cambios-en-los-requisitos)
6. [Cambios en el alcance](#6-cambios-en-el-alcance)
7. [Modelado](#7-modelado)
8. [Glosario: términos nuevos o corregidos](#8-glosario-términos-nuevos-o-corregidos)
9. [Preguntas para la próxima sesión](#9-preguntas-para-la-próxima-sesión)
10. [Acuerdos y tareas del grupo](#10-acuerdos-y-tareas-del-grupo)

---

## 1. Asistencia

<!-- Regla de la asignatura: si asiste menos del 80 % del grupo (menos de 6 de 7), la reunión se cancela. -->

<div align=center>

| Integrante | Asiste |
|-|:-:|
| Alejandra Cuesta | SÍ |
| Ismael Cobo | NO |
| Alejandro de la Peña | SÍ |
| Juan Carlos Quintana | SÍ |
| José Luis de la Asunción | NO |
| Emilio Muciño | NO |
| Daniel Cotarelo | SÍ |
| **Total** | **4/7 (60%)** |

</div>

## 2. Objetivo de la sesión

Enseñar al cliente el repositorio y el estado del proyecto: todo lo que hemos hecho desde la sesión 2 con lo que nos dijo en las dos primeras sesiones.

**Material que llevamos:**
- El repositorio en GitHub, organizado en `RUP/`, `docs/` e `images/`.
- Diagrama de clases y diagrama de clases formal (modelo del dominio v6).
- Diagramas de estados de `Tarea` y `Sesión`.
- Los 4 diagramas de casos de uso y los diagramas de contexto de `Docente` y `Admin`.
- La priorización de casos de uso por lotes (`L0`–`L3`).

## 3. Respuestas a las preguntas pendientes

No se trataron preguntas pendientes de la sesión 2. Las dudas de esta sesión las planteó el cliente sobre lo que le enseñamos:

| Nº | Pregunta del cliente | Respuesta del grupo | Minuto |
|---:|---|---|---|
| 1 | ¿Qué es `abrirInicio()`? | Volver al inicio de la aplicación. | `[00:00:49]` |
| 2 | ¿Por qué habéis llamado *calibración* al lote `L0`? | No supimos explicarlo en la sesión: el `L0` es el lote de prueba (*"lo de calibración era como lo de test"*). Hay que aclararlo o cambiarle el nombre. | `[00:00:56]` · `[00:06:34]` |
| 3 | ¿Dependen todos los casos de uso de todos? | No: dependen por grupos, por ejemplo los de asignatura de una asignatura. | `[00:01:43]` |
| 4 | ¿El horario lo carga el administrador porque viene de Ordenación Académica? | Sí, el `Admin` es quien carga el calendario en la aplicación. | `[00:03:16]` |
| 5 | ¿*Perfil* es el perfil del usuario? | Sí. | `[00:03:24]` |

## 4. Información nueva del cliente

El cliente revisó el estado del proyecto y **no pidió ningún cambio** sobre lo que le enseñamos.

### 4.1. La priorización le parece bien

Le enseñamos la priorización por lotes (`L0`–`L3`) y le preguntamos si quería cambiar algo:

> *"Sí, yo lo veo bien."* (02:07)

### 4.2. El administrador carga el calendario

Al ver el diagrama de contexto del `Admin`, el cliente relacionó el calendario académico con el horario que llega de Ordenación Académica:

> *"Sí, porque te viene por parte de Ordenación Académica el horario, ¿no?"* (03:16)

### 4.3. El investigador como atributo del docente

Le explicamos que el investigador ha pasado a ser un atributo del `Docente` y que la tarea tiene un tipo para distinguir docencia e investigación. Le pareció bien:

> *"Sí, con eso la funcionalidad es la misma al final y al cabo."* (07:27)
>
> *"Sí, que puedes elegir si la tarea es de docencia o de investigación."* (07:45)

### 4.4. Siguiente paso: detallar

Como no hay que cambiar la priorización, el siguiente paso es detallar los casos de uso:

> *"Vale, pues si de priorización no hay que cambiar nada, podemos empezar ya a detallar, ¿no?"* — *"Vale, sí, claro."* (05:51–05:55)

### 4.5. Desarrollo el semestre que viene

> *"Pues yo creo que el semestre que viene elegirá Masías uno de los proyectos. Esto es para desarrollar y tendremos que hacerlo."* (03:29)

## 5. Cambios en los requisitos

**Leyenda:** C = confirmado por el cliente · P = el cliente lo ve bien, pero no es obligatorio · Q = no está claro, hay que preguntarlo.

### 5.1. Nuevos

Ninguno. La siguiente numeración libre es `RF-34`, `RNF-05`, `RN-16` y `D-05`.

### 5.2. Modificados

Ninguno.

### 5.3. Descartados

Ninguno.

## 6. Cambios en el alcance

Sin cambios.

## 7. Modelado

### 7.1. Diagramas actualizados

En esta sesión enseñamos el trabajo hecho desde la sesión 2. Todos los diagramas están en PlantUML, con su fuente en `RUP/` y su imagen en `images/RUP/`.

| Diagrama | Imagen | Fuente |
|-|:-:|:-:|
| Diagrama de clases (v6, sin atributos) | [Ver](../../images/RUP/00-modelo-del-dominio/diagramaDeClases.svg) | [`.puml`](../../RUP/00-modelo-del-dominio/diagramaDeClases.puml) |
| Diagrama de clases formal (v6, con atributos) | [Ver](../../images/RUP/00-modelo-del-dominio/diagramaDeClasesFormal.svg) | [`.puml`](../../RUP/00-modelo-del-dominio/diagramaDeClasesFormal.puml) |
| Estados de `Tarea` | [Ver](../../images/RUP/00-modelo-del-dominio/estados-entidades/tarea.svg) | [`.puml`](../../RUP/00-modelo-del-dominio/estados-entidades/tarea.puml) |
| Estados de `Sesión` | [Ver](../../images/RUP/00-modelo-del-dominio/estados-entidades/sesion.svg) | [`.puml`](../../RUP/00-modelo-del-dominio/estados-entidades/sesion.puml) |
| Casos de uso · Perfil, Tiempo, Docencia y Tareas | [Ver](../../RUP/01-requisitos/01-actores-casos-uso/README.md#diagramas-de-casos-de-uso) | [Carpeta](../../RUP/01-requisitos/01-actores-casos-uso/) |
| Contexto del `Docente` | [Ver](../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.svg) | [`.puml`](../../RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.puml) |
| Contexto del `Admin` | [Ver](../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoAdmin.svg) | [`.puml`](../../RUP/01-requisitos/01-actores-casos-uso/diagramaContextoAdmin.puml) |
| Priorización de casos de uso (`L0`–`L3`) | [Ver](../../RUP/01-requisitos/02-priorizar-casos-uso/README.md) | — |

### 7.2. Cambios desde la sesión 2

**Modelo del dominio (v2 → v6)**

| Cambio | Elemento | Motivo |
|-|-|-|
| Modificado | Organización en **tres bloques**: *Perfil y Tiempo*, *Docencia* y *Tarea* | Agrupar las entidades según lo que modelan (v5). |
| Eliminado | **Profesor** con dos perfiles y clase **Investigador** | El investigador pasa a ser atributos del **Docente**: `perfilInvestigador`, `sexenio` e `investigacionesEnCurso` (v5). |
| Eliminado | **Proyecto**, **Investigación**, **Publicación**, **Tarea Docente** y **Tarea Invest.** | Una sola **Tarea** con `modalidad` (docencia, investigación) y `tipo` (general, tutoría, investigación, proyecto, publicación), como propuso el cliente: *"un identificador que ayude al profesor a saber si es de investigación o de docencia"* (sesión 2, 17:35). |
| Añadido | **Jornada**, **Agenda** y **Día** | Horario laboral, vista de la planificación por día o semana y días del calendario (v3–v4). |
| Eliminado | **Hueco** | El calendario empieza libre y se rellena con tareas: la **Tarea** y la **Sesión** se planifican directamente en un **Día**, y la tarea guarda su `horaComienzo` (v6). |
| Añadido | Atributo `administrador : sí, no` en **Docente** | Un docente administrador gestiona el calendario académico y los docentes (v6). |
| Modificado | **Sesión** | Guarda `horaInicio`, `horaFin`, `tipo` (teórica, práctica, examen) y `tipoAula`. |
| Añadido | Relaciones `sub` y `prec.` en **Tarea** | Subtareas sin límite de niveles y tareas que van en orden (sesión 2, 02:40 · 03:55). |
| Modificado | Presentación del modelo | Dos diagramas con las mismas clases: **diagrama de clases** (sin atributos) y **diagrama de clases formal** (con atributos). |

**Diagramas de estados**

| Cambio | Elemento | Motivo |
|-|-|-|
| Añadido | Estados de **Tarea**: `TAREA ACTIVA` (`NO PLANIFICADA`, `PLANIFICADA`, `EN CURSO`, `NO TERMINADA`), `COMPLETADA` y `ARCHIVADA` | Una tarea cortada queda como no terminada y se vuelve a planificar (sesión 2, 07:30). |
| Añadido | Estados de **Sesión**: `PROGRAMADA`, `EN CURSO`, `IMPARTIDA` y `CANCELADA` | Una clase en día no lectivo se pierde (sesión 2, 10:00). |
| Eliminado | Estados de **Hueco** y de **Día** | Ya no existe `Hueco` y el `Día` solo tiene un tipo fijo. |

**Requisitos: actores y casos de uso**

| Cambio | Elemento | Motivo |
|-|-|-|
| Añadido | Actores **No registrado**, **Docente**, **Admin** (hereda de **Docente**) y **Tiempo** | El **Tiempo** lanza lo que pasa solo (empezar la jornada o una clase, avisar de tareas antiguas). |
| Añadido | **50 casos de uso** en cuatro bloques: Perfil (9), Tiempo (15), Docencia (12) y Tareas (14) | Tres iteraciones en pizarra, alineadas con el modelo v6. |
| Añadido | Diagramas de contexto de **Docente** y **Admin** | Qué casos de uso se pueden lanzar en cada momento. |
| Añadido | Priorización por lotes: `L0` (4), `L1` (12), `L2` (30) y `L3` (4) | En curso, pendiente de cierre. |

**Repositorio**

| Cambio | Elemento | Motivo |
|-|-|-|
| Modificado | Estructura en `RUP/`, `docs/` e `images/` | Como el repositorio de ejemplo del profesor (`pyCelda`), con guía en [`ESTRUCTURA.md`](../../ESTRUCTURA.md). |
| Añadido | Portada del `README.md`, mapa del repositorio y estado del trabajo | Ver de un vistazo el proyecto y por dónde va. |

## 8. Glosario: términos nuevos o corregidos

| Término | Definición |
| :--- | :--- |
| **Admin** | Docente con el atributo `administrador`: además de lo del docente, define y actualiza el calendario académico y los días, y gestiona las cuentas de los docentes. |
| **Agenda** | Vista que consulta el docente para ver sus días, por día o por semana. |
| **Día** | Fecha del calendario (lectiva, no lectiva o festiva) en la que se planifican las tareas y las sesiones. |
| **Docente** | Profesor que imparte asignaturas, cumple una jornada y consulta su agenda. Puede tener perfil investigador. |
| **Hueco** | *Eliminado.* Las tareas y las sesiones se planifican directamente en un día. |
| **Investigador** | *Ya no es una clase:* es el atributo `perfilInvestigador` del docente. |
| **Modalidad** | Indica si una tarea es de docencia o de investigación. |
| **No registrado** | Profesor que todavía no tiene cuenta: solo puede registrarse o iniciar sesión. |
| **Tarea** | Actividad con título, importancia, tiempo de ejecución, hora de comienzo y fecha límite opcional. Se puede dividir en subtareas y depender de otras. |
| **Tarea Docente** / **Tarea Invest.** | *Eliminados:* ahora es una sola **Tarea** con su modalidad. |
| **Tiempo** | Actor que representa lo que ocurre solo con el paso del tiempo. |

## 9. Preguntas para la próxima sesión

| Nº | Pregunta | Motivo |
|---:|---|---|
| 1 | Explicar qué significa el lote `L0` (*calibración*) o cambiarle el nombre | El cliente preguntó por el nombre y no supimos explicarlo (00:56 · 06:34). |

## 10. Acuerdos y tareas del grupo

| | Tarea | Responsable | Fecha límite |
|:-:|-|-|-|
| ☑ | Transcribir la grabación de la sesión 3 | | |
| ☑ | Aclarar o cambiar el nombre del lote `L0` (*calibración*) en la priorización | | |
| ☑ | Cerrar la priorización de casos de uso (el cliente no pide cambios) | | |
| ☑ | Empezar a detallar los casos de uso | | |

---

**Fuentes de esta sesión:** grabación de la reunión del 15/12/2026 ([transcript sesión 03](../transcripts/sesion03.md)) · actas anteriores ([sesión 01](sesion01.md) · [sesión 02](sesion02.md)) · historial del repositorio desde el 12/11/2026.

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
