<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`eliminarPerfil()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `eliminarPerfil()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `eliminarPerfil()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `eliminarPerfil()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarPerfil/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Confirmación | Bloqueada (único administrador) |
|:-:|:-:|
| ![Wireframe de `eliminarPerfil()` con la confirmación de eliminación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarPerfil/wireframe.svg) | ![Wireframe de `eliminarPerfil()` bloqueado por ser el único administrador](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/eliminarPerfil/wireframe-bloqueada.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Eliminar su propia cuenta y todos sus datos del planificador |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita eliminar Perfil desde `PERFIL_ABIERTO`. |
| 2 | El sistema presenta la advertencia de que se eliminarán la cuenta y todos sus datos (agendas, jornada, asignaturas, sesiones y tareas) y permite confirmar o cancelar. |
| 3 | `Docente` solicita confirmar la eliminación. |
| 4 | El sistema elimina la cuenta, presenta la confirmación y transiciona a `SESION_CERRADA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 2 (único administrador) | Si el `Docente` es el único administrador, el sistema presenta el mensaje de bloqueo y vuelve a `PERFIL_ABIERTO` sin cambios. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no elimina nada y vuelve a `PERFIL_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Diferencia con `eliminarDocente()`**: `eliminarPerfil()` es el propio `Docente` borrando su cuenta, desde `PERFIL_ABIERTO`; `eliminarDocente()` es el `Admin` borrando la cuenta de otro docente, desde `DOCENTES_ABIERTO`.
- **Diferencia con `cerrarSesion()`**: los dos terminan en `SESION_CERRADA`, pero `cerrarSesion()` no borra nada.
- **Único administrador**: hace falta al menos un `Admin` para definir el calendario académico y gestionar los docentes; por eso no se deja eliminar al último.
- **Confirmación obligatoria**: la eliminación no se puede deshacer, así que se usa la confirmación con salida `#blue`, como en `borrarAsignatura()`.
- **Correspondencia con el wireframe**: `[Confirmar eliminación]` y `[Cancelar]` son los de la especificación; la variante bloqueada no tiene botones porque la especificación sale directamente.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `PERFIL_ABIERTO --> SESION_CERRADA : eliminarPerfil()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2` (depende de `abrirPerfil()`)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — atributos de `Docente`: `nombre`, `edad`, `correo`, `perfilInvestigador`, `sexenio`, `investigacionesEnCurso` y `administrador`
- [`borrarAsignatura()`](../borrarAsignatura/README.md) — mismo patrón de confirmación

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
