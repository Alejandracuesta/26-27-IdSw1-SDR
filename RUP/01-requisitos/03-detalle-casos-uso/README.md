<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../README.md) [ [Modelo del dominio](../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../01-actores-casos-uso/README.md) · [Priorización](../02-priorizar-casos-uso/README.md) · **Detalle** ] · [Documentación](../../../docs/README.md)</sub>

</div>

# Detalle de casos de uso

<div align="center">

**[Casos de uso detallados](#casos-de-uso-detallados)** &nbsp;·&nbsp; **[Estructura por caso de uso](#estructura-por-caso-de-uso)** &nbsp;·&nbsp; **[Convenciones de referencia](#convenciones-de-referencia-pycelda)**

</div>

Convenciones, estructura de carpetas y reglas de especificación y prototipado para detallar cada caso de uso siguiendo la referencia de `pyCelda` (estado: 🟡 en curso).

> [!NOTE]
> **Fase en curso (`L0`).** Esta carpeta sigue la convención de `pyCelda` (`03-detalle-casos-uso/`) para alojar la especificación y el prototipado de cada caso de uso a partir de los [diagramas de contexto](../01-actores-casos-uso/README.md#diagramas-de-contexto) y la [priorización](../02-priorizar-casos-uso/README.md).

## Casos de uso detallados

| Lote | Caso de uso | Actor | Estado | Ficha |
|:-:|-|-|:-:|-|
| `L0` | `abrirInicio()` | `Docente`, `Admin` | ✅ | [Ver detalle](abrirInicio/README.md) |
| `L0` | `borrarAsignatura()` | `Docente`, `Admin` | 🟡 | [Ver detalle](borrarAsignatura/README.md) |
| `L0` | `planificarTarea()` | `Docente`, `Admin` | 🟡 | [Ver detalle](planificarTarea/README.md) |
| `L2` | `definirDia()` | `Docente` | 🟡 | [Ver detalle](definirDia/README.md) |
| `L2` | `consultarDia()` | `Docente` | 🟡 | [Ver detalle](consultarDia/README.md) |
| `L2` | `actualizarDia()` | `Docente` | 🟡 | [Ver detalle](actualizarDia/README.md) |

## Estructura por caso de uso

Para iniciar un nuevo caso de uso, copia la carpeta plantilla [`plantillaFolder/`](plantillaFolder/README.md) como `<nombreCasoUso>/` aquí dentro, sustituye los marcadores entre `<ANGULOS>` y elimina los bloques opcionales que no apliquen. Cada carpeta mantiene tres archivos fijos:

| Archivo | Propósito |
|-|-|
| `especificacion.puml` | Diagrama de estados interno del caso de uso (conversación Actor / Sistema y todas las salidas posibles). |
| `wireframes.puml` | Prototipos de interfaz tecnología-agnósticos en PlantUML Salt (`@startsalt`), alineados con la especificación. |
| `README.md` | Ficha del caso de uso: enlaces a los diagramas SVG, tabla `Actor / Objetivo / Tipo / Nivel`, flujo de eventos *(opcional)* y referencias. |

Los diagramas `.svg` exportados se guardan en espejo bajo [`images/RUP/01-requisitos/`](../../../images/RUP/01-requisitos/) en su carpeta equivalente `03-detalle-casos-uso/<nombreCasoUso>/`.

## Convenciones de referencia (`pyCelda`)

1. **Especificación primero, wireframe después**: el prototipo no añade botones ni estados que no existan en `especificacion.puml`.
2. **Estados de entrada y salida en `especificacion.puml`**: usa los nombres reales de `diagramaContexto<Actor>.puml`, declarando los destinos con sufijo `_SALIDA` (`state ESTADO_SALIDA as "ESTADO"`) para evitar cruces de flechas.
3. **Colores de transición en `especificacion.puml`**:
   - `#green` — camino de éxito.
   - `#red` — fallo de precondición o regla de negocio (`<<choice>>`).
   - `#blue` — cancelación explícita del actor (solo cuando hay confirmación intermedia).
4. **Vocabulario cerrado** para las notas entre Actor y Sistema:

| Actor | Sistema |
|-|-|
| `introduce` | `permite introducir` |
| `solicita introducir` | `permite solicitar` |
| `solicita` | `presenta` / `muestra` / `visualiza` |
| `selecciona` | `presenta selección de` |

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
