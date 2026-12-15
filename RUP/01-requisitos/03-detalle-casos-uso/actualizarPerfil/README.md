<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`actualizarPerfil()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `actualizarPerfil()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `actualizarPerfil()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `actualizarPerfil()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarPerfil/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario | Dato no válido |
|:-:|:-:|
| ![Wireframe de `actualizarPerfil()` con el formulario de datos del perfil](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarPerfil/wireframe.svg) | ![Wireframe de `actualizarPerfil()` con un correo no válido](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarPerfil/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Cambiar los datos de su propio perfil, incluido si tiene perfil investigador |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita actualizar Perfil desde `PERFIL_ABIERTO`. |
| 2 | El sistema presenta sus datos actuales y permite cambiar nombre, edad, correo y perfil investigador; si tiene perfil investigador, también sexenio e investigaciones en curso. |
| 3 | `Docente` introduce los cambios y solicita guardar. |
| 4 | El sistema presenta los datos actualizados y vuelve a `PERFIL_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (dato obligatorio vacío o no válido) | Si falta el nombre o el correo, si el correo no tiene formato válido o ya lo usa otro `Docente`, o si la edad o el sexenio no son válidos, el sistema presenta el mensaje del dato que falla y vuelve al formulario, conservando lo introducido. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no guarda cambios y vuelve a `PERFIL_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Perfil investigador**: al marcar `perfilInvestigador = sí` aparecen el sexenio y las investigaciones en curso; con `no` se ocultan. Es lo que habilita la modalidad investigación en `crearTarea()`.
- **Campos que no se cambian aquí**: `administrador` no se edita desde el propio perfil, para que nadie se dé permisos de administrador a sí mismo.
- **Correo único**: el correo identifica la cuenta para `iniciarSesion()`, por eso no puede repetirse entre docentes.
- **Correspondencia con el wireframe**: los campos y los botones (`Guardar`, `Cancelar`) son los de la especificación; el aviso en rojo es la transición `#red`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `PERFIL_ABIERTO --> PERFIL_ABIERTO : actualizarPerfil()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2` (depende de `abrirPerfil()`)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — atributos de `Docente`: `nombre`, `edad`, `correo`, `perfilInvestigador`, `sexenio`, `investigacionesEnCurso` y `administrador`
- [Sesión 02](../../../../docs/sesiones/sesion02.md) — perfil de investigador con sexenios e investigaciones en curso (`16:25`)
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — el investigador como atributo del `Docente` (`07:27`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
