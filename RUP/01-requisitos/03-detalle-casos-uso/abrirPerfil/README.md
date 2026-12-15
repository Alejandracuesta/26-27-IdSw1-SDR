<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`abrirPerfil()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `abrirPerfil()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `abrirPerfil()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `abrirPerfil()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirPerfil/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Docente con perfil investigador | Admin sin perfil investigador |
|:-:|:-:|
| ![Wireframe de `abrirPerfil()` de un docente con perfil investigador](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirPerfil/wireframe.svg) | ![Wireframe de `abrirPerfil()` de un administrador sin perfil investigador](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/abrirPerfil/wireframe-admin.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Consultar los datos de su propio perfil de usuario |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita abrir Perfil desde `SESION_INICIADA`. |
| 2 | El sistema muestra su nombre, edad y correo, si tiene perfil investigador (y, en ese caso, su sexenio e investigaciones en curso) y si es administrador. |
| 3 | El sistema permite solicitar `actualizarPerfil()`, `eliminarPerfil()` y `abrirInicio()`, y transiciona a `PERFIL_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 2 (sin perfil investigador) | Si el `Docente` no tiene perfil investigador, el sistema no muestra el sexenio ni las investigaciones en curso. |

## Notas de diseño y trazabilidad

- **Patrón de apertura**: como `abrirProfesor()` en `pyCelda`, no hay condiciones ni salidas de error: solo se muestran los datos y se pasa a `PERFIL_ABIERTO`.
- **Solo el propio perfil**: el `Docente` solo abre su perfil. Consultar a otros docentes es `consultarDocentes()`, propio del `Admin`.
- **Correspondencia con el wireframe**: los botones son las transiciones que salen de `PERFIL_ABIERTO` en el diagrama de contexto: `[Actualizar perfil]` (`actualizarPerfil()`), `[Eliminar perfil]` (`eliminarPerfil()`) e `[Inicio]` (`abrirInicio()`). El campo `administrador` se muestra pero no se cambia desde aquí.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA --> PERFIL_ABIERTO : abrirPerfil()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — atributos de `Docente`: `nombre`, `edad`, `correo`, `perfilInvestigador`, `sexenio`, `investigacionesEnCurso` y `administrador`
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — perfil universitario de docencia e investigación (`16:25`)
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — el cliente confirma que *Perfil* es el perfil del usuario (`03:24`) y valida el investigador como atributo del `Docente` (`07:27`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
