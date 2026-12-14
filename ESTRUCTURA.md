<div align="right">

<sub>[Inicio](README.md) · **Estructura del repositorio** · [RUP](RUP/README.md) · [Documentación](docs/README.md)</sub>

</div>

# Estructura y organización del repositorio

<div align="center">

**[Principios](#principios-de-organización)** &nbsp;·&nbsp; **[Mapa completo](#mapa-completo-del-repositorio)** &nbsp;·&nbsp; **[Cómo funciona cada carpeta](#cómo-funciona-cada-carpeta)** &nbsp;·&nbsp; **[Nomenclatura y reglas](#nomenclatura-y-flujo-de-trabajo)** &nbsp;·&nbsp; **[Equivalencias](#equivalencia-con-la-organización-anterior)**

</div>

Guía detallada de cómo está organizado este repositorio y qué reglas sigue cada archivo. La estructura toma como **referencia principal a [`pyCelda`](https://github.com/mmasias/pyCeldaPublico)** (y como referencia complementaria a [`pySigHor`](https://github.com/mmasias/pySigHor)), adaptada al alcance actual del proyecto: la **disciplina de requisitos** de Ingeniería del Software I.

## Principios de organización

| | Regla estructural | Por qué se organiza así |
|:-:|-|-|
| 🧭 | **Separación entre `RUP/` y `docs/`** | `RUP/` aloja exclusivamente artefactos de ingeniería (modelos, casos de uso, diagramas de contexto, especificaciones y prototipos). `docs/` guarda la documentación de trabajo con el cliente (actas y transcripciones). |
| 🪞 | **Espejo 1:1 entre fuentes `.puml` y `.svg`** | Los códigos fuente PlantUML viven dentro de `RUP/`; sus diagramas exportados en `.svg` viven en `images/RUP/` replicando exactamente las mismas subcarpetas. Así los fuentes no se mezclan con binarios ni salidas generadas. |
| 📑 | **Un `README.md` por nivel** | Cada carpeta relevante tiene su propio `README.md` que indexa su contenido, enlaza los diagramas y documenta las decisiones tomadas en ese nivel, manteniendo ligera la portada principal. |
| 🔗 | **Trazabilidad de extremo a extremo** | Todo requisito nace en un acta de [`docs/sesiones/`](docs/sesiones/), pasa al vocabulario de [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md), se traduce a acciones en [`RUP/01-requisitos/`](RUP/01-requisitos/01-actores-casos-uso/README.md) y mantiene enlace bidireccional con [`RUP/README.md`](RUP/README.md). |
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
│   │   ├── README.md                          # Explicación del modelo v6, estados y decisiones
│   │   ├── diagramaDeClases.puml              # Diagrama de clases (sin atributos)
│   │   ├── diagramaDeClasesFormal.puml        # Diagrama de clases formal (con atributos)
│   │   └── estados-entidades/                 # Máquinas de estados de entidades vivas
│   │       ├── sesion.puml                    # Estados de Sesión
│   │       └── tarea.puml                     # Estados de Tarea
│   └── 01-requisitos/                         # Disciplina de Requisitos
│       ├── 01-actores-casos-uso/              # Actores, casos de uso por bloque y contexto
│       │   ├── README.md                      # Catálogo, diagrama de contexto y criterios
│       │   ├── actoresCasosUsoDocencia.puml   # Casos de uso del bloque Docencia
│       │   ├── actoresCasosUsoPerfil.puml     # Casos de uso del bloque Perfil
│       │   ├── actoresCasosUsoTareas.puml     # Casos de uso del bloque Tareas
│       │   ├── actoresCasosUsoTiempo.puml     # Casos de uso del bloque Tiempo
│       │   └── diagramaContextoDocente.puml   # Diagrama de contexto del actor Docente
│       └── 03-detalle-casos-uso/              # Detalle y prototipado (pendiente de iniciar)
│           └── README.md                      # Convenciones y estructura por caso de uso
│
├── docs/                                      # Documentación de apoyo fuera de RUP
│   ├── README.md                              # Índice de documentación y sesiones
│   └── sesiones/                              # Actas y transcripciones de reuniones con el cliente
│       ├── README.md                          # Plantilla oficial para nuevas actas (sesionNN.md)
│       ├── sesion01.md                        # Acta de la sesión 1
│       ├── sesion02.md                        # Acta de la sesión 2
│       └── transcripts/                       # Transcripciones literales con marcas de tiempo
│           ├── sesion01.md
│           └── sesion02.md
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
    │   ├── diagramaContextoDocente.png
    │   └── diagramaEstados*.png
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
| [`RUP/README.md`](RUP/README.md) | **Índice concentrador**: reúne el estado de cada fase RUP y la matriz completa de trazabilidad de los **50 casos de uso** identificados. |
| [`RUP/00-modelo-del-dominio/`](RUP/00-modelo-del-dominio/README.md) | Contiene el modelo del dominio vigente en dos diagramas con las mismas clases y relaciones: `diagramaDeClases.puml` (sin atributos) y `diagramaDeClasesFormal.puml` (con atributos), sin sufijos de versión en el nombre del archivo para que los enlaces nunca se rompan al iterar, y la subcarpeta `estados-entidades/` con una máquina de estados `<entidad>.puml` por entidad con ciclo de vida propio (`sesion.puml`, `tarea.puml`). |
| [`RUP/01-requisitos/01-actores-casos-uso/`](RUP/01-requisitos/01-actores-casos-uso/README.md) | Contiene los diagramas de actores y casos de uso (`actoresCasosUso<Bloque>.puml`) y los diagramas de contexto por actor (`diagramaContexto<Actor>.puml`). Los diagramas de contexto fijan en qué estado está disponible cada transición y con qué nombre exacto de caso de uso. |
| `02-` *(espacio reservado)* | Siguiendo a `pyCelda`, entre `01-actores-casos-uso` y `03-detalle-casos-uso` queda reservado el lugar `02-` para la priorización de casos de uso (o se documenta por lotes/capas directamente en el índice). |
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
| [`docs/sesiones/README.md`](docs/sesiones/README.md) | Plantilla común que debe copiarse al crear un nuevo acta (`sesionNN.md`). |
| [`docs/sesiones/sesion01.md`](docs/sesiones/sesion01.md), [`sesion02.md`](docs/sesiones/sesion02.md) | Actas formales de cada reunión con asistencia, respuestas a dudas, requisitos incrementales, alcance, decisiones `D-xx` y glosario. |
| [`docs/sesiones/transcripts/`](docs/sesiones/transcripts/sesion01.md) | Transcripciones literales de las grabaciones con marcas de tiempo para verificar cada cita. |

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
   - Guarda la transcripción en `docs/sesiones/transcripts/sesionNN.md`.
   - Copia [`docs/sesiones/README.md`](docs/sesiones/README.md) como `docs/sesiones/sesionNN.md` continuando los IDs (`RF-xx`, `RNF-xx`, `RN-xx`, `D-xx`).
   - Sube las fotos de pizarra a `images/pizarras/` y actualiza la tabla de sesiones del [`README.md`](README.md) y de [`docs/README.md`](docs/README.md).
2. **Al actualizar un diagrama ya existente (diagramas de clases, estados, casos de uso o contexto):**
   - Edita el `.puml` vigente dentro de `RUP/` **sin crear archivos paralelos con sufijos `V2`, `V3`…** (Git conserva todas las versiones anteriores).
   - Exporta de nuevo el `.svg` en la ruta espejo de `images/RUP/` con exactamente el mismo nombre.
   - Actualiza la nota de versión o decisiones en el `README.md` de esa carpeta y, si aplica, en la portada principal.
3. **Al empezar a detallar y prototipar un caso de uso:**
   - Crea `RUP/01-requisitos/03-detalle-casos-uso/<nombreCasoUso>/` con `especificacion.puml`, `wireframes.puml` y `README.md` siguiendo las reglas de [`03-detalle-casos-uso/README.md`](RUP/01-requisitos/03-detalle-casos-uso/README.md).
   - Exporta sus `.svg` a `images/RUP/01-requisitos/03-detalle-casos-uso/<nombreCasoUso>/`.
   - Marca el avance del caso en la tabla de trazabilidad de [`RUP/README.md`](RUP/README.md).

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
