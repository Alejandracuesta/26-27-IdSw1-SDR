<div align="right">

<sub>**Inicio** · [Estructura del repositorio](ESTRUCTURA.md) · [RUP](RUP/README.md) · [Documentación](docs/README.md)</sub>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/portada-oscuro.svg">
  <img src="images/portada/portada-claro.svg" alt="Planificador docente · Grupo 4 · Ingeniería del Software I">
</picture>

<div align="center">

**[Modelo del dominio](#modelo-del-dominio)** &nbsp;·&nbsp; **[Un día del docente](#un-día-del-docente)** &nbsp;·&nbsp; **[Requisitos](#requisitos)** &nbsp;·&nbsp; **[Sesiones y reuniones](#sesiones-y-reuniones)** &nbsp;·&nbsp; **[Estado](#estado-del-trabajo)**

</div>

## Modelo del dominio

<div align="center">

![Diagrama de clases v7](images/RUP/00-modelo-del-dominio/diagramaDeClases.svg)

<sub>[Modelo del dominio](RUP/00-modelo-del-dominio/README.md) · [Diagrama formal (con atributos)](images/RUP/00-modelo-del-dominio/diagramaDeClasesFormal.svg) · [Estados de `Sesión`](images/RUP/00-modelo-del-dominio/estados-entidades/sesion.svg) · [Estados de `Tarea`](images/RUP/00-modelo-del-dominio/estados-entidades/tarea.svg)</sub>

</div>

## Un día del docente

<div align="center">

![Diagrama de secuencia de un día normal del docente](images/RUP/00-modelo-del-dominio/diaDelDocente.svg)

<sub>Código fuente: [diaDelDocente.puml](RUP/00-modelo-del-dominio/diaDelDocente.puml)</sub>

</div>

## Requisitos

<div align="center">

| [Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) | [Contexto `Docente`](images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.svg) | [Contexto `Admin`](images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoAdmin.svg) | [Priorización](RUP/01-requisitos/02-priorizar-casos-uso/README.md) | [Detalle de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
|:-:|:-:|:-:|:-:|:-:|
| 46 casos de uso en 4 bloques | Qué puede hacer el docente en cada momento | Lo que añade el administrador | Lotes `L0`–`L3` | Especificación y wireframes |

</div>

## Sesiones y reuniones

<div align="center">

| | Fecha | Acta | Transcripción |
|-|-|:-:|:-:|
| **Sesión 01** con el cliente | 27/10/2026 | [📄](docs/sesiones/sesion01.md) | [🎙️](docs/transcripts/sesion01.md) |
| **Sesión 02** con el cliente | 12/11/2026 | [📄](docs/sesiones/sesion02.md) | [🎙️](docs/transcripts/sesion02.md) |
| **Sesión 03** con el cliente | 15/12/2026 | [📄](docs/sesiones/sesion03.md) | [🎙️](docs/transcripts/sesion03.md) |
| **Reunión 01** con el profesor | 17/12/2026 | [📄](docs/reuniones/reunion01.md) | [🎙️](docs/transcripts/reunion01.md) |

</div>

## Estado del trabajo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/estado-oscuro.svg">
  <img src="images/portada/estado-claro.svg" alt="Estado del trabajo: modelo del dominio, estados de entidades, actores y casos de uso y priorización hechos; glosario y detalle de casos de uso en curso; prototipar y estructurar pendientes">
</picture>

<details>
<summary><b>Detalle de cada actividad</b></summary>
<br>

| Actividad | Estado |
|-|-|
| [Modelo del dominio](RUP/00-modelo-del-dominio/README.md) | ✅ v7, revisado tras la reunión 01 con el profesor |
| [Diagramas de estados del dominio](RUP/00-modelo-del-dominio/README.md#diagramas-de-estados-de-entidades) | ✅ `Sesión` de clase y `Tarea` |
| [Glosario](docs/README.md) | 🟡 Incluido en las actas de cada sesión (01–03) |
| [Encontrar actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) | ✅ 4 diagramas por bloque (46 CdU) y diagramas de contexto de `Docente` y `Admin` |
| [Priorizar casos de uso](RUP/01-requisitos/02-priorizar-casos-uso/README.md) | ✅ Lotes `L0`–`L3`, validados por el cliente en la sesión 3 |
| [Detallar casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) | 🟡 En curso (16 completados, 9 en curso, 21 pendientes de 46) |
| [Prototipar casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) | 🟡 En curso (wireframes completados en 16 casos de uso) |
| [Estructurar el modelo de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md) | ⏳ Pendiente |

</details>

<details>
<summary><b>Mapa del repositorio</b> (guía completa en <a href="ESTRUCTURA.md"><code>ESTRUCTURA.md</code></a>)</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/mapa-oscuro.svg">
  <img src="images/portada/mapa-claro.svg" alt="Arquitectura del repositorio basada en pyCelda: docs/, RUP/ e images/">
</picture>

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

**Cliente:** Jose Manuel Breñosa<br>
**Grupo 4:** [@Alejandracuesta](https://github.com/Alejandracuesta) *(coordinadora)* · [@ismaelcobo](https://github.com/ismaelcobo) · [@alejandrodelapena](https://github.com/alejandrodelapena) · [@juanquintanaing](https://github.com/juanquintanaing)<br>
[@UNE-Jose](https://github.com/UNE-Jose) · [@Emiliomuci](https://github.com/Emiliomuci) · [@Daniel-Cotarelo](https://github.com/Daniel-Cotarelo) · [Uso de IA](AI-uso.md)

</div>

<div align="center">
<sub>Ingeniería del Software I · Universidad Europea del Atlántico · 2026–2027 · <a href="https://github.com/mmasias/idsw1">Temario de la asignatura</a></sub>
</div>
