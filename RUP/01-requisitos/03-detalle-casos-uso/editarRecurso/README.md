<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`editarRecurso()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `editarRecurso()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `editarRecurso()` (lote `L3`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `editarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarRecurso/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Editar recurso | Falta un dato |
|:-:|:-:|
| ![Wireframe de `editarRecurso()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarRecurso/wireframe.svg) | ![Wireframe de `editarRecurso()` con un dato que falta](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/editarRecurso/wireframe-error.svg) |
|  | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Cambiar la descripción o el tipo de un recurso de una tarea o de una sesión de clase |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita editar el Recurso desde `RECURSO_ABIERTO`. |
| 2 | El sistema presenta los datos actuales del Recurso, permite introducir la descripción, presenta la selección de tipo y permite solicitar guardar. |
| 3 | `Docente` introduce la descripción, selecciona el tipo y solicita guardar. |
| 4 | El sistema presenta los datos actualizados y vuelve a `RECURSO_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (falta un dato) | Si falta la descripción o el tipo, el sistema presenta el mensaje del dato que falta y vuelve a la solicitud de datos, conservando lo introducido. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no guarda los cambios y vuelve a `RECURSO_ABIERTO`, sin cambios. |

## Notas de diseño y trazabilidad

- **Mismo patrón que `actualizarPerfil()`**: bucle de error en rojo sobre la solicitud de datos y cancelación en azul; entrada y salida en `RECURSO_ABIERTO`.
- **La Tarea o la Sesión de clase no se cambia**: el Recurso sigue unido a la misma. Para pasarlo a otra, se borra y se asigna de nuevo.
- **Correspondencia con el wireframe**: los campos (`Descripción`, `Tipo`) y los botones (`Guardar`, `Cancelar`) son los de la especificación. El aviso en rojo corresponde a la transición `#red`.
- **Decisiones pendientes de validación**:
  - `RF-09` habla de un enlace a Drive, pero `Recurso` solo tiene `descripcion` y `tipo`. Por ahora el enlace va dentro de la descripción; si se quiere un campo propio, habría que añadir `enlace` al modelo.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `RECURSO_ABIERTO --> RECURSO_ABIERTO : editarRecurso()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoActividades.puml`](../../01-actores-casos-uso/actoresCasosUsoActividades.puml) — catálogo de casos de uso del bloque `Actividades`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L3`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Recurso` (`descripcion`, `tipo`), `Tarea tiene Recurso` y `Sesión necesita Recurso`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-09`: anotar los recursos que necesita una clase o tarea, con enlace a Drive si hace falta (`10:32` · `24:26`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
