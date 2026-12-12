---
titulo: "Experimentos controlados y pruebas A/B"
curso: "Interacción humano-computador"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Experimentos controlados y pruebas A/B

*En la clínica hay dos opiniones sobre el calendario de la app: unos quieren una lista de fechas y otros una cuadrícula mensual. Se prueban con 20 personas por versión y la cuadrícula gana por 11 segundos (41 contra 52) y la diferencia sale «significativa». ¿Ya está decidido? Depende de cómo se armó el experimento: si el orden favoreció a una versión, si 20 personas alcanzaban para ver un efecto real, y si alguien miró los números a la mitad y paró cuando le convenía. Este capítulo explica cómo se diseña un experimento para que su resultado signifique algo: hipótesis, diseños entre e intra sujetos, validez, la prueba t en una línea, la potencia que dice cuántos participantes hacen falta, y por qué una prueba A/B con tráfico real engaña tanto cuando se mira antes de tiempo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html.

El material de Computación está en proceso de curado: puede tener errores.

## De la intuición a la hipótesis: variables independientes y dependientes

Una prueba de usabilidad ([capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html)) busca **problemas**: mira a pocas personas y pregunta qué pasó y por qué. Un **experimento controlado** (*controlled experiment*) hace otra pregunta: ¿**este cambio** produce **aquel efecto**? Compara dos o más versiones de algo, cambiando una sola cosa a propósito y dejando todo lo demás igual, para poder decir que la diferencia que se ve la causó ese cambio y no otra cosa.

> **Imagínalo así.** Una jardinera quiere saber si un fertilizante nuevo hace crecer más las plantas. Planta dos macetas iguales con la misma tierra, el mismo tamaño de semilla, la misma agua; a una le echa el fertilizante y a la otra no. Si una maceta estuviera junto a la ventana y la otra en el rincón, no sabría si creció más por el fertilizante o por el sol. Un experimento es esa disciplina de las dos macetas: **igualar todo menos una cosa**.

Todo parte de una intuición vaga: «creo que la cuadrícula mensual es mejor que la lista de fechas». Para ponerla a prueba hay que convertirla en una **hipótesis** (*hypothesis*) que se pueda desmentir. «Mejor» no se mide; el tiempo en la tarea sí. Queda así: *los participantes que agendan la consulta de T1 con la cuadrícula tardan menos que quienes lo hacen con la lista.* Frente a ella se plantea la **hipótesis nula** (*null hypothesis*, $H_0$): no hay diferencia en el tiempo medio. El experimento no intenta probar la hipótesis alternativa: intenta ver si los datos son demasiado raros como para que $H_0$ los explique.

Los términos de un experimento son pocos y conviene dominarlos:

- **Variable independiente** (*independent variable*, o factor): lo que el experimentador cambia. Aquí, el calendario, con dos **niveles**: lista y cuadrícula.
- **Variable dependiente** (*dependent variable*): lo que se mide para ver el efecto. Aquí, los segundos que tarda en completar T1. Se pueden medir varias (éxito, errores, la pregunta de facilidad SEQ, *Single Ease Question*: «¿qué tan fácil fue esta tarea?», de 1 a 7), pero hay que declarar **la principal** antes de empezar.
- **Variables controladas** (*controlled variables*): lo que se mantiene igual en todas las sesiones: la tarea, el teléfono, el moderador, el guion, la hora del día.
- **Variables de confusión** (*confounding variables*): lo que cambia junto con la independiente sin que se haya querido, y que mezcla sus efectos con los de ella. Si la cuadrícula se probara siempre por la mañana y la lista por la tarde, el calendario y el cansancio quedarían confundidos.

Fíjate en una decisión que parece un detalle: la hipótesis se escribe **antes** de ver los datos, con su dirección (la cuadrícula es más rápida, no «hay alguna diferencia») y con la medida principal. Lo que se declara después de ver los datos deja de ser una hipótesis y pasa a ser un hallazgo que hay que confirmar. La última sección vuelve sobre esto.

*Diagrama: **Un experimento, paso a paso, con el de los dos calendarios.** Pregunta, hipótesis, variables, diseño y muestra, ejecución, análisis y reporte. Los pasos 1 a 4 se deciden y se escriben **antes** de recoger datos; los números del paso 6 son los de la sección de la prueba t, más abajo, donde se explican uno por uno.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-1))

## Entre sujetos o intra sujetos: costo, aprendizaje y contrabalanceo (cuadrado latino)

Hay dos maneras de repartir a las personas entre las versiones, y cada una resuelve un problema y crea otro.

En un diseño **entre sujetos** (*between-subjects*) cada persona ve **una sola** versión: 20 usan la lista y otras 20 usan la cuadrícula, asignadas **al azar**. Ventajas: nadie aprende de la otra versión, la sesión es corta y la comparación es limpia. Desventaja: las personas son distintas (unas más rápidas que otras), y esa variación entre personas se mete en el ruido; hacen falta más participantes.

En un diseño **intra sujetos** (*within-subjects*) cada persona usa **las dos**. La diferencia se mide dentro de cada persona, de modo que su velocidad propia se cancela: con la mitad de personas (20 que hacen las dos), el experimento suele tener más sensibilidad. Pero aparecen los **efectos de orden** (*order effects*): la segunda versión se beneficia de lo que se aprendió con la primera (**aprendizaje**), o sale perjudicada por el cansancio o el aburrimiento (**fatiga**), o arrastra sensaciones de la anterior (**arrastre**, *carryover*). Si todos usaran primero la lista y después la cuadrícula, la cuadrícula parecería mejor simplemente por ser la segunda.

El antídoto es el **contrabalanceo** (*counterbalancing*): se reparte el orden para que el aprendizaje afecte a las dos versiones por igual. Con dos versiones, la mitad empieza por la lista y la otra mitad por la cuadrícula (**AB/BA**): 10 y 10 entre las 20 personas. Con más versiones, el número de órdenes crece como el factorial (para 4, 24), y no se pueden usar todos. Un **cuadrado latino** (*Latin square*) usa tantos órdenes como versiones, de modo que cada versión aparece **una vez en cada posición**. Con un cuadrado **balanceado** (diseño de Williams), además cada versión sigue a cada otra exactamente una vez, lo que controla el arrastre. Se necesita que el número de versiones sea par; si es impar, se duplican los órdenes.

Con cuatro selectores de fecha, los de las versiones de la app (el texto `dd/mm/aaaa` de A, una lista, una cuadrícula y la tira de 7 días de B), el cuadrado es:

|  | Posición 1 | Posición 2 | Posición 3 | Posición 4 |
|---|---|---|---|---|
| Grupo 1 | texto | lista | tira de 7 días | cuadrícula |
| Grupo 2 | lista | cuadrícula | texto | tira de 7 días |
| Grupo 3 | cuadrícula | tira de 7 días | lista | texto |
| Grupo 4 | tira de 7 días | texto | cuadrícula | lista |

Las personas se asignan al azar a los cuatro grupos, en partes iguales.

*Diagrama: **Tres maneras de repartir a los participantes.** Arriba, entre sujetos: 40 personas, 20 para cada calendario, por azar. En medio, intra sujetos: 20 personas usan las dos versiones, 10 empiezan por cada una. Abajo, el cuadrado latino balanceado de los cuatro selectores de fecha: cada uno en cada posición una vez y siguiendo a cada otro una vez.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-2))

Hay otra precaución con los diseños intra sujetos: si la tarea es idéntica en las dos versiones, la persona recuerda la respuesta. Por eso se usan **tareas equivalentes** pero no iguales (agendar para un martes en la lista y para un jueves en la cuadrícula, balanceando cuál va con cuál).

> **Laboratorio interactivo: Diseña el experimento de los dos calendarios: elige el diseño, el orden y el tamaño de muestra, y simula los resultados**
>
> Elige entre sujetos o intra sujetos, el orden de las versiones (contrabalanceado o siempre la lista primero) y el número de participantes. Simula un experimento y mira el resultado; repite 200 veces para ver en cuántos aparece una diferencia significativa. Con «Usar las cifras del capítulo» el laboratorio calcula la prueba con las medias y desviaciones de los datos reales (52 y 14, 41 y 12). Con la lista siempre primero, el aprendizaje infla la diferencia.
>
> El mundo simulado: la gente tiene su propia velocidad (desviación de 8 s) y cada intento tiene ruido (10,3 s), así que cada versión tiene una desviación total de unos 13 s, como en los datos. «Usar las cifras del capítulo» genera 20 + 20 tiempos con exactamente las medias y desviaciones de los datos (52 y 14, 41 y 12) y da t(38) = 2,668 y p = 0,0112.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-lab-1

## Validez interna y externa, y las amenazas a cada una

Un experimento puede salir bien hecho y aun así no servir. La pregunta que lo vigila es si el resultado **vale algo**, y tiene dos caras.

La **validez interna** (*internal validity*) es la confianza de que la diferencia observada **la causó** la variable independiente, y no otra cosa. Se la amenaza con:

- **Confusión**: algo cambió junto con la variable (la cuadrícula se probó con el equipo nuevo, la lista con el viejo).
- **Efectos de orden**, vistos arriba, si no se contrabalancean.
- **Selección**: los grupos no eran comparables desde el principio (los más jóvenes terminaron en la cuadrícula). El azar lo evita **en promedio**, no en cada grupo de 20.
- **Instrumentación**: se cronometró con criterios distintos (con la mano en una versión, con el registro de la app en la otra).
- **Abandono diferencial**: se retiran más personas de una condición que de la otra, y quienes quedan ya no son comparables.
- **Expectativas**: el moderador, que sabe qué versión es «la nueva», anima más sin darse cuenta. Se reduce con un guion fijo y, cuando se puede, con moderadores que no conocen la hipótesis.

La **validez externa** (*external validity*) es la confianza de que el resultado **se aplica** fuera del experimento: a otras personas, otras tareas, otro lugar. Se la amenaza con:

- **Muestra rara**: veinte estudiantes de computación no son pacientes de 71 años con una tableta. Henrich, Heine y Norenzayan (2010) mostraron que gran parte de la psicología se hizo con personas WEIRD (*Western, Educated, Industrialized, Rich, Democratic*: de sociedades occidentales, instruidas, industrializadas, ricas y democráticas) y no se generaliza al resto del mundo.
- **Tarea artificial**: agendar un martes inventado, sin tos, sin prisa, no es lo mismo que agendar con un hijo enfermo. Es el problema de la **validez ecológica** (*ecological validity*).
- **Entorno**: el laboratorio, con su silencio, su buena conexión y su atención completa, no es el autobús.

Las dos compiten. Un experimento muy controlado (en laboratorio, con tareas exactas) gana validez interna y pierde externa; una prueba en el mundo real (como la A/B de abajo) hace lo contrario. No hay un diseño que las maximice a la vez: se elige según la pregunta, y se dicen los límites. A esto se suman otras dos cuestiones clásicas: la **validez de constructo** (*construct validity*: ¿el «tiempo en T1» mide de verdad la facilidad?) y la **validez de la conclusión estadística** (¿la prueba y su muestra se usaron bien?), que vienen enseguida.

## La prueba t, el ANOVA y el tamaño del efecto en una línea (a fondo en Probabilidad y estadística)

La estadística de los experimentos está completa en [Probabilidad y estadística](https://aaramirez.github.io/mate-probabilidad/temario.html); aquí solo hace falta leer tres números sin engañarse.

La **prueba t de Student** (*t-test*, Gosset, 1908) compara las medias de dos grupos. Pregunta: la diferencia observada entre medias, ¿es grande comparada con el ruido que se esperaría solo por el azar? Con dos grupos independientes de tamaños $n_1$ y $n_2$, con medias $\bar{x}_1$, $\bar{x}_2$ y desviaciones estándar (DE, *standard deviation*) $s_1$, $s_2$:

$$
t = \frac{\bar{x}_1 - \bar{x}_2}{s_p\sqrt{\dfrac{1}{n_1} + \dfrac{1}{n_2}}}\qquad s_p = \sqrt{\frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}}
$$

donde $s_p$ es la desviación estándar combinada y los **grados de libertad** son $n_1 + n_2 - 2 = 38$. Con los datos de la clínica (lista: media 52 s, desviación 14; cuadrícula: 41 s, desviación 12; 20 y 20):

$$
s_p = 13{,}038\ \text{s}\qquad t(38) = \frac{52 - 41}{13{,}038\sqrt{1/20 + 1/20}} = 2{,}668\qquad p = 0{,}0112
$$

El **valor p** (*p-value*) de 0,0112 es la probabilidad de ver una diferencia igual o mayor que 11 segundos **si en realidad no hubiera ninguna** ($H_0$ cierta). Es chica (por debajo del umbral convencional $\alpha = 0{,}05$), así que se rechaza $H_0$. Lo que **no** es: no es la probabilidad de que $H_0$ sea cierta, ni de que el resultado se repita, ni dice qué tan grande es el efecto.

Para el tamaño del efecto está la **d de Cohen** (*Cohen's d*): la diferencia de medias medida en desviaciones estándar, $d = (\bar{x}_1 - \bar{x}_2)/s_p = 11/13{,}038 = 0{,}844$. Cohen propuso como referencia 0,2 «pequeño», 0,5 «mediano» y 0,8 «grande», con la advertencia de que son convenciones: lo que importa es si 11 segundos de 52 valen algo para la clínica. Un **intervalo de confianza** (*confidence interval*) del 95 % para la diferencia lo dice mejor que el p: $11 \pm 2{,}024 \times 4{,}123$, es decir, de 2,7 a 19,3 segundos. El efecto real podría ser de 3 segundos o de 19. Un p chico con un intervalo ancho dice «hay algo», no «cuánto».

*Diagrama: **Los dos calendarios, con sus datos.** Las distribuciones de tiempos de la lista (media 52 s, desviación estándar 14 s) y de la cuadrícula (41 s, desviación estándar 12 s) con 20 personas cada una, y la prueba t entre sujetos: t(38) = 2,668; p = 0,0112; d = 0,844; intervalo de confianza del 95 % de la diferencia, de 2,7 a 19,3 s. Las curvas se traslapan mucho: la diferencia de medias es real, pero muchas personas de la lista fueron más rápidas que muchas de la cuadrícula.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-3))

El **ANOVA** (*analysis of variance*, análisis de varianza, Fisher) generaliza la t a **tres o más** grupos, como los cuatro selectores de fecha: compara la variación **entre** los grupos con la variación **dentro** de cada uno mediante un cociente $F$, con su p. Con dos grupos coincide con la t: $F = t^2 = 7{,}12$. Un ANOVA significativo dice que algún grupo difiere, no cuál; para eso se hacen comparaciones por pares y se **corrige** el umbral (Bonferroni: dividir $\alpha$ entre el número de comparaciones, para no acumular falsos positivos). Su tamaño del efecto es $\eta^2$ (la fracción de la variación total que explica el factor; aquí $t^2/(t^2 + 38) = 0{,}16$). Los **diseños intra sujetos** usan la t **pareada** (o el ANOVA de medidas repetidas), que trabaja con la diferencia dentro de cada persona.

Dos cuidados con los tiempos: son positivos y con cola a la derecha, así que a menudo se analizan con el logaritmo del tiempo o con una prueba que no supone la normal (Mann-Whitney, *Mann-Whitney U test*, que compara los rangos de los dos grupos y no sus medias). Y la t de Welch, que no supone varianzas iguales, es una opción más segura cuando los grupos son de tamaños distintos.

### Práctica (en la terminal): Calcula la t, la d y un valor p por permutación con Python

Vas a guardar un programa de unas treinta líneas en `calendarios.py`. Genera 20 tiempos para cada calendario con una semilla fija, los reescala para que tengan **exactamente** la media y la desviación del capítulo (52 y 14, 41 y 12), calcula la t y la d, y luego estima el valor p sin fórmulas: mezcla al azar las etiquetas de «lista» y «cuadrícula» 20.000 veces y cuenta cuántas veces una diferencia de medias queda tan grande como la observada (una prueba de **permutación**). Solo usa la biblioteca estándar.

```
import math
import random
import statistics as st

def datos(n, media, de, semilla):
    r = random.Random(semilla)
    x = [r.gauss(0, 1) for _ in range(n)]
    m, s = st.fmean(x), st.stdev(x)
    return [media + de * (v - m) / s for v in x]

lista = datos(20, 52, 14, 1)
cuadricula = datos(20, 41, 12, 2)
n1 = n2 = 20
m1, m2 = st.fmean(lista), st.fmean(cuadricula)
s1, s2 = st.stdev(lista), st.stdev(cuadricula)
sp = math.sqrt(((n1 - 1) * s1**2 + (n2 - 1) * s2**2) / (n1 + n2 - 2))
t = (m1 - m2) / (sp * math.sqrt(1 / n1 + 1 / n2))
d = (m1 - m2) / sp
print("medias %.1f y %.1f; DE %.1f y %.1f" % (m1, m2, s1, s2))
print("DE combinada %.3f; t(38) = %.3f; d = %.3f" % (sp, t, d))

todos = lista + cuadricula
r = random.Random(7)
REPS = 20000
mayores = 0
for _ in range(REPS):
    r.shuffle(todos)
    dif = st.fmean(todos[:20]) - st.fmean(todos[20:])
    if abs(dif) >= abs(m1 - m2):
        mayores += 1
print("p por permutación: %.4f" % (mayores / REPS))
```

```
# Windows (PowerShell)
python calendarios.py

# macOS y Linux
python3 calendarios.py
```

1. Cambia 12 por 20 en la desviación de la cuadrícula y vuelve a correrlo: ¿qué pasa con $t$ y con $d$?
2. Cambia `REPS` a 2000 y a 200000 y mira cuánto se mueve el valor p estimado.

**Qué observar:** el programa imprime una desviación combinada de 13,038, $t(38) = 2{,}668$ y $d = 0{,}844$, los números del capítulo. El valor p por permutación sale cerca de 0,010, parecido al 0,0112 de la t sin necesidad de suponer una distribución: la t y la permutación cuentan la misma historia. Con 2.000 repeticiones el valor p oscila más entre corridas, y con 200.000 se estabiliza: es azar de simulación, no de los datos. En el paso 1, subir la desviación de la cuadrícula baja la $t$ y la $d$: más ruido, menos evidencia.

## Potencia: cuántos participantes hacen falta

Un experimento puede equivocarse de dos maneras. El **error de tipo I** (falso positivo) es declarar una diferencia que no existe: su probabilidad es $\alpha$, normalmente 0,05. El **error de tipo II** (falso negativo) es no ver una diferencia que sí existe: su probabilidad es $\beta$. La **potencia** (*power*) es $1 - \beta$: la probabilidad de **detectar** un efecto real de un tamaño dado. La convención es apuntar a 0,80.

Lo que determina la potencia son cuatro cosas ligadas: el tamaño del efecto $d$, el umbral $\alpha$, la potencia buscada y el número de participantes. Si se fijan tres, la cuarta queda determinada. Para dos grupos independientes, con $\alpha = 0{,}05$ a dos colas y potencia 0,80, una aproximación muy usada es

$$
n \approx 2\left(\frac{z_{1-\alpha/2} + z_{1-\beta}}{d}\right)^2 = 2\left(\frac{1{,}96 + 0{,}84}{d}\right)^2 \approx \frac{15{,}7}{d^2}\ \text{por grupo}
$$

Con las tres convenciones de Cohen: $d = 0{,}2$ pide **393** por grupo; $d = 0{,}5$, **63**; $d = 0{,}8$, **25**. El efecto de los dos calendarios, $d = 0{,}844$, pediría unos **23** por grupo (con la t, uno o dos más). El costo crece con el cuadrado: un efecto a la mitad cuesta cuatro veces más personas.

*Diagrama: **Cuántas personas por grupo para una potencia de 0,80.** La curva de $15{,}7/d^2$ en escala logarítmica, con los puntos de $d$ = 0,2, 0,5, 0,8 y el del experimento, 0,844. Con 20 por grupo, el experimento quedó apenas por debajo de lo necesario.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-4))

Eso último importa. Con 20 por grupo y un efecto verdadero de $d = 0{,}844$, la potencia es de unos tres cuartos (alrededor de 0,73 en una simulación): en uno de cada cuatro experimentos iguales, **el efecto real no sale significativo**. El de los calendarios salió, y por eso se cuenta; en otro experimento idéntico podría no haber salido, y alguien habría concluido «la cuadrícula no ayuda». Es el error más caro de las pruebas pequeñas: no ver lo que está ahí, y no saber que no se vio.

¿De dónde sale la $d$ con la que se calcula $n$? Tres fuentes, en orden de honestidad: el **efecto mínimo que valdría la pena** (si 5 segundos de 52 ya justifican cambiar el calendario, $d \approx 0{,}38$ y hacen falta unos 107 por grupo), una **prueba piloto** y la literatura, con cuidado, porque los efectos publicados tienden a estar inflados. Elegir la $d$ **después** de ver los datos, para «justificar» la muestra, es lo contrario de calcular la potencia. Y el diseño intra sujetos suele necesitar menos personas, porque cancela la variación entre ellas (en el laboratorio, 20 personas que hacen las dos versiones superan en sensibilidad a 20 + 20).

## Pruebas A/B en producción: métricas de guarda, efecto novedad y mirar antes de tiempo

Una **prueba A/B** (*A/B test*) es un experimento controlado dentro del producto real: una parte de los usuarios ve la versión A y otra la B, **repartidos al azar**, y se compara una métrica de comportamiento. Es el experimento con la mayor validez externa posible: personas reales, tareas reales, sin que sepan que participan. En la clínica, la métrica principal es la **tasa de citas creadas sobre aperturas de «Agendar»**: hoy 38 % con la app actual; la hipótesis es que el rediseño la sube a 42 %.

*Diagrama: **Una prueba A/B en la clínica, de la hipótesis a la decisión.** Métrica primaria y de guarda, tamaño y plazo fijados antes, asignación al azar por paciente, verificación de la proporción, ejecución sin decidir a la mitad, un solo análisis (mirando el efecto novedad) y la decisión.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-5))

El reparto tiene reglas. La **unidad de asignación** es el usuario, no la visita: un mismo paciente (`P-0042`) debe ver siempre la misma versión, o se mezclan los efectos; para eso se asigna con una función del código del paciente, no con una moneda en cada sesión. Y se verifica que la proporción real se parezca a la planeada (50/50): una desviación visible (*sample ratio mismatch*) indica un error técnico, y los datos no sirven.

Las **métricas de guarda** (*guardrail metrics*) son lo que **no debe empeorar** mientras se mejora la principal: las llamadas al mostrador (el trabajo de Rebeca), las cancelaciones, los errores del sistema, el tiempo de carga. Una versión que sube las citas creadas pero duplica las llamadas para corregirlas no ganó. Se decide **antes** cuáles son.

Dos sesgos del comportamiento real. El **efecto novedad** (*novelty effect*): lo nuevo atrae clics por ser nuevo, y la ventaja se evapora en semanas. Lo contrario, la **aversión al cambio**: quien está acostumbrado a la versión vieja (don Aurelio) tropieza con la nueva y su desempeño empeora al principio. Las dos se ven si la prueba dura lo suficiente y se mira el efecto por semana de exposición. Y los ciclos del negocio: se corre en **semanas completas**, porque un lunes no se parece a un sábado.

Y la cuenta honesta de la **muestra**. Pasar de 38 % a 42 % (cuatro puntos) con potencia 0,80 y $\alpha = 0{,}05$ pide unos **2.354 visitantes por grupo**. Con unas 1.000 aperturas de «Agendar» al mes en total, repartidas mitad y mitad, 4.708 aperturas son unos **4,7 meses**. La clínica es chica para pruebas A/B finas. Si el efecto fuera de diez puntos (38 % contra 48 %), bastarían unos 384 por grupo, menos de un mes: las pruebas A/B funcionan para cambios grandes o tráfico grande. Para los demás cambios (la mayoría) se usan pruebas de usabilidad y experimentos como el de los calendarios. Hay otra cautela: la B de la clínica cambia muchas cosas a la vez (botón, tarjetas, tira de 7 días, registro). Una A/B dice **si** la B gana, no **cuál** de sus piezas lo logró.

**Mirar antes de tiempo** (*peeking*) es el error más común de las pruebas A/B. La prueba se planeó con 2.354 visitantes por grupo, pero hay un panel que se actualiza todos los días, y a alguien le resulta tentador parar apenas el p baja de 0,05. El daño es grande porque cada vez que se mira hay otra oportunidad de que el azar dé un resultado «significativo». Con las dos versiones **iguales** (40 % en ambas, 2.000 por grupo), una simulación de 4.000 pruebas con 20 miradas da:

| Regla de parada | Falsos positivos |
|---|---|
| Mirar **solo al final** (la regla de la teoría) | 4,8 % |
| **Detener** en la primera mirada «significativa» | 24,9 % |

Casi uno de cada cuatro «ganadores» es un fantasma, cuando el nivel prometido era 5 %. Las salidas son dos. La simple: fijar el tamaño y el plazo antes y **no decidir** hasta el final (se puede mirar para ver que nada se rompa, no para elegir ganador). La técnica: usar métodos **secuenciales** (*sequential testing*), con umbrales que cambian en cada mirada o con inferencia válida bajo monitoreo continuo, que permiten parar antes sin inflar los falsos positivos; muchas plataformas de experimentación los traen.

*Diagrama: **Mirar antes de tiempo, con A y B iguales.** Izquierda: la trayectoria de una prueba (A = B = 40 %) con 20 miradas; en la mirada 8 cruza el umbral 1,96 y quien se detuviera ahí declararía un ganador que no existe; al final, el valor ya no es significativo. Derecha: los falsos positivos de 4.000 simulaciones, 4,8 % mirando solo al final y 24,9 % deteniendo en la primera mirada significativa.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-diagrama-6))

> **Laboratorio interactivo: Mirar antes de tiempo: detén una prueba A/B cuando quieras y mira cómo se dispara la tasa de falsos positivos**
>
> A y B son iguales (40 %). Avanza de una mirada en una mirada (100 visitantes por grupo) y pulsa «Detener y declarar» cuando veas un resultado significativo: ese ganador es un falso positivo. Después simula 500 pruebas completas y compara cuántas se declaran significativas mirando solo al final y cuántas deteniendo en la primera mirada «significativa» (en los datos del curso, 4,8 % y 24,9 %).
>
> En cada mirada llegan 100 visitantes más por grupo, hasta 2.000. La línea punteada es |z| = 1,96, el umbral de p = 0,05. Con la mejora en 0 las dos versiones son idénticas: cualquier «ganador» es un falso positivo. La primera prueba, con A = B, cruza 1,96 en la mirada 8 y termina sin significancia, como la de la figura (no es la misma trayectoria, pero cuenta la misma historia). En las 4.000 simulaciones del curso, mirar solo al final dio 4,8 % de falsos positivos y detener en la primera mirada significativa dio 24,9 %.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html#10-lab-2

> **Un caso real.** Un equipo de producto de una tienda en línea probó un botón de compra nuevo. El tercer día el panel mostraba un aumento «significativo» de 8 % y el equipo lo lanzó a todos. Un mes después, la tasa de compra era igual a la anterior. La prueba se había planeado para tres semanas; al detenerla antes, aprovecharon la racha de azar de los primeros días (y el efecto novedad) y no la diferencia real, que no existía. Dejaron de mirar el panel como un marcador y empezaron a fijar el tamaño y el plazo antes de empezar.

### Práctica (en la terminal): Simula el efecto de mirar antes de tiempo con Python

Guarda este programa como `mirar.py`. Hace 1.000 pruebas A/B en las que A y B son idénticas (40 % de citas creadas, 2.000 visitantes por grupo, 20 miradas) y cuenta en cuántas el resultado resulta «significativo» (|z| > 1,96) mirando solo al final y en cuántas lo es en **alguna** mirada. Usa solo la biblioteca estándar y tarda un par de segundos.

```
import math
import random

random.seed(20261209)
SIMS, MAXN, MIRADAS = 1000, 2000, 20
paso = MAXN // MIRADAS
solo_final = antes = 0
for _ in range(SIMS):
    ca = cb = 0
    significativa = False
    for i in range(1, MAXN + 1):
        ca += random.random() < 0.40
        cb += random.random() < 0.40
        if i % paso == 0:
            p = (ca + cb) / (2 * i)
            z = abs(ca - cb) / i / math.sqrt(2 * p * (1 - p) / i)
            if z > 1.96:
                significativa = True
                if i == MAXN:
                    solo_final += 1
    antes += significativa
print("mirando solo al final: %.1f %%" % (100 * solo_final / SIMS))
print("deteniendo en la primera mirada significativa: %.1f %%" % (100 * antes / SIMS))
```

```
# Windows (PowerShell)
python mirar.py

# macOS y Linux
python3 mirar.py
```

1. Cambia `MIRADAS` a 5 y a 100 y mira cómo cambia la segunda cifra.
2. Cambia el 0.40 de `cb` a 0.44 (B de verdad mejor por cuatro puntos) y compara las dos cifras.

**Qué observar:** con las semillas del programa salen 4,5 % y 23,4 %, cerca de los 4,8 % y 24,9 % de 4.000 simulaciones del curso; la diferencia es el azar de simular menos veces. Mirar solo al final cumple su promesa (alrededor de 5 %); detenerse en la primera mirada «significativa» multiplica los falsos positivos por cinco. Con 5 miradas el daño es menor (unos 12 %) y con 100 miradas es mayor (unos 36 %): cada mirada es otra oportunidad para el azar. En el paso 2, con B mejor por cuatro puntos, la primera cifra (la potencia de esta muestra de 2.000, unos 72 %) sube a 83 % si se mira en cada paso, pero a costa de que las pruebas sin efecto también se declaren ganadoras.

> **En la práctica.** **Dónde vive esto hoy.** Las empresas grandes tienen plataformas de experimentación (propias o comerciales, como Optimizely, Statsig o LaunchDarkly) que reparten el tráfico, calculan las métricas, vigilan las de guarda y usan métodos secuenciales para que mirar el panel sea seguro. Kohavi, Tang y Xu, que dirigieron experimentos en grandes buscadores y tiendas, cuentan que una gran parte de las ideas probadas no mejora la métrica, y que con frecuencia la intuición del equipo se equivoca: de ahí que tanta gente pruebe en lugar de opinar. Para una clínica pequeña o un equipo con poco tráfico, lo que sirve es lo del capítulo anterior (pruebas de usabilidad), experimentos en laboratorio con muestras planificadas y, cuando se pueda, una A/B de cambios grandes.

## Reproducibilidad y preregistro en la investigación en IHC

La ciencia exige que un resultado se pueda **repetir**. Esa exigencia está en crisis en varios campos: en 2015, el proyecto Open Science Collaboration intentó replicar 100 estudios de psicología y menos de la mitad reprodujo el efecto con significación estadística. La interacción humano-computador (IHC, *human-computer interaction*, HCI) no es inmune, porque comparte sus métodos (muestras pequeñas, muchas medidas, análisis flexible). En los congresos de la comunidad se discute desde hace años la falta de réplicas y de datos abiertos.

El mecanismo de fondo es la libertad de quien analiza: con una tabla de datos se pueden hacer muchas pruebas (otra variable dependiente, otro subgrupo, quitar a «los atípicos», cambiar de prueba), y alguna dará p < 0,05 por azar. Es el **p-hacking** (buscar el análisis que da significancia) y el **HARKing** (*hypothesizing after the results are known*, formular la hipótesis después de ver los resultados y presentarla como si fuera previa), que Gelman y Loken llamaron el «jardín de los caminos que se bifurcan»: aunque nadie haga trampa a propósito, cada decisión tomada mirando los datos aumenta los falsos positivos. Es la misma inflación del *peeking*, repartida en muchas pequeñas decisiones.

El remedio es el **preregistro** (*preregistration*): escribir y **fechar** antes de recoger datos el plan del estudio, en un registro público como el *Open Science Framework* (OSF). Un preregistro útil dice:

- la **pregunta** y la **hipótesis**, con su dirección;
- las **variables**: la dependiente principal y cómo se mide el tiempo en T1;
- el **diseño**: entre o intra sujetos, el orden contrabalanceado y quién modera;
- la **muestra**: cuántos participantes (con su cálculo de potencia), cómo se reclutan y cuándo se deja de recoger;
- las **reglas de exclusión** (quién se descarta y por qué);
- el **análisis**: qué prueba, qué $\alpha$ y cómo se corrigen las comparaciones múltiples.

Preregistrar no prohíbe explorar: lo que se explora y no estaba en el plan se informa como **exploratorio**. En los **informes registrados** (*registered reports*), algunas revistas y congresos evalúan el plan **antes** de los resultados y se comprometen a publicar el estudio sea cual sea el resultado, lo que quita el incentivo a buscar la significancia. Cockburn, Gutwin y Dix defendieron el preregistro en la IHC en un artículo del congreso CHI (*Conference on Human Factors in Computing Systems*) de 2018.

Otras prácticas completan el cuadro: informar el **tamaño del efecto con su intervalo de confianza** y no solo el p; publicar los **materiales** (guion, tareas, prototipos) y los **datos** anonimizados para que otros repitan el análisis; y decir lo que no funcionó. En un experimento con personas hay un cuidado más: los datos abiertos no deben identificar a nadie (ni su nombre ni datos de salud), con el consentimiento informado del [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html). En el experimento de los dos calendarios, preregistrar habría sido una página: la hipótesis (cuadrícula más rápida), la variable (segundos en T1), la muestra (20 + 20, con su potencia), la prueba (t entre sujetos, $\alpha = 0{,}05$) y la regla de exclusión (quien no completa T1 se informa aparte). Fijar eso antes costó diez minutos.

## La idea clave

Un experimento controlado cambia **una cosa a propósito** y deja el resto igual, para atribuirle a ella la diferencia. Se escribe la hipótesis antes, se reparten las personas al azar y, si cada una prueba las dos versiones, se contrabalancea el orden (AB/BA, o un cuadrado latino). La prueba t, con su valor p, su tamaño del efecto $d$ y su intervalo de confianza, dice qué tan raro es el resultado si no hubiera efecto: los calendarios dieron t(38) = 2,668, p = 0,0112 y d = 0,844. Pero un resultado significativo con pocas personas puede ser casualidad y uno no significativo puede ser falta de **potencia**: con $d = 0{,}5$ hacen falta unos 63 por grupo. En producción, la prueba A/B vive del tamaño y el plazo fijados de antemano: 38 % contra 42 % pide unas 2.354 personas por grupo, y mirar antes de tiempo sube los falsos positivos de 4,8 % a 24,9 %. Una diferencia que se ve no es una diferencia que existe: se decide con un experimento bien diseñado.

## Pruébate

### Pruébate

- **En el experimento de los calendarios, ¿cuál es la variable independiente, cuál la dependiente y cuáles dos variables controladas?**
  Respuesta: Independiente: el calendario (lista o cuadrícula). Dependiente: los segundos en T1. Controladas, por ejemplo: la tarea, el teléfono, el guion y el moderador.
- **Si en un diseño intra sujetos todas las personas usaran primero la lista y después la cuadrícula, ¿qué sesgo habría y en qué dirección?**
  Respuesta: El aprendizaje de la primera versión ayudaría a la segunda: la cuadrícula parecería más rápida de lo que es. Se corrige con contrabalanceo (la mitad en cada orden).
- **Con las medias de 52 y 41 s y una desviación combinada de 13,038 s, ¿cuál es la d de Cohen y cómo se interpreta?**
  Respuesta: $d = 11/13{,}038 = 0{,}844$: la diferencia es casi una desviación estándar completa, un efecto grande según la convención de Cohen, aunque lo que importa es si 11 s valen algo para la clínica.
- **Un valor p de 0,0112, ¿significa que la probabilidad de que la cuadrícula no sea mejor es del 1,12 %?**
  Respuesta: No. Es la probabilidad de ver una diferencia así de grande, o mayor, **si no hubiera diferencia real**. No es la probabilidad de $H_0$ ni la de que el resultado se repita.
- **¿Cuántos participantes por grupo harían falta para detectar $d = 0{,}5$ con potencia 0,80 y $\alpha = 0{,}05$? ¿Y para $d = 0{,}25$?**
  Respuesta: Para 0,5, unos 63. Para 0,25, cuatro veces más: unos 252, porque $n \approx 15{,}7/d^2$.
- **Un compañero detiene la prueba A/B el quinto día porque «ya salió p = 0,03». ¿Qué le dices?**
  Respuesta: Que la prueba se planeó para un tamaño y un plazo, y que mirar a diario hasta que sale significativo sube los falsos positivos hacia un 25 % cuando el nivel prometido era 5 %. Debe esperar al tamaño planeado o usar un método secuencial.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la corrección de Holm y por qué es más potente que dividir $\alpha$ entre el número de comparaciones?
   Pista: busca «Holm-Bonferroni method».
2. ¿Qué compara en realidad la prueba de Mann-Whitney y cuándo conviene en lugar de la t con tiempos de tarea?
   Pista: busca «Mann-Whitney U test vs t-test skewed data».
3. ¿Qué es el sesgo de publicación y cómo afecta lo que leemos en las revistas de IHC?
   Pista: busca «publication bias file drawer problem HCI».
4. ¿Cómo funcionan la prueba secuencial de razón de verosimilitud (*sequential probability ratio test*, SPRT) y los diseños secuenciales por grupos (*group sequential*), y en qué se diferencian en cuántas veces se puede mirar?
   Pista: busca «SPRT Wald sequential probability ratio test» y «group sequential design O'Brien-Fleming».
5. ¿Qué es un intervalo de confianza y por qué se interpreta mal tan seguido?
   Pista: busca «confidence interval interpretation misconceptions».

## Para saber más

### Para saber más

- [Evan Miller, «How Not To Run an A/B Test»](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) · el artículo clásico sobre por qué no se mira antes de tiempo, en inglés
- [Johari, Pekelis y Walsh, «Always Valid Inference: Bringing Sequential Analysis to A/B Testing»](https://arxiv.org/abs/1512.04922) · la base de los métodos que permiten vigilar una A/B sin trampa, en inglés
- [Kohavi, Tang y Xu, «Trustworthy Online Controlled Experiments»](https://experimentguide.com/) · el libro de referencia sobre experimentos en línea, en inglés
- [Centro para la Ciencia Abierta, «Preregistration»](https://www.cos.io/initiatives/prereg) · qué es el preregistro y cómo se hace, en inglés
