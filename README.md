<picture>
  <source media="(prefers-color-scheme: dark)" srcset="portada/portada-oscuro.svg">
  <img src="portada/portada-claro.svg" alt="Planificador docente · Grupo 4 · Ingeniería del Software I">
</picture>

<div align="center">

**[La idea](#la-idea-en-un-día)** &nbsp;·&nbsp; **[Equipo](#el-proyecto-y-el-equipo)** &nbsp;·&nbsp; **[Sesiones](#sesiones-con-el-cliente)** &nbsp;·&nbsp; **[Modelo del dominio](#modelo-del-dominio)** &nbsp;·&nbsp; **[Casos de uso](#casos-de-uso)** &nbsp;·&nbsp; **[Estado](#estado-del-trabajo)** &nbsp;·&nbsp; **[Dónde está cada cosa](#dónde-está-cada-cosa)**

</div>

## La idea en un día

> *"Llegar, ver mi planificador y decir: «Hoy tengo: primero, leer email; segundo, preparar clase; tercero, reunión de coordinación con no sé qué; cuarto, tutoría de no sé cuánto»."*
>
> — El cliente, sesión 1 (02:56)

El cliente quiere una herramienta para **organizar su propio trabajo diario**, no un sistema para la universidad.

| | Qué tiene que hacer la aplicación |
|:-:|-|
| 📅 | **Saber cuándo puede trabajar**: el calendario académico (días festivos, no lectivos y lectivos), su jornada y sus clases, que son fijas porque las impone Ordenación Académica. |
| 🗂️ | **Guardar todo lo que tiene que hacer como tareas**, con tiempo estimado, importancia y fecha límite opcional. Cada tarea se puede **dividir en subtareas sin límite de niveles**: es lo que no encuentra en ningún otro programa. |
| 🧩 | **Colocar las tareas en los huecos libres** por orden de prioridad, sin pisar las clases. |
| ⚡ | **Ayudar a reorganizarse ante imprevistos**: si una tutoría o una reunión le quita tiempo, la tarea afectada se queda sin hacer y vuelve a planificarse. |
| 🔬 | **Distinguir la docencia de la investigación**: proyectos, investigaciones y publicaciones. |

> [!NOTE]
> Queda **fuera** del proyecto la reserva de aulas, las normas de horario de RRHH y adjuntar archivos a las tareas.

## El proyecto y el equipo

<table>
<tr>
<td valign="top" width="50%">

**Ficha**

| | |
|-|-|
| **Cliente** | Jose Manuel Breñosa, profesor-investigador de UNEATLANTICO |
| **Ámbito** | Grado en Ingeniería Informática |
| **Encargo** | Análisis y modelado (disciplina de requisitos), sin implementación |
| **Coordinación** | [@Alejandracuesta](https://github.com/Alejandracuesta) |

</td>
<td valign="top" width="50%">

**Grupo 4**

| Integrante | GitHub |
|-|-|
| Alejandra Cuesta · *coordinadora* | [@Alejandracuesta](https://github.com/Alejandracuesta) |
| Ismael Cobo | [@ismaelcobo](https://github.com/ismaelcobo)|
| Alejandro de la Peña | [@alejandrodelapena](https://github.com/alejandrodelapena) |
| Juan Carlos Quintana | [@juanquintanaing](https://github.com/juanquintanaing) |
| José Luis de la Asunción | [@UNE-Jose](https://github.com/UNE-Jose) |
| Emilio Muciño | [@Emiliomuci](https://github.com/Emiliomuci) |
| Daniel Cotarelo | [@Daniel-Cotarelo](https://github.com/Daniel-Cotarelo) |

</td>
</tr>
</table>

## Sesiones con el cliente

| Sesión | Fecha | Duración | De qué se habló | Acta | Transcripción |
|:-:|-|:-:|-|:-:|:-:|
| **01** | 27/10/2026 | 25:40 | Problema y necesidades: calendario, jornada, clases, tareas, subtareas, prioridades e imprevistos | [📄 Leer](documentos/sesiones/sesion01.md) | [🎙️ Leer](documentos/sesiones/transcripts/sesion01.md) |
| **02** | 12/11/2026 | 18:59 | Validación del primer modelo: perfil de investigador, tareas en orden o en paralelo, tareas cortadas, exámenes y tutorías | [📄 Leer](documentos/sesiones/sesion02.md) | [🎙️ Leer](documentos/sesiones/transcripts/sesion02.md) |

Cada acta sigue la [plantilla de sesión](documentos/README.md) y recoge la asistencia, lo que dijo el cliente con el minuto de la grabación, los requisitos, el glosario y las preguntas para la siguiente reunión.

## Modelo del dominio

Versión actual: **v4.2**, con atributos, en cuatro bloques: *Perfil y Tiempo*, *Docencia*, *Investigador* y *Tarea*.

<div align="center">

![Modelo del dominio v4.2](modelosUML/images/modeloDominioV4.2.svg)

<sub>Código fuente: [modeloDominioV4.2ConAtributos.puml](modelosUML/modeloDominioV4.2ConAtributos.puml)</sub>

</div>

<details>
<summary><b>Cómo ha ido cambiando el modelo</b> (v1 → v4.2)</summary>
<br>

| Versión | Qué cambió | Imagen |
|:-:|-|:-:|
| v1 | Primer boceto en pizarra, tras la sesión 1 | [Ver](images/v1.png) |
| v2 | Investigador con sus proyectos, publicaciones e investigaciones, tras la sesión 2 | [Ver](images/v2.3.png) |
| v3 | Jornada, Agenda y Hueco para planificar las tareas | [Ver](images/v3.png) · [Fuente](modelosUML/modeloDominioV3.puml) |
| v4 | Día y Examen; relaciones revisadas | [Ver](images/v4.png) · [Fuente](modelosUML/modeloDominioV4.puml) |
| v4.1 | Versión con atributos | [Ver](images/v4.1.png) · [Fuente](modelosUML/modeloDominioV4.1.puml) |
| **v4.2** | Tutoría y Examen pasan a ser tipos de Tarea Docente; Proyecto, Investigación y Publicación, tipos de Tarea Invest. | [Ver](modelosUML/images/modeloDominioV4.2.svg) · [Fuente](modelosUML/modeloDominioV4.2ConAtributos.puml) |

</details>

### Diagramas de estados

Las entidades del modelo que cambian con el tiempo:

| Entidad | Estados | Diagrama |
|-|-|:-:|
| **Tarea** | No planificada · Planificada · En curso · No terminada · Completada · Archivada | [Ver](modelosUML/images/diagramaEstadosTarea.svg) · [Fuente](modelosUML/diagramaEstadosTarea.puml) |
| **Sesión** | Programada · En curso · Impartida · Cancelada | [Ver](modelosUML/images/diagramaEstadosSesion.svg) · [Fuente](modelosUML/diagramaEstadosSesion.puml) |
| **Hueco** | Libre · Ocupado (por sesión o por tarea) | [Ver](modelosUML/images/diagramaEstadosHueco.svg) · [Fuente](modelosUML/diagramaEstadosHueco.puml) |

## Casos de uso

**Iteración 1**, en curso. Los casos de uso se agrupan por bloques, con el CRUD de cada entidad y las acciones propias del planificador.

| Actor | Quién es |
|-|-|
| **No registrado** | El profesor antes de tener cuenta: se registra como docente o como investigador e inicia sesión. |
| **Docente** | El profesor cuando organiza su docencia, sus tareas y su tiempo. |
| **Investigador** | El profesor en su perfil de investigación. Hereda de Docente, como en el modelo del dominio. |
| **Tiempo** | Lo que ocurre solo con el paso del tiempo, sin que nadie lo lance. |

| Bloque | Qué recoge | Diagrama |
|-|-|:-:|
| **Perfil** | Alta, consulta, cambios y baja del docente y del investigador; inicio de sesión | [Ver](modelosUML/images/casosDeUsoPerfil.svg) · [Fuente](modelosUML/casosDeUsoPerfil.puml) |
| **Tiempo** | Calendario académico, días, agenda, huecos y jornada | — |
| **Docencia** | Asignaturas, sesiones y tareas docentes | — |
| **Investigación** | Tareas de investigación | — |
| **Tareas** | Tareas, recursos, planificar y completar | — |

<details>
<summary><b>Pizarra de la primera iteración</b></summary>
<br>

<div align="center">

![Casos de uso · pizarra de la iteración 1](images/casosDeUso.png)

</div>

</details>

## Estado del trabajo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="portada/estado-oscuro.svg">
  <img src="portada/estado-claro.svg" alt="Estado del trabajo: modelo del dominio y diagramas de estados hechos; glosario y actores y casos de uso en curso; priorizar, detallar, prototipar y estructurar pendientes">
</picture>

<details>
<summary><b>Detalle de cada actividad</b></summary>
<br>

| Actividad | Estado |
|-|-|
| Modelo del dominio | ✅ v4.2 con atributos, pendiente de validar con el cliente |
| Diagramas de estados del dominio | ✅ Tarea, Sesión y Hueco |
| Glosario | 🟡 Incluido en las actas de cada sesión |
| Encontrar actores y casos de uso | 🟡 Iteración 1: actores y lista por bloques; diagrama de Perfil hecho |
| Priorizar casos de uso | ⏳ Pendiente |
| Detallar casos de uso | ⏳ Pendiente |
| Prototipar casos de uso | ⏳ Pendiente |
| Estructurar el modelo de casos de uso | ⏳ Pendiente |

</details>

## Dónde está cada cosa

<details>
<summary><b>Mapa del repositorio</b></summary>
<br>

| Carpeta o archivo | Contenido |
|-|-|
| [`documentos/sesiones/`](documentos/sesiones/) | Actas de cada sesión (`sesionNN.md`) |
| [`documentos/sesiones/transcripts/`](documentos/sesiones/transcripts/) | Transcripciones de las grabaciones, con marcas de tiempo |
| [`documentos/README.md`](documentos/README.md) | Plantilla para las actas de las sesiones |
| [`modelosUML/`](modelosUML/) | Fuentes PlantUML (`.puml`): modelo del dominio, diagramas de estados y casos de uso |
| [`modelosUML/images/`](modelosUML/images/) | Diagramas exportados en `.svg` |
| [`images/`](images/) | Versiones en `.png` y fotos de las pizarras |
| [`portada/`](portada/) | Imágenes de esta portada (versión clara y oscura) |
| [`AI-uso.md`](AI-uso.md) | Declaración del uso de inteligencia artificial |

</details>

## Cómo trabajamos

- **Un acta por sesión**, con la plantilla común. Los requisitos llevan un identificador continuo entre sesiones (RF-01, RF-02…) y una etiqueta de origen:

  | Etiqueta | Significa |
  |:-:|-|
  | **C** | Confirmado por el cliente |
  | **P** | Propuesto por el grupo |
  | **Q** | Pendiente de preguntar |
  | **X** | Descartado |

- **Todo con evidencia**: cada requisito o decisión cita el minuto de la grabación en que lo dijo el cliente. Lo que decide el grupo se marca como decisión propia y se valida en la siguiente sesión.
- **Diagramas en PlantUML**: la fuente en `modelosUML/` y la imagen exportada en `.svg`.
- **Uso de IA declarado** en [`AI-uso.md`](AI-uso.md).

<details>
<summary><b>Sobre las sesiones de requisitado</b> (normas de la asignatura)</summary>
<br>

Este es el repositorio de las sesiones de requisitado de la asignatura de Ingeniería del Software I de UNEATLANTICO.

Se desarrolla, en un caso real, la disciplina de requisitado, que es la puerta de entrada al desarrollo de una solución basada en software.

> Se ha demostrado, empírica y académicamente, que un porcentaje no menor de proyectos de software que fracasan lo hacen porque está mal llevada esta fase.

<div align=center>

![](https://raw.githubusercontent.com/mmasias/23-24-IdSw1-SDR/main/imagenes/modelosUML/trabajoRepos.svg)

</div>

**Algunas reglas**

- Reuniones oficiales (en horas de clase)
  - A estas debe asistir el 100% de los integrantes de los grupos.
  - Si a las reuniones asiste menos del 80% del grupo, la reunión se cancela y el grupo se da por cerrado. La evaluación se realiza de la forma tradicional (examen parcial, examen final).
- Reuniones extra: de acuerdo a lo pautado con el cliente.
- Se recomienda utilizar el repo del coordinador del grupo y las herramientas de GitHub para gestionar las reuniones y comunicaciones con el cliente, haciendo racional uso de la trazabilidad.
- Las imágenes, en la medida de lo posible en formato plantUML.
  - Todas las fuentes en la carpeta modelosUML y las imágenes exportadas, en formato svg.

</details>

---

<div align="center">
<sub>Ingeniería del Software I · Universidad Europea del Atlántico · 2026–2027 · <a href="https://github.com/mmasias/idsw1">Temario de la asignatura</a></sub>
</div>
