<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../README.md) [ [Modelo del dominio](../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../01-actores-casos-uso/README.md) · [Priorización](../02-priorizar-casos-uso/README.md) · **Detalle** ] · [Documentación](../../../docs/README.md)</sub>

</div>

# Detalle de casos de uso

> [!NOTE]
> **Fase pendiente de iniciar.** Esta carpeta sigue la convención de `pyCelda` (`03-detalle-casos-uso/`) para alojar la especificación y el prototipado de cada caso de uso una vez cerrados el diagrama de contexto y la priorización.

## Estructura por caso de uso

Cuando se detalle un caso de uso, se crea una carpeta `<nombreCasoUso>/` aquí dentro con tres archivos fijos:

| Archivo | Propósito |
|-|-|
| `especificacion.puml` | Diagrama de estados interno del caso de uso (conversación Actor / Sistema y todas las salidas posibles). |
| `wireframes.puml` | Prototipos de interfaz tecnología-agnósticos en PlantUML Salt (`@startsalt`), alineados con la especificación. |
| `README.md` | Ficha mínima del caso de uso: enlaces a los diagramas SVG, tabla `Actor / Objetivo / Tipo / Nivel` y referencias. |

Los diagramas `.svg` exportados se guardan en espejo bajo [`images/RUP/01-requisitos/`](../../../images/RUP/01-requisitos/) en su carpeta equivalente `03-detalle-casos-uso/<nombreCasoUso>/`.

## Convenciones de referencia (`pyCelda`)

1. **Especificación primero, wireframe después**: el prototipo no añade botones ni estados que no existan en `especificacion.puml`.
2. **Colores de transición en `especificacion.puml`**:
   - `#green` — camino de éxito.
   - `#red` — fallo de precondición o regla de negocio (`<<choice>>`).
   - `#blue` — cancelación explícita del actor (solo cuando hay confirmación intermedia).
3. **Vocabulario cerrado** para las notas entre Actor y Sistema:

| Actor | Sistema |
|-|-|
| `introduce` | `permite introducir` |
| `solicita introducir` | `permite solicitar` |
| `solicita` | `presenta` / `muestra` / `visualiza` |
| `selecciona` | `presenta selección de` |

<div align="center">

[⬅ Priorización](../02-priorizar-casos-uso/README.md) &nbsp;·&nbsp; [🏠 Inicio](../../../README.md) &nbsp;·&nbsp; [Estructura ➡](../../../ESTRUCTURA.md)

</div>

---

<div align="center">
<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>
</div>
