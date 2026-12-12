---
titulo: "Del problema al prototipo"
curso: "Interacción humano-computador"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del problema al prototipo

*Con nueve entrevistas y un embudo, el equipo de la clínica ya sabe mucho y todavía no puede dibujar nada: tiene cuarenta notas sueltas, tres tipos de personas y 620 pacientes de cada 1.000 que se pierden en algún paso. Este capítulo convierte ese montón en un problema bien planteado y en algo que se pueda probar el lunes. Primero se resumen las notas en tres protopersonas (Paola, don Aurelio y Rebeca), se cuenta qué quiere cada una y se dibuja su recorrido sobre el embudo. Después se abren muchas ideas, se cierran en una y se prueba con un prototipo tan barato como la pregunta que hay que contestar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Personas basadas en datos, no en estereotipos

El [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html) terminó con 40 notas, seis temas y una sospecha: no son nueve voces, son tres grupos. Quien pide una cita para su hijo desde un bus habla de registros y de botones; quien tiene setenta años habla de fechas y de letra; quien atiende el teléfono habla de quejas. Ahora hay que darle a cada grupo una forma que el equipo pueda tener en la cabeza mientras diseña.

> **Imagínalo así.** Un sastre no corta un traje para «el cliente promedio»: toma las medidas de una persona concreta. Si lo hiciera con el promedio de cien clientes, el traje no le quedaría bien a ninguno. Una **persona** (*persona*) de diseño es la medida de un grupo de usuarios hecha con datos de verdad: alguien con nombre, un contexto y una meta, que sirve para preguntar «¿le serviría esto a ella?».

Una **persona** es un personaje ficticio y concreto que resume un grupo de usuarios reales: su contexto, sus metas y sus frustraciones. Alan Cooper la propuso en *The Inmates Are Running the Asylum* (1999) para que un equipo dejara de diseñar para «el usuario», un personaje que se estira hasta justificar lo que a cada quien le conviene, y diseñara para alguien específico. No es un paciente real: es un artefacto de diseño, y por eso en este curso siempre se llama «la persona Paola».

El riesgo de las personas es hacerlas mal, y los errores se repiten. El primero es el **estereotipo**: la foto de stock, el pasatiempo inventado, la frase simpática. Chapman y Milham («The Personas' New Clothes», 2006) cuestionaron que muchas personas se apoyen en poco más que la intuición del equipo. El segundo es el **promedio**: Todd Rose cuenta, en *The End of Average*, que en 1950 la Fuerza Aérea de EE. UU. (en un estudio del teniente Gilbert Daniels) midió a 4.063 pilotos en diez dimensiones para diseñar una cabina «para el piloto medio», y que ninguno quedó en el tramo central en las diez a la vez. En la clínica pasa igual: la edad promedio de los pacientes es 41,6 años y esa edad no corresponde a nadie del mostrador. Una persona no es la media; es un caso típico de un grupo con comportamientos parecidos.

Una persona **basada en datos** pasa tres pruebas:

- **Trazabilidad.** Cada atributo se puede rastrear a notas concretas. Si «le cuesta la fecha escrita a mano» no sale de ninguna entrevista, se borra.
- **Utilidad para decidir.** Solo entran los datos que cambiarían el diseño: el dispositivo, el momento, la meta, las frustraciones. Que Paola «prefiera el café con leche» no cambia nada.
- **Pocas y con nombre.** Tres personas se recuerdan y se discuten; veinte, no. Se elige una o dos como centro del diseño: el diseño que sirve de verdad a un caso concreto suele servir bien a los demás.

Las tres personas del curso son **protopersonas** (*proto-personas*). El término viene de *Lean UX* (Gothelf y Seiden, 2013), donde suele designar personas armadas con las suposiciones del equipo, para empezar. Aquí se conserva la humildad del nombre pero con una base mejor: nueve entrevistas, que son pocas para afirmar cuántos pacientes son como Paola y suficientes para dibujar quién podría serlo. Quedan como hipótesis hasta que una encuesta (capítulo 5) o la analítica las confirmen o las corrijan.

*Diagrama: **Las tres protopersonas, con su rastro en las entrevistas.** Paola (34 años, madre que pide citas para su hijo desde el teléfono, en el bus y con una mano) viene de las personas entrevistadas E1, E2 y E5 y de 14 notas; don Aurelio (71 años, jubilado, con controles de presión cada mes y una tableta con letra grande) viene de las personas entrevistadas E3, E4 y E6 y de 13 notas; Rebeca (recepcionista, resume a las dos que atienden el teléfono) viene de las personas entrevistadas E8 y E9 y de 9 notas. Cada tarjeta lleva su meta, sus frustraciones con el número del problema de la lista del curso y una cita textual del estudio. La persona entrevistada E7 (58 años, 4 notas) queda fuera, como caso intermedio.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-1))

Las edades de Paola y de don Aurelio son la media de sus grupos (31, 34 y 37 años; 68, 75 y 71), no la de nadie. La tabla muestra de dónde sale cada persona y qué temas del capítulo 5 pesan para cada una:

| Persona | Personas entrevistadas | Notas | Los temas que más pesan |
|---|---|---|---|
| Paola | E1, E2 y E5 | 14 | Registro largo (3), cancelar (3), leer y tocar (3) |
| Don Aurelio | E3, E4 y E6 | 13 | La fecha escrita a mano (3), leer y tocar (3) |
| Rebeca | E8 y E9 | 9 | Llamar a la clínica como plan B (4) |
| (caso intermedio) | E7 | 4 | Registro, cancelar, ¿quedó agendada?, leer |

Dos decisiones de diseño. Primera: el rediseño se diseña **primero para Paola y don Aurelio**, que son los dos extremos de apuro y de destreza con el teléfono; si funciona para quien va de pie con una mano y para quien lee con lentes y no confía en la tecnología, funciona para casi todos. Segunda: **Rebeca es el termómetro**: si ella tiene que explicar la pantalla a un paciente, algo falló. Las tareas del curso se reparten así: T1, «agendar una consulta general para el próximo martes en la mañana», es la tarea de Paola y de don Aurelio (que en su caso es un control); T2, «cancelar la cita del jueves», es la que más llega a Rebeca por teléfono; T3, «cambiar la cita a otro día», es de las tres.

## Escenarios y trabajos por hacer (*jobs to be done*)

Una persona dice *quién*. Falta *cuándo*, *dónde* y *para qué*. Un **escenario** (*scenario*) es una historia breve donde una persona, en un contexto concreto, intenta lograr una meta; John Carroll lo llevó al diseño de interacción en *Scenario-Based Design* (1995). Se escribe en prosa, con detalles que pesan para el diseño (la mano ocupada, la hora, la luz), y sirve de guion para el prototipo y de lista de pruebas después. El de Paola, que es T1:

> Es jueves 9 de abril, 07:40. Paola va de pie en el bus, con su hijo de seis años de la mano y el teléfono en la otra. Se acuerda de que el niño necesita una consulta general y quiere dejarla para el próximo martes en la mañana, antes de que la semana se le llene. Tiene doce minutos de viaje. Abre la app de la clínica.

De ese párrafo salen requisitos que ninguna lista de funciones había pedido: se debe poder hacer con **una mano** (alcance del pulgar), **sin registro previo largo** (el viaje se acaba), y con **respuesta inmediata** de que quedó (si el bus la deja a mitad, no puede esperar un correo). El de don Aurelio también es de T1: es la última semana del mes y toca el control de la presión; sentado en la sala, con la tableta apoyada y los lentes de lectura puestos, busca el día. Y el de Rebeca es de T2: un jueves a las 11:30, con fila en el mostrador, suena el teléfono y un paciente quiere cancelar la cita de esa misma mañana; ella tiene que explicarle que, con menos de 24 horas, se cobra la mitad, y la app no lo dice en ninguna parte.

Un escenario no es lo mismo que otros artefactos con los que se confunde. Un **caso de uso** (*use case*) describe pasos del sistema, no de la persona; una **historia de usuario** (*user story*, «como X quiero Y para Z») es una unidad de trabajo para el equipo de desarrollo (se explica en [Desarrollo de aplicaciones](https://aaramirez.github.io/desarrollo-de-aplicaciones/02-requisitos.html)); el escenario es la historia humana de la que salen las dos.

Los **trabajos por hacer** (*jobs to be done*, JTBD) agregan una idea más: la gente «contrata» un producto para hacer un trabajo en su vida, y el trabajo es el mismo aunque cambie el producto. Clayton Christensen y sus coautores (*Competing Against Luck*, 2016) lo popularizaron en la gestión de productos; en diseño interesa porque saca la mirada de la interfaz. Paola no quiere «usar una app de citas»: quiere que su hijo tenga cita sin perder la mañana de trabajo, y si una llamada lo logra mejor, llamará. La fórmula habitual tiene tres partes:

> **Cuando** [situación], **quiero** [motivación], **para** [resultado esperado].

- Paola: «Cuando mi hijo necesita una consulta y voy en el bus, quiero conseguir hora para el martes con una mano, para no perder la mañana de trabajo».
- Don Aurelio: «Cuando se acerca mi control del mes, quiero ver el día escrito con letra grande, para llegar el día correcto sin tener que llamar».
- Rebeca: «Cuando alguien llama porque no pudo cancelar, quiero resolverlo en menos de un minuto, para que la fila del mostrador no crezca».

Una consecuencia útil de pensar en trabajos: la competencia no es otra app. Para don Aurelio el competidor es llamar a la señorita, que le funciona bien. Y por eso el cambio a la app se frena por cuatro fuerzas que se estudian en JTBD (el modelo se atribuye a Bob Moesta y Chris Spiek): el **empuje** (*push*) de la situación actual, la **atracción** (*pull*) de la solución nueva, la **ansiedad** (*anxiety*) ante lo desconocido y el **hábito** (*habit*) de lo de siempre. El rediseño solo gana si empuje y atracción superan a ansiedad y hábito.

*Diagrama: **Las cuatro fuerzas del cambio, con don Aurelio.** Un paciente que hoy llama y podría pedir cita en la app. A la izquierda, lo que lo impulsa: el empuje (el teléfono de la clínica casi siempre está ocupado) y la atracción (ver el día escrito, no depender de nadie). A la derecha, lo que lo frena: la ansiedad («¿y si me equivoco y pierdo la cita?») y el hábito («llamo a la señorita y ya»). En el centro, el trabajo: llegar el día correcto a su control sin tener que llamar. Debajo, qué le toca hacer al diseño: bajar la ansiedad (confirmación clara con el día en letras, «Deshacer») y respetar el hábito (la recepción sigue atendiendo).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-2))

## El mapa del recorrido: pasos, emociones y puntos de dolor

Un escenario es una historia; un **mapa del recorrido** (*journey map*) la dibuja de punta a punta, paso a paso, con tres capas: lo que la persona **hace**, lo que **siente** (una curva que sube y baja) y dónde están los **puntos de dolor** (*pain points*, los momentos en que se frustra o abandona). Abajo, las **oportunidades**: ideas o preguntas de diseño que cada dolor abre. Kalbach (*Mapping Experiences*, 2016) lo describe en detalle; hay parientes más ricos, como el **mapa de empatía** (*empathy map*, un cuadro con lo que la persona dice, piensa, hace y siente) y el **plano de servicio** (*service blueprint*), que agrega lo que pasa del lado de la organización.

El mapa de la clínica tiene una particularidad que lo hace más fuerte: se puede **montar sobre el embudo de la analítica** del capítulo 5. Las emociones salen de las entrevistas (cualitativo, *por qué*) y las pérdidas de la analítica (cuantitativo, *cuánto*): el mapa dice dónde se encuentran. Los siete pasos de pedir una cita en la app actual (A) son: abrir «Agendar», llenar el registro, elegir el servicio, elegir fecha y hora, confirmar, saber que la cita quedó y, a veces, cancelarla o cambiarla.

*Diagrama: **El mapa del recorrido de Paola sobre el embudo de A.** Siete columnas, de «Abre Agendar» a «Cancela o cambia». Arriba, la curva de emoción de Paola (de −2, muy mal, a +2, muy bien) con los dos momentos de más dolor marcados: el registro y el «¿quedó?» posterior a confirmar. Debajo, el embudo: cuántos de cada 1.000 se pierden en cada paso (360 en el registro, 80, 90, 60 y 30; el último paso no tiene datos de analítica). Después, los puntos de dolor con el número del problema de la lista, y abajo la oportunidad de diseño de cada columna. El registro concentra 360 de las 620 pérdidas: 58,1 %.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-3))

Mirar el mapa con las dos capas cambia lo que el equipo cree. El paso 6 (saber si la cita quedó) pierde solo 30 personas en el embudo, el número más bajo, y sin embargo es de los dos que más le duelen a Paola: el dolor no es solo de quien abandona, también es de quien termina con ansiedad y llama después para confirmar, como hizo la persona entrevistada 3 (E3). Y el paso 7 (cancelar o cambiar) no tiene número en el embudo, porque la analítica de «Agendar» no lo mide, y es uno de los que más duelen a don Aurelio y a Rebeca (problemas 1 y 8). **Una capa sola engaña**: el embudo calla lo que no mide, y las emociones no dicen cuánta gente es. Para convertir cada dolor en trabajo, se reescribe como pregunta abierta con la fórmula «¿cómo podríamos…?» (*how might we…?*): «¿cómo podríamos dejar ver los horarios antes de pedir los datos?» abre muchas soluciones; «hacer un registro más corto» abre una.

> **Laboratorio interactivo: Mapa del recorrido de la cita: marca los momentos de dolor y mira qué oportunidades salen de cada uno**
>
> Elige una persona y mira su curva de emoción sobre los siete pasos. Marca con un clic los pasos que tú crees que son puntos de dolor y compáralos con los de las entrevistas. La lectura dice cuántas de las 620 personas que se pierden en el embudo caen en los pasos que marcaste y qué preguntas «¿cómo podríamos…?» salen de ellos. Cambia de persona: los dolores no son los mismos.
>
> Las curvas resumen las notas de las entrevistas del capítulo 5 (de −2, muy mal, a +2, muy bien); las pérdidas son las del embudo de la app actual (A) en un mes. Se considera punto de dolor un paso de −2. El paso 7 no tiene dato de analítica: «Agendar» no mide lo que pasa después de la cita.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-lab-1

### Práctica (en la terminal): Calcula dónde se pierde la gente en el embudo de la app actual

Hace falta Python 3 (comprueba con `python --version`; en macOS y Linux suele ser `python3`). Guarda el programa como `embudo.py`; usa solo la biblioteca estándar. Las cifras son las de un mes de la app actual (A).

```
pasos = ["Abre Agendar", "Registro", "Servicio", "Fecha y hora", "Confirma", "Cita creada"]
n = [1000, 640, 560, 470, 410, 380]
total = n[0] - n[-1]
for i in range(1, len(n)):
    perdidos = n[i - 1] - n[i]
    print(f"{pasos[i]:<14} pasa {n[i] / n[i - 1]:6.1%}  pierde {perdidos:>3}  ({perdidos / total:5.1%} de las pérdidas)")
print("conversión total:", f"{n[-1] / n[0]:.1%}")

tasas = [n[i] / n[i - 1] for i in range(1, len(n))]
for paso, nueva in (("Registro", 0.90), ("Fecha y hora", 0.95)):
    t = list(tasas)
    t[pasos.index(paso) - 1] = nueva
    citas = n[0]
    for x in t:
        citas *= x
    print(f"si {paso} pasara {nueva:.0%}: {citas:.0f} citas de 1000")
```

```
# Windows (PowerShell)
python embudo.py

# macOS y Linux
python3 embudo.py
```

1. Anota qué paso pierde más gente y qué fracción de todas las pérdidas es.
2. Cambia en la última parte las tasas hipotéticas (0.90 y 0.95) por otras, o prueba con otro paso, por ejemplo `"Confirma"`.
3. Compara cuánto gana la conversión al mejorar el registro frente a mejorar la fecha.

**Qué observar:** el registro pasa 64,0 % y pierde 360, el 58,1 % de las pérdidas; los otros cuatro pasos pierden 80, 90, 60 y 30. La conversión total es 38,0 %. Si el registro pasara al 90 % y lo demás quedara igual, saldrían 534 citas de 1.000 (53,4 %); si en cambio mejorara la fecha hasta el 95 %, 430 (43,0 %). La conversión total es el producto de las tasas de cada paso, así que mejorar el peor paso rinde lo más. Es una cuenta de «qué pasaría si» y no una predicción: el capítulo 10 explica cómo comprobarlo con una prueba A/B.

## Divergir y converger: el doble diamante

Con el problema a la vista, la tentación es saltar a «la pantalla». El **doble diamante** (*double diamond*) es el mapa que lo evita. Lo difundió el Design Council del Reino Unido en 2005, a partir de un modelo de divergencia y convergencia de Béla Bánáthy. Son dos diamantes seguidos: en cada uno el equipo **diverge** (abre opciones, explora, junta) y después **converge** (elige, resume, decide).

El primer diamante es del **problema**: **descubrir** (*discover*, investigar a las personas, capítulo 5) y **definir** (*define*, resumir en personas, escenarios y un enunciado del problema). El segundo es de la **solución**: **desarrollar** (*develop*, dibujar y probar muchas ideas) y **entregar** (*deliver*, afinar y probar la elegida). Es la misma idea del ciclo de la norma ISO (*International Organization for Standardization*, organización internacional de normalización) 9241-210 del [capítulo 1](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html), vista como formas: entender el contexto y especificar los requisitos son el primer diamante; diseñar y evaluar, el segundo.

*Diagrama: **El doble diamante, con lo que produce la clínica en cada paso.** Primer diamante (el problema correcto): descubrir abre con 9 entrevistas y 40 notas; definir cierra con 3 protopersonas, el mapa del recorrido y un enunciado. Segundo diamante (la solución correcta): desarrollar abre con ocho bocetos por persona y varios prototipos baratos; entregar cierra en un prototipo, que se evalúa (capítulos 8 a 10), y se afina. Debajo, los métodos de cada paso y la pregunta que lo guía. Una flecha punteada vuelve de entregar a descubrir: lo que se aprende al probar reabre el problema.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-4))

Lo valioso es la forma. **Divergir antes de converger**: un equipo que elige la primera idea no sabe qué descartó. **Dos cierres, no uno**: se decide primero *qué problema* resolver y solo después *cómo*. Los dos errores clásicos son saltarse el primer cierre (construir bien lo que no se necesitaba, porque nadie definió el problema) y saltarse el segundo (quedarse con la primera solución que se dibujó). La investigación del capítulo 5 es de tipo **generativo** (*generative*): busca problemas y oportunidades, mientras que las pruebas de los capítulos 8 a 10 son de tipo **evaluativo** (*evaluative*): miden si una solución funciona.

El cierre del primer diamante es un enunciado del problema en forma de pregunta abierta, para el proyecto de la clínica:

> ¿Cómo podríamos lograr que Paola consiga hora para el martes antes de bajarse del bus, que don Aurelio vea el día escrito y llegue sin llamar, y que Rebeca no tenga que explicar la pantalla?

## Bocetos y guiones gráficos: muchas ideas baratas

El segundo diamante abre con cantidad. Un **boceto** (*sketch*) no es un dibujo bonito, es una forma de pensar con el lápiz: Bill Buxton, en *Sketching User Experiences* (2007), lo distingue del prototipo porque es rápido, barato, ambiguo y desechable, y esa ambigüedad invita a discutir. Una técnica común en los **sprints de diseño** (*design sprints*, una semana de trabajo para pasar de un problema a un prototipo probado) de Google Ventures (Knapp, Zeratsky y Kowitz, *Sprint*, 2016) son los **Crazy 8s**: se dobla una hoja en ocho cuadros y se dibujan ocho ideas distintas de una misma pantalla en ocho minutos, un minuto por idea. Obliga a pasar de la primera idea (que casi siempre es la obvia) a las siguientes, y ahí aparecen las raras y las buenas. Después se elige con **votos con puntos** (*dot voting*): cada persona del equipo reparte tres puntos adhesivos entre los bocetos, sin discutir primero.

Un boceto pone una pantalla; un **guion gráfico** (*storyboard*) pone el **recorrido**: una secuencia de viñetas con la persona, el contexto y la pantalla en cada momento, como una tira cómica. Hereda del cine y de la publicidad, y su valor está en lo que obliga a decidir: *dónde* está la persona, *qué mano* usa, *qué ve* y *qué siente* en cada cuadro. El de Paola con el rediseño B cuenta T1 en seis cuadros.

*Diagrama: **Guion gráfico de T1 con el rediseño (B), seis cuadros.** ① Paola, de pie en el bus, con el niño y el teléfono en una mano. ② El inicio: un botón grande «Pedir cita». ③ Tres tarjetas de servicio; toca «Consulta general». ④ Una tira de 7 días con el día en letras («martes 14») y las horas como botones; toca «09:30». ⑤ Registro mínimo después de elegir el horario (nombre, teléfono y fecha de nacimiento) y «Confirmar cita». ⑥ La confirmación con el día en letras, «martes 14, 09:30», y «Cancelar» visible. Debajo de cada cuadro, lo que siente Paola: de apurada a aliviada.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-5))

### Práctica (en el navegador): Haz un Crazy 8s y un guion gráfico de «pedir cita» en ocho minutos

Necesitas lápiz y una hoja (o la pizarra gratuita y sin registro de excalidraw.com, que se abre en el navegador). Tema: la pantalla de inicio de una app para pedir cita en un lugar que conozcas bien (una peluquería, un taller, un consultorio), sin usar a ninguna persona real como ejemplo. Pon un temporizador.

1. Dobla la hoja en ocho cuadros. En 8 minutos, un minuto por cuadro, dibuja **ocho versiones distintas** de la pantalla donde alguien empieza a pedir una cita. Vale cualquier cosa: no borres, no mejores; cambia de idea.
2. Elige una con tres puntos o marcas (puedes repartir los puntos entre varias). Anota por qué.
3. Con esa pantalla como primer cuadro, dibuja un guion gráfico de seis cuadros: dónde está la persona, qué toca, qué ve y cómo termina.

**Qué observar:** la primera idea casi siempre es la más parecida a lo que ya existe, y las mejores suelen estar entre la cuarta y la octava. En el guion gráfico, mira qué cuadro te costó dibujar: ahí había algo sin decidir (por ejemplo, ¿qué ve la persona cuando termina?).

## Prototipos de papel, de mago de Oz y de alta fidelidad

Un **prototipo** (*prototype*) es una versión del diseño hecha para aprender algo antes de construirlo. Lo que varía es su **fidelidad** (*fidelity*): cuánto se parece al producto final. En el extremo bajo está el **prototipo de papel** (*paper prototype*): las pantallas dibujadas a mano en hojas o tarjetas, con las partes móviles (menús, mensajes) en papeles aparte. Marc Rettig lo defendió en «Prototyping for Tiny Fingers» (1994) y Carolyn Snyder lo desarrolló en *Paper Prototyping* (2003). En la sesión, una persona hace de «computadora»: cambia las hojas según lo que toca el participante, sin explicar nada. Es barato, se corrige con una tijera y, como se ve inacabado, el participante se atreve a criticarlo, cosa difícil frente a algo que parece terminado.

> **Imagínalo así.** Un arquitecto no construye la casa para saber si la cocina es incómoda: hace un plano, después una maqueta de cartón y solo al final los muros. Cada etapa responde una pregunta distinta, y cuesta cien veces menos equivocarse en el cartón. Un prototipo es la maqueta: se construye lo mínimo para contestar la pregunta de hoy.

El **mago de Oz** (*Wizard of Oz*) es un prototipo donde el sistema es una persona escondida. El participante cree hablar con la máquina; detrás, un humano contesta. J. F. Kelley lo describió en 1984 para probar interfaces de lenguaje natural que todavía no se podían construir. Sirve para lo que sería caro programar: un asistente que sugiere horarios, un recordatorio inteligente. En la clínica, el «sistema» enviaría mensajes de recordatorio escritos a mano por Rebeca, y se vería si los pacientes los entienden y contestan, antes de pagar por automatizarlos. Se usará mucho en el [capítulo 13](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html), con voz y con inteligencia artificial. Un reparo ético: se debe avisar a los participantes, al terminar, que había una persona detrás.

*Diagrama: **Una sesión de mago de Oz.** Tres participantes: la persona, la interfaz que ve (por ejemplo, una pantalla de mensajes) y el «mago», escondido en otra sala. ① La persona escribe «Quiero una cita el martes en la mañana». ② El mensaje llega al mago, que lo lee. ③ El mago decide la respuesta, mira la agenda y la escribe. ④ La interfaz le muestra a la persona la respuesta como si fuera automática. ⑤ La persona sigue o se confunde, y un observador lo anota. Al final, se revela que había una persona y se pregunta qué esperaba del sistema. Lo que se aprende: qué dice la gente y cómo reacciona a las respuestas, antes de construir nada.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-6))

En el otro extremo está el prototipo de **alta fidelidad**: pantallas con el aspecto, los colores y las interacciones del producto, hechas en Figma, Penpot, Axure o con código, que se pueden probar en un teléfono real. Su ventaja es que responde preguntas de forma, tamaño y tiempo (¿se alcanza el botón con el pulgar?, ¿se lee el gris?); sus desventajas, el costo y que la gente comenta el color en vez del flujo. Entre medio están los **wireframes clicables**: cajas grises con zonas que llevan a otras pantallas, que prueban el recorrido sin distraer con el estilo. Es lo que hace el laboratorio siguiente, y es el punto de partida de la mayoría de equipos.

> **Laboratorio interactivo: Un prototipo de papel digital: enlaza bocetos con zonas clicables y recórrelo como lo haría un paciente**
>
> Siete bocetos de pantalla y una tabla de zonas clicables: para cada zona eliges a qué pantalla lleva. Empieza cargando el orden de la app actual (el registro de 12 campos antes de ver los horarios) y el del rediseño (el registro de 3 campos después), recorre T1 en cada uno y mira cuántos clics, cuántos campos y cuánto tiempo cuesta. Después cablea el tuyo: si dejas un callejón sin salida, la lectura te avisa que Paola se queda atascada.
>
> Es un prototipo de papel hecho de cajas: las pantallas están dibujadas, no programadas, y todo lo que haces es decidir adónde lleva cada zona. «Campos» cuenta los recuadros de datos de las pantallas por las que pasas: 12 en el registro de la app actual, 3 en el de B. Cambia un enlace y recorre otra vez: los clics del camino más corto se calculan con tu cableado.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-lab-2

## Qué fidelidad para qué pregunta

La pregunta que decide la fidelidad no es «¿qué herramienta tengo?» sino «¿qué necesito aprender?». Houde y Hill («What do prototypes prototype?», 1997) proponen que un prototipo puede explorar tres cosas distintas: el **rol** (qué hace por la persona y para qué le sirve), el **aspecto y la sensación** (*look and feel*: lo que ve, oye y toca) y la **implementación** (si la técnica funciona). Casi ningún prototipo prueba las tres a la vez, y por eso se hacen varios, cada uno barato. La regla práctica: **la fidelidad más baja que aún responda la pregunta**.

*Diagrama: **Qué fidelidad para qué pregunta.** Cuatro peldaños de fidelidad creciente: boceto y guion gráfico (minutos), prototipo de papel o wireframe clicable (horas), prototipo de alta fidelidad (días) y versión en código (semanas). A la derecha de cada peldaño, la pregunta que responde en el proyecto de la clínica: ¿tiene sentido pedir cita así?, ¿en qué orden van los pasos y dónde el registro?, ¿se lee el día y se alcanza «Confirmar cita» con el pulgar?, ¿aguanta las 900 citas al mes? Aparte, el mago de Oz para lo que todavía no existe. Las barras muestran costo de cambio y cercanía al producto.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html#06-diagrama-7))

Para la clínica, un orden razonable sería este. El guion gráfico (media hora) comprueba que Paola puede hacer T1 en seis pasos. El prototipo de papel y después el wireframe clicable (una tarde) muestran si el registro conviene *después* de elegir el horario y no antes, la decisión que más pesa según el embudo. Un prototipo de alta fidelidad en teléfonos reales (unos días) sirve en el [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html) para medir si los botones de B se alcanzan y se leen. Y nada de esto es código: cambiar el orden de dos pantallas en papel cuesta un minuto, y cambiarlo en un sistema ya programado, semanas. Un aviso para quien construye: un prototipo desechable se tira, y la tentación de convertirlo en el producto arrastra todos sus atajos.

### Práctica (en el navegador): Prueba un prototipo de papel con una persona y tú de «computadora»

Dibuja en la pizarra gratuita y sin registro de excalidraw.com, que se abre en el navegador, cinco pantallas de una app para reservar algo (inicio, elegir tipo, elegir día y hora, datos, confirmación), cada una en su recuadro y con sus botones dibujados (si prefieres papel, es lo mismo con hojas). Tapa todas menos la primera con un rectángulo blanco. Pide permiso a una persona cercana para que haga una tarea (por ejemplo, «reserva una hora para el martes en la mañana») señalando en la pantalla el botón que tocaría, mientras tú destapas la pantalla que sigue. No la ayudes, no grabes y no uses datos reales: escribe nombres inventados.

1. Antes de empezar, escribe la tarea y el camino que tú creías que haría.
2. Haz la prueba con la regla del silencio: solo responde destapando la pantalla siguiente. Anota cada duda y cada toque en un lugar que no existía.
3. Al final pregunta qué esperaba que pasara en el momento donde más dudó, y corrige el boceto.

**Qué observar:** en unos cinco minutos aparecen problemas que ninguna revisión en tu cabeza había visto: un botón sin nombre claro, un paso que falta, una hoja que no existía. Cuenta cuántos clics dio en vez de los que tú esperabas. Es la idea del laboratorio, hecha con hojas.

> **En la práctica.** **Dónde vive esto hoy.** El prototipado en equipo se hace sobre todo en Figma (con alternativas abiertas como Penpot), con pizarras colaborativas (Miro, FigJam, Excalidraw) para el boceto y los mapas, y plantillas de mapa del recorrido y de personas en las mismas herramientas. Las pruebas de un prototipo clicable se hacen en vivo o con servicios remotos como Maze o UserTesting. El mago de Oz sigue siendo la técnica de elección para las primeras pruebas de asistentes de voz y de inteligencia artificial conversacional. Son ejemplos del mercado: el método no cambia con la herramienta, y un prototipo de papel contesta bien muchas preguntas.

## La idea clave

Entre las notas de una entrevista y la primera pantalla hay un trabajo de encuadre: resumir en pocas **personas basadas en datos** (cada atributo rastreable a notas), contar **escenarios** y **trabajos por hacer** (qué quiere lograr cada una, no qué botón tocar), dibujar el **mapa del recorrido** sobre el embudo (emociones y dolores arriba, pérdidas abajo) y **diverger y converger** dos veces: primero para elegir el problema correcto, después para elegir la solución. En el segundo diamante se dibujan muchas ideas baratas y se prueba con prototipos cuya fidelidad es la más baja que contesta la pregunta de hoy. Prototipar para aprender: el prototipo más barato que responda la pregunta de hoy.

## Pruébate

### Pruébate

- **La edad promedio de los pacientes es 41,6 años. ¿Por qué «una paciente de 41,6 años» no sirve como persona?**
  Respuesta: Porque el promedio no describe a nadie: es una cuenta, no un caso. Una persona es un caso típico de un grupo con comportamientos parecidos y cada atributo se rastrea a notas concretas, como Paola (31, 34 y 37 años) o don Aurelio (68, 75 y 71).
- **¿Qué paso del embudo de A concentra más pérdidas y qué fracción de ellas?**
  Respuesta: El registro: pierde 360 de las 620 personas que se pierden, el 58,1 %.
- **Escribe un trabajo por hacer para don Aurelio con la fórmula «cuando… quiero… para…».**
  Respuesta: Por ejemplo: «Cuando se acerca mi control del mes, quiero ver el día escrito con letra grande, para llegar el día correcto sin tener que llamar». Habla de la situación, la motivación y el resultado, no de una pantalla.
- **¿En qué se diferencian divergir y converger, y por qué hay dos cierres en el doble diamante?**
  Respuesta: Divergir es abrir opciones y converger es elegir. Hay dos cierres porque primero se decide qué problema resolver (definir) y después cómo (entregar); saltarse el primero lleva a construir bien lo que no se necesitaba.
- **Quieres saber si el pulgar de Paola alcanza el botón «Confirmar cita» con una mano. ¿Qué fidelidad usas y por qué?**
  Respuesta: Alta fidelidad en un teléfono real: la pregunta es de tamaño y de alcance (aspecto y sensación), y un boceto en papel no tiene el tamaño ni la posición del dedo.
- **¿Cuándo conviene un prototipo de mago de Oz y qué cuidado ético exige?**
  Respuesta: Cuando lo que se quiere probar (un asistente, un recordatorio inteligente) todavía no existe y sería caro de programar: una persona escondida hace de sistema. Al terminar se revela que había una persona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién fue Clayton Christensen y qué cuenta la historia del batido (*milkshake*) sobre el «trabajo» que se contrata de un producto?
   Pista: busca «Christensen milkshake jobs to be done».
2. ¿Cuándo conviene no hacer personas, y qué usan en su lugar los equipos pequeños o con poco tiempo?
   Pista: busca «alternatives to personas UX lightweight proto-personas critique».
3. ¿Qué es un *design sprint* de cinco días de Google Ventures y cómo encajan en él los Crazy 8s?
   Pista: busca «design sprint Jake Knapp five days».
4. ¿De dónde sale la idea de que corregir un problema cuesta más cuanto más tarde se detecta y qué se discute hoy sobre ella?
   Pista: busca «Boehm cost of change curve software requirements».
5. ¿Qué es el prototipado desechable frente al evolutivo y por qué se advierte contra convertir un prototipo en el producto?
   Pista: busca «throwaway vs evolutionary prototyping».

## Para saber más

### Para saber más

- [Nielsen Norman Group, «Personas Make Users Memorable for Product Team Members»](https://www.nngroup.com/articles/persona/) · para qué sirven las personas y cómo se usan, en inglés
- [Nielsen Norman Group, «Journey Mapping 101»](https://www.nngroup.com/articles/journey-mapping-101/) · el mapa del recorrido paso a paso, en inglés
- [Christensen, Hall, Dillon y Duncan, «Know Your Customers' “Jobs to Be Done”» (Harvard Business Review, 2016)](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done) · la idea de los trabajos por hacer, en inglés
- [Wikipedia, «Double Diamond (design process model)»](https://en.wikipedia.org/wiki/Double_Diamond_%28design_process_model%29) · el doble diamante y su historia, en inglés
