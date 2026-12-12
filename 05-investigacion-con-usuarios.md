---
titulo: "Investigación con usuarios"
curso: "Interacción humano-computador"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Investigación con usuarios

*Una paciente dice que la app de citas «está bien». Pero de cada 1.000 personas que abren «Agendar», 380 terminan con una cita y 620 se van, 360 de ellas en el registro de 12 campos. Las dos cosas son ciertas y ninguna sirve sola: lo que la gente dice no es lo que hace, y lo que hace no dice por qué. Este capítulo recorre los métodos que juntan las dos mitades (entrevistas, observación en el lugar, encuestas, diarios y analítica) y hace, con nueve entrevistas, el trabajo que en el capítulo siguiente se vuelve Paola, don Aurelio y Rebeca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué dicen, qué hacen y qué sienten: el mapa de métodos

El [capítulo 1](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html) dejó la app de citas de Clínica Ejemplo con sus quejas, y el [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html) explicó por qué una persona se equivoca frente a una interfaz. Falta lo más básico del ciclo centrado en las personas: **entender** a quienes la usan, y eso no se hace imaginándolos. Quien diseña tiende a pensar que los demás son como él; la regla del curso es la contraria: se diseña para personas que se *observan*.

> **Imagínalo así.** Un médico no receta con solo preguntarle al paciente «¿cómo se siente?». Escucha el relato, pero también mira, mide la presión y revisa los exámenes. Cada fuente corrige a las otras: el relato dice cómo se vive el problema, la medición dice cuánto, y la exploración dice dónde. Investigar con usuarios es el mismo oficio aplicado a una interfaz: un método sin los demás da un diagnóstico a medias.

Una distinción ordena todo el capítulo. Lo que la gente **dice** (sus opiniones, recuerdos y deseos) es la dimensión **actitudinal** (*attitudinal*). Lo que la gente **hace** (los clics, los rodeos, los papelitos pegados en el monitor) es la **comportamental** (*behavioral*). Cada una se puede estudiar de forma **cualitativa** (*qualitative*: pocos casos y a fondo, para saber *por qué*) o **cuantitativa** (*quantitative*: muchos casos y con números, para saber *cuántos*). Christian Rohrer (Nielsen Norman Group, 2014) cruzó las dos ideas en el mapa de métodos que se usa hasta hoy, y es el de la figura. Jakob Nielsen lo resume en una regla de 2001: lo que dicen y lo que hacen difieren, y ante el conflicto «observa lo que hacen».

*Diagrama: **El mapa de métodos.** Dos ejes: lo que la gente dice frente a lo que hace (horizontal) y por qué frente a cuántos (vertical). Las entrevistas son qué dicen y por qué; la indagación contextual, qué hacen y por qué; las encuestas, qué dicen y cuántos; la analítica, qué hacen y cuántos; el diario va en el centro porque mezcla relato y comportamiento. La prueba de usabilidad (capítulo 9) queda en el lado del hacer. Debajo, el ejemplo del curso: «38 % termina una cita» (analítica) no explica nada hasta que una entrevista dice por qué.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-diagrama-1))

El caso de la clínica lo muestra con las cifras de un mes. La analítica de la app actual (la versión A) cuenta 1.000 aperturas de «Agendar» y 380 citas creadas, una **conversión** (*conversion rate*, la fracción de quienes empiezan que llegan al final) de 38,0 %. Es un dato duro y no dice por qué. Una paciente entrevistada dice que la app «no está mal» y, sin embargo, después contará que llamó por teléfono tres veces porque no encontró cómo cancelar. Cada método responde una pregunta distinta:

| Pregunta del equipo | Método | Qué da |
|---|---|---|
| ¿Qué problemas tienen al pedir una cita y por qué? | Entrevista semiestructurada | Historias, motivos y vocabulario |
| ¿Cómo lo hacen de verdad, con sus manos y su entorno? | Indagación contextual | Rodeos, apuntes, interrupciones |
| ¿Cuántos pacientes sienten esto? | Encuesta | Proporciones con margen de error (cuánto puede alejarse el dato de la muestra del valor real) |
| ¿Dónde abandonan y cuánto? | Analítica | Embudos y tasas |
| ¿Cómo se vive una tarea rara, por ejemplo un control cada mes? | Estudio de diario | Episodios a lo largo de semanas |
| ¿Puede una persona lograr la tarea con este diseño? | Prueba de usabilidad ([capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html)) | Éxito, tiempo y errores observados |

Un proyecto serio combina al menos un método de cada fila de arriba y de abajo del mapa. Los libros de referencia (Rogers, Sharp y Preece, *Interaction Design*; Lazar, Feng y Hochheiser, *Research Methods in Human-Computer Interaction*) los describen todos con más detalle del que cabe aquí. En lo que sigue, el estudio del curso es concreto: el equipo de desarrollo de la clínica y una diseñadora entrevistan a **nueve** personas (siete pacientes de 31 a 75 años y las dos recepcionistas) y analizan lo que recogen. A cada una se le llama por su número: «la persona entrevistada 3» (E3), «una paciente de 58 años».

## Entrevistas semiestructuradas: preguntas abiertas y sin inducir

Una **entrevista semiestructurada** (*semi-structured interview*) es una conversación con un guion de temas y de preguntas de partida, pero sin obligación de seguirlo al pie de la letra: si la persona dice algo inesperado, se sigue por ahí. Frente a la **estructurada** (todas las preguntas, en el mismo orden, como un cuestionario hablado) gana profundidad; frente a la **no estructurada** (una charla libre) gana comparabilidad entre participantes.

> **Imagínalo así.** Una entrevista es como pescar con caña, no con red. La red (el cuestionario) trae lo que ya se sabía que había. En la caña se tira una carnada abierta («cuénteme de la última vez…») y se espera: lo que pica no estaba en el plan, y suele ser lo más valioso.

El guion del estudio dura unos 40 minutos y tiene cinco tramos: **apertura y consentimiento** (el propósito, el permiso y la posibilidad de parar, ver la última sección); **contexto** (quién es, cómo es su día); **historias recientes** (el núcleo: la última vez que pidió, canceló o cambió una cita); **sondeos** (*probes*, las preguntas de seguimiento: «¿y entonces qué hizo?», «¿por qué?», «cuénteme más») y **cierre** («¿hay algo que no le pregunté y debería haberle preguntado?»).

*Diagrama: **La sesión de entrevista, de 40 minutos.** Cinco tramos en orden: apertura y consentimiento (5 min), contexto (5), historias recientes (20), sondeos intercalados dentro de las historias (se ven como una franja encima) y cierre (5), con un colchón de 5 minutos. A la derecha, el embudo de preguntas: de las generales («¿cómo es su semana?») a las concretas («¿qué tocó después?») y nunca a las que proponen la solución.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-diagrama-2))

La habilidad central es **no inducir** (*not leading*). Una **pregunta inductora** (*leading question*) trae la respuesta puesta: «¿No le parece que la app es difícil de usar?». Casi todo el mundo contesta que sí, por cortesía: es el **sesgo de aquiescencia** (*acquiescence bias*), la tendencia a decir que sí. Otras trampas frecuentes:

- La **pregunta hipotética** (*hypothetical question*): «¿Usaría una app con un botón más grande?». Nadie sabe lo que haría; casi todos dicen que sí. Se reemplaza por lo que *hizo*: «¿Qué hizo la última vez que no encontró un botón?».
- La **pregunta cerrada** (*closed question*, de sí o no): «¿Es fácil agendar?». Da una palabra donde se necesita una historia.
- La **pregunta doble** (*double-barreled question*): «¿La app le parece lenta y confusa?». Si responde «sí», ¿a cuál de las dos?
- La que **pide diseñar** a la persona entrevistada: «¿Cómo mejoraría la app?». Diseñar es trabajo del equipo; la persona aporta los hechos y las frustraciones, y de ahí salen las ideas.

La regla del patrón de este capítulo, «pregunta por lo que hizo, no por lo que haría», se apoya en la **técnica del incidente crítico** (*critical incident technique*): pedir el último caso concreto. Un recuerdo reciente y específico es mucho más fiable que una opinión general, que es un promedio inventado en el momento. La versión para la calle del mismo consejo la popularizó Rob Fitzpatrick en *The Mom Test* (2013): hablar del pasado de la persona y no de tu idea.

Así suena una buena secuencia con la persona entrevistada 1 (E1, una madre de 31 años). Nota cómo cada pregunta nace de lo que ella acaba de decir:

> **Entrevistadora:** Cuénteme de la última vez que pidió una cita para su hijo. **E1:** Fue el jueves, en el bus. Abrí la app, toqué «Agendar» y me pidió un montón de datos. **Entrevistadora:** ¿Y qué hizo entonces? **E1:** Empecé a llenarlos con una mano, que en la otra llevaba al niño. Me pidió hasta una dirección. A la mitad me bajé del bus y lo dejé. **Entrevistadora:** ¿Qué pasó después? **E1:** Llamé desde la oficina. Me atendió una señorita en un minuto.

Esa conversación, sin una sola palabra sobre «registro» dicha por la entrevistadora, trajo tres hallazgos: el contexto (en el bus, con una mano), la causa del abandono (el registro largo, el problema 3 de la lista del curso: un registro de 12 campos antes de ver los horarios) y la salida que usa (llamar). Un cuestionario con «¿le parece largo el registro?» habría recogido un «sí» sin nada de esto.

> **Laboratorio interactivo: Reescribe preguntas de entrevista: el laboratorio marca las que inducen la respuesta y propone la versión abierta**
>
> Primero clasifica las diez preguntas del guion de un estudiante (inductora, hipotética, cerrada, doble o buena) y revisa tu puntaje; cada error muestra la reescritura que pide un recuerdo concreto. Después escribe una pregunta tuya en el cuadro: el detector la marca con las trampas que encuentra (adjetivos que sugieren, «usaría», sí o no, dos preguntas en una) y la compara con una pregunta anclada en la última vez.
>
> El detector del paso 2 busca señales en el texto (adjetivos que sugieren, «usaría», preguntas de sí o no, dos preguntas en una) y no entiende el sentido: sirve para entrenar el ojo, no para reemplazar la lectura de un compañero. Una pregunta puede tener varias trampas a la vez.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-lab-1

Una nota de método. ¿Cuántas entrevistas bastan? No hay un número mágico: nueve entrevistas son pocas para saber *cuántos* pacientes sufren un problema (eso lo da la encuesta o la analítica) y suficientes para descubrir que el problema *existe* y cómo se ve por dentro. Se entrevista hasta que las historias nuevas dejan de traer temas nuevos. Y se entrevista a personas distintas entre sí: el estudio mezcló madres que piden por sus hijos, adultos mayores con controles mensuales y a quienes atienden el teléfono, y no solo al público «promedio» de la clínica (edad media 41,6 años), que no existe en ningún mostrador.

## Indagación contextual: observar el trabajo donde ocurre

La entrevista tiene un límite: la gente describe su trabajo con los pasos que *recuerda*, y recuerda lo explícito. Lo que se hace por costumbre (el atajo, el papel pegado en el monitor, la llamada a la prima que sabe usar la app) no se cuenta porque ya no se nota. La **indagación contextual** (*contextual inquiry*), de Hugh Beyer y Karen Holtzblatt (*Contextual Design*, 1998), va al lugar donde ocurre la tarea y mira mientras la persona la hace, con preguntas cortas en el momento.

Sus cuatro principios: **contexto** (en el lugar real, no en una sala), **asociación** (*partnership*: el investigador y la persona exploran juntos, como un aprendiz con su maestro), **interpretación** (se comparte lo que se entiende para que la persona lo corrija: «¿entonces la libreta es para anotar a quienes no pudieron cancelar?») y **enfoque** (se mira con una pregunta de investigación, no «a ver qué pasa»).

El estudio incluyó una sesión de dos horas detrás del mostrador con una de las recepcionistas. Lo que apareció no estaba en ninguna entrevista:

- Junto al teléfono hay una **libreta** donde anota, a lápiz, los llamados de quienes «no encontraron cómo cancelar» en la app. La cancelación escondida en el menú ⋮ de cada cita (problema 1) tiene un costo humano medible: cada línea de la libreta es una llamada.
- Cuando un paciente llama a confirmar, ella abre la app *del lado del personal* y lee en voz alta la pantalla. Más de una vez el paciente le pidió que repitiera la fecha porque no entendió «03/04» (problema 2).
- A mediodía, con la fila al mostrador, atiende el teléfono con una mano y teclea con la otra: la recepción también usa el sistema con una mano.

Ninguna de esas observaciones aparece si solo se pregunta «¿tiene problemas con la app?». Observar es caro (toma horas por persona) y por eso se hace con pocas personas, pero es el método que más cambia las ideas del equipo.

### Práctica (en el navegador): Observa a una persona pedir una cita (o reservar algo) sin ayudarla

Pide permiso a una persona cercana (un familiar, un compañero) para mirar cómo reserva algo en línea: una cita, una mesa, una entrada de cine, un turno en una peluquería. Sirve cualquier sitio o app con reservas. No grabes audio ni video, no apuntes datos personales (nombre, documento, salud) y detente si la persona se incomoda. Necesitas lápiz, papel y 15 minutos. Dile: «Haz lo que harías normalmente; yo solo miro y no te voy a ayudar. Si quieres, puedes pensar en voz alta».

```
Paso | Qué hizo | Qué dijo | Duda o error | Rodeo o atajo
1    |          |          |              |
```

1. Mira sin intervenir. Cuando se atasque, cuenta hasta diez antes de ayudar: anota el atasco, no lo arregles.
2. Al final haz tres preguntas de seguimiento sobre lo que *viste* («aquí tocaste dos veces, ¿qué esperabas que pasara?»), no sobre lo que opinas del sitio.
3. Subraya cada rodeo (una pestaña que abrió, algo que buscó afuera) y cada duda.

**Qué observar:** casi seguro verás algo que la persona no habría mencionado en una entrevista: un botón que tardó en encontrar, un dato que no sabía y fue a buscar, una pestaña auxiliar. Son los puntos donde el diseño le pide un esfuerzo que no es de la tarea. Compara tus notas con lo que dirías si le hubieras *preguntado* cómo reserva: normalmente la versión contada es más corta y más limpia.

## Encuestas: preguntas bien hechas, escalas de Likert y sesgos de respuesta

La entrevista dice *por qué* con pocas personas; la **encuesta** (*survey*) pregunta lo mismo a muchas y dice *cuántas*. Su costo es la profundidad: nadie puede repreguntar una respuesta rara. Por eso se hace *después* de las entrevistas, con preguntas que las entrevistas ya mostraron relevantes («de las 12 cosas que se dijeron, ¿cuáles le pasan a usted y con qué frecuencia?»), y no antes.

La escala más usada es la de **Likert** (*Likert scale*, de Rensis Likert, 1932): se presenta una afirmación y la persona marca su grado de acuerdo, normalmente en 5 o en 7 puntos, desde «muy en desacuerdo» hasta «muy de acuerdo». Sirve para actitudes («la app me resulta fácil de usar») y es la base de cuestionarios estándar como el SUS (*System Usability Scale*, escala de usabilidad del sistema) del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html), pero se rompe con facilidad. Los sesgos de respuesta, que el diseño de las preguntas puede reducir:

- **Aquiescencia**: marcar «de acuerdo» por inercia. Se mitiga alternando afirmaciones positivas y negativas (el SUS lo hace) y con preguntas de contenido en vez de acuerdo.
- **Deseabilidad social** (*social desirability bias*): contestar lo que quedaría bien. Pasa con temas como «¿cuántas veces olvida una cita?». Se baja con anonimato y con preguntas sin juicio («algunas personas faltan a veces, ¿le pasó en el último año?»).
- **Tendencia central**: marcar siempre el punto medio. Una escala par (sin punto medio) la evita, pero obliga a decidir a quien de verdad está neutral.
- **Efecto del orden**: las primeras opciones y las preguntas previas influyen en las siguientes. Se aleatoriza el orden cuando se puede.
- **Pregunta doble o cargada**: las mismas del apartado anterior, ahora sin posibilidad de repreguntar.

Y un sesgo de quien responde, no de lo que se pregunta: **quienes contestan no son todos**. Si la encuesta se manda por la propia app, solo la verán quienes la usan: se pierden don Aurelio y quienes llaman por teléfono. Un 90 % de «satisfechos» de entre quienes contestan en la app no dice nada de quienes se rindieron en el registro.

¿Cuántas respuestas hacen falta? Para estimar una proporción $p$ con **margen de error** (*margin of error*) $e$ y nivel de confianza del 95 % ($z = 1{,}96$) basta, en el caso más desfavorable ($p = 0{,}5$):

$$
n = \frac{z^2\,p\,(1-p)}{e^2}
$$

Con $e = 0{,}05$ (±5 puntos) salen 385 respuestas. Y como la clínica tiene 3.200 pacientes activos, la **población es finita** (*finite population*: el universo es pequeño y conocido, no millones) y se corrige con $n' = n / (1 + (n-1)/N)$: bastan unas 344. Con 100 respuestas el margen sube a unos ±10 puntos (9,8). Cuenta **respuestas válidas**, no encuestas enviadas: si el 20 % contesta, para 344 hay que invitar a unas 1.700 personas. La estadística completa del muestreo está en [Probabilidad y estadística](https://aaramirez.github.io/mate-probabilidad/temario.html).

## Estudios de diario y analítica: lo que pasa cuando nadie mira

Algunas tareas ocurren una vez al mes, en el momento menos pensado y lejos del investigador. Don Aurelio saca cita para el control de la presión cada mes; no se puede esperar a que ocurra delante de alguien. El **estudio de diario** (*diary study*) pide a las personas que participan registrar durante días o semanas, cuando ocurre, lo que hicieron y sintieron: una nota de voz de 30 segundos, una foto de la pantalla (sin datos personales), una línea en un formulario de dos preguntas. El **muestreo de experiencias** (*experience sampling*) invierte el sentido: la app avisa en momentos al azar para que la persona anote lo que hace en ese instante. Dan el *cuándo* y el *dónde* reales (el bus, la fila del banco, la noche anterior) con menos olvido que una entrevista de semanas después, a cambio de pedirle trabajo extra a quien participa, por lo que dura poco y recompensa el esfuerzo.

La otra fuente de lo que pasa sin que nadie mire es la **analítica** (*analytics*): los eventos que la propia app registra. El resultado típico es un **embudo** (*funnel*): cuántas personas llegan a cada paso y cuántas se pierden. El de la app actual, de un mes:

*Diagrama: **El embudo de la app actual (A), en un mes.** De 1.000 personas que abren «Agendar», 640 terminan el registro (64,0 % del paso anterior), 560 eligen servicio (87,5 %), 470 eligen fecha y hora (83,9 %), 410 confirman (87,2 %) y 380 quedan con una cita creada (92,7 %): 38,0 % del total. El mayor abandono es el registro: se van 360 de 1.000 (36,0 %). Los otros cuatro pasos juntos pierden 260. Una barra naranja marca la pérdida de cada paso.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-diagrama-3))

El embudo localiza el problema y no lo explica. Sabemos que el registro pierde 360 personas; no sabemos si es porque son doce campos, porque pide datos que la persona no tiene a mano o porque el teléfono se pone incómodo. Para eso son las entrevistas, que ya dieron la hipótesis (el problema 3). Las herramientas de **grabación de sesiones** (*session recording*, ver la pantalla de la persona como una película) y los **mapas de calor** (*heat maps*, dibujo de dónde toca o mira la gente con colores más intensos donde hay más toques) (Microsoft Clarity o Hotjar, como ejemplos del mercado, y también Google Analytics o Matomo para los eventos) agregan *dónde* tocan, pero tienen un riesgo propio: una clínica no puede grabar la pantalla de la app con nombres o motivos de consulta. Antes de instalar nada hay que decidir qué eventos se miden y que no incluyan datos de salud (más en la última sección).

La analítica tiene una trampa más, de interpretación: un 38 % de conversión **no es un 38 % de personas que querían una cita**. Entre quienes abren «Agendar» hay curiosos, quienes ya tenían cita y solo la revisan, quienes se equivocaron de botón. Por eso el capítulo 10 usa esta cifra como **línea base** (*baseline*, la medida de partida con la que se compara el rediseño) para comparar contra el rediseño y no como medida absoluta de éxito.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de producto mezclan los métodos en un solo repositorio de investigación: las notas y grabaciones de las entrevistas se etiquetan en herramientas como Dovetail, Condens, Notion o una hoja de cálculo; las encuestas salen con Google Forms, Typeform o LimeSurvey; los diarios se llevan con aplicaciones de mensajería o formularios móviles, y la analítica de producto con Mixpanel, Amplitude, Google Analytics o Matomo. En salud y en bancos, además, cada herramienta de analítica pasa por una revisión de privacidad. Son ejemplos del mercado: ninguno es necesario para aprender el método, que funciona con papel y una hoja de cálculo.

## Análisis temático y diagramas de afinidad

Nueve entrevistas de 40 minutos son unas 6 horas de conversación y varias páginas de notas. El trabajo de convertirlas en conocimiento es el análisis, y no es «leer y sacar conclusiones»: es un proceso que se puede explicar y repetir. El **análisis temático** (*thematic analysis*), descrito por Virginia Braun y Victoria Clarke (2006), tiene seis fases.

*Diagrama: **El análisis temático, en seis fases, con los datos del estudio.** ① Familiarizarse: transcribir y releer las nueve entrevistas. ② Codificar: extraer 40 notas y darle un código a cada una. ③ Buscar temas: agrupar las notas por afinidad, de lo concreto a lo general (seis grupos). ④ Revisar los temas: cada grupo tiene sentido por dentro y se distingue de los demás; volver a los datos. ⑤ Definir y nombrar: una frase por tema. ⑥ Informar: de los temas a las tres personas. Flechas de retorno entre ③ y ④: el análisis se repite.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-diagrama-4))

El **diagrama de afinidad** (*affinity diagram*) es la herramienta física de las fases ② a ⑤. Viene del método KJ (por Kawakita Jiro, el antropólogo japonés que lo creó en los años sesenta), y Beyer y Holtzblatt lo adaptaron al diseño. Cada observación va en una nota adhesiva; el equipo las pega en una pared y las **mueve en silencio** hasta que se agrupan por parecido. Dos reglas importan. La primera: los grupos **emergen de los datos**, no se decide primero la lista de categorías (si ya sabes los grupos, no analizas, clasificas). La segunda: cada nota recuerda de qué persona entrevistada viene, porque un tema que repiten tres personas es un patrón y uno que dice una sola es una anécdota.

El estudio produjo 40 notas, atribuidas con el número de la persona entrevistada (E1 a E9). Al agruparlas emergen **seis temas**; la tabla dice cuántas notas tiene cada uno y de cuántos participantes distintos vienen:

| Tema | Notas | Personas entrevistadas distintas | Problema de la lista |
|---|---|---|---|
| Registro largo antes de ver horarios | 7 | 7 | 3 |
| La fecha escrita a mano | 6 | 6 | 2 |
| Cancelar es difícil y da miedo | 7 | 7 | 1 y 8 |
| ¿Quedó agendada mi cita? | 6 | 6 | 4 y 10 |
| Leer y tocar en el teléfono | 7 | 7 | 5 y 6 |
| Llamar a la clínica como plan B | 7 | 5 | 7 y 9 |

Los seis temas no están todos repartidos entre todos. Quienes piden por sus hijos (E1, E2 y E5) hablan de registro, bus y mano ocupada; los mayores (E3, E4 y E6) hablan de fecha, letra y llamar; las dos recepcionistas (E8 y E9) hablan de cancelaciones, equívocos y quejas. La persona entrevistada 7 (E7, 58 años) toca temas de los dos primeros grupos: es un caso intermedio que no se fuerza a una categoría. Esa lectura, qué temas pesan para quién, es el puente al próximo capítulo.

*Diagrama: **De las entrevistas a las personas.** De izquierda a derecha: 9 entrevistas (7 pacientes y 2 recepcionistas) producen 40 notas; las notas se agrupan en 6 temas; los temas, leídos por quién los dice, dibujan 3 grupos de personas, que el capítulo 6 convierte en las protopersonas (*proto-personas*: personas provisionales armadas con pocos datos, para ajustar luego) Paola, don Aurelio y Rebeca. Debajo de cada etapa, el control que se pasa antes de seguir: ¿hay una cita textual detrás de cada tema?, ¿cada tema viene de más de una persona entrevistada?* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-diagrama-5))

> **Laboratorio interactivo: Diagrama de afinidad: agrupa 40 notas de entrevistas con pacientes y mira emerger los temas**
>
> Elige una nota y después el grupo donde va (o usa «Agrupar solo» para ver una propuesta de la máquina). Puedes mover las notas cuantas veces quieras. La lectura dice, para cada grupo, qué tema domina, cuántas personas entrevistadas distintas hay detrás y qué fracción de tus notas coincide con el análisis del estudio. Tu agrupación puede ser distinta de la nuestra: lo que importa es que la puedas justificar con citas.
>
> Cada nota lleva el número de la persona entrevistada (E1 a E7 son pacientes; E8 y E9, las recepcionistas). Un tema respaldado por varias personas entrevistadas es un patrón; uno que viene de uno solo es una anécdota. El color del tema solo ayuda a revisar: ponlo cuando ya hayas agrupado.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html#05-lab-2

Dos analistas ven los mismos datos y no siempre agrupan igual. Para saber si la codificación es confiable, dos personas codifican **por separado** las mismas notas y se mide el acuerdo con el **coeficiente kappa de Cohen** (*Cohen's kappa*), que descuenta el acuerdo que habría por puro azar. Si $p_o$ es la proporción de notas en las que coinciden y $p_e$ la que coincidiría por azar dadas las frecuencias de cada código:

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

Un $\kappa$ de 0 es azar puro; de 1, acuerdo total. Landis y Koch (1977) propusieron llamar «sustancial» al intervalo entre 0,61 y 0,80 y «casi perfecto» al de 0,81 en adelante; son convenciones, no leyes. En un análisis cualitativo no siempre se busca un kappa alto (hay estudios en que los analistas negocian cada discrepancia), pero medirlo muestra si los códigos están bien definidos.

### Práctica (en la terminal): Calcula el acuerdo kappa entre dos personas que codificaron 20 notas

Hace falta Python 3 (comprueba con `python --version`; en macOS y Linux suele ser `python3`). Guarda este programa de 6 líneas como `kappa.py`; usa solo la biblioteca estándar. Las listas son los códigos que dos analistas asignaron a las mismas 20 notas (reg = registro, fec = fecha, can = cancelar, con = confirmación, len = lectura y toque, lla = llamar).

```
a = "reg fec can con len lla reg fec can con len lla reg reg fec can con len lla lla".split()
b = "reg fec can con len lla reg fec can con len lla reg fec fec can len len lla lla".split()
n = len(a)
po = sum(x == y for x, y in zip(a, b)) / n
pe = sum((a.count(c) / n) * (b.count(c) / n) for c in set(a + b))
print(n, round(po, 3), round(pe, 3), round((po - pe) / (1 - pe), 3))
```

```
# Windows (PowerShell)
python kappa.py

# macOS y Linux
python3 kappa.py
```

1. Anota las cuatro cifras: notas, $p_o$, $p_e$ y $\kappa$.
2. Cambia tres códigos de `b` para que no coincidan con los de `a` y vuelve a correr el programa.
3. Reemplaza `b` por veinte `reg` (la estrategia de quien no leyó nada y marca siempre lo mismo) y mira qué pasa con $p_o$ y con $\kappa$.

**Qué observar:** con las listas dadas salen 20 notas, $p_o = 0{,}9$ (coinciden en 18), $p_e$ cerca de 0,17 y $\kappa$ de 0,88: acuerdo casi perfecto. Al meter desacuerdos baja rápido. Con la estrategia «todo reg», $p_o$ es 0,2 (solo coincide donde `a` también dice `reg`) y $\kappa$ vale exactamente 0: marcar siempre lo mismo no es acordar. Es el motivo de descontar el azar.

## Ética de la investigación: consentimiento informado y datos de salud (la ley está en Protección de datos)

Investigar con personas es pedirles tiempo, confianza y a veces cosas íntimas. Quien investiga carga con deberes que vienen de la ética de la investigación en seres humanos, cuyo texto fundacional en lo práctico es el Informe Belmont (EE. UU., 1979), que fija tres principios: **respeto por las personas** (autonomía, protección de quien es vulnerable), **beneficencia** (reducir los daños y aumentar los beneficios) y **justicia** (repartir con equidad los costos y los beneficios del estudio). El código de ética de la ACM (*Association for Computing Machinery*, asociación de maquinaria computacional, 2018) los lleva a la computación.

El primer deber concreto es el **consentimiento informado** (*informed consent*): antes de empezar, la persona recibe en lenguaje llano, y puede preguntar, lo siguiente:

- para qué es el estudio y quién lo hace;
- qué se le va a pedir y cuánto dura;
- qué se registrará (notas, audio, video, capturas) y por qué;
- que **participar es voluntario**, que puede saltarse una pregunta y que puede retirarse cuando quiera, sin consecuencia alguna para su atención en la clínica;
- quién tendrá acceso a lo que dijo, cuánto tiempo se guarda y cómo se borra;
- a quién acudir con dudas.

Hay tres situaciones del estudio que exigen cuidado extra. La primera es el **poder desigual**: un paciente entrevistado por su propia clínica puede temer que decir algo malo afecte su atención. Se le dice, y se cumple, que lo dicho no se usará para nada distinto a mejorar la app, y quien entrevista no es quien lo atiende. La segunda son las **poblaciones con mayor vulnerabilidad**: adultos mayores, menores (siempre con el permiso de su responsable) y personas con discapacidad (el [capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html) retoma cómo investigar con ellas). La tercera son los **datos de salud**: el estudio de la app de citas necesita saber cómo pide la gente una cita y no por qué enfermedad. Se aplica el principio de **minimización** (*data minimization*, recoger solo lo indispensable): no se pregunta, no se anota y, si la persona lo cuenta, no se transcribe, el motivo de consulta, el diagnóstico ni la medicación. Si hace falta mostrar capturas, se usan pantallas con datos de ejemplo (`P-0042`, no el código de una paciente real).

Del lado del archivo, lo que se guarda se **pseudonimiza** (*pseudonymization*, se reemplaza el nombre por un código): por eso en este curso «la persona entrevistada 3» es un número y no un nombre. La tabla que une números con personas se guarda aparte y bajo llave, y se borra cuando termina el estudio. Las grabaciones solo existen con permiso expreso y se destruyen apenas se transcriben. Qué dice la ley sobre los datos de salud (bases legales, consentimiento frente a otras bases, plazos, derechos) está en el curso de Protección de datos, en [Principios de la protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) y [Privacidad desde el diseño](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html); aquí solo se necesita lo que cambia el diseño del estudio. Un último punto: cuando una universidad o una institución exige un **comité de ética** (*institutional review board*, IRB) para investigar con personas, el estudio se somete a él antes de empezar.

## La idea clave

Lo que la gente dice y lo que la gente hace son dos fuentes distintas, y se necesitan las dos: las entrevistas y la observación dicen *por qué* con pocas personas; las encuestas y la analítica dicen *cuántas* con muchas. Se pregunta por el último caso concreto y no por opiniones ni por lo que haría, se mira el trabajo donde ocurre, se analiza con un proceso que se pueda repetir (notas, grupos que emergen de los datos, temas con su cita y su número de personas entrevistadas) y se cuida a quien participa desde el primer minuto. De nueve entrevistas salen seis temas y tres grupos de personas. Preguntar por lo que la gente hizo, no por lo que haría: el comportamiento pesa más que la opinión.

## Pruébate

### Pruébate

- **La analítica dice que el registro de 12 campos pierde 360 de cada 1.000 personas. ¿Qué método agregas para saber *por qué*, y qué le preguntas?**
  Respuesta: Entrevistas (y observación en contexto): se pide el último caso, «cuénteme de la última vez que empezó a pedir una cita y no la terminó», sin mencionar el registro. La analítica da el *cuánto* y la entrevista el *por qué*.
- **Corrige «¿Usaría una versión de la app con un botón grande de “Pedir cita”?» y di qué trampa tiene.**
  Respuesta: Es una pregunta hipotética: pide predecir una conducta futura, y de paso sugiere la solución. Se cambia por una anclada en el pasado: «Cuénteme de la última vez que quiso pedir una cita: ¿qué tocó primero?».
- **Una encuesta enviada solo desde la app dice que el 90 % está satisfecho. ¿Por qué no se puede decir que 9 de cada 10 pacientes están satisfechos?**
  Respuesta: Solo contestan quienes usan la app: se pierden quienes llaman por teléfono (como don Aurelio) y quienes abandonaron en el registro. Es un sesgo de quién responde.
- **¿Cuántas respuestas hacen falta para estimar una proporción con ±5 puntos, 95 % de confianza y la clínica de 3.200 pacientes?**
  Respuesta: Con $n = z^2 p(1-p)/e^2$ salen 385; con la corrección por población finita ($N = 3.200$), unas 344.
- **Un tema aparece en 6 notas, todas de la persona entrevistada 8 (E8). ¿Es un tema del estudio?**
  Respuesta: No todavía: viene de una sola persona entrevistada, es una anécdota o un patrón de su puesto. Se busca si otros lo repiten o se anota como hipótesis para la encuesta.
- **¿Qué es la técnica del incidente crítico y por qué la pregunta «cuénteme de la última vez» la aplica?**
  Respuesta: Es pedir un caso concreto y reciente en lugar de una opinión general; el recuerdo específico es más fiable que un promedio inventado en el momento.
- **Dos analistas coinciden en 18 de 20 notas. ¿Es un acuerdo de 0,9 o de 0,88?**
  Respuesta: El acuerdo bruto es $p_o = 0{,}9$; el kappa, que descuenta el azar, es 0,88 con los códigos del ejemplo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la saturación de datos en investigación cualitativa y qué estudios han intentado fijar cuántas entrevistas se necesitan?
   Pista: busca «data saturation how many interviews are enough Guest Bunce Johnson».
2. ¿Qué es el sesgo de recuerdo y cuánto tiempo atrás puede una persona describir un hecho con fidelidad?
   Pista: busca «recall bias telescoping effect diary study».
3. ¿Cómo se diferencian la entrevista individual y el grupo focal en lo que cada una deja ver, y qué sesgos de grupo (por ejemplo, la persona que más habla) aparecen?
   Pista: busca «focus group vs individual interview groupthink dominant participant».
4. ¿Qué es el alfa de Krippendorff y cuándo se prefiere al kappa de Cohen?
   Pista: busca «Krippendorff alpha vs Cohen kappa multiple coders».

## Para saber más

### Para saber más

- [Rohrer, «When to Use Which User-Experience Research Methods» (Nielsen Norman Group)](https://www.nngroup.com/articles/which-ux-research-methods/) · el mapa de métodos de la primera sección, en inglés
- [Nielsen, «First Rule of Usability? Don't Listen to Users»](https://www.nngroup.com/articles/first-rule-of-usability-dont-listen-to-users/) · por qué lo que dicen y lo que hacen difieren, en inglés
- [Nielsen Norman Group, «Contextual Inquiry»](https://www.nngroup.com/articles/contextual-inquiry/) · la observación en el lugar y sus principios, en inglés
- [Wikipedia, «Belmont Report»](https://en.wikipedia.org/wiki/Belmont_Report) · los tres principios éticos de la investigación con personas, en inglés
