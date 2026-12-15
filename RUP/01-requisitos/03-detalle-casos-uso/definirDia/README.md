<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`definirDia()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `definirDia()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `definirDia()` (lote `L2`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `definirDia()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/definirDia/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Definir un día abierto y guardar su definición al confirmar. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita definir el día desde el estado `DIA_ABIERTO`. |
| 2 | El sistema comprueba que el día no está archivado. |
| 3 | El sistema presenta la información del día y permite al `Docente` definirlo. |
| 4 | El `Docente` confirma la definición del día. |
| 5 | El sistema guarda la definición y vuelve a `DIA_ABIERTO`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| Paso `2` (`Día archivado`) | El sistema informa de que no se puede definir un día archivado y vuelve a `DIA_ABIERTO` sin realizar cambios. |
| Paso `4` (`Cancelación`) | El `Docente` cancela la definición. El sistema descarta los cambios y vuelve a `DIA_ABIERTO`. |

## Notas de diseño y trazabilidad

- **Regla aplicada**: Un día archivado no se puede modificar.
- **Correspondencia con el wireframe**: La interfaz permite consultar la información del día, confirmar su definición o cancelarla. Si el día está archivado, solo se muestra el aviso.
- **Estados implicados**: `DIA_ABIERTO` es el estado de entrada y de salida.
- **Resultados posibles**:
  - `confirmado` — el día queda definido.
  - `cancelado` — el docente cancela sin guardar cambios.
  - `archivado` — el sistema impide la modificación.
- **Actor pendiente de revisión**: Esta especificación describe una acción del `Docente`. El [modelo de actores](../../01-actores-casos-uso/README.md) asigna `definirDia()` a `Tiempo` como acción automática.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/definirDia/especificacion.svg) — interacción entre el docente y el sistema.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
