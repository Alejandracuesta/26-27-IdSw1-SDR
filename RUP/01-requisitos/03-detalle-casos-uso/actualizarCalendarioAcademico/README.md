<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`actualizarCalendarioAcademico()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `actualizarCalendarioAcademico()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Caso de uso del lote `L1` · ✅ completado

<div align="center">

| ![Especificación de `actualizarCalendarioAcademico()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarCalendarioAcademico/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Edición mensual | Revisión de dos fechas |
|:-:|:-:|
| ![Wireframe `Edición mensual` de `actualizarCalendarioAcademico()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarCalendarioAcademico/wireframe.svg) | ![Wireframe `Revisión de dos fechas` de `actualizarCalendarioAcademico()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarCalendarioAcademico/wireframe-revision.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Actualizar el tipo de día de varias fechas en una sola operación. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |
| **Entrada** | `CALENDARIO_ACADEMICO_ABIERTO` |
| **Salida** | `CALENDARIO_ACADEMICO_ABIERTO` |

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El administrador solicita actualizar un calendario académico ya definido y abierto. El sistema muestra el mes completo y la leyenda. |
| 2 | El administrador selecciona una fecha y un tipo de día y pulsa **Añadir o actualizar cambio**. El sistema valida y destaca la fecha. Repetir el paso permite editar otras fechas o sustituir una propuesta sin duplicarla. |
| 3 | Con cambios pendientes, **Revisar cambios** muestra todas las fechas con su tipo anterior y nuevo. |
| 4 | **Confirmar cambios** aplica el conjunto una sola vez y vuelve al calendario abierto. |

### Flujos alternativos y excepciones

| Punto de desviación | Resolución |
|-|-|
| Paso 2 · Validación | Si falta la fecha, está fuera del curso o el tipo es inválido o coincide con el original, se indica el motivo y se conserva la lista para seguir editando. |
| Paso 2 · Cancelar | Abandona la edición y descarta la lista. El calendario queda abierto sin cambios. |
| Paso 3 · Descartar cambios | Un aviso indica que se perderán todos los cambios pendientes. Al descartarlos, el sistema vuelve al calendario abierto sin aplicar nada. |

## Notas de diseño y trazabilidad

- El ejemplo cambia los días 15 y 16 de diciembre de 2026 de lectivos a no lectivo y festivo, respectivamente. Ambos se destacan en el mes y figuran juntos en la revisión.
- La revisión es el último paso antes de aplicar o descartar. Ninguna de sus acciones devuelve una lista pendiente a edición.
- Según [RN-01C y RN-02C](../../../../docs/sesiones/sesion01.md), un festivo afecta a la planificación y un día no lectivo afecta a las clases. Queda por validar cómo resolver los conflictos con sesiones o tareas ya planificadas.

## Referencias

- [Revisión de la issue #60](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/60#issuecomment-8234677889)
- [Contexto de Admin](../../01-actores-casos-uso/diagramaContextoAdmin.puml)
- [Priorización](../../02-priorizar-casos-uso/README.md)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
