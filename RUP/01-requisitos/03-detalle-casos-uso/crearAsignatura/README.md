<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`crearAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `crearAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `crearAsignatura()` (lote `2`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `crearAsignatura()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearAsignatura/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>


## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Crear una nueva asignatura introduciendo sus datos y acceder a su información. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita crear una nueva asignatura desde el estado `ASIGNATURAS_ABIERTA`. |
| 2 | El sistema presenta el formulario para introducir los datos de la asignatura. |
| 3 | El `Docente` introduce los datos de la asignatura y solicita guardarla. |
| 4 | El sistema comprueba que la asignatura no exista previamente. |
| 5 | El sistema registra la nueva asignatura y confirma su creación. |
| 6 | El sistema presenta la información de la asignatura y transiciona al estado `ASIGNATURA_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| Paso `4` (`Asignatura ya existente`) | Si el docente introduce una asignatura que ya tiene creada, el sistema informa de que la asignatura ya existe y solicita modificar los datos. El docente puede corregirlos y volver a solicitar el guardado. |
| Paso `3` (`Cancelación`) | Si el `Docente` solicita cancelar la creación, el sistema no registra la asignatura y vuelve al estado `ASIGNATURAS_ABIERTA`, sin realizar cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: El sistema comprueba que la asignatura no esté creada previamente para evitar duplicados.
- **Correspondencia con el wireframe**: La interfaz debe mostrar un formulario para introducir los datos de la asignatura, permitir guardar o cancelar la operación y mostrar un mensaje si la asignatura ya existe.
- **Estados implicados**:
  - `ASIGNATURAS_ABIERTA`: estado de origen.
  - `ASIGNATURA_ABIERTA`: estado de destino cuando la creación se realiza correctamente.
- **Resultados posibles**:
  - Asignatura creada correctamente y acceso a `ASIGNATURA_ABIERTA`.
  - Creación bloqueada porque la asignatura ya existe, permitiendo corregir los datos.
  - Creación cancelada, sin cambios, y retorno a `ASIGNATURAS_ABIERTA`.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/crearAsignatura/especificacion.svg) — interacción entre el docente y el sistema.
- [Diagrama de contexto](../../01-actores-casos-uso/diagramaContextoDocente.puml) — estados y transiciones asociados a la creación de una asignatura.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>