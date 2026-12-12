---
titulo: "Qué es la interacción humano-computador"
curso: "Interacción humano-computador"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es la interacción humano-computador

*Una persona no encuentra el botón para cancelar su cita, otra agenda el día equivocado y una tercera abandona a mitad de un formulario de doce campos. Ningún programador se equivocó: el código hace exactamente lo que dice. El fallo está en el encuentro entre una persona y una máquina, y ese encuentro se puede observar, predecir y medir. Este capítulo presenta el campo que lo estudia, cuenta de dónde viene, define con una norma qué es una interfaz «usable» y deja listo el proyecto que recorre el curso: rediseñar la app de citas de una clínica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una interfaz es una conversación entre dos sistemas muy distintos

Piensa en pedirle algo a alguien en un idioma que no domina, a través de un traductor que solo ve la mitad de lo que ocurre. Tú dices lo que quieres; el traductor lo convierte en una frase que la otra parte entienda; la otra parte responde, y el traductor lo convierte de vuelta. Si el traductor es bueno, la conversación fluye. Si es malo, te quedas sin saber si te entendieron.

> **Imagínalo así.** Una **interfaz** (*interface*) es ese traductor entre dos sistemas que no se parecen en nada. La persona percibe con ojos y oídos, recuerda poco a la vez, interpreta, supone y se equivoca; el computador calcula miles de millones de operaciones por segundo, no olvida nada y hace exactamente lo que se le programó, ni más ni menos. La interfaz es lo único que la persona ve y toca del computador; para ella, la interfaz *es* el sistema.

La **interacción humano-computador** (IHC; *human-computer interaction*, HCI) es el campo que estudia, diseña y evalúa esa conversación. Nace en la intersección de la informática, la psicología cognitiva, el diseño y la ergonomía, y por eso este curso mezcla cosas que en una carrera suelen estar separadas: cómo funciona el ojo, cómo se mide un tiempo de reacción, cómo se entrevista a un paciente y cómo se decide con estadística entre dos pantallas.

La conversación tiene dos sentidos, y cada uno puede fallar:

- **De la persona al computador**: las *acciones* (clic, toque, tecla, voz). Aquí está el **golfo de ejecución** (*gulf of execution*): la distancia entre lo que la persona quiere hacer y lo que la interfaz le deja hacer. «Quiero cancelar mi cita; ¿dónde se hace?»
- **Del computador a la persona**: las *respuestas* (pantalla, sonido, vibración). Aquí está el **golfo de evaluación** (*gulf of evaluation*): la distancia entre el estado real del sistema y lo que la persona entiende de él. «Toqué Confirmar y no pasó nada; ¿quedó agendada?»

Los dos golfos son de Donald Norman y se estudian a fondo en el [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html). Por ahora basta quedarse con la imagen: el trabajo del diseñador de interacción es acortar esos dos golfos, sin cambiar a la persona, cambiando la interfaz.

*Diagrama: **La interfaz traduce entre dos sistemas que no hablan el mismo idioma.** A la izquierda, la persona (reacciona en unos 0,25 s, recuerda poco a la vez, se equivoca); a la derecha, el computador (rápido, literal, con un estado interno que la persona no ve). En el medio, la interfaz lleva las acciones hacia el computador y las respuestas hacia la persona. Abajo, los dos golfos de Norman: el de ejecución (cómo hago que haga lo que quiero) y el de evaluación (qué pasó).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-1))

Un detalle que se olvida: quien construye el sistema lo conoce por dentro, y eso le hace invisible el problema. El equipo de desarrollo de la clínica sabe que «Cancelar» vive en el menú ⋮ de cada cita porque lo programó ahí; una paciente que nunca ha visto la pantalla no tiene cómo saberlo. A este fenómeno se le llama a veces la **maldición del conocimiento** (*curse of knowledge*): una vez que sabes algo, cuesta imaginar no saberlo. Es la razón de fondo por la que este curso insiste en observar personas reales en lugar de confiar en el criterio del equipo.

## Historia: Memex, Sketchpad, la demostración de Engelbart, Xerox PARC y la interfaz gráfica

Hasta los años cuarenta, hablar con un computador era cuestión de cables, tarjetas perforadas y operadores. Lo que hoy damos por natural (apuntar, arrastrar, abrir una ventana) se inventó paso a paso, y cada paso fue una idea sobre cómo debía ser la conversación.

**1945, Memex.** El ingeniero Vannevar Bush publicó en *The Atlantic* el ensayo «As We May Think». Imaginó el *memex*, un escritorio con microfilm donde una persona guardaba sus documentos y los unía con «senderos asociativos», porque la mente no archiva por orden alfabético sino por asociación. Nunca se construyó, pero es la semilla del hipertexto.

**1963, Sketchpad.** Ivan Sutherland, en su tesis doctoral en el MIT (*Massachusetts Institute of Technology*), hizo que una persona dibujara directamente sobre la pantalla con un lápiz óptico: tomaba un círculo, lo movía, lo copiaba, lo escalaba. Sketchpad es el primer sistema de **manipulación directa** (*direct manipulation*, actuar sobre una representación visible del objeto en lugar de escribir una orden), expresión que Ben Shneiderman acuñaría en 1983.

**1968, la demostración de Engelbart.** El 9 de diciembre de 1968, en la Fall Joint Computer Conference de San Francisco, Douglas Engelbart mostró durante unos 90 minutos un sistema llamado NLS (*oN-Line System*, «sistema en línea»): ratón, ventanas, texto con hipervínculos, edición compartida entre dos personas lejanas y videoconferencia. Se la conoce como «la madre de todas las demostraciones». Lo notable no es solo la tecnología: Engelbart quería *aumentar el intelecto humano*, es decir, que la interfaz fuera una herramienta de pensar.

**1973 a 1981, Xerox PARC.** En el centro de investigación de Xerox en Palo Alto (PARC, *Palo Alto Research Center*), un equipo construyó el Alto (1973): pantalla de mapa de bits, ratón, ventanas superpuestas y una red local, con programas como el editor Bravo, que mostraba en pantalla lo que luego saldría impreso (WYSIWYG, *What You See Is What You Get*: «lo que ves es lo que obtienes»). En 1981, Xerox lanzó el Star, un producto comercial de oficina con **iconos**, carpetas y la metáfora del escritorio.

**1984, la interfaz gráfica llega al público.** Apple lanzó el Macintosh y, un año después, Microsoft presentó Windows 1.0. Se consolidó el paradigma **WIMP** (*windows, icons, menus, pointer*: ventanas, iconos, menús y puntero) que domina el escritorio hasta hoy.

*Diagrama: **Seis hitos hasta la interfaz gráfica, y tres del campo.** La línea del tiempo va de 1945 (Memex) a 1984 (Macintosh), con las tarjetas alternadas arriba y abajo. Debajo, tres hitos de la disciplina: la primera conferencia CHI y el nacimiento de SIGCHI (1982), el libro de Card, Moran y Newell (1983) y la manipulación directa de Shneiderman (1983).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-2))

Mientras tanto, el campo mismo se organizaba. En 1982 se celebró la primera conferencia CHI (*Conference on Human Factors in Computing Systems*, conferencia sobre factores humanos en sistemas de cómputo) y se fundó SIGCHI (*Special Interest Group on Computer-Human Interaction*), el grupo de interés de la ACM (*Association for Computing Machinery*) sobre el tema. En 1983, Stuart Card, Thomas Moran y Allen Newell publicaron *The Psychology of Human-Computer Interaction*, el libro que trató a la persona como un sistema de procesamiento de información que se puede modelar (lo verás en el [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)). Desde entonces la historia sigue: la web (años noventa), el teléfono táctil (2007), los asistentes de voz y, ahora, las interfaces con inteligencia artificial del [capítulo 13](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html).

## Del factor humano a la experiencia de usuario: las tres olas de la IHC

Los historiadores del campo describen su evolución como tres olas, una forma de ordenar las preguntas que cada época se hizo. El esquema que se cita con más frecuencia es el de la investigadora Susanne Bødker (2006). Es una simplificación, y las fechas son aproximadas: las olas no se reemplazan, se acumulan.

La **primera ola** (años setenta y ochenta) heredó de la ergonomía el **factor humano** (*human factors*) y de la psicología la ciencia cognitiva. Pregunta: ¿puede una persona operar este sistema sin error ni fatiga? El escenario es un puesto fijo (una persona, una máquina, una tarea), el método es el laboratorio y el producto son modelos y números: tiempos, errores, leyes. A esta ola pertenecen Fitts, Hick y el modelo de Card, Moran y Newell.

La **segunda ola** (años noventa) notó que casi nadie trabaja solo ni con una sola aplicación. Estudió equipos, oficinas y hospitales, con métodos de observación en el lugar y de **diseño participativo** (*participatory design*, donde los usuarios ayudan a diseñar). Pregunta: ¿cómo encaja el sistema en el trabajo real? Palabra clave: **contexto**.

La **tercera ola** (desde los años dos mil) salió de la oficina. El computador está en el bolsillo, en el hogar, en el bus, en la sala de espera. Pregunta: ¿qué significa este sistema para la persona, en su vida y su cultura? Importan la emoción, el placer, la confianza y la estética, además de la eficiencia. De aquí viene la expresión **experiencia de usuario** (*user experience*, UX), que Donald Norman cuenta haber propuesto en los años noventa, cuando trabajaba en Apple, porque «interfaz» y «usabilidad» le parecían términos demasiado estrechos.

*Diagrama: **Tres olas, tres preguntas.** Primera ola (años 70 y 80): factor humano y cognición, ¿puede operarlo sin error?, método de laboratorio. Segunda ola (años 90): grupos, trabajo y contexto, ¿cómo encaja en el trabajo real?, método de observación en el lugar. Tercera ola (desde los años 2000): hogar, cultura y experiencia, ¿qué significa para la persona?, método de estudios de campo. Las olas se acumulan: el curso usa las tres.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-3))

Este curso cabe en las tres. El [capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html) al [4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html) son de primera ola: cómo percibe, recuerda y predice una persona. Los capítulos [5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html) y [6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html) son de segunda y tercera: observar el contexto, entender el recorrido y las emociones de quien pide una cita. Y los capítulos [8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html) a [10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html) devuelven a la primera ola su rigor, para decidir con datos.

## Usabilidad según ISO 9241-11: eficacia, eficiencia y satisfacción en un contexto de uso

«Esta app es fácil de usar» es una opinión; para convertirla en algo que se pueda comprobar hace falta una definición. La **usabilidad** (*usability*) está definida en la norma ISO 9241-11 (*Ergonomics of human-system interaction, Part 11: Usability*) de la Organización Internacional de Normalización (ISO, *International Organization for Standardization*): es el grado en que un sistema, producto o servicio puede ser usado por **usuarios específicos** para lograr **metas específicas** con **eficacia, eficiencia y satisfacción** en un **contexto de uso** específico. Cada palabra pesa:

- **Eficacia** (*effectiveness*): ¿se logra la meta, de forma completa y exacta? Se mide con la proporción de personas que completan la tarea, o con los errores. Si de cinco personas tres consiguen agendar su cita, la eficacia es $3/5 = 60\,\%$.
- **Eficiencia** (*efficiency*): ¿con cuántos recursos? Los recursos son tiempo, clics, esfuerzo mental. Quien agenda en 41 segundos es más eficiente que quien necesita 94, aunque ambos lo logren.
- **Satisfacción** (*satisfaction*): ¿cómo lo vive la persona? Incluye comodidad y actitud, y se pregunta con cuestionarios como el SUS (*System Usability Scale*, escala de usabilidad del sistema) del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html).
- **Contexto de uso** (*context of use*): quiénes son los usuarios, qué quieren lograr, en qué entorno y con qué equipo. La misma pantalla puede ser perfecta en un escritorio tranquilo y un desastre en un bus, con una mano y el sol en la pantalla.

La definición tiene una consecuencia que desordena muchas discusiones de oficina: **la usabilidad no es una propiedad de la interfaz sola**, sino de la interfaz *para alguien, para algo, en algún lugar*. Una app de citas puede ser eficaz para Rebeca, la recepcionista, que la usa 40 veces al día y aprendió sus rarezas, e ineficaz para don Aurelio, que la usa una vez al mes. Por eso la norma habla de usuarios y metas *específicos*.

*Diagrama: **Usabilidad = eficacia + eficiencia + satisfacción, para alguien y en algún lugar.** Un marco punteado lleva el contexto de uso (usuarios, metas, entorno, equipo). Dentro, tres columnas comparan la app actual (A) con el rediseño (B) en la tarea «agendar una consulta general»: eficacia 3 de 5 (60 %) frente a 5 de 5 (100 %), eficiencia de 94,3 s frente a 41,4 s, y satisfacción SUS de 52,5 frente a 81,5. Son cifras de ejemplo del curso que se miden en el capítulo 9.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-4))

Jakob Nielsen, otra referencia del campo, desglosa la usabilidad en cinco atributos que conviene recordar porque se parecen a lo que un equipo discute: **facilidad de aprendizaje** (*learnability*), **eficiencia** (*efficiency*), **facilidad de recordar** (*memorability*), **errores** (*errors*) y **satisfacción** (*satisfaction*). Se parecen a las tres de la ISO: los errores caen del lado de la eficacia, la eficiencia y la satisfacción coinciden, y la facilidad de aprender y de recordar agregan lo que pasa con el tiempo y el uso repetido. Dos ideas conviene separar desde ya: **usabilidad** (que se pueda usar bien) no es **utilidad** (que haga algo que se necesite) ni **experiencia de usuario** (todo lo que la persona percibe, piensa y siente antes, durante y después). La usabilidad es una parte de la experiencia, la parte que se puede medir con más rigor.

### Práctica (en la terminal): Calcula eficacia, eficiencia y satisfacción de dos versiones de una app

Con Python (se descarga gratis de python.org) vas a calcular las tres medidas de la ISO 9241-11 sobre los datos de ejemplo de una prueba de cinco personas por versión. No instala nada: solo usa la biblioteca estándar. Guarda el programa en un archivo `usabilidad.py`.

```
import statistics as st

# tiempos en segundos de quienes completaron la tarea; None = no la completó
datos = {
    "A": {"tiempos": [88, 121, None, 74, None], "sus": [42.5, 55.0, 60.0, 47.5, 57.5]},
    "B": {"tiempos": [38, 45, 33, 51, 40], "sus": [85.0, 77.5, 90.0, 72.5, 82.5]},
}
for v, d in datos.items():
    hechos = [t for t in d["tiempos"] if t is not None]
    eficacia = len(hechos) / len(d["tiempos"])
    print(v, "eficacia:", f"{eficacia:.0%}", "| eficiencia (tiempo medio):", f"{st.mean(hechos):.1f} s",
          "| satisfacción (SUS medio):", f"{st.mean(d['sus']):.1f}")
```

```
# Windows (PowerShell)
python --version
python usabilidad.py

# macOS y Linux
python3 --version
python3 usabilidad.py
```

1. Compara la salida con la figura 4: A debe dar 60 %, 94,3 s y 52,5; B, 100 %, 41,4 s y 81,5.
2. Cambia en A uno de los `None` por 150 y vuelve a correr el programa: ¿qué le pasa a la eficacia y qué le pasa al tiempo medio?
3. Agrega a B un sexto participante que no completa la tarea (`None`). ¿Sigue ganando B en las tres medidas?

**Qué observar:** el tiempo medio solo se calcula sobre quienes completaron la tarea, así que no se puede leer solo: la eficiencia sin la eficacia engaña. Si más personas fallan en A, el tiempo medio de A puede *bajar* (los que fallan no cuentan), y por eso las tres medidas se leen juntas.

## El ciclo centrado en las personas (ISO 9241-210): entender, especificar, diseñar, evaluar

Si la usabilidad es lo que se quiere lograr, el **diseño centrado en las personas** (*human-centred design*, también «diseño centrado en el usuario») es cómo se llega: un proceso que parte de las personas y vuelve a ellas. Lo define la norma ISO 9241-210 (*Human-centred design for interactive systems*, 2010, revisada en 2019), que ordena el trabajo en un ciclo de cuatro actividades, precedidas por planificar el proceso:

1. **Entender y especificar el contexto de uso.** ¿Quiénes son? ¿Qué quieren lograr? ¿Dónde y con qué? Se responde con entrevistas, observación y analítica ([capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html)).
2. **Especificar los requisitos de las personas.** Traducir lo entendido en criterios que se puedan comprobar: «una persona con una mano debe poder agendar en menos de un minuto». Aquí nacen las personas de diseño y los escenarios ([capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html)).
3. **Producir soluciones de diseño.** Bocetos, prototipos y, al final, código. Cuanto más barato el prototipo, más ideas se prueban ([capítulos 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html) y [7](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html)).
4. **Evaluar el diseño contra los requisitos.** Con expertos ([capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html)), con personas ([capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html)) y con experimentos ([capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html)).

El nombre más importante del ciclo es **iterativo**: lo que se evalúa casi nunca cumple a la primera, y la evaluación manda de regreso a una de las actividades anteriores. La norma enumera seis principios, y conviene leerlos como una lista de lo que *no* se hace: no se diseña sobre suposiciones sino sobre un entendimiento explícito de usuarios, tareas y entornos; no se llama a los usuarios al final sino que participan todo el tiempo; no se evalúa solo con la opinión del equipo; no se diseña un solo punto de contacto sino toda la experiencia; no se trabaja con un único perfil profesional sino con equipos multidisciplinarios; y no se entrega sin iterar.

*Diagrama: **El ciclo de la ISO 9241-210.** Se planifica el proceso y se entra al ciclo: 1) entender y especificar el contexto de uso (capítulo 5), 2) especificar los requisitos de las personas (capítulo 6), 3) producir soluciones de diseño (capítulos 6 y 7), 4) evaluar contra los requisitos (capítulos 8 a 10). Si el diseño no cumple, la flecha punteada vuelve a la actividad que falla; si cumple, se entrega y se sigue midiendo el uso real. Abajo a la izquierda, los seis principios de la norma.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-5))

Este ciclo es el esqueleto del curso: cada capítulo de las partes 2 y 3 es una de sus actividades. Y no es solo teoría de manual. Los equipos de producto lo practican con otros nombres (el doble diamante del [capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html), los *sprints* de diseño, el ciclo construir-medir-aprender de las empresas de internet), pero el contenido es el mismo: observar, definir, probar, corregir.

## El caso del curso: la app de citas médicas y sus quejas

Todo el curso gira alrededor de un proyecto. **Clínica Ejemplo** es un centro de salud con tres consultorios que atiende de lunes a viernes, de 08:00 a 17:00, con almuerzo de 12:00 a 13:00. Ofrece tres servicios: Consulta general (30 minutos, 25 USD), Control (15 minutos, 15 USD) y Vacunación (15 minutos, 10 USD). Se reserva con al menos 2 horas de anticipación, solo una cita por paciente por día, y se cancela sin cargo hasta 24 horas antes (después cobra la mitad). Tiene 3.200 pacientes activos y unas 900 citas al mes, la edad promedio de sus pacientes es de 41,6 años, y el personal son dos recepcionistas, tres médicos y la enfermera.

La clínica tiene una app para pedir citas, en la web (`www.clinica.ejemplo.com`) y en el teléfono. La llamaremos **A, la app actual**. Las quejas de los pacientes y de las recepcionistas son diez, y las vas a encontrar a lo largo del curso con este mismo número y esta misma redacción:

| N.º | Problema de la app actual (A) |
|---|---|
| 1 | «Cancelar» está escondido en el menú ⋮ de cada cita |
| 2 | La fecha se escribe a mano como dd/mm/aaaa y la confirmación la muestra abreviada, como «03/04» (¿3 de abril o 4 de marzo?): hay quien agenda el día equivocado |
| 3 | Un registro de 12 campos antes de ver los horarios: muchos abandonan |
| 4 | Tras «Confirmar» no hay mensaje: la persona no sabe si quedó agendada |
| 5 | Botones chicos y pegados (24 px) en el teléfono |
| 6 | Texto gris claro de 12 px sobre blanco |
| 7 | Si el horario ya se tomó, sale «Error 409» |
| 8 | «Cancelar» borra la cita al instante, sin confirmar ni deshacer |
| 9 | Jerga interna: «slot», «servicio CG-30» |
| 10 | La sesión vence a los 5 minutos y borra lo escrito |

Observa algo: ninguna de las diez es un *error de programación*. «Cancelar» funciona, la fecha se guarda, el registro se valida. Son errores de diseño de interacción, y se pueden entender: el problema 1 es de descubrimiento (golfo de ejecución), el 4 y el 7 son de comunicación (golfo de evaluación), el 5 es de motricidad (Fitts, [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)), el 6 es de percepción ([capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html)) y el 10 es de memoria. Y se pueden medir. La analítica de la app muestra qué hacen quienes abren «Agendar» en un mes:

*Diagrama: **La app de citas actual (A), el rediseño (B) y el embudo de A.** A la izquierda, la app actual con tres de sus diez problemas marcados (1: Cancelar escondido en ⋮; 2: la fecha escrita a mano y la confirmación abreviada «03/04»; 3: un registro de 12 campos). En el centro, el rediseño B: botón grande «Pedir cita», tres tarjetas de servicio, una tira de 7 días (jueves 9 a miércoles 15) y horas como botones. A la derecha, el embudo de A en un mes: de 1.000 personas que abren «Agendar», 640 terminan el registro, 560 eligen servicio, 470 eligen fecha y hora, 410 confirman y 380 citas se crean (38 %). El mayor abandono es el registro.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-diagrama-6))

De cada 1.000 personas que abren «Agendar», solo 380 terminan con una cita creada: **38 %**. El mayor abandono ocurre en el registro de 12 campos (se van 360 de cada 1.000), antes de que la persona haya visto un solo horario. Es una señal clara de *dónde* duele, pero no dice *por qué*: eso lo explican las personas, y es el trabajo del curso.

El curso construye **B, el rediseño**: un botón grande «Pedir cita» en el inicio, tres tarjetas de servicio, una tira de 7 días con el día escrito («martes 14», con sábado y domingo cerrados), las horas como botones, «Confirmar cita» y una pantalla de confirmación con el día en letras; «Cancelar» visible en cada cita, con «Deshacer» durante unos segundos; y un registro mínimo (nombre, teléfono y fecha de nacimiento) **después** de elegir el horario. Pero B no se inventa en una tarde: nace de entrevistas y observación. De ellas saldrán tres **personas de diseño** (artefactos de diseño, no pacientes reales; el [capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html) explica cómo se construyen):

- **Paola**, 34 años, trabaja todo el día y pide citas para su hijo desde el teléfono, en el bus y con una mano.
- **Don Aurelio**, 71 años, jubilado, va a controles de presión cada mes; usa una tableta con la letra grande y lentes de lectura, y la fecha escrita a mano le cuesta.
- **Rebeca**, recepcionista de la clínica (resume a las dos recepcionistas), agenda por teléfono a quien no usa la app y recibe las quejas en el mostrador.

Y tres **tareas** que se usan en todo el curso: **T1**, «agendar una consulta general para el próximo martes en la mañana»; **T2**, «cancelar la cita del jueves»; **T3**, «cambiar la cita a otro día».

Ahora hazlo tú. El laboratorio simula las dos versiones en un teléfono. Haz T1 en A y en B, y mira el registro de tus clics, teclas, errores y tiempo, comparados entre las dos y con la predicción de un modelo que verás en el capítulo 3.

> **Laboratorio interactivo: Agenda una cita en dos versiones de la app y mira el registro de tus clics, tiempos y errores comparados**
>
> Elige la versión A (la app actual), pulsa «Empezar la tarea» y agenda una consulta general para el próximo martes (hoy es jueves 9 de abril de 2026) en la mañana. Después haz lo mismo en la versión B. Fíjate dónde dudas, qué error te sale y cómo termina cada versión: A te devuelve al inicio sin decir nada, B te confirma con el día en letras. Algunos horarios de A están ocupados y solo lo sabrás al tocarlos.
>
> En la versión A el registro de 12 campos viene lleno para no cansarte; en la vida real hay que teclearlo. La predicción KLM (modelo de nivel de pulsaciones, *Keystroke-Level Model*) de A (24,75 s) y de B (10,55 s) no lo cuenta y supone que la persona ya sabe qué hacer. Cuenta como error cada mensaje de error, cada retroceso y una cita agendada que no es la pedida.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/01-que-es-ihc.html#01-lab-1

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de producto de cualquier empresa de tamaño mediano tienen investigadores de experiencia de usuario (*UX researchers*) y diseñadores de producto que trabajan este ciclo. Usan herramientas de prototipado en línea (Figma, Penpot) para el paso 3, plataformas de pruebas remotas (Maze, UserTesting, Lookback) y de grabación de sesiones y analítica de producto (Hotjar, Amplitude, Mixpanel o Google Analytics) para ver el embudo, y cuestionarios como el SUS como lenguaje común. Las normas ISO 9241 son el vocabulario que piden las licitaciones del sector público en muchos países, y la accesibilidad (capítulo 12) se exige por ley en cada vez más sitios.

## La idea clave

El usuario no es como tú. Quien construye una interfaz la conoce por dentro y no puede ver lo que no sabe; quien la usa trae su propia cabeza, su propio apuro y su propio contexto. La interfaz es una conversación entre dos sistemas distintos, y la **usabilidad** se mide: eficacia, eficiencia y satisfacción *para alguien, en algún lugar*. Por eso el proceso es el ciclo de la norma, que entiende, especifica, diseña y evalúa, y vuelve a empezar. El usuario no es como tú: se diseña para personas que se observan, no para las que uno imagina.

## Pruébate

### Pruébate

- **¿Qué son el golfo de ejecución y el de evaluación, y a cuál pertenece el problema «Tras Confirmar no hay mensaje»?**
  Respuesta: El de ejecución es la distancia entre lo que la persona quiere hacer y lo que la interfaz le permite; el de evaluación, entre el estado del sistema y lo que la persona entiende de él. Ese problema es de evaluación: el sistema sabe que la cita quedó, pero no se lo dice.
- **Según la ISO 9241-11, ¿cuáles son las tres medidas de la usabilidad y de qué depende que una interfaz sea usable?**
  Respuesta: Eficacia, eficiencia y satisfacción. Dependen de los usuarios, las metas y el contexto de uso específicos: no es una propiedad de la interfaz sola.
- **En una prueba, 3 de 5 personas completan la tarea en 88, 121 y 74 s. ¿Cuál es la eficacia y cuál el tiempo medio, y por qué no basta el segundo?**
  Respuesta: Eficacia $3/5 = 60\,\%$ y tiempo medio $(88 + 121 + 74)/3 = 94{,}3$ s. El tiempo solo cuenta a quienes terminaron: dos personas fracasaron y su tiempo no aparece, así que la eficiencia sola esconde el fallo.
- **¿Qué ocurre después de «evaluar» en el ciclo de la ISO 9241-210 cuando el diseño no cumple?**
  Respuesta: Se vuelve a la actividad que falla (entender el contexto, ajustar los requisitos o rediseñar) y se repite el ciclo: es iterativo.
- **¿Por qué el embudo de la app actual no basta para saber qué arreglar?**
  Respuesta: Dice dónde se van las personas (el registro: 360 de cada 1.000) pero no por qué. El porqué lo dan la observación y las entrevistas.
- **¿En qué ola de la IHC situarías la pregunta «¿qué significa para una madre apurada pedir una cita desde el bus?»**
  Respuesta: En la tercera: pregunta por el sentido de la tecnología en la vida cotidiana, no por la operación aislada de una máquina.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue exactamente el sistema NLS de Engelbart y por qué su ratón tenía ruedas en lugar de bola?
   Pista: busca «Engelbart mouse 1964 patente X-Y position indicator».
2. ¿Qué cambió en la ISO 9241-11 al revisarse en 2018 respecto de su versión de 1998?
   Pista: busca «ISO 9241-11:2018 usability definition changes».
3. ¿Qué interfaces superaron al paradigma WIMP (táctiles, de voz, de realidad aumentada) y qué problemas de usabilidad nuevos trajo cada una?
   Pista: busca «post-WIMP interfaces».
4. ¿Qué decía Xerox del Alto y del Star, y por qué el Star no tuvo éxito comercial?
   Pista: busca «Xerox Star 1981 price failure».
5. ¿Quién fue Vannevar Bush más allá del Memex y qué relación tuvo con la creación de la Fundación Nacional de Ciencias de Estados Unidos?
   Pista: busca «Vannevar Bush Science the Endless Frontier».

## Para saber más

### Para saber más

- [Wikipedia, «As We May Think»](https://en.wikipedia.org/wiki/As_We_May_Think) · el ensayo de Bush de 1945 y el Memex, con enlaces al original, en inglés
- [Doug Engelbart Institute, «1968 Demo»](https://www.dougengelbart.org/content/view/209/448/) · el video y el programa de la demostración, en inglés
- [Ivan Sutherland, «Sketchpad: A Man-Machine Graphical Communication System»](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-574.pdf) · la tesis de 1963, publicada como informe técnico, en inglés
- [Nielsen Norman Group, «Usability 101»](https://www.nngroup.com/articles/usability-101-introduction-to-usability/) · los cinco atributos de la usabilidad, en inglés
