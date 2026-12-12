---
titulo: "Evaluación por inspección: heurísticas y recorrido cognitivo"
curso: "Interacción humano-computador"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluación por inspección: heurísticas y recorrido cognitivo

*Un solo experto, revisando la app de citas de la clínica durante una hora, encuentra tres de sus diez problemas de usabilidad. Tres expertos, cada uno por su cuenta, encuentran siete u ocho. Cinco, casi nueve. Y ninguno necesitó reclutar un paciente, ni una sala, ni un día de pruebas. La inspección es la manera más barata de saber qué está mal en un diseño antes de ponerlo frente a una persona, y su fuerza no viene de un experto brillante sino de varios que miran por separado y juntan lo que ven.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Evaluar sin usuarios: rápido, barato e incompleto

Hay dos maneras de averiguar si un diseño funciona: **mirar a las personas usarlo** (las pruebas de usabilidad del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html), los experimentos del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html)) o **hacer que expertos lo revisen** sin personas. La segunda familia se llama **métodos de inspección** (*usability inspection methods*): especialistas examinan la interfaz con un criterio explícito y listan los problemas que prevén.

> **Imagínalo así.** Antes de que un edificio se abra, un inspector recorre la obra con una lista: salidas de emergencia, anchura de las puertas, extintores, señales. No necesita que entren cien visitantes para saber que falta una salida; la falta se ve en el plano. Pero ningún inspector sabe en qué rincón se va a perder la gente un lunes de lluvia: eso solo lo muestra la gente. La inspección ve lo que las reglas predicen; la prueba con personas ve lo que ocurre.

La inspección tiene ventajas claras: **no requiere participantes** (no hay que reclutar, ni pagar, ni cuidar datos de personas), se puede hacer sobre un boceto o un prototipo de papel ([capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html)) mucho antes de que exista código, tarda horas y no días, y encuentra problemas que las pruebas con cinco personas pueden no encontrar. Y tiene límites igual de claros. Los expertos **no son los usuarios**: pueden marcar como problema algo que a don Aurelio no le estorba (**falsa alarma**, *false positive*) y pasar por alto algo que solo se ve al mirar a una persona de 71 años intentar leer la pantalla con lentes. No dice cuánto cuesta un problema en tiempo ni en abandono, y depende de la calidad y la independencia de los evaluadores. Por eso se la considera **complemento** de las pruebas y no reemplazo: la inspección limpia lo evidente, y las pruebas gastan su tiempo, que es más caro, en lo que queda.

Los tres métodos de este capítulo son los más usados:

- La **evaluación heurística** (*heuristic evaluation*), de Nielsen y Molich (1990): cada experto recorre la interfaz y juzga cada elemento con una lista corta de principios generales (las **heurísticas**, reglas empíricas de buen diseño). Se organiza por pantallas.
- El **recorrido cognitivo** (*cognitive walkthrough*), de Lewis y Polson (1990), refinado por Wharton y colegas (1994): el experto se pone en el lugar de una persona nueva y, paso a paso de una tarea, pregunta si esa persona sabría qué hacer. Se organiza por tareas.
- La **revisión con guías y listas de control** (*guideline review*, *checklist*): se compara la interfaz con reglas escritas, como las guías de plataforma o las pautas de accesibilidad WCAG (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web).

La evaluación heurística tiene un proceso con tres momentos, y ese orden es la mitad del método: primero cada evaluador trabaja **solo**, después el grupo **consolida** lo encontrado y por último se asigna la **severidad**.

*Diagrama: **La evaluación heurística: individual, consolidación, severidad.** (1) El coordinador prepara las tareas (T1, T2, T3), las pantallas y las diez heurísticas. (2 y 3) Cada evaluador, por su cuenta, hace dos pasadas: una por el flujo de las tareas y otra pantalla por pantalla, y escribe una lista propia con la heurística que viola cada problema. (4) En una reunión, el grupo une duplicados y deja un solo nombre por problema. (5) Cada uno puntúa la severidad de 0 a 4 por separado, y se promedia. (6) El informe ordena los problemas por severidad, con una recomendación cada uno.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-diagrama-1))

Se recomienda que cada evaluador dedique de una a dos horas, que las pasadas sean al menos dos (la primera para entender el flujo, la segunda para fijarse en los detalles) y que **nadie comparta su lista antes de terminar**. Si se habla antes, todos encuentran lo mismo y se pierde exactamente la ventaja de tener varias miradas.

## Las diez heurísticas de Nielsen, una por una

Nielsen y Molich propusieron una lista de nueve principios en 1990. En 1994, Nielsen analizó 249 problemas de usabilidad reales y buscó qué principios los explicaban mejor; el resultado fue la lista de **diez heurísticas** (*ten usability heuristics*) que se usa hasta hoy, con los nombres en español que usa este curso. Para cada una va su ejemplo en la app de la clínica, con el número del problema de la lista del curso.

1. **Visibilidad del estado del sistema** (*visibility of system status*): el sistema informa qué pasa con una respuesta razonable y a tiempo. Es la retroalimentación del [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html). *Problema 4:* tras «Confirmar» no hay mensaje; la persona no sabe si quedó agendada. En B, una pantalla de confirmación con el día en letras.
2. **Correspondencia entre el sistema y el mundo real** (*match between system and the real world*): hablar el idioma de la persona, con sus palabras y su orden, no el del sistema. *Problema 9:* «slot», «servicio CG-30» (código interno de la Consulta general). En B, «hora» y «Consulta general».
3. **Control y libertad del usuario** (*user control and freedom*): las personas se equivocan y necesitan una «salida de emergencia» marcada: deshacer, rehacer, cancelar. *Problema 8:* «Cancelar» borra la cita al instante, sin confirmar ni deshacer. En B, «Deshacer» unos segundos.
4. **Consistencia y estándares** (*consistency and standards*): lo igual se llama y se ve igual, y se siguen las convenciones de la plataforma. Un botón «Cancelar» que en una pantalla cancela la cita y en otra cierra el diálogo rompe esta regla; también un campo de fecha que no se parece a ninguno que la persona conozca.
5. **Prevención de errores** (*error prevention*): mejor que un buen mensaje de error es un diseño que evita el error ([capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html)). *Problemas 2, 5 y 10:* la fecha escrita a mano (se puede escribir una imposible o confundir 03/04), los botones de 24 px pegados (se toca el de al lado) y la sesión que vence sin avisar y borra lo escrito. En B, una tira de 7 días, botones grandes y un borrador que no se pierde.
6. **Reconocer en lugar de recordar** (*recognition rather than recall*): mostrar opciones, acciones y objetos para que la persona no tenga que memorizarlos ([capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)). *Problema 1:* «Cancelar» escondido en un menú ⋮ obliga a recordar que ahí está. En B, a la vista.
7. **Flexibilidad y eficiencia de uso** (*flexibility and efficiency of use*): aceleradores para el experto, invisibles para el novato (atajos, valores recordados). Para la recepcionista, que agenda decenas de citas al día, importa; en la lista de los diez problemas ninguno cae aquí como causa principal.
8. **Diseño estético y minimalista** (*aesthetic and minimalist design*): cada unidad extra de información compite con las relevantes y disminuye su visibilidad. *Problemas 3 y 6:* el registro de 12 campos antes de ver horarios (casi todo sobra en ese momento) y el texto gris claro de 12 px que no se lee. En B, un registro mínimo después de elegir.
9. **Ayudar a reconocer, diagnosticar y recuperarse de errores** (*help users recognize, diagnose, and recover from errors*): mensajes en lenguaje claro, que indiquen el problema con precisión y sugieran una solución ([capítulo 7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html)). *Problema 7:* «Error 409». En B, «Ese horario se acaba de ocupar; estos siguen libres».
10. **Ayuda y documentación** (*help and documentation*): lo mejor es que el sistema se use sin ayuda, pero si hace falta, que sea fácil de buscar, centrada en la tarea y corta. En una app de pocos pasos casi nunca es lo que falla primero: una buena evaluación también dice qué heurísticas **no** se violan.

*Diagrama: **Las diez heurísticas y los diez problemas de la app actual.** Cada problema de la lista cae sobre la heurística que mejor lo explica (entre paréntesis, los que caben también en una segunda heurística). Tres heurísticas concentran la mayoría: la prevención de errores (2, 5, 10), el diseño minimalista (3, 6) y las de control y reconocimiento. Dos, la flexibilidad y la ayuda, quedan sin ningún problema principal.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-diagrama-2))

Hay que decir algo de honestidad sobre la lista: **las heurísticas se solapan**. El problema 1 se puede ver como «reconocer en lugar de recordar» o como un fallo de «flexibilidad». El problema 10 cabe en «prevención de errores», en «visibilidad del estado» (nada avisa que la sesión vence) o en «control y libertad» (no hay salida). Dos expertos buenos no tienen por qué marcar la misma etiqueta, y no importa: la heurística **no es el resultado**, es el *medio* para que el evaluador mire con orden y explique por qué algo es un problema. Lo que importa es que se escriba el problema, dónde está y qué principio general viola; las etiquetas se reconcilian en la consolidación.

## Severidad: frecuencia, impacto y persistencia

Una lista de 30 problemas no sirve si todos parecen iguales. Hay que decidir por cuál empezar, y para eso Nielsen propone puntuar la **severidad** (*severity*) de cada problema combinando tres factores:

- **Frecuencia**: ¿lo encuentra casi todo el mundo o solo quien hace algo poco común?
- **Impacto**: cuando ocurre, ¿se resuelve con un clic más o se pierde la cita, el dinero o la salud?
- **Persistencia**: ¿la persona lo aprende la primera vez y lo evita, o la molesta cada vez que lo ve?

A estos se suma, en la versión completa, el **impacto en el mercado**: cuánto daña la imagen del producto. La escala resultante es la de cinco puntos de Nielsen:

| Puntaje | Nombre | Significado |
|---|---|---|
| 0 | No es un problema | No hay acuerdo en que sea un problema de usabilidad |
| 1 | Cosmético | Se arregla si hay tiempo extra |
| 2 | Menor | Baja prioridad |
| 3 | Mayor | Importante de arreglar: alta prioridad |
| 4 | Catástrofe | Hay que arreglarlo antes de lanzar |

*Diagrama: **Severidad de 0 a 4 y los problemas de la app actual.** Los tres factores (frecuencia, impacto, persistencia) alimentan un solo número. Con el juicio del curso, que es un ejemplo y no una medida, los problemas 2 (el día equivocado) y 8 («Cancelar» borra al instante) son catástrofes; los problemas 1, 3, 4, 5, 7 y 10 son mayores, y los problemas 6 y 9, menores.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-diagrama-3))

Dos hechos complican la severidad. El primero es que **un solo evaluador puntúa mal**: las notas de una persona varían mucho, y por eso la regla es que cada uno puntúe **por separado** y se **promedie**, con tres o más evaluadores. El segundo es que severidad y prioridad no son lo mismo: un problema de severidad 2 que cuesta diez minutos arreglar puede ir antes que uno de severidad 3 que cuesta tres meses. La severidad dice *qué tan grave*; la prioridad, *qué hacer primero*, y la decide el equipo con el costo delante.

Es momento de hacerlo. El laboratorio pone la app actual frente a ti con siete pantallas; tú eres uno de los evaluadores.

> **Laboratorio interactivo: Evaluación heurística de la app de citas: marca problemas, asigna la heurística y la severidad, y compara con la lista de expertos**
>
> Recorre las siete pantallas de la app actual y toca lo que creas un problema: para cada uno eliges la heurística y la severidad. Ojo: no todo lo que se puede tocar es un problema (hay botones y textos correctos entre los elementos, y anotarlos es una falsa alarma). Cuando termines, pulsa «Comparar con la lista de expertos»: ves cuántos de los diez problemas encontraste, cuántos se te pasaron, y si tu heurística y tu severidad coinciden con las de los expertos o con una alternativa razonable. Con el evaluador de ejemplo (6 de 10 problemas y una falsa alarma) puedes ver cómo se lee el resultado. Un solo evaluador casi nunca llega a diez: es lo que el laboratorio siguiente mide.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-lab-1

### Práctica (en el navegador): Haz una evaluación heurística de una página de reservas pública

Elige un servicio público en el que puedas llegar hasta el último paso de una reserva o un pedido sin registrarte ni pagar: la reserva de una mesa, un cine o un viaje en bus, el catálogo de una biblioteca. No escribas datos personales ni envíes nada. Necesitas una hoja de cálculo o papel con cuatro columnas: pantalla, problema, heurística (H1 a H10, la número 1 a la 10 de la lista) y severidad (0 a 4).

1. Primera pasada, solo el flujo: haz la tarea completa («reservar una mesa para el sábado») sin detenerte, y anota dónde dudaste.
2. Segunda pasada, pantalla por pantalla: recorre las diez heurísticas de este capítulo, una a la vez, sobre cada pantalla. Para cada problema escribe qué pasa, dónde y qué heurística viola.
3. Pon la severidad de cada problema con la escala de 0 a 4, pensando en frecuencia, impacto y persistencia.
4. Pide a una persona de confianza que haga lo mismo **por su cuenta** (sin ver tu lista) y junten las dos listas: marquen los problemas repetidos y los que solo uno encontró.

**Qué observar:** cuántos problemas encontró cada uno y cuántos son comunes. Con dos evaluadores lo habitual es que cada uno vea cosas que el otro no vio, y que algunas heurísticas (la 10, la 7) casi no aparezcan. Compara la tasa con la curva de la sección siguiente.

## Cuántos evaluadores: la curva de Nielsen y Landauer

Si un evaluador encuentra solo una parte de los problemas, ¿cuántos hacen falta? Nielsen y Landauer (1993) propusieron un modelo sencillo. Cada evaluador, independientemente, encuentra cada problema con la misma probabilidad $\lambda$ (en su estudio, el promedio fue cercano a 0,31 para pruebas con usuarios; el curso usa 0,35 para evaluadores heurísticos, un valor del modelo del curso, no un dato medido). La proporción de problemas encontrados por $n$ personas es

$$
P(n) = 1 - (1 - \lambda)^n
$$

La lógica es la de lanzar una moneda trucada: la probabilidad de que un problema se le escape a *todos* es $(1 - \lambda)^n$, y el complemento es la de que lo vea al menos uno. Con $\lambda = 0{,}35$: un evaluador halla el 35,0 %, dos el 57,7 %, tres el 72,5 %, cinco el 88,4 %, ocho el 96,8 % y diez el 98,7 %. La curva sube rápido y se aplana: del primer al tercer evaluador se ganan 37,5 puntos; del octavo al décimo, menos de dos. De ahí la regla de **tres a cinco evaluadores** independientes que recomienda Nielsen: añadir uno más cuesta lo mismo y rinde cada vez menos.

*Diagrama: **Cuántos evaluadores: 1 − (1 − λ)ⁿ.** La curva rosa es la del modelo del curso para evaluadores heurísticos (λ = 0,35): 35,0 % con uno, 72,5 % con tres, 88,4 % con cinco y 96,8 % con ocho. La azul es la de Nielsen y Landauer para usuarios en una prueba (λ = 0,31): con cinco usuarios, 84,4 %, el famoso «cinco bastan». La distancia entre las dos es pequeña porque los valores de λ son parecidos.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-diagrama-4))

Pero el modelo hace una suposición dudosa: que **todos los problemas son igual de fáciles de encontrar**. En la realidad unos saltan a la vista (el «Error 409») y otros solo los ve quien mira con cuidado (la fecha ambigua). Si los problemas son desiguales, los fáciles los ven todos y los difíciles casi nadie, y la curva real queda **por debajo** de la teórica. Spool y Schroeder (2001) y Faulkner (2003) mostraron que con cinco usuarios en un sitio concreto el porcentaje podía caer muy por debajo del 84 %: Faulkner, con muestras de cinco usuarios, vio desde un 55 % hasta un 99 % de los problemas. La regla «cinco bastan» no es una ley: es un promedio, y depende de $\lambda$. Con $\lambda = 0{,}10$, cinco personas solo hallan el 41,0 %. Cuanto más complejo el sistema, más variada la gente y más difíciles los problemas, más bajo es $\lambda$ y más evaluadores hacen falta; los cinco de Nielsen son **por ronda**, y varias rondas pequeñas (evaluar, arreglar, volver a evaluar) rinden más que una grande.

> **Laboratorio interactivo: La curva de evaluadores: suma evaluadores simulados y mira qué fracción de problemas se encuentra**
>
> Agrega evaluadores uno a uno y mira en la matriz qué problemas de la lista de la app actual encuentra cada uno, y cómo sube el porcentaje acumulado frente a la curva de la fórmula. Con λ = 0,35 y tres evaluadores se encuentran 8 de los 10 problemas (80 %), cerca del 72,5 % de la fórmula (es una sola simulación: el azar puede quedar por encima o por debajo); el primer evaluador, solo 3. Mueve λ a 0,10 para ver lo que pasa en un sistema difícil, y sube la desigualdad entre problemas para ver cómo la curva esperada (en rojo) se despega de la fórmula. Para llegar al 90 % con λ = 0,35 hacen falta 6 evaluadores.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-lab-2

### Práctica (en la terminal): Estima λ con los hallazgos de tu grupo y predice cuántos evaluadores faltan

Vas a guardar un programa de Python en `curva.py` (solo biblioteca estándar, sin `pip` ni entorno virtual). Los datos son tres evaluadores que revisaron la lista de diez problemas de la app actual; cámbialos por los de tu práctica anterior (si fueron dos, pon dos).

```
import math

# Problemas que halló cada evaluador (números de la lista de la app actual, de 1 a 10). Cambia por los tuyos.
hallazgos = {
    "evaluador 1": {1, 4, 6},
    "evaluador 2": {4, 5, 7, 8},
    "evaluador 3": {2, 4, 7},
}
total = 10

e = len(hallazgos)
union = set().union(*hallazgos.values())
lam = sum(len(h) for h in hallazgos.values()) / (e * total)

print(f"evaluadores: {e}   problemas halló el grupo: {len(union)} de {total} ({100 * len(union) / total:.0f} %)")
print(f"lambda estimado (promedio de lo que halla cada uno): {lam:.3f}")
print("sin ver todavía:", sorted(set(range(1, total + 1)) - union))
print()
print("n  predicho 1-(1-lambda)^n")
for n in (1, 2, 3, 5, 8, 10):
    print(f"{n:<2} {100 * (1 - (1 - lam) ** n):5.1f} %")

meta = 0.90
n90 = math.ceil(math.log(1 - meta) / math.log(1 - lam))
print(f"\nPara llegar al {meta:.0%} con esta lambda hacen falta {n90} evaluadores")
print(f"Con lambda = 0,35 (modelo del curso): {math.ceil(math.log(1 - meta) / math.log(1 - 0.35))}")
```

```
# Windows (PowerShell)
python curva.py

# macOS y Linux
python3 curva.py
```

1. Ejecuta el programa con los datos de ejemplo y anota λ y el porcentaje que halló el grupo.
2. Quita al evaluador 3 y vuelve a ejecutar: ¿cuánto baja la fracción hallada y qué problemas se pierden?
3. Pon tus propios hallazgos y compara tu λ con 0,35.

**Qué observar:** con los datos de ejemplo, λ sale 0,333 (cada evaluador halla un tercio), el grupo encontró 7 de 10 (70 %) y la fórmula predice 70,4 % con tres: casi lo mismo. Todavía no se vieron los problemas 3, 9 y 10, y para llegar al 90 % harían falta 6 evaluadores. Con una muestra tan chica, λ es una estimación gruesa: otro grupo de tres obtendría otro valor.

## El recorrido cognitivo: las cuatro preguntas paso a paso

La evaluación heurística mira la interfaz; el **recorrido cognitivo** mira una **tarea**. Lewis y Polson lo propusieron en 1990 a partir de la teoría del aprendizaje por exploración: una persona que usa una interfaz nueva no lee el manual, **explora** y elige la acción que le parece más cercana a su meta. Si la interfaz no hace visible esa acción, falla. El método tiene cuatro pasos de preparación y un recorrido.

1. **Quién es la persona:** un usuario concreto, con lo que sabe y no sabe. En el curso, Paola (34 años, con una mano, en el bus) o don Aurelio (71 años, con letra grande, le cuesta la fecha escrita a mano).
2. **Qué tarea:** una de T1, T2 o T3.
3. **La secuencia correcta de acciones:** los pasos que un diseñador sabe que llevan a la meta. «Cancelar la cita del jueves» en A: ir a Mis citas, abrir el menú ⋮ de la cita, tocar Cancelar.
4. **El recorrido:** para **cada** paso, se responden cuatro preguntas (Wharton y colegas, 1994) y se escribe una **historia de éxito o de fracaso**.

Las cuatro preguntas son:

- **P1.** ¿Intentará la persona lograr el efecto correcto? (¿sabe que lo que quiere hacer es cancelar?)
- **P2.** ¿Notará que la acción correcta está disponible? (¿ve el botón o el menú?)
- **P3.** ¿Asociará la acción correcta con el efecto que busca? (¿entiende que «Cancelar» sirve para lo que quiere?)
- **P4.** Si la acción se hace bien, ¿verá que avanza hacia su meta? (¿hay retroalimentación?)

P1 a P4 son las cuatro preguntas del método, no personas.

Se reconoce enseguida el ciclo de acción de Norman del [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html): las preguntas P2 y P3 son el **golfo de ejecución** (*gulf of execution*: ¿encuentro cómo hacerlo?), y la P4, el **golfo de evaluación** (*gulf of evaluation*: ¿veo qué pasó?). Eso explica el método: busca los puntos donde se abre un golfo.

*Diagrama: **Recorrido cognitivo de un paso.** El paso es el 2 de la tarea T2 en la app actual: «abrir el menú ⋮ de la cita». P1: la persona quiere cancelar, sí. P2: ¿nota la acción? No: el menú de tres puntos no dice qué contiene (problema 1). Ahí se corta con una historia de fracaso («busco en Mi cuenta y me rindo»). En el rediseño no hay menú: «Cancelar» está a la vista, con ese nombre, y aparece un «Deshacer» como retroalimentación.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html#08-diagrama-5))

Un recorrido se anota en una tabla de cuatro columnas por paso. El resultado para el paso 2 de T2 en A («abrir el menú ⋮ de la cita») queda así: P1 sí, P2 **no** («el menú ⋮ no dice qué contiene»: problema 1), P3 no evaluable, P4 no evaluable; historia de fracaso: don Aurelio, con la tableta, no toca un símbolo que no entiende. Y para el paso 3 («tocar Cancelar»), aunque la persona llegara, P4 también falla: el «Cancelar» borra la cita sin decirle nada (problema 8) y no sabe si cancelar «funcionó». Cada fallo se convierte en un problema con su heurística (P2: reconocer en lugar de recordar; P3: correspondencia con el mundo real; P4: visibilidad del estado).

Diferencias con la evaluación heurística, para elegir cuál usar:

- El recorrido es **por tarea y por persona**, así que encuentra cosas que la heurística pasa por alto (un orden de pasos antinatural), pero ve solo lo que está en la ruta que se recorre.
- Es **más lento**: cada paso de cada tarea lleva cuatro preguntas. Spencer (2000) propuso una versión **aligerada** (*streamlined cognitive walkthrough*) con solo dos preguntas por paso (¿sabrá qué hacer? y ¿verá que progresa?) para equipos con prisa.
- Funciona bien con **prototipos de papel** y pantallas sueltas, porque solo necesita la secuencia de pantallas.
- Es mejor para **aprender sin manual** (una app de citas, un cajero), menos para sistemas de expertos que se usan todos los días.

## Revisión con guías y listas de control

El tercer método es el más simple: se **compara** la interfaz con una lista de reglas escritas por otros. Las listas tienen una ventaja grande, que es que **cualquiera puede aplicarlas** sin ser experto y que se pueden **automatizar** en parte, y una limitación igual de grande: una lista verifica que se cumple una regla, no que la tarea funciona. Una pantalla puede cumplir todo y aun así no servir.

Las fuentes más usadas:

- Las **ocho reglas de oro** de Shneiderman (por ejemplo: buscar la consistencia, permitir atajos, ofrecer retroalimentación informativa, diseñar diálogos que cierren, prevenir errores, permitir deshacer con facilidad, dar control a la persona y reducir la carga de la memoria de corto plazo). Cubren casi lo mismo que Nielsen con otra redacción.
- Los **principios de diálogo de la norma ISO (*International Organization for Standardization*, Organización Internacional de Normalización) 9241-110**: adecuación a la tarea, autodescripción, conformidad con las expectativas, controlabilidad, tolerancia a los errores y otros.
- Los **principios de ingeniería cognitiva** de Gerhardt-Powals (1996), centrados en reducir la carga de la persona.
- Las **guías de plataforma**: Material Design (Google), las *Human Interface Guidelines* (Apple) y los **sistemas de diseño** de cada organización, que dan componentes y reglas ya probadas.
- Las **pautas de accesibilidad WCAG** como lista de control: contraste mínimo de 4,5:1 para el texto normal, tamaño de los blancos táctiles, etiquetas de los campos. Hay herramientas automáticas, como Lighthouse (en las herramientas de desarrollo de Chrome) o axe, que revisan una parte (según las estimaciones, entre un tercio y la mitad de los problemas), y el resto exige un humano. El texto gris claro de 12 px de la app actual (problema 6) lo marcaría una herramienta automática; que «Cancelar» esté escondido, no. La implementación va en [Páginas web](https://aaramirez.github.io/paginas-web/temario.html) y [Frontend](https://aaramirez.github.io/frontend/09-accesibilidad.html).

Ninguno de los tres métodos reemplaza a los otros; se combinan según lo que se quiera saber:

| Método | Qué mira | Quién lo hace | Cuándo | Qué no ve |
|---|---|---|---|---|
| Evaluación heurística | cada pantalla frente a 10 principios | 3 a 5 expertos, cada uno solo | desde el boceto | por qué fracasa una persona real |
| Recorrido cognitivo | una tarea, paso a paso, con una persona en mente | 1 a 3 evaluadores | con el flujo de pantallas | problemas fuera de la ruta recorrida |
| Guías y listas de control | el cumplimiento de reglas escritas | cualquiera, en parte una herramienta | con el diseño terminado | si la tarea funciona |
| Prueba con usuarios ([cap. 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html)) | lo que hace una persona real | un moderador y 5 participantes por ronda | con un prototipo usable | lo que no se probó en la tarea |

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de producto suelen hacer una revisión heurística rápida, de una o dos horas, de una pantalla nueva antes de las pruebas con personas, y la anotan en la misma herramienta de diseño donde está el prototipo, con comentarios por pantalla. Las auditorías de accesibilidad empiezan con una herramienta automática (Lighthouse, axe) y siguen con una revisión manual. Los sistemas de diseño de las empresas grandes encarnan las listas de control: si un equipo usa el botón del sistema de diseño, ya heredó el tamaño táctil, el contraste y el foco correctos. Y en servicios regulados, como una app de salud, la inspección con una lista se deja por escrito como evidencia de que se revisó la usabilidad.

## La idea clave

Un evaluador solo encuentra, en promedio, cerca de un tercio de los problemas; tres o cinco, trabajando **por separado** y juntando después, encuentran de 72 a 88 %. Las diez heurísticas dan el criterio, la severidad ordena lo que se encontró, el recorrido cognitivo pregunta si una persona nueva sabría el siguiente paso, y las listas de control verifican lo que ya está escrito. **Varios evaluadores encuentran lo que uno solo no ve: la inspección se hace en grupo y se consolida.**

## Pruébate

### Pruébate

- **Un evaluador encuentra en promedio el 35 % de los problemas. ¿Qué porcentaje esperas con tres evaluadores independientes y con cinco?**
  Respuesta: Con tres, $1 - 0{,}65^3 = 72{,}5\ \%$. Con cinco, $1 - 0{,}65^5 = 88{,}4\ \%$.
- **¿Por qué los evaluadores deben trabajar por separado antes de consolidar?**
  Respuesta: Si hablan antes, todos descubren los mismos problemas y la ventaja de varias miradas independientes (que el modelo de Nielsen y Landauer supone) se pierde. La consolidación viene después.
- **¿Qué heurística viola el «Error 409» y cuál el que «Cancelar» borre al instante?**
  Respuesta: El «Error 409» viola «ayudar a reconocer, diagnosticar y recuperarse de errores» (H9); el borrado inmediato, «control y libertad del usuario» (H3), con la prevención de errores (H5) como alternativa razonable.
- **Un problema de severidad 2 se arregla en diez minutos y uno de severidad 3 en tres meses. ¿Cuál se hace primero y por qué?**
  Respuesta: Lo más razonable es el de severidad 2, porque la prioridad combina la severidad con el costo de arreglar; después se planifica el de severidad 3. Severidad y prioridad no son lo mismo.
- **En un recorrido cognitivo del paso 2 de T2 («abrir el menú ⋮ de la cita») en la app actual, ¿en qué pregunta se corta la historia y por qué?**
  Respuesta: En la P2: la persona no nota que la acción está disponible, porque el menú de tres puntos no dice qué contiene (problema 1). El paso 3, «tocar Cancelar», falla después en la P4: no hay mensaje (problema 8).
- **Si en un proyecto λ = 0,10, ¿cuántos de cada diez problemas halla un grupo de cinco evaluadores?**
  Respuesta: $1 - 0{,}9^5 = 41{,}0\ \%$, es decir, algo más de cuatro de cada diez: con problemas difíciles cinco no bastan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay en la tasa de problemas hallados entre evaluadores novatos, expertos en usabilidad y «doble expertos» (de usabilidad y del dominio)?
   Pista: busca «Nielsen 1992 finding usability problems through heuristic evaluation double specialists».
2. ¿Qué es el recorrido cognitivo para la web (*Cognitive Walkthrough for the Web*) y qué cambia respecto al método original?
   Pista: busca «Blackmon Polson Cognitive Walkthrough for the Web CWW».
3. ¿Cómo funciona por dentro una herramienta como axe-core: qué reglas aplica y cómo decide si un contraste falla?
   Pista: busca «axe-core rules color contrast algorithm».
4. ¿Cómo se calcula el acuerdo entre evaluadores (por ejemplo, con el coeficiente kappa) y por qué importa al puntuar la severidad?
   Pista: busca «inter-rater reliability Cohen kappa severity ratings».
5. ¿Qué es el recorrido plural (*pluralistic walkthrough*) y en qué se distingue del recorrido cognitivo y de la evaluación heurística?
   Pista: busca «pluralistic usability walkthrough Bias 1994».

## Para saber más

### Para saber más

- [NN/g, «10 Usability Heuristics for User Interface Design»](https://www.nngroup.com/articles/ten-usability-heuristics/) · las diez heurísticas con sus ejemplos, de Nielsen, en inglés (NN/g es la sigla de Nielsen Norman Group, una consultora de usabilidad)
- [NN/g, «Severity Ratings for Usability Problems»](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/) · frecuencia, impacto y persistencia, en inglés
- [NN/g, «Why You Only Need to Test with 5 Users»](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) · el modelo de la curva, en inglés
- [NN/g, «Cognitive Walkthroughs»](https://www.nngroup.com/articles/cognitive-walkthroughs/) · el método y sus cuatro preguntas, en inglés
