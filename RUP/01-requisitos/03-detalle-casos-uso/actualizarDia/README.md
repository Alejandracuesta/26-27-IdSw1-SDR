<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`actualizarDia()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `actualizarDia()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `actualizarDia()` (lote `L2`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `actualizarDia()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarDia/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Modificar la información de un día definido y guardar los cambios tras la confirmación del docente. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita actualizar el día desde el estado `DIA_ABIERTO`. |
| 2 | El sistema comprueba que el día está definido y no está archivado. |
| 3 | El sistema presenta la información del día y el `Docente` modifica los datos. |
| 4 | El `Docente` confirma la actualización. |
| 5 | El sistema guarda los cambios y vuelve a `DIA_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| Paso `2` (`Día no definido o archivado`) | Si el día no se ha definido o está archivado, el sistema informa de que no se puede actualizar el día y vuelve a `DIA_ABIERTO` sin realizar cambios. |
| Paso `4` (`Cancelación`) | El `Docente` cancela la actualización. El sistema descarta los cambios y vuelve a `DIA_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Regla aplicada**: Solo se puede actualizar un día definido que no esté archivado. Los cambios se guardan al confirmar.
- **Correspondencia con el wireframe**: La interfaz permite editar los datos, confirmar la actualización o cancelarla. Si el día no admite cambios, muestra un aviso.
- **Estados implicados**: `DIA_ABIERTO` es el estado de entrada y de salida.
- **Resultados posibles**:
  - `confirmado` — el sistema guarda los cambios.
  - `cancelado` — el sistema descarta los cambios.
  - `noDisponible` — el día no está definido o está archivado.
- **Actor pendiente de revisión**: La [incidencia #32](https://github.com/Alejandracuesta/26-27-IdSw1-SDR/issues/32) describe la interacción del `Docente`. La [matriz de trazabilidad](../../../README.md) asigna esta operación a `Admin`.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/actualizarDia/especificacion.svg) — interacción entre el docente y el sistema.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
