<div align="right">

<sub>[Inicio](../../../README.md) · [Estructura](../../../ESTRUCTURA.md) · [RUP](../../../RUP/README.md) · [Documentación](../../README.md) [ [Sesion 01](../sesion01.md) · [Sesion 02](../sesion02.md) · [Sesion 03](../sesion03.md) · [Reunión con el profesor 01](../reunionProfesor01.md) [ **Transcript** ] · [Uso de IA](../../../AI-uso.md) ]</sub>

</div>

# Reunión con el profesor 01: Revisión del proyecto — Planificador Docente

<div align="center">

**[Metadatos](#1-metadatos-de-la-sesión)** &nbsp;·&nbsp; **[Participantes](#2-registro-de-participantes)** &nbsp;·&nbsp; **[Transcripción](#3-transcripción)**

</div>

Transcripción de la reunión de revisión del proyecto Planificador Docente con el profesor Masías. Recoge el trabajo realizado hasta el momento por el Grupo 4, la revisión del repositorio, la documentación y los modelos del proyecto, así como las observaciones y recomendaciones para continuar su desarrollo.

## 1. Metadatos de la Sesión

| Campo | Detalle |
| :--- | :--- |
| **Fecha** | 2026-12-17 |
| **Duración** | 01:16:18 |
| **Contexto / Ámbito** | Reunión de revisión del estado actual del proyecto Planificador Docente con el profesor Masías: revisión del repositorio de GitHub, la documentación y los modelos de ingeniería del software, e identificación de mejoras para continuar el proyecto. |
| **Archivo de Origen** | `Reunion_Masias.mp3` |
| **Estado** | Transcripción estructurada y revisada |

---

## 2. Registro de Participantes

| Identificador | Participante | Rol / Función |
| :------------ | :----------- | :------------ |
| **[PROF]** | **Profesor** | Manuel Masías, profesor de Ingeniería del Software I |
| **[GR]** | **Grupo** | Miembros del equipo de desarrollo |

---

## 3. Transcripción

`[00:00:00]` **Profesor:** El planificador docente para José, ¿en qué se parece a BreñoTask? ¿Sabéis lo que es BreñoTask?

`[00:00:13]` **Grupo:** Fue un planificador que se quiso hacer el curso pasado con los alumnos de Ingeniería del Software. A nosotros nos han dado ese repositorio, pero hemos llegado a la conclusión de que no modela lo que creemos que debería modelar nuestro proyecto.

`[00:00:34]` **Profesor:** ¿Y qué modelaba el otro? Creo recordar que era un gestor de tareas. Además, con BreñoTask me acuerdo de que él decía: «Hay tareas que puedo crear yo y que quiero delegar a un compañero o a mis hijos».

`[00:00:48]` **Grupo:** No, eso no es. Lo nuestro no es simplemente un gestor de tareas: es un planificador docente. En lugar de asignar las tareas a otras personas, lo que quiere es subdividirlas en subtareas para ir organizándose día a día. Básicamente, quiere facilitarse la vida tanto en la parte académica como en la profesional.

`[00:01:11]` **Profesor:** A ver, Alejandra, ilústrame un poco. Si quieres, coge el ratón y nos vas guiando. Vete a la primera página, por favor.

`[00:01:33]` **Grupo:** No es un planificador de tareas como tal, sino un planificador para un docente universitario, pensado para las tareas universitarias y también para la investigación. Pero el alcance de nuestro proyecto se limita a esta universidad. No está pensado para varias universidades, sino para la Universidad Europea del Atlántico.

`[00:01:57]` **Profesor:** Es algo que se ha hecho por fases. Ahí tienes más o menos la idea: llegar al planificador y decir «hoy tengo primero que leer, luego dar clase y después…».

`[00:02:14]` **Grupo:** Va a organizar su propio trabajo. Lo que quiere es que, cuando llegue, inicie el planificador y tenga ahí todas las tareas que tiene que hacer ese día.

`[00:02:31]` **Profesor:** ¿Por qué lo contáis con texto y no con un diagrama de secuencia, por ejemplo? Estas semanas le he estado dando vueltas al diagrama de secuencia. Normalmente se utiliza mucho en ciertas etapas de análisis que todavía no nos competen, pero, para contar cuestiones como un día en la vida del docente, pones un actor y representas que consulta las tareas, las realiza, etcétera. Podría ser más ilustrativo que un texto. ¿Sabéis a qué me refiero?

`[00:03:09]` **Grupo:** La razón por la que no hemos hecho un diagrama de secuencia es que creemos que está más orientado al ámbito de la ingeniería. En cambio, aquí entra el cliente, lo ve con emojis y le resulta mucho más accesible. En el repositorio hay muchos diagramas; la primera página está pensada para que la pueda ver el cliente.

`[00:03:37]` **Profesor:** ¿Se está grabando esto? [Bromea con el grupo.] ¿De qué es esta asignatura, José Luis?

`[00:03:44]` **Grupo:** Ingeniería del Software.

`[00:03:46]` **Profesor:** Que emerja lo que estáis aprendiendo aquí. No dudo del valor de lo otro. Lo que digo es que esto es inevitable, como Thanos: habrá que llegar a representarlo. [Señala el texto de la pantalla.] Esto mismo que está ahí, ¿podemos trasladarlo a un diagrama? Si podemos trasladarlo, entonces no hay ambigüedad en lo que estamos poniendo. Si no podemos, puede que lo que contamos no esté suficientemente claro. Luego habrá que redactar el texto. Yo propongo el camino inverso, o una V, si quieres.

`[00:04:34]` **Profesor:** ¿A qué me refiero con la V? Tú hablas con el cliente y él utiliza un lenguaje coloquial, no formal. Nosotros, como ingenieros, lo convertimos en un diagrama. Al hacerlo, te fuerzas a estructurar todo lo que te ha contado y emergen los agujeros o los problemas que pueda haber. Una vez que tienes el diagrama, lo vuelves a convertir en texto, pero ya no a partir de lo que te ha dicho directamente el cliente, sino de lo que tú has aclarado en el diagrama. ¿Me explico?

`[00:05:20]` **Profesor:** ¿Qué es lo que estáis estudiando ahora con Jorge? Los modelos de lenguaje pueden coger un bloque estructurado y convertirlo en algo asequible al usuario, sin toda la complejidad del diagrama. Si quieres un ejemplo paralelo: silbas una canción, una persona que sabe música la escribe en un pentagrama, tiene claro qué notas y acordes hay y luego la ejecuta. Del silbido a la ejecución parece que no ha habido un trabajo de estructuración musical, pero sí lo ha habido. A eso me refiero. ¿Se ha entendido? Como esta asignatura es Ingeniería del Software, tiene que emerger esa parte. No dudo de que luego haya que preparar algo para el cliente; además, es ingeniero y seguramente le gustará ver cómo habéis representado lo que os ha contado.

`[00:06:16]` **Grupo:** Una de las decisiones que habíamos tomado era no incluir ningún diagrama en el primer README.

`[00:06:22]` **Profesor:** Para esta asignatura, ahí sí que creo que os habéis equivocado. En el primer README no hay que incluir prácticamente nada de texto, salvo los enlaces. Es como cuando defiendas el TFG, si te toca que yo sea tu director. De hecho, he llegado a prohibir PowerPoint porque la gente lo utilizaba para meter mucho texto.

`[00:06:44]` **Grupo:** Ahora, los diagramas...

`[00:06:48]` **Profesor:** No, todo en Figma. Bueno, salvo en un issue… Sigue, por favor.

`[00:07:01]` **Grupo:** Las sesiones: tienes el cronograma...

`[00:07:03]` **Profesor:** Aquí hay una cuestión interesante: evitar repetir información, que a veces es lo que más cuesta. Os voy a enseñar un repositorio privado, porque es interno. Es el repositorio donde tengo la zona de delegados del grado. Todas las interacciones que tengo están aquí.

`[00:07:40]` **Grupo:** Ah, mira, como lo que hacemos en clase.

`[00:07:44]` **Profesor:** Claro. Entonces, esto ya te sobra, porque lo tienes en una Discussion.

`[00:07:51]` **Grupo:** También lo tenemos dentro como documento, como transcript y como...

`[00:07:57]` **Profesor:** Lo tienes tres veces. Os lo voy a explicar con otro ejemplo que, además, voy a utilizar hoy y me sirve como ensayo. Tengo una reunión con nueve personas, incluyéndome a mí, de la Escuela Politécnica. Es la Junta de Centro, donde explico todo lo que se ha hecho en el año. Tiene que haber un orden del día, tengo que contar determinadas cosas, tienen que quedar los comentarios que hagan y todo se tiene que traducir en un acta. ¿Dónde lo tengo? Podría crear varios archivos, pero lo que he hecho es tener una Discussion de la Junta de Centro. Dentro está todo lo que voy a contar y cada uno de los puntos que voy a tratar. Además, los comentarios que hagan irán ahí. Así no tengo que duplicar información. Si luego le pido a mi modelo de lenguaje que revise las juntas, solamente tiene que consultar ese sitio. Esto tiene un nombre: un único punto de verdad, o fuente única de verdad. Entonces no tengo que sincronizarlo.

`[00:09:33]` **Grupo:** Sí, claro, esto es un repositorio.

`[00:09:35]` **Profesor:** Pero incluso dentro del repositorio, en un solo punto.

`[00:09:39]` **Grupo:** Nosotros también lo tenemos centralizado en los documentos. También tenemos un issue abierto, que es lo que enlaza aquí, y esto es nuestro resumen.

`[00:09:55]` **Profesor:** Vale, perfecto. Lo importante es tenerlo todo enlazado. La alternativa que os he presentado es tenerlo en un único sitio, en Discussions, y dividir cada Discussion en los distintos puntos que se debaten.

`[00:10:11]` **Grupo:** El problema que veo de tenerlo en Discussions es que al clonar el repositorio no clonas las Discussions, clonas el repositorio en sí. Y nos sirve mucho tenerlo, porque a lo largo del trabajo se referencia varias veces a las actas y a las Discussions.

`[00:10:33]` **Profesor:** ¿Qué problema tendrías con el clonado? ¿Para qué quieres el clonado?

`[00:10:38]` **Grupo:** Para trabajar en local. Yo trabajo en local clonando el repositorio.

`[00:10:42]` **Profesor:** Pero desde Visual Studio Code se puede acceder a las Discussions. Es más, también puedes crear un issue desde Visual Studio Code directamente mientras trabajas. Creo recordar que se podía utilizar una referencia con una arroba y una descripción. Revisadlo, porque lo hice hace tiempo y ahora trabajo casi todo directamente desde GitHub, que me resulta muy cómodo. No digo que esté mal; está muy bien. Por lo menos, aunque aquí todavía no veo ningún diagrama, el orden me parece razonable.

`[00:11:40]` **Grupo:** Eso no nos sirve a nosotros.

`[00:11:43]` **Profesor:** Yo lo manejo con Projects. Estuvisteis conmigo en Programación I y en Programación II también trabajábamos con Projects. Lo vuestro está bien; simplemente os estoy mostrando alternativas para no salir de la herramienta. Esto es una imagen, ¿no? ¿Con qué la habéis creado?

`[00:12:06]` **Grupo:** Con Gemini.

`[00:12:10]` **Profesor:** Vale. A ver si me acuerdo: ¿cuándo cursasteis Programación? ¿2024-2025 puede ser? ¿Aprobaste? ¿Con cuánto?

`[00:12:29]` **Grupo:** Con un 6, creo.

`[00:12:31]` **Profesor:** [Busca un ejemplo en su repositorio.] Estos ejemplos tengo que tenerlos más a mano. Ah, sí, ya está. Fijaos: lo tengo por año y asociado a cada issue del repositorio. También tiene subtareas. Lo que quería era tener la planificación de mi asignatura. Puedo saber en cada momento cómo está una tarea, si está hecha, si no está hecha o si se ha vuelto a abrir. Si se reabrió es porque alguien reabrió un issue. En vuestro caso, esa gestión la tiene que realizar alguien a mano, marcando si está activa o no. Si lo centras todo en los issues, el propio issue te indica su estado. Simplemente os lo muestro como otra forma de trabajo.

`[00:14:20]` **Profesor:** Vale, detalle. La tabla, ¿la ponéis porque queréis ver la descripción del estado?

`[00:14:31]` **Grupo:** No, la ponemos para que el LLM, cuando lo actualice, actualice bien la imagen.

`[00:14:40]` **Profesor:** ¿Y haría falta ese enlace de la derecha con el nombre del archivo? Quiero decir, podemos ahorrarnos esa columna de enlace y poner el enlace en la actividad directamente, ¿no?

`[00:14:54]` **Grupo:** Sí.

`[00:14:55]` **Profesor:** Entonces ahí te ahorras una columna. Es una tontería, pero menos texto que leer. Sigue, por favor.

`[00:15:04]` **Grupo:** Esto es el apartado About, donde explicamos cómo trabajamos.

`[00:15:12]` **Profesor:** Todo eso que habéis puesto ahí… ¿Qué es lo primero que ves en un artefacto de este tipo, en un plano? ¿Habéis visto un plano alguna vez? Lo hablamos ayer en la charla. En un plano, ¿dónde está el dibujo y dónde está la información de quien lo hizo? Cuando abres el plano de una casa, ¿qué es lo primero que ves?

`[00:15:45]` **Grupo:** El nombre del plano, la versión del plano, supongo.

`[00:15:49]` **Profesor:** Eso incluso es secundario, lo tienes abajo. Te abro un plano, ¿y qué ves lo primero?

`[00:15:54]` **Grupo:** La imagen.

`[00:15:57]` **Profesor:** Vale. Cuando abro el equivalente a un plano en Ingeniería del Software, ¿qué es lo primero que debería haber? Una imagen. ¿Qué imagen? La del modelo del dominio, porque así no tengo que preguntaros ni de qué va el proyecto: veo la imagen y ya me sitúo. Si os digo pelota, jugador, árbitro y estadio, ¿de qué estoy hablando? En un plano, la información de quienes lo han hecho va en un sitio pequeño, abajo. Es importante, pero para la naturaleza del artefacto es secundaria. Además, si quiero saber quién ha trabajado, puedo ir a los commits. Insisto: que emerja la ingeniería.

`[00:17:00]` **Profesor:** Entonces, lo primero... Permíteme un segundo. [abre el repositorio pyCelda] ¿Qué es lo primero que ves?

`[00:17:25]` **Grupo:** Las imágenes.

`[00:17:28]` **Profesor:** Lo primero que ves son las imágenes. El título, si quieres, pero poco más. El repositorio público de pyCelda es diferente porque está dedicado a mis alumnos de Ingeniería. Fijaos en cómo está organizado mi repositorio profesional.

`[00:18:02]` **Profesor:** Todo esto está bien, pero fijaos en que llevamos casi veinte minutos y todavía no hemos hablado de la parte central del proyecto, que será la que os preocupa. Hasta ahora hemos visto una presentación que podría entender cualquier persona.

`[00:18:28]` **Grupo:** Claro. Lo nuestro.

`[00:18:30]` **Profesor:** Efectivamente. No hace falta que justifiques todo a la defensiva. Como punto de partida, lo que he visto está bien.

`[00:18:43]` **Grupo:** Vale, vamos al modelo del dominio.

`[00:18:46]` **Profesor:** No, eso se navega a través de los enlaces. [Observa el modelo del dominio.] Esta tarea parece una muela, ¿no? ¿Subtarea y precedencia?

`[00:19:06]` **Grupo:** Precedente o precedencia. Es decir, una tarea precede a otra.

`[00:19:14]` **Profesor:** No te pregunto qué significa, sino si es «precedente» o «precedencia». Tampoco sé por qué en la otra relación pone «sub».

`[00:19:26]` **Grupo:** Subtarea. No, porque una subtarea no puede ser...

`[00:19:30]` **Profesor:** Me refiero a los textos de las relaciones: poned los nombres completos.

`[00:19:34]` **Grupo:** Sí, podemos ponerlos completos.

`[00:19:36]` **Profesor:** El «conlleva» es de la línea que va de asignatura a tarea, ¿no? Vale, parece que estuviera en la base del cuadrado este. Ah, porque esa «Docencia» es un paquete.

`[00:20:00]` **Profesor:** Vete al código PlantUML. Ahí pone package, sí. Tiene configurado el estilo para representarlo como un rectángulo. Cada vez leo más los diagramas directamente en el código que en la imagen. Aquí pone «Perfil y Tiempo» con el alias P_Perfil. ¿Por qué no Perfil, o directamente Perfil y Tiempo? En la línea 12.

`[00:20:41]` **Grupo:** Sí, sí.

`[00:20:45]` **Profesor:** Baja un poco más. Día, con el alias Dia. Calendario Académico, con el alias CalendarioAcad. Os hago una sugerencia: todo eso consume tokens. Renombremos cuando realmente haga falta, pero, si desde el principio podemos utilizar un nombre claro, hagámoslo. Además, vosotros tenéis la ventaja de que vuestro cliente, José Breñosa, es ingeniero. Uno tiene que adecuarse al perfil del cliente. A Jorge le hablas del modelo del dominio y lo entiende perfectamente. Si hacéis un proyecto para el gimnasio de la esquina, cuyo responsable es un egresado de CAFYD al que esto le suena a chino, entonces probablemente os compraría lo del texto. Pero en este caso, cuantos menos alias pongáis, mejor. Os vale con CalendarioAcademico, o el nombre completo. Así consumís menos tokens cuando trabajáis con un modelo de lenguaje y vosotros mismos podéis leerlo directamente. También podéis quitar comentarios innecesarios. ¿Cuál estáis usando, Juan Carlos?

`[00:22:23]` **Grupo:** Yo estoy usando Codex.

`[00:22:25]` **Profesor:** Vale, Codex. Claude, con lo que me gusta, también introduce muchos comentarios, y hay que indicarle en el Markdown de instrucciones que no genere comentarios innecesarios, porque consumen tokens. Además, si pones un package, ya te está dando el contexto: es docencia. ¿Y por qué P_Tarea? ¿Por el package Tarea? ¿Os acordáis de cómo se llama eso de ponerle a una variable el tipo de elemento que es, como alumnoEmilio, alumnoDaniel o alumnaAlejandra? [Se refiere a la notación húngara.]

`[00:23:21]` **Grupo:** Yo creo que sobra ahí. Tarea es tarea. De hecho, el paquete Tarea ya te lo dice.

`[00:23:27]` **Grupo:** ¿El paquete Tarea se confundiría con la clase Tarea si se mantiene el mismo nombre?

`[00:23:35]` **Profesor:** Ahí te cuestionas el nombre. Claro que se confundiría. ¿Es realmente un package que se debería llamar Tarea? Vuelve al diagrama, por favor. ¿O son actividades relacionadas con las tareas? Actividades, por ejemplo. Fíjate, José Luis: cuando vas acotando bien estas cuestiones en el modelo del dominio, que es un diagrama pequeño, ya estás aclarando cosas que podrían generar problemas más adelante. Cuando te diga «la tarea», ¿a qué me estaré refiriendo, al paquete o a la clase?

`[00:24:13]` **Grupo:** Estamos hablando de lo relacionado con la tarea.

`[00:24:17]` **Profesor:** Entonces te diré «lo relacionado con las tareas», o el nombre que hayamos puesto: actividades, por ejemplo. Actividades: tarea y recurso. Ya tengo un nombre que desambigua por completo. De hecho, lo estáis haciendo ya. Vuelve al código, por favor. En la línea 39 estáis diferenciando P_Tarea de Tarea. Imaginad que pudiéramos hablar siempre en ese mismo lenguaje. Dentro de dos o tres semanas, si me refiero al paquete, sabréis a qué me refiero; y cuando diga Tarea, sabréis que es la clase. Esa desambiguación no siempre emerge en lenguaje coloquial, pero sí cuando te fuerzas a representarlo en un diagrama o en una estructura que evoluciona hacia un diagrama. Es lo que comentábamos al principio.

`[00:25:19]` **Grupo:** Sí, lo estamos desambiguando.

`[00:25:21]` **Profesor:** Vamos al diagrama. Asignatura se divide en Sesión. Vale. Pulsa en este enlace: modelo del dominio, diagrama de clases. El formal es el que tiene atributos y más información, ¿verdad? Vamos al formal. [Revisa el diagrama.] Docente, Calendario… El nombre completo, aunque quede grande. Aquí tiene que primar la claridad por encima de…

`[00:26:07]` **Grupo:** De los coloquialismos.

`[00:26:09]` **Profesor:** Por encima de los coloquialismos, efectivamente, y también de las abreviaturas. No escatimemos en los nombres. Como os decía en Programación I: si una variable se tiene que llamar asignaturasMatriculadasDelAlumno, no pasa nada, porque tiene que quedar claro qué representa. Hemos tenido la suerte de que se entiende que «Acad» es académico, pero podría resultar ambiguo. Agenda, Docente, Día, Jornada, Asignatura, Sesión, Tarea, Recurso. Vale.

`[00:26:45]` **Profesor:** Ya tenemos la distribución. Habría que agregar el sentido de lectura de las relaciones, porque ahora mismo lo está imponiendo nuestra manera habitual de leer las cosas. Para nosotros, lo de arriba suele tener más peso y, de izquierda a derecha, tendemos a interpretar que lo de la izquierda realiza la acción. Si pones «Calendario sigue Docente», parecería que el calendario sigue al docente, y no creo que quieras decir eso. Como el gráfico está razonablemente bien distribuido, yo pondría, no una flecha en la línea, sino un indicador de sentido después de «sigue», un signo de mayor que. Mira esta notación.

`[00:27:43]` **Grupo:** La dirección.

`[00:27:45]` **Profesor:** No es la dirección, es el sentido de lectura. Tú quieres decir que el docente sigue un calendario, ¿verdad? Podrías cambiar la posición de las clases, pero como el gráfico está bien distribuido, podemos indicar visualmente el sentido con PlantUML. Vamos a verlo en una herramienta de PlantUML.

`[00:28:47]` **Profesor:** Si queremos indicar que el docente consulta la agenda, añadimos aquí el indicador de sentido. Lo mismo si queremos decir que el docente sigue un calendario. ¿Se ve? Así sabes que es el docente quien consulta la agenda o sigue el calendario, y no al revés.

`[00:29:18]` **Grupo:** ¿Qué diferencia hay entre poner la flecha aquí o ponerla arriba?

`[00:29:24]` **Profesor:** La diferencia es que una flecha en la asociación de un diagrama de clases tiene implicaciones adicionales, que veremos en Ingeniería del Software II. A efectos de lo que vemos ahora podría parecer equivalente, pero no lo es exactamente. Por eso os planteo esta alternativa. Intentemos evitar, por ahora, las flechas de navegabilidad.

`[00:29:44]` **Grupo:** Entonces estas también las cambiamos.

`[00:29:46]` **Profesor:** Claro. Poned el indicador de sentido correspondiente, de forma que refleje correctamente el significado de cada relación.

`[00:30:00]` **Profesor:** Si la has puesto aquí, la siguiente pregunta sería: ¿por qué no la has puesto en el resto?

`[00:30:05]` **Grupo:** La jornada sí dependería del día, porque una jornada solo puede ocurrir en un día.

`[00:30:10]` **Profesor:** La semántica la conocéis vosotros. Lo que digo es que, si habéis puesto una flecha en una relación, deberíais cuestionaros por qué no la habéis puesto en las demás. Para lo que estamos haciendo aquí, indiquemos el sentido de lectura como parte del texto de la relación. Ya lo veremos con mayor detalle en Ingeniería del Software II.

`[00:30:36]` **Grupo:** En este momento tomo una foto.

`[00:30:41]` **Profesor:** Vale, perfecto. El modelo del dominio está. Vamos a los estados de sesión y de tarea. Esto es un clásico: una sesión está programada, en curso, impartida o finalizada.

`[00:31:22]` **Grupo:** Una pregunta, sí, por favor. Nosotros pensamos que cada transición de estado es un caso de uso.

`[00:31:34]` **Profesor:** En el modelo del dominio probablemente sea pronto para verlo, pero va a derivar en eso. Creo que lo hablamos en el parcial: hay dos escenarios. Uno es aquel en el que tienes absolutamente claro cómo van a ocurrir las cosas. Esto se parece en parte a una lista de tareas, y puedes anticipar que habrá casos de uso que provoquen determinadas transiciones. El otro escenario es aquel en el que todavía estás aprendiendo. En ese caso sería más cauteloso y lo describiría, aunque pueda parecer reiterativo. Ahora que estamos aprendiendo, mejor ser reiterativos.

`[00:32:18]` **Profesor:** Cancelar sesión… Procuraría utilizar un lenguaje lo más formal posible al describir las acciones que provocan las transiciones entre estados. También buscaría los casos límite. ¿Cuál es un caso límite evidente en este diagrama? Quizá casi nunca se dé, pero ¿si una sesión empieza no se puede cancelar? Hay que identificar si puede existir una transición entre En curso y Cancelada.

`[00:33:08]` **Grupo:** Esto no viene de lo que dijo José, sino que es el planteamiento que hemos hecho nosotros. Cuando inicias una sesión, no la das por cancelada, sino por finalizada. Puede terminar antes de tiempo, pero la daríamos por impartida. Así lo habíamos pensado.

`[00:33:35]` **Profesor:** ¿Una sesión de clase te refieres?

`[00:33:37]` **Grupo:** Sí, una sesión de clase. Por eso no hemos ido de en curso a cancelada.

`[00:33:41]` **Profesor:** Y ahí es donde empezáis a debatir con el cliente. ¿Y si hay un simulacro de incendio a mitad de clase? ¿Y si se trata de un examen? ¿Me explico? Para que quede constancia de que la sesión empezó, pero se tuvo que interrumpir y no pudo darse por impartida o terminada. Es un caso límite. Lo debatís con el cliente y a lo mejor os dice que no le hace falta, pero vosotros lo habéis identificado. No lo asumáis: la decisión corresponde al cliente.

`[00:34:33]` **Profesor:** No sé si os lo mencioné en Programación I o II: yo lo llamaba la aproximación de Garriott, el creador de Ultima, los juegos de rol que me gustan mucho. Diseñaba un mundo abierto donde se podía hacer de todo: había día y noche, personas que tenían una casa, que se iban a trabajar, a comer, volvían a trabajar y regresaban a casa. Cuando tenía todo montado, construía encima la aventura. Era más sencillo, porque consistía en restringir lo que ya había permitido. Aquí es lo mismo: contemplas todas las opciones y luego será el cliente quien te diga que, si ya está en curso, no se puede cancelar.

`[00:35:27]` **Grupo:** Ah, vale. Ayer se lo enseñamos y no puso ninguna pega, pero tampoco le pusimos el escenario de...

`[00:35:33]` **Profesor:** Claro, Alejandra. Buena parte de nuestra labor es hacer entender al cliente que no todos los casos son el happy path. El cliente normalmente piensa en los casos favorables y en los problemas que le han ocurrido. Nosotros, al ver el modelo, somos capaces de detectar qué otros casos faltan. Y vuelvo a lo del inicio: eso en texto plano no siempre lo ves; en un diagrama sí.

`[00:36:08]` **Profesor:** Vete al PlantUML, por favor. Esto se ha conseguido bien. Entre las líneas 9 y 15 puedes preguntarte qué transiciones faltan entre los estados. Por otro lado, las líneas de comentarios que veo al principio me parecen innecesarias: hacen que Claude, Gemini o Codex consuman tokens manteniendo un contexto que ya está expresado en el código. Recomendaría reducirlas al mínimo. Volvamos atrás.

`[00:37:05]` **Profesor:** Vale, perfecto. El de las tareas ya está. También podéis recoger esto en Discussions. Fijaos en el peligro de mantener varias fuentes de verdad. Este curso me encontré con dos o tres fuentes distintas. El problema no es solamente que sean coherentes y estén actualizadas, sino el esfuerzo que supone mantenerlas al día. Insisto, no estoy diciendo que lo vuestro esté mal.

`[00:38:14]` **Grupo:** No.

`[00:38:15]` **Profesor:** Para que nos digan que las cosas están bien ya están nuestras abuelas. Aquí tenemos que ir hacia la ingeniería. Estamos construyendo esta forma de trabajar sobre la marcha. Lo que he descubierto es que resulta práctico mantener una sola fuente. Podría ser un archivo Markdown, pero a mí me resulta mejor una Discussion porque registra las fechas y permite añadir comentarios. [Muestra un ejemplo en el repositorio privado de pyCelda.] Aquí tengo una propuesta, una reflexión, una prueba, la fecha y quién realizó los ajustes. También quedan las opiniones y mis respuestas. Me resulta más práctico que tenerlo repartido en varios textos. Es lo que os recomiendo, aunque podéis mantener vuestra organización si lo preferís.

`[00:39:29]` **Grupo:** También tenemos issues.

`[00:39:30]` **Profesor:** Sí. Estas son imágenes. Bien. El modelo del dominio ya lo tenéis: con este diagrama de clases y los dos diagramas de estados, el de sesiones y el de tareas, tenéis descrito el dominio, ¿no?

`[00:39:48]` **Grupo:** Cada uno de los diagramas representa una iteración, y las iteraciones están también recogidas en las pizarras, que puedes consultar. Las imágenes son SVG.

`[00:40:00]` **Grupo:** Son las cosas que hemos ido modelando, porque es nuestra manera de trabajar y poder editarlas.

`[00:40:30]` **Profesor:** Y empezáis a escribir como escribe un músico. Me da envidia ver cómo Ricardo escribe sus notas, porque a veces se me ocurren ideas musicales que no puedo plasmar y se me olvidan. Un músico las escribe y luego las tiene. Igual nosotros: si podemos escribir directamente en PlantUML, estupendo. Vamos a ver los actores y casos de uso.

`[00:41:06]` **Profesor:** Alejandra, encárgate de que en la presentación predominen los diagramas, no el texto. Vale: No registrado, registrar… Ah, registrar docente. Iniciar sesión, cerrar sesión, abrir inicio. Baja un poco, por favor. ¿Esos son todos los casos?

`[00:41:31]` **Grupo:** No, aquí todavía tenemos cosas que revisar.

`[00:41:33]` **Profesor:** Vale, bloque Tiempo. Al leer «bloque Tiempo» he pensado en el actor Tiempo. Se refiere a los paquetes, ¿no? Solo que Perfil y Tiempo, en vez de estar juntos, están separados. Definir calendario académico, actualizar calendario académico…

`[00:41:51]` **Grupo:** Aquí solo tenemos algunas dudas.

`[00:41:53]` **Profesor:** Consultar agendas, agenda… Fijaos en que, cuando ya tienes cierta estructura, avanzas mucho más rápido. Una vez que lo estructuras, ves «agenda» y sabes que probablemente tendrá los cuatro casos de uso, con sus posibles variaciones.

`[00:42:12]` **Grupo:** La duda que tenemos: definir día. Porque, en base a lo que nos dijiste tú, de cada entidad salían cuatro casos de uso...

`[00:42:24]` **Profesor:** Lo que dije exactamente es que, cuando tienes bien hecho el modelo del dominio, te ayuda a identificar los casos de uso. Puedes establecer una heurística: aproximadamente cuatro por cada entidad, correspondientes a alta, baja, modificación y consulta. ¿Por qué aproximadamente? Porque en algunos casos no hay una eliminación real, sino una edición que modifica su visibilidad, una actualización disfrazada de eliminación. O porque la consulta puede ser mínima o detallada: puede haber varias formas de consultar. Eso es lo que dije.

`[00:43:20]` **Grupo:** Pero eliminar siempre existe...

`[00:43:23]` **Grupo:** Porque, por ejemplo, eliminar día: ¿cómo eliminas un día? Y definir un día, claro.

`[00:43:28]` **Profesor:** No siempre existe una eliminación, porque puede ser una actualización o porque el cliente te diga que no quiere eliminar nada.

`[00:43:37]` **Grupo:** Claro, aquí no eliminas el día, eliminas la modificación que tienes del día.

`[00:43:41]` **Profesor:** Pero el día, ¿qué es?

`[00:43:43]` **Grupo:** No eliminas el día como tal. El día es la entidad que tenemos representada.

`[00:43:54]` **Profesor:** Vale, pero cuando dices día, ¿te refieres a un día de la semana, a un día del año? ¿Qué es el día en concreto?

`[00:44:01]` **Grupo:** Es un día: 24 de marzo, 24 de julio de 2026.

`[00:44:07]` **Profesor:** Vale, una fecha en concreto. Entonces aquí es donde te cuestionas: ¿es una entidad o es un atributo?

`[00:44:18]` **Grupo:** Es una entidad por el simple hecho de que el día puede tener varias tareas.

`[00:44:22]` **Profesor:** ¿Y no será que varias tareas comparten día?

`[00:44:25]` **Grupo:** No lo habíamos planteado así.

`[00:44:31]` **Profesor:** Para eso está el modelo. Quizá hemos representado como entidad algo que no necesita serlo. ¿Cómo gestionarías los días? Si el día fuera una entidad, tendría que tener sentido como elemento de algo superior. Piensa en los días de un contrato: empiezas una fecha, terminas otra, y cada día puede tener determinadas características. Igual hemos elevado Día a entidad, pero resulta que es simplemente un atributo de la agenda, la jornada o el calendario. Los atributos no se gestionan mediante operaciones CRUD independientes. En el caso de las fechas, ya existen: por ejemplo, el 16 de diciembre de 2026, no las creas, tomas una fecha del sistema y la utilizas cuando registras algo. Después puedes pedir todas las tareas correspondientes a ese día, es decir, filtrar por fecha.

`[00:45:58]` **Grupo:** Y eso sería un caso de uso, el que dijimos: consultar día.

`[00:46:06]` **Profesor:** No necesariamente consultar día: podría ser filtrar o buscar por día. Cuando tienes un caso de uso de consulta puedes agregar una variación o un caso de uso de filtrado. El actor solicita ver las tareas de una fecha y el sistema se las muestra. ¿En qué estado está? Sigue consultando las tareas, pero filtradas. Cuando lleguemos al diagrama de contexto lo veremos. Podríamos tener «ver tareas» con un caso de uso para filtrar por día, o una variación de esa propia consulta. Es una propuesta, luego veremos cómo encaja.

`[00:47:16]` **Grupo:** Otra de las razones por las que teníamos día es porque el día puede ser festivo, no lectivo y lectivo.

`[00:47:26]` **Profesor:** Pero eso es un calendario.

`[00:47:30]` **Grupo:** Es un calendario, correcto.

`[00:47:32]` **Profesor:** La festividad no es una propiedad intrínseca del día, sino de algo que está por encima de él. Un día puede ser festivo a efectos académicos y no serlo a efectos laborales. Incluso el 25 de diciembre es festivo porque un calendario así lo establece. Para vuestro ámbito, lo que da esa naturaleza a los días sería el calendario. Habría que revisarlo más a fondo. Si guardas que un día es festivo, ¿cómo gobiernas o configuras esa información?

`[00:48:32]` **Grupo:** Lo configura un administrador. Hemos llegado a la conclusión de que es lo mismo para toda la universidad.

`[00:48:38]` **Profesor:** ¿Y dónde lo tienes? ¿El día dónde?

`[00:48:40]` **Grupo:** Sería el calendario académico, ¿no?

`[00:48:44]` **Profesor:** Ah, el calendario académico, vale.

`[00:48:46]` **Grupo:** El docente sigue el calendario académico, que lo puede consultar, y después el administrador puede definir el calendario académico. Y dentro del calendario académico se indican los días que son festivos o no festivos. Pero al acceder a un día puedes editarlo, para que, si quiere, el administrador edite el día y ponga que es festivo.

`[00:49:06]` **Profesor:** ¿El administrador? Vale. Ahora que me lo estáis explicando, lo veo bien.

`[00:49:14]` **Grupo:** Pero claro, lo que configura es el calendario académico, que incluye esos días, y dice «este día festivo, este día festivo». Y después puede configurar únicamente el día. Por eso nos sirve que exista definir día, porque creemos que viene dado por el calendario académico.

`[00:49:30]` **Profesor:** Eso es lo que os decía: no gobiernas el día, sino lo que está por encima. La fecha existe, por ejemplo el 20 de mayo de 2026. Lo que le da su naturaleza es el calendario: este día es festivo, este otro es de exámenes, etcétera.

`[00:50:00]` **Profesor:** Y ahora que lo mencionáis, además del calendario académico, probablemente podría existir un calendario personal. Las vacaciones no tienen por qué coincidir entre diferentes personas. Breñosa puede ser muy organizado y querer indicar que en ciertas fechas está de vacaciones y, por lo tanto, no puede planificarse tareas.

`[00:50:33]` **Grupo:** Pero eso no entraría también en jornada, porque la jornada es lo que trabaja uno, ¿no?

`[00:50:42]` **Profesor:** Tú no tienes jornada aquí.

`[00:50:44]` **Grupo:** Tenemos jornada justo debajo.

`[00:50:46]` **Profesor:** Ya, pero la jornada, ¿qué es en concreto? ¿Cuál es la definición de jornada?

`[00:50:53]` **Grupo:** La razón por la que pusimos jornada es que es un horario que tiene que cumplir el docente, que es de 8:00 a 16:00.

`[00:51:05]` **Profesor:** Esto que estamos hablando hace emerger la necesidad de explicar bien, posiblemente con un diagrama, la relación entre calendario, agenda y jornada. Probablemente la agenda sea lo último. Primero defines un calendario académico, que en buena parte viene impuesto. Luego defines la jornada, cuyo significado habría que afinar porque suele ser diario. A lo mejor también hace falta un calendario personal, aunque el nombre debéis buscarlo vosotros, para indicar cuándo se va a coger vacaciones el docente, por ejemplo. Todo esto se traduce finalmente en su día a día y en la jornada, que reúne las actividades y tareas previstas.

`[00:52:00]` **Profesor:** Fijaos: aquí todo queda escondido detrás de Día, por lo que no queda claro cómo se relacionan los demás elementos.

`[00:52:12]` **Grupo:** Porque realmente la tarea no se relaciona con una jornada. Lo que se podría relacionar con tarea sería agenda y asignatura.

`[00:52:21]` **Profesor:** ¿Agenda y asignatura con tarea?

`[00:52:27]` **Grupo:** La tarea se relaciona con una asignatura. Es decir, en la asignatura puede haber tareas relacionadas con ella y en la agenda también aparecen las tareas.

`[00:52:42]` **Profesor:** Ahí, fijaos bien. Es que si lo dices así, «dentro de la asignatura puedes tener tareas», estás haciendo un gestor de asignaturas.

`[00:52:52]` **Grupo:** No, las tareas se corresponden con una asignatura.

`[00:52:57]` **Profesor:** Porque tú, ¿qué estás haciendo, Emilio? ¿De qué es este proyecto?

`[00:53:04]` **Grupo:** Un planificador docente.

`[00:53:06]` **Profesor:** Un planificador que gestiona tareas, no un gestor de asignaturas. La tarea se corresponde con una asignatura, o con otros elementos según su naturaleza.

`[00:53:21]` **Grupo:** O sea, que sería una relación de tarea a asignatura.

`[00:53:24]` **Profesor:** Claro. Volvamos al inicio: esto es un planificador docente. ¿Cuál es su núcleo, la asignatura o la tarea? Si tenéis que pensar en una entidad que describa el centro del proyecto, planteadlo así y, a partir de la tarea, organizad todo lo demás. Volvamos al caso de uso del que hablábamos.

`[00:54:06]` **Profesor:** Eliminar agenda, consultar día, baja, actualizar jornada, definir día...

`[00:54:12]` **Grupo:** Eso era la duda que estábamos teniendo.

`[00:54:15]` **Profesor:** Definir día, tal como veo este proyecto, sería más bien un caso de abuso: estás seleccionando una fecha dentro de algo que haces. Podría convertirse en consultar por día.

`[00:54:28]` **Grupo:** Pero si lo hace Tiempo también... Nosotros dijimos que el Tiempo creaba el día.

`[00:54:32]` **Profesor:** El día ya existe. De hecho, tienes el calendario, que te viene ya preprogramado.

`[00:54:38]` **Grupo:** Sí, entonces eliminaríamos el caso de uso definir día. Otra cosa: iniciar jornada lo hemos puesto para que se inicie automáticamente.

`[00:54:50]` **Profesor:** Cuando dices iniciar jornada, ¿a qué te refieres?

`[00:54:53]` **Grupo:** A cuando empiezas a trabajar. A las 8 de la mañana, si tienes que empezar el día, automáticamente se inicia a las ocho de la mañana.

`[00:55:00]` **Profesor:** Vale. ¿Y qué implica? ¿Es responsabilidad del sistema medir eso?

`[00:55:09]` **Grupo:** Sí, yo creo que sí es responsabilidad del sistema.

`[00:55:14]` **Profesor:** ¿Y cómo sabe que el usuario realmente ha iniciado, y que no llega 10 minutos tarde o que hoy llega más temprano?

`[00:55:22]` **Grupo:** No entramos en si cumple el horario o no. El sistema tiene en cuenta la jornada prevista y asume que va a cumplirla. Lo utilizamos simplemente para avisarle de las tareas que tiene que realizar a lo largo de esa jornada.

`[00:55:39]` **Profesor:** ¿Para que sea un recordatorio?

`[00:55:42]` **Grupo:** Sí.

`[00:55:44]` **Profesor:** Entonces no sería iniciar jornada, sino enviar un recordatorio o una notificación. Tal como está planteado el caso de uso iniciar jornada, lo cuestionaría.

`[00:56:05]` **Grupo:** Enviar recordatorio, claro. Es que sería creado por el docente.

`[00:56:13]` **Profesor:** La consulta de lo previsto puede resolverse mediante un filtro. Os pongo un ejemplo: ¿cuándo vino este compañero a la universidad la semana pasada? Yo, como profesor, no sé la hora a la que llegó; solamente puedo comprobar los datos que tengo registrados. ¿Qué clase tuviste la semana pasada?

`[00:56:37]` **Grupo:** El lunes. El lunes de la semana pasada.

`[00:56:41]` **Profesor:** ¿A qué hora, de Sistemas?

`[00:56:43]` **Grupo:** A las ocho.

`[00:56:45]` **Profesor:** Vale. Lo que puedo dar fe es de aquello que tengo registrado: por ejemplo, su asistencia a clase de ocho a diez. No puedo saber si llegó antes o después, ni si estuvo en la universidad durante el resto del día. Los datos del sistema solo me permiten ofrecer información fiable de lo que he registrado. Por eso no pondría iniciar jornada. Podría consultar cuántas tareas tenía previstas para ese día y cuántas completó, si lo tenemos registrado. Solo tendría sentido iniciar realmente la jornada si esto se convirtiera en un sistema de fichaje y se obligara al docente a registrar su entrada. [Menciona un ejemplo que no se entiende con claridad.]

`[00:57:54]` **Grupo:** Tarjetita, exacto.

`[00:57:56]` **Profesor:** Y al terminar, registrar la salida. Pero me parece excesivo para esto; debatidlo con el cliente. Si prometes esa funcionalidad, tienes que garantizar que sea fiable. Es como el ejemplo de la regla de asistencia de la universidad que mencionaba: si se aplica un límite del 30 % de faltas, pero se pasa lista de forma aleatoria, podrías perjudicar a alguien injustamente basándote en un registro incompleto. Si estableces una regla de fichaje, tienes que garantizar que se cumple bien. Dicho esto, yo no la pondría.

`[00:58:48]` **Profesor:** Lo de docencia. Vale, ya hemos hablado de eso. Tiempo: finalizar sesión.

`[00:58:56]` **Grupo:** Que sería la sesión de clase.

`[00:59:00]` **Profesor:** Ponedle «sesión de clase», porque se confunde con iniciar sesión en el sistema. Los nombres son delicados. Habitualmente, sesión se refiere a la que garantiza que estás dentro del sistema. Si es otro tipo de sesión, especificadlo: sesión de clase, sesión de tutoría, etcétera.

`[00:59:34]` **Profesor:** El docente crea asignaturas. ¿Se pueden crear asignaturas?

`[00:59:40]` **Grupo:** En su planificador personal. Las asignaturas se las comunica Secretaría o el departamento correspondiente.

`[00:59:48]` **Profesor:** Vale. Hay que indicarlo bien: Secretaría no se las imparte, sino que se las indica o se las comunica.

`[01:00:00]` **Grupo:** ¿Y secretaría?

`[01:00:01]` **Profesor:** Impartir es otra cosa: impartir es dar la clase. Vale: acceder, editar, borrar. Cancelar sesión de clase, modificar sesión de clase, crear sesión de clase. Hay que explicitarlo para evitar confusiones. Sigamos: alertar tarea.

`[01:00:25]` **Grupo:** Pregunta: lo de iniciar sesión y terminar sesión, ¿lo mantenemos, al igual que la jornada? Porque yo creo que en sesiones sí que hay que...

`[01:00:33]` **Profesor:** [Atiende una llamada breve.] Estoy en una tutoría, ¿te llamo luego? [Retoma la conversación.] Dime, pregunta.

`[01:00:41]` **Grupo:** La pregunta es sobre comenzar y finalizar la sesión de clase.

`[01:00:51]` **Profesor:** Por eso es importante el nombre. Hay un lío con «sesión». Una sesión del sistema se refiere a login y logout. Una sesión de clase empieza al impartir la clase y termina cuando finaliza. Y lo otro era…

`[01:01:12]` **Grupo:** Jornada.

`[01:01:14]` **Profesor:** Efectivamente.

`[01:01:15]` **Grupo:** Mi pregunta es si mantenemos comenzar y finalizar sesión de clase. A diferencia de lo que decías antes de la jornada, aquí sí veo necesario que exista esa acción, porque el docente podría indicar explícitamente que está empezando a impartir clase. En principio las clases tienen un horario establecido.

`[01:01:41]` **Profesor:** Pero lo tendría que hacer el docente, no el actor Tiempo, porque lo que veo aquí es que Tiempo inicia la sesión de clase. El sistema no puede garantizar que la clase haya empezado; solo puede saber que el docente tenía una clase prevista. Si alguien tiene que registrar el comienzo de la clase, será quien la imparta. Es como cuando un alumno responde «presente» al pasar lista: no puedes conocer su asistencia sin algún registro que la confirme. ¿Me sigues?

`[01:02:32]` **Grupo:** Sí. La razón por la que lo hemos creado es porque en el diagrama de estados tenemos el estado En curso de la sesión.

`[01:02:49]` **Profesor:** ¿Diagrama de estados? ¿Me estás hablando del diagrama de contexto?

`[01:02:52]` **Grupo:** No, del diagrama de estados de la sesión.

`[01:02:54]` **Profesor:** Si representas un estado, te fuerzas a tener conciencia de él, y esa conciencia puede ser implícita o explícita. Implícita sería asumir que, si estás dentro del horario, el docente está impartiendo clase. Eso puede valer para determinados sistemas, pero no garantiza lo que está ocurriendo. La alternativa explícita sería que, al empezar la clase, el docente pulse un botón para registrar su inicio y que, al terminarla, pulse otro para registrar su finalización. Elevadlo al cliente. A mí me parece que podría ser excesivo. Si es un sistema sencillo de empezar y terminar una clase, puede funcionar. Lo otro sería asumir las atribuciones de un sistema de fichaje. Valorad dónde está el límite. Precisamente para esto sirve el modelado: no programéis sin saber qué vais a hacer. Para un planificador común, probablemente baste con la opción implícita.

`[01:04:14]` **Grupo:** Claro.

`[01:04:16]` **Profesor:** También hay alternativas intermedias. Una cosa es obligar a registrar cada inicio y cada finalización y otra es quitarlo del todo. Al final del día podría aparecer una hoja con lo que tenías previsto y el docente marcar qué hizo y qué no hizo. Es un punto intermedio entre asumir que todo se hizo y registrar explícitamente cada actividad de forma individual. Por ejemplo: «¿Hoy cumpliste con lo que estaba previsto?».

`[01:04:56]` **Grupo:** ¿Cuál sería la finalización? En ese caso, que sea finalizar día.

`[01:05:00]` **Profesor:** Informe del día, reporte del día, o el nombre que consideréis más adecuado.

`[01:05:07]` **Grupo:** ¿O de jornada? Porque si vamos a usar jornada...

`[01:05:10]` **Profesor:** Eso sí. Estoy pensando en un modelo del dominio que acabo de ver, así que alguna palabra se me puede escapar. Refinad los nombres vosotros. Vale, abrir tareas… Sigamos. Aquí también habría que cuestionarse qué significa borrar, porque muchas veces es actualizar disfrazado de borrar. Vamos al diagrama de contexto.

`[01:05:33]` **Profesor:** Vale, el contexto: Agendas abiertas, Agenda abierta, Día… Aquí queda muy claro que no puedes abrir un día sin haber abierto una agenda. Estáis mostrando todo el flujo. Eso está bien. Abrid la imagen en una pestaña nueva.

`[01:05:56]` **Profesor:** Ah, y en los diagramas de casos de uso, la asociación entre el actor y el caso de uso es una línea sin flecha. Me parece que vosotros la teníais con flecha, ¿no?

`[01:06:11]` **Grupo:** Sí. ¿No tienen flecha los casos de uso?

`[01:06:14]` **Profesor:** La asociación entre actor y caso de uso no tiene flecha. En cambio, relaciones como la generalización tienen otra notación. No es lo mismo que las flechas de las que hablábamos en el diagrama de contexto. Vale: Agenda abierta, Día abierto. Agenda abierta equivale a tener los días disponibles, ¿no? Preferís ese nombre por el carácter de la agenda. Se entiende.

`[01:06:37]` **Grupo:** Sí.

`[01:06:38]` **Profesor:** Vale, perfecto. Día abierto y las sesiones disponibles. En pyCelda me pasó algo similar: tenía un elemento padre que mostraba los hijos, y luego un estado adicional en el que volvía a mostrarlos. En vez de duplicar Día abierto y Sesiones abiertas, si ambos representan lo mismo, puede bastar uno. Tened cuidado con los casos de uso que derivan de ahí y mantened el vocabulario unificado. ¿Qué diferencia hay entre estas dos opciones?

`[01:07:13]` **Grupo:** La diferencia es que sesiones solo muestra sesiones, las clases, y día muestra todo el día, con tareas y sesiones.

`[01:07:24]` **Profesor:** Vale. Por lo tanto, tendrás otro que muestre tareas, ¿no?

`[01:07:28]` **Grupo:** Sí, aquí: tareas.

`[01:07:32]` **Profesor:** Entonces el día muestra las sesiones y las tareas que transcurren en ese día. Cuando lleguemos al diseño veremos cómo componer esas vistas y reutilizar lo que ya está resuelto. Si resuelves las sesiones y las tareas por separado, puedes componer una vista del día con ambas. O al revés, puedes partir de una vista del día bien hecha y separar sus componentes. Las sesiones serían la vista sin tareas y las tareas serían la vista sin sesiones.

`[01:08:19]` **Grupo:** No, con las tareas de todos los días.

`[01:08:21]` **Profesor:** De todos los días. Me equivoco. Vale. ¿Y recursos? ¿Qué era? ¿Lo tenemos en el modelo del dominio?

`[01:08:33]` **Grupo:** Sí, está aquí.

`[01:08:36]` **Profesor:** Vale. ¿El recurso es un link o puede ser una clase?

`[01:08:42]` **Grupo:** Es como lo dijo Breñosa: quería que cada tarea pudiese tener un recurso, o varios recursos.

`[01:08:49]` **Profesor:** Bien. Lo potente de esto, y me gustaría que vierais esa potencia, es que os aclara por completo todo. Ya no tenéis una maraña de elementos: los tenéis organizados, mejor o peor, pero organizados. Es como cuando tienes el pelo largo y pasas un peine: no es lo mismo tenerlo enredado que tenerlo…

`[01:09:24]` **Grupo:** Desenredado.

`[01:09:25]` **Profesor:** Claro, eso es. Sin esta estructura, los casos de uso serían como un pelo enredado o una maraña de elementos. Aquí lo tenéis organizado y podéis recorrerlo sin problema. Luego se puede mejorar, pero se entiende. Veamos el otro diagrama de contexto. ¿Define el calendario académico? ¿Tendrá casos de uso o estados adicionales?

`[01:09:50]` **Grupo:** Sí, como tres más.

`[01:09:52]` **Profesor:** Ah, bueno, estados sí, pero me refiero a casos de uso. El caso de uso tendrá...

`[01:10:00]` **Profesor:** ¿Y tenéis detalle de casos de uso?

`[01:10:05]` **Grupo:** Sí, aunque no sabemos si está bien.

`[01:10:10]` **Profesor:** Vamos al detalle de casos de uso. Si podemos darle un empujón, porque tengo una reunión después… Yo empezaría con diagramas y enlaces para poder navegar por ellos. Si en el informe final veo mucho texto, lo suspendo. ¿Dónde están los enlaces a los detalles? Quiero ver uno que esté completado, en verde.

`[01:11:06]` **Grupo:** ¿Este en concreto o no?

`[01:11:09]` **Profesor:** Los casos de uso de abrir suelen ser sencillos; vamos a uno de editar o definir. Veamos definir calendario académico. El sistema solicita el curso y permite que el administrador lo introduzca. También puede hacerlo de forma manual o mediante un archivo. Esto está bien, pero os sugiero poner un dato por línea para que sea más fácil validar la información: «El sistema permite introducir fechas», «El sistema permite introducir tipos de día», y «El sistema permite solicitar la revisión». Una acción por línea. Así, incluso a la persona encargada de diseñar la interfaz le estáis facilitando los elementos que debe representar y el orden.

`[01:12:27]` **Profesor:** Lo mismo para introducir un archivo y solicitar la revisión. «El administrador introduce fechas», «El administrador introduce tipos de día», «El administrador solicita revisar». Si lo hace mediante archivo: «El administrador introduce un archivo» y «El administrador solicita revisar». Una vez más, estamos estructurando el lenguaje coloquial. Lo mismo cuando el sistema presenta el curso, las fechas y los tipos de día, o permite confirmar y cancelar. Separad cada dato y cada acción en una línea.

`[01:13:21]` **Grupo:** Habría que revisar las salidas, porque si no podría quedarse en un bucle en el que esté invalidando archivos continuamente.

`[01:13:30]` **Profesor:** Es una cuestión que mostré en algún issue. Para mí, el filtrado forma parte del caso de uso de consulta. Si veis alguno de los casos de uso de pyCelda donde filtro, el filtro no sale del caso de uso: vuelve a mostrar los resultados hasta que el usuario elige una acción que lo saque explícitamente. Eso no significa que no haya una respuesta observable del sistema, tanto para un actor humano como para uno máquina. Por ejemplo, al ver tareas, mientras filtras sigues ahí hasta que eliges abrir una tarea. Un bucle consciente no es un problema por sí mismo.

`[01:14:40]` **Grupo:** Creo que debería poder salir. En este diagrama, solo cuando valida el archivo y los datos son correctos aparece la opción de cancelar. Ese es el problema: mientras tanto podría estar obligando al administrador a introducir datos válidos repetidamente.

`[01:15:04]` **Profesor:** ¿Podemos hacer una pausa ahora y continuar luego? ¿Hasta cuándo estáis en clase hoy?

`[01:15:10]` **Grupo:** A las dos.

`[01:15:16]` **Profesor:** El texto es un problema porque está sujeto a interpretaciones y no permite que emerjan todos estos casos límite. Ya os he puesto el ejemplo de la sesión cancelada. Al leer un párrafo, no está estructurado. Como alternativa al texto admitiría una lista numerada, incluso con subniveles, pero no prosa sin estructurar. Si ya vais a hacer el esfuerzo de estructurarlo, pasad directamente al diagrama. ¿Cómo entendéis mejor un código cuando estáis aprendiendo a programar? Con pseudocódigo o con un diagrama de flujo. Pensad en Scratch, que ha tenido mucho alcance para enseñar programación: es una representación estructurada.

`[01:16:19]` **Grupo:** Sí. En este caso, además, cuando seas profesor y les pidas a tus alumnos que… [La grabación termina con la frase incompleta.]

---

Ingeniería del Software I · Grupo 4 · Universidad Europea del Atlántico · 2026–2027
