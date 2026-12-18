<div align="right">

<sub>[Inicio](../../README.md) · [Estructura](../../ESTRUCTURA.md) · [RUP](../../RUP/README.md) · [Documentación](../README.md) · [Sesion 01](sesion01.md) · [Sesion 02](sesion02.md) · [Sesion 03](sesion03.md) · **Sesion 04 Final** · [Transcript](./transcripts/sesion04_presentacion_final.md) · [Uso de IA](../../AI-uso.md)</sub>

</div>

# SESIÓN 04 FINAL · 17/12/2026

<div align="center">

| | |
|-|-|
| **Tipo** | Presentación final del proyecto — Planificador Docente |
| **Cliente del proyecto** | José Manuel Breñosa |
| **Profesor** | Manuel Masías |
| **Grupo** | 4 |
| **Coordinación** | @Alejandracuesta |
| **Redacta el acta** | Daniel Cotarelo Calderón |
| **Duración** | 01:16:18 |
| **Grabación** | Sí · [Transcript](./transcripts/sesion04_presentacion_final.md) |

</div>

## Índice

1. [Asistencia](#1-asistencia)
2. [Objetivo de la sesión](#2-objetivo-de-la-sesión)
3. [Preguntas y respuestas durante la exposición](#3-preguntas-y-respuestas-durante-la-exposición)
4. [Observaciones del profesor](#4-observaciones-del-profesor)
5. [Cambios en los requisitos](#5-cambios-en-los-requisitos)
6. [Cambios en el alcance](#6-cambios-en-el-alcance)
7. [Modelado](#7-modelado)

---

## 1. Asistencia

<div align="center">

| Integrante | Asiste |
|-|:-:|
| Alejandra Cuesta | ✅ |
| Ismael Cobo | ✅ |
| Alejandro de la Peña | ✅ |
| Juan Carlos Quintana | ✅ |
| José Luis de la Asunción | ✅ |
| Emilio Muciño | ✅ |
| Daniel Cotarelo | ✅ |
| **Total** | **7/7 (100 %)** |

</div>

## 2. Objetivo de la sesión

Presentar al profesor Masías el resultado final del proyecto Planificador Docente, mostrando el trabajo realizado por el Grupo 4 durante el semestre a partir de las necesidades y acuerdos establecidos en las reuniones con el cliente, José Manuel Breñosa. A través del repositorio de GitHub, el grupo expone la documentación, los modelos desarrollados, las decisiones de ingeniería adoptadas y la metodología de trabajo seguida, explicando cómo se han trasladado las necesidades del cliente al modelado del sistema y recogiendo las observaciones finales del profesor.

**Material que llevamos:**

- Repositorio de GitHub y documentación de las sesiones con el cliente.
- Presentación del proyecto en el README principal, cronograma, planificación y seguimiento de actividades.
- Modelo del dominio: diagramas de clases, modelo formal y diagramas de estados de tarea y sesión de clase.
- Actores, casos de uso y diagramas de contexto de docente y administrador.
- Detalle de casos de uso, con revisión de la especificación de definir calendario académico.
- Archivos fuente PlantUML, imágenes SVG y registro de las iteraciones de modelado.

## 3. Preguntas y respuestas durante la exposición

Esta reunión no corresponde a una nueva sesión de requisitado. Se recogen las principales preguntas formuladas durante la presentación y las respuestas del grupo o las aclaraciones del profesor, con su referencia temporal en el transcript.

| Nº | Pregunta / cuestión | Respuesta o aclaración | Tiempo |
|:-:|-|-|:-:|
| 1 | ¿En qué se diferencia el proyecto de BreñoTask? | El planificador docente se centra en organizar el trabajo propio, con tareas y subtareas, no en delegarlas a otras personas. | 00:00:00–00:01:57 |
| 2 | ¿Cuál es el ámbito del planificador? | Se orienta a la Universidad Europea del Atlántico, incluyendo la docencia y la investigación. | 00:01:33–00:02:14 |
| 3 | ¿Por qué utilizar texto en el README en lugar de diagramas? | Se pretendía facilitar la lectura al cliente. Masías propone partir de modelos estructurados y generar las explicaciones a partir de ellos. | 00:02:31–00:06:22 |
| 4 | ¿Por qué conservar la información de reuniones dentro del repositorio? | Facilita el trabajo en local y las referencias a actas y transcripciones. El profesor recomienda evitar duplicidades y valorar Discussions. | 00:07:03–00:10:42 |
| 5 | ¿Cómo se realiza el seguimiento del trabajo? | El grupo utiliza una tabla y una imagen generada con Gemini. Masías muestra una alternativa basada en issues y GitHub Projects. | 00:11:43–00:14:55 |
| 6 | ¿Por qué hay prefijos y alias en el código PlantUML? | Se utilizan para distinguir paquetes y clases, especialmente cuando comparten nombre. Masías propone resolver la ambigüedad mediante la nomenclatura del modelo. | 00:20:00–00:25:19 |
| 7 | ¿Qué diferencia hay entre el sentido de lectura de una asociación y una flecha de navegabilidad? | El sentido permite aclarar cómo se lee la relación; la navegabilidad tiene implicaciones adicionales de modelado que se estudiarán posteriormente. | 00:26:45–00:30:10 |
| 8 | ¿Cada transición de estado es un caso de uso? | Puede ayudar a identificar casos de uso, pero no debe darse por supuesto de forma mecánica. Conviene describir las acciones y contemplar los casos límite. | 00:31:22–00:36:08 |
| 9 | ¿Tiene sentido crear o eliminar un día? | Una fecha ya existe. Puede tratarse como atributo o criterio de filtrado; la clasificación de las fechas depende del calendario académico. | 00:42:12–00:49:30 |
| 10 | ¿Cómo se relacionan calendario, agenda y jornada? | Se recomienda aclarar las responsabilidades de cada elemento y valorar el calendario personal, sin asumir que todos los docentes tienen idénticas vacaciones. | 00:50:00–00:52:00 |
| 11 | ¿Cuál es la entidad central del sistema? | La tarea, no la asignatura. Las tareas pueden estar relacionadas con asignaturas, la agenda y otros elementos del dominio. | 00:52:12–00:53:24 |
| 12 | ¿Qué significa iniciar jornada automáticamente? | El grupo explica que sirve para recordar las tareas previstas. El profesor recomienda distinguir notificar o recordar de registrar un inicio de jornada real. | 00:54:38–00:57:56 |
| 13 | ¿Quién inicia y finaliza una sesión de clase? | El actor Tiempo puede conocer el horario previsto, pero no verificar que una clase haya comenzado. Si se registra expresamente el inicio o fin, debe hacerlo el docente. | 00:58:48–01:04:14 |
| 14 | ¿Cómo puede comprobarse lo realizado durante la jornada? | Se plantea, como alternativa intermedia al registro de cada actividad, un informe al final del día para indicar qué tareas se han realizado. | 01:04:16–01:05:10 |
| 15 | ¿Qué diferencia hay entre consultar el día, las sesiones y las tareas? | El día presenta sesiones y tareas de una fecha; las consultas independientes muestran la información correspondiente a cada elemento. | 01:06:38–01:08:21 |
| 16 | ¿Qué es un recurso dentro del planificador? | El grupo recuerda que, según Breñosa, una tarea puede disponer de uno o varios recursos. | 01:08:21–01:08:49 |
| 17 | ¿Cómo se debe estructurar el detalle de definir calendario académico? | Indicar cada dato y acción en su propia línea y comprobar que el actor pueda abandonar el caso de uso desde los estados adecuados. | 01:11:09–01:15:16 |

## 4. Observaciones del profesor

### 4.1. Dar protagonismo a la ingeniería del software

El profesor señala que los modelos deben ser la pieza central del proyecto y que la documentación debe reflejar los conocimientos adquiridos durante la asignatura. Propone transformar primero el lenguaje natural del cliente en modelos estructurados, identificar las posibles ambigüedades y, a partir de ellos, generar explicaciones accesibles.

También sugiere representar un día en la vida del docente mediante un diagrama de secuencia, en lugar de utilizar únicamente texto. El ejemplo del plano de una vivienda sirve para ilustrar que lo primero que debería verse al acceder al repositorio es el modelo del dominio, no una extensa descripción de los autores o de la organización del grupo.

**Evidencia:** 00:02:31–00:06:22 · 00:15:12–00:18:30 · 01:15:16.

### 4.2. Organización del repositorio y fuente única de verdad

Masías recomienda reducir la cantidad de texto del README principal y facilitar la navegación hacia los diferentes artefactos mediante enlaces.

Explica el concepto de **fuente única de verdad**, con el objetivo de no repetir información ni tener que mantener sincronizados varios documentos que contienen lo mismo. Muestra cómo organiza sus reuniones mediante GitHub Discussions, donde registra el orden del día, los comentarios y sus fechas.

El grupo explica que mantener las actas y las transcripciones como archivos facilita el trabajo en local. El profesor presenta Discussions como alternativa, no como una imposición de cambiar toda la organización actual.

**Evidencia:** 00:07:03–00:10:42 · 00:37:05–00:39:30.

### 4.3. Planificación y seguimiento de las actividades

El profesor muestra GitHub Projects como alternativa para gestionar el seguimiento de las actividades a partir de los issues y sus subtareas, aprovechando los estados registrados por GitHub en lugar de mantener información duplicada de forma manual.

También propone simplificar las tablas existentes, incorporando los enlaces directamente en el nombre de la actividad en lugar de utilizar una columna independiente.

**Evidencia:** 00:11:43–00:14:55.

### 4.4. Claridad y coherencia en la nomenclatura

Durante la revisión del código PlantUML, Masías recomienda utilizar nombres completos y evitar las abreviaturas, los alias, los prefijos y los comentarios que no aportan información.

El caso del paquete `Tarea` y la clase `Tarea` pone de manifiesto una ambigüedad. En vez de introducir únicamente un prefijo técnico para diferenciarlos, el profesor sugiere revisar el nombre del paquete. Se menciona «Actividades» como una posible denominación, que agruparía las tareas y los recursos.

También aconseja distinguir entre una sesión de acceso al sistema y una sesión de clase, utilizando denominaciones como `iniciarSesion()` e `iniciarSesionDeClase()` cuando corresponda.

**Evidencia:** 00:18:46–00:26:09 · 00:36:08 · 00:59:00–01:01:15.

### 4.5. Sentido de lectura de las relaciones

En el diagrama de clases, las relaciones deben expresar claramente quién realiza la acción, independientemente de dónde estén situadas las clases.

Por ejemplo, el docente sigue el calendario académico y consulta la agenda. Para indicarlo, Masías propone utilizar el sentido de lectura junto al nombre de la relación, sin emplear flechas de navegabilidad únicamente con esa finalidad. Recomienda seguir un criterio uniforme en todo el modelo.

**Evidencia:** 00:26:45–00:30:10.

### 4.6. Diagramas de estados y casos límite

El profesor recomienda identificar las transiciones de estado y estudiar situaciones que no formen parte del flujo principal o *happy path*.

Durante la revisión de las sesiones de clase se plantea si una sesión que ya está en curso puede cancelarse, por ejemplo, si una interrupción obliga a suspender una clase o una evaluación. El grupo explica que había considerado que una clase iniciada se daba por impartida o finalizada; el profesor indica que esa restricción debe contrastarse con el cliente.

La finalidad del modelado es identificar esas posibilidades antes de programar y permitir que sea el cliente quien determine cuáles tienen sentido para el sistema.

**Evidencia:** 00:31:22–00:36:08.

### 4.7. Identificación de casos de uso y tratamiento del día

El profesor recuerda que las operaciones de alta, consulta, modificación y baja constituyen una heurística para identificar casos de uso, no una obligación de asignar cuatro operaciones a cada entidad.

Se cuestiona si Día debe ser una entidad independiente o si resulta más apropiado representar la fecha como atributo de otros elementos del dominio. Una fecha no se crea ni se elimina. Para consultar las tareas de una fecha concreta puede utilizarse un filtro. El calendario académico, por su parte, determina si la fecha es lectiva, no lectiva o festiva y permite administrar esa clasificación.

El grupo plantea retirar el caso de uso definir día tal como estaba concebido, sin perder la capacidad de gestionar las fechas del calendario académico.

**Evidencia:** 00:42:12–00:49:30 · 00:54:06–00:54:38.

### 4.8. Relación entre calendario, agenda y jornada

Masías propone aclarar la relación entre el calendario académico, la agenda y la jornada, ya que el modelo presenta parte de esa información a través de Día.

Se plantea la posibilidad de distinguir el calendario académico común de un calendario personal del docente, que refleje vacaciones u otras fechas no disponibles. También se recuerda que la tarea es el núcleo del planificador, aunque pueda relacionarse con asignaturas, sesiones u otros elementos del dominio.

La propuesta del calendario personal queda pendiente de valorar con el cliente.

**Evidencia:** 00:50:00–00:53:24.

### 4.9. Registro de la jornada y de las sesiones de clase

El sistema puede conocer el horario y las tareas previstas, pero no puede garantizar automáticamente que el docente haya empezado a trabajar, haya completado una tarea o esté impartiendo una clase.

El grupo aclara que iniciar jornada se había planteado para facilitar los avisos de las tareas. El profesor recomienda distinguir esos recordatorios de un registro real de la jornada y evitar convertir el planificador en un sistema de fichaje.

Respecto a las sesiones de clase, se presentan tres alternativas:

- Considerar su estado de manera implícita a partir del horario planificado.
- Permitir que el docente registre de forma explícita el inicio y la finalización de la clase.
- Ofrecer un informe al final de la jornada para que el docente indique lo que ha realizado y lo que queda pendiente.

La alternativa elegida debe responder a las necesidades del cliente; no queda validada en esta presentación.

**Evidencia:** 00:54:38–01:05:10.

### 4.10. Diagramas de contexto y actores

El profesor valora positivamente que los diagramas de contexto permitan recorrer el flujo de la aplicación y conocer las condiciones de apertura de cada elemento.

Recomienda utilizar un vocabulario uniforme, evitar estados duplicados que representan la misma información y diferenciar las vistas de las tareas, las sesiones y el día completo. También indica que las asociaciones simples entre actores y casos de uso deben dibujarse sin flechas, distinguiéndolas de las relaciones que requieren otra notación UML.

**Evidencia:** 01:05:33–01:09:52.

### 4.11. Detalle de casos de uso

Durante la revisión de definir calendario académico, Masías recomienda descomponer la descripción de las acciones: un dato o una acción por línea, en lugar de agrupar varios elementos en una frase.

Se observa que los bucles pueden ser adecuados, por ejemplo para filtrar resultados o repetir una consulta, siempre que formen parte intencionada del comportamiento del caso de uso. El grupo identifica un posible problema con la validación del archivo: la cancelación solo parece estar disponible cuando se han introducido datos válidos. Queda pendiente comprobar las alternativas y las salidas de esa especificación.

Finalmente, el profesor insiste en utilizar diagramas o estructuras claras y reducir la prosa en el informe final.

**Evidencia:** 01:10:10–01:16:19.

## 5. Cambios en los requisitos

Esta presentación se realiza ante el profesor, no ante el cliente. Por tanto, las observaciones técnicas no se registran como requisitos nuevos ni como cambios validados por Breñosa.

### 5.1. Nuevos

Ninguno confirmado. Se plantean como posibilidades el calendario personal y el informe de jornada.

### 5.2. Modificados

Ninguno confirmado. Se recomienda revisar la interpretación de definir día, iniciar jornada y comenzar o finalizar sesión de clase, entre otros aspectos del modelado.

### 5.3. Descartados

Ninguno confirmado por el cliente. Se cuestiona la creación de fechas como tal y la incorporación de un control de fichaje, que excedería la finalidad del planificador si solo se necesitan recordatorios.

## 6. Cambios en el alcance

Sin cambios confirmados.

El sistema continúa siendo un planificador del trabajo propio del docente de la Universidad Europea del Atlántico, con tareas vinculadas a la docencia y la investigación. No se acuerda incorporar delegación de tareas ni un sistema de control de asistencia o fichaje. Las posibilidades mencionadas durante la exposición quedan como propuestas de revisión, no como una ampliación aprobada.

## 7. Modelado

### 7.1. Diagramas revisados

Durante la presentación se recorren los siguientes artefactos. En esta acta se registra su revisión, no se afirma que las modificaciones propuestas ya se hayan incorporado.

| Artefacto | Aspectos revisados |
|-|-|
| Modelo del dominio (diagrama de clases y modelo formal) | Nombres completos, agrupación en paquetes, relaciones y entidad central. |
| Diagrama de estados de sesión de clase | Transiciones, significado de los estados y tratamiento de cancelaciones o interrupciones. |
| Diagrama de estados de tarea | Coherencia entre estados y acciones, y representación estructurada. |
| Actores y casos de uso | Heurística CRUD, nomenclatura, responsabilidad del actor Tiempo y notación de asociaciones. |
| Diagramas de contexto de docente y administrador | Estados de navegación, vistas de día, tareas y sesiones, acceso a recursos y calendario académico. |
| Detalle de definir calendario académico | Introducción manual o mediante archivo, revisión de datos, confirmación, cancelación y validación. |

Los diagramas y sus correspondientes fuentes PlantUML se consultan desde el [índice de RUP](../../RUP/README.md).

### 7.2. Cambios propuestos respecto a la versión presentada

| Cambio propuesto | Elemento | Motivo / evidencia |
|-|-|-|
| Revisar | README principal | Dar protagonismo al modelo del dominio y reducir la prosa (00:15:57). |
| Valorar | Diagrama de secuencia | Representar un día en la vida del docente (00:02:31). |
| Renombrar / simplificar | Clases, relaciones, paquetes y alias | Evitar abreviaturas, prefijos innecesarios y ambigüedades (00:20:00–00:26:09). |
| Revisar | Paquete Tarea | Diferenciarlo de la clase Tarea; se plantea «Actividades» (00:23:27–00:24:17). |
| Añadir | Indicadores de sentido de lectura | Aclarar las relaciones sin introducir navegabilidad innecesaria (00:26:45–00:30:10). |
| Valorar | Transición En curso → Cancelada de sesión de clase | Contemplar circunstancias excepcionales; consultar al cliente (00:32:18–00:35:33). |
| Revisar | Día y definir día | Distinguir la fecha, la clasificación del calendario y el filtrado de tareas (00:42:12–00:49:30). |
| Revisar | Calendario, agenda y jornada | Explicitar su significado y relaciones; valorar calendario personal (00:50:00–00:52:00). |
| Revisar | Relaciones de Tarea | Mantener la tarea como núcleo del planificador (00:52:12–00:53:24). |
| Revisar | Iniciar jornada | Distinguir el recordatorio del registro de una jornada realmente iniciada (00:54:38–00:57:56). |
| Renombrar / revisar | Sesión de clase | Evitar la confusión con iniciar y cerrar sesión del sistema (00:59:00–01:01:15). |
| Valorar | Inicio y finalización de sesión de clase | Distinguir estado previsto e inicio registrado por el docente; consultar al cliente (01:01:41–01:04:14). |
| Valorar | Informe de jornada | Posible alternativa intermedia al fichaje o registro individual de actividades (01:04:16–01:05:10). |
| Revisar | Asociaciones de actores y casos de uso | Emplear línea sin flecha en la asociación simple (01:05:56–01:06:14). |
| Revisar | Estados y vistas del diagrama de contexto | Unificar vocabulario y evitar duplicidades (01:06:38–01:08:21). |
| Revisar | Especificación de definir calendario académico | Separar datos y acciones; comprobar alternativas y salidas ante entradas inválidas (01:11:09–01:15:04). |

---

**Fuente de esta sesión:** [Transcript de la presentación final](./transcripts/sesion04_presentacion_final.md).

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
