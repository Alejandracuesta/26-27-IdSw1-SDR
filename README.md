<div align="right">

<sub>**Inicio** · [Estructura del repositorio](ESTRUCTURA.md) · [RUP](RUP/README.md) · [Documentación](docs/README.md)</sub>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/portada-oscuro.svg">
  <img src="images/portada/portada-claro.svg" alt="Planificador docente · Grupo 4 · Ingeniería del Software I">
</picture>

<div align="center">

### El día a día de un profesor-investigador, planificado

Análisis y modelado de requisitos con RUP · Ingeniería del Software I · Grupo 4

| [📝<br>**Sesiones**](docs/README.md) | [📐<br>**Dominio**](RUP/00-modelo-del-dominio/README.md) | [🧩<br>**Casos de uso**](RUP/01-requisitos/01-actores-casos-uso/README.md) | [🎯<br>**Prioridades**](RUP/01-requisitos/02-priorizar-casos-uso/README.md) | [🔍<br>**Detalle**](RUP/01-requisitos/03-detalle-casos-uso/README.md) | [🗺️<br>**Estructura**](ESTRUCTURA.md) |
|:-:|:-:|:-:|:-:|:-:|:-:|

[La idea](#la-idea-en-un-día) &nbsp;·&nbsp; [Modelo](#modelo-del-dominio) &nbsp;·&nbsp; [Casos de uso](#casos-de-uso) &nbsp;·&nbsp; [Sesiones](#sesiones-con-el-cliente) &nbsp;·&nbsp; [Estado](#estado-del-trabajo) &nbsp;·&nbsp; [Equipo](#el-proyecto-y-el-equipo)

</div>

## Por dónde empezar

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/mapa-oscuro.svg">
  <img src="images/portada/mapa-claro.svg" alt="Arquitectura del repositorio basada en pyCelda: docs/, RUP/ e images/">
</picture>

<br>

| Si quieres... | Empieza por |
|-|-|
| Entender cómo funciona la organización de carpetas, nombres y flujo | [Guía completa de estructura (`ESTRUCTURA.md`)](ESTRUCTURA.md) |
| Ver el índice de ingeniería RUP y la matriz de los 50 casos de uso | [Página concentradora de RUP](RUP/README.md) |
| Estudiar el modelo del dominio vigente (v6) y los ciclos de vida | [Modelo del dominio](RUP/00-modelo-del-dominio/README.md) · [Ir a la sección](#modelo-del-dominio) |
| Explorar actores, los 4 bloques de casos de uso y los contextos | [Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) · [Ir a la sección](#casos-de-uso) |
| Consultar las convenciones preparadas para detallar y prototipar | [Detalle de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Leer las actas, transcripciones, plantilla de reuniones y uso de IA | [Documentación](docs/README.md) · [Ir a la sección](#sesiones-con-el-cliente) |
| Consultar el orden de trabajo acordado (lotes `L0`–`L3`) | [Priorización de casos de uso](RUP/01-requisitos/02-priorizar-casos-uso/README.md) |
| Revisar las pizarras originales y los diagramas exportados | [Galería de imágenes](images/README.md) |
| Ver cómo se ha usado la inteligencia artificial | [Declaración de uso de IA](AI-uso.md) |

## La idea en un día

> *"Llegar, ver mi planificador y decir: «Hoy tengo: primero, leer email; segundo, preparar clase; tercero, reunión de coordinación con no sé qué; cuarto, tutoría de no sé cuánto»."*
>
> — El cliente, sesión 1 (02:56)

El cliente quiere una herramienta para **organizar su propio trabajo diario**, no un sistema para la universidad.

| | Qué tiene que hacer la aplicación |
|:-:|-|
| 📅 | **Saber cuándo puede trabajar**: el calendario académico (días festivos, no lectivos y lectivos), su jornada y sus clases, que son fijas porque las impone Ordenación Académica. |
| 🗂️ | **Guardar todo lo que tiene que hacer como tareas**, con tiempo estimado, importancia y fecha límite opcional. Cada tarea se puede **dividir en subtareas sin límite de niveles**: es lo que no encuentra en ningún otro programa. |
| 🧩 | **Colocar las tareas en las franjas libres** de su jornada por orden de prioridad, sin pisar las clases. |
| ⚡ | **Ayudar a reorganizarse ante imprevistos**: si una tutoría o una reunión le quita tiempo, la tarea afectada se queda sin hacer y vuelve a planificarse. |
| 🔬 | **Distinguir la docencia de la investigación**: proyectos, investigaciones y publicaciones mediante la modalidad y el tipo de tarea. |

> [!NOTE]
> Queda **fuera** del proyecto la reserva de aulas, las normas de horario de RRHH y adjuntar archivos a las tareas.

## Modelo del dominio

Tres bloques: **Perfil y Tiempo**, **Docencia** y **Tarea**. Pulsa el diagrama para verlo en grande.

<div align="center">

<a href="images/RUP/00-modelo-del-dominio/diagramaDeClases.svg"><img src="images/RUP/00-modelo-del-dominio/diagramaDeClases.svg" width="85%" alt="Diagrama de clases v6"></a>

<sub>[Ficha del modelo](RUP/00-modelo-del-dominio/README.md) · [Versión con atributos](RUP/00-modelo-del-dominio/README.md#diagrama-de-clases-formal-v6) · [Estados de Sesión y Tarea](RUP/00-modelo-del-dominio/README.md#diagramas-de-estados-de-entidades) · [Código fuente](RUP/00-modelo-del-dominio/diagramaDeClases.puml)</sub>

</div>

## Casos de uso

| Bloque | CdU | Qué cubre | Diagrama |
|-|:-:|-|:-:|
| **Perfil** | 9 | Registro, sesión, perfil y gestión de docentes | [Ver](RUP/01-requisitos/01-actores-casos-uso/README.md#bloque-perfil) |
| **Tiempo** | 15 | Agendas, días, jornada y calendario académico | [Ver](RUP/01-requisitos/01-actores-casos-uso/README.md#bloque-tiempo) |
| **Docencia** | 12 | Asignaturas y sesiones de clase | [Ver](RUP/01-requisitos/01-actores-casos-uso/README.md#bloque-docencia) |
| **Tareas** | 14 | Tareas, subtareas, alertas y recursos | [Ver](RUP/01-requisitos/01-actores-casos-uso/README.md#bloque-tareas) |

<sub>[Diagramas de contexto de `Docente` y `Admin`](RUP/01-requisitos/01-actores-casos-uso/README.md#diagramas-de-contexto) · [Matriz de trazabilidad de los 50 casos de uso](RUP/README.md#trazabilidad-por-caso-de-uso)</sub>

## Sesiones con el cliente

| Sesión | Fecha | Duración | De qué se habló | Acta | Transcripción |
|:-:|-|:-:|-|:-:|:-:|
| **01** | 27/10/2026 | 25:40 | Problema y necesidades: calendario, jornada, clases, tareas, subtareas, prioridades e imprevistos | [📄 Leer](docs/sesiones/sesion01.md) | [🎙️ Leer](docs/sesiones/transcripts/sesion01.md) |
| **02** | 12/11/2026 | 18:59 | Validación del primer modelo: perfil de investigador, tareas en orden o en paralelo, tareas cortadas, exámenes y tutorías | [📄 Leer](docs/sesiones/sesion02.md) | [🎙️ Leer](docs/sesiones/transcripts/sesion02.md) |

Cada acta sigue la [plantilla de sesión](docs/sesiones/README.md) y recoge la asistencia, las citas literales con minuto de grabación, los requisitos incrementales (`RF-xx`, `RNF-xx`, `RN-xx`), el glosario y las preguntas para la siguiente reunión. Ver índice en [`docs/`](docs/README.md).

## Estado del trabajo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/estado-oscuro.svg">
  <img src="images/portada/estado-claro.svg" alt="Estado del trabajo: cuatro actividades hechas, el glosario en curso y tres pendientes">
</picture>

<br>

| Actividad | Estado | Dónde verlo |
|-|:-:|-|
| Modelo del dominio | ✅ | [v6](RUP/00-modelo-del-dominio/README.md), pendiente de validar con el cliente |
| Estados de entidades | ✅ | [`Sesión` y `Tarea`](RUP/00-modelo-del-dominio/README.md#diagramas-de-estados-de-entidades) |
| Glosario | 🟡 | Repartido en las [actas de sesión](docs/README.md) |
| Actores y casos de uso | ✅ | [50 casos de uso y contextos](RUP/01-requisitos/01-actores-casos-uso/README.md) |
| Priorización | ✅ | [Lotes `L0`–`L3`](RUP/01-requisitos/02-priorizar-casos-uso/README.md) |
| Detalle de casos de uso | ⏳ | [Convenciones preparadas](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Prototipado | ⏳ | [Convenciones preparadas](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Estructuración del modelo de casos de uso | ⏳ | Pendiente |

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
| Ismael Cobo | [@ismaelcobo](https://github.com/ismaelcobo) |
| Alejandro de la Peña | [@alejandrodelapena](https://github.com/alejandrodelapena) |
| Juan Carlos Quintana | [@juanquintanaing](https://github.com/juanquintanaing) |
| José Luis de la Asunción | [@UNE-Jose](https://github.com/UNE-Jose) |
| Emilio Muciño | [@Emiliomuci](https://github.com/Emiliomuci) |
| Daniel Cotarelo | [@Daniel-Cotarelo](https://github.com/Daniel-Cotarelo) |

</td>
</tr>
</table>

## Cómo trabajamos

- **Un acta por sesión**, con la [plantilla común](docs/sesiones/README.md). Los requisitos llevan un identificador continuo entre sesiones (`RF-01`, `RF-02`…) y una etiqueta de origen:

  | Etiqueta | Significa |
  |:-:|-|
  | **C** | Confirmado por el cliente |
  | **P** | Propuesto por el grupo |
  | **Q** | Pendiente de preguntar |
  | **X** | Descartado |

- **Todo con evidencia**: cada requisito o decisión cita el minuto de la grabación en que lo dijo el cliente. Lo que decide el grupo se marca como decisión propia (`D-xx`) y se valida en la siguiente sesión.
- **Diagramas en PlantUML con espejo SVG**: las fuentes `.puml` viven en [`RUP/`](RUP/README.md) junto a su `README.md`, y sus imágenes `.svg` exportadas en la ruta equivalente de [`images/RUP/`](images/RUP/). Consulta [`ESTRUCTURA.md`](ESTRUCTURA.md) para ver todas las reglas.
- **Uso de IA declarado** en [`AI-uso.md`](AI-uso.md).

<details>
<summary><b>Mapa rápido de carpetas</b> (ver guía completa en <code>ESTRUCTURA.md</code>)</summary>
<br>

| Carpeta o archivo | Contenido |
|-|-|
| [`ESTRUCTURA.md`](ESTRUCTURA.md) | Guía detallada de cómo funciona la estructura, convenciones y flujo de trabajo |
| [`RUP/README.md`](RUP/README.md) | Concentrador de fases RUP y matriz de trazabilidad de los 50 casos de uso |
| [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md) | Modelo del dominio vigente: diagrama de clases (`diagramaDeClases.puml`) y diagrama de clases formal (`diagramaDeClasesFormal.puml`), y estados de entidades (`estados-entidades/`) |
| [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md) | Diagramas de actores/casos de uso (`actoresCasosUso*.puml`) y contextos (`diagramaContextoDocente.puml`, `diagramaContextoAdmin.puml`) |
| [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) | Espacio preparado para detallar y prototipar cada caso de uso |
| [`docs/`](docs/README.md) | Actas (`sesiones/sesionNN.md`), transcripciones (`transcripts/`), plantilla común (`sesiones/README.md`) y enlace al uso de IA |
| [`images/RUP/`](images/RUP/) | Diagramas exportados en `.svg`, espejo 1:1 de `RUP/` |
| [`images/pizarras/`](images/pizarras/) | Fotos de las pizarras y bocetos previos a PlantUML |
| [`images/README.md`](images/README.md) | Galería de diagramas y pizarras |
| [`images/portada/`](images/portada/) | Gráficos de esta portada, estado del proyecto y mapa del repositorio |
| `AI-uso.md` | Declaración del uso de inteligencia artificial (accesible desde [Documentación](docs/README.md)) |

</details>

<details>
<summary><b>Sobre las sesiones de requisitado</b> (normas de la asignatura)</summary>
<br>

Este es el repositorio de las sesiones de requisitado de la asignatura de Ingeniería del Software I de UNEATLANTICO.

Se desarrolla, en un caso real, la disciplina de requisitado, que es la puerta de entrada al desarrollo de una solución basada en software.

> Se ha demostrado, empírica y académicamente, que un porcentaje no menor de proyectos de software que fracasan lo hacen porque está mal llevada esta fase.

<div align="center">

![](https://raw.githubusercontent.com/mmasias/23-24-IdSw1-SDR/main/imagenes/modelosUML/trabajoRepos.svg)

</div>

**Algunas reglas**

- Reuniones oficiales (en horas de clase)
  - A estas debe asistir el 100% de los integrantes de los grupos.
  - Si a las reuniones asiste menos del 80% del grupo, la reunión se cancela y el grupo se da por cerrado. La evaluación se realiza de la forma tradicional (examen parcial, examen final).
- Reuniones extra: de acuerdo a lo pautado con el cliente.
- Se recomienda utilizar el repo del coordinador del grupo y las herramientas de GitHub para gestionar las reuniones y comunicaciones con el cliente, haciendo racional uso de la trazabilidad.
- Las imágenes, en la medida de lo posible en formato PlantUML: fuentes `.puml` dentro de `RUP/` y sus imágenes exportadas `.svg` en espejo bajo `images/RUP/`.

</details>

---

<div align="center">
<sub><a href="docs/README.md">Empezar el recorrido ➡</a> · <a href="#por-dónde-empezar">⬆ Volver arriba</a></sub><br>
<sub>Ingeniería del Software I · Universidad Europea del Atlántico · 2026–2027 · <a href="https://github.com/mmasias/idsw1">Temario de la asignatura</a></sub>
</div>
