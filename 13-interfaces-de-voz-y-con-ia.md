---
titulo: "Interfaces por voz, conversacionales y con IA"
curso: "Interacción humano-computador"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interfaces por voz, conversacionales y con IA

*Paola va en el bus, con una mano ocupada, y quiere pedir una cita para su hijo: dice «consulta general, el martes en la mañana» y espera que alguien entienda. Don Aurelio prefiere hablar antes que escribir una fecha a mano. Hablar parece lo más natural del mundo y por eso engaña: sin pantalla no hay dónde volver a mirar, el oído olvida en segundos y el sistema a veces entiende otra cosa con total seguridad. Este capítulo cierra el curso volviendo a la app de citas de la clínica con dos funciones nuevas, agendar por voz y un asistente que sugiere horarios, y las diseña con lo que ya sabemos de las personas: turnos, reparaciones y la confianza de quien decide si acepta o revisa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Conversar no es ver: la memoria del oído y la ausencia de pantalla

Una **interfaz de voz** (*voice user interface*, VUI) se maneja hablando y escuchando: el menú telefónico que dice «para citas, marque 1» o el asistente del teléfono. La **interfaz conversacional** (*conversational interface*) incluye también el chat escrito y los asistentes de **inteligencia artificial** (*artificial intelligence*, IA). La voz muestra mejor lo que se pierde al quitar la pantalla.

> **Imagínalo así.** Una pantalla es una mesa: pones ahí los horarios, los miras en el orden que quieras y vuelves a cualquiera. La voz es un río: el agua que ya pasó no vuelve. Si el asistente nombra seis horarios, la persona no puede «mirar otra vez» el primero.

Tres diferencias con la pantalla explican casi todo lo que hay que diseñar distinto.

**Lo hablado es lineal y se va.** El oído guarda el sonido crudo unos segundos en la **memoria ecoica** (*echoic memory*), y lo que se quiere retener se repasa en el **bucle fonológico** (*phonological loop*) de Baddeley y Hitch, la «voz interior» de la memoria de trabajo que vimos en el [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html). Esa memoria aguanta poco: unos cuatro trozos de información a la vez. Si cada horario dicho en voz alta dura unos 2 s (una estimación del curso), seis horarios son 12 s, y cuando empieza el sexto, el primero terminó hace 8 s.

*Diagrama: **La misma lista, en pantalla y en voz.** A la izquierda, seis horas como botones: se ven a la vez, el ojo elige el orden y puede volver atrás. A la derecha, las mismas seis dichas una tras otra, a unos 2 s cada una (estimación del curso): la barra verde marca lo que el oído retiene bien cuando suena la última, y la flecha, que la primera ya se fue hace 8 s. De ahí la regla práctica de abajo.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-1))

**No hay descubribilidad.** Una pantalla muestra lo que se puede hacer: los botones son **affordances** (*affordances*, lo que un objeto permite hacer) visibles ([capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html)). Un micrófono abierto no muestra nada: ¿qué puedo decir?, ¿«agendar» o «quiero una cita»?, ¿entiende fechas? Es el **golfo de ejecución** (*gulf of execution*) llevado al extremo, y la salida es decirlo: «Puede decir, por ejemplo, “consulta general el martes”».

**No hay estado visible.** En pantalla, la confirmación es una pantalla con el día en letras. En voz, el estado solo existe si alguien lo dice: la heurística de visibilidad del estado ([capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html)) se vuelve una obligación de hablar. Es la queja del problema 4 de la app actual («tras “Confirmar” no hay mensaje»), sin pantalla donde esconderla.

¿Para qué entonces hablar? Porque resuelve problemas reales de las personas de diseño. Paola, con una mano ocupada en el bus, dice lo que necesita sin teclear. A don Aurelio, que se enreda con la fecha escrita a mano (problema 2), le basta decir «el martes» y escuchar «martes 14». Y Rebeca ya sabe que una conversación humana repara sola los malentendidos: el reto es lograr algo parecido con una máquina.

Hay costos. Hablar datos de salud en voz alta en un bus es un riesgo de privacidad ([Protección de datos](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html)); el ruido y los acentos bajan la precisión; y quien no oye o no puede hablar necesita otra vía, así que la voz se suma a la pantalla y no la reemplaza ([capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html)). La fórmula es **multimodal** (*multimodal*, combina varias vías, aquí voz y pantalla): la voz propone y la pantalla confirma.

### Práctica (en el navegador): Escucha una lista de horarios y mide cuánto recuerdas

Vas a hacer que el propio navegador lea en voz alta tres listas de horarios, de 3, 6 y 9 horas, sin mirar la pantalla, y a anotar las que recuerdas. Funciona en Chrome, Edge y Safari, sin instalar nada ni abrir cuentas; no usa el micrófono. Abre una pestaña en blanco, las herramientas de desarrollo (tecla F12, o Cmd+Opción+I en macOS) y la pestaña «Consola». Pega la primera línea y después las otras tres, una por una (Chrome te pide escribir `allow pasting` y pulsar Enter antes de pegar: es una protección contra código ajeno).

```
const decir = (texto) => { const u = new SpeechSynthesisUtterance(texto); u.lang = 'es-ES'; speechSynthesis.speak(u) }
decir('Tengo a las ocho y media, a las diez y a las once y media.')
decir('Tengo a las ocho y media, a las nueve, a las diez, a las diez y media, a las once y a las once y media.')
decir('Tengo a las ocho, a las ocho y media, a las nueve, a las nueve y media, a las diez, a las diez y media, a las once, a las once y media y a las doce menos cuarto.')
```

1. Escucha cada lista con la pantalla tapada y escribe, en papel, los horarios que recuerdas, en el orden en que los recuerdas.
2. Compara con la lista leída: cuenta cuántos acertaste y en qué posición estaban los que olvidaste.
3. Repite con otra persona cercana, con su permiso, y compara. No grabes a nadie.

**Qué observar:** con 3 horarios casi todos los recuerdan; con 6 y con 9 empiezan los olvidos y las confusiones entre horas parecidas («nueve» y «nueve y media»). Lo habitual es que se conserven mejor los últimos, que el oído acaba de oír. Es lo que la figura 1 predice: por voz, tres opciones como máximo. Las voces y la velocidad dependen del sistema operativo, así que los resultados exactos varían.

## Las máximas de Grice y el diseño de turnos

> **Imagínalo así.** Pides un café y el mesero responde con una conferencia sobre el grano, o con un silencio: en los dos casos entiendes que no coopera. Una conversación funciona porque cada uno asume que el otro quiere ayudar a que salga bien.

El filósofo del lenguaje Paul Grice (1975) llamó **principio de cooperación** (*cooperative principle*) a esa asunción, y la desglosó en cuatro **máximas** (*maxims*). Son una buena lista de revisión para guiones de voz y de chat, y aplicadas a la clínica quedan así:

*Diagrama: **Las cuatro máximas de Grice, aplicadas al asistente de citas.** Cada fila trae la máxima, la pregunta que se hace, una conversación que la rompe (con el problema de la app actual al que se parece) y una que coopera. Cantidad: ni menos ni más. Calidad: no afirmar lo que no se sabe. Relación: cada turno sirve al siguiente paso. Manera: claro, breve y sin jerga.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-2))

Una consecuencia sutil es la **implicatura** (*implicature*): la gente infiere lo que no se dijo. Si el asistente dice «el martes tengo a las 9:00 y a las 10:00», quien escucha concluye que a las 9:30 no hay cupo. Lo que un diseño calla también comunica, y un asistente que «sugiere» una sola hora está diciendo «esta es la mejor»: una afirmación que debe ser cierta (calidad).

La conversación se organiza en **turnos** (*turns*), y su ritmo es muy fino: en estudios de diez idiomas el hueco típico entre que uno termina y el otro empieza ronda los 200 ms (Stivers y colegas, 2009). De ahí salen tres reglas de diseño que no se ven en un guion escrito:

- **La latencia importa.** Un asistente que tarda 2 s en contestar parece colgado, y la persona repite lo que dijo justo cuando el sistema contesta.
- **Detectar el fin del turno** (*endpointing*) decide quién habla. Si el sistema corta tras un silencio de un segundo, don Aurelio, que habla despacio y piensa con pausas, nunca termina su frase.
- **La interrupción** (*barge-in*): quien ya sabe qué viene debe poder cortar el aviso («martes») en lugar de escucharlo entero cada vez.

Y cuatro reglas de redacción para cada turno del sistema: una sola pregunta; lo más importante al final, donde el oído lo conserva; terminar con la pregunta, para que la persona sepa que le toca; y dar un ejemplo de lo que se puede decir. Conviene además la **iniciativa mixta** (*mixed initiative*): si la persona dice la tarea T1 completa, el asistente acepta los tres datos y pregunta solo lo que falta, la hora. Los diseñadores llaman **ranura** (*slot*) a cada dato por llenar; la palabra es interna y, como en el problema 9 de la app actual («slot», «servicio CG-30»), nunca debe llegar a la persona.

Antes de programar, un diálogo se prueba con un **mago de Oz** (*Wizard of Oz*): una persona detrás de una cortina hace de asistente mientras otra lo prueba. Es el prototipo barato del [capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html) y descubre en una tarde las frases que nadie entiende.

## Malentendidos: confirmar, reparar y salir con elegancia

Una máquina que escucha falla de tres maneras. El **silencio** (*no-input*): la persona no dijo nada o el sistema no la oyó. El **no entendimiento** (*no-match*): el sistema oyó sonidos y no los reconoce como nada válido. Y la **sustitución** (*substitution*): el sistema entiende con seguridad otra cosa, «jueves» en lugar de «martes». Es la peor, porque no avisa. La métrica clásica del **reconocimiento automático del habla** (*automatic speech recognition*, ASR) es la **tasa de error de palabras** (*word error rate*, WER):

$$
\mathrm{WER} = \frac{S + D + I}{N}
$$

con $S$ sustituciones, $D$ palabras omitidas, $I$ agregadas y $N$ las palabras de lo que se dijo. Ayuda, pero no es éxito de tarea: en «una consulta general el martes en la mañana» (8 palabras) una sustitución es un 12,5 % de WER y arruina la cita, mientras que perder un «una» no cambia nada. Las fechas, las horas y los números son lo más frágil («quince» y «cincuenta» pueden confundirse con ruido), y justo importan en una cita.

Las tres defensas son confirmar, reparar y dejar salir.

**Confirmar.** La **confirmación explícita** (*explicit confirmation*) pregunta cada dato: «¿Dijo martes?». Atrapa casi todo y cuesta un turno por dato. La **confirmación implícita** (*implicit confirmation*) lo repite mientras avanza: «Martes 14. ¿A qué hora?»; no cuesta turnos, pero solo funciona si la persona está atenta. Un tercer camino es el **resumen final**: «Consulta general, martes 14, 9:30. ¿Es correcto?». Se confirma más cuanto más caro es equivocarse: agendar se cancela sin cargo hasta 24 h antes y admite un resumen; cancelar tarde cuesta la mitad y pide confirmación explícita. Para T2, «cancelar la cita del jueves», el asistente dice la consecuencia («Si cancela ahora no se cobra») y deja «Deshacer», lo que el problema 8 de la app actual no hace.

**Reparar.** La **reparación** (*repair*) es lo que hacen las personas sin pensarlo («¿perdón?», «¿el martes o el miércoles?»). Un asistente debe subirla por **escalones**: tras el primer fallo, reformula y da un ejemplo; tras el segundo, ofrece opciones cerradas («Elija una: lunes, martes…»), más fáciles de reconocer; tras el tercero, pasa a una persona. Repetir la misma pregunta es el error común: la persona la repite más fuerte y más despacio, y eso suele empeorar el reconocimiento.

**Salir con elegancia.** Un asistente que no deja salir encierra a la persona en un bucle. «Hablar con una persona» debe funcionar en cualquier punto, y al pasar la llamada, Rebeca recibe lo ya dicho: nada irrita más que repetir los datos. Tampoco debe borrarse lo dicho por una pausa larga: es el problema 10 de la app actual (la sesión vence a los 5 minutos y borra lo escrito).

*Diagrama: **Árbol de diálogo con reparación para agendar por voz.** Arriba, los seis estados, de izquierda a derecha: servicio, día, franja, hora, resumen y cita agendada. Debajo, la banda de reparación, igual en los cuatro primeros pasos: primer fallo, reformular con un ejemplo; segundo, ofrecer opciones cerradas; tercero, pasar a recepción. El arco punteado de arriba es la corrección desde el resumen: «no, el día» vuelve solo a ese paso. Abajo, la salida siempre disponible.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-3))

> **Laboratorio interactivo: Árbol de diálogo para agendar por voz: mete ruido en el reconocimiento y mira dónde se rompe la conversación**
>
> Con la estrategia «Sin reparación» y ruido de 20 %, solo unas 59 de cada 100 conversaciones terminan con la cita correcta, 33 terminan con una cita equivocada que nadie notó y las demás pasan a una persona. Cambia a «Repetir la misma pregunta»: mejoran las que no se entienden, pero la cita equivocada sigue ahí. Con «Reformular y ofrecer opciones, con resumen final» el resumen atrapa las sustituciones. Con «Confirmar cada dato» la cita equivocada casi desaparece, a cambio de más turnos. Sube el ruido hasta 40 % y mira qué paso se rompe más y cómo cae cada línea. Apaga «Hablar con una persona siempre disponible» para ver cuántos cuelgan. El botón «Otra conversación» muestra otra conversación completa, con lo que el sistema oyó.
>
> El usuario quiere T1: «una consulta general para el próximo martes en la mañana» y elige las 9:30. Cada dato necesita un reconocimiento. Con ruido, el sistema a veces no entiende nada («no-match») y a veces oye otra cosa con seguridad (una sustitución, como «jueves» por «martes»). Las horas y los días fallan más que la franja o el servicio. Los números salen de 400 conversaciones con semilla fija: son simulaciones, no el micrófono.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-lab-1

El laboratorio simula el modelo más simple: cada dato falla con una probabilidad que crece con el ruido y con lo difícil que es (las horas y los días fallan más que la franja), y el 40 % de los fallos son sustituciones y el resto, no entendimientos. No es un reconocedor real, pero deja ver dos lecciones. **El ruido se multiplica por los pasos**: si cada paso sale bien con probabilidad $1 - e$, cuatro pasos salen bien con $(1 - e)^4$. Y **reparar vale más que mejorar el micrófono**: con hasta tres intentos por paso la probabilidad sube a $(1 - e^3)^4$.

### Práctica (en la terminal): Calcula cuánto bajan los fallos con tres intentos por paso

Vas a guardar un programa de Python de ocho líneas en un archivo `dialogo.py` y a ejecutarlo. Solo hace cuentas con la biblioteca estándar: no instala nada ni toca archivos ni red.

```
# dialogo.py: éxito de una conversación de 4 pasos según el ruido
pasos = 4
print("ruido  sin reparación  con 3 intentos  turnos con 3 intentos")
for e in (0.05, 0.10, 0.20, 0.30, 0.40):
    sin = (1 - e) ** pasos
    con = (1 - e ** 3) ** pasos
    turnos = pasos * (1 + e + e ** 2)
    print(f"{e:5.2f}  {sin:14.1%}  {con:14.1%}  {turnos:21.2f}")
```

```
# Windows (PowerShell)
python dialogo.py

# macOS y Linux
python3 dialogo.py
```

1. Mira la fila de 0,20: sin reparación y con tres intentos.
2. Cambia `pasos = 4` por `pasos = 12` (una conversación con los 12 campos del registro de la app actual) y vuelve a ejecutar.
3. Cambia el 3 de `e ** 3` por 2 y por 4, y observa cuánto aporta cada intento extra.

**Qué observar:** con ruido de 0,20, una conversación de cuatro pasos sale bien en el 41,0 % de los casos sin reparación y en el 96,8 % con hasta tres intentos por paso, a un costo de unos 5 turnos en lugar de 4. Con doce pasos el 41,0 % baja a 6,9 % sin reparación ($0{,}8^{12}$): pedir muchos datos por voz es otra forma del problema 3. Las cifras son aritmética exacta y salen iguales en cualquier sistema. Ojo: este modelo supone que cada intento falla de forma independiente y no cuenta sustituciones; el laboratorio sí las cuenta.

## Autonomía y control: niveles de automatización de Sheridan

> **Imagínalo así.** Tres secretarias. La primera te lee la agenda completa y tú eliges. La segunda dice «le propongo el martes a las 9:30» y espera tu sí. La tercera lo anota sin preguntar y te cuenta después. La correcta depende de qué tan grave es que se equivoque y de cuánto tarda en deshacerse.

Thomas Sheridan y William Verplank (1978) propusieron una escala de diez **niveles de automatización** (*levels of automation*) que va de «la persona lo hace todo» a «la computadora decide y actúa sola, sin contar con la persona». No es un invento de la IA: nació para teleoperar robots submarinos, y sirve igual para un asistente de citas. En medio quedan los que más importan al diseñador: la computadora ofrece pocas alternativas (3), sugiere una (4), la ejecuta si la persona aprueba (5), la ejecuta si la persona no la veta en un tiempo corto (6) o la ejecuta y avisa (7).

*Diagrama: **Los diez niveles de Sheridan y Verplank en la app de citas.** Cada fila es un nivel, con quién decide (barra azul: la persona; barra ámbar: la computadora) y un ejemplo de la clínica. Los niveles 4, 5 y 6, resaltados, son la zona recomendada para agendar: el error cuesta, pero es reversible y se descubre rápido. Los niveles 8 a 10 no son para salud.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-4))

Un matiz: la automatización no es una sola cosa. Parasuraman, Sheridan y Wickens (2000) la separaron en cuatro etapas con niveles propios: **adquirir información** (leer la agenda), **analizarla** (filtrar horarios por servicio y reglas), **seleccionar una decisión** (elegir uno) y **ejecutar** (agendar). El asistente de este capítulo automatiza las tres primeras como sugerencia y deja la cuarta a la persona (nivel 5). Si agendara sola tras avisar «Se agendará en 8 s · Cancelar», sería el nivel 6, porque la persona veta antes de ejecutar; «Deshacer» después de ejecutar es del nivel 7, con reversibilidad.

¿Cómo se elige el nivel? Con dos preguntas: ¿qué tan caro es el error y qué tan reversible? Agendar es barato de deshacer (se cancela sin cargo hasta 24 h antes): niveles 5 o 6. Cancelar con menos de 24 h cuesta la mitad de la cita: nivel 4 o 5 con confirmación explícita. Reagendar a todos los pacientes de un médico sin preguntar a nadie sería nivel 10 en una decisión sobre la salud de personas: no.

Subir el nivel tiene un precio humano que viene de la ergonomía. En 1983, Lisanne Bainbridge lo llamó las **ironías de la automatización** (*ironies of automation*): cuanto más automático el sistema, menos práctica tiene la persona y más difícil le resulta intervenir justo cuando el sistema falla. La persona sale del circuito (*out of the loop*), se vuelve complaciente y pierde la destreza. Si Rebeca deja de mirar la agenda porque el asistente siempre acierta, el día que falla no sabrá qué estaba bien. Y Ben Shneiderman (2020) añade que alta automatización y alto control humano no son extremos opuestos: se pueden tener los dos a la vez, que es justo lo que logra «sugerir, aceptar y deshacer».

## Confianza calibrada: ni ciega ni nula frente a un sistema probabilístico

> **Imagínalo así.** Una báscula que siempre marca 70 kg inspira una confianza total y no vale nada. Otra que acierta, pero a la que nadie cree porque una vez marcó mal, también es inútil. Confiar bien es confiar tanto como el aparato lo merece.

John Lee y Katrina See (2004) definen la **confianza** (*trust*) en la automatización como la actitud de que un agente ayudará a lograr una meta cuando hay incertidumbre, y la **calibración** (*calibration*) como la correspondencia entre esa confianza y la capacidad real del sistema. Parasuraman y Riley (1997) nombraron cuatro modos de usarla: **uso** (*use*) acertado, **mal uso** (*misuse*) cuando se confía de más, **desuso** (*disuse*) cuando se desprecia lo que sirve y **abuso** (*abuse*) cuando quienes diseñan automatizan sin pensar en sus consecuencias para la persona. El mal uso tiene nombre propio: el **sesgo de automatización** (*automation bias*), seguir lo que sugiere la máquina aunque haya señales de que está mal. Y el desuso tiene su correlato: tras ver un error, la gente suele desconfiar de un algoritmo más que de una persona que se equivoca igual (Dietvorst y colegas, 2015, *algorithm aversion*).

Con sistemas probabilísticos el problema se agrava. Un programa tradicional falla siempre igual; un modelo de lenguaje (*language model*, programa que predice texto) o un recomendador falla distinto cada vez y lo dice con frases fluidas que suenan seguras ([Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/02-probabilistico-y-determinista.html) explica por qué). La fluidez no es evidencia.

Calibrar no es un acto de fe: es una cuenta. Sea $C_{err}$ lo que cuesta aceptar una sugerencia equivocada y $C_{rev}$ lo que cuesta revisarla. Si el asistente acierta con probabilidad $p$, aceptar sin revisar cuesta en promedio $(1 - p)\,C_{err}$ por sugerencia y revisar siempre cuesta $C_{rev}$. Conviene aceptar sin revisar solo cuando $(1 - p)\,C_{err} < C_{rev}$, es decir, a partir de

$$
p^{*} = 1 - \frac{C_{rev}}{C_{err}}
$$

Con los costos del laboratorio (revisar 8 s, equivocarse 120 s: la recepción llama y reagenda), $p^{*} = 1 - 8/120 = 93{,}3\,\%$. Un asistente que acierta el 90 % sigue pidiendo que lo revises, aunque se vea muy bueno.

*Diagrama: **Cuándo conviene revisar y cuándo aceptar.** Costo esperado por sugerencia según la precisión del asistente: aceptar todo (línea naranja, baja con la precisión) frente a revisar todo (azul, plana en 8 s, o 3 s si el asistente explica por qué). Se cruzan en 93,3 % (y en 97,5 % con explicación fiel). A la izquierda conviene revisar; a la derecha, aceptar. Los costos son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-5))

La cuenta tiene dos palancas para el diseñador. Una es **bajar $C_{rev}$**: poner el pedido junto a la sugerencia, las horas ocupadas, el horario de la clínica, de modo que comprobar lleve segundos. La otra es **mostrar la incertidumbre**: si la seguridad que muestra el asistente está **calibrada** (cuando dice «alta» acierta casi siempre y cuando dice «baja» suele fallar), la persona revisa solo las dudosas. Una seguridad que siempre dice «alta» es peor que ninguna, porque entrena a aceptar. En el laboratorio tú eres el sujeto.

> **Laboratorio interactivo: Calibrar la confianza: un asistente sugiere horarios con distinta precisión y tú decides cuándo aceptar; mira tu curva de dependencia**
>
> Empieza con el 70 %, sin seguridad ni explicación, y juega un bloque de 10 sugerencias: acepta o revisa cada una, comprobando el pedido contra la sugerencia. Cuando termina, la gráfica pone un punto: arriba de la diagonal aceptaste más de lo que acierta el asistente (sobreconfianza), abajo, menos (desconfianza). Juega otro bloque con el 50 %, con el 90 % y con el 100 %. Después activa la seguridad calibrada y la explicación fiel y repite el 70 %: en el primer bloque, quien acepta solo las que dicen «alta» gasta unos 12 s, frente a 30 s de revisar todo (80 s sin explicación); a veces una «alta» falla. Cambia a «Siempre alta» y a la explicación engañosa para ver cómo se te cuelan los errores. Si no quieres jugar los bloques, «Usar datos de ejemplo» llena la gráfica con un lector que acepta casi todo.
>
> Cada sugerencia tiene el pedido, el horario de la clínica y las horas ocupadas: puedes comprobarla tú. Revisar cuesta 8 s (3 s si el asistente explica por qué), aceptar una sugerencia errónea cuesta 120 s (la recepción llama y reagenda) y aceptar una buena no cuesta nada. Con esos costos, conviene aceptar sin revisar solo si el asistente acierta más del 93,3 % de las veces (1 − 8/120). Los errores y su orden salen de una semilla fija: es una simulación, no una cita real.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-lab-2

## Explicar lo que hizo la IA y dejar corregirlo

> **Imagínalo así.** Un taxista que desvía la ruta sin decir nada pone nervioso; el que dice «hay un accidente, voy por la costanera; si prefiere, vuelvo» baja la tensión, aunque el trayecto sea el mismo. Explicar y dejar corregir cambian lo que la persona puede hacer con lo que hizo el sistema.

Las **directrices para la interacción humano-IA** (*guidelines for human-AI interaction*) que Saleema Amershi y su equipo de Microsoft publicaron en 2019, después de revisar décadas de trabajo, incluyen tres que cubren este apartado: aclarar *qué tan bien* puede hacer lo que hace el sistema, aclarar *por qué* hizo lo que hizo y permitir *corregirlo* con poco esfuerzo. Con eso se arma el patrón del rediseño B:

*Diagrama: **Explicar y dejar corregir.** A la izquierda, la app actual (A): «Error 409» en gris, sin decir qué pasó (problema 7). A la derecha, el rediseño con asistente (B): ① dice qué hizo, ② cuánta seguridad tiene, ③ por qué, y ④ cómo cambiar el horario o deshacer durante unos segundos. Las cuatro notas del centro dicen cómo hacerlo.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-6))

**Qué hizo.** En palabras de la persona y con el resultado completo: «Te agendé la consulta general el martes 14, de 9:30 a 10:00». No «Transacción exitosa». Y si falla, qué pasó y qué sigue: no «Error 409», sino «Ese horario se acaba de tomar; tengo a las 9:00 y a las 10:00».

**Por qué.** Una explicación sirve si la persona la puede *comprobar*: «Es el primer horario libre del martes por la mañana y respeta las 2 horas de anticipación». En las IA generativas hay un peligro: la explicación que el modelo escribe puede ser una racionalización que no refleja cómo llegó a la respuesta (Turpin y colegas, 2023). Lo seguro es explicar con hechos que el sistema verificó por reglas (día, franja, hora libre). Y hay que probarla: Bansal y colegas (2021) encontraron que las explicaciones de una IA subieron cuánto la gente aceptaba sus recomendaciones, estuvieran bien o mal. En el laboratorio, la «explicación engañosa» (todo con ✓) hace lo mismo.

**Cómo corregirlo.** Que la corrección cueste menos que el error: «Cambiar horario» en un toque, sin volver a escribir el servicio ni el día; «Deshacer» durante unos segundos (el de B); y por voz, «no, el miércoles» que corrige solo el día. Que cada corrección sirva de señal para mejorar, sin pedir que la persona la repita. Y que la explicación no abrume: se muestra bajo «¿Por qué este horario?», solo si se pide (**divulgación progresiva**, *progressive disclosure*).

## Evaluar interfaces con IA: tareas, errores del modelo y del humano

Evaluar un asistente son dos evaluaciones. La primera mide el **modelo solo**: sobre un conjunto de frases de prueba, qué fracción de intenciones entiende, qué WER tiene y en qué tipo de error falla (el día equivocado pesa más que una hora corrida 30 minutos). La segunda mide al **equipo persona más modelo**: qué aceptan y qué corrigen las personas, cuánto tardan, cuánto confían. Una no reemplaza a la otra: el mejor modelo con una persona que acepta todo da lo mismo que el modelo solo.

Un buen modelo no sirve a todos por igual. Koenecke y colegas (2020) midieron en cinco sistemas comerciales una tasa de error de palabras casi el doble para hablantes negros que para blancos. Un conjunto de prueba con solo voces jóvenes y sin ruido oculta el problema que más afecta a don Aurelio, a quien tiene otro acento o a quien habla con pausas largas. Hay que probar por grupos y con las voces de quienes usarán la app, con frases y datos inventados, nunca con grabaciones de salud reales.

Para la segunda evaluación se reutiliza lo del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html): las tareas T1, T2 y T3 con un asistente, el éxito, el tiempo y el SUS (*System Usability Scale*, escala de usabilidad del sistema). Se agregan medidas propias de la IA: turnos hasta completar, tasa de pase a una persona y, sobre todo, una **matriz persona por modelo** con cuatro resultados posibles.

*Diagrama: **El equipo persona más modelo, en cuatro resultados.** De 100 sugerencias de un asistente que acierta el 80 %, la persona del ejemplo acepta casi todo: 72 aciertos aceptados, 8 revisiones que no hacían falta, 12 errores aceptados (el peor caso) y 8 errores atrapados. A la derecha, el costo medio por sugerencia: aceptar todo 24 s, el equipo 15,7 s, revisar todo 8 s.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html#13-diagrama-7))

Mirar solo uno de los cuatro engaña. El error aceptado es el que más cuesta y el menos visible en un informe de «precisión»; la revisión inútil es el costo escondido de la desconfianza. Con los números de la figura terminan bien 88 de 100 citas (80 con el asistente solo), pero cada sugerencia cuesta 15,7 s cuando, con una precisión de 80 %, bastaba revisar todas a 8 s: la persona no usa lo que el asistente sabe de sus fallos. Es un resultado frecuente: una revisión de más de cien estudios (Vaccaro, Almaatouq y Malone, 2024) encontró que, en promedio, las combinaciones de personas e IA rindieron menos que lo mejor de cada una por separado, sobre todo al decidir entre opciones.

Dos técnicas ayudan en una prueba: **sembrar errores** con una tasa conocida, para medir la dependencia sin esperar a que el modelo falle solo (es el laboratorio 13-2), y **repetir** cada tarea, porque un modelo probabilístico no responde siempre igual, con los métodos del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html). Evaluar el modelo en sí (conjuntos de prueba, métricas, jueces) está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html).

### Práctica (en la terminal): Arma la matriz persona por modelo con los números de un bloque

Vas a guardar un programa de Python de unas veinte líneas en `equipo.py`. Con los cuatro números de un bloque tuyo del laboratorio 13-2 (aceptadas buenas y malas, revisadas buenas y malas), calcula qué tan bueno es el equipo y compáralo con aceptar todo y con revisar todo. Solo usa la biblioteca estándar.

```
# equipo.py: la matriz persona x modelo con los números de un bloque
aceptadas_buenas, revisadas_buenas = 14, 2
aceptadas_malas, revisadas_malas = 3, 1
C_ERR, C_REV = 120, 8

n = aceptadas_buenas + revisadas_buenas + aceptadas_malas + revisadas_malas
buenas = aceptadas_buenas + revisadas_buenas
precision = buenas / n
terminan_bien = aceptadas_buenas + revisadas_buenas + revisadas_malas
costo_equipo = (aceptadas_malas * C_ERR + (revisadas_buenas + revisadas_malas) * C_REV) / n
costo_aceptar_todo = (n - buenas) * C_ERR / n
costo_revisar_todo = C_REV
umbral = 1 - C_REV / C_ERR

print(f"precisión del asistente: {precision:.1%}")
print(f"terminan bien: {terminan_bien} de {n} ({terminan_bien / n:.1%}); el asistente solo: {buenas} de {n}")
print(f"costo por sugerencia: equipo {costo_equipo:.2f} s, aceptar todo {costo_aceptar_todo:.2f} s, revisar todo {costo_revisar_todo:.2f} s")
print(f"conviene aceptar sin revisar desde {umbral:.1%} de precisión")
```

```
# Windows (PowerShell)
python equipo.py

# macOS y Linux
python3 equipo.py
```

1. Ejecútalo tal cual, con los números de ejemplo.
2. Cambia las cuatro cifras por las de tu último bloque y vuelve a ejecutar. El resumen del laboratorio dice cuántas aceptaste, cuántas de ellas tenían un error, cuántas revisaste y cuántas de esas estaban bien; el resto sale de restar.
3. Sube `C_ERR` a 300 y baja `C_REV` a 3, y observa cómo se mueve el umbral.

**Qué observar:** con los números de ejemplo el asistente acierta el 80 %, terminan bien 17 de 20 (85 %) y el equipo cuesta 19,20 s por sugerencia, contra 24,00 de aceptar todo y 8,00 de revisar todo; el umbral es 93,3 %. Con tus datos, mira si tu equipo costó menos que revisar todo: si no, estás gastando más de lo que ahorras. Las cifras son aritmética exacta y salen iguales en cualquier sistema.

## Construir la interfaz conversacional está en Aplicaciones con IA

Este curso dice **cómo debe comportarse** una interfaz con voz o IA para que las personas la usen bien: turnos, reparación, nivel de automatización, confianza, explicación y evaluación. Cómo se **construye** (canales, sesiones, transcripción y síntesis de voz con poca latencia, memoria, herramientas) es de otro curso: [Aplicaciones con IA, capítulo 6, «Interfaces conversacionales»](https://aaramirez.github.io/aplicaciones-con-ia/06-interfaces-conversacionales.html), que recorre las cuatro etapas de la interfaz, de la **experiencia de usuario** (*user experience*, UX) de siempre a la **experiencia agéntica** (*agentic experience*, AX), en la que la persona delega objetivos y el sistema actúa. En esa escalera, lo que acabas de ver en este capítulo es lo que decide, en cada etapa, cuánto control conserva la persona.

### Volver a la app de citas: el cierre del curso

El curso empezó con una queja: alguien no encuentra «Cancelar», otro agenda el día equivocado, una tercera abandona el registro. De 1.000 personas que abren «Agendar» en la app actual (A), 380 terminan con una cita (38 %) y el mayor abandono, 36 %, está en el registro de 12 campos. El rediseño (B) y sus dos funciones nuevas cierran ese ciclo con lo que aportó cada capítulo:

- Entender a quien pide la cita, y no a quien uno imagina ([capítulo 1](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html) y [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html)): Paola, don Aurelio y Rebeca nacen de ahí ([capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html)).
- Ver, recordar y apuntar ([capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html) y [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)): «Cancelar» pasa de 0,805 s a 0,407 s según Fitts, tres tarjetas en lugar de 12 opciones bajan de 0,755 s a 0,500 s según Hick-Hyman, y agendar baja de 24,75 s a 10,55 s según el KLM (*Keystroke-Level Model*, modelo a nivel de pulsaciones).
- Decidir con evidencia ([capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html), [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html) y [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html)): el SUS medio sube de 52,5 en A a 81,5 en B, y la cuadrícula del calendario gana a la lista con $t(38) = 2{,}668$.
- Que sirva a todos ([capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html)) y que, cuando entra una IA, la persona siga al mando: este capítulo.

El ciclo de la norma ISO (*International Organization for Standardization*) 9241-210 ([capítulo 1](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html)) no termina: B también se observa, se mide y se vuelve a diseñar.

> **En la práctica.** **Dónde vive esto hoy.** Los menús telefónicos de reconocimiento de voz (*IVR*, *interactive voice response*) son el ejemplo más antiguo de árbol de diálogo con reparación escalonada; los asistentes de teléfono y de bocinas (Siri, Alexa, Asistente de Google) hacen lo mismo con iniciativa mixta; y los asistentes de chat con modelos de lenguaje cambiaron la entrada, no los problemas de este capítulo. En la web, la **Web Speech API** (*Application Programming Interface*, la forma en que un programa pide servicios a otro) permite síntesis de voz en el navegador y, en varios navegadores, su reconocimiento se hace en un servidor del fabricante: conviene saberlo antes de usarla con datos de salud. Las directrices de Amershi y la guía **People + AI** de Google (*PAIR*, *People + AI Research*) son listas de verificación públicas.

## La idea clave

Una interfaz de voz o con IA quita lo que la pantalla daba gratis (lo que se puede hacer, el estado, un lugar donde volver a mirar) y agrega un sistema que se equivoca con seguridad. Por eso se diseña como una conversación que coopera: turnos cortos, una sola pregunta, reparación por escalones y una salida siempre abierta. El nivel de automatización se elige por lo que cuesta equivocarse y por lo fácil que es deshacer, y la confianza se calibra con una cuenta: se acepta sin revisar solo cuando la precisión supera $1 - C_{rev}/C_{err}$. Para que la persona pueda calibrar, el sistema le dice qué hizo, qué tan seguro está y por qué, y le deja corregir en un toque. Y se evalúa al equipo, no solo al modelo. Un sistema que se equivoca debe mostrar su incertidumbre y dejar que la persona corrija.

## Pruébate

### Pruébate

- **En una interfaz de voz se leen seis horarios de 2 s cada uno. Cuando empieza el sexto, ¿hace cuánto terminó el primero?**
  Respuesta: Hace 8 s: el primero ocupa de 0 a 2 s y el sexto empieza en el segundo 10.
- **Un asistente dice «¡Listo, agendada!» antes de que el sistema confirme. ¿Qué máxima de Grice rompe y qué problema de la app actual se le parece?**
  Respuesta: Calidad: afirma lo que no sabe. Se parece al problema 4 (tras «Confirmar» no hay mensaje).
- **Con ruido de 0,20 por paso y errores independientes, ¿qué fracción de las conversaciones de cuatro pasos sale bien sin reparación, y con hasta tres intentos por paso?**
  Respuesta: Sin reparación, $0{,}8^4 = 41{,}0\,\%$. Con tres intentos, $(1 - 0{,}2^3)^4 = 0{,}992^4 = 96{,}8\,\%$.
- **El asistente avisa «Se agendará en 8 s · Cancelar» y agenda si nadie cancela. ¿Qué nivel de Sheridan y Verplank es y por qué es razonable para agendar?**
  Respuesta: El nivel 6: ejecuta si la persona no la veta a tiempo, antes de ejecutar. («Deshacer» después de ejecutar sería el 7, con reversibilidad.) Es razonable porque agendar es reversible y el error se descubre rápido.
- **Revisar una sugerencia cuesta 8 s y aceptar una equivocada, 120 s. ¿Desde qué precisión conviene aceptar sin revisar, y cómo cambia si una explicación fiel baja la revisión a 3 s?**
  Respuesta: $p^{*} = 1 - 8/120 = 93{,}3\,\%$; con 3 s, $1 - 3/120 = 97{,}5\,\%$.
- **Un asistente acierta 80 de 100 sugerencias. La persona acepta 72 de las 80 buenas y 12 de las 20 malas. ¿Cuántas citas terminan bien y cuánto cuesta por sugerencia (8 s revisar, 120 s error)?**
  Respuesta: Terminan bien $72 + 8 + 8 = 88$. Cuesta $(12 \times 120 + 16 \times 8)/100 = 15{,}68$ s, más que revisar todo (8 s) y menos que aceptar todo (24 s).
- **¿Por qué una explicación de la IA puede empeorar la decisión de la persona?**
  Respuesta: Porque sube la aceptación estén bien o mal las recomendaciones (Bansal y colegas, 2021), y si es una racionalización parece evidencia y no lo es.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona por dentro un reconocedor de voz moderno y por qué se equivoca más con nombres propios y con números?
   Pista: busca «automatic speech recognition acoustic model language model end-to-end».
2. ¿Qué es un diagrama de confiabilidad (*reliability diagram*) y el error de calibración esperado de un clasificador, y cómo se usaría para comprobar si el «seguridad: alta» del asistente está calibrado?
   Pista: busca «reliability diagram expected calibration error».
3. ¿Por qué el hueco medio entre turnos es tan corto si pensar una respuesta lleva más tiempo?
   Pista: busca «turn-taking response planning during listening».
4. ¿Cómo se prepara una prueba de mago de Oz para un diálogo por voz y qué debe decirse a los participantes al terminar?
   Pista: busca «Wizard of Oz prototyping voice user interface».
5. ¿Qué técnicas existen para explicar cómo decidió un modelo, como la atribución de características?
   Pista: busca «explainable AI post-hoc explanations faithfulness».

## Para saber más

### Para saber más

- [Ben Shneiderman, «Human-Centered Artificial Intelligence: Reliable, Safe & Trustworthy» (2020)](https://arxiv.org/abs/2002.04087) · alta automatización y alto control humano, en inglés
- [Bansal y colegas, «Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance» (2021)](https://arxiv.org/abs/2006.14779) · explicaciones que suben la aceptación, en inglés
- [Vaccaro, Almaatouq y Malone, «When combinations of humans and AI are useful» (2024)](https://www.nature.com/articles/s41562-024-02024-1) · el metaanálisis, en inglés
- [Turpin y colegas, «Language Models Don't Always Say What They Think» (2023)](https://arxiv.org/abs/2305.04388) · explicaciones que no reflejan cómo decidió el modelo, en inglés
