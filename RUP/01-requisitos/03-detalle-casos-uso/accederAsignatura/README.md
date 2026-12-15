<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`accederAsignatura()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `accederAsignatura()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `accederAsignatura()` (lote `2`, estado: `🟡 En curso`).

<div align="center">

| ![Especificación de `accederAsignatura()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignatura/especificacion.svg) |
|:-:|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|:-|:-|
| **Actor** | `Docente` |
| **Objetivo** | Acceder a una asignatura concreta para visualizar su información. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|:-|
| 1 | El `Docente` selecciona una asignatura desde el estado `ASIGNATURAS_ABIERTA` o `SESIONES_ABIERTA`. |
| 2 | Si el acceso se realiza desde `SESIONES_ABIERTA`, el sistema comprueba que la sesión asociada a la asignatura no está cancelada. |
| 3 | El sistema obtiene la información de la asignatura seleccionada. |
| 4 | El sistema presenta la información de la asignatura al `Docente`. |
| 5 | El sistema transiciona al estado `ASIGNATURA_ABIERTA`. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|:-|:-|
| A1 (`Sesión asociada cancelada`) | 1. El `Docente` selecciona una asignatura desde `SESIONES_ABIERTA`.<br>2. El sistema comprueba que la sesión asociada está cancelada.<br>3. El sistema no permite acceder a la asignatura.<br>4. El sistema permanece en `SESIONES_ABIERTA`, sin realizar cambios. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: No se permite acceder a una asignatura cuya sesión asociada esté cancelada cuando se intenta acceder desde `SESIONES_ABIERTA`.
- **Correspondencia con el wireframe**: La interfaz debe mostrar la información correspondiente a la asignatura seleccionada.
- **Estados implicados**:
  - `ASIGNATURAS_ABIERTA`: primer estado de origen.
  - `SESIONES_ABIERTA`: segundo estado de origen.
  - `ASIGNATURA_ABIERTA`: estado de destino cuando el acceso se realiza correctamente.
- **Resultados posibles**:
  - Información de la asignatura presentada correctamente.
  - Acceso bloqueado si la sesión asociada está cancelada; se permanece en `SESIONES_ABIERTA`.

## Referencias

- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificación del caso de uso.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidades y relaciones implicadas.
- [Diagrama de especificación](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/accederAsignatura/especificacion.svg) — interacción entre el docente y el sistema.
- [Diagrama de contexto](../../01-actores-casos-uso/diagramaContextoDocente.puml) — estados y transiciones asociados al acceso a una asignatura.
- [`accederAsignaturas()`](../accederAsignaturas/README.md) — acceso al listado de asignaturas.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
