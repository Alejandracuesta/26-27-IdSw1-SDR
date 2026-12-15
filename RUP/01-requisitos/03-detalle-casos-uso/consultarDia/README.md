<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`consultarDia()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `consultarDia()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `consultarDia()` (lote `L2`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `consultarDia()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDia/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Revisar la información de un día sin modificarla. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita consultar el día desde el estado `DIA_ABIERTO`. |
| 2 | El sistema comprueba que la información del día está disponible. |
| 3 | El sistema muestra la información del día al `Docente`. |
| 4 | El `Docente` solicita finalizar la consulta. |
| 5 | El sistema cierra la consulta y vuelve a `DIA_ABIERTO` sin modificar los datos. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| Paso `2` (`Información no disponible`) | Si la información del día no está disponible, el sistema informa de que no se puede consultar el día y vuelve a `DIA_ABIERTO` sin realizar cambios. |
| Paso `4` (`Cancelación`) | El `Docente` cancela la consulta. El sistema vuelve a `DIA_ABIERTO` sin modificar los datos. |

## Notas de diseño y trazabilidad

- **Regla aplicada**: La consulta es de solo lectura. Ningún recorrido modifica el día.
- **Correspondencia con el wireframe**: La interfaz muestra la información del día y permite finalizar o cancelar la consulta. Si la información no está disponible, muestra un aviso.
- **Estados implicados**: `DIA_ABIERTO` es el estado de entrada y de salida.
- **Resultados posibles**:
  - `consultado` — el docente finaliza la consulta.
  - `cancelado` — el docente cancela la consulta.
  - `noDisponible` — la información del día no está disponible.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarDia/especificacion.svg) — interacción entre el docente y el sistema.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
