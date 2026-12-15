<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`actualizarJornada()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `actualizarJornada()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `actualizarJornada()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `actualizarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarJornada/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario | Hora no válida |
|:-:|:-:|
| ![Wireframe de `actualizarJornada()` con el formulario](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarJornada/wireframe.svg) | ![Wireframe de `actualizarJornada()` con una hora no válida](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarJornada/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Cambiar la hora de inicio y la hora de fin de la `Jornada` del `Día` actual, para que la planificación respete su horario de trabajo |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita actualizar jornada desde `JORNADA_ABIERTA`. |
| 2 | El sistema presenta la Jornada del Día actual y permite introducir la hora de inicio y la hora de fin. |
| 3 | `Docente` introduce las horas y solicita actualizar. |
| 4 | El sistema presenta la Jornada actualizada y permanece en `JORNADA_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (hora vacía o no válida) | Si falta una hora o la hora de fin no es posterior a la de inicio, el sistema presenta el mensaje de la hora que falla y vuelve a la solicitud de datos, conservando lo introducido. |
| Paso 3 (cancelación) | Si `Docente` solicita cancelar, el sistema no cambia la Jornada y vuelve a `JORNADA_ABIERTA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: cada profesor mete su propio horario de trabajo (`RF-03`) y puede configurarlo (`RNF-03`). La `Jornada` tiene `horaInicio` y `horaFin` ([modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml)), por eso son los dos únicos campos.
- **Correspondencia con el wireframe**: los campos y los botones (`Actualizar`, `Cancelar`) son los de la especificación. El aviso en rojo corresponde a la transición `#red`, que vuelve a la solicitud de datos. El `Día` se muestra, pero no se edita.
- **Pendiente de confirmar con el cliente**: si el `Docente` puede cambiar la jornada de otros días además del actual (`RF-03` habla del horario de *cada día*), y qué pasa con las Tareas ya planificadas que quedan fuera de la nueva jornada (`RN-04`).

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `JORNADA_ABIERTA --> JORNADA_ABIERTA : actualizarJornada()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — hereda las mismas transiciones del `Docente`
- [`actoresCasosUsoTiempo.puml`](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) — catálogo de casos de uso del bloque `Tiempo`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `Docente`, `Jornada` y `Día`
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — horario de trabajo propio de cada profesor (`RF-03`, `06:40`), configurable (`RNF-03`, `07:04`) y todo dentro de él (`RN-04`, `07:12`)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
