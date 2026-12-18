<div align="right">

<sub>[Inicio](README.md) · **Estructura del repositorio** · [RUP](RUP/README.md) · [Documentación](docs/README.md)</sub>

</div>

# Estructura y organización del repositorio

<div align="center">

**[Principios](#principios-de-organización)** &nbsp;·&nbsp; **[Mapa completo](#mapa-completo-del-repositorio)** &nbsp;·&nbsp; **[Cómo funciona cada carpeta](#cómo-funciona-cada-carpeta)** &nbsp;·&nbsp; **[Nomenclatura y reglas](#nomenclatura-y-flujo-de-trabajo)** &nbsp;·&nbsp; **[Normas para `.md`](#cómo-redactar-y-estructurar-archivos-markdown)** &nbsp;·&nbsp; **[Equivalencias](#equivalencia-con-la-organización-anterior)**

</div>

Guía detallada de cómo está organizado este repositorio y qué reglas sigue cada archivo. La estructura toma como **referencia principal a [`pyCelda`](https://github.com/mmasias/pyCeldaPublico)** (y como referencia complementaria a [`pySigHor`](https://github.com/mmasias/pySigHor)), adaptada al alcance actual del proyecto: la **disciplina de requisitos** de Ingeniería del Software I.

## Principios de organización

| | Regla estructural | Por qué se organiza así |
|:-:|-|-|
| 🧭 | **Separación entre `RUP/` y `docs/`** | `RUP/` aloja exclusivamente artefactos de ingeniería (modelos, casos de uso, diagramas de contexto, especificaciones y prototipos). `docs/` guarda la documentación de trabajo con el cliente (actas y transcripciones). |
| 🪞 | **Espejo 1:1 entre fuentes `.puml` y `.svg`** | Los códigos fuente PlantUML viven dentro de `RUP/`; sus diagramas exportados en `.svg` viven en `images/RUP/` replicando exactamente las mismas subcarpetas. Así los fuentes no se mezclan con binarios ni salidas generadas. |
| 📑 | **Un `README.md` por nivel** | Cada carpeta relevante tiene su propio `README.md` que indexa su contenido, enlaza los diagramas y documenta las decisiones tomadas en ese nivel, manteniendo ligera la portada principal. |
| 🔗 | **Trazabilidad de extremo a extremo** | Todo requisito nace en un acta de [`docs/sesiones/`](docs/sesiones/), pasa al vocabulario de [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md), se traduce a acciones en [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md), se prioriza en [`02-priorizar-casos-uso/`](RUP/01-requisitos/02-priorizar-casos-uso/README.md) y mantiene enlace bidireccional con [`RUP/README.md`](RUP/README.md). |
| 🧱 | **Independencia tecnológica** | Ningún artefacto de Requisitos menciona frameworks, bases de datos ni detalles visuales concretos. Si el proyecto continúa hacia Análisis, Diseño e Implementación, esas decisiones se añadirán en carpetas posteriores sin rehacer lo ya modelado. |

## Mapa completo del repositorio

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portada/mapa-oscuro.svg">
  <img src="images/portada/mapa-claro.svg" alt="Arquitectura del repositorio basada en pyCelda: docs/, RUP/ e images/">
</picture>

<br>

```text
26-27-IdSw1-SDR/
├── README.md                                  # Portada principal del proyecto y resumen ejecutivo
├── ESTRUCTURA.md                              # Esta guía de estructura, reglas y flujo de trabajo
├── AI-uso.md                                  # Declaración del uso de inteligencia artificial
├── .gitattributes                             # Configuración de GitHub Linguist (*.md y *.puml)
│
├── RUP/                                       # Artefactos de ingeniería organizados por disciplina RUP
│   ├── README.md                              # Concentrador de fases y matriz de trazabilidad
│   ├── 00-modelo-del-dominio/                 # Disciplina de Modelado del Negocio / Dominio
│   │   ├── README.md                          # Explicación del modelo v7, estados y decisiones
│   │   ├── diagramaDeClases.puml              # Diagrama de clases (sin atributos)
│   │   ├── diagramaDeClasesFormal.puml        # Diagrama de clases formal (con atributos)
│   │   └── estados-entidades/                 # Máquinas de estados de entidades vivas
│   │       ├── sesion.puml                    # Estados de Sesión
│   │       └── tarea.puml                     # Estados de Tarea
│   └── 01-requisitos/                         # Disciplina de Requisitos
│       ├── 01-actores-casos-uso/              # Actores, casos de uso por bloque y contexto
│       │   ├── README.md                      # Catálogo, diagramas de contexto y criterios
│       │   ├── actoresCasosUsoDocencia.puml   # Casos de uso del bloque Docencia
│       │   ├── actoresCasosUsoPerfil.puml     # Casos de uso del bloque Perfil
│       │   ├── actoresCasosUsoTareas.puml     # Casos de uso del bloque Tareas
│       │   ├── actoresCasosUsoTiempo.puml     # Casos de uso del bloque Tiempo
│       │   ├── diagramaContextoAdmin.puml     # Diagrama de contexto del actor Admin
│       │   └── diagramaContextoDocente.puml   # Diagrama de contexto del actor Docente
│       ├── 02-priorizar-casos-uso/            # Priorización por lotes (L0–L3)
│       │   └── README.md                      # Criterios, clasificación de los 47 CdU y ajustes
│       └── 03-detalle-casos-uso/              # Detalle y prototipado (pendiente de iniciar)
│           ├── README.md                      # Convenciones y estructura por caso de uso
│           └── plantillaFolder/               # Plantilla base (README.md, especificacion.puml, wireframes.puml)
│
├── docs/                                      # Documentación de apoyo fuera de RUP
│   ├── README.md                              # Índice de documentación y sesiones
│   ├── plantilla-md.md                        # Plantilla oficial para nuevos documentos .md
│   ├── sesiones/                              # Actas de las sesiones con el cliente
│   │   ├── README.md                          # Plantilla oficial para nuevas actas (sesionNN.md)
│   │   ├── sesion01.md                        # Acta de la sesión 1
│   │   └── ...
│   ├── reuniones/                             # Actas de las reuniones con el profesor
│   │   └── reunion01.md                       # Acta de la reunión 1
│   └── transcripts/                           # Transcripciones literales con marcas de tiempo
│       ├── sesion01.md                        # De las sesiones (sesionNN.md)
│       ├── ...
│       └── reunion01.md                       # Y de las reuniones (reunionNN.md)
│
└── images/                                    # Todos los recursos visuales del repositorio
    ├── portada/                               # Portada, estado y mapa (tema claro y oscuro)
    │   ├── portada-claro.svg
    │   ├── portada-oscuro.svg
    │   ├── estado-claro.svg
    │   ├── estado-oscuro.svg
    │   ├── mapa-claro.svg
    │   └── mapa-oscuro.svg
    ├── pizarras/                              # Fotos de pizarra y bocetos previos a PlantUML
    │   ├── v1.png ... v5.png
    │   ├── casosDeUso*.png
    │   ├── diagramaContexto*.png
    │   ├── diagramaEstados*.png
    │   └── priorizacionCasosDeUso.png
    └── RUP/                                   # Espejo 1:1 de RUP/ con los diagramas exportados (.svg)
        ├── 00-modelo-del-dominio/
        │   ├── diagramaDeClases.svg
        │   ├── diagramaDeClasesFormal.svg
        │   └── estados-entidades/
        │       ├── sesion.svg
        │       └── tarea.svg
        └── 01-requisitos/
            └── 01-actores-casos-uso/
                ├── actoresCasosUsoDocencia.svg
                ├── actoresCasosUsoPerfil.svg
                ├── actoresCasosUsoTareas.svg
                ├── actoresCasosUsoTiempo.svg
                ├── diagramaContextoAdmin.svg
                └── diagramaContextoDocente.svg
```

## Cómo funciona cada carpeta

### 1. Raíz del repositorio

| Archivo | Función |
|-|-|
| [`README.md`](README.md) | Punto de entrada visual: resume el problema, el equipo, las sesiones, la foto vigente del modelo y el estado del trabajo. No duplica listas largas ni reglas técnicas; enlaza hacia `RUP/`, `docs/` y `ESTRUCTURA.md`. |
| [`ESTRUCTURA.md`](ESTRUCTURA.md) | Documentación de arquitectura documental del repositorio: explica el porqué de cada carpeta, las reglas de nombrado y cómo añadir nuevos artefactos sin romper la trazabilidad. |
| [`AI-uso.md`](AI-uso.md) | Declaración obligatoria sobre el uso de inteligencia artificial en el proyecto (enlazada en la navegación desde [`docs/README.md`](docs/README.md)). |
| [`.gitattributes`](.gitattributes) | Igual que en `pyCelda`, indica a GitHub que contabilice `.md` y `.puml` en la barra de lenguajes sin que el XML de los `.svg` distorsione las estadísticas. |

### 2. `RUP/` — Ingeniería y trazabilidad

Sigue directamente la numeración y jerarquía de `pyCelda`:

| Carpeta | Contenido y reglas |
|-|-|
| [`RUP/README.md`](RUP/README.md) | **Índice concentrador**: reúne el estado de cada fase RUP y la matriz completa de trazabilidad de los **47 casos de uso** identificados. |
| [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md) | Contiene el modelo del dominio vigente en dos diagramas con las mismas clases y relaciones: `diagramaDeClases.puml` (sin atributos) y `diagramaDeClasesFormal.puml` (con atributos), sin sufijos de versión en el nombre del archivo para que los enlaces nunca se rompan al iterar, y la subcarpeta `estados-entidades/` con una máquina de estados `<entidad>.puml` por entidad con ciclo de vida propio (`sesion.puml`, `tarea.puml`). |
| [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md) | Contiene los diagramas de actores y casos de uso (`actoresCasosUso<Bloque>.puml`) y los diagramas de contexto por actor (`diagramaContexto<Actor>.puml`). Los diagramas de contexto fijan en qué estado está disponible cada transición y con qué nombre exacto de caso de uso. |
| [`RUP/01-requisitos/02-priorizar-casos-uso/`](RUP/01-requisitos/02-priorizar-casos-uso/README.md) | Contiene la priorización de los 47 casos de uso por lotes (`L0`–`L3`) de acuerdo a como se hace en `pyCelda`. Determina qué casos de uso son prioritarios para el cliente y sus dependencias. |
| [`RUP/01-requisitos/03-detalle-casos-uso/`](RUP/01-requisitos/03-detalle-casos-uso/README.md) | Alojará una carpeta por cada caso de uso detallado (`<nombreCasoUso>/`), con exactamente tres ficheros por caso: `especificacion.puml`, `wireframes.puml` y `README.md`. |

<details>
<summary><b>Cómo escala la estructura a fases posteriores</b> (si el proyecto continúa más allá de Requisitos)</summary>
<br>

En `pyCelda`, la carpeta `RUP/` crece de forma natural sin mover nada de lo anterior:

| Carpeta futura | Disciplina | Qué contiene según `pyCelda` |
|-|-|-|
| `RUP/02-analisis/` | Análisis (MVC agnóstico) | `diagrama-clases-analisis.puml` consolidado y `casos-uso/<cu>/colaboracion.puml` + `README.md` (Vista / Controlador / Modelo). |
| `RUP/03-diseño/` | Diseño (dependiente de tecnología) | `configuracion-proyecto.md`, `modelo-datos/DER.puml`, `diagrama-clases-diseño.puml`, `despliegue/` y `casos-uso/<cu>/secuencia.puml` + `README.md`. |
| `RUP/04-desarrollo/` | Implementación | `casos-uso/<cu>/README.md` con contratos y enlaces al código fuente real (sin duplicarlo). |

> [!NOTE]
> Frente a `pySigHor` (segundo repositorio de referencia, que numeraba desde `00-casos-uso/`, `01-analisis/`, `02-diseño/`, `99-seguimiento/` y llamaba `prototipo.puml` al wireframe), aquí adoptamos la convención moderna de **`pyCelda`**: separar explícitamente `00-modelo-del-dominio/` de `01-requisitos/`, nombrar `wireframes.puml` a los prototipos Salt y mantener una única raíz `RUP/` con espejo en `images/RUP/`.

</details>

### 3. `docs/` — Documentación de apoyo

| Ruta | Función |
|-|-|
| [`docs/README.md`](docs/README.md) | Índice de la documentación de apoyo fuera de `RUP/`. |
| [`docs/plantilla-md.md`](docs/plantilla-md.md) | Plantilla común que debe copiarse al crear cualquier nuevo documento `.md` general o índice `README.md`. |
| [`docs/sesiones/README.md`](docs/sesiones/README.md) | Plantilla común que debe copiarse al crear un nuevo acta (`sesionNN.md`). |
| [`docs/sesiones/sesion01.md`](docs/sesiones/sesion01.md), [`sesion02.md`](docs/sesiones/sesion02.md) | Actas formales de cada reunión con asistencia, respuestas a dudas, requisitos incrementales, alcance, decisiones `D-xx` y glosario. |
| [`docs/reuniones/reunion01.md`](docs/reuniones/reunion01.md) | Actas de las reuniones con el profesor (`reunionNN.md`). |
| [`docs/transcripts/`](docs/transcripts/sesion01.md) | Transcripciones literales de las grabaciones de sesiones y reuniones, con marcas de tiempo para verificar cada cita. |

### 4. `images/` — Recursos gráficos

Todo recurso visual vive bajo `images/`, dividido por su origen y función:

| Subcarpeta | Qué guarda | Regla |
|-|-|-|
| `images/RUP/` | Exclusivamente `.svg` exportados desde los `.puml` de `RUP/` | Misma ruta relativa y mismo nombre base que el `.puml` origen (`RUP/X/Y.puml` → `images/RUP/X/Y.svg`). |
| `images/pizarras/` | Fotos de pizarra, bocetos en papel y capturas históricas (`v1.png`…`v5.png`, `casosDeUso*.png`) | Evidencia histórica de cómo evolucionaron los modelos antes o durante su paso a PlantUML. |
| `images/portada/` | Cabecera y barra de estado en variantes clara y oscura | Recursos consumidos únicamente por las etiquetas `<picture>` de la portada principal. |

## Nomenclatura y flujo de trabajo

### Tabla de nombres estándar

| Tipo de artefacto | Ubicación fuente | Ubicación imagen |
|-|-|-|
| Diagrama de clases (sin atributos) | `RUP/00-modelo-del-dominio/diagramaDeClases.puml` | `images/RUP/00-modelo-del-dominio/diagramaDeClases.svg` |
| Diagrama de clases formal (con atributos) | `RUP/00-modelo-del-dominio/diagramaDeClasesFormal.puml` | `images/RUP/00-modelo-del-dominio/diagramaDeClasesFormal.svg` |
| Estados de una entidad | `RUP/00-modelo-del-dominio/estados-entidades/<entidad>.puml` | `images/RUP/00-modelo-del-dominio/estados-entidades/<entidad>.svg` |
| Actores y casos de uso | `RUP/01-requisitos/01-actores-casos-uso/actoresCasosUso<Bloque>.puml` | `images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUso<Bloque>.svg` |
| Diagrama de contexto | `RUP/01-requisitos/01-actores-casos-uso/diagramaContexto<Actor>.puml` | `images/RUP/01-requisitos/01-actores-casos-uso/diagramaContexto<Actor>.svg` |
| Detalle de un caso de uso | `RUP/01-requisitos/03-detalle-casos-uso/<casoUso>/especificacion.puml` | `images/RUP/01-requisitos/03-detalle-casos-uso/<casoUso>/especificacion.svg` |
| Wireframe de un caso de uso | `RUP/01-requisitos/03-detalle-casos-uso/<casoUso>/wireframes.puml` | `images/RUP/01-requisitos/03-detalle-casos-uso/<casoUso>/wireframe*.svg` |
| Acta de sesión | `docs/sesiones/sesionNN.md` | Fotos de pizarra en `images/pizarras/` |

### Cómo añadir trabajo nuevo sin romper enlaces

1. **Después de una reunión con el cliente:**
   - Guarda la transcripción en `docs/transcripts/sesionNN.md` (o `reunionNN.md` si es una reunión con el profesor, con su acta en `docs/reuniones/`).
   - Copia [`docs/sesiones/README.md`](docs/sesiones/README.md) como `docs/sesiones/sesionNN.md` continuando los IDs (`RF-xx`, `RNF-xx`, `RN-xx`, `D-xx`).
   - Sube las fotos de pizarra a `images/pizarras/` y actualiza la tabla de sesiones del [`README.md`](README.md) y de [`docs/README.md`](docs/README.md).
2. **Al actualizar un diagrama ya existente (diagramas de clases, estados, casos de uso o contexto):**
   - Edita el `.puml` vigente dentro de `RUP/` **sin crear archivos paralelos con sufijos `V2`, `V3`…** (Git conserva todas las versiones anteriores).
   - Exporta de nuevo el `.svg` en la ruta espejo de `images/RUP/` con exactamente el mismo nombre.
   - Actualiza la nota de versión o decisiones en el `README.md` de esa carpeta y, si aplica, en la portada principal.
3. **Al empezar a detallar y prototipar un caso de uso:**
   - Copia `RUP/01-requisitos/03-detalle-casos-uso/plantillaFolder/` como `RUP/01-requisitos/03-detalle-casos-uso/<nombreCasoUso>/` (`especificacion.puml`, `wireframes.puml` y `README.md`) siguiendo las reglas de [`03-detalle-casos-uso/README.md`](RUP/01-requisitos/03-detalle-casos-uso/README.md).
   - Exporta sus `.svg` a `images/RUP/01-requisitos/03-detalle-casos-uso/<nombreCasoUso>/`.
   - Marca el avance del caso en la tabla de trazabilidad de [`RUP/README.md`](RUP/README.md).
4. **Al crear un nuevo documento `.md` (índice de carpeta, guía o ficha):**
   - Parte de la plantilla oficial [`docs/plantilla-md.md`](docs/plantilla-md.md) (o de [`docs/sesiones/README.md`](docs/sesiones/README.md) si es un acta de sesión).
   - Ajusta la barra superior de navegación con rutas relativas según la profundidad del archivo y sigue las normas de [cómo redactar y estructurar archivos Markdown](#cómo-redactar-y-estructurar-archivos-markdown).
   - Enlaza el nuevo `.md` desde el `README.md` de su carpeta padre.

## Cómo redactar y estructurar archivos Markdown

Todos los documentos `.md` del repositorio siguen una estructura común para mantener la navegación uniforme, el renderizado limpio en GitHub y la trazabilidad entre artefactos.

### Estructura obligatoria de un documento `.md`

Salvo las actas de sesión (que usan [su propia plantilla](docs/sesiones/README.md)), todo documento `.md` debe respetar este orden de bloques de arriba abajo:

| Orden | Bloque | Obligatorio | Cómo debe construirse |
|:-:|-|:-:|-|
| **1** | **Barra de navegación superior** | ✅ | Bloque `<div align="right">` con `<sub>` y enlaces relativos a `Inicio`, `Estructura`, `RUP` y `Documentación` separados por ` · `. La página actual va en **negrita sin enlace** (`**Nombre**`). Si pertenece a `RUP/` o `docs/`, muestra sus subpáginas entre corchetes (`[ ... ]`). |
| **2** | **Título principal (`# H1`)** | ✅ | Un único encabezado `#` en todo el documento, claro y en español (tipo frase, salvo siglas como `RUP` o `IA`). La portada raíz [`README.md`](README.md) lo sustituye por su cabecera SVG. |
| **3** | **Índice interno** | Si hay ≥ 3 `##` | Bloque `<div align="center">` con enlaces ancla en negrita separados por `&nbsp;·&nbsp;` hacia las secciones `##` del propio archivo. |
| **4** | **Resumen introductorio** | ✅ | Párrafo breve (1–3 líneas) que explica qué contiene el documento, su alcance y su estado actual. |
| **5** | **Cuerpo estructurado (`##` / `###`)** | ✅ | Secciones lógicas con tablas, diagramas `.svg` enlazados a su `.puml`, listas o avisos, manteniendo jerarquía estricta sin saltar niveles. |
| **6** | **Pie de página estándar** | ✅ | Separador `---` seguido del bloque `<div align="center">` con `<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>`. |

<details>
<summary><b>Esqueleto mínimo y cálculo de rutas relativas para la barra superior</b></summary>
<br>

La barra superior siempre adapta sus rutas relativas (`../`) a la profundidad de la carpeta donde vive el archivo:

| Profundidad del archivo | Prefijo hacia la raíz | Ejemplo de ruta |
|-|:-:|-|
| Raíz (`README.md`, `ESTRUCTURA.md`, `AI-uso.md`) | *(ninguno)* | `[Inicio](README.md)` |
| 1 nivel (`RUP/README.md`, `docs/README.md`, `docs/plantilla-md.md`) | `../` | `[Inicio](../README.md)` |
| 2 niveles (`RUP/00-modelo-del-dominio/README.md`, `docs/sesiones/sesionNN.md`) | `../../` | `[Inicio](../../README.md)` |
| 3 niveles (`RUP/01-requisitos/01-actores-casos-uso/README.md`) | `../../../` | `[Inicio](../../../README.md)` |
| 4 niveles (`RUP/01-requisitos/03-detalle-casos-uso/<casoUso>/README.md`) | `../../../../` | `[Inicio](../../../../README.md)` |

```markdown
<div align="right">

<sub>[Inicio](../README.md) · [Estructura](../ESTRUCTURA.md) · **Sección** [ [Subpágina A](...) · [Subpágina B](...) ] · [Documentación](../docs/README.md)</sub>

</div>

# Título del documento

<div align="center">

**[Sección 1](#sección-1)** &nbsp;·&nbsp; **[Sección 2](#sección-2)**

</div>

Resumen breve del propósito y alcance del documento.

## Sección 1

Contenido estructurado.

## Sección 2

Contenido estructurado.

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
```

</details>

### Reglas de estilo y formato

1. **Un solo `# H1` y jerarquía continua de encabezados:** usa `#` únicamente para el título principal, `##` para apartados y `###` para subapartados. No saltes niveles (`##` → `####`) ni uses encabezados solo para poner texto en grande o negrita.
2. **Líneas en blanco obligatorias alrededor de bloques y dentro de HTML:** deja siempre una línea en blanco antes y después de encabezados, tablas, listas, citas, bloques de código y etiquetas `<div>` o `<details>`. Dentro de `<div ...>` y `<details>`, deja una línea en blanco antes y después del contenido Markdown; si falta, GitHub no interpreta tablas, imágenes ni enlaces internos.
3. **Tablas para información estructurada:** prioriza tablas Markdown frente a listas largas cuando compares entidades, reglas, rutas o estados. Usa `|-|` para alinear a la izquierda, `|:-:|` para centrar iconos, IDs o estados y `|-:|` para cifras.
4. **Diagramas `.svg` con fuente `.puml` y texto alternativo:**
   - Nunca incrustes un `.puml` como imagen (`![](archivo.puml)` no se renderiza en GitHub); incrusta su `.svg` espejo desde `images/` y añade debajo `<sub>Código fuente: [archivo.puml](...)</sub>`.
   - Centra los diagramas en `<div align="center">` y escribe siempre un `alt` descriptivo (`![Diagrama de clases v6](...)`, nunca vacío).
   - Para diagramas muy anchos que requieran zoom, envuelve `<img src="..." width="100%" alt="...">` dentro de `<a href="...">`.
   - Si el gráfico tiene variante clara y oscura (como `images/portada/`), usa `<picture>` con `<source media="(prefers-color-scheme: dark)" srcset="...">`.
5. **Avisos y bloques desplegables:**
   - Usa alertas de GitHub (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`) para aclarar límites de alcance o advertencias clave; no las anides ni pongas dos consecutivas.
   - Usa `<details>` con `<summary><b>Título</b></summary>` y `<br>` para historiales de versiones, galerías de pizarras o matrices largas que recargarían la vista principal.
6. **Notación técnica e iconos uniformes:**
   - Encierra entre comillas invertidas (`` ` ``) rutas, carpetas, clases (`Docente`, `Tarea`), atributos (`modalidad`), casos de uso (`crearTarea()`), estados (`TAREA_ABIERTA`) e identificadores (`RF-01`, `D-01`).
   - Usa siempre los iconos estándar del repositorio: `✅` (completado / validado), `🟡` (en curso), `⏳` (pendiente), `—` (no aplica / fuera de alcance), `☐` y `☑` (checklist en actas).
7. **Rutas relativas, fuente única de verdad y trazabilidad:**
   - Usa **rutas relativas** para todo archivo o imagen interna (nunca URLs absolutas a `github.com/.../blob/main/...`), comprobando cada `../` y cada ancla `#...`.
   - No dupliques inventarios ni reglas extensas en varios `.md`: centraliza cada regla en su documento correspondiente y enlázala.
   - Redacta en español claro y objetivo. Cita siempre la sesión y minuto (`mm:ss` o `[hh:mm:ss]`) para información del cliente y distingue explícitamente las decisiones del grupo (`D-xx`).
8. **Nomenclatura de archivos `.md`:** usa `README.md` para el índice de cada carpeta, `sesionNN.md` para actas y nombres descriptivos sin espacios ni tildes para guías independientes (`ESTRUCTURA.md`, `AI-uso.md`, `plantilla-md.md`).
9. **Inserto pizarras:** No se puede incrustar visualmente un **PNG/JPG** de pizarra en los archivos `.md`; se deben modelar usando funciones propias de Markdown o PlantUML si es un diagrama. Lo que sí se puede hacer es añadir una referencia a la imagen, pero debe ir dentro de un menú desplegable (`<details>`) y con hipervínculo.

### Plantilla oficial y variantes por tipo de documento

| Tipo de documento `.md` | Cuándo se utiliza | Plantilla o referencia oficial |
|-|-|-|
| **Documento general o índice (`README.md`, guías, notas)** | Índices de carpeta en `RUP/` o `docs/`, documentos raíz y cualquier `.md` nuevo | [`docs/plantilla-md.md`](docs/plantilla-md.md) |
| **Acta de sesión (`sesionNN.md`)** | Actas formales de reuniones con el cliente en `docs/sesiones/` | [`docs/sesiones/README.md`](docs/sesiones/README.md) |
| **Transcripción (`transcripts/sesionNN.md`)** | Transcripciones literales con marcas temporales `[hh:mm:ss]` | [`docs/transcripts/sesion01.md`](docs/transcripts/sesion01.md) *(referencia)* |
| **Ficha de caso de uso (`<casoUso>/`)** | Carpeta plantilla con `especificacion.puml`, `wireframes.puml` y `README.md` | [`RUP/01-requisitos/03-detalle-casos-uso/plantillaFolder/`](RUP/01-requisitos/03-detalle-casos-uso/plantillaFolder/README.md) *(reglas en [`03-detalle-casos-uso/README.md`](RUP/01-requisitos/03-detalle-casos-uso/README.md))* |

Para crear un documento general nuevo, copia [`docs/plantilla-md.md`](docs/plantilla-md.md), sustituye los marcadores entre `<...>` y elimina los bloques opcionales que no necesites manteniendo siempre la barra de navegación superior, el título `# H1`, el resumen introductorio y el pie de página.

## Equivalencia con la organización anterior

<details>
<summary><b>Mapa de migración de rutas antiguas a rutas actuales</b></summary>
<br>

| Antes | Ahora |
|-|-|
| `documentos/README.md` | [`docs/sesiones/README.md`](docs/sesiones/README.md) |
| `documentos/sesiones/*` | [`docs/sesiones/*`](docs/README.md) |
| `modelosUML/modeloDominio.puml` | [`RUP/00-modelo-del-dominio/diagramaDeClasesFormal.puml`](RUP/00-modelo-del-dominio/diagramaDeClasesFormal.puml) (con atributos) y [`diagramaDeClases.puml`](RUP/00-modelo-del-dominio/diagramaDeClases.puml) (sin atributos) |
| `modelosUML/diagramaEstadosSesion.puml` | [`RUP/00-modelo-del-dominio/estados-entidades/sesion.puml`](RUP/00-modelo-del-dominio/estados-entidades/sesion.puml) |
| `modelosUML/diagramaEstadosTarea.puml` | [`RUP/00-modelo-del-dominio/estados-entidades/tarea.puml`](RUP/00-modelo-del-dominio/estados-entidades/tarea.puml) |
| `modelosUML/casosDeUso<Bloque>.puml` | [`RUP/01-requisitos/01-actores-casos-uso/actoresCasosUso<Bloque>.puml`](RUP/01-requisitos/01-actores-casos-uso/README.md) |
| `modelosUML/diagramaContextoDocente.puml` | [`RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.puml`](RUP/01-requisitos/01-actores-casos-uso/diagramaContextoDocente.puml) |
| `modelosUML/images/*.svg` | `images/RUP/.../*.svg` *(ruta espejo según carpeta RUP)* |
| `images/*.png` | `images/pizarras/*.png` |
| `portada/*` | `images/portada/*` |

</details>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027 · Basado en la estructura de <a href="https://github.com/mmasias/pyCeldaPublico">pyCelda</a></sub>

</div>
