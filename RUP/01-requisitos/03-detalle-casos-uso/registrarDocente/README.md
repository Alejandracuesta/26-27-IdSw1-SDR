<div align="right">

<sub>[Inicio](../../../../README.md) · [Estructura](../../../../ESTRUCTURA.md) · [RUP](../../../README.md) [ [Modelo del dominio](../../../00-modelo-del-dominio/README.md) · [Actores y casos de uso](../../01-actores-casos-uso/README.md) · [Priorización](../../02-priorizar-casos-uso/README.md) · [Detalle](../README.md) [ **`registrarDocente()`** ] ] · [Documentación](../../../../docs/README.md)</sub>

</div>

# Planificador docente > `registrarDocente()`

<div align="center">

**[Información del caso de uso](#información-del-caso-de-uso)** &nbsp;·&nbsp; **[Flujo de eventos](#flujo-de-eventos)** &nbsp;·&nbsp; **[Notas de diseño](#notas-de-diseño-y-trazabilidad)** &nbsp;·&nbsp; **[Referencias](#referencias)**

</div>

Especificación y prototipado del caso de uso `registrarDocente()` (lote `L1`, estado: `✅ completado`).

<div align="center">

| ![Especificación de registrarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/registrarDocente/especificacion.svg) |
|-|
| <div align="right"><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div> |

</div>

<div align="center">

| Formulario de registro | Correo ya registrado | Confirmación de registro |
|:-:|:-:|:-:|
| ![Wireframe del formulario de registrarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/registrarDocente/registrarDocente-wireframe.svg) | ![Wireframe de error de registrarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/registrarDocente/registrarDocente-wireframe-error.svg) | ![Wireframe de confirmación de registrarDocente()](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/registrarDocente/registrarDocente-wireframe-confirmacion.svg) |
| | | <div align="right"><sup>Código fuente: [wireframes.puml](wireframes.puml)</sup></div> |

</div>

## Información del caso de uso

<div align="center">

| Atributo | Valor |
|-|-|
| **Actor** | `No Registrado` |
| **Objetivo** | Registrar una nueva cuenta de `Docente` para poder acceder al planificador docente. |
| **Tipo** | `Primario`, `real` |
| **Nivel** | `Objetivo de usuario` |

</div>

## Flujo de eventos

### Flujos alternativos y excepciones

| Punto de desviación | Descripción y resolución del sistema |
|-|-|
| Al solicitar el registro (datos no válidos) | Si los datos introducidos no son válidos, el sistema presenta un mensaje de error y vuelve al formulario de registro, conservando los datos introducidos salvo la contraseña. |
| Al solicitar el registro (correo ya registrado) | Si el correo electrónico ya está registrado, el sistema presenta un mensaje de error y vuelve al formulario de registro, conservando el nombre y el correo electrónico, pero dejando vacío el campo de contraseña. |
| Durante la solicitud de datos (cancelación) | Si el actor `No Registrado` solicita cancelar el registro, el sistema no aplica cambios y retorna a `SESION_CERRADA`. |

## Notas de diseño y trazabilidad

- **Reglas aplicadas**: el nombre, el correo electrónico y la contraseña son obligatorios. El correo electrónico no puede estar asociado a otro usuario registrado.
- **Tratamiento de errores**: cuando los datos no son válidos o el correo electrónico ya está registrado, el sistema conserva los datos introducidos, excepto la contraseña, que debe introducirse nuevamente.
- **Navegabilidad**: `registrarDocente()` se ejecuta desde `SESION_CERRADA`. Tanto si el registro se completa correctamente como si se cancela, se retorna a dicho estado.
- **Inicio de sesión**: el registro correcto de un docente no implica el inicio automático de sesión. El docente debe acceder posteriormente mediante [`iniciarSesion()`](../iniciarSesion/README.md).
- **Correspondencia con los wireframes**: el formulario permite introducir el nombre, el correo electrónico y la contraseña. El botón `Registrarse` corresponde a la solicitud de registro, la confirmación de registro correcto a la transición `#green`, el botón `Cancelar` a la transición `#blue` y el mensaje de error a la transición `#red`, que vuelve al formulario de registro.

## Referencias

- [Diagrama de contexto de `No Registrado`](../../01-actores-casos-uso/diagramaContextoNoRegistrado.puml) — `SESION_CERRADA --> SESION_CERRADA : registrarDocente()`.
- [`actoresCasosUsoPerfil.puml`](../../01-actores-casos-uso/actoresCasosUsoPerfil.puml) — catálogo de casos de uso del bloque `Perfil`.
- [Priorización de casos de uso](../../02-priorizar-casos-uso/README.md) — clasificado en el lote `L1`.
- [Modelo del dominio](../../../00-modelo-del-dominio/diagramaDeClasesFormal.puml) — entidad `Docente`.
- [`iniciarSesion()`](../iniciarSesion/README.md) — acceso al sistema tras completar el registro.

---

<div align="center">

<sub>Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027</sub>

</div>