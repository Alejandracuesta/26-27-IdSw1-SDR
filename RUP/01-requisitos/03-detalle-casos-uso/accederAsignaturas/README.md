<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`accederAsignaturas()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `accederAsignaturas()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `accederAsignaturas()` (lote `L1`, estado: `🟡 en curso`).

<div align="center">

| ![Especificación de `accederAsignaturas()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignaturas/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Acceder al apartado de asignaturas para visualizar el listado de asignaturas disponibles. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` solicita acceder al apartado de asignaturas desde el estado `SESION_INICIADA` o `ASIGNATURA_ABIERTA`. |
| 2 | El sistema procesa la solicitud de acceso al apartado de asignaturas. |
| 3 | El sistema presenta el apartado de asignaturas y muestra el listado de asignaturas disponibles. |
| 4 | El sistema transiciona al estado `ASIGNATURAS_ABIERTA`. |

### Flujos alternativos y excepciones

No se contemplan flujos alternativos ni excepciones específicas para este caso de uso, ya que no están definidas en el diagrama de contexto.

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: El acceso a asignaturas permite visualizar el listado de asignaturas disponibles, sin incluir las operaciones de consulta de una asignatura concreta o creación de una nueva.
- **Correspondencia con el wireframe**: La interfaz debe mostrar el apartado de asignaturas y el listado de asignaturas disponibles.
- **Estados implicados**:
  - `SESION_INICIADA`: primer estado de origen.
  - `ASIGNATURA_ABIERTA`: segundo estado de origen.
  - `ASIGNATURAS_ABIERTA`: estado de destino.
- **Resultados posibles**: Apartado de asignaturas presentado correctamente.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignaturas/especificacion.svg) — interacción entre el docente y el sistema.
- [Diagrama de contexto](../../01-actores-casos-uso/diagramaContextoDocente.puml) — estados y transiciones asociados al acceso a una asignatura.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>