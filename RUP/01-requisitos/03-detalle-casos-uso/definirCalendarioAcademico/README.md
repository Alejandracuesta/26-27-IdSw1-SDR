<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`definirCalendarioAcademico()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `definirCalendarioAcademico()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación del caso de uso `definirCalendarioAcademico()` (lote `L1`, estado: 🟡 en curso).

<div align="center">

| ![especificacion de definirCalendarioAcademico()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/definirCalendarioAcademico/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

## Información del caso de uso

| Atributo | Valor |
|-|-|
| **Actor** | `Admin` |
| **Objetivo** | Definir el calendario académico de un curso con las fechas y tipos de sus días. |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Admin` solicita definir calendario desde `SESION_INICIADA`. |
| 2 | El sistema permite introducir curso y seleccionar modalidad manual o archivo. |
| 3 | `Admin` introduce curso, selecciona manual, introduce fechas y tipos y solicita revisar. |
| 4 | El sistema valida los datos y presenta el calendario para confirmar o cancelar. |
| 5 | `Admin` solicita confirmar. El sistema establece el calendario y lo presenta en `CALENDARIO_ACADEMICO_ABIERTO`, con las acciones consultar día, actualizar calendario e inicio. |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 3 (Archivo) | Admin selecciona archivo, lo introduce y solicita revisar; continúa en el paso 4. |
| Paso 4 (Datos inválidos) | Curso vacío o existente, archivo ilegible, fechas inválidas o repetidas, tipos inválidos o ausencia de días: el sistema presenta el motivo y vuelve al paso 2 sin cambios. |
| Paso 5 (Cancelación) | Admin solicita cancelar; retorna a `SESION_INICIADA` sin cambios. |

## Notas de diseño y trazabilidad

- La introducción manual o desde archivo procede de `RF-02`. El formato de archivo y la cobertura exacta del curso quedan pendientes de acuerdo.
- Validaciones, revisión previa, unicidad por curso y retorno por cancelación son propuestas de diseño. El retorno no está explicitado en el diagrama de contexto y requiere validación del equipo.
- Los tipos de día respetan `RF-01`, `RF-05`, `RN-01C` y `RN-02C`. No se especifica aquí la resolución de conflictos con planificación preexistente; debe acordarse antes de implementar.
- El prototipado de interfaz queda fuera del alcance de este detallado por decisión del equipo; no se incluyen wireframes.
- Exportación de `especificacion.svg` pendiente de comprobación.

## Referencias

- [Diagrama de contexto de Admin](../../01-actores-casos-uso/diagramaContextoAdmin.puml)
- [Catálogo de Tiempo](../../01-actores-casos-uso/actoresCasosUsoTiempo.puml)
- [Priorización](../../02-priorizar-casos-uso/README.md) — `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — `CalendarioAcad` y `Dia`.
- [Sesión 01](../../../../docs/sesiones/sesion01.md) — `RF-01`, `RF-02`, `RF-05`, `RN-01C`, `RN-02C` (01:29–05:17).

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
