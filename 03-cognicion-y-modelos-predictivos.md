---
titulo: "Cognición: memoria, atención y modelos que predicen el tiempo"
curso: "Interacción humano-computador"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cognición: memoria, atención y modelos que predicen el tiempo

*En la app de citas de la clínica, llegar al botón «Cancelar» cuesta 0,805 segundos en la versión actual y 0,407 en el rediseño; agendar una cita le toma a una persona experta 24,75 segundos en la actual y 10,55 en el rediseño. Esas cifras se calcularon antes de construir una sola pantalla y sin sentar a nadie frente a ella. Se puede porque las personas, en promedio, son sorprendentemente predecibles: la memoria de trabajo cabe en unos pocos trozos, apuntar a un blanco sigue una ley logarítmica, elegir entre opciones también. Este capítulo reúne esas regularidades y las convierte en tres calculadoras: Fitts, Hick-Hyman y el modelo de pulsaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El procesador humano modelo de Card, Moran y Newell

Un ingeniero que diseña un servidor sabe cuántos milisegundos tarda su disco y cuántos bytes caben en su memoria, y con eso predice cuánto tardará un programa. ¿Se puede hacer lo mismo con una persona? En 1983 Stuart Card, Thomas Moran y Allen Newell dijeron que sí, aunque con rangos amplios: propusieron el **procesador humano modelo** (*Model Human Processor*), un esquema de la mente como si fuera una computadora sencilla, en su libro *The Psychology of Human-Computer Interaction*. No es una descripción del cerebro; es una calculadora de bolsillo, con tres procesadores y tres memorias, para estimar cuánto tarda una persona en hacer algo con una interfaz.

> **Imagínalo así.** Una línea de montaje con tres puestos. En el primero, un inspector mira lo que llega por la cinta (el **procesador perceptual**, *perceptual processor*) y lo deja en una bandeja de entrada que se vacía rápido. En el segundo, un oficinista (el **procesador cognitivo**, *cognitive processor*) decide qué hacer, y para ello tiene un escritorio chico donde caben pocos papeles a la vez (la memoria de trabajo) y un archivo enorme en el sótano (la memoria a largo plazo). En el tercero, un operario (el **procesador motor**, *motor processor*) ejecuta la orden. Cada puesto trabaja por ciclos: el tiempo de una reacción es la suma de los tres.

Los valores medios del modelo, con su rango entre la persona lenta y la rápida, son estos:

| Pieza | Valor medio | Rango |
|---|---|---|
| Ciclo del procesador perceptual | 100 ms | 50 a 200 ms |
| Ciclo del procesador cognitivo | 70 ms | 25 a 170 ms |
| Ciclo del procesador motor | 70 ms | 30 a 100 ms |
| Almacén visual (cuánto dura la imagen recién vista) | 200 ms | 90 a 1.000 ms |
| Almacén auditivo | 1,5 s | 0,9 a 3,5 s |
| Memoria de trabajo: capacidad efectiva | 7 trozos | 5 a 9 |
| Memoria de trabajo: vida de lo que no se repasa (3 trozos) | 7 s | 5 a 34 s |
| Memoria a largo plazo | sin límite práctico | sin decaimiento |

*Diagrama: **El procesador humano modelo.** El estímulo (por ejemplo, un aviso en la pantalla) entra por el procesador perceptual (≈ 100 ms), que se apoya en los almacenes sensoriales. El procesador cognitivo (≈ 70 ms) trabaja con la memoria de trabajo (7 ± 2 trozos, unos 7 segundos) y consulta la memoria a largo plazo. El procesador motor (≈ 70 ms) produce la respuesta. La barra de abajo suma: una reacción simple, de la señal al movimiento, es de unos 240 ms.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-1))

Con esa tabla ya se puede razonar. Un aviso aparece en pantalla y la persona hace clic: 100 + 70 + 70 = 240 milisegundos, que cae cerca del tiempo de reacción simple que miden los laboratorios de psicología (de 200 a 250 ms). Si en vez de reaccionar hay que decidir entre dos botones, el procesador cognitivo da más de un ciclo. Y si lo que se ve ya se fue del almacén visual (200 ms) y no se pasó a la memoria de trabajo, se pierde. De ahí salen tres principios de diseño que el resto del capítulo desarrolla: lo que hay que recordar debe ser poco, lo que hay que decidir debe ser claro, y lo que hay que apuntar debe ser fácil de alcanzar.

Estos números son órdenes de magnitud, promedios de estudios de laboratorio, con rangos grandes. El valor del modelo no está en la precisión de cada cifra sino en que obliga a *poner números* donde antes solo había opiniones.

## Memoria de trabajo: el mágico 7 ± 2 de Miller y el 4 de Cowan

La **memoria de trabajo** (*working memory*) es el escritorio chico del oficinista: donde la persona mantiene, durante unos segundos, lo que necesita para la tarea que está haciendo. Cuando se marca un teléfono que alguien acaba de dictar, el número vive ahí; cuando se pasa de la pantalla donde se eligió el horario a la que pide los datos, el horario elegido vive ahí. Dura poco y cabe poco. Alan Baddeley y Graham Hitch (1974) la describieron con piezas separadas, entre ellas el **bucle fonológico** (*phonological loop*), que repite en voz baja lo que se oye, como un número dictado.

En 1956 el psicólogo George Miller publicó «El mágico número siete, más o menos dos» (*The Magical Number Seven, Plus or Minus Two*), donde reunió experimentos en que la gente repetía listas de dígitos, letras o tonos: casi nadie pasaba de unos siete elementos. Lo que más importa de su artículo no es el siete sino lo que viene después: lo que se cuenta no son dígitos sueltos, sino **trozos** (*chunks*), unidades que la persona ya conoce como un todo. Quien recuerda «0 9 9 1 2 3 4 5 6 7» como diez dígitos supera el límite; quien lo recuerda como «099», «123» y «4567» maneja tres trozos y lo logra sin esfuerzo.

*Diagrama: **Memoria de trabajo, trozos, y recordar frente a reconocer.** Arriba a la izquierda, la capacidad: unos 7 trozos según Miller (1956), unos 4 según Cowan (2001). Arriba a la derecha, el mismo teléfono como diez dígitos sueltos o como tres trozos. Abajo, la fecha de la cita en la app actual (A), que hay que *recordar* y escribir, y en el rediseño (B), que se *reconoce* entre botones con el día escrito.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-2))

Medio siglo después, Nelson Cowan (2001) revisó la evidencia y propuso que el número real, cuando se impide repasar y agrupar, es más cercano a **cuatro trozos** (*the magical number 4*), con una variación de tres a cinco. Hoy se cita a los dos: el 7 ± 2 como la capacidad cuando la persona puede agrupar y repasar, y el 4 como la capacidad «pura». Para el diseño la conclusión práctica es la misma y es más conservadora: no se puede contar con que la persona retenga más de unos pocos elementos entre una pantalla y la siguiente.

Esto no es una regla para limitar un menú a siete opciones, que es una mala lectura frecuente. La memoria de trabajo importa cuando **la persona tiene que guardar algo** mientras hace otra cosa. Un menú de doce opciones a la vista no pasa por la memoria de trabajo; un formulario que pide, en la segunda pantalla, un dato que se mostró en la primera, sí. La app actual de la clínica lo hace: tras elegir el servicio en una lista de 12 opciones con códigos y escribir la fecha, la persona debe recordarlos hasta el resumen final; el rediseño repite lo elegido en cada paso («Consulta general: ¿cuándo?»).

## Reconocer es más fácil que recordar

La memoria funciona de dos modos que cuestan muy distinto. **Recordar** (*recall*) es producir algo sin ayuda: ¿cuál era la fecha de mi cita, qué comando borra un archivo? **Reconocer** (*recognition*) es identificar algo cuando se ve: de estas cuatro fechas, ¿cuál es la mía? Cualquiera sabe por experiencia que reconocer es más fácil: no se acuerda uno del nombre de un actor, pero lo reconoce en la lista del reparto. La heurística número 6 de Jakob Nielsen, «reconocimiento en lugar de recuerdo», es esta idea hecha regla de diseño: **minimizar la carga de memoria haciendo visibles los objetos, las acciones y las opciones**.

La comparación es directa con los dos campos de fecha de la clínica. En la app actual la persona escribe «dd/mm/aaaa» a mano: debe recordar el formato, calcular qué día es «el próximo martes» (la tarea T1 del curso) y teclear diez caracteres. Lo peor es que la confirmación muestra «03/04», y esa cifra se lee como el 3 de abril o como el 4 de marzo según quién la mire: así se agenda el día equivocado (problema 2). El rediseño muestra una tira de siete días con el día escrito («martes 14») y la persona lo **reconoce**: señala el que ya tiene en la cabeza. Las líneas de comando frente a los menús, las contraseñas frente a las huellas dactilares, un campo vacío frente a una lista con sugerencias son todas variaciones del mismo contraste.

Hay un límite: reconocer cuesta espacio y tiempo de búsqueda cuando las opciones son muchas (la ley de Hick-Hyman, más adelante). Quien usa una interfaz todos los días prefiere los atajos de teclado, que son recordar; las buenas interfaces ofrecen ambos caminos.

## Carga cognitiva intrínseca, extrínseca y pertinente

El psicólogo educativo John Sweller propuso en 1988 la **teoría de la carga cognitiva** (*cognitive load theory*) para explicar por qué algunas explicaciones se entienden y otras no, y la idea sirve tal cual para las interfaces. La memoria de trabajo es un recurso limitado; todo lo que la persona hace con una pantalla le gasta parte de ese recurso, y cuando se acaba, se equivoca o abandona. Sweller distinguió tres cargas:

- La **carga intrínseca** (*intrinsic load*) es la dificultad propia de la tarea y de lo que la persona ya sabe. Elegir un día y una hora para una consulta tiene una carga intrínseca pequeña; programar una receta médica compleja, grande. No se puede quitar sin cambiar la tarea, pero sí se puede **dividir en pasos**.
- La **carga extrínseca** (*extraneous load*) es la que sobra por cómo está presentada la tarea: un registro de 12 campos antes de ver los horarios (problema 3), jerga que hay que traducir, una fecha que hay que escribir con un formato. Esta es la que el diseñador controla y debe rebajar.
- La **carga pertinente** (*germane load*) es el esfuerzo que sí construye comprensión: entender cómo está organizada la app, aprender el patrón que servirá la próxima vez. Conviene dejar espacio para ella.

*Diagrama: **Tres cargas sobre una capacidad fija (ilustración, sin escala).** En la app actual, la carga extrínseca (registro de 12 campos, jerga, fecha a mano) se suma a la intrínseca y la barra pasa el límite de la memoria de trabajo: no queda lugar para aprender. En el rediseño, la tarea es la misma (misma carga intrínseca), la extrínseca es pequeña y queda espacio para la pertinente.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-3))

La separación entre las tres es una herramienta conceptual, no una medición: se discute si la carga pertinente es una fuente aparte. Para diseñar sirve la pregunta: ¿qué de lo que le pido a la persona es necesario para la tarea y qué es un estorbo mío? Se mide con cuestionarios subjetivos (NASA-TLX, *NASA Task Load Index*, un cuestionario de carga de trabajo de la agencia espacial estadounidense que aparece en el [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html)) o con indicadores de comportamiento, como el tiempo, los errores y los abandonos.

## La ley de Fitts: el tiempo para apuntar a un blanco, con su deducción

Apuntar a un botón con el ratón o con el dedo es un movimiento, y los movimientos cuestan tiempo. En 1954 el psicólogo Paul Fitts midió cuánto tarda una persona en golpear alternadamente dos placas con un lápiz, variando la distancia entre ellas y su ancho, y encontró una regularidad que, cuarenta años después, el investigador Scott MacKenzie llevó al mundo de las interfaces. Un **blanco** (*target*) está a una distancia $D$ del cursor y tiene un ancho $W$ en la dirección del movimiento. La **ley de Fitts** (*Fitts's law*) dice que el tiempo de movimiento $MT$ (*movement time*) crece con el logaritmo de la razón entre $D$ y $W$:

$$
MT = a + b\,\log_2\!\left(\frac{D}{W} + 1\right)
$$

La cantidad dentro del logaritmo se llama **índice de dificultad** (*index of difficulty*, $ID$) y se mide en **bits**: $ID = \log_2(D/W + 1)$. Las constantes $a$ y $b$ se miden: dependen del dispositivo (ratón, dedo, trackpad) y de la persona. Es la formulación de Shannon que propuso MacKenzie en 1992; Fitts había escrito $\log_2(2D/W)$. Para este curso se usan $a = 0{,}10$ s y $b = 0{,}15$ s/bit; el inverso de $b$ se llama **rendimiento** (*throughput*) y vale aquí $1/0{,}15 = 6{,}67$ bits por segundo. Lo que importa para comparar dos diseños es la forma de la fórmula, no esas constantes.

**La deducción.** Hay dos maneras de llegar a esa forma, y las dos son sencillas. La primera viene de la teoría de la información, de donde Fitts tomó la idea. Piensa en el blanco como la respuesta a una pregunta: ¿en cuál de las posiciones posibles está el dedo al terminar? Si el movimiento cubre una distancia $D$ más el propio ancho del blanco, caben $(D + W)/W = D/W + 1$ blancos de ancho $W$ en el recorrido; escoger uno entre tantos cuesta $\log_2(D/W+1)$ bits. Y si el cuerpo procesa información a un ritmo constante (el rendimiento), el tiempo es esos bits divididos entre el ritmo: $MT = ID/\text{rendimiento}$, más un tiempo fijo $a$ para arrancar.

La segunda es una historia de **correcciones sucesivas** (Crossman y Goodwin, 1983). Un movimiento rápido nunca es exacto: queda a una fracción de la distancia que le faltaba. Si cada corrección deja el error en una fracción fija $\varepsilon$ de lo anterior, después de $k$ correcciones el cursor está a $D\,\varepsilon^k$ del centro, y se llega cuando eso es menor que la mitad del ancho: $D\,\varepsilon^k \le W/2$. Despejando, $k \ge \log(2D/W)/\log(1/\varepsilon)$: el número de correcciones es **proporcional al logaritmo de $2D/W$**, y si cada una dura lo mismo, el tiempo también. Esa es la forma original de Fitts, y la de Shannon es su versión que no se vuelve negativa cuando el blanco es enorme.

*Diagrama: **Fitts con los dos botones «Cancelar».** A la izquierda, la geometría (a escala 1 a 2): en A el botón mide $W$ = 24 px y está a $D$ = 600 px; en B mide 96 px y está a 300 px. A la derecha, la recta $MT = 0{,}10 + 0{,}15 \cdot ID$: A tiene 4,70 bits y 0,805 s; B, 2,04 bits y 0,407 s. El mismo gesto cuesta la mitad en el rediseño.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-4))

Con los números de la clínica: en la app actual «Cancelar» mide 24 px y está a 600 px del cursor, de manera que $ID = \log_2(600/24 + 1) = \log_2 26 = 4{,}70$ bits y $MT = 0{,}10 + 0{,}15 \times 4{,}70 = 0{,}805$ s. En el rediseño mide 96 px y está a 300 px: $ID = \log_2(300/96 + 1) = 2{,}04$ bits y $MT = 0{,}407$ s. Se pasó de 0,805 a 0,407 segundos **sin cambiar de persona**, agrandando el botón cuatro veces y acercándolo. La fórmula permite razonar: duplicar el ancho y reducir a la mitad la distancia valen lo mismo (un bit menos), y agrandar casi siempre es más fácil que acercar; y la mejor posición es en el borde de la pantalla, donde el cursor se detiene solo y el blanco tiene ancho «infinito» (de ahí el beneficio de la barra de menús pegada al borde y de las esquinas).

Dos límites que conviene tener presentes. El primero: Fitts predice el tiempo de **apuntar**, no el de **encontrar** el botón. En la app actual el problema de «Cancelar» no es solo su tamaño sino que está escondido en el menú ⋮ de cada cita (problema 1): ahí hay un apuntar extra y, antes, una búsqueda que Fitts no mide. El segundo: con el dedo en un teléfono las constantes son otras, el dedo tapa lo que toca, y los botones de la app actual miden 24 px y están pegados (problema 5), apenas el mínimo que pide el criterio 2.5.8 de las pautas de accesibilidad WCAG (*Web Content Accessibility Guidelines*) 2.2 (24 × 24 px CSS, es decir, píxeles de *Cascading Style Sheets*, las hojas de estilo de la web) y muy por debajo de los 44 pt (puntos) de las pautas de Apple o los 48 dp (*density-independent pixels*, píxeles independientes de la densidad) de Material Design. Los blancos táctiles se tratan en el [capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html).

> **Laboratorio interactivo: Ley de Fitts: haz clic en blancos de distinto tamaño y distancia, ajusta la recta a tus datos y lee tus parámetros a y b**
>
> Se alternan dos barras de ancho W y separadas D. Pulsa «Empezar la prueba» y haz clic en la barra naranja, de izquierda a derecha, lo más rápido que puedas sin fallar. La gráfica sube con el índice de dificultad y la recta que ajusta tus puntos muestra tu a y tu b, y la compara con la del curso. Si no quieres hacer la prueba completa, «Usar datos de ejemplo» carga a una persona simulada. Después copia tus datos en CSV (*comma-separated values*, valores separados por comas) para la práctica de Python.
>
> Seis condiciones en orden aleatorio: ancho W de 12, 32 o 96 px y distancia D de 120 o 480 px (medidas del lienzo; en pantalla chica se reducen a escala y D/W no cambia). Cada condición son 7 clics: el primero arranca el reloj y se miden los 6 siguientes. Un clic fuera de la barra activa cuenta como error, pero su tiempo se anota igual. La recta se ajusta por mínimos cuadrados a las seis medias: MT = a + b · ID con ID = log2(D/W + 1). Con «Usar datos de ejemplo» se simula a una persona con a = 0,12 s y b = 0,14 s/bit.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-lab-1

### Práctica (en la terminal): Ajusta la recta de Fitts a tus datos con Python

Vas a tomar los datos que exportó el laboratorio (o las seis filas de ejemplo de abajo) y ajustar $MT = a + b\cdot ID$ con la biblioteca estándar de Python. No hay que instalar nada: necesitas Python 3.10 o más (`python --version` lo dice). Guarda las filas en un archivo `fitts.csv` y el programa en `fitts.py`, en la misma carpeta.

```
W_px,D_px,ID_bits,MT_s,errores
96,120,1.170,0.270,0
32,120,2.248,0.426,0
12,120,3.459,0.570,1
96,480,2.585,0.449,1
32,480,4.000,0.645,1
12,480,5.358,0.847,0
```

```
import csv
import math
import statistics as st

with open("fitts.csv", newline="") as f:
    filas = list(csv.DictReader(f))
x = [float(r["ID_bits"]) for r in filas]
y = [float(r["MT_s"]) for r in filas]
b, a = st.linear_regression(x, y)
r = st.correlation(x, y)
print(f"a = {a:.3f} s, b = {b:.3f} s/bit, r2 = {r * r:.2f}")
print(f"rendimiento = {1 / b:.1f} bits/s")
for nombre, D, W in [("Cancelar en A", 600, 24), ("Cancelar en B", 300, 96)]:
    idb = math.log2(D / W + 1)
    print(f"{nombre}: ID = {idb:.2f} bits, MT = {a + b * idb:.3f} s")
```

```
# Windows (PowerShell)
python --version
python fitts.py

# macOS y Linux
python3 --version
python3 fitts.py
```

1. Ejecútalo con las filas de ejemplo y luego con las tuyas, copiadas desde el laboratorio.
2. Cambia en el programa los dos botones por uno de 48 px a 480 px y calcula su tiempo con tu recta.
3. Quita las tres filas con $D = 120$ (las de $W$ = 96, 32 y 12) y mira cómo cambian $a$, $b$ y $r^2$ con solo tres puntos: salen $a$ = 0,076 s, $b$ = 0,143 s/bit y $r^2$ = 1,00.

**Qué observar:** con las filas de ejemplo salen $a$ = 0,107 s, $b$ = 0,136 s/bit y un rendimiento de 7,3 bits/s; para «Cancelar» salen 0,748 s en A y 0,386 s en B. Con tus datos, $a$ y $b$ serán otros, pero la recta debe subir, y el cociente entre el tiempo de A y el de B debe quedar alrededor de 2. Con pocos puntos el ajuste es inestable: $a$ puede salir negativa, y eso es ruido de la medición, no física.

## La ley de Hick-Hyman: el tiempo para elegir entre opciones

Fitts habla de mover la mano; la ley de **Hick-Hyman** (*Hick–Hyman law*) habla de lo que pasa antes: decidir. En 1952 William Hick y en 1953 Ray Hyman, por separado, midieron cuánto tarda alguien en responder cuando una de $n$ luces se enciende y debe pulsar la tecla de esa luz. Encontraron que el tiempo no crece con $n$ sino con el logaritmo de $n$:

$$
T = a + b\,\log_2(n + 1)
$$

La explicación es de teoría de la información otra vez. Cuantas más opciones, más incertidumbre antes de decidir, y esa incertidumbre se mide en bits: $\log_2 n$ si las $n$ opciones son igualmente probables. El «+1» agrega una alternativa más, la de **no responder**: la persona también tiene que decidir *si* ya hay estímulo. Cuando las opciones no son igual de probables, el log se reemplaza por la **entropía** $H = \sum p_i \log_2(1/p_i)$: la incertidumbre real es menor, porque la persona ya espera lo más frecuente. Con los parámetros de ejemplo del curso, $a = 0{,}20$ s y $b = 0{,}15$ s/bit:

| Opciones $n$ | $\log_2(n+1)$ | Tiempo $T$ |
|---|---|---|
| 2 | 1,58 bits | 0,438 s |
| 4 | 2,32 bits | 0,548 s |
| 8 | 3,17 bits | 0,675 s |
| 16 | 4,09 bits | 0,813 s |

Duplicar el número de opciones no duplica el tiempo: de 2 a 4 suma 0,110 s, de 4 a 8 suma 0,127 s y de 8 a 16 suma 0,138 s, que se acerca a los 0,15 s de $b$. La aplicación a la app de la clínica es la comparación de las dos pantallas de servicio: el menú de A, con una lista de 12 opciones, da $T = 0{,}20 + 0{,}15\log_2 13 = 0{,}755$ s; las tres tarjetas del rediseño (Consulta general, Control y Vacunación) dan $T = 0{,}20 + 0{,}15\log_2 4 = 0{,}500$ s. Son 0,255 segundos de ahorro por decisión, que se suman a lo largo de la tarea.

*Diagrama: **Hick-Hyman.** A la izquierda, la curva $T = 0{,}20 + 0{,}15\log_2(n+1)$: con 2, 4, 8 y 16 opciones, 0,438; 0,548; 0,675 y 0,813 s; se marcan la lista de 12 de A (0,755 s) y las 3 tarjetas de B (0,500 s). A la derecha, las dos pantallas: 12 renglones frente a 3 tarjetas.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-5))

Tres advertencias. La primera: la ley vale cuando la persona **ya sabe dónde está** lo que busca. Si debe leer las opciones una por una, el tiempo crece en línea recta con $n$, porque la búsqueda es serial (el capítulo de [percepción](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html) trata la búsqueda visual). La segunda: con práctica y una relación evidente entre estímulo y respuesta (señalar con el dedo la luz que se encendió) la pendiente $b$ se acerca a cero; en un experimento famoso de Seibel (1963) con 1.023 alternativas, personas entrenadas casi no eran más lentas que con unas pocas. La tercera, de diseño: menos opciones por pantalla ayuda, pero no a cualquier costo. Pasar de un menú ancho a uno profundo con muchos niveles suele empeorar, porque cada nivel agrega una decisión y una pérdida de contexto; los estudios de navegación (por ejemplo, Larson y Czerwinski, 1998) favorecen jerarquías anchas y poco profundas. La regla útil no es «máximo siete opciones» sino **agrupar con sentido**: tres categorías claras, y dentro de cada una, pocas opciones.

> **Laboratorio interactivo: Hick-Hyman: mide tu tiempo de elección con 2, 4, 8 y 16 opciones y mira el logaritmo aparecer**
>
> Aparece una letra y haces clic en el botón con esa letra, entre 2, 4, 8 o 16 botones. Con tus tiempos medios por bloque, el laboratorio ajusta $T = a + b\log_2(n+1)$ y estima cuánto ahorrarías pasando de 12 opciones a 3. Tu *a* incluye leer y apuntar, así que es mayor que el del curso; lo que importa es la pendiente. «Usar datos de ejemplo» carga una persona simulada.
>
> Cuatro bloques en orden aleatorio, con 2, 4, 8 y 16 botones (letras en orden alfabético) y 6 letras al azar por bloque. El tiempo va de que aparece la letra al clic, y por eso incluye leer, decidir y apuntar: eso va dentro de la *a*; lo que crece con el número de opciones es la parte de decidir y buscar, la *b*. Los aciertos cuentan; los errores se anotan y no entran en la media. Con «Usar datos de ejemplo» se simula a una persona con a = 0,62 s y b = 0,13 s/bit.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-lab-2

## GOMS y el modelo de pulsaciones (KLM): estimar una tarea en segundos

Fitts y Hick-Hyman predicen *un* gesto o *una* decisión. Una tarea de verdad, agendar una cita, son decenas de gestos y decisiones, y lo que se quiere es una suma. Card, Moran y Newell (1983) propusieron una familia de modelos llamada **GOMS** (*Goals, Operators, Methods and Selection rules*: metas, operadores, métodos y reglas de selección). La idea: se describe la tarea como un árbol, desde la meta («agendar una cita») hasta los **operadores** elementales (apretar una tecla, mover el ratón), los **métodos** que usa un experto para lograr cada submeta y las **reglas de selección** para escoger entre métodos. La versión más simple y conocida es el **modelo de pulsaciones** (*Keystroke-Level Model*, KLM), publicado por los mismos autores en 1980 en la revista *Communications of the ACM* (de la *Association for Computing Machinery*). Se reduce a sumar los tiempos de unos pocos operadores:

| Operador | Qué es | Tiempo |
|---|---|---|
| **K** | pulsar una tecla (para una persona de unas 40 palabras por minuto) | 0,28 s |
| **P** | apuntar con el ratón a un blanco en la pantalla | 1,10 s |
| **B** | bajar o subir el botón del ratón (un clic son dos: **BB**) | 0,10 s |
| **H** | llevar la mano entre el teclado y el ratón (*homing*) | 0,40 s |
| **M** | preparación mental: decidir qué hacer ahora | 1,35 s |
| **R** | espera de la respuesta del sistema | la que sea |

El operador **M** es el más sutil: se inserta delante de cada decisión («¿cuál es el siguiente paso?») y vale casi un segundo y medio. Los autores dan reglas para ponerlo, y son la parte de arte del método.

La secuencia de **A**, la app actual, en escritorio (tarea T1, agendar una consulta general para el próximo martes en la mañana) es:

`M P BB M P BB M P BB M P BB P BB H K×10 H M P BB M P BB P BB M P BB`

Es decir, siete pausas mentales, nueve apuntados, nueve clics (dieciocho botones), el cambio de mano al teclado y de vuelta para teclear la fecha «dd/mm/aaaa» (diez teclas) y los clics del resto. Se suma así: $10 \times 0{,}28 + 9 \times 1{,}10 + 18 \times 0{,}10 + 2 \times 0{,}40 + 7 \times 1{,}35 = 2{,}80 + 9{,}90 + 1{,}80 + 0{,}80 + 9{,}45 = \mathbf{24{,}75}$ segundos. La de **B**, el rediseño, es mucho más corta, sin teclado:

`P BB M P BB M P BB M P BB P BB`

con cinco apuntados, diez botones y tres pausas mentales: $5 \times 1{,}10 + 10 \times 0{,}10 + 3 \times 1{,}35 = 5{,}50 + 1{,}00 + 4{,}05 = \mathbf{10{,}55}$ segundos. La diferencia, 14,20 segundos (57,4 %), se descompone en 2,80 s de tecleo y 0,80 s de cambios de mano que desaparecen, 4,40 s de cuatro apuntados menos, 0,80 s de clics y 5,40 s de cuatro pausas mentales menos.

*Diagrama: **KLM de agendar en escritorio.** Cada operador es un segmento con su ancho en proporción al tiempo (M morado, P azul, B naranja, K verde, H rosa). A suma 24,75 s; B, 10,55 s. El desglose de abajo da cuántos de cada operador, su tiempo y el total, y el rediseño ahorra 14,20 s (57,4 %).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-diagrama-6))

KLM entrega algo que Fitts y Hick no pueden: una estimación **antes de construir nada**. Con un boceto de cada pantalla ya se pueden escribir las dos secuencias. Tiene límites que no se esconden: predice a una persona **experta**, que no se equivoca ni se detiene a leer; ignora el aprendizaje y la fatiga; el artículo original reporta un error cuadrático medio de alrededor del 21 % contra los tiempos medidos. Es un modelo de escritorio, con ratón y teclado; para el teléfono existen adaptaciones. La versión más detallada, CPM-GOMS (*Cognitive-Perceptual-Motor GOMS*, que modela en paralelo los procesadores de la figura del inicio), se usó en el Proyecto Ernestine con operadoras telefónicas: predijo que una estación de trabajo nueva bajaría la productividad un 3 % y una prueba de cuatro meses con unas 78.000 llamadas la bajó un 4 %. La compañía no la compró.

> **Laboratorio interactivo: Calculadora KLM: arma los pasos de agendar una cita y compara la predicción con tu tiempo real**
>
> Agrega operadores a la secuencia (o carga la de A o la de B), cambia tu tiempo por tecla y mira el total y su desglose. Después cronometra la tarea T1 en la maqueta del rediseño y compara tu tiempo con la predicción: la primera vez casi siempre sobra tiempo.
>
> Los operadores son los de Card, Moran y Newell: K 0,28 s (con el tecleo que elijas), P 1,10 s, B 0,10 s (un clic son dos: bajar y subir), H 0,40 s y M 1,35 s. Un chip de la secuencia se quita con un clic. Las secuencias de A y de B son las del curso (24,75 s y 10,55 s con K = 0,28 s). La maqueta de B solo admite la tarea T1 (consulta general, martes 14, una hora de la mañana); cuenta desde que pulsas «Empezar» hasta «Confirmar cita» y anota tus errores.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html#03-lab-3

### Práctica (en el navegador): Predice con KLM una tarea tuya y cronométrala

Elige una tarea corta en un sitio público: abrir `https://es.wikipedia.org`, buscar «Ley de Fitts» y llegar al artículo. No necesita cuenta ni instalar nada. Tu mano parte sobre el ratón.

1. Escribe la secuencia: `M P BB H K×12 K` (decidir, apuntar y hacer clic en el buscador, pasar al teclado, teclear las doce letras y espacios de «Ley de Fitts» y pulsar Intro). Súmala con la calculadora del laboratorio: son 6,69 s más la espera del sistema (R).
2. Cronometra con el reloj del teléfono, tres veces, el tiempo de la tarea desde que la mano sale del ratón hasta que se ve el título del artículo.
3. Escribe otra secuencia en la que, en vez de apuntar al buscador, uses un atajo de teclado (por ejemplo Ctrl+L para ir a la barra de direcciones): ¿qué operadores cambian y cuánto ahorras?

**Qué observar:** la primera vez tu tiempo será mayor que la predicción, a veces por mucho; a la tercera se acerca. La diferencia es la espera del sistema R y que KLM supone a alguien que ya sabe dónde está cada cosa. Lo valioso no es acertar al segundo sino comparar dos diseños con el mismo método.

## Sistema 1 y sistema 2: atajos mentales y sesgos al decidir

Hasta aquí el capítulo trató a la persona como un procesador que calcula con cuidado. Pero gran parte de lo que se hace frente a una pantalla no se piensa. El psicólogo Daniel Kahneman, en *Pensar rápido, pensar despacio* (2011), resumió décadas de investigación suya y de Amos Tversky con dos «sistemas», una metáfora cómoda y no dos regiones del cerebro. El **sistema 1** es rápido, automático y sin esfuerzo: reconoce una cara, completa «pan con…», toca el botón que siempre tocaba. El **sistema 2** es lento, deliberado y cuesta: calcula $17 \times 24$, compara dos planes de salud, lee con cuidado una condición de cancelación. Es perezoso: solo se activa cuando hace falta, y la mayoría de las veces deja decidir al otro.

Para el diseño esto tiene tres consecuencias. La primera: **el hábito produce errores de sistema 1**. Quien siempre tocó el botón de la derecha para «Siguiente» toca ahí aunque esta vez sea «Cancelar» (los errores se tratan en el [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html)). La segunda: **lo que cuesta esfuerzo no se hace**. Nadie lee la política de cancelación («sin cargo hasta 24 horas antes; después, la mitad») si no está en el momento de decidir, a la vista, en una frase corta. La tercera: **el sistema 1 usa atajos** (**heurísticos**, *heuristics*) que casi siempre sirven y a veces fallan de forma predecible, los llamados **sesgos** (*biases*). Tres que el diseñador usa, para bien o para mal:

- **El efecto de los valores por omisión** (*default effect*). La gente tiende a dejar lo que viene preseleccionado. En un estudio clásico (Johnson y Goldstein, 2003) sobre la donación de órganos, los países donde se es donante salvo que uno diga que no tenían tasas de consentimiento efectivo cercanas al 100 % (Austria, 99,98 %); donde había que decir que sí, eran mucho más bajas (Alemania, 12 %). Un recordatorio por mensaje de texto (SMS, *Short Message Service*) marcado de antemano o una casilla de «aceptar publicidad» ya marcada funcionan así, y por eso mismo hay que usarlos con ética (el [capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html) llama a los abusos *patrones oscuros*).
- **El efecto de encuadre** (*framing effect*). El mismo hecho, dicho de dos maneras, se decide distinto. «Cancelar sin cargo hasta 24 horas antes» y «cancelar después de ese plazo cuesta la mitad» son la misma regla; la primera invita a cancelar a tiempo y la segunda se siente una amenaza.
- **El anclaje** (*anchoring*). La primera cifra que se ve pesa sobre las siguientes. Mostrar primero «Consulta general, 25 USD» hace que «Control, 15 USD» se sienta barato.

Las personas no son calculadoras ni son tontas: ahorran esfuerzo. Un buen diseño pone en el camino del sistema 1 lo correcto y reserva el sistema 2 para lo que de verdad lo requiere. Se mide con los métodos del [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html) y los experimentos del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html).

> **En la práctica.** **Dónde vive esto hoy.** Los 44 pt de las *Human Interface Guidelines* de Apple, los 48 dp de Material Design y el mínimo de 24 px CSS del criterio 2.5.8 de las pautas de accesibilidad WCAG 2.2 son la ley de Fitts hecha norma para el dedo. El «tira para refrescar», los menús radiales y las barras en el borde de la pantalla son aplicaciones directas de la regla del borde infinito. Hick-Hyman está detrás de los menús escalonados y de los buscadores con sugerencias. KLM se usa en equipos de producto para comparar dos flujos sobre un boceto antes de programarlos y tiene variantes para el teléfono. El libro de referencia para medir con Fitts es el de MacKenzie, *Human-Computer Interaction: An Empirical Research Perspective*, y la norma ISO 9241-411 (ISO, *International Organization for Standardization*, Organización Internacional de Normalización) define cómo evaluar dispositivos apuntadores con el rendimiento en bits por segundo.

## La idea clave

Las personas son predecibles en promedio. Un modelo del procesador humano (percibir 100 ms, pensar 70 ms, mover 70 ms) y una memoria de trabajo de unos pocos trozos permiten razonar sobre la mente como sobre una máquina chica. De ahí salen tres calculadoras: **Fitts** ($MT = a + b\log_2(D/W+1)$) para apuntar, **Hick-Hyman** ($T = a + b\log_2(n+1)$) para elegir y **KLM** para sumar los operadores de una tarea. Con ellas la clínica sabe, antes de construir, que su «Cancelar» del rediseño se alcanza en la mitad del tiempo y que agendar una cita baja de 24,75 a 10,55 segundos. Las personas son predecibles en promedio: con Fitts, Hick y KLM se compara un diseño antes de construirlo.

## Pruébate

### Pruébate

- **¿Cuánto vale la suma de los tres ciclos del procesador humano modelo y qué representa?**
  Respuesta: 100 + 70 + 70 = 240 ms: es el tiempo de una reacción simple, de que llega la señal a que se mueve el dedo.
- **Un número de diez dígitos se recuerda mejor como «099 123 4567». ¿Cuántos trozos son y por qué ayuda?**
  Respuesta: Son tres trozos (frente a diez dígitos sueltos). Ayuda porque cada grupo se reconoce como una unidad y la memoria de trabajo cuenta trozos, no dígitos.
- **¿Por qué la fecha «dd/mm/aaaa» de A es peor que la tira de días de B desde el punto de vista de la memoria?**
  Respuesta: Obliga a recordar el formato y a producir los diez caracteres sin ayuda, y «03/04» puede leerse de dos maneras; la tira muestra «martes 14» y la persona solo reconoce el que ya tiene en mente.
- **Calcula el índice de dificultad y el tiempo de un botón de 48 px a 480 px, con $a$ = 0,10 s y $b$ = 0,15 s/bit.**
  Respuesta: $ID = \log_2(480/48 + 1) = \log_2 11 = 3{,}46$ bits y $MT = 0{,}10 + 0{,}15 \times 3{,}46 = 0{,}619$ s.
- **¿Cuánto tardan, según Hick-Hyman, la lista de 12 opciones de A y las 3 tarjetas de B? ¿Qué falta para que esa comparación sea cierta?**
  Respuesta: 0,755 s frente a 0,500 s, 0,255 s menos. Falta que la persona ya sepa qué busca y dónde está; si tiene que leer una por una, el tiempo crece linealmente con las opciones.
- **Una secuencia KLM tiene 3 M, 5 P, 10 B y ninguna K ni H. ¿Cuánto suma?**
  Respuesta: $3 \times 1{,}35 + 5 \times 1{,}10 + 10 \times 0{,}10 = 4{,}05 + 5{,}50 + 1{,}00 = 10{,}55$ s: es la secuencia de B.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ley de dirección (*steering law*) de Accot y Zhai y qué predice sobre recorrer un menú en cascada con el ratón?
   Pista: busca «Accot Zhai steering law 1997».
2. ¿Qué es el ancho efectivo $W_e$ y por qué la norma ISO 9241-411 lo usa en lugar del ancho nominal para calcular el rendimiento?
   Pista: busca «effective width Fitts throughput ISO 9241-411».
3. ¿Qué papel tienen el ejecutivo central y el búfer episódico del modelo de memoria de trabajo de Baddeley, que el capítulo no describe?
   Pista: busca «Baddeley 2000 episodic buffer central executive».
4. ¿Qué es la carga cognitiva pertinente y por qué Sweller dejó de tratarla como una tercera fuente independiente?
   Pista: busca «germane cognitive load critique Sweller 2010».
5. ¿Cuántas de las conclusiones de Kahneman y Tversky se han replicado y cuáles no?
   Pista: busca «replication crisis priming anchoring Kahneman» y «Many Labs replication».
6. ¿Qué son las arquitecturas cognitivas computacionales y qué pueden predecir que el KLM no?
   Pista: busca «cognitive architecture human-computer interaction».

## Para saber más

### Para saber más

- [George Miller, «The Magical Number Seven, Plus or Minus Two» (1956)](https://psychclassics.yorku.ca/Miller/) · el artículo original, en inglés
- [Wikipedia, «Fitts's law»](https://en.wikipedia.org/wiki/Fitts%27s_law) · la fórmula, sus variantes y la historia, en inglés
- [Wikipedia, «Ley de Hick»](https://es.wikipedia.org/wiki/Ley_de_Hick) · la ley de Hick-Hyman, en español
- [Nielsen Norman Group, «10 Usability Heuristics for User Interface Design»](https://www.nngroup.com/articles/ten-usability-heuristics/) · la heurística de reconocimiento en lugar de recuerdo, en inglés
