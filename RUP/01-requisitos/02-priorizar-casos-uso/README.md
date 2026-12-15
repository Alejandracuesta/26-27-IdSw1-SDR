<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../README.md) [ [Modelo del dominio](../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../01-actores-casos-uso/README.md) · **Priorización** · [Detalle](../03-detalle-casos-uso/README.md) ] · [Documentación](../../../docs/README.md)</sub>

</div>

# Priorización de casos de uso

<div align="center">

**[Criterios](#criterios-de-priorización)** &nbsp;·&nbsp; **[Priorización por lotes](#priorización-por-lotes)** &nbsp;·&nbsp; **[Siguientes pasos](#siguientes-pasos)**

</div>

Resultado de la priorización de los casos de uso del planificador docente, realizada en grupo durante la disciplina de requisitos de RUP. Los casos se organizan en cuatro lotes (`L0`–`L3`) para orientar el trabajo posterior de especificación y prototipado, teniendo en cuenta su importancia y sus dependencias.

## Criterios de priorización

A partir de los [actores y casos de uso](../01-actores-casos-uso/README.md) y sus diagramas de contexto, se ha trabajado en la pizarra para identificar las funcionalidades más relevantes y organizar el resto según sus dependencias. Se ha seguido la organización por lotes de referencia de `pyCelda`.

| Lote | Criterio |
|:-:|-|
| **`L0`** | Casos de uso de máxima importancia seleccionados para el testeo y la comprobación inicial de funcionalidades representativas del sistema. |
| **`L1`** | Casos de uso independientes dentro de la clasificación de dependencias. No dependen de un lote anterior. |
| **`L2`** | Casos de uso que dependen de funcionalidades del lote `L1`. |
| **`L3`** | Casos de uso que dependen de funcionalidades del lote `L2`. |

El lote `L0` se establece por importancia, no como requisito previo de `L1`. Por ejemplo, `crearTarea()` y `planificarTarea()` permiten comprobar el núcleo del planificador, mientras que `borrarAsignatura()` permite comprobar la gestión de la docencia y `abrirInicio()` el acceso al inicio. La selección de un caso para `L0` no elimina sus precondiciones funcionales. Los demás lotes reflejan el orden de dependencias acordado por el grupo, no una secuencia obligatoria de navegación.

## Priorización por lotes

La siguiente tabla recoge la clasificación de los casos de uso en los cuatro lotes de prioridad.

| **`L0`** · Máxima prioridad | **`L1`** · Independientes | **`L2`** · Dependen de L1 | **`L3`** · Dependen de L2 |
|-|-|-|-|
| `borrarAsignatura()` | `accederAsignaturas()` | `crearAsignatura()` | `consultarRecurso()` |
| `abrirInicio()` | `consultarAgendas()` | `accederAsignatura()` | `asignarRecurso()` |
| `planificarTarea()` | `consultarCalendarioAcademico()` | `crearAgenda()` | `editarRecurso()` |
| `crearTarea()` | `consultarJornada()` | `consultarAgenda()` | `borrarRecurso()` |
|  | `abrirPerfil()` | `eliminarAgenda()` | `cancelarSesion()` |
|  | `abrirTareas()` | `abrirTarea()` | `terminarJornada()` |
|  | `iniciarSesion()` | `actualizarJornada()` |  |
|  | `crearJornada()` | `actualizarPerfil()` |  |
|  | `definirCalendarioAcademico()` | `eliminarPerfil()` |  |
|  | `actualizarCalendarioAcademico()` | `editarAsignatura()` |  |
|  | `consultarDocentes()` | `consultarSesiones()` |  |
|  | `eliminarDocente()` | `editarTarea()` |  |
|  | `registrarDocente()` | `archivarTarea()` |  |
|  |  | `dividirTarea()` |  |
|  |  | `completarTarea()` |  |
|  |  | `consultarRecursos()` |  |
|  |  | `consultarDia()` |  |
|  |  | `editarAgenda()` |  |
|  |  | `finalizarSesion()` |  |
|  |  | `consultarSesion()` |  |
|  |  | `crearSesion()` |  |
|  |  | `actualizarDia()` |  |
|  |  | `alertarTarea()` |  |
|  |  | `iniciarJornada()` |  |
|  |  | `comenzarSesion()` |  |
|  |  | `modificarSesion()` |  |
|  |  | `cerrarSesion()` |  |

| Lote | Casos de uso |
|:-:|:-:|
| `L0` | 4 |
| `L1` | 13 |
| `L2` | 27 |
| `L3` | 6 |
| **Total** | **50** |

<div align="center">

![Priorización de los casos de uso del planificador docente](../../../images/pizarras/priorizacionCasosDeUso.png)

</div>

## Siguientes pasos

Una vez documentado el resultado, la priorización sirve de referencia para avanzar hacia el [detalle de casos de uso](../03-detalle-casos-uso/README.md). Se comenzará por los casos seleccionados en `L0` para comprobar los aspectos fundamentales del sistema, teniendo presentes sus precondiciones, y se continuará con los lotes según sus dependencias.

<div align="center">

[⬅ Casos de uso](../01-actores-casos-uso/README.md) &nbsp;·&nbsp; [🏠 Inicio](../../../README.md) &nbsp;·&nbsp; [Detalle ➡](../03-detalle-casos-uso/README.md)

</div>

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
