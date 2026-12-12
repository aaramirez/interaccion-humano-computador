---
titulo: "Pruebas de usabilidad con personas"
curso: "Interacción humano-computador"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pruebas de usabilidad con personas

*En la prueba de la app de citas de Clínica Ejemplo, tres de cinco participantes lograron agendar la consulta con la app actual, y los dos que no lo lograron no se quedaron en blanco: agendaron el día equivocado, convencidos de haberlo hecho bien. Con el rediseño, los cinco lo lograron en 41,4 segundos de media, contra 94,3 de quienes terminaron con la actual. Ninguna heurística lo habría dicho con esa claridad: había que sentar a diez personas frente a la pantalla, darles una tarea y callarse. Este capítulo explica cómo se planea esa prueba, qué se mide, cómo se calcula el SUS (un cuestionario de usabilidad que se explica más adelante) y por qué cinco personas bastan para unas cosas y no para otras.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html.

El material de Computación está en proceso de curado: puede tener errores.

## Tareas realistas y un guion que no dirige

El [capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html) evaluó la app de citas sin usuarios: expertos con una lista de heurísticas. Es rápido y barato, pero los expertos no son los pacientes, y lo que a ellos les parece evidente puede no serlo para una persona con una sola mano libre en un autobús. Una **prueba de usabilidad** (*usability test*) hace lo contrario: se invita a personas parecidas a los usuarios reales, se les pide que cumplan tareas con la interfaz y se **observa** qué hacen, cuánto tardan, dónde se equivocan y qué dicen. No se les pregunta qué opinan del diseño: se mira lo que hacen con él.

> **Imagínalo así.** Probar una receta no es preguntarle a un invitado si «le gustaría» el plato; es ponerle el plato delante y mirar si se lo come, si busca la sal, si deja la mitad. Una prueba de usabilidad es esa mesa. El anfitrión, el moderador, sirve, observa y, sobre todo, no explica el plato mientras la persona come.

Todo depende de la **tarea** (*task*). Una tarea mala convierte la prueba en un examen de obediencia; una buena reproduce un motivo real y deja que la persona descubra el camino. La diferencia está en qué se le da al participante: un **escenario** (el porqué, en dos frases) y un **estado final** (cómo sabrá que terminó), nunca los nombres de los botones. Las tres tareas del curso están escritas así: T1, «agendar una consulta general para el próximo martes en la mañana»; T2, «cancelar la cita del jueves»; T3, «cambiar la cita a otro día». En la hoja que se le lee al participante, T1 dice: «Tu hijo tiene tos desde hace tres días. Consigue una consulta general para el próximo martes en la mañana. Cuando creas que ya quedó, dime “listo”».

*Diagrama: **El guion no debe darle al participante lo que se quiere medir.** A la izquierda, la versión que dirige («Pulsa “Agendar”, elige “Consulta general” y escribe 03/04»): nombra los botones y da la respuesta, así que el éxito no dice nada de la interfaz. A la derecha, la que no dirige: un motivo, ningún nombre de función y un final claro. Abajo, las tres tareas del curso en ese estilo.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-1))

El resto del **guion** (*script*) es el texto que el moderador lee casi palabra por palabra para tratar igual a todos los participantes: la bienvenida («probamos la app, no a ti; si algo no se entiende, el problema es de la app»), el permiso para parar cuando quiera, las tareas en orden y el cierre. Un guion pide además tres decisiones que se toman **antes** de la primera sesión: qué es el éxito de cada tarea (¿la cita quedó en el martes por la mañana, o solo «quedó una cita»?), cuándo se da por rendida a una persona (por ejemplo, a los cinco minutos), y qué ayuda puede dar el moderador (ninguna, salvo repetir la tarea). Una **prueba piloto** (*pilot test*) con un colega descubre las tareas ambiguas antes de gastar a los participantes reales.

*Diagrama: **La sesión de prueba, de principio a fin.** Unos 50 minutos con cada persona: bienvenida y consentimiento (5 min), preguntas sobre el perfil (3), las tres tareas (30 min; T1 en silencio, para cronometrar, y T2 y T3 pensando en voz alta), cada una seguida de una pregunta de facilidad, la SEQ (se explica más adelante), el cuestionario SUS (5 min; se explica más adelante) y una entrevista de cierre (7). Abajo, los tres papeles: el moderador conduce y no ayuda, el observador anota la hora de cada duda y de cada error, y el participante usa la app como lo haría en su casa.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-2))

Los participantes son personas **parecidas a los usuarios**, no los compañeros de al lado: para la clínica, pacientes con edades de unos 25 a 75 años y con distinta práctica con el teléfono, los que se parecen a las protopersonas del [capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html): una madre que pide citas desde el bus (Paola) y un adulto mayor con letra grande (don Aurelio). Entran con consentimiento informado (*informed consent*, el permiso que da la persona tras saber en qué consiste la prueba; [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html)), sin que se grabe su salud ni se guarde su nombre: en las notas son «el participante 3» o «una paciente de 58 años». Con datos de salud reales, la ley es tema de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html); aquí la prueba usa una cuenta de ejemplo y citas ficticias.

## Pensar en voz alta: qué revela y qué altera

La técnica más usada es **pensar en voz alta** (*think-aloud*): se le pide al participante que diga lo que piensa mientras trabaja («busco dónde se pide la cita… aquí dice “servicio CG-30”, un código interno de la consulta general, y no sé qué es»). Viene de la psicología cognitiva: Ericsson y Simon (1980) mostraron que, cuando se verbaliza lo que ya está en la memoria de trabajo, el relato refleja el proceso de la persona. Con pensar en voz alta el equipo ve no solo **que** alguien se equivocó, sino **por qué**: qué esperaba, qué entendió, qué le faltó.

Hay dos variantes. En la **concurrente** (*concurrent*) se habla mientras se hace la tarea. En la **retrospectiva** (*retrospective*) se hace la tarea en silencio y después se mira la grabación y se comenta qué se pensaba en cada momento. La concurrente es más natural y barata; la retrospectiva no interfiere con el tiempo, pero depende de la memoria y la gente tiende a justificar lo que hizo.

Lo que **altera** es el precio. Hablar mientras se trabaja suele hacer la tarea más lenta, y a veces mejor: quien explica en voz alta se detiene a mirar, y se equivoca menos. Por eso en la prueba de la clínica **T1 se hizo en silencio** (porque ahí se cronometra) y T2 y T3 se hicieron pensando en voz alta. Mezclar las dos condiciones en una misma medida de tiempo es un error clásico: los segundos dejan de ser comparables.

El moderador, además, no es un testigo mudo: sus frases pueden dirigir. Algunas reglas:

- Si el participante calla más de unos segundos, un recordatorio neutro: «¿qué estás pensando?».
- Si dice «esto es raro», se devuelve su palabra, sin sugerir: «¿qué es lo raro?». No «¿te refieres a que el botón está escondido?».
- Si pregunta «¿le doy aquí?», se responde con otra pregunta: «¿qué esperarías que pase?».
- Nunca se defiende el diseño ni se dice «sí, eso lo arreglaremos». Cada gesto de aprobación o de molestia cambia lo que la persona hace después.

Una sesión pide dos personas: quien modera y quien **observa** (*note-taker*) y anota con la hora cada duda, cada error y cada frase textual. Con una sola persona, la moderación gana y las notas pierden.

> **Laboratorio interactivo: Video anotado de una sesión: marca los momentos de duda y compara con las marcas del moderador**
>
> Mira la sesión del participante 2 con la app actual, en T1 (121 segundos, la más lenta de las tres que lograron la tarea). Mueve el deslizador o pulsa «Reproducir», lee el audio transcrito y la pantalla que va cambiando, y pulsa «Marcar duda» cuando creas que la persona duda o se confunde. Después muestra las marcas del moderador: cuenta cuántas coincidieron (a menos de 6 segundos), cuántas se te pasaron y cuántas marcaste de más.
>
> Es una sesión simulada del participante 2 con la app actual (A), en T1, que lo logró en 121 s. Una duda es un momento en que la persona se detiene, vuelve atrás, lee en voz alta o pregunta. Una de tus marcas coincide con una del moderador si están a 6 segundos o menos.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-lab-2

### Práctica (en el navegador): Observa a una persona usar una app y piensa en voz alta con ella

Pide permiso a una persona cercana (familiar o colega) para mirar cómo hace una tarea real en una app que use poco, por ejemplo reservar una mesa o pagar un servicio en la web de un proveedor. No hace falta nada más que un teléfono o un navegador. **No grabes ni guardes datos personales**: ella decide qué pantalla muestra y puede parar cuando quiera. Anota a mano.

1. Escribe antes la tarea con motivo y final, como en el guion (sin nombrar botones).
2. Pídele que piense en voz alta y no la ayudes: si pregunta, responde «¿qué esperarías que pase?».
3. Con un reloj, anota la hora de cada duda, cada error y cada frase que te parezca reveladora.
4. Al terminar, pregúntale qué fue lo peor y qué fue lo mejor.

**Qué observar:** cuántas veces estuviste a punto de ayudar y cuántas de esas ayudas habrían tapado un problema real de la app. Compara cuántas dudas anotaste en los primeros dos minutos con las que anotaste después: al principio la persona suele hablar mucho y luego se concentra y calla; es la señal de que la voz alta se escapa justo cuando la tarea se complica.

## Moderadas y no moderadas, presenciales y remotas

Una prueba se puede organizar en dos ejes. El primero es quién conduce. En una prueba **moderada** (*moderated*) una persona del equipo acompaña a cada participante: puede preguntar por qué, repetir la tarea y aclarar lo que no se entendió. En una prueba **no moderada** (*unmoderated*) el participante sigue las instrucciones por su cuenta, solo, y una herramienta registra lo que hace en pantalla, sus clics y sus tiempos; hay productos del mercado para esto, como UserTesting, Maze o Lookback, con distintos grados de grabación y encuesta. El segundo eje es dónde: **presencial** (*in person*), en un cuarto con la persona, o **remota** (*remote*), cada quien en su casa con una videollamada.

|  | Moderada | No moderada |
|---|---|---|
| **Qué da** | El porqué: se puede preguntar y profundizar | El cuánto: muchas personas, rápido y barato |
| **Riesgo** | Sesgo del moderador; pocas sesiones por día | Sin nadie que repare una tarea mal entendida |
| **Sirve para** | Descubrir problemas en un diseño que se está formando | Medir tiempos y éxito en un diseño ya estable |

Lo presencial muestra el cuerpo (el gesto de duda, el teléfono sostenido con una mano) y controla el equipo; lo remoto llega a quien no puede viajar y deja ver el entorno real, a costa de la conexión, del micrófono y de que el moderador no ve las manos. Para don Aurelio, que usa una tableta con la letra grande, una sesión remota en su propia tableta tiene un valor que un laboratorio no da: **es su tableta, con su configuración**.

La elección depende de la pregunta. «¿Dónde se pierde la gente?» se contesta mejor con una sesión moderada. «¿Cuántos de 200 pacientes logran cancelar una cita?» pide una prueba no moderada, o la analítica del [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html). Muchos equipos combinan las dos: primero cinco sesiones moderadas para encontrar problemas, luego una prueba no moderada más amplia para medirlos.

## Métricas: tasa de éxito, tiempo en la tarea, errores

Las tres métricas de desempeño salen directo de la definición de usabilidad de la norma ISO (*International Organization for Standardization*) 9241-11 ([capítulo 1](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html)): la **eficacia** es si la persona lo logró, la **eficiencia** es cuánto le costó, y los **errores** dicen dónde se desvió. La **satisfacción** se mide con cuestionarios, la siguiente sección.

La **tasa de éxito** (*task success rate*) es la fracción de participantes que cumplieron la tarea según el criterio fijado antes. Se puede refinar con grados (completó solo, con ayuda, no completó), pero un binario claro es lo más legible. Fíjate en que «terminó» no es «lo logró»: en la app actual, dos participantes dieron «Confirmar» y creyeron haber terminado, pero habían agendado el día equivocado. Cuentan como fracaso.

El **tiempo en la tarea** (*time on task*) se mide desde que la persona empieza hasta que declara que terminó. Se calcula solo con quien **completó** la tarea (los demás se rindieron, o se interrumpieron, y su tiempo no mide nada) y se informa con cuidado: los tiempos tienen una cola larga a la derecha, y con pocos datos conviene mirar la mediana o la media geométrica, además de la media. Los **errores** (*errors*) son las desviaciones del camino, y conviene contarlos por tipo: aquí hubo un error de lectura de la fecha (problema 2) en T1 y un error de búsqueda de «Cancelar» (problema 1) en T2.

|  | A, la app actual | B, el rediseño |
|---|---|---|
| Éxito en T1 | 3 de 5 (60 %) | 5 de 5 (100 %) |
| Tiempo en T1 (quienes completan) | 88, 121 y 74 s; media 94,3 s | 38, 45, 33, 51 y 40 s; media 41,4 s |
| Errores | 2 agendaron el día equivocado (03/04 leído como 3 de abril y como 4 de marzo) | ninguno en T1 |
| T2, cancelar la cita del jueves | 2 no encontraron «Cancelar» | los cinco la encontraron |
| SUS | 42,5; 55,0; 60,0; 47,5; 57,5. Media 52,5 | 85,0; 77,5; 90,0; 72,5; 82,5. Media 81,5 |

*Diagrama: **La prueba de T1, cinco personas por versión.** Izquierda: éxito (3 de 5 frente a 5 de 5, con intervalos de confianza enormes con cinco personas). Centro: el tiempo de quienes completaron, un punto por persona y la media como una raya: 94,3 s en A y 41,4 s en B. Derecha: el SUS de cada participante y su media (52,5 y 81,5) frente al promedio de referencia, 68.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-3))

Una cautela sobre los números pequeños. Con cinco personas, «3 de 5» no es el 60 %: es un valor entre aproximadamente el 23 % y el 88 % (intervalo de confianza del 95 %, calculado con el método de Wald ajustado). Y «5 de 5» no es el 100 %: es entre el 51 % y el 100 %. Las cifras de arriba son ejemplos del curso y se leen como **hallazgos**, no como pruebas de hipótesis: que A pierde dos de cada cinco por la fecha es una razón excelente para arreglar la fecha, no una cifra para publicar. Decidir si el rediseño es mejor «en general» es la pregunta del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html), con más participantes y una prueba estadística.

## Cuestionarios: SUS, SEQ y NASA-TLX

Las métricas de desempeño dicen qué pasó; no dicen cómo se sintió la persona. Para eso hay **cuestionarios estandarizados**: baterías cortas, validadas por décadas de uso, con las que se pueden comparar resultados entre estudios. Inventar las preguntas propias en cada prueba es tentador, pero pierde esa comparabilidad.

El más usado es la **escala de usabilidad del sistema** (*System Usability Scale*, **SUS**), que John Brooke publicó en 1996 como un instrumento «rápido y sucio»: diez afirmaciones, cada una con cinco opciones de «totalmente en desacuerdo» (1) a «totalmente de acuerdo» (5), que se responde al final de la sesión, sobre el sistema completo. Las afirmaciones alternan: las impares son positivas («creo que me gustaría usar este sistema con frecuencia», «lo encontré fácil de usar») y las pares son negativas («lo encontré innecesariamente complejo», «necesitaría ayuda de una persona técnica»). La alternancia obliga a leer cada una y evita contestar siempre lo mismo.

El puntaje convierte las diez respuestas en un número entre 0 y 100. Cada ítem aporta de 0 a 4 puntos: los impares valen $r - 1$ y los pares valen $5 - r$. Se suman las diez contribuciones (máximo 40) y se multiplica por 2,5:

$$
\text{SUS} = 2{,}5\left[\sum_{i\ \text{impar}} (r_i - 1) + \sum_{i\ \text{par}} (5 - r_i)\right]
$$

Con las respuestas del participante 1 en la app actual, [3, 4, 3, 3, 2, 4, 3, 2, 3, 4], las contribuciones de los ítems 1 a 10 son 2, 1, 2, 2, 1, 1, 2, 3, 2, 1: suman 17 y por 2,5 dan **42,5**. Las del participante 1 en el rediseño, [4, 2, 5, 1, 4, 2, 4, 1, 4, 1], suman 34 y dan **85,0**.

*Diagrama: **Cómo se calcula el SUS.** Para el participante 1 de cada versión, lo que aporta cada ítem (de 0 a 4) y la suma por 2,5: 42,5 en la app actual (A) y 85,0 en el rediseño (B). Los ítems con (+) son afirmaciones positivas y los de (−), negativas: en estos la respuesta se invierte.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-4))

Dos advertencias. El puntaje **no es un porcentaje** (un 70 no es «70 % de usabilidad»): es una escala sin unidad cuya interpretación viene de la comparación. Con unos 500 estudios, Sauro y Lewis encontraron que el promedio ronda los **68**; por debajo de 68 el sistema está por debajo de lo habitual, y de ahí la línea de la figura de la prueba. La app actual, con 52,5 de media, queda lejos del promedio; el rediseño, con 81,5, queda bien por encima. La segunda: el SUS mide **la impresión global**, no dice qué falló. Un 52,5 anuncia el problema y las observaciones del moderador dicen cuál es.

> **Laboratorio interactivo: Responde el SUS sobre la app y mira cómo se puntúa de 0 a 100**
>
> Elige la versión (A o B), mira su maqueta e imagina que acabas de agendar una consulta. Responde las diez afirmaciones: cada respuesta aporta de 0 a 4 puntos y el puntaje se actualiza en vivo sobre una escala de 0 a 100 con el promedio de referencia de 68. También puedes cargar las respuestas del participante 1 de cada versión (42,5 y 85,0) y comparar con las medias de la prueba (52,5 y 81,5).
>
> El SUS no es un porcentaje: un 68 es el promedio de unos 500 estudios, no un «68 % de usabilidad». Las medias de la prueba del capítulo (cinco participantes por versión) son 52,5 para A y 81,5 para B.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-lab-1

Dos cuestionarios más completan la caja de herramientas, ambos cortos y **por tarea**:

- **SEQ** (*Single Ease Question*, pregunta única de facilidad; Sauro y Dumas, 2009): una sola pregunta tras cada tarea, «en general, esta tarea fue…», con siete opciones de «muy difícil» (1) a «muy fácil» (7). Es la forma más barata de saber qué tarea dolió más, y se compara con el tiempo y el éxito de esa tarea.
- **NASA-TLX** (*Task Load Index*, índice de carga de tarea; Hart y Staveland, 1988): mide la carga de trabajo percibida en seis dimensiones (demanda mental, física y temporal, rendimiento, esfuerzo y frustración), cada una de 0 a 100. Muchos equipos usan la versión sin ponderar («*raw* TLX»), el promedio simple. Es el instrumento para cuando importa el esfuerzo, como en la tarea con una sola mano o con la letra grande, y encaja con la carga cognitiva del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html).

Regla práctica: SEQ después de cada tarea, SUS al final de la sesión, NASA-TLX solo cuando el costo mental es la pregunta.

### Práctica (en la terminal): Calcula el SUS de cinco participantes con un programa de Python

Vas a guardar tres archivos en una carpeta nueva: el programa `sus.py` y dos archivos CSV (*comma-separated values*, valores separados por comas) con las respuestas de los cinco participantes de A y de B (el participante 1 de cada una es el de este capítulo; las respuestas de los demás se construyeron para que den los puntajes de la prueba). Solo hace falta Python 3 (se descarga gratis de python.org); no usa red ni bibliotecas externas y no necesita entorno virtual.

```
import csv
import sys

def sus(r):
    return 2.5 * sum((x - 1) if i % 2 == 0 else (5 - x) for i, x in enumerate(r))

for ruta in sys.argv[1:]:
    with open(ruta, newline="", encoding="utf-8") as f:
        filas = list(csv.DictReader(f))
    puntajes = [sus([int(fila["p" + str(i)]) for i in range(1, 11)]) for fila in filas]
    media = sum(puntajes) / len(puntajes)
    de = (sum((x - media) ** 2 for x in puntajes) / (len(puntajes) - 1)) ** 0.5
    print(ruta, "puntajes:", puntajes, "media: %.1f" % media, "DE: %.1f" % de)
```

Guarda como `sus_a.csv`:

```
participante,p1,p2,p3,p4,p5,p6,p7,p8,p9,p10
1,3,4,3,3,2,4,3,2,3,4
2,3,4,4,2,2,3,4,2,4,4
3,4,4,3,2,3,3,4,1,4,4
4,3,4,3,2,2,3,3,2,3,4
5,4,3,4,4,3,3,4,2,3,3
```

y como `sus_b.csv`:

```
participante,p1,p2,p3,p4,p5,p6,p7,p8,p9,p10
1,4,2,5,1,4,2,4,1,4,1
2,3,2,4,2,3,1,4,1,4,1
3,5,2,5,1,4,2,4,1,5,1
4,3,1,5,2,4,3,3,1,3,2
5,4,2,5,1,4,2,4,1,3,1
```

```
# Windows (PowerShell)
python sus.py sus_a.csv sus_b.csv

# macOS y Linux
python3 sus.py sus_a.csv sus_b.csv
```

1. Cambia el 4 de la primera fila de `sus_a.csv` (el ítem 2 del participante 1) por un 2 y vuelve a correrlo: ¿cuánto sube su puntaje?
2. Agrega una fila con tus propias respuestas sobre una app que uses a diario.

**Qué observar:** la salida da las medias de este capítulo, 52,5 para A y 81,5 para B, con desviaciones estándar de 7,3 y 6,8. El paso 1 sube el puntaje de 42,5 a 47,5: un ítem negativo bajó de 4 a 2 y su contribución pasó de 1 a 3, dos puntos más por 2,5. Si respondes todo 3, el puntaje es 50: la mitad exacta, no «aprobado».

## Cinco usuarios bastan, a veces: el modelo de Poisson de descubrimiento de problemas

¿Cuántas personas hay que sentar? Nielsen y Landauer (1993) revisaron once proyectos y vieron algo regular: cada participante nuevo encuentra, en gran parte, los mismos problemas que los anteriores, y cada vez descubre menos nuevos. Lo modelaron así. Si cada participante tiene una probabilidad $\lambda$ de toparse con un problema dado, la fracción de problemas descubiertos tras $n$ participantes es

$$
D(n) = 1 - (1 - \lambda)^n
$$

Es la probabilidad de que un problema lo haya visto **al menos uno** de $n$ (uno menos la probabilidad de que nadie lo vea). Con el valor promedio que ellos encontraron, $\lambda = 0{,}31$, **cinco usuarios descubren el 84,4 %** de los problemas, de ahí el famoso «cinco usuarios bastan» de Nielsen. La curva sube rápido y se aplana: 1 usuario, 31,0 %; 3, 67,1 %; 5, 84,4 %; 10, 97,6 %. Los primeros cinco rinden mucho; los siguientes, poco. De ahí el consejo práctico: en vez de una prueba de 15 personas, **tres rondas de 5**, arreglando entre una y otra.

*Diagrama: **Problemas descubiertos con $n$ usuarios.** La curva de $1 - (1 - \lambda)^n$ con $\lambda = 0{,}31$ (azul) y con $\lambda = 0{,}10$ (rosa). Con cinco usuarios, la primera llega al 84,4 % y la segunda solo al 41,0 %. A la derecha, la tabla para 1, 2, 3, 5, 8, 10 y 15 usuarios.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-5))

La frase «cinco bastan» tiene letra pequeña, y es la sección más mal citada del campo. El modelo supone que los problemas son **igual de probables** para todos los participantes y que $\lambda$ vale 0,31. Si los usuarios son muy distintos (Paola con una mano, don Aurelio con lentes), los problemas dejan de ser igual de probables y las muestras de cinco dejan de ser iguales: Faulkner (2003), con 60 participantes y cien muestras de cinco tomadas al azar, vio que en promedio cinco hallaban el 85 %, pero que según el grupo la cifra iba de casi el 100 % a solo el 55 %. Y si los problemas son más difíciles de ver ($\lambda = 0{,}10$, un problema que le pasa a uno de cada diez), cinco usuarios hallan apenas el 41,0 %. Para una interfaz compleja o con muchos tipos de usuarios, se prueban cinco **por tipo de usuario**.

Además, «descubrir el 85 % de los problemas» **no** es «los arreglé»: es que quedan visibles. Y las pruebas con cinco personas sirven para encontrar problemas, no para medir tiempos ni éxito con precisión: lo que Nielsen mismo recomienda para medir cifras (unos 20 usuarios) es mucho más que cinco. Los dos usos son distintos: la **prueba formativa** (*formative*) busca problemas para corregirlos, y con cinco rondas pequeñas rinde; la **prueba sumativa** (*summative*) mide con precisión para decidir, y pide más personas.

> **Laboratorio interactivo: La curva 1 − (1 − p)ⁿ: mueve la probabilidad de detección y el número de usuarios**
>
> Con p = 0,31 y n = 5 el laboratorio da 84,4 %; con p = 0,10, 41,0 %. Mueve p y n, mira cuántos usuarios hacen falta para llegar al 85 % o al 99 %, y pulsa «Simular una prueba»: reparte 20 problemas entre los participantes con una semilla fija y compara lo que se halló con lo que predice la fórmula.
>
> La curva es 1 − (1 − p)ⁿ. La línea punteada es la de referencia con p = 0,10. Los puntos naranja son una prueba simulada con 20 problemas escondidos: cada participante encuentra cada problema con probabilidad p, con una semilla fija que cambia en cada pulsación.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-lab-3

### Práctica (en la terminal): Simula la curva de descubrimiento con Python

Guarda este programa como `descubrir.py`. Simula 2.000 pruebas con 20 problemas escondidos en la app, y en cada prueba cada participante encuentra cada problema con probabilidad $\lambda$. Calcula qué fracción se descubre con 1, 3, 5 y 10 participantes. Solo usa la biblioteca estándar.

```
import random

random.seed(9)

def descubrir(lam, n, problemas=20, pruebas=2000):
    total = 0
    for _ in range(pruebas):
        hallados = set()
        for _ in range(n):
            for p in range(problemas):
                if random.random() < lam:
                    hallados.add(p)
        total += len(hallados) / problemas
    return total / pruebas

for lam in (0.31, 0.10):
    print("lambda", lam, [round(100 * descubrir(lam, n), 1) for n in (1, 3, 5, 10)])
```

```
# Windows (PowerShell)
python descubrir.py

# macOS y Linux
python3 descubrir.py
```

1. Compara la salida con la fórmula: para $\lambda = 0{,}31$ y $n = 5$, $1 - 0{,}69^5 = 0{,}844$.
2. Cambia `lam` a 0.5 y a 0.05 y mira cómo cambia el número de usuarios que hace falta para pasar del 85 %.

**Qué observar:** la simulación da 31,0; 67,2; 84,3 y 97,6 % para $\lambda = 0{,}31$ (la fórmula: 31,0; 67,1; 84,4; 97,6) y unos 10, 27, 40 y 65 % para $\lambda = 0{,}10$ (la fórmula: 10,0; 27,1; 41,0; 65,1). Las diferencias de décimas son el azar de 2.000 pruebas. El modelo es lo que sale de una moneda por problema y por participante, y la realidad es más desigual.

## Del hallazgo a la recomendación: un informe que se lea

Una prueba solo cambia el diseño si el informe lo lee quien decide. El camino es corto: observar, anotar cada hallazgo con su evidencia, **agrupar** los hallazgos por problema (cinco notas distintas pueden ser el mismo problema), asignar una **severidad** (se usa la escala de 0 a 4 de Nielsen del [capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html), con el cuidado de juzgar frecuencia, impacto y persistencia), escribir una recomendación y armar el informe.

*Diagrama: **De lo que se vio a lo que se hace.** Arriba, los seis pasos, del trabajo de observación al informe de una página. Abajo, un hallazgo completo con las cuatro partes de una buena entrada: qué pasó, la evidencia (con cuántos de cuántos), la severidad y una recomendación concreta. El ejemplo es el problema 2, la fecha escrita a mano.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html#09-diagrama-6))

Un hallazgo bien escrito tiene cuatro partes. **Qué pasó**, en una frase sobre el comportamiento, no sobre la persona: «2 de 5 participantes agendaron el día equivocado», no «los usuarios no saben leer fechas». **Evidencia**: cuántos de cuántos, una cita textual y el momento. **Severidad**, con su razón. **Recomendación**, concreta y que se pueda hacer. Fíjate en la diferencia entre dos recomendaciones: «mejorar el formato de la fecha» no dice nada; «elegir el día en una tira de 7 días con el día escrito y confirmar con "martes 14 de abril"» se puede construir el lunes.

Cuatro cuidados para que el informe se lea:

- **Primero lo importante.** Una página con los tres o cuatro problemas más graves y qué hacer, y el detalle en un anexo. El informe de 60 páginas se archiva.
- **También lo que funciona.** Lo que salió bien se conserva si se dice: B logró 5 de 5, y el equipo debe saber que la tira de 7 días no se toca.
- **Evidencia, no opiniones.** Un clip de 20 segundos de alguien perdido convence más que un párrafo, y es más justo con el participante si se muestra sin su nombre.
- **El hallazgo no es la solución.** Se describe el problema y se propone una salida, pero el equipo puede ver otra mejor. Dos informes de dos equipos distintos sobre la misma prueba rara vez coinciden en las recomendaciones: lo que sí debe coincidir es la lista de problemas observados.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de producto hacen pruebas pequeñas y frecuentes: una mañana por semana, cinco personas por ronda, el informe en una página y los clips en un tablero compartido. Las pruebas remotas moderadas se hacen con una videollamada común; las no moderadas, con plataformas de pruebas (UserTesting, Maze, Lookback) o con un prototipo de Figma que registra clics. El SUS se aplica casi siempre al final, y la tendencia entre versiones importa más que un valor aislado: pasar de 52,5 a 81,5 es la historia; 81,5 solo es una cifra. Para saber **cuántos** pacientes logran agendar, la prueba cede el sitio a la analítica y a los experimentos del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html).

## La idea clave

Una prueba de usabilidad pone a personas parecidas a los usuarios frente a tareas realistas, con un guion que no dirige, y mira lo que **hacen**: si lo logran (éxito), cuánto les cuesta (tiempo de quienes completan) y dónde se desvían (errores), y cómo lo sienten (SUS al final, SEQ por tarea). Con cinco participantes por ronda se descubre en promedio el 84,4 % de los problemas si cada uno topa con un problema dado con probabilidad 0,31: sirven para corregir, no para medir con precisión. Lo que se informa son hallazgos con su evidencia, su severidad y una recomendación concreta. Lo que hacen las personas corrige lo que el equipo creía.

## Pruébate

### Pruébate

- **¿Qué falla en esta tarea: «Pulsa “Cancelar” en el menú ⋮ de la cita del jueves»?**
  Respuesta: Nombra el botón y su ubicación, es decir, dirige. Lo que se quiere medir es si la persona **encuentra** cómo cancelar; la tarea correcta es «cancela la cita del jueves».
- **Un participante respondió el SUS [4, 2, 5, 1, 4, 2, 4, 1, 4, 1]. ¿Cuál es su puntaje?**
  Respuesta: Los ítems impares aportan $r - 1$: 3, 4, 3, 3 y 3, que suman 16. Los pares aportan $5 - r$: 3, 4, 3, 4 y 4, que suman 18. La suma es 34 y el SUS es $34 \times 2{,}5 = 85{,}0$.
- **¿Por qué el tiempo de A se calcula solo con 3 de los 5 participantes?**
  Respuesta: Porque dos no completaron la tarea (agendaron el día equivocado): su tiempo no mide cuánto cuesta lograrla. Por eso se informa junto con la tasa de éxito, 3 de 5.
- **Con $\lambda = 0{,}31$, ¿cuántos usuarios hacen falta para encontrar por lo menos el 95 % de los problemas?**
  Respuesta: $1 - 0{,}69^n \ge 0{,}95$ da $n \ge \ln 0{,}05 / \ln 0{,}69 \approx 8{,}1$, es decir, 9 usuarios (con 8, 94,9 %).
- **¿Por qué mezclar tiempos de tareas con y sin pensar en voz alta en una misma media es un error?**
  Respuesta: Hablar mientras se trabaja cambia el tiempo (suele alargarlo y reducir errores), así que las dos condiciones no son comparables.
- **¿Cuántos usuarios hacen falta para descubrir el 95 % de los problemas que le ocurren a una de cada diez personas ($\lambda = 0{,}10$)?**
  Respuesta: $n \ge \ln 0{,}05 / \ln 0{,}9 \approx 28{,}4$: 29 usuarios. Cinco solo detectan el 41,0 % de esos problemas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se pondera el NASA-TLX completo (las 15 comparaciones por pares) y cuándo compensa frente a la versión sin ponderar?
   Pista: busca «NASA-TLX weighting pairwise comparisons raw TLX».
2. ¿Qué es el método de Wald ajustado y por qué se usa para intervalos de confianza de un porcentaje con pocos participantes?
   Pista: busca «adjusted Wald interval task completion small sample Sauro Lewis».
3. ¿Qué es el efecto del observador (efecto Hawthorne) en una prueba de usabilidad y cómo se reduce?
   Pista: busca «Hawthorne effect usability testing».
4. ¿Qué muestran los estudios CUE de Rolf Molich sobre cuánto coinciden equipos distintos al evaluar el mismo sitio?
   Pista: busca «Molich CUE comparative usability evaluation».
5. ¿Qué cuestionarios hay para medir la experiencia de usuario más allá del SUS, como el UEQ (*User Experience Questionnaire*) o el UMUX (*Usability Metric for User Experience*)?
   Pista: busca «UEQ UMUX-LITE questionnaire».

## Para saber más

### Para saber más

- [Usability.gov, «System Usability Scale»](https://www.usability.gov/how-to-and-tools/methods/system-usability-scale.html) · una guía breve para aplicar y puntuar el SUS, en inglés
- [Nielsen, «Why You Only Need to Test with 5 Users»](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) · el argumento del 84,4 % y el consejo de las rondas pequeñas, en inglés
- [Nielsen, «Thinking Aloud: The #1 Usability Tool»](https://www.nngroup.com/articles/thinking-aloud-the-1-usability-tool/) · cómo se pide y se modera pensar en voz alta, en inglés
- [Faulkner, «Beyond the five-user assumption» (2003)](https://doi.org/10.3758/BF03195514) · el estudio con 60 participantes que mostró cuánto varían las muestras de cinco, en inglés
