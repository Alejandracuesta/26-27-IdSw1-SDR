<div align="right">

<sub>**Inicio** · [Estructura del repositorio](ESTRUCTURA.md) · [RUP](RUP/README.md) · [Documentación](docs/README.md)</sub>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/portada-oscuro.svg">
  <img src="images/portada/portada-claro.svg" alt="Planificador docente · Grupo 4 · Ingeniería del Software I">
</picture>

<div align="center">

**[Por dónde empezar](#por-dónde-empezar)** &nbsp;·&nbsp; **[La idea](#la-idea-en-un-día)** &nbsp;·&nbsp; **[Sesiones](#sesiones-con-el-cliente)** &nbsp;·&nbsp; **[Estado](#estado-del-trabajo)** &nbsp;·&nbsp; **[Equipo](#el-proyecto-y-el-equipo)**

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
| Estudiar el modelo del dominio vigente (v6) y los ciclos de vida | [Modelo del dominio](RUP/00-modelo-del-dominio/README.md) |
| Explorar actores, los 4 bloques de casos de uso y los contextos | [Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) |
| Consultar la priorización por lotes (`L0`–`L3`) de los 50 casos de uso | [Priorización de casos de uso](RUP/01-requisitos/02-priorizar-casos-uso/README.md) |
| Consultar las convenciones preparadas para detallar y prototipar | [Detalle de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Leer las actas, transcripciones, plantilla de reuniones y uso de IA | [Documentación](docs/README.md) · [Ir a la sección](#sesiones-con-el-cliente) |
| Revisar las pizarras originales y la evolución histórica | [Galería de pizarras](images/pizarras/) |

<div align="center">

| [📁 Documentación (`docs/`)](docs/README.md) | [📐 Dominio (`RUP/00-`)](RUP/00-modelo-del-dominio/README.md) | [🧩 Requisitos (`RUP/01-`)](RUP/01-requisitos/01-actores-casos-uso/README.md) | [🗺️ Guía (`ESTRUCTURA.md`)](ESTRUCTURA.md) |
|:-:|:-:|:-:|:-:|
| Actas, transcripciones con marcas de tiempo, plantilla oficial de sesiones y uso de IA | Modelo conceptual **v6** y máquinas de estados de `Sesión` y `Tarea` | 4 bloques de casos de uso (**50 CdU**), diagramas de contexto, priorización (`L0`–`L3`) y guía de detalle | Reglas de nombrado, espejo `.puml` ↔ `.svg` y trazabilidad entre carpetas |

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
| 🧩 | **Colocar las tareas en las franjas libres** de su jornada por orden de prioridad, sin pisar las clases. |
| ⚡ | **Ayudar a reorganizarse ante imprevistos**: si una tutoría o una reunión le quita tiempo, la tarea afectada se queda sin hacer y vuelve a planificarse. |
| 🔬 | **Distinguir la docencia de la investigación**: proyectos, investigaciones y publicaciones mediante la modalidad y el tipo de tarea. |

> [!NOTE]
> Queda **fuera** del proyecto la reserva de aulas, las normas de horario de RRHH y adjuntar archivos a las tareas.

## Sesiones con el cliente

| Sesión | Fecha | Duración | De qué se habló | Acta | Transcripción |
|:-:|-|:-:|-|:-:|:-:|
| **01** | 27/10/2026 | 25:40 | Problema y necesidades: calendario, jornada, clases, tareas, subtareas, prioridades e imprevistos | [📄 Leer](docs/sesiones/sesion01.md) | [🎙️ Leer](docs/sesiones/transcripts/sesion01.md) |
| **02** | 12/11/2026 | 18:59 | Validación del primer modelo: perfil de investigador, tareas en orden o en paralelo, tareas cortadas, exámenes y tutorías | [📄 Leer](docs/sesiones/sesion02.md) | [🎙️ Leer](docs/sesiones/transcripts/sesion02.md) |
| **03** | 15/12/2026 | 08:00 | Revisión del estado del proyecto: modelo del dominio v6, casos de uso, diagramas de contexto y priorización. El cliente no pide cambios | [📄 Leer](docs/sesiones/sesion03.md) | [🎙️ Leer](docs/sesiones/transcripts/sesion03.md) |

Cada acta sigue la [plantilla de sesión](docs/sesiones/README.md) y recoge la asistencia, las citas literales con minuto de grabación, los requisitos incrementales (`RF-xx`, `RNF-xx`, `RN-xx`), el glosario y las preguntas para la siguiente reunión. Ver índice en [`docs/`](docs/README.md).

## Estado del trabajo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/estado-oscuro.svg">
  <img src="images/portada/estado-claro.svg" alt="Estado del trabajo: modelo del dominio, estados de entidades, actores y casos de uso y priorización hechos; glosario y detalle de casos de uso en curso; prototipar y estructurar pendientes">
</picture>

<details>
<summary><b>Detalle de cada actividad</b></summary>
<br>

| Actividad | Estado | Enlace |
|-|-|-|
| Modelo del dominio | ✅ v6 consolidado en PlantUML, pendiente de validar con el cliente | [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md) |
| Diagramas de estados del dominio | ✅ `Sesión` y `Tarea` | [`estados-entidades/`](RUP/00-modelo-del-dominio/README.md#diagramas-de-estados-de-entidades) |
| Glosario | 🟡 Incluido en las actas de cada sesión (01–03) | [`docs/sesiones/`](docs/README.md) |
| Encontrar actores y casos de uso | ✅ 4 diagramas por bloque (50 CdU) y diagramas de contexto de `Docente` y `Admin`, coherentes entre sí | [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md) |
| Priorizar casos de uso | ✅ Lotes `L0`–`L3`, validados por el cliente en la sesión 3 | [`RUP/01-requisitos/02-priorizar-casos-uso/`](RUP/01-requisitos/02-priorizar-casos-uso/README.md) |
| Detallar casos de uso | 🟡 En curso (8 completados, 11 en curso, 31 pendientes de 50) | [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Prototipar casos de uso | 🟡 En curso (wireframes completados en 8 casos de uso) | [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Estructurar el modelo de casos de uso | ⏳ Pendiente | [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) |

</details>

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
- **Uso de IA declarado** en la sección de [Documentación](docs/README.md).

<details>
<summary><b>Mapa rápido de carpetas</b> (ver guía completa en <code>ESTRUCTURA.md</code>)</summary>
<br>

| Carpeta o archivo | Contenido |
|-|-|
| [`ESTRUCTURA.md`](ESTRUCTURA.md) | Guía detallada de cómo funciona la estructura, convenciones y flujo de trabajo |
| [`RUP/README.md`](RUP/README.md) | Concentrador de fases RUP y matriz de trazabilidad de los 50 casos de uso |
| [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md) | Modelo del dominio vigente: diagrama de clases (`diagramaDeClases.puml`) y diagrama de clases formal (`diagramaDeClasesFormal.puml`), y estados de entidades (`estados-entidades/`) |
| [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md) | Diagramas de actores/casos de uso (`actoresCasosUso*.puml`) y contextos (`diagramaContextoDocente.puml`, `diagramaContextoAdmin.puml`) |
| [`RUP/01-requisitos/02-priorizar-casos-uso/`](RUP/01-requisitos/02-priorizar-casos-uso/README.md) | Priorización por lotes (`L0`–`L3`) de los 50 casos de uso según importancia y dependencias |
| [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) | Espacio preparado para detallar y prototipar cada caso de uso |
| [`docs/`](docs/README.md) | Actas (`sesiones/sesionNN.md`), transcripciones (`transcripts/`), plantilla común (`sesiones/README.md`) y enlace al uso de IA |
| [`images/RUP/`](images/RUP/) | Diagramas exportados en `.svg`, espejo 1:1 de `RUP/` |
| [`images/pizarras/`](images/pizarras/) | Fotos de las pizarras y bocetos previos a PlantUML |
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
<sub>Ingeniería del Software I · Universidad Europea del Atlántico · 2026–2027 · <a href="https://github.com/mmasias/idsw1">Temario de la asignatura</a></sub>
</div>
