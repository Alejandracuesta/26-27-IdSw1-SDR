<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarRecursos()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarRecursos()`


<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Caso de uso del lote `L2` · ✅ completado

<div align="center">

| ![Especificación de `consultarRecursos()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarRecursos/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Listado con recursos | Listado vacío |
|:-:|:-:|
| ![Wireframe `Listado con recursos` de `consultarRecursos()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarRecursos/wireframe.svg) | ![Wireframe `Listado vacío` de `consultarRecursos()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarRecursos/wireframe-vacio.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` y `Admin` por generalización |
| **Objetivo** | Consultar los recursos asociados a la tarea seleccionada. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |
| **Entrada** | `TAREA_ABIERTA` |
| **Salida** | `RECURSOS_ABIERTO` |

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El docente solicita consultar los recursos de la tarea abierta. |
| 2 | El sistema presenta la tarea y su listado. Para cada recurso muestra descripción, tipo y enlace cuando exista. |
| 3 | La vista queda en `RECURSOS_ABIERTO` con cero o más filas. |

### Flujos alternativos y excepciones

Hay un único flujo. Cuando la tarea no tiene recursos, la misma vista indica «No hay recursos» y conserva **Atrás**. El listado vacío no constituye una excepción.

## Notas de diseño y trazabilidad

- La consulta es de solo lectura. No permite asignar, editar ni borrar recursos.
- Desde el listado, **Atrás** invoca `abrirTarea()` y recupera la misma tarea. Cada fila ofrece **Abrir**, que ejecuta [`consultarRecurso()`](../consultarRecurso/README.md) y lleva a `RECURSO_ABIERTO`. El enlace externo opcional es independiente de esta acción.
- El recorrido aprobado en [#61](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/61) parte de una tarea. Los diagramas de contexto contemplan además el acceso desde una sesión de clase. Esta ficha se limita al recorrido revisado.
- [Sesión 01](../../../../docs/sesiones/sesion01.md) · RF-09, recursos asociados y enlace opcional.

## Referencias

- [Revisión de la issue #61](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/61#issuecomment-8224290463)
- [Contexto de Admin](../../01-actores-casos-uso/diagramaContextoAdmin.puml) y [contexto de Docente](../../01-actores-casos-uso/diagramaContextoDocente.puml)
- [Priorización](../../02-priorizar-casos-uso/README.md)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
