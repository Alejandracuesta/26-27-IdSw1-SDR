<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`iniciarJornada()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `iniciarJornada()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Caso de uso del lote `L2` · ✅ completado

<div align="center">

| ![Especificación de `iniciarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarJornada/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Recordatorio en la jornada | Jornada sin actividades previstas |
|:-:|:-:|
| ![Wireframe `Recordatorio en la jornada` de `iniciarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarJornada/wireframe.svg) | ![Wireframe `Jornada sin actividades previstas` de `iniciarJornada()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarJornada/wireframe-sin-actividades.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` y `Admin` por generalización |
| **Objetivo** | Recordar al docente las tareas previstas para hoy dentro de la jornada abierta. |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Objetivo de usuario` |
| **Entrada** | `JORNADA_ABIERTA` |
| **Salida** | `JORNADA_ABIERTA` |

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | El docente solicita iniciar jornada desde la vista abierta. |
| 2 | El sistema muestra la fecha, identifica el tipo de día y comprueba si hay tareas previstas para hoy. |
| 3 | El sistema muestra el bloque de recordatorio dentro de `JORNADA_ABIERTA`. Bajo la fecha y el tipo de día aparecen los títulos de las tareas previstas para hoy. |

### Flujos alternativos y excepciones

| Punto de desviación | Resolución |
|-|-|
| Paso 2 · Sin tareas previstas | El recordatorio indica que hoy no hay tareas previstas. Es un resultado normal tanto si hay clases como si la jornada carece de actividades. |

## Notas de diseño y trazabilidad

- [Consultar jornada](../consultarJornada/README.md) presenta la planificación completa. El aviso reutiliza la fecha y el tipo de día visibles y se centra en las tareas, sin abrir otra pantalla, registrar un fichaje ni modificar el seguimiento.
- El cliente confirmó en [#44](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/44#issuecomment-7961122415) el recordatorio de tareas. El [catálogo de Tiempo](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml) y los diagramas de contexto mantienen `iniciarJornada()` a petición del docente.
- La revisión de [#51](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/51) y la propuesta de [#58](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/58#issuecomment-8159218621) dejan por confirmar si `recordarTareasJornada()` sustituirá a `iniciarJornada()`.
- [RN-01C](../../../../docs/sesiones/sesion01.md) impide planificar en festivos. Queda por validar qué ocurre en festivos o sin jornada definida, en qué horario puede solicitarse el recordatorio y si puede repetirse en una jornada ya iniciada.

## Referencias

- [Revisión de la issue #63](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/63#issuecomment-8234926223)
- [Contexto de Admin](../../01-actores-casos-uso/diagramaContextoAdmin.puml) y [contexto de Docente](../../01-actores-casos-uso/diagramaContextoDocente.puml)
- [Priorización](../../02-priorizar-casos-uso/README.md)
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml)

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
