<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`iniciarSesion()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `iniciarSesion()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `iniciarSesion()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de `iniciarSesion()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarSesion/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Datos de acceso | Datos no válidos |
|:-:|:-:|
| ![Wireframe de `iniciarSesion()`](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarSesion/wireframe.svg) | ![Wireframe de `iniciarSesion()` con datos no válidos](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/iniciarSesion/wireframe-error.svg) |
| | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `No Registrado` (usuario que todavía no ha iniciado sesión) |
| **Objetivo** | Entrar en el planificador con su correo y su contraseña |
| **Tipo** | `Primario`, `esencial` |
| **Nivel** | `Subfunción` |

</div>

## Flujo de eventos

### Flujo principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
|:-:|-|
| 1 | `No Registrado` solicita iniciar sesión desde `SESION_CERRADA`. |
| 2 | El sistema permite introducir el correo y la contraseña, y permite solicitar entrar. |
| 3 | `No Registrado` introduce su correo y su contraseña, y solicita entrar. |
| 4 | El sistema comprueba que el correo está registrado y la contraseña es correcta, presenta el inicio del `Docente` y transiciona a `SESION_INICIADA`. A partir de aquí, el usuario actúa como `Docente` (o `Admin`). |

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Paso 4 (datos de acceso no válidos) | Si falta el correo o la contraseña, el correo no está registrado o la contraseña no es correcta, el sistema presenta el mensaje «El correo o la contraseña no son correctos» y vuelve a `SESION_CERRADA`, sin sesión. Desde ahí se puede volver a intentar. |

## Notas de diseño y trazabilidad

- **Correspondencia con el contexto**: el éxito es `SESION_CERRADA --> SESION_INICIADA : iniciarSesion()` y el error es el bucle `SESION_CERRADA --> SESION_CERRADA : iniciarSesion()` de los dos diagramas de contexto.
- **Actor `No Registrado`**: como en `pyCelda`, el inicio de sesión lo solicita un actor previo al usuario autenticado. El `Docente` no lanza `iniciarSesion()`: lo es cuando ya ha entrado. Si el correo no tiene cuenta, el usuario cae en el flujo de error y tiene que registrarse con `registrarDocente()`.
- **Un solo mensaje de error**: no se dice si falla el correo o la contraseña, para no revelar qué correos tienen cuenta.
- **Correspondencia con el wireframe**: los campos (`Correo`, `Contraseña`) y el botón `[Entrar]` son los de la especificación. El aviso en rojo corresponde a la salida `#red`.
- **Decisiones pendientes de validación**:
  - El modelo del dominio no tiene contraseña: `Docente` solo guarda `correo`. Habría que añadir `contraseña` a `Docente` o confirmar con el cliente si se entra con la cuenta de la universidad.
  - `registrarDocente()` no aparece en los diagramas de contexto, porque el actor `No Registrado` no tiene diagrama propio. Por eso la pantalla de inicio de sesión no ofrece registrarse.
  - No se limita el número de intentos fallidos.

## Referencias

- [Diagrama de contexto de `Docente`](../../01-actores-casos-uso/diagramaContextoDocente.puml) — `SESION_CERRADA --> SESION_INICIADA : iniciarSesion()` y bucle de error en `SESION_CERRADA`
- [Diagrama de contexto de `Admin`](../../01-actores-casos-uso/diagramaContextoAdmin.puml) — mismas transiciones
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — `No Registrado` asociado a `iniciarSesion()`
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — atributo `correo` de `Docente`
- [Sesión 03](../../../../docs/sesiones/sesion03.md) — glosario: el `No Registrado` solo puede registrarse o iniciar sesión

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>
