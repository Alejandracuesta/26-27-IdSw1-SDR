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
<div align="center">
   
| Lote | Caso de uso | Actor | Estado |
|:-:|-|-|:-:|
| `L0` | [`borrarAsignatura()`](borrarAsignatura/README.md) | `Docente`, `Admin` | 🟡 |
| `L0` | [`abrirInicio()`](abrirInicio/README.md) | `Docente`, `Admin` | ✅ |
| `L0` | [`planificarTarea()`](planificarTarea/README.md) | `Docente`, `Admin` | 🟡 |
| `L0` | [`crearTarea()`](crearTarea/README.md) | `Docente`, `Admin` | ✅ |
| `L1` | [`accederAsignaturas()`](accederAsignaturas/README.md) | `Docente`, `Admin` | 🟡 |
| `L1` | `consultarAgendas()` | `Docente`, `Admin` | ⏳ |
| `L1` | [`consultarCalendarioAcademico()`](consultarCalendarioAcademico/README.md) | `Docente`, `Admin` | 🟡 |
| `L1` | [`consultarJornada()`](consultarJornada/README.md) | `Docente`, `Admin` | ✅ |
| `L1` | [`abrirPerfil()`](abrirPerfil/README.md) | `Docente`, `Admin` | ✅ |
| `L1` | `abrirTareas()` | `Docente`, `Admin` | ⏳ |
| `L1` | [`iniciarSesion()`](iniciarSesion/README.md) | `No Registrado` | ✅ |
| `L1` | [`definirCalendarioAcademico()`](definirCalendarioAcademico/README.md) | `Admin` | 🟡 |
| `L1` | [`actualizarCalendarioAcademico()`](actualizarCalendarioAcademico/README.md) | `Admin` | ✅ |
| `L1` | [`consultarDocentes()`](consultarDocentes/README.md) | `Admin` | 🟡 |
| `L1` | [`eliminarDocente()`](eliminarDocente/README.md) | `Admin` | 🟡 |
| `L1` | `registrarDocente()` | `No Registrado` | ⏳ |
| `L2` | [`crearAsignatura()`](crearAsignatura/README.md) | `Docente`, `Admin` | 🟡 |
| `L2` | [`accederAsignatura()`](accederAsignatura/README.md) | `Docente`, `Admin` | 🟡 |
| `L2` | `crearAgenda()` | `Docente`, `Admin` | ⏳ |
| `L2` | `consultarAgenda()` | `Docente`, `Admin` | ⏳ |
| `L2` | `eliminarAgenda()` | `Docente`, `Admin` | ⏳ |
| `L2` | `abrirTarea()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`actualizarJornada()`](actualizarJornada/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `terminarJornada()` | `Docente`, `Admin`, `Tiempo` | ⏳ |
| `L2` | [`actualizarPerfil()`](actualizarPerfil/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | [`eliminarPerfil()`](eliminarPerfil/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `editarAsignatura()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`consultarSesionesClase()`](consultarSesionesClase/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `editarTarea()` | `Docente`, `Admin` | ⏳ |
| `L2` | `archivarTarea()` | `Docente`, `Admin` | ⏳ |
| `L2` | `dividirTarea()` | `Docente`, `Admin` | ⏳ |
| `L2` | `completarTarea()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`consultarRecursos()`](consultarRecursos/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `editarAgenda()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`impartirSesionClase()`](impartirSesionClase/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `cancelarSesionClase()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`consultarSesionClase()`](consultarSesionClase/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | `crearSesionClase()` | `Docente`, `Admin` | ⏳ |
| `L2` | [`alertarTarea()`](alertarTarea/README.md) | `Tiempo` | ✅ |
| `L2` | [`iniciarJornada()`](iniciarJornada/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | [`modificarSesionClase()`](modificarSesionClase/README.md) | `Docente`, `Admin` | ✅ |
| `L2` | [`cerrarSesion()`](cerrarSesion/README.md) | `Docente`, `Admin` | ✅ |
| `L3` | [`consultarRecurso()`](consultarRecurso/README.md) | `Docente`, `Admin` | ✅ |
| `L3` | [`asignarRecurso()`](asignarRecurso/README.md) | `Docente`, `Admin` | ✅ |
| `L3` | [`editarRecurso()`](editarRecurso/README.md) | `Docente`, `Admin` | ✅ |
| `L3` | [`borrarRecurso()`](borrarRecurso/README.md) | `Docente`, `Admin` | ✅ |

</div>

**Leyenda:** ✅ completado (especificación y wireframes) · 🟡 en curso (falta el wireframe o la ficha) · ⏳ pendiente (sin empezar). Llevamos **21 completados**, **9 en curso** y **16 pendientes** de 46.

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
4. **Un dato o una acción por línea** en las notas: *«Admin introduce fechas»*, *«Admin introduce tipos de día»*, *«Admin solicita revisar»*, en lugar de *«Admin introduce fechas y tipos de día y solicita revisar»*. Así se valida mejor y el wireframe sale en el mismo orden ([reunión 01](../../../docs/reuniones/reunion01.md), 01:11:09).
5. **Vocabulario cerrado** para las notas entre Actor y Sistema:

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
