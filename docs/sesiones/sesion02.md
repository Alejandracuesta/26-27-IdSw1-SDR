<!--
  PLANTILLA DE SESIÓN DE REQUISITADO · GRUPO 4
  ============================================
  Cómo usarla:
  1. Copia este archivo como `sesionNN.md` (sesion02.md, sesion03.md…).
  2. Sustituye todo lo que va entre <ANGULOS>.
  3. Borra los apartados que no apliquen en esa sesión, salvo 1, 2, 3, 9 y 10, que van siempre.
  4. Los comentarios como este no se ven en GitHub; puedes dejarlos o borrarlos.

  Convenciones (mantenerlas en todas las sesiones):
  - IDs de requisitos continuos entre sesiones: si la sesión 1 acabó en RF-24, la siguiente empieza en RF-25.
    Nunca se reutiliza un ID; si un requisito se descarta, se marca X y se deja.
  - Etiquetas de origen:  C = confirmado · P = propuesto · Q = pendiente · X = descartado
  - Evidencia: minuto de la grabación (mm:ss–mm:ss) o cita literal del cliente.
  - Lo que decide el grupo (D-xx) nunca se presenta como si lo hubiera pedido el cliente.
  - Diagramas: fuente en `modelosUML/sesionNN-nombre.puml` y SVG en `imagenes/sesionNN-nombre.svg`.
-->

<div align="right">

<sub>[Inicio](../../README.md) · [Estructura](../../ESTRUCTURA.md) · [RUP](../../RUP/README.md) · [Documentación](../README.md) [ [Sesion 01](sesion01.md) · **Sesion 02** [ [Transcript](transcripts/sesion02.md) ] · [Uso de IA](../../AI-uso.md) ]</sub>

</div>

# SESIÓN 02:
### 12/11/2026

<div align=center>

| | |
|-|-|
| **Tipo** | Reunión extra |
| **Cliente** | Jose Manuel Breñosa |
| **Grupo** | 4 |
| **Coordinación** | @Alejandracuesta |
| **Redacta el acta** | Alejandra Cuesta y Alejandro de la Peña|
| **Duración** | 12:15 – 12:40 |
| **Grabación** | Sí  · [transcript](transcripts/sesion02.md) |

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
| Ismael Cobo | SÍ |
| Alejandro de la Peña | SÍ |
| Juan Carlos Quintana | SÍ |
| José Luis de la Asunción | SÍ |
| Emilio Muciño | SÍ |
| Daniel Cotarelo | SÍ |
| **Total** | **7/7 (100%)** |

</div>

## 2. Objetivo de la sesión

Enseñar al cliente el borrador del modelo del dominio y resolver las dudas que quedaron abiertas en la sesión 1, sobre todo qué hacer con el investigador, que en nuestro modelo se quedaba aislado.

**Material que llevamos:**
- Borrador del modelo del dominio (v1).
- Lista de preguntas de la sesión 1.

## 3. Respuestas a las preguntas pendientes

| Nº | Pregunta | Respuesta | Minuto |
|---:|---|---|---|
| 1 | ¿Hay alguna tarea o cualidad específica que se pueda asignar al investigador o podemos eliminar ese rol? | No se puede eliminar. El investigador puede realizar proyectos e investigaciones. Estos pueden ser pequeños o grandes y contener tareas específicas. | `[00:00:15]` |
| 2 | ¿Qué actividades realiza un investigador que no realizaría un docente? | Realiza proyectos e investigación. También puede tener tareas diferentes a las docentes, como tareas de investigación y tareas urgentes. | `[00:01:05]` |
| 3 | ¿Cuándo debe dividirse una tarea en varias subtareas? | Cuando sea necesario y se considere conveniente. Por ejemplo, construir una bicicleta puede dividirse en tareas y subtareas, como lijar, masillar, imprimar y pintar. Además, una subtarea puede volver a dividirse en otras subtareas. | `[00:02:20]` |
| 4 | ¿Las subtareas deben realizarse de forma secuencial o pueden ejecutarse simultáneamente? | Pueden realizarse de ambas formas. Serán secuenciales cuando unas dependan de otras y podrán ejecutarse en paralelo cuando no exista esa dependencia. Pueden realizarlas personas colaboradoras o agentes artificiales. | `[00:03:30]` |
| 5 | ¿Una tarea puede realizarse en diferentes momentos o debe dividirse en varias subtareas? | Cada tarea tendrá un tiempo estimado de ejecución y un tiempo de comienzo. Si se interrumpe, se podrá continuar en otro momento o ampliar el tiempo dedicado. | `[00:04:30]` |
| 6 | Cuando una tarea se interrumpe y se continúa después, ¿cada intervalo de ejecución debe considerarse una subtarea o simplemente tiempo dedicado a la tarea? | No tiene por qué considerarse una subtarea. Si una tarea puede dividirse en diferentes partes, se crearán subtareas y se planificará cada una independientemente. Si se interrumpe inesperadamente, la tarea quedará sin realizar y podrá ser necesario replanificar el tiempo restante. | `[00:05:40]` |
| 7 | Si una tarea se queda a medias, ¿aparece como incompleta la tarea entera o solamente la parte que falta? | La tarea quedará sin completar. Si se ha dividido en subtareas, cada una se gestionará como una tarea independiente y podrá aparecer como completada o no completada. | `[00:07:45]` |
| 8 | ¿Las tareas pueden ser inamovibles o siempre se pueden cambiar de horario? | Las tareas se pueden mover. Si alguna es inamovible, el cliente la considerará como tal. Por ejemplo, una reunión puede cambiar de horario aunque el cambio no lo haya realizado el propio usuario. | `[00:08:20]` |
| 9 | ¿Un examen se considera una clase o una tarea? | La preparación del examen se considera una tarea, mientras que la realización del examen se considera una sesión o clase. | `[00:09:05]` |
| 10 | Si una clase coincide con un día no lectivo, ¿se pierde o se puede recuperar? | En la universidad del cliente, normalmente se pierde y no se recupera. Aunque sería posible recuperarla, no suele hacerse. | `[00:09:45]` |
| 11 | ¿La agenda debe organizarse por días, por semanas o de ambas formas? | Debe permitir consultar la planificación tanto por días como por semanas. | `[00:10:55]` |
| 12 | ¿Existen horarios fijos de tutorías o se realizan según las necesidades de los alumnos? | No existen horarios fijos de tutorías. El cliente pide a los alumnos que le escriban un correo explicando sus dudas. Si la duda puede afectar a más estudiantes, la resuelve en clase; si es individual, organiza una tutoría específica. | `[00:11:15]` |
| 13 | Cuando una tarea lleva mucho tiempo sin realizarse, por ejemplo, 180 días, ¿el sistema solamente avisa o también aumenta su prioridad? | Solamente debe avisar. Hay tareas poco importantes que pueden permanecer pendientes durante mucho tiempo y no deben aumentar automáticamente su prioridad. | `[00:13:35]` |
| 14 | ¿Todas las tareas tienen una fecha límite? | No. Existen tareas sin fecha límite, que pueden mantenerse pendientes de forma indefinida. | `[00:14:25]` |
| 15 | ¿Cómo se gestionan las tareas que no tienen una fecha límite, como mejorar un recurso didáctico? | Se van realizando progresivamente cuando hay tiempo disponible, por ejemplo, durante las propias sesiones de clase, probando diferentes enfoques para mejorar el recurso. | `[00:14:55]` |
| 16 | ¿El investigador debe tener responsabilidades diferentes a las del docente? | El perfil universitario contempla tanto la docencia como la investigación. Investigar puede implicar desarrollar conocimientos, resolver problemas, publicar resultados y participar en proyectos que incluyen tareas de investigación, desarrollo y publicación. | `[00:15:35]` |
| 17 | ¿Las tareas de investigación podrían gestionarse igual que las tareas docentes? | Sí. Se podrían utilizar las mismas tareas y añadir un identificador, como un color o una etiqueta, para distinguir si pertenecen a la docencia o a la investigación. | `[00:17:30]` |

## 4. Información nueva del cliente

### 4.1. El investigador no se puede quitar

Le dijimos que en nuestro modelo el investigador se quedaba aislado y le preguntamos si podíamos quitarlo. Respondió que **no**:

> *"No, no se puede cargar. Puedes asignarle tareas tipo proyecto o investigaciones a secas… Pueden ser mini proyectos o proyectos grandes con tareas específicas dentro del proyecto."* (00:45)

Lo que hace un investigador (16:25):
- **Investigar**, a veces por interés propio, sin obligación de publicar.
- **Publicar.**
- **Proyectos**, que a su vez tienen tareas de investigación, publicación y desarrollo.

No quiere que entremos en mucho detalle, porque **en esta universidad la investigación tiene poco peso** y pesa más la docencia (17:00–17:30). Nos propuso una solución sencilla:

> *"Las tareas, las mismas de docencia, podrían ser de investigación y con simplemente un identificador que ayude al profesor a saber si es de investigación o de docencia, como un color o una etiqueta o algo, ya está."* (17:35)

### 4.2. Cuándo se divide una tarea en subtareas

> *"Cuando sea necesario. Cuando tú lo creas conveniente."* (02:40)

Su ejemplo, construir una bici (02:40–03:30):

```
Construir una bici
└─ Pintar la bici
    ├─ Lijar
    ├─ Masillar
    ├─ Lijar otra vez
    ├─ Imprimar
    └─ Pintar
```

Cada subtarea *"a su vez son tareas porque se pueden segmentar en más subtareas"*.

### 4.3. Tareas en orden o a la vez

Las tareas pueden ir **en orden** (secuenciales) o **a la vez** (en paralelo):

> *"Secuencialmente es cuando unas necesitan de otras y en paralelo es cuando no hay necesidad entre ellas."* (03:55–04:30)

En la bici, por ejemplo, no se puede pintar antes de lijar.

### 4.4. Quién hace cada tarea

Al hablar de tareas en paralelo mencionó que **no siempre las hace él**:

> *"Si son en paralelo y las tiene que ejecutar un agente, el agente podrá ser la persona u otra persona, si alguien está colaborando contigo, o un agente artificial."* (03:55)

Es una idea nueva que puede ampliar mucho el sistema (ver pregunta 1 del apartado 9).

### 4.5. El tiempo de una tarea

(05:00–05:40)

- Cada tarea tiene un **tiempo de ejecución**: lo que el profesor calcula que le va a llevar. *"Suele llevarse más tiempo de lo que uno estima."*
- Tiene una **hora de comienzo**. Con la duración se calcula a qué hora debería acabar.
- Si no da tiempo, se puede **cortar y seguir en otro momento** o **alargar** el rato que se le está dedicando.

### 4.6. Tareas cortadas: no realizadas

Una tarea no se parte en trozos de tiempo. Si se puede dividir, él mismo crea subtareas. Y si le interrumpen, la tarea se queda **entera como no realizada**:

> *"Si una tarea la puedo partir en diferentes trozos, ya crearé esas subtareas… Y no me pondré a hacer una tarea si veo que no me va a dar tiempo… Igual me viene alguien y me dice, tenemos que irnos a no sé dónde. Pues entonces tendré que cortarla y se quedará como no realizada… Igual tengo que replanificar los tiempos. Pero la tarea se queda sin hacer."* (06:55–07:40)

### 4.7. Todas las tareas se pueden mover

Solo las clases son fijas. Las tareas se consideran todas movibles; si alguna no se puede mover, él lo tendrá en cuenta (08:35). Ejemplo: una reunión que convoca otra persona en teoría no se mueve, pero se la pueden cambiar de hora otros (08:50).

### 4.8. Exámenes

**Preparar el examen son tareas; el examen en sí es una clase** (09:25).

### 4.9. Clases que se pierden

Si una clase cae en un día no lectivo, **se pierde y no se recupera**. Le pasa a menudo en el segundo cuatrimestre con los días no lectivos que no se avisan con tiempo (10:00–10:35). Se podría recuperar, pero no suele hacerse. Si quiere recuperarla, puede crearse una **tarea de recuperación de clase** (10:40–10:45).

### 4.10. Seminarios de final de cuatrimestre

En sus asignaturas hace **seminarios** al final del cuatrimestre, después de que acaben las clases. Los trata **como clases normales**: los alumnos repasan ejercicios (11:30–12:00).

### 4.11. Cómo funcionan sus tutorías

No tiene horas fijas de tutoría; otros profesores sí las tienen (12:05). Su forma de trabajar (12:05–13:00):

1. Si un alumno tiene una duda, le pide que se la mande por **email**.
2. Si es una duda que pueden tener otros alumnos, la **resuelve en clase**, para que la oigan todos.
3. Si el alumno está muy perdido, le da una **tutoría individual**.
4. Si el tema es muy importante, **abre la tutoría a otros alumnos**.
5. Las tutorías las planifica **fuera de clase**.

### 4.12. Tareas sin fecha límite

Hay tareas sin fecha, por ejemplo *"mejorar un determinado recurso didáctico"*. No suele dedicarles un rato aparte; las va trabajando poco a poco en clase, probando distintas formas de explicar (14:55–15:35).

### 4.13. Agenda

Quiere ver la agenda **por día y por semana** (11:05).

## 5. Cambios en los requisitos

**Leyenda:** C = confirmado por el cliente · P = el cliente lo ve bien, pero no es obligatorio · Q = no está claro, hay que preguntarlo.

### 5.1. Nuevos

**Requisitos funcionales**

| ID | | Requisito | Minuto |
|-|:-:|-|-|
| RF-25 | C | Como investigador, crear proyectos (pequeños o grandes), investigaciones y publicaciones, cada uno con sus propias tareas. | 00:45 · 16:25 |
| RF-26 | C | Distinguir a simple vista, con una etiqueta o un color, si una tarea es de docencia o de investigación. | 17:35 |
| RF-27 | C | Indicar si las subtareas van en orden (una necesita que acabe otra) o se pueden hacer a la vez. | 03:55–04:30 |
| RF-28 | Q | Indicar quién hace cada tarea: el profesor, un colaborador o un agente artificial. | 03:55 |
| RF-29 | C | Cada tarea tiene una hora de comienzo; la hora de fin se calcula con el tiempo estimado. | 05:00 |
| RF-30 | C | Poder alargar una tarea en curso o cortarla. Si se corta, queda como no realizada y se vuelve a planificar. | 05:00 · 07:00–07:40 |
| RF-31 | C | Registrar los exámenes como clases y su preparación como tareas. | 09:25 |
| RF-32 | P | Crear una tarea de "recuperar clase" si el profesor quiere recuperar una clase perdida. | 10:40–10:45 |
| RF-33 | C | Añadir clases extra, como los seminarios de final de cuatrimestre, que funcionan igual que una clase normal. | 11:30 |

**Reglas de negocio**

| ID | | Regla | Minuto |
|-|:-:|-|-|
| RN-09 | C | Todas las tareas se pueden mover. Solo las clases son fijas. | 08:35 |
| RN-10 | C | El aviso de antigüedad no cambia la prioridad: solo informa. | 13:55 |
| RN-11 | C | Una clase que cae en día no lectivo se pierde; no se recupera sola. | 10:00 |
| RN-12 | C | Una tarea interrumpida cuenta como no realizada entera, no a medias. | 07:30 · 08:05 |
| RN-13 | C | Si una tarea necesita que acabe otra, no puede hacerse antes que ella. | 03:55 |
| RN-14 | C | No hay horas fijas de tutoría; se planifican fuera de clase cuando hacen falta. | 11:30 · 12:05 |
| RN-15 | C | Una subtarea es una tarea más: se puede dividir y se completa por su cuenta. | 02:40 · 08:05 |

### 5.2. Modificados

| ID | Antes | Ahora | Minuto |
|-|-|-|-|
| RF-06 | Q · Marcar las clases que hay que recuperar; falta saber cómo. | C · Una clase en día no lectivo se pierde. Si el profesor quiere recuperarla, crea una tarea (RF-32). | 10:00–10:45 |
| RF-14 | Q · Fecha límite; falta saber si es obligatoria. | C · La fecha límite es **opcional**: hay tareas generales sin fecha. | 14:35–14:55 |
| RF-15 | C · Avisar de tareas que llevan mucho tiempo sin hacerse. | C · Se mantiene, aclarando que **solo avisa** y no sube la prioridad. | 13:55 |
| RF-16 | C · Subtareas con varios niveles. | C · Se dividen cuando el profesor lo crea conveniente; cada subtarea es una tarea completa. | 02:40 |
| RF-19 | C · Ver la agenda del día. | C · Ver la agenda **por día y por semana**. | 11:05 |

### 5.3. Descartados

| ID | Requisito | Motivo |
|-|-|-|
| — | Marcar tareas como fijas o movibles | Todas las tareas se pueden mover (08:35). |
| — | Horario fijo de tutorías | El cliente no tiene horas fijas (11:30). |
| — | Partir una tarea en varios trozos de tiempo | Si se puede partir, el profesor crea subtareas (06:55). |

## 6. Cambios en el alcance

| | Cambio | Motivo |
|-|-|-|
| Entra | Perfil de investigador: proyectos, investigaciones y publicaciones, con sus tareas. | 00:45 · 16:25 |
| Entra | Clases extra (seminarios) y exámenes como clases. | 09:25 · 11:30 |
| Sale | Detallar los tipos de investigación, publicaciones o proyectos. | *"No quiero daros tanto detalle"*: la investigación tiene poco peso aquí (17:00). |
| Pendiente | Tareas hechas por otras personas o por un agente artificial. | Lo mencionó (03:55), pero haría que el sistema fuera para varios usuarios. Hay que confirmarlo. |

## 7. Modelado

### 7.1. Diagramas actualizados

En esta sesión enseñamos el modelo v1 (sesión 1). Con lo hablado en las dos sesiones hemos hecho la **versión 2**. 

- [Versión 2.1](../../images/pizarras/v2.1.png) · [Versión 2.2](../../images/pizarras/v2.2.png) · [Versión 2.3](../../images/pizarras/v2.3.png)

### 7.2. Cambios respecto a la versión anterior

| Cambio | Elemento | Motivo |
|-|-|-|
| Añadido | **Profesor** con dos perfiles: **Docente** e **Investigador** | Todo profesor tiene los dos perfiles (16:25). Comparten calendario, horario de trabajo y agenda. |
| Modificado | **Docente** | Se queda con todo lo de docencia: asignaturas, clases y sus tareas (preparar clase, emails, tutorías, reuniones, Campus…). |
| Añadido | **Investigador** | Recupera su sitio en el modelo (*"no se puede cargar"*, 00:45). Tiene los proyectos, las investigaciones y las publicaciones (16:25). |
| Añadido | **Proyecto**, **Investigación** y **Publicación** | Los tres trabajos del investigador, cada uno con sus tareas. El proyecto puede ser pequeño o grande (00:45). |
| Añadido | Etiqueta **docencia / investigación** en la tarea | No la escribe el profesor: sale de si la tarea es del docente o de un trabajo de investigación. Se muestra como color o etiqueta (17:35). |
| Añadido | Relación "**necesita**" entre tareas | Para las tareas que van en orden (03:55). |
| Añadido | **Hora de comienzo** y **hora de fin prevista** en el hueco de la agenda | El cliente habla de tiempo de ejecución y hora de comienzo (05:00). La hora de fin se calcula sumando las dos. |
| Añadido | Estado **no realizada** en la tarea | Para las tareas cortadas a medias (07:30). |
| Añadido | Tipos de clase **examen** y **seminario** | 09:25 · 11:30 |
| Añadido | Tipos de tarea **preparar examen** y **recuperar clase** | 09:25 · 10:45 |
| Modificado | Hueco en la agenda | Antes, una tarea podía ocupar varios huecos; ahora ocupa **uno**. Si se corta, se vuelve a planificar entera (06:55). |
| Modificado | Duración de la tarea | Pasa a llamarse **tiempo de ejecución**, como lo llama el cliente (05:00). |
| Modificado | Clase | El tipo de clase y el aula pasan a la propia clase, porque los seminarios no vienen del horario de Ordenación Académica (11:30). |
| Eliminado | Estado "a recuperar" y relación "una clase recupera otra" | Las clases de días no lectivos se pierden; si se quiere recuperar una, se crea una tarea de recuperar clase (10:00–10:45). |
| Eliminado | Tipo de tarea "examen" | El examen es una clase; lo que queda como tarea es prepararlo (09:25). |
| Sin cambios | Tutoría | Sigue siendo un tipo de tarea; no hay horario fijo (11:30). |

## 8. Glosario: términos nuevos o corregidos

| Término | Definición |
| :--- | :--- |
| **Agenda** | Herramienta consultada por el docente para visualizar los huecos por día o semana. |
| **Asignatura** | Materia impartida en un cuatrimestre que se divide en sesiones y conlleva tareas docentes. |
| **Calendario Acad.** | Planificación del curso académico que sigue el docente y se compone de días. |
| **Día** | Fecha del calendario catalogada como lectiva, no lectiva o festiva. |
| **Docente** | Profesor que imparte asignaturas, cumple una jornada y consulta su agenda. |
| **Hueco** | Franja horaria libre u ocupada dentro de una jornada para ubicar sesiones o tareas. |
| **Investigador** | Perfil de docente que realiza tareas de investigación y cuenta con sexenios e investigaciones en curso. |
| **Jornada** | Franja de horario laboral (inicio y fin) ubicada dentro de un día. |
| **Recurso** | Documento, material o software asociado a una tarea. |
| **Sesión** | Clase teórica, práctica o examen con horario definido dentro de una asignatura. |
| **Tarea** | Actividad a realizar con título, importancia, tiempos y fechas límite o de creación. |
| **Tarea Docente** | Tarea vinculada a una asignatura (tutoría o examen) que ocurre antes, durante o después. |
| **Tarea Invest.** | Tarea realizada por un investigador sobre investigación, proyecto o publicación. |


## 9. Acuerdos y tareas del grupo

| | Tarea | Responsable | Fecha límite |
|:-:|-|-|-|
| ☑ | Transcribir la grabación de la sesión 2 | Alejandra Cuesta | 12/11 |
| ☑ | Hacer el modelo del dominio v2 con los cambios del apartado 7.2 | Todos | 12/11 |

---

**Fuentes de esta sesión:** grabación de la reunión del 12/11/2026 ([transcript sesión 02](transcripts/sesion02.md)) · transcripción anterior ([transcript sesión 01](transcripts/sesion01.md)).

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>