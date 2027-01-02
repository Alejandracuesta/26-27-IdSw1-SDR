<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`modificarSesionClase()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `modificarSesionClase()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Caso de uso del lote `L2` · ✅ completado

<div align="center">

| ![Especificación de `modificarSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/modificarSesionClase/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Edición de la sesión | Corrección de la hora de fin |
|:-:|:-:|
| ![Wireframe `Edición de la sesión` de `modificarSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/modificarSesionClase/wireframe.svg) | ![Wireframe `Corrección de la hora de fin` de `modificarSesionClase()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/modificarSesionClase/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` y `Admin` por generalización |
| **Objetivo** | Modificar los datos de una sesión programada sin cambiar el horario oficial. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |
| **Entrada** | `SESION_CLASE_ABIERTA` |
| **Salida** | `SESION_CLASE_ABIERTA` |

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El docente solicita **Modificar** en la sesión abierta. |
| 2 | El sistema muestra el estado en modo de solo lectura y permite editar las horas de inicio y fin, el tipo de sesión y el tipo de aula. Los campos muestran los valores actuales. |
| 3 | El docente introduce las horas de inicio y fin, selecciona el tipo de sesión y el tipo de aula y solicita **Guardar**. |
| 4 | El sistema valida los datos y presenta la misma sesión abierta con los cambios guardados. |

### Flujos alternativos y excepciones

| Punto de desviación | Resolución |
|-|-|
| Paso 3 · Cancelar | Vuelve a la sesión original sin guardar cambios. |
| Paso 4 · Datos inválidos | Las dos horas son obligatorias y deben ser válidas. `horaFin` debe ser posterior a `horaInicio`. Los tipos de sesión y de aula son obligatorios y deben pertenecer a sus listas. Si falla alguna comprobación, el sistema indica el motivo y mantiene el formulario abierto para corregirlo. |

## Notas de diseño y trazabilidad

- [Consultar sesión](../consultarSesionClase/README.md) solo ofrece Modificar en estado `PROGRAMADA`. El estado se gestiona mediante otros casos de uso.
- La [sesión 01](../../../../docs/sesiones/sesion01.md) atribuye el horario oficial a Ordenación Académica. Según [#84](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/84), la sesión interrumpida permanece programada y se puede ajustar `horaFin` antes de marcarla como impartida. El ajuste de `horaInicio` y `horaFin` afecta únicamente a la sesión seleccionada. El horario oficial de Ordenación Académica permanece intacto.

## Referencias

- [Revisión de la issue #59](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/59#issuecomment-8234925665)
- [Estados de la sesión](../../../00-modelo-del-dominio/estados-entidades/sesion.puml)
- [Contexto de Admin](../../01-actores-casos-uso/diagramaContextoAdmin.puml) y [contexto de Docente](../../01-actores-casos-uso/diagramaContextoDocente.puml)
- [Priorización](../../02-priorizar-casos-uso/README.md)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
