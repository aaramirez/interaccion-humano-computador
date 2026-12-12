---
titulo: "Modelos mentales y los principios de Norman"
curso: "Interacción humano-computador"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos mentales y los principios de Norman

*Una paciente toca «Confirmar», la pantalla no cambia y ella no sabe si su cita quedó agendada; otra busca «Cancelar» y no lo encuentra porque está dentro de un menú de tres puntos; un tercero lee «03/04» y agenda el 4 de marzo en vez del 3 de abril. Ninguno de los tres es torpe: cada uno tenía en la cabeza una idea de cómo funciona la app y la pantalla no la confirmó. Este capítulo explica esa idea (el modelo mental), el ciclo en que una persona actúa y evalúa (con sus dos golfos) y los principios de Don Norman que acortan esas distancias: lo que un objeto permite hacer y lo que lo indica (*affordances* y significantes), correspondencia, retroalimentación, metáforas y una forma distinta de mirar los errores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Modelo conceptual, modelo de diseño y modelo mental

Nadie lee el manual de un termostato. Se mira el aparato, se gira la rueda hacia el número más alto cuando hace frío y se espera. Muchas personas piensan que así la casa se calienta más rápido: creen que el termostato es como la llave de un grifo, y que más grados abren más la válvula del calor. En realidad casi todos funcionan como un interruptor que enciende la caldera hasta alcanzar la temperatura pedida; poner 30 grados no calienta más rápido que poner 21, solo hace que la caldera se apague más tarde. El antropólogo Willett Kempton (1986) documentó las dos «teorías» de la gente sobre el termostato, y con ellas ilustró lo que Don Norman llamó **modelo mental** (*mental model*): la explicación, a veces correcta y a veces no, que la persona se hace de cómo funciona un sistema, y con la que predice qué pasará si hace algo.

> **Imagínalo así.** Un viajero llega a una ciudad con un plano que se dibujó de memoria. Con ese plano decide por dónde ir. Si el plano está bien, llega rápido; si está mal en un punto, se pierde justo ahí, y no por torpeza: sigue sus instrucciones con total lógica. El modelo mental es el plano de memoria; la interfaz es la ciudad. Un buen diseño pone carteles donde el plano suele fallar.

Norman distingue tres modelos, y todo el capítulo se apoya en esa distinción:

- El **modelo de diseño** (*design model*, o *conceptual model*) es la forma en que el equipo que construyó el sistema piensa que funciona: sus conceptos, sus reglas, sus estados.
- El **modelo mental** del usuario es la forma en que la persona *cree* que funciona.
- La **imagen del sistema** (*system image*) es todo lo que la persona ve y toca: pantallas, botones, etiquetas, mensajes, ayuda, el propio comportamiento.

Lo decisivo es que el diseñador y el usuario **no se hablan**. El equipo transmite su modelo de diseño únicamente a través de la imagen del sistema, y la persona construye su modelo mental únicamente a partir de ella (y de lo que ya traía de otras apps y de la vida). Si la imagen no comunica el modelo de diseño, el modelo mental se arma con pistas parciales, y no coincide.

*Diagrama: **Los tres modelos.** El modelo de diseño (en la cabeza del equipo de desarrollo de la clínica) se implementa en una imagen del sistema (pantallas, menú ⋮, «Error 409», el «03/04» de la confirmación); la persona la interpreta y se arma su modelo mental. Lo ideal es que los dos modelos coincidan; en la app actual no lo hacen: para el equipo una cita es un registro de horario con un estado, para la paciente reservar es apartar su lugar.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-1))

La clínica lo muestra con la palabra «cancelar». Para el equipo de desarrollo cancelar una cita es **borrar el registro** de la cita y liberar el horario. Para una paciente, cancelar es **avisar que no va**, y espera que a cambio ocurra algo cordial: una confirmación, un reembolso si pagó, quizás ofrecerle otro día. Hay además una regla de negocio que ninguno de los dos modelos recoge del todo: cancelar sin cargo hasta 24 horas antes y, después, cobra la mitad. Si la imagen del sistema no dice «esto es gratis si lo haces antes de mañana a las 9», cada persona llenará ese vacío con su propia idea, y las ideas se parecen poco. Los modelos mentales son, además, **incompletos, inestables y a veces supersticiosos**: la gente repite lo que una vez funcionó. No se corrigen discutiendo; se corrigen mostrando, en el momento justo, lo que el sistema hace. Cómo averiguar el modelo mental de las personas reales es tema de las entrevistas y observaciones del [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html).

## El ciclo de acción de Norman: los golfos de ejecución y de evaluación

¿Cómo usa una persona una máquina, paso a paso? Norman (1986), siguiendo el trabajo con Edwin Hutchins y James Hollan (1985), propuso un ciclo de **siete etapas** que se repite cada vez que se hace algo. Se parte de una **meta** (*goal*): «agendar una consulta para el martes en la mañana». Del lado de la **ejecución**, la persona **planea** qué camino seguir, **especifica** la secuencia de acciones concretas y las **ejecuta** (toca, escribe, arrastra). El mundo, aquí la app, cambia de estado. Del lado de la **evaluación**, la persona **percibe** ese nuevo estado, lo **interpreta** («¿qué significa lo que veo?») y lo **compara** con la meta («¿es lo que quería?»). Si no, vuelve a empezar.

> **Imagínalo así.** Cocinar siguiendo una receta con el horno encendido: se decide qué plato (la meta), se planea el orden de los pasos, se mide y se mezcla; luego se mira por el vidrio del horno, se interpreta el color del pastel y se compara con lo que esperaba. Si el horno no tiene vidrio ni luz, la mitad del ciclo se rompe: se hizo todo bien y no hay forma de saberlo.

Entre la persona y el sistema hay dos distancias, que Norman llamó **golfos** (*gulfs*), y todo el diseño de interacción se puede leer como el trabajo de acortarlas:

- El **golfo de ejecución** (*gulf of execution*) es la distancia entre lo que la persona quiere hacer y las acciones que el sistema le ofrece. Se pregunta: «¿cómo hago que pase lo que quiero?». Es ancho cuando no se ve qué se puede hacer, cuando las acciones no se parecen a la intención o cuando hay que dar muchos pasos.
- El **golfo de evaluación** (*gulf of evaluation*) es la distancia entre el estado del sistema y la capacidad de la persona de percibirlo e interpretarlo. Se pregunta: «¿qué pasó? ¿quedó como yo quería?». Es ancho cuando el sistema no muestra su estado, o lo muestra con un lenguaje que la persona no entiende.

*Diagrama: **El ciclo de acción de Norman.** La meta (arriba) baja por tres etapas de ejecución (planear, especificar, ejecutar) hasta el mundo, la app; y sube por tres de evaluación (percibir, interpretar, comparar) hasta la meta. Cada golfo tiene un ejemplo de la app actual: «Cancelar» escondido en el menú ⋮ ensancha el golfo de ejecución (problema 1); no mostrar nada tras «Confirmar» ensancha el de evaluación (problema 4).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-2))

Los dos problemas de la clínica que abren el capítulo caen cada uno de un lado. «Cancelar» dentro del menú ⋮ de cada cita (problema 1) es un **golfo de ejecución**: la persona sabe qué quiere (cancelar) y no sabe qué acción lo hace. La falta de mensaje tras «Confirmar» (problema 4) es un **golfo de evaluación**: ejecutó bien y no puede saber qué pasó. La fecha de «03/04» en la confirmación es de evaluación también: el sistema mostró el estado, pero de una forma que admite dos interpretaciones. Es una buena práctica de diseño escribir en una hoja, para cada tarea, las siete etapas y marcar dónde está el golfo más ancho; eso ordena la conversación del equipo.

### Práctica (en el navegador): Mira los dos golfos en una persona real, con su permiso

Pídele a una persona cercana (un familiar, un colega) que use una app o un sitio que no conozca bien, por ejemplo el trámite de un servicio público o la compra de un boleto, mientras tú observas. No grabes ni anotes datos personales suyos, y no uses cuentas ni datos reales de salud; si prefieres, usa un sitio público con una tarea de lectura. Tú solo miras y anotas.

1. Dale una tarea concreta («reserva un boleto para el viernes») y pídele que piense en voz alta.
2. En una hoja con dos columnas, anota cada vez que dice o hace algo como «¿dónde se hace eso?» o «¿y ahora qué toco?» (golfo de ejecución) y cada vez que pregunta «¿ya quedó?» o «¿qué quiere decir esto?» (golfo de evaluación).
3. Cuenta cuántas marcas hay en cada columna y cuál fue el momento más largo.

**Qué observar:** casi siempre hay marcas en las dos columnas, aunque la persona termine la tarea. Si la mayoría cae en una, ya sabes de qué lado se está ensanchando el golfo. Si alguien culpa a la persona («no sabe usarlo») en vez de al diseño, ese es el reflejo que el último apartado del capítulo quiere corregir.

## *Affordances* y significantes: lo que se puede hacer y lo que lo indica

Una **affordance** (*affordance*, lo que un objeto permite hacer) es una relación entre una cosa y quien la usa: una silla ofrece «sentarse» a un adulto y no a un recién nacido. El término lo acuñó el psicólogo James Gibson (1979) para el entorno natural; Norman lo adoptó en 1988 para el diseño y reconoció después (1999, 2013) que se había malentendido: muchos diseñadores creyeron que significaba «lo que se ve que se puede hacer». Por eso Norman separó dos cosas:

- La **affordance** es la posibilidad de acción: un panel se puede empujar, un botón se puede tocar. Existe aunque nadie la vea.
- El **significante** (*signifier*) es lo que le **dice** a la persona dónde y cómo actuar: una placa plana en una puerta que invita a empujar, una manija que invita a jalar, un botón con sombra y la palabra «Cancelar».

Una puerta de vidrio sin marca tiene affordance de abrirse y ningún significante: la gente se golpea. La famosa «puerta de Norman» es la que tiene una manija (significante de «jalar») aunque se abre empujando, y por eso la persona la jala y no se abre; el significante *miente*.

*Diagrama: **Affordance y significante con «Cancelar».** En la app actual (A), la acción existe (affordance) pero está en un menú ⋮ sin ningún indicio de que ahí se cancela; falta el significante. En el rediseño (B), el botón «Cancelar» está a la vista en cada cita y dice lo que hace; la acción existe y se ve.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-3))

El problema 1 de la clínica es una puerta de vidrio: «Cancelar» **sí se puede**, pero nada lo indica. El rediseño pone dos botones visibles junto a cada cita, «Cambiar» y «Cancelar», con textos que son verbos, color distinto, tamaño de blanco generoso (el que la ley de Fitts del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html) pide) y, además, el vínculo con el siguiente principio: que cada botón haga lo que su nombre promete. Ese es el principio central, y no es solo cosa de apariencia. Las pantallas planas de hoy no tienen volumen, sombra ni textura; una pantalla llena de texto en gris claro (problema 6) esconde qué es botón y qué es texto, y la decisión de qué significantes mostrar es una parte seria del diseño visual, no un adorno. Los significantes pueden ser también **convenciones** culturales que la persona ya trae: el subrayado azul es un enlace, el icono de la lupa es buscar, tres puntos son «más opciones». Una convención se aprende una vez y sirve en todas partes, y se rompe a un costo.

## Correspondencia natural (*mapping*), restricciones y consistencia

La **correspondencia natural** (*natural mapping*, o *mapping*) es la relación entre los controles y sus efectos. Es natural cuando se parece a lo que controla, y por eso se aprende sin esfuerzo: el volante gira a la derecha y el auto gira a la derecha; el interruptor de arriba, en un tablero que repite el plano de la sala, enciende la luz de arriba. El ejemplo clásico de Norman es la cocina con cuatro hornillas en dos filas y cuatro perillas en una sola fila: ¿cuál perilla enciende cuál hornilla? Quien ya usó esa cocina lo sabe; quien no, adivina, se equivoca y quema algo. Cuando las perillas se acomodan como las hornillas, en dos filas y dos columnas, no hay nada que aprender.

*Diagrama: **Correspondencia arbitraria y natural.** A la izquierda, cuatro perillas en fila para cuatro hornillas en dos filas: las líneas de colores se cruzan y la relación hay que aprenderla. A la derecha, las perillas repiten la disposición de las hornillas: la de atrás a la izquierda gobierna la hornilla de atrás a la izquierda, sin esfuerzo de memoria.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-4))

En el software la correspondencia aparece en cada pantalla: el control deslizante que sube el volumen hacia la derecha, la lista de horas que se ordena de la más temprana a la más tarde, el calendario en filas de siete días con el lunes a la izquierda. Una buena correspondencia reduce el golfo de ejecución porque la acción **se parece a la intención**.

> **Laboratorio interactivo: Las hornillas de la cocina: cambia la correspondencia entre perillas y fuegos y mide cuántas veces te equivocas**
>
> Se marca una hornilla y tú giras la perilla que crees que la enciende. Prueba las cuatro disposiciones, ocho intentos cada una: la natural (2 × 2), la fila ordenada, la fila en otro orden sin pistas y la fila con un dibujo en cada perilla. Mira en cuál te equivocas más y cuándo. «Usar datos de ejemplo» carga tres rondas simuladas por disposición.
>
> Cada ronda son 8 hornillas marcadas al azar. Si la perilla no era la correcta, se enciende la hornilla que ella gobierna y se anota un error. El tiempo va de que se marca la hornilla a tu clic en la perilla. En las disposiciones en fila el mapa de perillas a hornillas es fijo y nadie lo dice: se aprende por ensayo y error, y por eso los errores se concentran al principio de la ronda. Hay que probar cada disposición con una ronda nueva; con «Usar datos de ejemplo» se simulan tres rondas por disposición.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-lab-1

Junto a la correspondencia, Norman describe las **restricciones** (*constraints*), que reducen las acciones posibles para que la persona no se equivoque. Hay cuatro familias. Las **físicas**: un enchufe de tres patas entra de una sola forma. Las **semánticas**, que vienen del significado: el pasajero se sienta mirando hacia adelante. Las **culturales**, convenciones aprendidas: el rojo es «peligro». Y las **lógicas**: si hay cuatro huecos y tres tornillos, el cuarto va en el hueco que queda. Una restricción extrema es la **función forzosa** (*forcing function*): una acción que no se puede hacer hasta que se cumple otra, como el automóvil que no arranca sin pisar el freno o la cita que no se puede confirmar sin elegir una hora. En la app de la clínica, los botones de hora que ya están ocupados aparecen en gris y no se pueden tocar: la restricción evita el «Error 409» de A (problema 7), que se trata en el [capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html).

La **consistencia** (*consistency*) es la tercera: que cosas iguales se vean y se comporten igual. Hay una consistencia **interna** (dentro de la app, «Cancelar» siempre en el mismo lugar y con el mismo color) y una **externa** (con las convenciones de las demás apps). Jakob Nielsen la resume en una ley práctica: las personas pasan la mayor parte de su tiempo en *otros* sitios, y esperan que el tuyo funcione como los que ya conocen. La consistencia es una forma de transferir el modelo mental: lo que se aprendió ahí sirve aquí. Y rompe cuando la costumbre lleva al desliz: el botón de la derecha que siempre era «Siguiente» y hoy es «Eliminar» es una trampa.

## Retroalimentación: cada acción con su respuesta

La **retroalimentación** (*feedback*) es la información que el sistema devuelve sobre el resultado de una acción. Es el principio que cierra el ciclo de Norman del lado de la evaluación: sin ella, la persona ejecuta y no puede percibir. Y es de los más fáciles de violar, porque desde el punto de vista del programa «ya se hizo» y no hace falta decirlo. Pero la persona no ve el programa: ve la pantalla.

Los tiempos importan. Desde los estudios de Robert Miller (1968) y la síntesis de Stuart Card y sus colegas (1991), resumida por Jakob Nielsen, se habla de **tres límites** de tiempo de respuesta:

- **0,1 s:** la respuesta se siente instantánea. La persona percibe que *ella* causó el cambio: el botón se hunde, el campo se pinta.
- **1 s:** el flujo del pensamiento sigue sin romperse, aunque se nota la espera. Hasta aquí no hace falta nada especial.
- **10 s:** es el límite de la atención. Pasado este tiempo, la persona se va a otra cosa: hay que mostrar el progreso («Agendando…») y dejar que haga otra.

*Diagrama: **Los tres límites de tiempo de respuesta, en escala logarítmica.** Hasta 0,1 s es instantáneo; hasta 1 s no se rompe el hilo; hasta 10 s se mantiene la atención; más allá, se va. Abajo, «Confirmar» en las dos versiones: A no da ninguna señal; B pinta el botón en menos de 0,1 s, confirma con el día en letras en cerca de 1 s y deja «Deshacer» a la vista unos segundos (objetivo de diseño).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-5))

El problema 4 de la clínica es el caso extremo: tras «Confirmar», **no pasa nada**. La paciente no sabe si la cita se agendó; toca de nuevo, llama por teléfono a la clínica y la recepcionista lo cuenta como una de las quejas del mostrador. Buena retroalimentación tiene tres cualidades. Es **inmediata** (el botón cambia de estado), **informativa** (dice qué pasó, con las palabras de la persona: «Cita confirmada: martes 14 a las 09:30», no «OK 200») y **proporcional**: una acción trivial pide una señal sutil, una que cuesta dinero pide una pantalla entera. El rediseño muestra esa pantalla de confirmación, con el día en letras, y ofrece «Deshacer» durante unos segundos, un tema del [capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html). Cuando algo falla, el mensaje debe decir qué pasó, por qué y qué se puede hacer, nunca solo «error».

> **Laboratorio interactivo: El estado oculto: un calendario sin retroalimentación y otro con ella; mira dónde crees que quedó tu cita**
>
> Confirma seis citas en la versión A, que no responde nada, y otras seis en la B, que sí responde. Después de cada una, di dónde crees que quedó tu cita, y recién entonces se revela lo que pasó. Compara tus aciertos y tus dudas.
>
> Son seis citas por versión. En cada una el sistema acepta o rechaza la cita (4 de 6 se aceptan y 2 se rechazan porque el horario ya se tomó; el orden se sortea con una semilla fija). Después de tocar «Confirmar» dices dónde crees que quedó tu cita y recién entonces se revela lo que pasó de verdad. La versión A es la app actual: la pantalla vuelve a ser la misma, quede o no agendada (problema 4). La versión B responde con una confirmación con el día en letras o con un aviso claro del rechazo. Una cita que crees agendada y no lo está es una persona que llega a la clínica sin hora; una que crees perdida y sí está ocupa un cupo que otro paciente no podrá usar.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-lab-2

### Práctica (en el navegador): Mide cuánto espera tu atención con la pestaña Red de Chrome

Vas a ralentizar adrede la conexión de una pestaña para ver cómo se siente una respuesta que tarda. Abre un sitio público que tenga un buscador, por ejemplo `https://es.wikipedia.org`, y las herramientas de desarrollo (tecla F12, o Cmd+Opción+I en macOS). No cambia nada fuera de esa pestaña ni envía datos.

1. En la pestaña «Red» (*Network*), abre el menú de «Limitación» (*Throttling*), que dice «Sin limitación», y elige una opción lenta (por ejemplo «3G» o «Slow 4G», según tu versión).
2. Escribe una búsqueda y pulsa Intro. Cuenta mentalmente los segundos hasta que aparece algo y apunta qué ves en el medio: ¿una barra, un círculo, la página en blanco?
3. Repite sin limitación y compara. Apunta en cada caso en cuál de los tres límites (0,1 s, 1 s, 10 s) cae lo que sentiste.

**Qué observar:** sin limitación la respuesta cae en el primer o segundo límite y no se nota; con la red lenta pasa a 3 o más segundos, y lo que decide si te desesperas no es el tiempo, sino si hubo **alguna señal** de que algo ocurría. Es el mismo principio que le falta a «Confirmar» en A. Cuando termines, vuelve a «Sin limitación».

## Metáforas: el escritorio, la papelera y cuándo engañan

Una **metáfora de interfaz** (*interface metaphor*) usa el conocimiento que la persona ya tiene de algo familiar para explicar algo nuevo. La más célebre es el **escritorio**: con la estación Xerox Star (1981), y luego con Apple Lisa y Macintosh, los programas y archivos dejaron de ser comandos para ser **documentos, carpetas y una papelera** sobre un escritorio. Una persona que nunca había visto una computadora entendía de inmediato que lo que se arrastraba a la papelera se tiraba, y que una carpeta guardaba cosas. La metáfora **presta un modelo mental**: es la manera más rápida de que el modelo de la persona se parezca al de diseño.

Pero toda metáfora tiene sus límites, y es en ellos donde engaña. En las primeras Macintosh, la forma de **expulsar un disco** era arrastrarlo a la papelera; para muchos, eso parecía borrar el disco. Apple terminó cambiando el aspecto de la papelera por el de una flecha de expulsar mientras se arrastra un volumen: arregló el significante sin cambiar la metáfora. La papelera también engaña de otras formas: en la computadora se **recupera** lo que se tiró, cosa que no ocurre con la de la cocina, y se **vacía** con un comando que no tiene análogo físico. El icono de guardar sigue siendo un disquete aunque ya casi nadie ha visto uno: la metáfora sobrevivió a su objeto y se volvió convención. Cuando una metáfora se extiende más allá de lo razonable, aparece el diseño de «semejanza con lo físico» sin que sirva: libros con páginas que giran y calendarios de cuero cosido que ocupan pantalla sin aportar nada.

En la app de la clínica hay metáforas pequeñas. Las **tarjetas** de servicio del rediseño remiten a algo que se escoge de un mostrador; la **tira de siete días** es una versión del calendario de pared. El «carrito» de las compras, la «nube» donde se guardan los archivos y el «sobre» del correo funcionan mientras la persona no se pregunta qué hay dentro. Las preguntas que ayudan a decidir si una metáfora sirve son tres: ¿la mayoría de las personas la conoce?, ¿se aplica a toda la función o solo a una parte?, ¿qué pasa en el punto donde se rompe? Si la respuesta a la tercera es «engaña a alguien», hay que agregar un significante o una confirmación. Es el caso de «Cancelar» con icono de papelera: sugiere un borrado definitivo, y por eso el rediseño añade «Deshacer».

## Errores: deslices y equivocaciones, y por qué no se culpa al usuario

Hasta aquí los principios previenen que la persona se confunda. ¿Y cuando se equivoca igual? El psicólogo James Reason (1990) y Norman (1981) distinguen, entre las equivocaciones humanas, dos familias que hay que separar porque se arreglan distinto. Se separan con una sola pregunta: **¿la intención era la correcta?**

- Un **desliz** (*slip*) es hacer algo distinto de lo que se quería: la intención era correcta y la ejecución falló. Los hay de **captura** (un hábito frecuente se «apodera» de una acción parecida), de **descripción** (se actúa sobre un objeto parecido al correcto: tocar «Cancelar» y no «Cambiar» porque son botones chicos y pegados, problema 5), de **modo** (se actúa como si el sistema estuviera en otro estado) y **lapsos** de memoria (olvidar un paso, como no pulsar «Confirmar»).
- Una **equivocación** (*mistake*) es tener un plan equivocado desde el principio: la ejecución salió como se quería, pero lo que se quería era incorrecto. Puede ser de **reglas** (se aplicó una regla buena a la situación equivocada, o una regla mala) o de **conocimiento** (el modelo mental está mal). Leer «03/04» como el 4 de marzo es una equivocación de reglas: la persona aplica el orden de su costumbre a una cifra ambigua.

*Diagrama: **Cómo clasificar un error.** Se parte de que la persona hizo algo distinto de lo que quería lograr y se pregunta: ¿la intención era la correcta? Si sí, es un desliz (botones de 24 px, pegados, y «Cancelar» que borra al instante); se arregla diseñando la acción: botones grandes y separados, confirmar lo peligroso y deshacer lo hecho. Si no, es una equivocación (leer «03/04» como el 4 de marzo, o creer que «Cancelar» solo avisa); se arregla el modelo mental: significantes, la fecha en letras, mensajes que expliquen.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html#04-diagrama-6))

La distinción dirige la solución. Los deslices se previenen con **diseño de la acción**: separar y agrandar lo peligroso, pedir confirmación, permitir deshacer. Las equivocaciones, con **diseño del modelo**: significantes claros, retroalimentación, un lenguaje sin jerga. Y los dos, con algo más importante: dejar de buscar al culpable.

Cuando algo sale mal es frecuente que un informe diga «error humano» y termine ahí. Norman sostiene lo contrario: casi todo «error humano» es un **error de diseño**, porque el diseño asumió a una persona perfecta, atenta y descansada, que nunca se distrae. La práctica industrial que mejor lo recoge es la de los **cinco porqués** (*five whys*, preguntar «¿por qué?» hasta llegar a la causa de fondo): ante un error, preguntar «¿por qué?» una vez más cada vez que se llegue a una causa; si la causa final sigue siendo «la persona no se fijó», todavía no se llegó a la causa. En la clínica, la paciente que agendó el día equivocado no «no leyó bien»: la confirmación mostraba «03/04», y eso admite dos lecturas. El remedio no es un letrero que diga «lea con atención» sino mostrar «martes 14» (y a esto se le añade que la fecha ya no se escribe a mano, sino que se elige en la tira). Un buen sistema supone que las personas se equivocarán, y está hecho para que el error sea difícil de cometer, fácil de ver y fácil de deshacer: un tema que sigue en el [capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html).

> **En la práctica.** **Dónde vive esto hoy.** Las listas de comprobación de las *Human Interface Guidelines* de Apple y de Material Design, y las heurísticas de Nielsen (visibilidad del estado del sistema, correspondencia entre el sistema y el mundo real, consistencia, prevención de errores) son estos principios convertidos en revisión: el [capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html) los usa para inspeccionar la app de la clínica. En los dispositivos médicos y la aviación, el estudio de errores humanos dirige el diseño de pantallas, alarmas y listas de verificación. En las apps de hoy, los avisos breves que aparecen y se van solos con un «Deshacer» (*toasts*), los indicadores de progreso y las pantallas sin contenido que traen una instrucción en lugar de quedar en blanco (estados vacíos, *empty states*) son retroalimentación y significantes de uso diario. Y los asistentes conversacionales traen un golfo de ejecución nuevo: el de no saber qué se les puede pedir (el [capítulo 13](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html)).

## La idea clave

Cada persona usa un sistema con un **modelo mental** que se arma solo a partir de lo que la **imagen del sistema** le muestra, y el modelo de diseño no se transmite de otra forma. Al actuar recorre el ciclo de siete etapas y se topa con dos golfos: el de **ejecución** (¿qué hago?) y el de **evaluación** (¿qué pasó?). Se acortan con **significantes** que muestren qué se puede hacer, con **correspondencia natural** y **consistencia** que hagan que la acción se parezca a la intención, con **retroalimentación** inmediata e informativa, con metáforas cuyos límites se señalan, y con un diseño que da por hecho que las personas se equivocarán. Diseñar para acortar los dos golfos: que se vea qué se puede hacer y qué pasó al hacerlo.

## Pruébate

### Pruébate

- **Con tus palabras, ¿qué diferencia hay entre el modelo de diseño, el modelo mental y la imagen del sistema?**
  Respuesta: El modelo de diseño es cómo funciona el sistema para el equipo; el modelo mental, cómo cree la persona que funciona; la imagen del sistema es lo que ve y toca. El diseño solo llega a la persona por la imagen del sistema.
- **¿Cuáles son las siete etapas del ciclo de acción de Norman y de qué lado va cada una?**
  Respuesta: Meta; planear, especificar y ejecutar (ejecución); percibir, interpretar y comparar (evaluación).
- **«Cancelar» está en el menú ⋮ y tras «Confirmar» no se ve nada. ¿Qué golfo es cada caso?**
  Respuesta: Lo primero es un golfo de ejecución (no se ve qué acción cancela); lo segundo, de evaluación (no se puede percibir el resultado).
- **¿Qué es una affordance, qué es un significante y cuál falta en el «Cancelar» de A?**
  Respuesta: La affordance es lo que el objeto permite hacer; el significante es lo que lo indica. En A la acción existe pero falta el significante.
- **En una cocina con cuatro hornillas en dos filas, ¿por qué perillas en fila generan más errores que perillas en dos filas?**
  Respuesta: Porque la correspondencia es arbitraria: la posición de la perilla no dice cuál hornilla gobierna y hay que aprenderlo; en dos filas, la perilla repite el plano.
- **Una persona toca «Cancelar» por tocar «Cambiar», y otra agenda el 4 de marzo por leer «03/04». ¿Cuál es un desliz y cuál una equivocación?**
  Respuesta: La primera es un desliz (intención correcta, ejecución equivocada); la segunda es una equivocación (el plan se basó en una lectura equivocada).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Kempton sostuvo que las dos teorías del termostato llevan a conductas distintas y a gastos distintos de energía. ¿Cómo lo comprobó con los hogares que estudió, y qué pasó con quienes creían en la teoría del grifo?
   Pista: busca «Kempton 1986 Two theories of home heat control».
2. ¿Qué es el «modelo mental compartido» de un equipo y por qué un equipo de desarrollo y uno de atención pueden tener modelos distintos de la misma app?
   Pista: busca «shared mental models teams Cannon-Bowers».
3. ¿Cuál es la clasificación de errores de Reason (basados en habilidad, reglas y conocimiento) y qué es un error latente?
   Pista: busca «Reason Generic Error-Modelling System skill rule knowledge based latent error».
4. ¿Qué son los modos de falla de interfaz en cabinas de aviones y por qué se llaman «mode errors»?
   Pista: busca «mode error automation surprise cockpit Sarter Woods».
5. ¿Qué es el esqueumorfismo en el diseño de interfaces y por qué iOS 7 lo abandonó?
   Pista: busca «skeuomorphism iOS 7 flat design».

## Para saber más

### Para saber más

- [Don Norman, sitio oficial (jnd.org)](https://jnd.org/) · artículos y notas del autor de The Design of Everyday Things, en inglés
- [Wikipedia, «Seven stages of action»](https://en.wikipedia.org/wiki/Seven_stages_of_action) · el ciclo de acción con sus golfos, en inglés
- [Wikipedia, «Affordance»](https://en.wikipedia.org/wiki/Affordance) · de Gibson a Norman y los significantes, en inglés
- [Nielsen Norman Group, «Response Times: The 3 Important Limits»](https://www.nngroup.com/articles/response-times-3-important-limits/) · los límites de 0,1, 1 y 10 segundos, en inglés
