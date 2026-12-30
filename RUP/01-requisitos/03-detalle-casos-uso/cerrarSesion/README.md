<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`cerrarSesion()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `cerrarSesion()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `cerrarSesion()` (lote `L2`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `cerrarSesion()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cerrarSesion/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Pantalla de inicio de sesión (la misma que en `iniciarSesion()`) |
|:-:|
| ![Wireframe de inicio de sesión, reutilizado de `iniciarSesion()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarSesion/wireframe.svg) |
| <div align="right"><sup>Código fuente: [wireframes.puml de `iniciarSesion()`](../iniciarSesion/wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `Docente` / `Admin` (hereda de `Docente`) |
| **Objetivo** | Salir del planificador |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `Docente` solicita cerrar sesión desde `SESION_INICIADA`. |
| 2 | El sistema presenta directamente la pantalla de inicio de sesión y permite solicitar `iniciarSesion()`. Transiciona a `SESION_CERRADA`. |

### Flujos alternativos y excepciones

No tiene: no pide datos ni confirmación, así que no hay errores ni cancelación.

## Notas de diseño y trazabilidad

- **Correspondencia con el contexto**: `SESION_INICIADA --> SESION_CERRADA : cerrarSesion()` en los dos diagramas de contexto. Solo se puede cerrar sesión desde el inicio (`SESION_INICIADA`).
- **Sin confirmación**: cerrar sesión no borra ni cambia datos, así que no se pide confirmar. Por eso no hay salida `#blue`.
- **Sin mensaje propio, wireframe reutilizado**: al cerrar sesión no se muestra ningún aviso; se pasa directamente a la pantalla de inicio de sesión. Por eso este caso de uso no tiene wireframe propio y usa el de [`iniciarSesion()`](../iniciarSesion/README.md), que es la pantalla de `SESION_CERRADA`.
- **Correspondencia con el wireframe**: el formulario de correo y contraseña con `[Entrar]` corresponde a `iniciarSesion()`, la única transición que sale de `SESION_CERRADA`.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_INICIADA --> SESION_CERRADA : cerrarSesion()`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — misma transición
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — `Docente` asociado a `cerrarSesion()`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L2`

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
