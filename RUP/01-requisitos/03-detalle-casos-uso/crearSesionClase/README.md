<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`crearSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `crearSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `crearSesionClase()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de crearSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario de creación | Horario incorrecto |
|:-:|:-:|
| ![Wireframe del formulario de crearSesionClase()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearSesionClase/crearSesionClase-wireframe.svg) | ![Wireframe de crearSesionClase() con error de horario incorrecto](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearSesionClase/crearSesionClase-wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Crear una nueva sesión de clase asociada a una asignatura, estableciendo su fecha, horario, tipo de sesión y tipo de aula. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar guardar (datos no válidos) | Si los datos introducidos no son válidos, el sistema presenta un mensaje de error y vuelve al formulario de creación, conservando los datos introducidos. |
| Al solicitar guardar (horario incorrecto) | Si la hora de fin no es posterior a la hora de inicio, el sistema presenta un mensaje de error y vuelve al formulario de creación para corregir el horario. |
| Al solicitar guardar (día festivo) | Si la fecha seleccionada corresponde a un día festivo, el sistema presenta un mensaje de error y vuelve al formulario de creación, conservando los datos introducidos. |
| Al solicitar guardar (día no lectivo y no festivo) | Si los datos son válidos y la fecha corresponde a un día no lectivo que no es festivo, el sistema presenta la sesión de clase creada en estado `CANCELADA`. |
| Durante la solicitud de datos (cancelación) | Si el `Docente` solicita cancelar la creación, el sistema no aplica cambios y retorna a `SESIONES_CLASE_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: la fecha, la hora de inicio, la hora de fin, el tipo de sesión y el tipo de aula son obligatorios. La hora de fin debe ser posterior a la hora de inicio y no se permite crear sesiones en días festivos.
- **Estado de la sesión**: las sesiones de clase se crean en estado `PROGRAMADA` cuando corresponden a un día lectivo. Si la fecha corresponde a un día no lectivo y no festivo, la sesión queda en estado `CANCELADA`.
- **Navegabilidad**: `crearSesionClase()` se ejecuta desde `SESIONES_CLASE_ABIERTA`. Tras crear correctamente una sesión, se accede a `SESION_CLASE_ABIERTA`, desde donde se permite ejecutar `modificarSesionClase()` si la sesión está en estado `PROGRAMADA`.
- **Correspondencia con los wireframes**: el formulario permite introducir la fecha y las horas de inicio y fin, así como seleccionar el tipo de sesión y el tipo de aula mediante desplegables. Los botones `Guardar` y `Cancelar` corresponden a las transiciones `#green` y `#blue`, respectivamente. El mensaje de error en rojo corresponde a la transición `#red`, que vuelve al formulario conservando los datos introducidos.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESIONES_CLASE_ABIERTA --> SESION_CLASE_ABIERTA : crearSesionClase()`.
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda la misma transición del `Docente`.
- [`actoresCasosUsoDocencia.puml`](../../01-actores-casos-uso/actoresCasosUsoDocencia.puml) — catálogo de casos de uso del bloque `Docencia`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad Sesión de clase y su relación con `Asignatura`.
- [Estados de Sesión](../../../00-modelo-del-dominio/estados-entidades/sesion.puml) — estados `PROGRAMADA`, `IMPARTIDA` y `CANCELADA`.
- [`consultarSesionesClase()`](../consultarSesionesClase/README.md) — listado desde el que se solicita crear una nueva sesión de clase.
- [`consultarSesionClase()`](../consultarSesionClase/README.md) — ficha individual de la sesión creada.
- [Issue #84](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/84) — simplificación del ciclo de vida de la sesión de clase.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>