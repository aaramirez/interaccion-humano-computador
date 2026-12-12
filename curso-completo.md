# Interacción humano-computador

> Cómo perciben, piensan y se equivocan las personas frente a una interfaz, y cómo se investiga, prototipa, evalúa y mide un diseño: de la ley de Fitts y las heurísticas de Nielsen a los experimentos controlados y las interfaces con IA.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/interaccion-humano-computador/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · La persona

Antes de diseñar hay que saber cómo ve, recuerda, decide y se equivoca una persona: la psicología que hace predecible una interfaz.

### 01. Qué es la interacción humano-computador

El campo, su historia y el ciclo de diseño centrado en las personas que recorre el curso.

- Una interfaz es una conversación entre dos sistemas muy distintos
- Historia: Memex, Sketchpad, la demostración de Engelbart, Xerox PARC y la interfaz gráfica
- Del factor humano a la experiencia de usuario: las tres olas de la IHC
- Usabilidad según ISO 9241-11: eficacia, eficiencia y satisfacción en un contexto de uso
- El ciclo centrado en las personas (ISO 9241-210): entender, especificar, diseñar, evaluar
- El caso del curso: la app de citas médicas y sus quejas

**Laboratorios**

- Agenda una cita en dos versiones de la app y mira el registro de tus clics, tiempos y errores comparados

**La idea clave:** El usuario no es como tú: se diseña para personas que se observan, no para las que uno imagina.

### 02. Percepción: lo que el ojo ve y lo que el cerebro completa

Visión, color, atención preatentiva y las leyes de la Gestalt aplicadas a una pantalla.

- El ojo: fóvea, periferia y movimientos sacádicos
- El color: conos, oponencia y daltonismo
- Procesamiento preatentivo: lo que salta a la vista en menos de 250 ms
- Las leyes de la Gestalt: proximidad, semejanza, cierre, continuidad y región común
- Búsqueda visual y jerarquía: por qué no se ve el botón que está ahí
- Ceguera al cambio y ceguera por falta de atención
- La ley de Weber-Fechner: diferencias que se notan y que no

**Laboratorios**

- Busca el objetivo: cambia color, forma o ambos y mira cómo crece tu tiempo de búsqueda con el número de distractores
- La pantalla de la cita reagrupada con proximidad y región común: compara lo que se lee primero
- Ceguera al cambio: dos versiones de la pantalla alternan y tú buscas la diferencia

**La idea clave:** El ojo agrupa y prioriza antes de que la persona piense: el diseño decide qué se ve primero.

### 03. Cognición: memoria, atención y modelos que predicen el tiempo

Memoria de trabajo, carga cognitiva y las leyes de Fitts y Hick-Hyman, con GOMS y KLM para estimar una tarea antes de construirla.

- El procesador humano modelo de Card, Moran y Newell
- Memoria de trabajo: el mágico 7 ± 2 de Miller y el 4 de Cowan
- Reconocer es más fácil que recordar
- Carga cognitiva intrínseca, extrínseca y pertinente
- La ley de Fitts: el tiempo para apuntar a un blanco, con su deducción
- La ley de Hick-Hyman: el tiempo para elegir entre opciones
- GOMS y el modelo de pulsaciones (KLM): estimar una tarea en segundos
- Sistema 1 y sistema 2: atajos mentales y sesgos al decidir

**Laboratorios**

- Ley de Fitts: haz clic en blancos de distinto tamaño y distancia, ajusta la recta a tus datos y lee tus parámetros a y b
- Hick-Hyman: mide tu tiempo de elección con 2, 4, 8 y 16 opciones y mira el logaritmo aparecer
- Calculadora KLM: arma los pasos de agendar una cita y compara la predicción con tu tiempo real

**La idea clave:** Las personas son predecibles en promedio: con Fitts, Hick y KLM se compara un diseño antes de construirlo.

### 04. Modelos mentales y los principios de Norman

Cómo la persona se explica el sistema, los golfos de ejecución y evaluación, y los principios que los acortan.

- Modelo conceptual, modelo de diseño y modelo mental
- El ciclo de acción de Norman: los golfos de ejecución y de evaluación
- *Affordances* y significantes: lo que se puede hacer y lo que lo indica
- Correspondencia natural (*mapping*), restricciones y consistencia
- Retroalimentación: cada acción con su respuesta
- Metáforas: el escritorio, la papelera y cuándo engañan
- Errores: deslices y equivocaciones, y por qué no se culpa al usuario

**Laboratorios**

- Las hornillas de la cocina: cambia la correspondencia entre perillas y fuegos y mide cuántas veces te equivocas
- El estado oculto: un calendario sin retroalimentación y otro con ella; mira dónde crees que quedó tu cita

**La idea clave:** Diseñar para acortar los dos golfos: que se vea qué se puede hacer y qué pasó al hacerlo.

## Parte 2 · Investigar y diseñar

Del problema real al prototipo: conocer a los usuarios, encuadrar lo que necesitan y probar ideas baratas antes de programar.

### 05. Investigación con usuarios

Entrevistas, observación en contexto, encuestas y diarios: qué método responde qué pregunta y cómo analizar lo que se recoge.

- Qué dicen, qué hacen y qué sienten: el mapa de métodos
- Entrevistas semiestructuradas: preguntas abiertas y sin inducir
- Indagación contextual: observar el trabajo donde ocurre
- Encuestas: preguntas bien hechas, escalas de Likert y sesgos de respuesta
- Estudios de diario y analítica: lo que pasa cuando nadie mira
- Análisis temático y diagramas de afinidad
- Ética de la investigación: consentimiento informado y datos de salud (la ley está en Protección de datos)

**Laboratorios**

- Reescribe preguntas de entrevista: el laboratorio marca las que inducen la respuesta y propone la versión abierta
- Diagrama de afinidad: agrupa 40 notas de entrevistas con pacientes y mira emerger los temas

**La idea clave:** Preguntar por lo que la gente hizo, no por lo que haría: el comportamiento pesa más que la opinión.

### 06. Del problema al prototipo

Personas, escenarios y mapas del recorrido para encuadrar el problema, y prototipos de baja a alta fidelidad para explorarlo.

- Personas basadas en datos, no en estereotipos
- Escenarios y trabajos por hacer (*jobs to be done*)
- El mapa del recorrido: pasos, emociones y puntos de dolor
- Divergir y converger: el doble diamante
- Bocetos y guiones gráficos: muchas ideas baratas
- Prototipos de papel, de mago de Oz y de alta fidelidad
- Qué fidelidad para qué pregunta

**Laboratorios**

- Mapa del recorrido de la cita: marca los momentos de dolor y mira qué oportunidades salen de cada uno
- Un prototipo de papel digital: enlaza bocetos con zonas clicables y recórrelo como lo haría un paciente

**La idea clave:** Prototipar para aprender: el prototipo más barato que responda la pregunta de hoy.

### 07. Diseño de interacción

Arquitectura de la información, estilos de interacción, diálogos, errores y entrada táctil.

- Arquitectura de la información: organizar, etiquetar y navegar
- Clasificación de tarjetas y prueba de árbol
- Estilos de interacción: comandos, menús, formularios, manipulación directa
- Prevenir errores y ayudar a recuperarse: confirmar, deshacer, mensajes útiles
- Formularios que se llenan: orden, valores por defecto y validación en el momento
- Pantallas táctiles: el dedo gordo, zonas de alcance y gestos
- Patrones oscuros: diseño que engaña y por qué es un problema de ética

**Laboratorios**

- Clasificación de tarjetas abierta: agrupa las funciones de la app y compara tu árbol con el de 30 usuarios en una matriz de similitud
- Deshacer frente a confirmar: cancela citas por error en dos versiones y cuenta las pérdidas
- Zona del pulgar: mueve los botones en un teléfono simulado y mira el mapa de alcance para diestros y zurdos

**La idea clave:** Hacer fácil lo frecuente, reversible lo peligroso y visible lo que pasó.

## Parte 3 · Evaluar y medir

Saber si un diseño funciona: inspeccionarlo con expertos, verlo usar a personas reales y decidir con un experimento.

### 08. Evaluación por inspección: heurísticas y recorrido cognitivo

Las diez heurísticas de Nielsen, el recorrido cognitivo y cuántos evaluadores hacen falta.

- Evaluar sin usuarios: rápido, barato e incompleto
- Las diez heurísticas de Nielsen, una por una
- Severidad: frecuencia, impacto y persistencia
- Cuántos evaluadores: la curva de Nielsen y Landauer
- El recorrido cognitivo: las cuatro preguntas paso a paso
- Revisión con guías y listas de control

**Laboratorios**

- Evaluación heurística de la app de citas: marca problemas, asigna la heurística y la severidad, y compara con la lista de expertos
- La curva de evaluadores: suma evaluadores simulados y mira qué fracción de problemas se encuentra

**La idea clave:** Varios evaluadores encuentran lo que uno solo no ve: la inspección se hace en grupo y se consolida.

### 09. Pruebas de usabilidad con personas

Planear, moderar y analizar una prueba, con las métricas y los cuestionarios estándar.

- Tareas realistas y un guion que no dirige
- Pensar en voz alta: qué revela y qué altera
- Moderadas y no moderadas, presenciales y remotas
- Métricas: tasa de éxito, tiempo en la tarea, errores
- Cuestionarios: SUS, SEQ y NASA-TLX
- Cinco usuarios bastan, a veces: el modelo de Poisson de descubrimiento de problemas
- Del hallazgo a la recomendación: un informe que se lea

**Laboratorios**

- Responde el cuestionario SUS sobre la app y mira cómo se calcula el puntaje de 0 a 100 y dónde cae en la escala
- Video anotado de una sesión: marca los momentos de duda y compara con las marcas del moderador
- Curva 1 − (1 − p)ⁿ: mueve la probabilidad de detección y el número de usuarios

**La idea clave:** Mirar a las personas usar el sistema: lo que hacen corrige lo que el equipo creía.

### 10. Experimentos controlados y pruebas A/B

Hipótesis, variables, diseños entre sujetos e intra sujetos, y cómo leer un resultado sin engañarse.

- De la intuición a la hipótesis: variables independientes y dependientes
- Entre sujetos o intra sujetos: costo, aprendizaje y contrabalanceo (cuadrado latino)
- Validez interna y externa, y las amenazas a cada una
- La prueba t, el ANOVA y el tamaño del efecto en una línea (a fondo en Probabilidad y estadística)
- Potencia: cuántos participantes hacen falta
- Pruebas A/B en producción: métricas de guarda, efecto novedad y mirar antes de tiempo
- Reproducibilidad y preregistro en la investigación en IHC

**Laboratorios**

- Diseña el experimento de los dos calendarios: elige el diseño, el orden y el tamaño de muestra, y simula los resultados
- Mirar antes de tiempo: detén una prueba A/B cuando quieras y mira cómo se dispara la tasa de falsos positivos

**La idea clave:** Una diferencia que se ve no es una diferencia que existe: se decide con un experimento bien diseñado.

## Parte 4 · Interfaces para todos y para lo que viene

Visualizar datos, diseñar para la diversidad humana y conversar con máquinas: tres fronteras del diseño de interfaces.

### 11. Visualización de información interactiva

Codificar datos en variables visuales e interactuar con ellos: el mantra de Shneiderman y las vistas coordinadas.

- Datos, tareas y codificación: el orden de precisión de Cleveland y McGill y las marcas y canales de Munzner
- Qué gráfico para qué pregunta, en una línea (está en Ciencia de datos)
- El mantra de Shneiderman: vista general, zoom y filtro, detalle a pedido
- Vistas coordinadas y selección enlazada (*brushing and linking*)
- Foco más contexto: ojos de pez y lentes
- Muchos datos: agregación, densidad y paneles
- Evaluar una visualización: tareas, tiempos y errores

**Laboratorios**

- Ordena canales: estima proporciones con posición, longitud, ángulo y área y mira tu error en cada uno
- La agenda de la clínica en vistas coordinadas: selecciona en el histograma y mira cómo se filtra el calendario

**La idea clave:** Primero la vista general, luego el zoom y el filtro, y el detalle solo cuando se pide.

### 12. Accesibilidad como diseño: diseño inclusivo y universal

La discapacidad como desajuste entre persona y entorno, y cómo se diseña e investiga con personas con discapacidad.

- El modelo médico y el modelo social de la discapacidad
- Permanente, temporal y situacional: un brazo, un yeso, un bebé en brazos
- Los siete principios del diseño universal
- Envejecer: vista, oído, motricidad y memoria en el adulto mayor
- Carga cognitiva y lenguaje claro como accesibilidad
- Investigar y probar con personas con discapacidad
- WCAG, ARIA y el foco implementados están en Páginas web y Frontend

**Laboratorios**

- Simulador de condiciones: visión borrosa, temblor y una sola mano sobre la app de citas; mide tu tiempo y tus errores
- Reescribe las instrucciones de preparación para un examen en lenguaje claro y mira cómo cambia el índice de legibilidad

**La idea clave:** Diseñar para los extremos mejora la experiencia de todos: la rampa también la usa quien lleva una maleta.

### 13. Interfaces por voz, conversacionales y con IA

Diseñar el diálogo, reparar los malentendidos y calibrar la confianza en un sistema que a veces se equivoca.

- Conversar no es ver: la memoria del oído y la ausencia de pantalla
- Las máximas de Grice y el diseño de turnos
- Malentendidos: confirmar, reparar y salir con elegancia
- Autonomía y control: niveles de automatización de Sheridan
- Confianza calibrada: ni ciega ni nula frente a un sistema probabilístico
- Explicar lo que hizo la IA y dejar corregirlo
- Evaluar interfaces con IA: tareas, errores del modelo y del humano
- Construir la interfaz conversacional está en Aplicaciones con IA

**Laboratorios**

- Árbol de diálogo para agendar por voz: mete ruido en el reconocimiento y mira dónde se rompe la conversación
- Calibrar la confianza: un asistente sugiere horarios con distinta precisión y tú decides cuándo aceptar; mira tu curva de dependencia

**La idea clave:** Un sistema que se equivoca debe mostrar su incertidumbre y dejar que la persona corrija.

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

---

# Percepción: lo que el ojo ve y lo que el cerebro completa

*Una persona mira la pantalla de su cita durante varios segundos y no ve el botón «Cancelar cita» que está ahí, en gris claro, a la derecha. No está distraída ni es torpe: su ojo solo ve con nitidez un punto del tamaño de una moneda, el color le dice menos de lo que el diseñador cree, el cerebro agrupa lo que está cerca antes de leer una palabra, y lo que no está en el foco de la atención, aunque cambie, no se ve. Este capítulo recorre ese camino, de la luz que entra al ojo a lo que la persona decide mirar, con las reglas que un diseñador puede usar a favor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El ojo: fóvea, periferia y movimientos sacádicos

Imagina que te dan una linterna con un haz muy angosto y te piden leer una página en una habitación a oscuras. Solo ves lo que el haz ilumina; para ver el resto, mueves la linterna. El ojo funciona así, aunque nadie lo note: tiene un «haz» de visión nítida muy pequeño y una enorme zona de visión borrosa a su alrededor, y la sensación de ver «toda la pantalla a la vez» la fabrica el cerebro moviendo ese haz sin parar.

> **Imagínalo así.** El ojo es una cámara con un solo punto de enfoque muy fino rodeado de una imagen desenfocada. La sensación de que todo se ve nítido es una ilusión que el cerebro arma a base de ráfagas: mueve la mirada, junta las imágenes y rellena lo que no miró con lo que supone que hay.

La luz entra por la pupila y se enfoca en la **retina** (*retina*), la capa de células sensibles del fondo del ojo. En el centro de la retina está la **fóvea** (*fovea*), un pequeño hoyo con una densidad enorme de células que captan el color, los **conos** (*cones*): se calculan casi 200.000 por milímetro cuadrado en el centro (Curcio y otros, 1990). Allí, y solo allí, la agudeza es máxima. Cubre unos 2° de **ángulo visual** (*visual angle*, el tamaño aparente de algo según el ángulo que ocupa en el ojo): el ancho de tu pulgar con el brazo estirado. A 50 cm de una pantalla de escritorio típica, 2° son unos 66 píxeles. Fuera de ahí, la retina tiene sobre todo **bastones** (*rods*), que sirven con poca luz y para detectar movimiento, pero ven con poco detalle: la **agudeza** (*acuity*) cae a la mitad a unos 2,5° del centro, a un tercio a 5° y a una quinta parte a 10° (valores aproximados, que varían con la tarea; Anstis, 1974). Unos 15° hacia la sien está además el **punto ciego** (*blind spot*), donde el nervio óptico sale del ojo y no hay células sensibles; no se nota porque el cerebro lo rellena.

Para mirar algo nítido hay que llevar la fóvea hasta allí. El ojo lo hace con saltos balísticos llamados **movimientos sacádicos** o **sacadas** (*saccades*), de unos 30 a 50 ms, separados por **fijaciones** (*fixations*) de 200 a 300 ms en las que la mirada se queda quieta y captura la imagen. Son tres o cuatro por segundo. Durante el salto, el cerebro suprime casi toda la información visual (**supresión sacádica**, *saccadic suppression*): por eso no ves un borrón cuando cambias la mirada, y por eso no sabes que lo hiciste.

*Diagrama: **Se ve bien en un punto y muy poco fuera de él.** A la izquierda, una pantalla con la mirada fija en «Pedir cita»: la fóvea cubre unos 2° (66 px a 50 cm), a 5° (165 px) la agudeza es un tercio y a 10° (330 px), donde está un texto gris pequeño, es la quinta parte. A la derecha, la curva de agudeza relativa frente a la excentricidad. Abajo, tres fijaciones de unos 250 ms separadas por sacadas de unos 40 ms.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-1))

Las consecuencias para el diseño son directas. Primero: **lo que importa debe estar donde la persona ya está mirando o debe llamar su atención con un cambio visible desde la periferia** (tamaño, color, movimiento). Si «Cancelar cita» es un enlace gris de 12 px a 10° del botón que la persona acaba de tocar, su ojo lo ve a una quinta parte de la agudeza: sabe que ahí hay *algo*, pero no que es un botón y menos qué dice. Segundo: la mirada se planea. Los estudios con rastreadores oculares (*eye tracking*) muestran que, en páginas con mucho texto, las personas suelen hacer un recorrido en forma de F (Nielsen, 2006): dos barridos horizontales arriba y uno vertical por la izquierda. Es una tendencia, no una ley, y se rompe cuando la persona tiene una meta clara. Tercero: el ojo no ve todo a la vez, así que cuanto más lejos esté la respuesta del lugar de la acción, menos probable es que se vea.

Todo esto es una parte de un camino más largo. La luz pasa por etapas, algunas en paralelo y otras una a una, y cada etapa puede perder a la persona:

*Diagrama: **De la luz al reconocimiento.** 1) La retina capta la luz; 2) tres canales de oponencia comparan las señales; 3) los rasgos preatentivos (color, orientación, tamaño, movimiento) se procesan en paralelo en toda la escena; 4) los grupos se forman por las leyes de la Gestalt; 5) la atención selecciona un objeto a la vez, guiada por la meta de la persona; 6) se reconoce y se compara con la memoria. Abajo, qué falla en la app de citas en cada etapa.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-2))

## El color: conos, oponencia y daltonismo

La retina tiene tres tipos de conos, cada uno sensible a un rango ancho de **longitudes de onda** (*wavelength*, en nanómetros, nm, millonésimas de milímetro): los **S** (*short*, cortas, pico cerca de 445 nm, azul), los **M** (*medium*, cerca de 540 nm, verde) y los **L** (*long*, cerca de 566 nm, amarillo-rojo). La sensación de un color es la proporción en que se excitan los tres; por eso basta mezclar tres luces en una pantalla para engañar al ojo (el capítulo de [Computación gráfica](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html) lo explica desde el lado de la máquina).

Pero el cerebro no usa las tres señales tal cual: las **compara**. Es la **teoría de los procesos oponentes** (*opponent-process theory*), propuesta por Ewald Hering en 1878 y formalizada por Hurvich y Jameson en 1957. Los conos alimentan tres canales: uno **acromático** de luminancia (L + M, la claridad, que lleva el detalle fino y el texto), uno **rojo contra verde** (L − M) y uno **azul contra amarillo** (S − (L + M)). Esto explica cosas que la mezcla de tres luces no: nadie ve un «verde rojizo» ni un «azul amarillento», porque cada canal está en un extremo o en el otro, y los colores quedan en pares opuestos.

*Diagrama: **Tres conos, tres canales y una pérdida frecuente.** A la izquierda, curvas esquemáticas de los conos S, M y L entre 400 y 700 nm. En el centro, los tres canales de oponencia: luminancia (L + M), rojo contra verde (L − M) y azul contra amarillo (S − (L + M)). A la derecha, la simulación de daltonismo: el verde y el rojo de «Confirmada» y «Cancelada» se vuelven dos olivas casi iguales con protanopia o deuteranopia, mientras un azul y un amarillo siguen distinguiéndose. Abajo, la regla de diseño.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-3))

El **daltonismo** (*color blindness*, más preciso: *color vision deficiency*, deficiencia de la visión del color) es la versión hereditaria más común de lo que ocurre cuando un tipo de cono falta o funciona distinto. En personas de origen europeo afecta a cerca del 8 % de los hombres y al 0,5 % de las mujeres (el gen está en el cromosoma X). Casi siempre es rojo-verde: la **protanopia** (*protanopia*, falta el cono L), la **deuteranopia** (falta el M) y sus versiones parciales, **protanomalía** y **deuteranomalía**, la más frecuente, que afecta a cerca del 5 % de los hombres. La deficiencia azul-amarillo (**tritanopia**) es muy rara. Para quien tiene una de estas deficiencias, el canal rojo-verde casi no entrega señal, y un rojo y un verde de la misma luminancia colapsan en un solo color. En la figura, calculado con el modelo de Machado, Oliveira y Fernandes (2009), el verde y el rojo de las etiquetas «Confirmada» y «Cancelada» pasan a luminancias casi idénticas (0,218 y 0,210) y a dos olivas casi iguales.

Esto importa porque el verde y el rojo son los colores que un equipo elige sin pensar para «bien» y «mal», y porque 1 de cada 12 hombres en la sala de espera no los distingue. La regla es simple y es una de las pocas absolutas del diseño: **el color nunca debe ser la única forma de transmitir algo**. Si la cita confirmada es verde y la cancelada es roja, agrega un ícono (✓ y ✕) o un texto («Confirmada»). También sirve para la visión normal con mala luz, con una pantalla barata o con el brillo bajo. (La implementación de esto con las pautas WCAG (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) y el contraste en código está en [Frontend](https://aaramirez.github.io/frontend/09-accesibilidad.html); aquí solo importa el porqué perceptual.)

### Práctica (en el navegador): Mira una página con ojos que no distinguen el rojo del verde

Las herramientas de desarrollo de Chrome y de Edge (y las de Firefox) incluyen simuladores de deficiencias de la visión. No hay que instalar nada ni abrir cuentas, y solo cambian cómo se ve tu pantalla mientras la herramienta está abierta.

1. En **Chrome o Edge**, abre una página con gráficos de colores (por ejemplo, la de este curso) y las herramientas de desarrollo con F12. Pulsa Ctrl+Shift+P (Cmd+Shift+P en macOS), escribe «Rendering» y elige «Show Rendering». Baja hasta «Emulate vision deficiencies» y elige, una por una, Protanopia, Deuteranopia, Tritanopia y Achromatopsia. En **Firefox**: F12, pestaña «Accesibilidad», activa «Simular» y elige cada tipo.
2. Con deuteranopia, busca en la figura del color el par «verde / rojo»: ¿en qué se diferencian ahora?
3. Prueba el control: el par azul / amarillo, ¿se sigue distinguiendo?
4. Elige una página de tu trabajo que use verde y rojo para estados («en línea / caído», «aprobado / rechazado») y mira si el estado se entiende sin color.

**Qué observar:** con protanopia y deuteranopia el verde y el rojo de la figura se acercan a dos olivas casi iguales, y el azul y el amarillo siguen separados; con tritanopia sucede lo contrario con el azul y el amarillo. Una interfaz que depende solo del tono para decir «bien» o «mal» falla para cerca de 1 de cada 12 hombres. Las emulaciones son aproximadas: sirven para detectar el problema, no para medirlo.

### Práctica (en la terminal): Calcula el contraste de un texto y simula cómo se ve un verde y un rojo

Con Python vas a calcular la **relación de contraste** (*contrast ratio*) que usan las pautas WCAG: $(L_1 + 0{,}05)/(L_2 + 0{,}05)$, con $L_1$ y $L_2$ las luminancias relativas del color claro y del oscuro. El texto gris claro de 12 px de la app actual (`#999999` sobre blanco) es el problema 6 de la lista del curso. Guarda el programa como `contraste.py`. No instala nada: usa solo la biblioteca estándar.

```
def lin(c):
    c = c / 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def codificar(x):
    x = min(max(x, 0), 1)
    return round(255 * (12.92 * x if x <= 0.0031308 else 1.055 * x ** (1 / 2.4) - 0.055))

def rgb(h):
    return [int(h[i:i + 2], 16) for i in (1, 3, 5)]

def luminancia(t):
    r, g, b = [lin(c) for c in t]
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def contraste(a, b):
    la, lb = sorted([luminancia(rgb(a)), luminancia(rgb(b))], reverse=True)
    return (la + 0.05) / (lb + 0.05)

DEUTAN = [[0.367322, 0.860646, -0.227968], [0.280085, 0.672501, 0.047413], [-0.011820, 0.042940, 0.968881]]

def deuteranopia(h):
    v = [lin(c) for c in rgb(h)]
    return tuple(codificar(sum(DEUTAN[i][j] * v[j] for j in range(3))) for i in range(3))

print("Contraste (WCAG: 4,5 o más para texto normal)")
for nombre, fg, bg in [("A: texto gris 12 px", "#999999", "#ffffff"), ("B: texto gris oscuro", "#595959", "#ffffff"),
                       ("B: texto blanco sobre el botón de acento", "#ffffff", "#2a4fd6")]:
    print(f"  {nombre}: {contraste(fg, bg):.2f} a 1")

print("Verde y rojo de la confirmación, vistos con deuteranopia")
v, r = deuteranopia("#1a9850"), deuteranopia("#d73027")
print("  verde ->", v, "rojo ->", r)
print(f"  luminancia relativa: {luminancia(v):.3f} y {luminancia(r):.3f}")
```

```
# Windows (PowerShell)
python contraste.py

# macOS y Linux
python3 contraste.py
```

1. Cambia `#999999` por `#767676` y por `#6b6b6b`: ¿cuál es el gris más claro que todavía llega a 4,5?
2. Prueba con otros pares de verde y rojo; busca uno cuya luminancia relativa difiera al menos en 0,15 después de la simulación.

**Qué observar:** el gris de A da 2,85 a 1, por debajo del 4,5 de las pautas WCAG para texto normal; el gris oscuro de B da 7,00 a 1 y el texto blanco sobre el azul de acento, 6,59 a 1. En la simulación de deuteranopia el verde pasa a (138, 129, 85) y el rojo a (142, 127, 30): luminancias de 0,218 y 0,210, casi la misma, así que la diferencia de claridad que podría salvar la distinción casi no existe. La simulación es una aproximación del modelo de Machado y otros (2009), no un diagnóstico.

## Procesamiento preatentivo: lo que salta a la vista en menos de 250 ms

Pon un círculo naranja entre cien círculos azules. Lo ves de inmediato, sin buscar: «salta». Ahora pon el mismo círculo naranja entre cuadrados naranjas y círculos azules. De pronto hay que buscarlo, mirando de a uno. La diferencia entre las dos escenas es el centro de una de las ideas más útiles del diseño visual.

El **procesamiento preatentivo** (*preattentive processing*) es lo que el sistema visual hace con toda la escena a la vez, en paralelo y sin atención, en menos de unos 250 ms, el tiempo que tarda el ojo en empezar a moverse. Anne Treisman y Garry Gelade, en su **teoría de integración de rasgos** (*feature integration theory*, 1980), propusieron que el cerebro primero extrae **rasgos** (*features*) sueltos (color, orientación, tamaño, movimiento, curvatura) en mapas paralelos, y que unir varios rasgos en un objeto exige **atención**, un objeto a la vez. De ahí sale la prueba clásica: se mide cuánto tarda alguien en encontrar un blanco entre N elementos.

- Si el blanco se distingue por **un solo rasgo** (color o forma), el tiempo es casi independiente de N: la pendiente de la recta tiempo-contra-N es de unos pocos milisegundos por elemento. Es una **búsqueda paralela**.
- Si el blanco se define por una **conjunción** de rasgos (naranja *y* redondo, entre distractores que comparten uno u otro), el tiempo crece con N: unos 25 ms por elemento en los estudios clásicos. Es una **búsqueda serial**.

*Diagrama: **Un rasgo salta a la vista; una combinación hay que buscarla.** A la izquierda, tres pantallas con 30 elementos: un círculo naranja entre azules (color), un cuadrado entre círculos (forma) y un círculo naranja entre cuadrados naranjas y círculos azules (conjunción). A la derecha, el tiempo de búsqueda frente al número de elementos: casi plano con un rasgo (≈ 2 ms por elemento) y creciente con la conjunción (≈ 25 ms por elemento). Valores ilustrativos, de la forma de los resultados de Treisman y Gelade.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-4))

> **Laboratorio interactivo: Busca el objetivo: cambia color, forma o ambos y mira cómo crece tu tiempo de búsqueda con el número de distractores**
>
> Haz una serie de «Color» (el círculo naranja entre azules) y otra de «Color y forma». Cada serie tiene ocho pruebas con 4, 8, 16 y 32 elementos. La gráfica muestra tus tiempos y una recta por condición, y la lectura te dice cuántos milisegundos suma cada elemento extra. Si no quieres hacer las series, carga los datos de ejemplo.
>
> Cada serie muestra 4, 8, 16 y 32 elementos, dos veces cada cantidad, en orden mezclado. El cronómetro (`performance.now()`) arranca cuando aparece la pantalla y se detiene cuando haces clic sobre el objetivo; un clic en otro lugar cuenta como error y esa prueba no se registra. Con pocos datos las rectas son muy ruidosas: cada punto es una sola reacción tuya.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-lab-1

Los **rasgos preatentivos** más estudiados son el tono, la claridad, la orientación, la longitud y el ancho, el tamaño, la curvatura, el encierro, el movimiento y el parpadeo, y las pistas de profundidad. Healey, Booth y Enns los han recopilado para la visualización de datos. Para el diseño de interfaces, tres reglas salen de aquí:

1. **Lo que salta es relativo a lo que lo rodea.** Un botón rojo entre otros veinte botones rojos no salta; un botón de acento entre botones grises, sí. Por eso el rediseño B usa **un solo** botón de color de acento por pantalla, «Confirmar cita»: el acento dice «aquí».
2. **Un rasgo, un significado.** Si cinco cosas son naranjas, ninguna se destaca; si el naranja es solo para lo urgente, lo urgente se ve. La suma de señales las anula.
3. **No se puede depender de la conjunción para lo importante.** Un enlace que solo se distingue por ser un poco más gris *y* un poco más pequeño obliga a una búsqueda serial: la persona tiene que mirar todos los elementos.

## Las leyes de la Gestalt: proximidad, semejanza, cierre, continuidad y región común

El cerebro no suma píxeles: arma **objetos**. Max Wertheimer, Kurt Koffka y Wolfgang Köhler, fundadores de la escuela de la **Gestalt** («forma» o «configuración», en alemán), describieron en los años veinte los principios con que el ojo agrupa lo que ve antes de pensar en ello. El lema es que el todo es más que la suma de las partes. Los que más se usan en diseño de pantallas son cinco:

- **Proximidad** (*proximity*): lo cercano se agrupa. Doce puntos en tres columnas separadas se ven como tres grupos. Es la herramienta más barata: más espacio entre grupos que dentro de ellos.
- **Semejanza** (*similarity*): lo parecido (color, forma, tamaño) se agrupa. Una fila de botones iguales se lee como «lo mismo». Y lo que rompe la semejanza llama la atención.
- **Cierre** (*closure*): el ojo completa los contornos que faltan. Un círculo con huecos se ve como círculo; por eso un ícono simple se reconoce aunque esté incompleto.
- **Continuidad** (*continuity*): el ojo sigue las líneas y curvas suaves, y prefiere verlas como continuas antes que como quebradas. Una columna de campos alineados se lee como una secuencia.
- **Región común** (*common region*): lo que está dentro de un mismo recuadro se agrupa. Fue descrita por Stephen Palmer en 1992, mucho después de los demás, y es un principio fuerte: un marco puede agrupar elementos que están lejos y separar elementos que están juntos.

*Diagrama: **Las cinco leyes de la Gestalt con un ejemplo cada una.** Proximidad: tres columnas de puntos se ven como tres grupos. Semejanza: los puntos de dos colores se ven como filas. Cierre: el círculo con huecos se ve como círculo. Continuidad: dos líneas de puntos que se cruzan se siguen como dos líneas. Región común: dos marcos agrupan los puntos de adentro. Debajo, qué significa cada una en la pantalla de la cita y cómo se combinan en el rediseño.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-5))

En la práctica se combinan, y cuando chocan, gana la más fuerte: la región común pesa más que la proximidad, y la semejanza (el color) más que la proximidad cuando la diferencia es grande. Tomemos la pantalla de agendar. La app actual (A) pone todo con el mismo espacio y los mismos botones grises: el ojo ve una masa de 18 elementos y tiene que mirarlos uno por uno. El rediseño (B) hace tres cosas: las tres tarjetas de servicio se agrupan por región común y semejanza, la tira de 7 días se agrupa por proximidad y se separa de las horas con más espacio, y «Confirmar cita» se separa del resto y es el único del color de acento. El ojo no ve 18 elementos: ve 4 grupos.

> **Laboratorio interactivo: La pantalla de la cita reagrupada con proximidad y región común: compara lo que se lee primero**
>
> Parte de «Como la app actual (A)»: mismo espacio por todas partes, sin marcos. Sube el espacio entre grupos hasta que la lectura diga que el ojo ve 4 grupos; luego baja el espacio y activa los marcos: el agrupamiento persiste. Prueba la semejanza del botón de acento y activa los contornos para ver cómo agrupa el ojo.
>
> La pantalla tiene 4 grupos lógicos (servicio, día, hora y confirmar) y 3 + 7 + 6 + 2 = 18 elementos. El laboratorio calcula qué estructura se ve a partir de dos reglas prácticas, no de constantes de la psicología: la proximidad agrupa cuando el espacio entre grupos es al menos 1,5 veces el espacio interno; un marco agrupa siempre, y pesa más que la proximidad.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-lab-2

## Búsqueda visual y jerarquía: por qué no se ve el botón que está ahí

Hay una paradoja frecuente en las pruebas con usuarios: la persona dice «no hay ningún botón para cancelar» y el botón está en pantalla. Con lo visto hasta aquí, se entiende. Una **búsqueda visual** (*visual search*) es una tarea: la persona tiene una meta («cancelar») y busca un objetivo en la escena. Si el objetivo no se distingue por un rasgo preatentivo, la búsqueda es serial: lenta, impredecible y, cuando el diseño se lo pone difícil, un fracaso. Jeremy Wolfe llamó **búsqueda guiada** (*guided search*) a lo que ocurre en realidad: los rasgos de lo buscado (su color, su forma) guían la atención hacia los candidatos probables, de modo que, entre más rasgos conocidos tenga el objetivo, menos se busca. El problema 1 de la lista del curso («Cancelar» está escondido en el menú ⋮ de cada cita) es de este tipo: no hay rasgo que buscar, porque lo que se busca (un botón de cancelar) no está a la vista; está detrás de un ícono de tres puntos que no dice nada.

La otra cara de la búsqueda es la **jerarquía visual** (*visual hierarchy*): el orden en que la pantalla *invita* a mirar. Es el diseñador quien lo decide, con unas pocas variables:

| Variable | Qué hace | Ejemplo en la cita |
|---|---|---|
| Tamaño | Lo grande se lee antes | «Pedir cita» de 64 px frente a un enlace de 12 px |
| Contraste | Lo que contrasta más con su fondo atrae | Gris oscuro sobre blanco (7 a 1) frente a gris claro (2,85 a 1) |
| Color | Un color distinto entre iguales salta | El único botón de acento de la pantalla |
| Espacio | Lo aislado pesa más | «Confirmar cita» separado del resto |
| Posición | En escritura de izquierda a derecha, arriba a la izquierda se mira primero | El título del servicio, arriba |
| Movimiento | Lo que se mueve en la periferia atrae al instante | Una animación breve en la confirmación |

Dos advertencias. Primero, el principio central: **la saliencia debe coincidir con la importancia**. Si lo más llamativo de la pantalla es un anuncio y lo más importante es «Confirmar cita», la persona se va. Segundo, las personas aprenden a ignorar lo que parece publicidad (**ceguera a los banners**, *banner blindness*; Benway y Lane, 1998): un aviso importante con forma y posición de anuncio no se lee. Y el contraste de un texto no es un gusto: un texto gris claro de 12 px sobre blanco (problema 6, 2,85 a 1) cae por debajo del mínimo de 4,5 a 1 que piden las pautas de accesibilidad para texto normal y, además, es justo lo que el ojo de una persona mayor, como don Aurelio, con lentes de lectura, pierde primero. El capítulo [12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html) vuelve sobre esto.

### Práctica (en el navegador): La prueba de entrecerrar los ojos: ¿qué se ve primero?

Entrecerrar los ojos quita el detalle y deja solo lo que domina: tamaño, contraste, color. Las herramientas de desarrollo lo emulan con un desenfoque. Puedes hacerlo sobre la página que quieras, incluida una app o un sitio de tu trabajo.

1. En **Chrome o Edge**, abre la página y las herramientas de desarrollo con F12. Pulsa Ctrl+Shift+P (Cmd+Shift+P en macOS), escribe «Rendering» y elige «Show Rendering». En «Emulate vision deficiencies» elige «Blurred vision» y mira la página sin acercarte; después elige «Reduced contrast».
2. Escribe, antes de quitar el desenfoque, qué tres cosas se ven primero y en qué orden.
3. Quita el desenfoque y compara con lo que el diseñador *quería* que se viera primero.
4. Con el contraste reducido, ¿qué texto desaparece primero?

**Qué observar:** con el desenfoque se ven bloques, no palabras. Lo que sigue visible es lo grande, lo oscuro, lo de color y lo aislado. Si el botón principal no está entre lo primero que ves, o si un adorno gana al botón, la jerarquía está al revés. Los textos grises de 12 px son lo primero que se pierde con el contraste reducido: es la versión de bolsillo del problema 6.

## Ceguera al cambio y ceguera por falta de atención

La persona no ve todo lo que tiene delante. Dos fenómenos lo demuestran.

La **ceguera al cambio** (*change blindness*) es no darse cuenta de un cambio, a veces enorme, si ocurre sin una señal local que lo delate: un parpadeo, un movimiento, una pausa. Ronald Rensink, Kevin O'Regan y James Clark mostraron en 1997 un método que se volvió clásico, el **paradigma del parpadeo** (*flicker paradigm*): se alternan dos fotos casi iguales, con una pantalla gris entre ellas de 80 ms; la gente puede tardar muchos ciclos en encontrar el cambio, aunque sea grande y esté en el centro. Sin la pausa, el cambio produce un movimiento que atrae la mirada y se encuentra enseguida. La razón es la del ojo: para comparar la imagen de antes con la de ahora hay que atender al sitio justo, y el cerebro no guarda un «cuadro completo» de lo anterior sino unos pocos detalles de lo que atendió. Daniel Simons y Daniel Levin (1998) lo llevaron al extremo en la calle: más de la mitad de las personas a quienes pedían indicaciones (8 de 15) no notó que el desconocido que las atendía era otro tras una interrupción breve.

La **ceguera por falta de atención** (*inattentional blindness*) es no ver algo evidente porque la atención está puesta en otra cosa. Es el experimento del gorila de Daniel Simons y Christopher Chabris (1999): se pide contar los pases de un equipo de baloncesto en un video, y alrededor de la mitad de las personas no ven que un disfraz de gorila cruza la escena y se golpea el pecho. Mack y Rock (1998) lo habían descrito con experimentos más simples.

> **Laboratorio interactivo: Ceguera al cambio: dos versiones de la pantalla alternan y tú buscas la diferencia**
>
> La pantalla de resumen de la cita alterna entre dos versiones que difieren en un solo detalle (la hora, el mes, el color del botón, el enlace «Cancelar cita» o el precio). Haz una ronda con pausa en blanco de 80 ms y otra sin pausa, y compara cuánto tardas. Prueba con distintos cambios: ¿cuál es el más difícil de ver? Si te rindes, el laboratorio te muestra dónde estaba.
>
> Las dos versiones alternan cada 240 ms, con la pausa en blanco que elijas entre ellas. Haz clic sobre la zona que cambia. Si la pausa es de 0 ms, el cambio es un movimiento que llama la atención solo; con la pausa en blanco desaparece la señal de movimiento y hay que buscar con la atención, de a un lugar por vez.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-lab-3

Para una interfaz, el mensaje es incómodo: **un cambio en pantalla que la persona no mira, no existe**. Es la base de varios problemas de la lista del curso. Si la confirmación de una cita aparece como un aviso pequeño arriba mientras la persona mira el botón de abajo, no la ve (en el capítulo [4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html) es la retroalimentación que falta, problema 4). Si una lista se reordena por sí sola, la persona sigue tocando donde estaba el elemento. Si un cambio de precio aparece en un rincón tras elegir una opción, pasa inadvertido (con el costo de una cita, 25 USD o 15 USD, según el servicio, eso no es un detalle). Las soluciones son las que ya vimos: poner la respuesta donde está la mirada (junto al botón que se tocó), dar al cambio un rasgo preatentivo (una animación breve, un color distinto) y dejar una constancia que no se esfuma, no un aviso que desaparece en tres segundos.

## La ley de Weber-Fechner: diferencias que se notan y que no

Si sostienes una piedra de un kilo y alguien le agrega diez gramos, no lo notas. Si sostienes una bolsa de cien gramos y le agregan diez, sí. La diferencia absoluta es la misma; la relativa no. Ernst Weber, en 1834, midió esto con pesos y otros estímulos y encontró algo notable: la **diferencia mínima perceptible** (*just noticeable difference*, JND) es una **fracción constante** del estímulo de partida:

$$
\frac{\Delta I}{I} = k
$$

con $I$ la intensidad de partida, $\Delta I$ el incremento mínimo que se nota y $k$ la **fracción de Weber** (*Weber fraction*), que depende del sentido y de las condiciones. Si, para ilustrar, $k = 0{,}05$: sobre 20 unidades se nota un escalón de 1; sobre 40 hace falta 2, sobre 80 hace falta 4 y sobre 160 hace falta 8. Gustav Fechner, en 1860, partió de la ley de Weber y propuso que la **sensación** crece con el logaritmo de la intensidad:

$$
S = k \cdot \ln\!\left(\frac{I}{I_0}\right)
$$

con $I_0$ el umbral por debajo del cual no se siente nada. Cada vez que la intensidad se duplica, la sensación suma lo mismo. Stanley Stevens (1957) sostuvo después, con más datos, que una **potencia** ($S = k \cdot I^n$) describe mejor muchos sentidos. Para un diseñador alcanza con la idea común: **se percibe la razón, no la diferencia**.

*Diagrama: **Se nota la razón, no la diferencia absoluta.** A la izquierda, la ley de Weber con una fracción ilustrativa de 0,05: el escalón mínimo notable crece con la intensidad de partida (1 sobre 20, 2 sobre 40, 4 sobre 80, 8 sobre 160). A la derecha, la curva de Fechner: la sensación crece con el logaritmo de la intensidad, de modo que cada duplicación (1, 2, 4, 8, 16, 32, 64) suma el mismo paso.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html#02-diagrama-6))

Hay tres usos concretos. **Tamaños de letra:** pasar de 12 a 13 px es un cambio del 8 %, que puede pasar inadvertido; de 12 a 16 px (33 %) se nota con claridad. Por eso las escalas tipográficas son **multiplicativas** (cada nivel es, por ejemplo, 1,25 veces el anterior) y no aditivas. **Claridades:** los códigos de gris de una imagen no son proporcionales a la luz, y el estándar sRGB (*standard RGB*, el espacio de color de casi todas las pantallas) aprovecha justamente esta idea: reparte los 256 niveles con más densidad en las sombras, donde la razón es más sensible ([Color y luz](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html), en Computación gráfica). **Precios y cambios:** una diferencia de 1 USD pasa inadvertida entre 25 y 26, pero llama la atención entre 2 y 3. Y para las pruebas: cuando comparas dos diseños, un cambio demasiado pequeño no se nota, aunque exista, y por eso los experimentos del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html) piden definir de antemano qué tamaño de efecto importa.

> **En la práctica.** **Dónde vive esto hoy.** Las **guías de diseño** de plataformas y sistemas de diseño de empresas de tecnología (Material Design, Human Interface Guidelines, Carbon, entre otros) ya traen la percepción incorporada: tamaños mínimos de blanco táctil, escalas tipográficas multiplicativas, contraste mínimo, un color de acento para la acción principal y paletas probadas para daltonismo. En las herramientas de diseño (Figma, Penpot) hay *plugins* que simulan deficiencias de la visión y calculan el contraste, y los navegadores traen las mismas simulaciones en sus herramientas de desarrollo. Los **mapas de calor** y los rastreadores oculares (Tobii, y las herramientas de grabación de sesiones como Hotjar o Microsoft Clarity) muestran dónde se mira y dónde se hace clic. Y las pruebas de accesibilidad automáticas (Lighthouse, axe) revisan el contraste de cada texto de la página.

## La idea clave

El ojo ve con nitidez un punto del tamaño de una moneda, y el resto es periferia: el cerebro arma la sensación de una escena completa moviendo la mirada. Antes de que la persona piense, procesa en paralelo los rasgos (un color, un tamaño, un movimiento distinto salta, y una combinación de rasgos no), agrupa por proximidad, semejanza, cierre, continuidad y región común, y selecciona un objeto a la vez según su meta. Percibe razones, no diferencias absolutas, y no ve lo que cambia fuera de su atención. El diseñador no puede cambiar nada de esto; solo puede decidir qué sobrevive a cada etapa. El ojo agrupa y prioriza antes de que la persona piense: el diseño decide qué se ve primero.

## Pruébate

### Pruébate

- **¿Por qué un texto gris claro de 12 px a la derecha de un botón puede no ser visto aunque la persona mire la pantalla?**
  Respuesta: La fóvea, de unos 2°, solo ve nítido el punto de la mirada; a 10° del botón la agudeza es una quinta parte, y el texto tiene además poco contraste (2,85 a 1 frente a los 4,5 a 1 recomendados). La periferia detecta que hay algo, no qué dice.
- **¿Por qué en búsqueda de un círculo naranja entre círculos azules el tiempo casi no crece con el número de elementos, y entre cuadrados naranjas y círculos azules sí?**
  Respuesta: En el primer caso el objetivo se distingue por un solo rasgo preatentivo (el color) y la búsqueda es paralela. En el segundo se define por una conjunción de dos rasgos y hay que atender a cada elemento, uno por uno: unos 25 ms por elemento.
- **Un estado de la cita se muestra «Confirmada» en verde y «Cancelada» en rojo. ¿A quién le falla y cómo lo arreglas?**
  Respuesta: A las personas con una deficiencia rojo-verde (cerca de 8 % de los hombres), para quienes los dos colores casi se confunden. Se arregla con un ícono (✓ y ✕) y el texto, de modo que el color no sea la única señal.
- **Dos grupos de botones tienen el mismo espacio entre ellos que dentro de cada uno. ¿Qué ley de la Gestalt no está ayudando y cuáles dos puedes usar para separarlos?**
  Respuesta: No ayuda la proximidad (el espacio entre grupos debe ser claramente mayor que el interno). Puedes usar más espacio entre grupos o un marco por grupo (región común), o un color distinto por grupo (semejanza).
- **Si el escalón mínimo que se nota es el 5 % de la intensidad, ¿cuánto hay que subir una intensidad de 80 para notar la diferencia, y cuánto una de 160?**
  Respuesta: $\Delta I = 0{,}05 \times 80 = 4$ y $0{,}05 \times 160 = 8$: el doble, porque el estímulo de partida es el doble. Es la ley de Weber.
- **Un aviso de «Cita confirmada» aparece 3 segundos arriba de la pantalla mientras la persona mira el botón de abajo. ¿Qué fenómeno explica que no lo vea y cómo lo mejorarías?**
  Respuesta: La ceguera por falta de atención (y al cambio): lo que aparece lejos del foco de atención no se ve. Se pone la confirmación junto al botón tocado, con un rasgo preatentivo y sin que desaparezca.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la agudeza visual «20/20» y cómo se traduce a un tamaño de letra legible en una pantalla a cierta distancia?
   Pista: busca «visual acuity 20/20 arcminutes letter height».
2. ¿Cómo funciona la prueba de Ishihara para detectar daltonismo y qué mide exactamente?
   Pista: busca «Ishihara plates pseudoisochromatic».
3. ¿Qué es un mapa de saliencia y cómo lo calculan los modelos computacionales de atención visual?
   Pista: busca «Itti Koch Niebur saliency map 1998».
4. ¿Qué es el amontonamiento (*crowding*) en la visión periférica y por qué una letra que se lee sola deja de leerse entre otras?
   Pista: busca «visual crowding Bouma law periphery».
5. ¿Qué dice la teoría de detección de señales sobre notar una diferencia y cómo se relaciona con la ley de Weber?
   Pista: busca «signal detection theory d prime just noticeable difference».

## Para saber más

### Para saber más

- [Chrome DevTools, «Emulate vision deficiencies»](https://developer.chrome.com/docs/devtools/rendering/apply-effects) · cómo simular deficiencias de la visión en el navegador, en inglés
- [Christopher Healey, «Perception in Visualization»](https://www.csc2.ncsu.edu/faculty/healey/PP/) · rasgos preatentivos con demostraciones interactivas, en inglés
- [Ronald Rensink, demostraciones del paradigma del parpadeo](http://www.cs.ubc.ca/~rensink/flicker/) · para ver la ceguera al cambio, en inglés
- [Machado, Oliveira y Fernandes (2009), «A Physiologically-based Model for Simulation of Color Vision Deficiency»](https://www.inf.ufrgs.br/~oliveira/pubs_files/CVD_Simulation/CVD_Simulation.html) · el modelo detrás de la simulación de este capítulo, en inglés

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

---

# Diseño de interacción

*En la app actual de la clínica hay que dar tres toques para cancelar una cita, y el último está dentro de un menú de tres puntos; si se acierta, la cita desaparece sin avisar. En el rediseño bastan dos toques, el botón se ve y queda un «Deshacer» unos segundos. Entre una versión y otra no cambió ninguna función: cambió cómo se organiza lo que hay, qué estilo de interacción se eligió, qué pasa cuando alguien se equivoca, en qué orden se piden los datos y dónde cae el pulgar. Este capítulo recorre esas decisiones, una por una, con las cifras de la app.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Arquitectura de la información: organizar, etiquetar y navegar

Hasta aquí el curso explicó a la persona: cómo ve ([capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html)), cuánto recuerda y en cuánto tiempo apunta o elige ([capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)) y cómo se imagina la máquina ([capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html)). Con la investigación ([capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html)) y los prototipos ([capítulo 6](https://aaramirez.github.io/interaccion-humano-computador/06-del-problema-al-prototipo.html)) en la mano, empieza el oficio de decidir cómo se comporta lo que se construye: el **diseño de interacción** (*interaction design*), el diseño de cómo una persona actúa sobre un sistema y de cómo el sistema responde.

La primera decisión es la más silenciosa: dónde vive cada cosa. La **arquitectura de la información** (*information architecture*) es el diseño de la estructura de un sistema para que la gente encuentre lo que busca y entienda dónde está. Rosenfeld, Morville y Arango la descomponen en cuatro sistemas que cooperan: de **organización** (cómo se agrupan los contenidos y las funciones), de **etiquetado** (cómo se llaman), de **navegación** (cómo se recorren) y de **búsqueda** (cómo se consultan).

> **Imagínalo así.** Un supermercado tiene miles de productos y nadie los lee todos. Los agrupa en pasillos (organización), los rotula con carteles que dicen «Lácteos» y no «Sección 14-B» (etiquetado), pone un letrero grande en cada entrada de pasillo (navegación) y, si todo falla, tiene un empleado al que se le pregunta (búsqueda). Un supermercado con la leche en «Sección 14-B» funciona bien para quien ya sabe dónde está y fatal para quien llega por primera vez, que es casi siempre la persona que importa.

La app de la clínica es pequeña, y eso permite ver las decisiones a simple vista. En la app actual (A) el inicio muestra solo dos cosas, Mis citas y un menú ⋮, y dentro del menú están Agendar, Mi cuenta y Ayuda. Para cancelar hay que entrar en Mis citas, tocar el menú ⋮ de la cita y elegir Cancelar: tres toques, el último escondido. En el rediseño (B) el inicio tiene un botón grande «Pedir cita», y en Mis citas cada cita muestra su «Cancelar» a la vista: dos toques. La estructura no cambió mucho; cambió **dónde está lo frecuente**. Es el problema 1 de la lista de la app actual.

*Diagrama: **La misma app, dos estructuras.** A la izquierda, el mapa de la app actual: para cancelar se toca Mis citas (1), el menú de tres puntos de la cita (2) y Cancelar (3), y Agendar, escondido en el menú ⋮ del inicio, abre un registro de 12 campos. A la derecha, el rediseño: Pedir cita pide primero el servicio, el día y la hora, y Cancelar está a la vista en cada cita: dos toques.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-1))

Tres ideas gobiernan una buena estructura.

**Ancho frente a profundidad.** Una jerarquía puede tener muchas opciones por nivel (ancha) o pocas pero muchos niveles (profunda). Elegir entre $n$ opciones cuesta, según la ley de Hick-Hyman (*Hick–Hyman law*) del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html), $T = a + b\log_2(n + 1)$: con los parámetros del curso, 12 opciones en una lista (el menú de la app actual) cuestan 0,755 s y 3 tarjetas de servicio (B) cuestan 0,500 s. Pero cada nivel extra suma otra lectura y otro toque, y estudios como el de Larson y Czerwinski (1998) hallaron que las jerarquías muy profundas se recorren peor que las anchas: la regla práctica es **pocos niveles y un número manejable de opciones en cada uno**, más cerca de 5 a 9 que de 20.

**El rastro de la información.** Cuando alguien busca algo y no sabe dónde está, se comporta como un animal que sigue un olor: elige el enlace cuyo texto más se parece a lo que busca. Pirolli y Card lo llamaron **rastro de la información** (*information scent*, la señal que una etiqueta da sobre lo que hay detrás). «Mis citas» tiene buen rastro para quien quiere cancelar; «Mi cuenta» tiene mal rastro, porque suena a datos personales; y un menú ⋮ no tiene ninguno: no dice qué hay dentro.

**Etiquetas en el idioma de la gente.** Las etiquetas son la parte más sensible de una arquitectura, porque son la única que se lee. «Servicio CG-30» (código interno de la Consulta general), «slot» y «registro» son nombres del sistema, no de la persona (problema 9). «Pedir cita» y «Mis citas» salen de cómo hablan los pacientes en las entrevistas del capítulo 5, no del equipo de desarrollo. Una etiqueta debe ser **mutuamente excluyente** con sus vecinas (que dos etiquetas no parezcan lo mismo), **informativa** (que diga qué hay detrás) y **consistente** (el mismo nombre para lo mismo en toda la app).

La navegación completa el sistema: la **global** (la barra inferior de un teléfono) está en todas las pantallas, la **local** pertenece a una sección y la **contextual** vive dentro del contenido (el «Cancelar» dentro de la cita). En cualquier pantalla debe responder tres preguntas: ¿dónde estoy?, ¿qué hay aquí? y ¿adónde puedo ir?

## Clasificación de tarjetas y prueba de árbol

¿Cómo se sabe cómo agrupa la gente las funciones? No se adivina: se les pide que las agrupen. En la **clasificación de tarjetas** (*card sorting*) cada participante recibe tarjetas, una por función o contenido, y las ordena en grupos que le parezcan naturales. Hay tres variantes. En la **abierta** (*open*) el participante crea los grupos y los nombra: sirve para descubrir cómo piensa. En la **cerrada** (*closed*) los grupos ya existen y se reparten las tarjetas: sirve para comprobar una estructura. La **híbrida** parte de grupos propuestos pero deja crear nuevos. Se hace con papel y una mesa, o a distancia con herramientas como OptimalSort.

Cuántos participantes: Nielsen, apoyado en un estudio de Tullis y Wood, recomienda unos 15: con 5, el resultado correlaciona 0,75 con el de una muestra enorme; con 15, 0,90, y después los rendimientos decrecen.

El resultado se resume en una **matriz de similitud** (*similarity matrix*): para cada pareja de tarjetas, qué porcentaje de participantes las puso en el mismo grupo. Una pareja con 90 % va junta; una con 25 % no; las intermedias son las interesantes, porque revelan etiquetas ambiguas. Un agrupamiento jerárquico (*hierarchical clustering*) convierte la matriz en un **dendrograma** (*dendrogram*), un árbol que muestra qué tarjetas se unen primero. Pero el resultado no es la arquitectura final: las tarjetas se ordenan sin contexto ni tareas, y sirven para descubrir **qué agrupa la gente**; luego el diseñador decide.

> **Laboratorio interactivo: Clasificación de tarjetas abierta: agrupa las funciones de la app y compara con la de 30 usuarios**
>
> Asigna cada una de las 16 funciones a un grupo y mira, en la matriz de similitud, cuántos de 30 usuarios simulados juntaron cada pareja. Tus parejas llevan un borde oscuro: si caen en celdas oscuras, coincides con la mayoría; si caen en celdas claras, agrupaste distinto. Prueba con el ejemplo y mueve «Historial de citas»: es la tarjeta más ambigua (algunos la juntan con las citas y otros con los resultados). Toca una celda para ver su porcentaje.
>
> Cada número es una función de la app de la clínica; hay cinco grupos posibles (clasificación abierta: tú decides qué va junto).
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-lab-1

La clasificación de tarjetas dice cómo agrupa la gente, no si la estructura permite **encontrar**. Eso lo mide la **prueba de árbol** (*tree testing*): al participante se le muestra solo el árbol de etiquetas, sin diseño visual, ni color, ni íconos, y se le pide una tarea («Cancela la cita del jueves»). Navega por los niveles, retrocede si se arrepiente y marca dónde cree que está la función. El registro guarda la ruta, si **acertó** (llegó a la rama correcta), si fue **directo** (sin retroceder) y cuánto tardó.

*Diagrama: **Una prueba de árbol.** El participante recibe la tarea (1), ve el primer nivel del árbol de B como texto (2), elige «Mis citas» (3), ve el segundo nivel (4) y sigue o retrocede hasta marcar su respuesta (5); el registro guarda la ruta, los retrocesos y el éxito (6). Ejemplo con 20 personas: 14 aciertan y 11 de ellas van directo.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-2))

Un ejemplo con números ilustrativos (la prueba, como los demás datos del curso, es inventada). Dos árboles para la tarea «Cambiar la cita a otro día» (T3): en uno, la sección se llama «Agenda»; en el otro, «Mis citas». Con 20 participantes por árbol, aciertan 9 en el primero (45 %) y 14 en el segundo (70 %). Parece una victoria clara de «Mis citas», pero el intervalo de confianza de 95 % va de 26 % a 66 % para el primero y de 48 % a 86 % para el segundo, y **se solapan**. La prueba de árbol es muy buena para ver *dónde* se pierde la gente (qué rama se elige por error) y descartar etiquetas malas; para decidir entre dos estructuras hace falta una muestra mayor o un experimento (el [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html)).

### Práctica (en la terminal): Calcula la matriz de similitud de una clasificación de tarjetas con Python

Vas a guardar un programa de unas 40 líneas en `tarjetas.py` y a ejecutarlo. Solo usa la biblioteca estándar de Python 3 (se descarga gratis de python.org): no necesita entorno virtual ni `pip`. Los datos son 5 participantes que agruparon 8 funciones; después cambia las clasificaciones por las tuyas.

```
from itertools import combinations

tarjetas = ["Pedir cita", "Cambiar cita", "Cancelar cita", "Historial", "Resultados", "Vacunas", "Pagar", "Recibos"]

# Cada participante agrupó las 8 tarjetas como quiso (datos inventados; cambia los tuyos aquí)
clasificaciones = {
    "participante 1": [["Pedir cita", "Cambiar cita", "Cancelar cita"], ["Historial", "Resultados", "Vacunas"], ["Pagar", "Recibos"]],
    "participante 2": [["Pedir cita", "Cambiar cita", "Cancelar cita", "Historial"], ["Resultados", "Vacunas"], ["Pagar", "Recibos"]],
    "participante 3": [["Pedir cita", "Cambiar cita", "Cancelar cita"], ["Historial", "Resultados", "Vacunas", "Recibos"], ["Pagar"]],
    "participante 4": [["Pedir cita", "Cambiar cita"], ["Cancelar cita", "Historial"], ["Resultados", "Vacunas"], ["Pagar", "Recibos"]],
    "participante 5": [["Pedir cita", "Cambiar cita", "Cancelar cita"], ["Historial", "Resultados", "Vacunas"], ["Pagar", "Recibos"]],
}

n = len(clasificaciones)
juntas = {par: 0 for par in combinations(range(len(tarjetas)), 2)}
for grupos in clasificaciones.values():
    for grupo in grupos:
        for a, b in combinations(sorted(tarjetas.index(t) for t in grupo), 2):
            juntas[(a, b)] += 1

print("Pareja de tarjetas".ljust(34), "juntaron", "porcentaje")
for (a, b), c in sorted(juntas.items(), key=lambda kv: -kv[1]):
    if c:
        print(f"{tarjetas[a]} + {tarjetas[b]}".ljust(34), f"{c} de {n}".ljust(8), f"{100 * c / n:.0f} %")

# Grupos candidatos: une las parejas que la mayoría juntó (más de la mitad de los participantes)
padre = list(range(len(tarjetas)))
def raiz(i):
    while padre[i] != i:
        i = padre[i]
    return i
for (a, b), c in juntas.items():
    if c > n / 2:
        padre[raiz(a)] = raiz(b)
grupos = {}
for i, t in enumerate(tarjetas):
    grupos.setdefault(raiz(i), []).append(t)
print("\nGrupos candidatos (parejas juntadas por más de la mitad):")
for g in grupos.values():
    print(" -", ", ".join(g))
```

```
# Windows (PowerShell)
python --version
python tarjetas.py

# macOS y Linux
python3 --version
python3 tarjetas.py
```

1. Ejecuta el programa y anota las dos parejas que los 5 participantes juntaron siempre.
2. Cambia las clasificaciones del participante 4 para que junte «Cancelar cita» con «Pagar» y vuelve a ejecutar: mira cómo cambian los porcentajes y los grupos candidatos.
3. Pide a cinco personas cercanas que agrupen las mismas 8 tarjetas en papel (sin guardar sus nombres) y escribe sus grupos.

**Qué observar:** «Pedir cita» y «Cambiar cita», y «Resultados» y «Vacunas», salen con 5 de 5 (100 %). «Historial» queda en 60 % con «Resultados» y con «Vacunas» y entre 20 y 40 % con las citas: es la tarjeta ambigua, la que justificaría una etiqueta más clara («Historial médico») o un segundo acceso. Con solo 5 participantes un solo cambio mueve un porcentaje 20 puntos: por eso se recomiendan unos 15.

## Estilos de interacción: comandos, menús, formularios, manipulación directa

Una vez que se sabe qué hay y dónde, falta decidir **cómo** se actúa. Shneiderman clasificó las maneras de dialogar con un sistema en **estilos de interacción** (*interaction styles*), y cada uno da una respuesta distinta a la tarea T2, «cancelar la cita del jueves».

1. **Comandos** (*command language*): la persona escribe una orden, `cancelar P-0042 jueves`. Exige recordar la sintaxis y el nombre, y por eso es difícil para el novato; a cambio, un experto es muy rápido y puede encadenar y automatizar órdenes. Es el estilo de la terminal, de las hojas de cálculo con fórmulas y de las paletas de comandos de los editores.
2. **Menús** (*menu selection*): se elige entre opciones visibles. Es **reconocer en vez de recordar** ([capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html)): no hace falta saber nada de antemano. Mis citas, el menú ⋮, Cancelar: tres toques.
3. **Formularios** (*form fill-in*): se rellenan campos que el sistema ordena y valida: «¿Qué cita?», «¿Seguro?», Enviar. Guían paso a paso y son buenos cuando hay mucho que preguntar y poco que decidir.
4. **Manipulación directa** (*direct manipulation*): la persona actúa sobre una representación visible del objeto, con acciones físicas y reversibles. Deslizar la cita hacia un lado y ver que sale de la lista, con un aviso «Deshacer», es manipulación directa.

La manipulación directa, descrita por Shneiderman en 1983, y analizada con más profundidad por Hutchins, Hollan y Norman en 1985, tiene cuatro rasgos: los objetos y sus acciones se ven continuamente; las acciones son físicas (arrastrar, tocar) en lugar de sintaxis; son **rápidas, incrementales y reversibles**, y el resultado se ve al instante. Es el estilo que acorta los dos golfos del ciclo de acción del capítulo 4: lo que se puede hacer se ve, y lo que pasó también.

*Diagrama: **Cuatro estilos con la misma tarea.** Cancelar la cita del jueves con un comando, un menú, un formulario o manipulación directa, valorado en cuánto hay que recordar, la rapidez de un experto, la facilidad de un novato y el riesgo de un desliz grave. Es una valoración cualitativa del curso, no una medida.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-3))

Ningún estilo gana siempre. Los **comandos** y los **atajos** de teclado ayudan a quien repite una tarea muchas veces (la recepcionista agenda decenas de citas al día: para ella un atajo vale más que un menú, y el modelo de pulsaciones (KLM, *Keystroke-Level Model*) del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html) permite estimarlo); los **menús** y las tarjetas ayudan a quien llega sin saber (un paciente que usa la app una vez al mes); los **formularios** ordenan cuando hay datos que pedir; la **manipulación directa** brilla donde hay objetos visibles (un calendario) y flaquea donde no hay nada que tocar. Los buenos diseños **mezclan**: B usa tarjetas para elegir el servicio (menú), una tira de 7 días para el día (manipulación directa por selección) y un formulario corto para el registro. Esa mezcla es **flexibilidad y eficiencia de uso**, la séptima heurística de Nielsen del [capítulo 8](https://aaramirez.github.io/interaccion-humano-computador/08-evaluacion-por-inspeccion.html): el novato usa el camino largo y visible, y el experto, el atajo.

Una quinta familia, el **lenguaje natural** (voz y texto libre), tiene sus propios problemas: el [capítulo 13](https://aaramirez.github.io/interaccion-humano-computador/13-interfaces-de-voz-y-con-ia.html) le dedica el diálogo completo.

> **En la práctica.** **Dónde vive esto hoy.** Las paletas de comandos (Ctrl o Cmd más Mayús más P en editores como Visual Studio Code) son comandos con una capa de menú: se escribe poco y se **reconoce** el resultado. Las apps de correo del teléfono, como Mail de iOS y Gmail, tienen manipulación directa para archivar o borrar (se desliza el mensaje) con un «Deshacer» abajo; como el gesto no es evidente, casi siempre hay también un botón. Y las guías de plataforma (Material Design de Google, *Human Interface Guidelines* de Apple) dan componentes ya diseñados para cada estilo.

## Prevenir errores y ayudar a recuperarse: confirmar, deshacer, mensajes útiles

El [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html) distingue los **deslices** (*slips*: la intención era buena y la acción salió mal, como tocar la cita de al lado) de las **equivocaciones** (*mistakes*: la intención era errónea, como creer que «03/04» es el 4 de marzo). Los dos son humanos y predecibles, y el diseño de interacción les responde con cuatro defensas, de la más fuerte a la más débil.

1. **Eliminar la condición del error.** Si el calendario no deja elegir un día pasado, no hay error posible; si la fecha se elige de una tira de días escritos («martes 14») en vez de teclearse como «dd/mm/aaaa», el problema 2 desaparece. Es la defensa mejor: no pide nada a la persona.
2. **Restringir y dar valores por defecto.** Un horario ocupado no se ofrece; el servicio más pedido viene seleccionado.
3. **Confirmar antes de actuar.** Un diálogo «¿Seguro que quieres cancelar?».
4. **Permitir deshacer después de actuar.** El mensaje «Cita cancelada · Deshacer».

Las dos últimas parecen equivalentes y no lo son. El diálogo de confirmación se apoya en un supuesto falso: que la persona lo **lee**. Quien cancela diez citas en una mañana, como la recepcionista, aprende a pulsar «Aceptar» antes de ver el texto: es **habituación**. Raskin lo dijo en *The Humane Interface*: el desliz ocurre cuando la persona no estaba atenta, que es justo cuando tampoco lee el diálogo. Además, cuesta a todos: el que acertó también paga el toque extra. **Deshacer** funciona al revés: no cuesta nada a quien acierta, el desliz se ve **después**, cuando es evidente (la cita desapareció de la lista), y la persona corrige en un toque. Es el principio de **control y libertad del usuario**, la tercera heurística de Nielsen.

*Diagrama: **Tres formas de cancelar.** En la app actual, un toque borra la cita sin aviso y sin vuelta atrás (problema 8). Con confirmar, el toque abre un diálogo; por costumbre se acepta sin leer y el desliz casi nunca se detecta. Con deshacer, la cita sale de la lista, aparece el aviso y hay unos segundos para volver atrás; pasado el plazo, la cancelación es definitiva.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-4))

> **Laboratorio interactivo: Deshacer frente a confirmar: cancela citas por error en dos versiones y cuenta las pérdidas**
>
> A la izquierda cancelas citas de verdad con la versión que elijas; la tarea cambia en cada ronda y tocar otra cita es un desliz. A la derecha, 200 cancelaciones simuladas con una semilla fija. Con los valores por omisión (8 % de deslices, 70 % que acepta sin leer, 8 s de plazo, 4 s para notar el desliz) borrar al instante pierde las 20 citas equivocadas, confirmar pierde 14 y cuesta 300 s de tiempo extra a todos, y deshacer pierde 2. Mueve el hábito de aceptar a 0 % para ver cuándo confirmar funciona y súbelo para ver por qué deja de hacerlo; acorta el plazo de deshacer y mira cuándo deja de bastar.
>
> Con confirmar, quien lee el diálogo se salva; quien acepta por costumbre, no. Con deshacer basta con que la persona vea el desliz dentro del plazo.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-lab-2

Eso no vuelve inútil toda confirmación. Sirve cuando **aporta información que la persona no tiene**, no cuando repite lo que acaba de hacer. En la clínica hay un caso: cancelar con **menos de 24 horas de anticipación** cuesta la mitad del servicio (12,50 USD de una Consulta general de 25 USD). Ahí un aviso («Faltan menos de 24 horas: se cobrará 12,50 USD. ¿Cancelar igual?») cambia la decisión y no se vuelve rutina, porque casi nunca aparece. La regla: **hacer reversible lo que se pueda y confirmar solo lo irreversible o lo que tiene un costo que la persona no conoce**.

Queda lo que dice el sistema cuando algo falla. En la app actual, si el horario ya se tomó, sale «Error 409» (problema 7): un número del protocolo HTTP (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto) que significa «conflicto» y que a una persona no le dice nada. Un buen mensaje de error tiene tres partes: **qué pasó** en lenguaje de la persona, **por qué** (si ayuda) y **qué hacer**, y no culpa a quien lo recibe. Las guías de redacción de errores insisten en que sea visible, preciso y constructivo. El «Error 409» queda así: «Ese horario se acaba de ocupar. Estos siguen libres: 09:30, 10:00 y 10:30.», con los tres horarios como botones. El código puede ir en letra chica para el soporte técnico, pero no es el mensaje.

La contraparte del error es **confirmar el éxito** (problema 4: tras «Confirmar» no hay mensaje). B termina con una pantalla que dice «Tu cita quedó agendada: martes 14, 09:30», con el día en letras: retroalimentación, el segundo golfo del ciclo de acción.

## Formularios que se llenan: orden, valores por defecto y validación en el momento

Casi todo lo que una app le pide a una persona es un formulario, y casi todo abandono ocurre en uno. En la app actual, un registro de **12 campos** aparece *antes* de ver un solo horario (problema 3): de 1.000 personas que abren «Agendar», 640 terminan el registro, y se pierden 360 (36 %), que es el mayor abandono de todo el trámite. B cambia el orden y la cantidad.

*Diagrama: **El mismo trámite en otro orden.** Arriba, la app actual con su embudo de un mes: de 1.000 que abren «Agendar», 640 terminan el registro de 12 campos, 560 eligen servicio, 470 eligen fecha y hora, 410 confirman y 380 crean la cita (38 %). Abajo, el rediseño: servicio, día y hora primero, y un registro mínimo de tres campos después de haber elegido el horario.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-5))

Las reglas que sostienen ese rediseño son pocas y valen para casi cualquier formulario.

- **Pedir solo lo necesario, y cuando se necesita.** Cada campo tiene un costo de abandono. El nombre, el teléfono y la fecha de nacimiento bastan para identificar a un paciente; el seguro y la dirección se piden cuando hacen falta (la **minimización** de datos: [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html)). Y **después** de que la persona ya vio el valor: nadie quiere registrarse para ver un horario.
- **Orden según la tarea, no según la base de datos.** Primero lo que la persona quiere (el servicio) y al final lo que quiere el sistema (los datos de contacto), en **una sola columna**: los ojos bajan en línea recta ([capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html)).
- **Etiquetas visibles, arriba del campo.** El texto de ayuda dentro del campo (*placeholder*) desaparece al escribir y obliga a recordar qué iba ahí.
- **El tipo de campo correcto.** Teléfono con teclado numérico; fecha con selector; y atributos de autocompletado para que el navegador llene lo que ya sabe (la implementación está en [Frontend, formularios](https://aaramirez.github.io/frontend/06-formularios.html)). Para una fecha **conocida** como la de nacimiento, el sistema de diseño del gobierno del Reino Unido recomienda tres campos (día, mes y año): el ojo no se pierde en un calendario de 80 años atrás.
- **Valores por defecto que ayudan.** El servicio más pedido puede venir marcado, y el primer día disponible también. Un valor por defecto es una decisión tomada en nombre de la persona, y por eso **debe favorecerla**.
- **Validar en el momento, pero con paciencia.** Avisar mientras la persona todavía escribe («correo no válido» a la tercera letra) molesta; esperar al final obliga a buscar. La práctica recomendada, de Wroblewski y otros, es validar **al salir del campo**, con un mensaje que diga cómo arreglarlo. Y **nunca borrar lo escrito**: la sesión que vence a los 5 minutos y borra todo (problema 10) es lo opuesto; el formulario debe guardar el borrador o avisar antes de vencer.

Un último caso: la fecha. En la app actual se escribe a mano y la confirmación muestra «03/04», que se lee como 3 de abril o como 4 de marzo; dos de los cinco participantes de la prueba del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html) agendaron el día equivocado. B la reemplaza por una **tira de 7 días con el día escrito** («martes 14»): no mejoró la validación, eliminó la posibilidad de equivocarse.

## Pantallas táctiles: el dedo gordo, zonas de alcance y gestos

Un teléfono cambia las reglas del apuntado. El ratón tiene un puntero fino, preciso y que se ve; el dedo es grueso, **tapa** lo que va a tocar y no tiene un estado de «encima» (*hover*) para anticipar nada. La yema mide cerca de 10 mm de ancho, y un botón menor que eso no se puede tocar con precisión: es el **problema del dedo gordo** (*fat finger problem*). Parhi, Karlson y Bederson (2006), en un estudio del pulgar con una mano, recomendaron blancos de unos 9 a 10 mm. Por eso las guías fijan mínimos: **24 px de CSS** (*Cascading Style Sheets*, el lenguaje de estilo de la web) en las pautas WCAG (*Web Content Accessibility Guidelines*) 2.2, criterio 2.5.8, de nivel AA (las WCAG tienen tres niveles de conformidad, A, AA y AAA —la «triple A», la más exigente—, de menor a mayor exigencia); **44 px de CSS** en el criterio de nivel AAA y **44 pt** (puntos) en la guía de Apple; y **48 dp** (*density-independent pixels*, píxeles independientes de la densidad) en Material Design, con separación entre blancos. Los botones de la app actual son de 24 px y están pegados (problema 5): cumplen el mínimo legal y fallan lo que importa, que es tocar el que se quería.

La ley de Fitts (*Fitts's law*), $MT = a + b\log_2\left(\frac{D}{W} + 1\right)$, sigue valiendo con el dedo: lo que cuesta es llegar a un blanco **chico y lejano**. Con los parámetros de ejemplo del curso, «Cancelar cita» en A (24 px a 600 px) tiene un índice de dificultad de 4,70 bits y 0,805 s; en B (96 px a 300 px), 2,04 bits y 0,407 s. El blanco cuatro veces mayor y la mitad de lejos cuesta la mitad de tiempo; con el dedo, además, el error baja más aún.

El segundo factor es **dónde cae el pulgar**. Hoober (2013) observó a 1.333 personas usando su teléfono en la calle y en paradas de bus: el 49 % usaba **una mano**, el 36 % lo sostenía con una y tocaba con el dedo de la otra, y el 15 % usaba dos manos. Paola, la protopersona que pide citas desde el bus, es del primer grupo. Con una mano, el pulgar pivota desde la esquina inferior: llega fácil a un arco abajo, se estira en el centro y apenas alcanza la esquina opuesta de arriba. Es la **zona del pulgar** (*thumb zone*), que se invierte para quien usa la izquierda.

*Diagrama: **La zona del pulgar, a mano derecha.** Un teléfono de 360 × 740 px con tres zonas desde la esquina inferior derecha: fácil (hasta 200 px), se estira (hasta 330 px) y difícil (la esquina de arriba, del lado de la otra mano). En A, «Cancelar» (24 px) queda arriba y a la izquierda; en B, «Pedir cita» y «Confirmar cita» (96 × 48 px) van abajo, en la zona fácil, y «Cancelar» queda a 300 px, en la zona «se estira». Es un modelo simplificado del curso a partir de los mapas de Hoober, no una medición.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-diagrama-6))

Tres reglas de colocación salen del mapa. Lo **frecuente y lo que confirma** va abajo, al alcance del pulgar (B pone «Pedir cita» y «Confirmar cita» en el borde inferior). Lo **destructivo** va al alcance pero **separado** de lo frecuente y con «Deshacer», para que un toque no accidental no cancele. Lo **raro** va arriba, donde llegar cuesta un poco: ese esfuerzo protege contra el toque sin querer.

> **Laboratorio interactivo: Zona del pulgar: mueve los botones en un teléfono simulado y mira el mapa de alcance**
>
> Toca la pantalla para mover el botón elegido, cambia su tamaño y alterna entre mano derecha, izquierda y dos pulgares. Con el botón «Poner la app actual (A)» «Cancelar» queda arriba, a 600 px, con 24 px: zona difícil, 0,805 s. Con «Poner el rediseño (B)», a 300 px y con 96 px: 0,407 s. Prueba qué le pasa a un botón de 96 px en la esquina opuesta y qué le pasa a uno de 24 px al alcance del pulgar: el tamaño y el lugar importan los dos.
>
> Toca o haz clic en la pantalla para mover el botón elegido (su centro va donde tocas). El punto rojo es la base del pulgar. Las zonas son un modelo simplificado a partir de los mapas de Hoober: fácil a menos de 200 px del pulgar, se estira hasta 330 px y más allá es difícil. El tiempo usa la ley de Fitts con los parámetros de ejemplo del curso (a = 0,10 s, b = 0,15 s/bit), solo para comparar posiciones, no para predecir un pulgar. Los mínimos: 24 px (WCAG 2.2, nivel AA), 44 px (nivel AAA y guía de Apple) y 48 px (Material Design).
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html#07-lab-3

Los **gestos** (deslizar, mantener pulsado, pellizcar) añaden dos problemas. El **descubrimiento**: un gesto no se ve, y Norman y Nielsen advirtieron en 2010 que muchas interfaces gestuales eran un retroceso porque falta el significante del [capítulo 4](https://aaramirez.github.io/interaccion-humano-computador/04-modelos-mentales.html): nada indica que deslizar la cita la cancela. Y la **accesibilidad**: no todos pueden hacer un gesto de dos dedos o de arrastre, por lo que WCAG 2.2 pide una alternativa de un solo toque (criterios 2.5.1 y 2.5.7). La regla práctica: **un gesto es un atajo, nunca el único camino** (el [capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html) lo retoma).

### Práctica (en el navegador): Mide los blancos táctiles de una app o un sitio con las herramientas de desarrollo

Necesitas Chrome o Edge (en Firefox hay un equivalente, el «modo de diseño adaptable»). No hace falta instalar nada ni registrarse; vas a mirar un sitio público de uso común, como el de una tienda o el de tu banco, sin escribir ni enviar datos.

1. Abre el sitio, pulsa `F12` para abrir las herramientas de desarrollo y `Ctrl+Mayús+M` (`Cmd+Mayús+M` en macOS) para activar el modo de dispositivo; elige un teléfono de la lista, por ejemplo «iPhone SE» o «Pixel 7».
2. Abre el selector de elementos (la flecha en la esquina de las herramientas) y pasa el cursor sobre tres botones o enlaces del sitio: la etiqueta flotante muestra su ancho y su alto en píxeles de CSS.
3. Para cada uno, anota el tamaño y compáralo con 24 px de CSS (WCAG, nivel AA), 44 px de CSS (nivel AAA) o 44 pt (guía de Apple) y 48 dp (Material Design).
4. Mira la distancia entre dos botones vecinos: ¿hay al menos unos 8 px de espacio libre?

**Qué observar:** los enlaces dentro de un párrafo suelen medir menos de 24 px de alto y están exentos en WCAG; los botones, los íconos de barra y los menús deberían llegar a 44 o 48 px. Anota cuáles no, y en cuáles el dibujo es chico pero la zona que se toca es mayor (un buen diseño agranda el área táctil sin agrandar el ícono). Compara con el «Cancelar» de 24 px de la app actual.

## Patrones oscuros: diseño que engaña y por qué es un problema de ética

Todo lo anterior supone que el diseñador quiere que la persona logre lo que vino a hacer. Un **patrón oscuro** (*dark pattern*, o *deceptive pattern*) es una decisión de diseño que **usa lo que se sabe de la percepción y la decisión humanas en contra de la persona**: la empuja, la apura o la confunde para que haga algo que le conviene al servicio y no a ella. El término lo propuso Harry Brignull en 2010, y hoy mantiene el catálogo *Deceptive Patterns*. Gray y colegas (2018) los clasificaron en cinco grandes estrategias (acoso, obstrucción, sigilo, interferencia con la interfaz y acción forzada), y Mathur y colegas (2019) rastrearon unos 11.000 sitios de compras y hallaron **1.818 casos** de 15 tipos; 183 sitios hacían prácticas francamente engañosas.

Algunos de los patrones más conocidos tienen su versión en una clínica:

- **Cucaracha** (*roach motel*): entrar es fácil, salir es difícil. Una suscripción que se contrata con un clic y se cancela por teléfono en horario de oficina. Y una cita que se agenda en tres toques pero cuyo «Cancelar» está escondido.
- **«Confirmshaming»**: avergonzar a quien dice que no. El botón de rechazo dice «No, no me importa mi salud».
- **Opciones premarcadas**: la casilla «Quiero recibir ofertas de terceros» ya viene marcada. Los valores por defecto pesan: Johnson y Goldstein (2003) mostraron que donde ser donante de órganos es la opción por defecto, el consentimiento declarado es muy superior al de los países donde hay que marcarla.
- **Desvío** (*misdirection*): un «Aceptar todo» grande y colorido junto a un «Configurar» gris y chico.
- **Urgencia falsa** y **costos ocultos**: «Quedan 2 horarios» (que no es cierto) o un recargo que aparece en el último paso.

Aquí aparece un problema real de la clínica. Cancelar con menos de 24 horas cuesta la mitad: **cada cancelación tardía es un ingreso**. Si el «Cancelar» de A está escondido, ¿es un descuido o es un patrón oscuro? No se sabe mirando la pantalla; se sabe mirando la **intención** y el **efecto**: ¿quién se beneficia del diseño?, ¿lo aprobaría la persona si lo supiera?, ¿el mismo equipo se sentiría cómodo explicándoselo a un paciente? El problema 1 de la app actual es un error de diseño que se detectó en las pruebas; sería una falta ética si se hubiera dejado a propósito al saber que cuesta dinero. La prueba práctica: si una decisión de diseño solo funciona mientras la persona **no se da cuenta**, se parece a un patrón oscuro.

Hay también consecuencias legales: la Ley de Servicios Digitales de la Unión Europea (2022) prohíbe a las plataformas en línea diseñar interfaces que engañen o manipulen. El consentimiento y el diseño que lo respeta están en [Protección de datos, privacidad desde el diseño](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html), y la discusión de fondo (a quién sirve el diseño), en [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/temario.html). La regla de oficio para este curso: el diseño busca que la persona logre **su** meta, y la «conversión» es un medio, no un fin. Una cancelación fácil no es una venta perdida: es la prueba de que se puede confiar en la app.

## La idea clave

Cada decisión de este capítulo responde a una pregunta sobre la persona: ¿dónde espera encontrar lo que busca? (arquitectura y etiquetas), ¿qué tan seguido hace esto? (el estilo de interacción), ¿qué pasa cuando se equivoca? (deshacer antes que confirmar, mensajes con salida), ¿qué le pedimos y cuándo? (formularios cortos, después del valor), ¿dónde cae su dedo? (zonas y tamaños) y ¿a quién sirve el diseño? (ética). Las respuestas de la clínica caben en una línea: **hacer fácil lo frecuente, reversible lo peligroso y visible lo que pasó**.

## Pruébate

### Pruébate

- **¿Cuántos toques cuesta cancelar en la app actual y en el rediseño, y qué cambió?**
  Respuesta: Tres en la app actual (Mis citas, el menú de tres puntos de la cita, Cancelar) y dos en el rediseño (Mis citas, Cancelar, a la vista). Cambió dónde está lo frecuente, no la función.
- **¿Por qué un diálogo «¿Seguro?» protege mal de un desliz y «Deshacer» protege mejor?**
  Respuesta: El desliz ocurre cuando no se presta atención, y entonces tampoco se lee el diálogo; además se acepta por costumbre y todos pagan el toque extra. Con «Deshacer» el desliz se nota después, cuando es evidente, y corregirlo no cuesta nada al que acertó.
- **¿Cuándo sí conviene una confirmación?**
  Respuesta: Cuando aporta información que la persona no tiene o la acción es irreversible; así, conviene avisar que cancelar con menos de 24 horas cuesta 12,50 USD.
- **En una prueba de árbol, 14 de 20 acertaron y 11 fueron directos. ¿Qué porcentaje acertó y qué porcentaje de los que acertaron fue directo?**
  Respuesta: 70 % acertó; de esos 14, 11 fueron directos, es decir el 78,6 % (11 de 14).
- **Un botón «Confirmar cita» de 24 px está en la esquina superior izquierda de un teléfono sostenido con la mano derecha. ¿Qué dos problemas tiene?**
  Respuesta: Es chico (bajo los 44 px de CSS del nivel AAA, los 44 pt de Apple y los 48 dp de Material) y está en la zona difícil del pulgar. Se agranda a 48 px o más y se baja al borde inferior.
- **¿Qué tienen en común el «Cancelar» escondido y la cancelación solo por teléfono?**
  Respuesta: Son el patrón de la cucaracha: entrar es fácil, salir es difícil. Se distingue de un descuido por la intención y por a quién beneficia.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «carga de búsqueda» de un menú y por qué los menús desplegables jerárquicos son difíciles de manejar con ratón?
   Pista: busca «steering law Accot Zhai» y «hierarchical menus».
2. ¿Cómo se calcula un dendrograma a partir de una matriz de similitud, y qué diferencia hay entre unión simple, completa y promedio?
   Pista: busca «hierarchical clustering linkage average complete single».
3. ¿Cómo se mide la prevalencia de un patrón oscuro en miles de sitios, y qué hace difícil contarlos de forma automática?
   Pista: busca «Mathur Dark Patterns at Scale web crawl» y «Deceptive Patterns detection».
4. ¿Qué dice el artículo 25 de la Ley de Servicios Digitales de la Unión Europea sobre el diseño de interfaces en línea?
   Pista: busca «Digital Services Act article 25 online interface design and organisation».

## Para saber más

### Para saber más

- [NN/g, «Tree Testing: Fast, Low-Cost Way to Improve Your IA»](https://www.nngroup.com/articles/tree-testing/) · la prueba de árbol con sus métricas, en inglés (IA es information architecture, arquitectura de la información; NN/g es la sigla de Nielsen Norman Group, una consultora de usabilidad)
- [NN/g, «Confirmation Dialogs Can Prevent User Errors (If Not Overused)»](https://www.nngroup.com/articles/confirmation-dialog/) · cuándo confirmar y por qué ofrecer deshacer, en inglés
- [Hoober, «How Do Users Really Hold Mobile Devices?»](https://www.uxmatters.com/mt/archives/2013/02/how-do-users-really-hold-mobile-devices.php) · el estudio de 1.333 observaciones, en inglés
- [Deceptive Patterns](https://www.deceptive.design/) · el catálogo de Harry Brignull, en inglés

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

---

# Visualización de información interactiva

*La clínica tiene 900 citas en junio y Rebeca, la recepcionista, necesita saber a qué horas se junta más gente en el mostrador. Con una hoja de cálculo de 900 filas la respuesta existe, pero nadie la ve; con un calendario pintado por intensidad, un histograma por hora y un clic para filtrar, se ve en segundos que el lunes es el día más cargado y que las 9 de la mañana son la hora pico. Este capítulo explica por qué: con qué canales visuales el ojo lee mejor un dato, cómo se recorre una visualización (vista general, zoom y filtro, detalle a pedido) y cómo se comprueba, con tareas y tiempos, que una visualización de verdad ayuda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Datos, tareas y codificación: el orden de precisión de Cleveland y McGill y las marcas y canales de Munzner

Una **visualización de información** (*information visualization*) es una representación visual e interactiva de datos abstractos que amplifica lo que la persona puede pensar con ellos. Dos palabras importan: *interactiva*, porque la persona cambia lo que ve, y *amplifica*, porque el objetivo no es un dibujo bonito sino que alguien responda una pregunta que antes no podía responder, o que respondía despacio. Eso la pone en el terreno de este curso: como una interfaz, se evalúa con personas, tareas y medidas, no con opiniones.

El punto de partida es el que ya conoces del [capítulo 5](https://aaramirez.github.io/interaccion-humano-computador/05-investigacion-con-usuarios.html): antes de elegir un dibujo hay que saber **quién pregunta qué**. Tamara Munzner, en *Visualization Analysis and Design*, ordena el diseño en tres preguntas: qué datos hay (*what*), qué quiere hacer la persona con ellos (*why*, la tarea) y cómo se dibujan (*how*). El ejemplo del capítulo es la agenda de la clínica de junio de 2025: 900 citas en 21 días hábiles, con tres consultorios, de 08:00 a 17:00 y con almuerzo de 12:00 a 13:00. Cada cita tiene un día, una hora de inicio, un servicio (consulta general de 30 minutos, control o vacunación de 15), un consultorio y un código de paciente como `P-0042`. Y Rebeca, la recepcionista que agenda por teléfono y recibe las quejas en el mostrador, tiene preguntas concretas: ¿qué días y a qué horas se junta más gente?, ¿se llenan los consultorios?, ¿en qué horas conviene dejar libre a una persona del mostrador?

> **Imagínalo así.** Una visualización es como un mapa de metro. El mapa de metro no dibuja las distancias reales ni las curvas de las vías: dibuja lo que el viajero necesita (qué línea, dónde se cruza, cuántas paradas) y descarta el resto. Cambia la verdad geográfica por la tarea «llegar de A a B». Una visualización es buena cuando el dibujo está hecho para la pregunta de quien la lee, y no para mostrar todos los datos.

Cada columna de los datos tiene un **tipo** (*data type*) que decide qué dibujos tienen sentido: **categórica** (*categorical*, sin orden, como el servicio o el consultorio), **ordinal** (*ordinal*, con orden, como el día de la semana) o **cuantitativa** (*quantitative*, con distancia entre valores, como los minutos de atención). Y cada dibujo se arma con dos piezas que Munzner llama **marcas** (*marks*, la forma básica: un punto, una línea, un área) y **canales** (*channels*, la propiedad visual con que se codifica un dato en la marca: posición, longitud, ángulo, área, color, forma). Una barra es una marca de línea con el canal de longitud para el número de citas y el canal de posición para la hora. Un **mapa de calor** (*heat map*) del calendario es una marca de área (la celda) con el canal de saturación del color para el número de citas y de posición para el día.

| Dato de la agenda | Tipo | Cómo se codifica en el calendario y los histogramas |
|---|---|---|
| Día del mes | ordinal | posición en la cuadrícula (semana y día de la semana) |
| Hora de inicio | ordinal | posición horizontal de cada barra |
| Número de citas | cuantitativo | longitud de la barra o saturación de la celda |
| Servicio | categórico | matiz del color o una fila por servicio |
| Consultorio | categórico | una fila por consultorio |

La pregunta de fondo es cuál canal conviene para cada dato, y la respuesta tiene una base experimental. William Cleveland y Robert McGill publicaron en 1984, en el *Journal of the American Statistical Association*, una serie de experimentos en los que las personas juzgaban qué porcentaje de una marca era otra, con distintos canales. Ordenaron las tareas de la más a la menos precisa: **posición en una escala común**, posición en escalas no alineadas, longitud (junto con dirección y ángulo), área, y por último volumen, curvatura y saturación del color. Heer y Bostock repitieron el estudio en 2010 con voluntarios pagados en línea y confirmaron en lo esencial el orden. La figura 1 lo muestra con la misma pareja de valores, 100 y 60, dibujada con cada canal.

*Diagrama: **El mismo dato en seis canales, de más a menos preciso.** Cada fila codifica la pareja «100 y 60» con un canal distinto. Los dos puntos sobre un eje común se comparan con mucha exactitud; con barras sin base común hay que comparar longitudes que no empiezan en el mismo lugar; con ángulos, con áreas y con saturación el ojo ya estima por aproximación. Abajo, la distinción de Munzner entre canales de magnitud (cuánto) y de identidad (cuál).* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-diagrama-1))

Hay una razón psicofísica detrás: la sensación no crece en proporción a la magnitud. Según la **ley de potencias de Stevens** (*Stevens' power law*), la longitud percibida crece casi en proporción a la real (exponente cercano a 1), pero el área percibida crece mucho más despacio (exponente cercano a 0,7): un círculo con la mitad del área se juzga como algo más de la mitad. Es la misma idea de las diferencias que se notan del [capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html), aplicada a un gráfico. La consecuencia práctica se dice en una línea: **usa el canal más preciso para el dato que más importa**. Si lo que Rebeca debe comparar son los picos de la agenda, esos picos van como posición o como longitud; el color, que el ojo estima peor, se queda para el servicio o para un tercer dato de apoyo.

Cleveland y McGill medían el error con la diferencia entre lo juzgado y lo verdadero, en una escala logarítmica para no dejar que dominara un solo error grande: $\log_2(|\text{juzgado} - \text{verdadero}| + 1/8)$. En el laboratorio no hace falta el logaritmo: mides tu error medio en puntos porcentuales.

> **Laboratorio interactivo: Ordena canales: estima proporciones con posición, longitud, ángulo y área y mira tu error en cada uno**
>
> Cada pregunta muestra dos marcas, A y B, y tú dices qué porcentaje de A es B con el deslizador. Responde unas diez por canal (puedes practicar uno solo con el selector) y mira el gráfico de la derecha: el error medio de cada canal, en puntos porcentuales. Casi todo el mundo se equivoca menos con la posición y más con el área, aunque con pocas respuestas el azar pesa. Si no quieres completar las pruebas, «Usar datos de ejemplo» simula a una persona con errores típicos (un error medio de unos 1,5; 3,6; 5,8 y 11 puntos) para ver el orden completo.
>
> Cada pregunta muestra dos marcas y pide qué porcentaje de A es B (de 15 a 90 %). El orden de Cleveland y McGill predice que el error crece de la posición a la longitud, el ángulo y el área; las respuestas de unas pocas pruebas son ruidosas, así que contesta unas diez por canal antes de comparar. El botón de datos de ejemplo simula a una persona con errores típicos para que veas la gráfica completa.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-lab-1

## Qué gráfico para qué pregunta, en una línea (está en Ciencia de datos)

Elegir el tipo de gráfico según la pregunta (comparar, ver una distribución, una relación o una evolución en el tiempo) es el tema de [Ciencia de datos, visualización](https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html): aquí se asume y se sigue adelante. Basta recordar una regla que sale del orden de arriba: para **comparar valores**, barras con la misma base; para **ver cómo cambia algo en el tiempo**, líneas; para **ver partes de un todo**, barras apiladas o, si son pocas partes y no hay que compararlas con exactitud, una tarta. El embudo de la app actual de la clínica (de 1.000 personas que abren «Agendar» quedan 380 con cita creada, el 38 %) se lee mejor como barras horizontales alineadas, una por paso, que como una tarta, porque lo que importa es comparar cuánto se pierde en cada paso y el registro de 12 campos (de 1.000 a 640) se destaca solo.

## El mantra de Shneiderman: vista general, zoom y filtro, detalle a pedido

Ben Shneiderman resumió en 1996, en un artículo titulado «The eyes have it», una regla de diseño de interfaces de visualización que se conoce como su mantra: ***overview first, zoom and filter, then details-on-demand*** (vista general primero, zoom y filtro, y después detalle a pedido). La idea es que la persona no sabe qué quiere hasta que ve el todo; entonces acota (hace zoom a una zona, filtra lo que no importa) y solo al final abre un elemento concreto. Shneiderman lista siete tareas que una interfaz de visualización debe permitir: **vista general** (*overview*), **zoom**, **filtro** (*filter*), **detalle a pedido** (*details-on-demand*), **relacionar** (*relate*), **historial** (*history*, deshacer y rehacer) y **extraer** (*extract*, guardar lo encontrado).

> **Imagínalo así.** Es como buscar una casa en un mapa. Primero miras la ciudad entera (vista general). Acercas el barrio y quitas los precios que no pagas (zoom y filtro). Y solo al tocar una casa ves la foto, el baño y el teléfono del dueño (detalle a pedido). Si te mostraran todas las fotos de todas las casas de golpe, no verías nada; si no te dejaran volver a la ciudad entera, te perderías.

En la agenda de la clínica el recorrido de la figura 2 es así. La **vista general** es el calendario de junio pintado por intensidad: las 900 citas caben en una pantalla y ya se ve que el lunes pesa más que el viernes (un lunes tiene en promedio 52,6 citas y un viernes, 32,0) y que los días del 9, 16 y 23 son los más cargados, con entre 54 y 55 citas. El **zoom y filtro** es elegir los martes por la mañana: quedan 94 citas y se ve por hora cuál es la más llena. El **detalle a pedido** es abrir una cita: día, hora, servicio, consultorio y paciente. El detalle no se muestra al principio, porque con 900 filas de detalle la vista general desaparece.

*Diagrama: **El mantra de Shneiderman sobre la agenda de junio.** ① La vista general pinta cada día según su número de citas (de 31 a 55). ② Un filtro (martes, de 08:00 a 12:00) deja 94 citas y las reparte por hora. ③ Al pedir el detalle aparece una sola cita completa. La flecha punteada es el regreso: cada paso se puede deshacer y se responde al instante.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-diagrama-2))

Dos precisiones que importan en la práctica. La primera: **el retorno es parte del mantra**. Un zoom sin forma de volver a la vista general es una trampa; por eso Shneiderman incluye el historial entre las tareas. La segunda: **la respuesta debe ser casi inmediata**. Del procesador humano del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html) viene el ciclo perceptual, de unos 100 ms; las investigaciones clásicas de tiempos de respuesta de las interfaces sitúan en torno a 0,1 s el límite por debajo del cual la acción y su resultado se sienten como una sola cosa. Esa es la base de las **consultas dinámicas** (*dynamic queries*) de Ahlberg y Shneiderman: filtros que se arrastran y cuyo resultado cambia mientras se arrastra, sin botón «Buscar». Si el filtro tarda un segundo, la persona deja de explorar y empieza a esperar.

## Vistas coordinadas y selección enlazada (*brushing and linking*)

Una sola vista casi nunca contesta todo. Con varias vistas del mismo conjunto de datos, cada una con su codificación, se compensan las debilidades: un histograma muestra la distribución, un calendario muestra el orden en el tiempo y una lista muestra el detalle. Pero tres gráficos sueltos obligan a la persona a hacer la correspondencia en la cabeza. Las **vistas coordinadas** (*coordinated multiple views*) las enlazan. El mecanismo estrella es la **selección enlazada** (*brushing and linking*): al marcar o «pintar» (*brushing*) un subconjunto en una vista, los mismos elementos se resaltan en todas las demás (*linking*). Becker y Cleveland lo propusieron en 1987 para matrices de diagramas de dispersión; hoy es la interacción de base de cualquier tablero.

La figura 3 lo muestra con la agenda. Al elegir en el histograma las citas que empiezan a las 8 y a las 9 quedan 254 de las 900 (el 28,2 %). Las barras de servicio y el calendario se actualizan solos: 112 son consultas generales, 82 controles y 60 vacunaciones, y el día con más citas a esa hora es el lunes 23, con 17. Nadie escribió una consulta: se encontró un patrón arrastrando el ratón.

*Diagrama: **Selección enlazada en la agenda.** Se eligen las barras de las 8 y las 9 en el histograma (A); las vistas B y C se filtran solas. En B, la barra oscura es la parte de cada servicio que está en la selección; en C, cada día se pinta según cuántas de sus citas están seleccionadas.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-diagrama-3))

Tres decisiones de diseño separan una buena coordinación de una confusa. Primero, **cada vista muestra el resultado de elegir con los demás filtros puestos**, y no lo que ya está elegido: así la barra que vas a tocar te dice cuántas citas dejaría. Segundo, **lo elegido se distingue con un canal que no se confunde con el resto**: en el laboratorio, el naranja contra el azul apagado. Tercero, **hay que poder quitar los filtros fácil** y ver cuáles están puestos: un tablero con tres filtros olvidados es un tablero que miente sin que nadie lo note.

> **Laboratorio interactivo: La agenda de la clínica en vistas coordinadas: selecciona en el histograma y mira cómo se filtra el calendario**
>
> Las 900 citas de junio de 2025 en cuatro vistas: horas, servicios y consultorios, calendario y detalle. Elige una o varias barras (o días del calendario) y las demás vistas se filtran al instante. Prueba el botón de ejemplo (lunes y martes a las 8 y las 9: 122 citas) y después busca tú la respuesta a una pregunta de Rebeca: ¿qué día de la semana y qué hora son el pico de las consultas generales? Cambia el calendario a «Ocupación» para ver los días en que los consultorios se acercan a llenarse (el 23 llega a 87,5 %).
>
> Cada vista muestra cuántas citas habría si eligieras esa barra con los demás filtros puestos, y las barras que elegiste se pintan en naranja. Las 900 citas son de la agenda de ejemplo de junio de 2025 (tres consultorios, de 08:00 a 17:00 con almuerzo de 12:00 a 13:00); la ocupación es los minutos de cita sobre los 1.440 minutos que ofrecen los tres consultorios en un día.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-lab-2

### Práctica (en el navegador): Arma vistas enlazadas con Vega-Lite, sin instalar nada

El editor en línea de Vega-Lite (una gramática declarativa de gráficos interactivos, de código abierto) corre en el navegador y no pide registro. Vas a pegar una especificación en JSON (*JavaScript Object Notation*, un texto con llaves y comillas que describe datos y gráficos) de dos gráficos con la selección enlazada de la figura 3: el histograma de citas por hora y las mismas citas por día de la semana. Los datos son los de la agenda de junio, agregados por día de la semana y hora (40 filas). Abre [el editor en modo Vega-Lite](https://vega.github.io/editor/#/custom/vega-lite), elige «Vega-Lite» en el modo del editor si hace falta, borra el contenido de la izquierda, pega la especificación y pulsa el botón de ejecutar.

```
{
 "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
 "description": "Citas de junio por hora y por dia",
 "data": {
  "values": [
    {"dia":"lun","hora":8,"citas":36},
    {"dia":"lun","hora":9,"citas":36},
    {"dia":"lun","hora":10,"citas":33},
    {"dia":"lun","hora":11,"citas":37},
    {"dia":"lun","hora":13,"citas":29},
    {"dia":"lun","hora":14,"citas":31},
    {"dia":"lun","hora":15,"citas":30},
    {"dia":"lun","hora":16,"citas":31},
    {"dia":"mar","hora":8,"citas":24},
    {"dia":"mar","hora":9,"citas":26},
    {"dia":"mar","hora":10,"citas":16},
    {"dia":"mar","hora":11,"citas":28},
    {"dia":"mar","hora":13,"citas":16},
    {"dia":"mar","hora":14,"citas":20},
    {"dia":"mar","hora":15,"citas":24},
    {"dia":"mar","hora":16,"citas":21},
    {"dia":"mié","hora":8,"citas":23},
    {"dia":"mié","hora":9,"citas":27},
    {"dia":"mié","hora":10,"citas":25},
    {"dia":"mié","hora":11,"citas":21},
    {"dia":"mié","hora":13,"citas":16},
    {"dia":"mié","hora":14,"citas":23},
    {"dia":"mié","hora":15,"citas":21},
    {"dia":"mié","hora":16,"citas":17},
    {"dia":"jue","hora":8,"citas":14},
    {"dia":"jue","hora":9,"citas":24},
    {"dia":"jue","hora":10,"citas":24},
    {"dia":"jue","hora":11,"citas":22},
    {"dia":"jue","hora":13,"citas":17},
    {"dia":"jue","hora":14,"citas":20},
    {"dia":"jue","hora":15,"citas":26},
    {"dia":"jue","hora":16,"citas":14},
    {"dia":"vie","hora":8,"citas":23},
    {"dia":"vie","hora":9,"citas":21},
    {"dia":"vie","hora":10,"citas":17},
    {"dia":"vie","hora":11,"citas":14},
    {"dia":"vie","hora":13,"citas":9},
    {"dia":"vie","hora":14,"citas":17},
    {"dia":"vie","hora":15,"citas":14},
    {"dia":"vie","hora":16,"citas":13}
  ]
 },
 "hconcat": [
  {
   "title": "Citas por hora de inicio (arrastra para seleccionar)",
   "width": 260,
   "height": 200,
   "params": [
    {
     "name": "brush",
     "select": {
      "type": "interval",
      "encodings": [
       "x"
      ]
     }
    }
   ],
   "mark": "bar",
   "encoding": {
    "x": {
     "field": "hora",
     "type": "quantitative",
     "bin": {
      "step": 1
     },
     "title": "hora"
    },
    "y": {
     "aggregate": "sum",
     "field": "citas",
     "title": "citas"
    }
   }
  },
  {
   "title": "Las mismas citas por día de la semana",
   "width": 260,
   "height": 200,
   "transform": [
    {
     "filter": {
      "param": "brush"
     }
    }
   ],
   "mark": "bar",
   "encoding": {
    "x": {
     "field": "dia",
     "type": "nominal",
     "sort": [
      "lun",
      "mar",
      "mié",
      "jue",
      "vie"
     ],
     "title": "día"
    },
    "y": {
     "aggregate": "sum",
     "field": "citas",
     "title": "citas"
    }
   }
  }
 ]
}
```

1. Arrastra un rectángulo sobre las barras del histograma de la izquierda y mira cómo cambia el gráfico de la derecha.
2. Selecciona solo las horas 8 y 9 y anota las citas del lunes. Después selecciona de 13 a 16 y compara.
3. Cambia `"encodings": ["x"]` por `"encodings": ["x", "y"]` y piensa qué cambia en la selección y si tiene sentido para un histograma.

**Qué observar:** con las horas 8 y 9 seleccionadas, el lunes pasa de 72 citas; el viernes, de 44. En la parte de la tarde se invierte el reparto entre los días. El gráfico de la derecha no tiene ningún botón de «filtrar»: la selección es la interacción. Si cambias a las dos codificaciones, la selección se vuelve un rectángulo, y en un histograma la altura no sirve para elegir horas.

## Foco más contexto: ojos de pez y lentes

El zoom normal tiene un costo: al acercar se pierde el resto, y hay que volver a la vista general para saber dónde se estaba. Las técnicas de **foco más contexto** (*focus plus context*) muestran el detalle de una zona y, a la vez y en la misma pantalla, el entorno comprimido. Cockburn, Karlson y Bederson las compararon en 2008 con las otras dos familias de manejo de espacio, la de **vista general más detalle** (*overview plus detail*, dos ventanas separadas) y la de **zoom** (*zooming*, una ventana que se acerca y se aleja en el tiempo): ninguna gana siempre; la de foco más contexto ayuda cuando la persona necesita ver los vecinos del elemento y le basta una forma aproximada de ellos.

La más conocida es la **vista de ojo de pez** (*fisheye view*). George Furnas la formalizó en 1986 con un **grado de interés** (*degree of interest*): cada elemento tiene un interés que crece con su importancia previa y baja con su distancia al foco, y se muestran los de interés alto. La versión geométrica de Sarkar y Brown (1992) deforma el espacio: con un grado $d$ y la posición normalizada $x$ (0 en el foco, 1 en el borde), la nueva posición es

$$
x' = \frac{(d + 1)\,x}{d\,x + 1}
$$

En el foco el espacio se multiplica por $d + 1$ y en el borde se divide entre $d + 1$. Con $d = 3$ el día del foco se ve cuatro veces más ancho y los más lejanos, cuatro veces más angostos, pero **todos siguen visibles y en el mismo orden**. La figura 4 lo aplica a los 21 días hábiles de junio con el foco en el lunes 23, el día de 55 citas.

*Diagrama: **Un ojo de pez sobre los días hábiles de junio.** Arriba, los 21 días con el mismo espacio. Abajo, la distorsión de grado 3 con el foco en el 23: sus vecinos se ensanchan (y se pueden leer sus números y sus citas) y los lejanos se comprimen en barras delgadas, sin desaparecer.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-diagrama-4))

El costo es doble. La distorsión rompe la proporción (una barra ancha no es «más» que una angosta), así que no sirve para comparar medidas; y mover el foco hace que todo se desplace, lo que desorienta si no se anima despacio. Las **lentes** (*lenses*) son la variante sin deformar todo: una zona circular que se mueve sobre la vista y muestra otra codificación dentro de ella (el detalle, un filtro distinto, el dato bruto). La lupa de un mapa digital y la pestaña de «vista previa» de una línea de tiempo son lentes.

## Muchos datos: agregación, densidad y paneles

Con 900 citas ya hay un problema que con 30 no existe: **superposición** (*overplotting*). Si cada cita es un punto con el día en horizontal y la hora en vertical, muchas caen en el mismo lugar (aquí, las 900 citas ocupan solo 481 posiciones distintas) y el ojo no distingue una cita de cinco. Las salidas están en la figura 5 y se aplican en este orden. **Agregar** (*aggregate*): en lugar de un punto por cita, un número por celda, como en la matriz de día de la semana por hora, donde se lee que el lunes a las 8 hay 36 citas y el viernes a las 13 solo 9. **Mostrar la densidad**: puntos semitransparentes, que se oscurecen donde se apilan, o celdas hexagonales (*hexbin*) pintadas por su conteo. **Muestrear**: dibujar solo una parte; funciona para ver la forma, pero esconde los casos raros.

*Diagrama: **De 900 puntos a una matriz.** A la izquierda, la dispersión de las 900 citas (día del mes por hora de inicio): se superponen y el patrón no se ve. A la derecha, las mismas citas agregadas por día de la semana y hora, con el número en cada celda: el pico del lunes por la mañana salta a la vista.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html#11-diagrama-5))

Agregar tiene un precio que el mantra ya prevé: se pierde el detalle, pero vuelve a pedido. Por eso las matrices de celdas llevan al detalle con un clic. Y hay que declarar la agregación (por día, por semana, por hora), porque cambiarla cambia lo que se ve: el promedio por día esconde que el lunes tiene 52,6 y el viernes 32,0.

Un **panel** (*dashboard*) junta varias vistas en una pantalla. Stephen Few, que lo ha estudiado como pocos, lo define como una presentación visual de la información más importante para lograr uno o varios objetivos, reunida en una sola pantalla para vigilarla de un vistazo. Dos consecuencias de esa definición. La primera: un panel no es un museo, es una herramienta de vigilancia: cada pieza responde a una pregunta que alguien hace a diario y si ninguna decisión depende de ella, sobra. La segunda: **todo cabe sin desplazarse**; el que obliga a bajar para ver la mitad de los números perdió su razón de ser. La agenda de laboratorio tiene cuatro vistas y un detalle porque el único usuario y la única pregunta («¿cuándo se junta la gente?») lo permiten.

### Práctica (en la terminal): Genera la agenda de junio y cuenta las citas por hora

El programa de abajo (unos setenta renglones de Python, sin bibliotecas externas) genera con una semilla fija la agenda de ejemplo de la clínica, la guarda en un archivo CSV (*comma-separated values*, valores separados por comas, que abre cualquier hoja de cálculo) llamado `agenda-2025-06.csv` y escribe un histograma de texto por hora. Es la misma agenda que usa el laboratorio de vistas coordinadas. Necesitas Python 3.9 o más reciente (`python --version` lo comprueba). Guarda el código con el nombre `11-agenda.py` en una carpeta vacía y ejecútalo desde esa carpeta.

```
"""Agenda de ejemplo de la Clínica Ejemplo: las citas de junio de 2025 (capítulo 11 del curso de IHC).

Uso: python 11-agenda.py            (resumen en pantalla y agenda-2025-06.csv en la carpeta actual)
     python 11-agenda.py js         (las citas en el formato compacto que usa el laboratorio 11-2)
Solo usa la biblioteca estándar. Con la misma semilla sale siempre la misma agenda.
"""
import csv
import random
import sys
from datetime import date

SEMILLA = 20261109
TOTAL = 900  # citas del mes, como en la ficha de la clínica
SERVICIOS = [("Consulta general", 30), ("Control", 15), ("Vacunación", 15)]
PESO_SERVICIO = [0.50, 0.30, 0.20]
PESO_HORA = {8: 0.14, 9: 0.16, 10: 0.15, 11: 0.12, 13: 0.10, 14: 0.12, 15: 0.13, 16: 0.08}  # sin 12 h: almuerzo
PESO_DIA = [1.20, 1.05, 1.00, 0.95, 0.80]  # lunes a viernes: el lunes es el más cargado
DIAS = [d for d in range(1, 31) if date(2025, 6, d).weekday() < 5]  # 21 días hábiles
ALMUERZO, CIERRE = (12 * 60, 13 * 60), 17 * 60

def generar():
    rng = random.Random(SEMILLA)
    peso = [PESO_DIA[date(2025, 6, d).weekday()] * rng.uniform(0.9, 1.1) for d in DIAS]
    por_dia = [int(TOTAL * w / sum(peso)) for w in peso]
    for i in sorted(range(len(DIAS)), key=lambda i: -(TOTAL * peso[i] / sum(peso) - por_dia[i]))[: TOTAL - sum(por_dia)]:
        por_dia[i] += 1  # reparte los que faltan para llegar a 900 exactos
    citas = []
    for dia, n in zip(DIAS, por_dia):
        ocupado = {1: [], 2: [], 3: []}  # consultorio -> intervalos (inicio, fin) en minutos
        pacientes = set()
        while sum(1 for c in citas if c[0] == dia) < n:
            s = rng.choices(range(3), PESO_SERVICIO)[0]
            dur = SERVICIOS[s][1]
            hora = rng.choices(list(PESO_HORA), list(PESO_HORA.values()))[0]
            ini = hora * 60 + rng.choice([0, 30] if dur == 30 else [0, 15, 30, 45])
            fin = ini + dur
            if fin > CIERRE or (ini < ALMUERZO[1] and fin > ALMUERZO[0]):
                continue
            libres = [c for c in (1, 2, 3) if all(fin <= a or ini >= b for a, b in ocupado[c])]
            p = rng.randint(1, 3200)
            if not libres or p in pacientes:
                continue  # sin consultorio libre, o el paciente ya tiene cita ese día
            c = rng.choice(libres)
            ocupado[c].append((ini, fin))
            pacientes.add(p)
            citas.append((dia, ini, s, c, p))
    return sorted(citas)

def hhmm(m):
    return f"{m // 60:02d}:{m % 60:02d}"

def main():
    citas = generar()
    if len(sys.argv) > 1 and sys.argv[1] == "js":  # día,inicio en cuartos de hora desde las 8:00,servicio,consultorio,paciente
        print(";".join(f"{d},{(i - 480) // 15},{s},{c},{p}" for d, i, s, c, p in citas))
        return
    with open("agenda-2025-06.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(["fecha", "inicio", "fin", "servicio", "consultorio", "paciente"])
        for d, i, s, c, p in citas:
            w.writerow([f"2025-06-{d:02d}", hhmm(i), hhmm(i + SERVICIOS[s][1]), SERVICIOS[s][0], c, f"P-{p:04d}"])
    print(f"{len(citas)} citas en {len(DIAS)} días hábiles ({len(citas) / len(DIAS):.1f} por día)")
    for s, (nombre, dur) in enumerate(SERVICIOS):
        print(f"  {nombre} ({dur} min): {sum(1 for c in citas if c[2] == s)}")
    por_hora = {h: sum(1 for c in citas if c[1] // 60 == h) for h in PESO_HORA}
    for h, k in por_hora.items():
        print(f"  {h:02d}:00  {k:3d} {'#' * (k // 6)}")
    minutos = sum(SERVICIOS[c[2]][1] for c in citas)
    print(f"ocupación de los consultorios: {100 * minutos / (len(DIAS) * 3 * 480):.1f} %")

if __name__ == "__main__":
    main()
```

```
# Windows (PowerShell)
python 11-agenda.py

# macOS y Linux
python3 11-agenda.py
```

1. Abre `agenda-2025-06.csv` en una hoja de cálculo, ordénalo por servicio y cuenta las filas de cada uno.
2. Cambia en el programa el peso del lunes (`1.20` en `PESO_DIA`) por `0.80` y vuelve a correrlo: mira cómo se mueve el histograma por hora.
3. Con una tabla dinámica de la hoja de cálculo, cruza `fecha` por `inicio` y compáralo con la figura 5.

**Qué observar:** salen 900 citas en 21 días hábiles (42.9 por día; Python escribe el punto decimal), con 408 consultas generales, 281 controles y 211 vacunaciones; el pico es a las 9 (134 citas) y la hora de menor demanda, la 13 (87 citas, justo después del almuerzo). Con la misma semilla sale siempre la misma agenda, en cualquier sistema operativo. La ocupación de los consultorios queda en 64,9 %: hay lugar, pero se concentra en las horas y los días pico.

## Evaluar una visualización: tareas, tiempos y errores

Una visualización no se evalúa por si gusta, sino por si deja hacer algo. Es el mismo principio de las [pruebas de usabilidad](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html), con una particularidad: las tareas son **preguntas sobre los datos con una respuesta conocida**. Para la agenda: «¿cuál es el día con más citas?» (el lunes 16 y el lunes 23, empatados con 55), «¿cuántas citas de vacunación hay el viernes en la tarde?» o «¿qué consultorio tiene más citas?» (el 2, con 304). Las medidas son las de siempre: **tasa de éxito** (la respuesta correcta), **tiempo** hasta responder y **errores**, por ejemplo en qué punto se equivocan. Y se compara contra algo: la tabla de 900 filas, la versión anterior del tablero o una variante con otro canal. Con 20 participantes por versión y un experimento entre sujetos, como el de los calendarios del [capítulo 10](https://aaramirez.github.io/interaccion-humano-computador/10-experimentos-controlados.html), se puede decidir con una diferencia de medias; con 5 personas, se observa para descubrir problemas, como en el capítulo 9.

Lam y sus colegas (2012) revisaron cientos de estudios de visualización y los agruparon en siete escenarios, que sirven de guía de qué evaluar: entender el trabajo de las personas, el análisis visual de datos, la comunicación mediante la visualización, el análisis en colaboración, el desempeño de las personas, la experiencia de uso y los algoritmos. No todo se mide con un cronómetro: una visualización de exploración se evalúa también por lo que la gente descubre (el estudio basado en ***insights***, hallazgos), y una de comunicación, por lo que recuerda el lector una semana después.

Tres errores comunes de evaluación y de diseño. **El eje que no empieza en cero** en barras exagera diferencias: Edward Tufte propone medirlo con el **factor de mentira** (*lie factor*), la razón entre el tamaño del efecto en el gráfico y el tamaño del efecto en los datos; un gráfico honesto da 1. **Codificar con color solo**: cerca del 8 % de los hombres (y del 0,5 % de las mujeres) tiene algún tipo de daltonismo (*color blindness*; ver el [capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html)); si dos series se distinguen solo por el matiz, para esa persona son iguales. **Elegir con el gusto del equipo en lugar de las tareas**: una tarta es agradable y casi nunca responde bien «¿cuánto más?».

> **En la práctica.** **Dónde vive esto hoy.** Las bibliotecas D3, Vega-Lite y Observable Plot (en la web), Plotly y Altair (en Python) y los tableros de Grafana, Tableau o Looker Studio (en las empresas) implementan estas ideas: marcas y canales como bloques, selecciones enlazadas, zoom y filtros. Las herramientas de monitoreo de redes y de salud de sistemas reservan la vista general a un mapa de calor y dejan los registros para el detalle. Si tu equipo construye un tablero, empieza por las tres preguntas de las personas que lo usarán a diario, dibuja la vista general con el canal más preciso para el dato más importante y haz que el detalle esté a un clic.

## La idea clave

Primero la vista general, luego el zoom y el filtro, y el detalle solo cuando se pide. Cada dato va en el canal más preciso que el ojo tiene para su tarea (posición, longitud, ángulo, área, color, en ese orden), las vistas se enlazan para que lo elegido en una se vea en todas, y la evaluación se hace con tareas de respuesta conocida, tiempos y errores. Una visualización buena es la que deja contestar más rápido y con menos errores una pregunta que importa.

## Pruébate

### Pruébate

- **¿Qué tipo de dato es el servicio de una cita y qué tipo es el número de citas por hora, y qué canal conviene para cada uno?**
  Respuesta: El servicio es categórico: se codifica con el matiz del color o con una fila por categoría. El número de citas es cuantitativo: va en un canal de magnitud preciso, como la longitud o la posición.
- **Ordena de más a menos precisos: área, posición en una escala común, ángulo y longitud.**
  Respuesta: Posición en una escala común, longitud, ángulo y área (según Cleveland y McGill, con la longitud y el ángulo muy cerca).
- **¿Cuáles son los tres pasos del mantra de Shneiderman y qué haría Rebeca en cada uno con la agenda?**
  Respuesta: Vista general (el calendario del mes pintado por intensidad), zoom y filtro (solo los lunes por la mañana) y detalle a pedido (abrir una cita con su paciente y su consultorio).
- **Al seleccionar las citas de las 8 y las 9, ¿cuántas quedan y qué porcentaje de las 900 son?**
  Respuesta: 254 citas, el 28,2 %.
- **Con un ojo de pez de grado 3, ¿por cuánto se multiplica el espacio en el foco y por cuánto se divide en el borde?**
  Respuesta: Se multiplica por $d + 1 = 4$ en el foco y se divide entre 4 en el borde.
- **Un grupo de 900 puntos se superpone en solo 481 posiciones. ¿Qué dos recursos puedes usar y qué se pierde con cada uno?**
  Respuesta: Agregar (una celda con su conteo) o mostrar la densidad con transparencia. Al agregar se pierde el detalle de cada cita, que debe volver a pedido; con la transparencia, la lectura exacta del conteo.
- **Para evaluar el tablero de la agenda, ¿qué tarea con respuesta conocida propondrías y qué medirías?**
  Respuesta: Por ejemplo «¿qué día tiene más citas?» (el 16 y el 23, 55 cada uno): se mide la tasa de éxito, el tiempo hasta responder y los errores, y se compara con la tabla de 900 filas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un diagrama de coordenadas paralelas y qué tipo de datos permite ver que un histograma no?
   Pista: busca «parallel coordinates plot multivariate data Inselberg».
2. ¿Qué son los *small multiples* de Tufte y cuándo reemplazan a un panel con filtros?
   Pista: busca «small multiples Tufte».
3. ¿Cómo funciona un *treemap* y qué canal usa para el tamaño de cada rectángulo?
   Pista: busca «treemap Shneiderman space-filling hierarchy».
4. ¿Qué es la gramática de gráficos de Wilkinson y cómo se refleja en Vega-Lite y ggplot2?
   Pista: busca «Grammar of Graphics Wilkinson ggplot2 Vega-Lite».
5. ¿Por qué el arcoíris (*rainbow*) es un mal mapa de color para datos cuantitativos y qué se usa en su lugar?
   Pista: busca «rainbow colormap harmful viridis».

## Para saber más

### Para saber más

- [Munzner, «Visualization Analysis and Design»](https://www.cs.ubc.ca/~tmm/vadbook/) · la página del libro, con capítulos de muestra y diapositivas, en inglés
- [Shneiderman, «The eyes have it» (1996)](https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf) · el artículo del mantra y de las siete tareas, en inglés
- [Cleveland y McGill, «Graphical Perception» (1984)](https://www.jstor.org/stable/2288400) · el artículo de los experimentos de precisión de canales, en inglés
- [Vega-Lite, selecciones](https://vega.github.io/vega-lite/docs/selection.html) · la documentación de las selecciones y del filtrado enlazado, en inglés

---

# Accesibilidad como diseño: diseño inclusivo y universal

*Don Aurelio tiene 71 años, usa una tableta con la letra grande y lentes de lectura, y no puede pedir su cita: la app muestra el texto gris de 12 píxeles (px, *pixels*, los puntos de la pantalla) con un contraste de 2,85 a 1, sus botones son de 24 px y la sesión vence a los 5 minutos y borra lo que escribió. ¿Quién tiene el problema, él o la app? Según cómo se responda, se corrige a la persona o se corrige el diseño. Este capítulo explica por qué la discapacidad es un desajuste entre una persona y lo que se le ofrece, cómo el diseño universal lo previene para todos, y cómo se investiga y se prueba con las personas a las que de verdad les importa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo médico y el modelo social de la discapacidad

Hay dos maneras de responder a «¿quién tiene el problema?». El **modelo médico** (*medical model*) ve la discapacidad como una característica de la persona, una deficiencia que se trata, se cura o se compensa: don Aurelio «tiene mala vista», así que debe usar lentes o pedir ayuda. El **modelo social** (*social model*) nació en el movimiento de personas con discapacidad del Reino Unido en los años setenta y lo nombró Michael Oliver en 1983. Dice que la discapacidad aparece cuando el entorno no prevé a la persona: la escalera «discapacita» a quien usa silla de ruedas y la rampa no. La Clasificación Internacional del Funcionamiento de la Organización Mundial de la Salud (OMS, *World Health Organization*, 2001) y la Convención de la Organización de las Naciones Unidas (ONU, *United Nations*) sobre los derechos de las personas con discapacidad (2006) adoptan una visión intermedia que ya no culpa solo a la persona: la discapacidad resulta de la interacción entre las condiciones de salud de una persona y las barreras del entorno.

> **Imagínalo así.** Piensa en una escalera y una rampa. Con la escalera, una persona en silla de ruedas «no puede subir». Cambia la escalera por una rampa y el «problema de la persona» desapareció, aunque nadie la haya curado de nada. La persona era la misma; lo que cambió fue el diseño. Kat Holmes, que fue directora de diseño inclusivo en Microsoft, lo resume en el título de su libro: la exclusión es un *desajuste* (*mismatch*) entre la persona y lo que el diseño le ofrece.

Para quien diseña interfaces, la diferencia es práctica. Con el modelo médico, el trabajo termina en «agregar un modo especial para discapacitados»; con el modelo social, el trabajo es **encontrar dónde el diseño exige algo que no todos tienen** (ver un gris claro, apuntar a 24 px, escribir sin temblar, escribir en menos de cinco minutos) y quitar esa exigencia. La figura 1 lo muestra con la escalera y con la app de citas. Y no es un tema de pocos: la Organización Mundial de la Salud estima que unas 1.300 millones de personas, una de cada seis en el mundo, viven con una discapacidad importante, sin contar a quienes la tienen de forma pasajera o por la situación.

*Diagrama: **Dos formas de ver el mismo problema.** A la izquierda, el modelo médico: el problema es de la persona y se arregla la persona. A la derecha, el modelo social: la persona es la misma y el problema está en el entorno, que se corrige. En la app de citas, el texto gris de 12 px (contraste 2,85:1) es el escalón; el texto de 16 px con 7,00:1 es la rampa.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-1))

Esto no niega que existan necesidades médicas ni apoyos individuales (unos lentes, un audífono, un lector de pantalla): significa que **el diseño no debe depender de que cada persona se adapte**. El modelo social también se critica por restar peso a la experiencia del cuerpo (el dolor, el cansancio, la enfermedad), y por eso conviven en la práctica: el apoyo individual cuando hace falta y el diseño que no lo exige.

## Permanente, temporal y situacional: un brazo, un yeso, un bebé en brazos

Si la discapacidad fuera solo de unas pocas personas, bastaría un modo especial. Pero el mismo obstáculo afecta a mucha más gente por razones distintas. El juego de herramientas de diseño inclusivo de Microsoft lo ordena en el **espectro de la persona** (*persona spectrum*): una misma limitación puede ser **permanente** (una persona con un solo brazo), **temporal** (alguien con el brazo enyesado) o **situacional** (una madre o un padre con un bebé en brazos). Para la vista: ceguera, catarata, conductor distraído. Para el oído: sordera, infección de oído, una persona en un bar ruidoso. Para el habla: sin habla, laringitis, acento fuerte. La figura 2 pone las tres columnas.

*Diagrama: **El espectro de la persona.** Cuatro capacidades (tacto, vista, oído, habla) y tres duraciones. Una misma solución de diseño sirve a toda la fila: quien diseña para una mano también ayuda a quien tiene un yeso y a Paola en el bus.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-2))

Paola, la protopersona del curso que pide citas para su hijo desde el teléfono en el bus, con una mano, es el ejemplo: su limitación es situacional y desaparece al bajar del bus, pero la interfaz que la excluye es la misma que excluye a quien tiene un solo brazo de forma permanente. La consecuencia de diseño es económica: **diseñar para el caso permanente cubre los otros dos**, y los casos temporales y situacionales son mucho más frecuentes que los permanentes. Una persona se encuentra en algún punto del espectro varias veces en la vida, a veces en el mismo día.

Esto responde la objeción de que la accesibilidad «es un costo para pocos»: la mayoría de la gente la usa sin saber que lo es. Los subtítulos se pensaron para personas sordas y los usa quien mira un video en el metro sin audio. La rampa del borde de la acera, para sillas de ruedas, la usan carritos, maletas y bicicletas: se le llama a veces el efecto de la rampa (*curb-cut effect*).

## Los siete principios del diseño universal

El **diseño universal** (*universal design*) es el diseño de productos y entornos para que los use la mayor cantidad posible de personas, sin necesidad de adaptarlos. Lo formuló un grupo de arquitectos, diseñadores de producto, ingenieros e investigadores del Centro de Diseño Universal de la Universidad Estatal de Carolina del Norte, liderado por el arquitecto Ronald Mace, y publicó sus siete principios en 1997. No son específicos del software: se escribieron para edificios y objetos, pero se aplican a una pantalla. La figura 3 los traduce a la app de citas.

*Diagrama: **Los siete principios del diseño universal y un ejemplo de la app para cada uno.** Los principios son los del Centro de Diseño Universal (1997); los ejemplos son del rediseño B de la clínica.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-3))

Una advertencia sobre las palabras. **Accesibilidad** (*accessibility*) suele significar que una persona con una discapacidad *concreta* pueda usar el producto (un lector de pantalla puede leer el botón). **Diseño inclusivo** (*inclusive design*) es el proceso de diseñar *con* la diversidad de las personas, empezando por los extremos. **Diseño universal** es el resultado ideal: un único diseño que no necesita adaptarse. Se parecen y se mezclan, pero distinguirlos ayuda a no creer que cumplir una lista de verificación (accesibilidad) equivale a haber diseñado para todos. También hay un límite honesto: ningún diseño sirve a absolutamente todos, y a veces dos necesidades chocan (un botón grande ocupa espacio que otro usuario quería para ver más información). El diseño universal es una dirección, no una meta que se alcanza.

## Envejecer: vista, oído, motricidad y memoria en el adulto mayor

Don Aurelio, de 71 años, jubilado, con controles de presión cada mes, es una de las protopersonas del curso y representa algo que le pasa a casi todo el mundo: el cuerpo cambia con la edad, de forma gradual y distinta en cada persona. Cambia la **vista**: desde los 40 o 45 años enfocar de cerca se vuelve más difícil (presbicia, *presbyopia*), el cristalino se amarillea y deja pasar menos luz, y distinguir un gris claro sobre blanco o un texto pequeño se vuelve más difícil, por lo que el contraste importa más. Cambia el **oído**: la pérdida suele empezar por los sonidos agudos (presbiacusia, *presbycusis*), y las voces de fondo y los avisos agudos del teléfono se pierden. Cambia la **motricidad**: aparecen temblor, rigidez y más lentitud, y apuntar a un blanco chico y pegado a otro (la ley de Fitts del [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)) cuesta más. Y cambia la **memoria**: la de trabajo (la que sostiene lo que se está haciendo, ver el [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html)) rinde menos, y lo que cuesta no es el vocabulario sino sostener varios pasos a la vez.

| Qué cambia con la edad | Dónde lo choca la app actual (A) | Qué hace el rediseño (B) |
|---|---|---|
| Vista: menos luz, menos contraste | Texto gris claro de 12 px (problema 6): 2,85:1 | Texto de 16 px o más con 7,00:1; se respeta el tamaño de letra del sistema |
| Motricidad: temblor, lentitud | Botones de 24 px y pegados (problema 5) | Blancos de 96 px con espacio entre ellos |
| Memoria de trabajo y tiempo | La sesión vence a los 5 minutos y borra lo escrito (problema 10) | La sesión no borra el trabajo y avisa antes de vencer |
| Comprensión de la fecha | La fecha a mano en dd/mm/aaaa (problema 2) | Una tira de siete días con el día escrito en letras («martes») |
| Vocabulario técnico | «slot», «servicio CG-30» (problema 9) | «Consulta general», «martes a las 10:00» |

La tabla muestra algo que conviene recordar: ninguno de esos problemas es «de adultos mayores». Es de personas con luz mala, de quien viaja, de quien tiene prisa. Y las pautas **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) del consorcio de la web (W3C, *World Wide Web Consortium*) lo expresan en criterios concretos que se pueden verificar: el criterio 1.4.3 pide una razón de contraste (*contrast ratio*) de al menos 4,5 a 1 para texto normal y de 3 a 1 para texto grande; el 2.5.8 de WCAG 2.2 pide blancos de al menos 24 por 24 píxeles, y el nivel AAA (2.5.5) sube a 44 por 44; y el 2.2.1 pide que quien usa un límite de tiempo pueda desactivarlo, ajustarlo o ampliarlo (al menos diez veces el valor por omisión, es decir, 50 minutos en lugar de 5). La figura 4 compara A y B con esos umbrales.

*Diagrama: **La app actual frente a los umbrales de WCAG 2.2.** A la izquierda, el contraste: gris 2,85:1 frente al texto del rediseño 7,00:1, contra los umbrales de 3:1, 4,5:1 y 7:1. A la derecha, el botón «Cancelar cita» a escala: 24 px, 44 px (el nivel cómodo, AAA) y 96 px.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-4))

> **Laboratorio interactivo: Simulador de condiciones: visión borrosa, temblor y una sola mano sobre la app de citas; mide tu tiempo y tus errores**
>
> Elige la versión de la app (A, la actual, o B, el rediseño) y una o varias condiciones: visión borrosa, temblor en la mano (desvía tus toques) y una sola mano (con el pulgar derecho: los toques fuera de su alcance suman 1,5 s por cambiar el agarre). Pulsa «Iniciar tarea» y cancela la cita del jueves (la tarea T2). Repite con las dos versiones y mira el gráfico: el tiempo medio de cada combinación. «Usar datos de ejemplo» carga personas simuladas.
>
> La tarea es la T2: «cancelar la cita del jueves». El cronómetro corre desde «Iniciar tarea» hasta que termina. Los toques que no caen en un botón (por el temblor o por errar) cuentan como fallos; con una mano, cada toque en la zona rosada (fuera del alcance del pulgar) suma 1,5 s por cambiar el agarre. En la versión A, «Cancelar» está en el menú ⋮ de cada cita, con botones de 24 px y texto gris de 12 px; en la B, el botón está a la vista.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-lab-1

Este laboratorio es un ejercicio para el equipo de diseño, no un sustituto de las personas. Los estudios sobre simulaciones de discapacidad han encontrado que, en vez de comprensión, pueden producir lástima o la idea de que la discapacidad es «lo difícil» de hacer algo, porque quien simula no tiene la práctica, las técnicas ni las herramientas de quien convive con la condición. Sirve para **notar las exigencias del diseño** (qué botón falla con el temblor, qué pasa si el pulgar no llega), y a la hora de decidir se prueba con las personas, como se verá más adelante en este capítulo.

### Práctica (en el navegador): Emula deficiencias de visión y mide un contraste con las herramientas del navegador

Las herramientas de desarrollo de Chrome (o de Edge) pueden emular deficiencias de visión sobre cualquier página y mostrar el contraste de un texto, sin instalar nada. Abre una página pública del sitio, por ejemplo [el capítulo 2 de este curso](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html), o cualquier página pública. Abre las herramientas con F12 (o Cmd+Opción+I en macOS), después el menú de los tres puntos, «Más herramientas» y «Representación» (*Rendering*).

1. En «Representación», baja hasta «Emular deficiencias de la visión» y elige «Visión borrosa», «Deuteranopía» (el daltonismo rojo-verde más común) y «Acromatopsia» (sin color) una por una; en cada una mira si sigues distinguiendo lo importante de la página.
2. En la pestaña «Elementos», elige un texto gris, haz clic en el cuadrito de su color dentro del panel de estilos y mira la razón de contraste que muestra el selector de color, con la marca de AA y AAA ([la guía de Chrome sobre contraste](https://developer.chrome.com/docs/devtools/accessibility/contrast) lo explica con capturas).
3. Con las herramientas abiertas, aumenta el zoom de la página al 200 % (Ctrl y la tecla +) y comprueba si se rompe algo. En Firefox, el panel «Accesibilidad» tiene un menú «Simular» con las mismas deficiencias de visión.

**Qué observar:** con la deuteranopía y la acromatopsia, lo que se distingue solo por el matiz (por ejemplo, un enlace rojo en un texto negro) se vuelve igual que el resto; lo que además se distingue por otra cosa (subrayado, forma, texto) sigue visible. La visión borrosa deja ver qué elementos se leen aún por su tamaño y su peso. Un texto con menos de 4,5:1 aparece marcado como que no cumple AA. Es el efecto que el [capítulo 2](https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html) explicó con los conos: dos colores que antes se separaban, ahora no.

### Práctica (en la terminal): Calcula la razón de contraste de WCAG de dos colores con Python

La razón de contraste de WCAG es una fórmula corta: la luminancia relativa (*relative luminance*) de cada color (la misma que se usa en el [capítulo 5 de Computación gráfica](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html)) y $(L_1 + 0{,}05)/(L_2 + 0{,}05)$ con el color más claro arriba. El programa de abajo (sin bibliotecas externas) lo calcula para un color de texto y uno de fondo. Guárdalo como `contraste.py` y ejecútalo con los colores del texto de la app actual y de la nueva.

```
import sys

def luminancia(hex6):
    canales = [int(hex6.lstrip("#")[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    lineal = [c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4 for c in canales]
    return 0.2126 * lineal[0] + 0.7152 * lineal[1] + 0.0722 * lineal[2]

def contraste(a, b):
    la, lb = sorted([luminancia(a), luminancia(b)], reverse=True)
    return (la + 0.05) / (lb + 0.05)

texto, fondo = sys.argv[1], sys.argv[2]
r = contraste(texto, fondo)
print(f"contraste {r:.2f}:1")
print("AA texto normal (4,5:1):", "cumple" if r >= 4.5 else "no cumple")
print("AA texto grande y componentes (3:1):", "cumple" if r >= 3 else "no cumple")
print("AAA texto normal (7:1):", "cumple" if r >= 7 else "no cumple")
```

```
# Windows (PowerShell)
python contraste.py "#999999" "#ffffff"
python contraste.py "#595959" "#ffffff"
python contraste.py "#222222" "#ffffff"
python contraste.py "#767676" "#ffffff"

# macOS y Linux
python3 contraste.py "#999999" "#ffffff"
python3 contraste.py "#595959" "#ffffff"
python3 contraste.py "#222222" "#ffffff"
python3 contraste.py "#767676" "#ffffff"
```

1. Anota los cuatro contrastes y qué niveles cumple cada uno.
2. Busca el gris más claro que aún cumple 4,5:1 sobre blanco probando valores entre `#767676` y `#999999`.
3. Prueba el texto gris sobre un fondo gris claro (`#f2f2f2`), como el de la tarjeta de la app actual, y mira cuánto empeora.

**Qué observar:** `#999999` sobre blanco da 2,85:1 y no cumple ningún nivel; `#595959`, el gris del texto del rediseño, da 7,00:1 y cumple AAA por poco; `#222222` da 15,91:1; `#767676` da 4,54:1, justo por encima del 4,5 de AA y es el gris más claro que lo cumple sobre blanco. El mismo gris sobre `#f2f2f2` baja a 2,54:1. Los números salen iguales en cualquier sistema operativo: son aritmética de punto flotante.

## Carga cognitiva y lenguaje claro como accesibilidad

No todas las barreras son sensoriales ni motoras. Una pantalla con muchas decisiones, términos que no se entienden o instrucciones largas excluye a personas con dificultades de atención, de memoria o de lectura, con una discapacidad cognitiva, con estrés, con el español como segunda lengua, o simplemente con prisa. En el [capítulo 3](https://aaramirez.github.io/interaccion-humano-computador/03-cognicion-y-modelos-predictivos.html) viste la **carga cognitiva** (*cognitive load*): lo que el diseño añade sin necesidad (jerga, pasos de más, información repetida) es carga extrínseca, y se puede quitar. El **lenguaje claro** (*plain language*) es la parte de eso que está en las palabras: escribir para que la persona encuentre lo que necesita, lo entienda a la primera y pueda usarlo. La norma 24495-1 (2023) de la Organización Internacional de Normalización (ISO, *International Organization for Standardization*) lo establece como cuatro principios: contenido relevante, fácil de encontrar, fácil de entender y fácil de usar. Las pautas de accesibilidad cognitiva de la W3C van en el mismo sentido, y WCAG incluye un criterio de nivel AAA (3.1.5) para que el texto tenga un nivel de lectura de educación secundaria inferior.

Las reglas prácticas de lenguaje claro caben en una lista corta: frases cortas (de unas 20 palabras o menos), una idea por frase, palabras comunes en lugar de técnicas («examen de sangre» y no «toma de muestra hemática»), verbos activos y directos («traiga la orden», no «deberá presentarse la orden»), el dato más importante primero, y las cifras con su unidad. Aquí, «slot» pasa a «horario», «servicio CG-30» pasa a «consulta general», y el «Error 409» (problema 7) pasa a «Ese horario ya se ocupó. Elige otro».

Se puede medir una parte con una fórmula. El **índice de legibilidad de Fernández Huerta** (*Fernández Huerta readability index*, 1959) adapta al español la fórmula de Flesch:

$$
L = 206{,}84 - 0{,}60\,P - 1{,}02\,F
$$

donde $P$ es el número de sílabas por cada 100 palabras y $F$ el promedio de palabras por frase. Más alto es más fácil: la escala nominal va de 0 a 100, con tramos de «muy difícil» (hasta 30), «difícil», «algo difícil», «normal» (60 a 70), «algo fácil», «fácil» y «muy fácil» (más de 90); los tramos varían un poco de una fuente a otra, y conviene verlos como una orientación. El índice puede salir negativo con frases larguísimas y pasar de 100 con textos muy simples. Cada palabra más por frase resta 1,02 puntos, así que **el índice castiga las frases largas y las palabras largas, pero no ve la jerga**: «slot» es corta y el índice no sabe que el lector no la conoce. Algunas versiones impresas definen $F$ como frases por cada 100 palabras: es una errata conocida, porque entonces partir una frase bajaría el índice.

> **Imagínalo así.** Un índice de legibilidad es como un detector de humo: avisa cuando hay un problema, pero no demuestra que no haya fuego. Un texto puede dar «fácil» y estar lleno de jerga en frases cortas («Slot ocupado. Error 409.»), que el índice no ve, y uno puede dar «difícil» por las palabras técnicas que el lector sí conoce. La prueba definitiva es la misma de siempre: dárselo a las personas y ver si lo entienden.

La figura 5 muestra las instrucciones de preparación de un examen de sangre antes y después de reescribirlas: de una frase de 81 palabras a cinco frases de unas 10. El índice sube de −9,9 («muy difícil», fuera de la escala) a 84,2 («fácil»): unos 94 puntos, de los cuales 72,6 vienen de partir la frase y 21,4 de usar palabras más cortas.

*Diagrama: **El mismo texto, antes y después, en la escala de Fernández Huerta.** El original (una sola frase de 81 palabras) da −9,9, fuera de la escala; la versión en lenguaje claro (cinco frases, 49 palabras en total) da 84,2. Una frase de 81 palabras pesa 82,6 puntos: el índice castiga las frases largas; no ve la jerga.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-5))

> **Laboratorio interactivo: Reescribe las instrucciones de preparación para un examen en lenguaje claro y mira cómo cambia el índice de legibilidad**
>
> El texto del examen de sangre, con su índice de Fernández Huerta (−9,9, «muy difícil»). Edítalo: parte las frases, cambia «exceptuando» por «solo» y «extracción de la muestra» por «toma de sangre». Mira cuánto sube y qué palabras de cuatro o más sílabas quedan. Cárgalo en la versión en lenguaje claro (84,2) y prueba juntar de nuevo las frases para ver cuánto castiga la frase larga. Después escribe tu propio texto, por ejemplo cómo confirmar una cita.
>
> Índice de Fernández Huerta: 206,84 − 0,60·P − 1,02·F, con P las sílabas por cada 100 palabras y F las palabras por frase. Las sílabas se cuentan con reglas del español (diptongos, hiatos y tildes) y pueden fallar con palabras raras. Las cifras escritas con números no cuentan como palabras: escribe «doce», no «12». El índice castiga las frases largas y las palabras largas, pero no ve la jerga. Puede salir negativo (la barra lo marca en 0) o pasar de 100.
>
> Se usa en la página: https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-lab-2

## Investigar y probar con personas con discapacidad

Las listas de verificación (WCAG) y las herramientas automáticas encuentran una parte de los problemas, y solo una parte: una herramienta automática puede comprobar que una imagen tenga **texto alternativo** (*alt text*, la descripción que lee el lector de pantalla), pero no que ese texto describa algo útil. Lo que falta se encuentra probando con personas. El lema del movimiento de personas con discapacidad, **«nada sobre nosotros sin nosotros»** (*nothing about us without us*), es también una regla de investigación: se diseña **con** personas con discapacidad, desde el comienzo, y no solo se les pide al final que validen. Jacob Wobbrock y sus colegas lo llaman **diseño basado en capacidades** (*ability-based design*): en lugar de preguntar qué le falta a la persona, preguntar qué puede hacer y diseñar el sistema para que se ajuste a eso.

Las pruebas de usabilidad del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html) se hacen igual, con ajustes que importan:

- **Reclutar con ayuda.** Las asociaciones de personas con discapacidad, y la propia clínica entre sus pacientes que quieran participar, conocen a las personas y facilitan el contacto. Se paga el tiempo, como a cualquier participante.
- **Dejar que traigan su equipo.** Una persona que usa un **lector de pantalla** (*screen reader*, programa que lee en voz alta lo que hay en la pantalla) tiene el suyo, con su configuración, su velocidad de voz y sus atajos de años; una prueba en un equipo ajeno mide su torpeza con una herramienta desconocida y no la calidad de la app. Los lectores de pantalla más usados son NVDA (*NonVisual Desktop Access*, gratuito) y JAWS (*Job Access With Speech*) en Windows, VoiceOver en macOS y iOS, TalkBack en Android, y Orca en Linux.
- **Adaptar la sesión.** El consentimiento en el formato que la persona pueda leer, tiempos más largos, descansos, y un lugar accesible o una sesión remota.
- **No tratar la barrera como error de la persona.** Si la persona se pierde, la pregunta es qué en el diseño la perdió. Se registra en dónde, con qué tecnología y cuánto tiempo.
- **Recoger lo necesario.** Una prueba de una app de citas médicas no necesita diagnósticos. La [privacidad de los datos de salud](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) y el [diseño de la privacidad](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html) se tratan en Protección de datos: aquí basta con no preguntar lo que no se necesita.

*Diagrama: **Una sesión de prueba inclusiva en cinco pasos.** Se recluta con ayuda y se paga; se prepara con la persona; en la sesión usa su propio equipo y hace la tarea T2 sin ayuda; se analiza qué es barrera del diseño y qué no; se devuelve un informe, se arregla y se vuelve a probar. Los participantes van sin nombre.* ([ver el diagrama](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html#12-diagrama-6))

Con pocas personas se encuentra mucho (la curva del [capítulo 9](https://aaramirez.github.io/interaccion-humano-computador/09-pruebas-de-usabilidad.html) vale igual), pero con variedad: dos personas con lectores de pantalla distintos y una con baja visión que usa ampliación encuentran más que cinco con el mismo equipo. Las pruebas con personas son moderadas casi siempre, porque la observación enseña más que el cuestionario, y el cuestionario de usabilidad del capítulo 9 se puede aplicar si se ofrece en un formato accesible.

### Práctica (en el navegador): Escucha un lector de pantalla durante un minuto sobre una página pública

El objetivo no es aprender a usarlo, sino **oír** cómo suena una página: es la única forma de notar que una imagen sin texto alternativo se anuncia como «gráfico» y nada más. Cada sistema trae uno: Narrador en Windows (se activa con Windows, Ctrl y Enter), VoiceOver en macOS (Cmd y F5) y Orca en Linux (Super, Alt y S, en la mayoría de los entornos). Se apaga con la misma combinación. Pon el volumen bajo y ten a mano cómo apagarlo antes de empezar.

1. Activa el lector y abre una página pública con figuras: [el capítulo de color de Computación gráfica](https://aaramirez.github.io/computacion-grafica/05-color-y-luz.html).
2. Navega solo con el teclado durante un minuto: Tab pasa entre enlaces y botones y las flechas leen el texto. Mira la pantalla solo para volver al principio. Escucha cómo anuncia los títulos, los enlaces y las figuras.
3. Apaga el lector. Si tienes a mano una app o una página con un formulario, repite y fíjate en qué campos se anuncian con su etiqueta y cuáles solo como «cuadro de edición».

**Qué observar:** el lector anuncia el tipo y el nombre de cada elemento («enlace», «botón», «título de nivel 2»). Lo que no tiene nombre se oye como «sin nombre» o se salta; las figuras con `aria-label` se leen completas. Un botón que solo tiene un icono sin texto alternativo es, para quien depende de la voz, un botón sin nombre. No se graba a nadie ni se guardan datos.

## WCAG, ARIA y el foco implementados están en Páginas web y Frontend

Este capítulo explica el porqué y el proceso; **cómo se implementa** está en otros cursos y no se repite aquí. Las pautas WCAG, los atributos de ARIA (*Accessible Rich Internet Applications*, que dan nombre y rol a lo que el HTML no expresa), el orden de tabulación y el foco visible, el marcado accesible y las etiquetas de los formularios están en [Frontend, accesibilidad](https://aaramirez.github.io/frontend/09-accesibilidad.html) y [Frontend, formularios](https://aaramirez.github.io/frontend/06-formularios.html), y en los capítulos «Accesibilidad del marcado» y «Formularios» de [Páginas web](https://aaramirez.github.io/paginas-web/temario.html) (todavía en preparación). La accesibilidad como tema social y como derecho, y los patrones oscuros que excluyen de forma deliberada, están en [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/temario.html). Los criterios WCAG que aparecen arriba (1.4.3, 2.5.8, 2.2.1, 3.1.5) son los que más se encuentran en una auditoría de una app de citas, y los verificadores automáticos (Lighthouse, axe) los cubren solo en parte: nunca sustituyen a una persona con un lector de pantalla.

> **En la práctica.** **Dónde vive esto hoy.** Los sistemas operativos traen lectores de pantalla, ampliación, contraste alto, subtítulos y control por voz, y las plataformas móviles exigen o piden que las apps declaren nombres y roles accesibles. Muchos países obligan por ley a que los sitios públicos cumplan WCAG, y las guías de diseño de Apple y de Google dan tamaños mínimos de blanco táctil (44 y 48 unidades). Lighthouse (en Chrome) y axe (extensión del navegador) dan una primera revisión automática. Un equipo que empieza puede hacer tres cosas esta semana: medir el contraste de sus textos, comprobar que todo se alcanza y se activa con el teclado, y sentar a una persona usuaria de lector de pantalla a hacer la tarea más importante.

## La idea clave

Diseñar para los extremos mejora la experiencia de todos: la rampa también la usa quien lleva una maleta. La discapacidad es un desajuste entre una persona y lo que se le ofrece, y se corrige en el diseño, no en la persona. Lo que cuesta a una persona de forma permanente, cuesta a otra de forma temporal y a una tercera en una situación (Paola, con una mano y un bebé, en el bus). Los siete principios del diseño universal, el contraste, los blancos grandes, el lenguaje claro y las pruebas con personas lo concretan.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre el modelo médico y el modelo social, con el ejemplo de la app?**
  Respuesta: En el médico el problema es de la persona (don Aurelio «tiene mala vista»); en el social está en el diseño (texto gris de 12 px con 2,85:1), que se cambia, y la persona es la misma.
- **Una madre con el bebé en brazos, una persona con el brazo enyesado y una persona con un solo brazo: ¿qué tienen en común y qué decisión de diseño las cubre?**
  Respuesta: La misma limitación de tacto, situacional, temporal y permanente. Diseñar para usarse con una mano cubre las tres.
- **Nombra tres de los siete principios del diseño universal y da un ejemplo de la app.**
  Respuesta: Por ejemplo: tolerancia al error («Deshacer» al cancelar), información perceptible (día en letras y confirmación visible) y tamaño y espacio para el acceso y el uso (blancos de 96 px separados).
- **El texto de A tiene 2,85:1. ¿Qué niveles de WCAG cumple y cuál es el contraste mínimo de AA para texto normal?**
  Respuesta: Ninguno: el mínimo de AA es 4,5:1 (3:1 para texto grande). El del rediseño, con 7,00:1, cumple también AAA (7:1) por poco.
- **Si el límite de tiempo de la sesión es de 5 minutos, ¿hasta cuánto debe poder ampliarse según el criterio 2.2.1?**
  Respuesta: Al menos diez veces el valor por omisión: 50 minutos.
- **Un texto da −9,9 y su versión reescrita 84,2 en el índice de Fernández Huerta: ¿qué explica casi todo el salto y qué no ve el índice?**
  Respuesta: Partir la frase de 81 palabras (72,6 de unos 94 puntos). El índice no ve la jerga.
- **¿Qué es el efecto de la rampa (*curb-cut effect*)?**
  Respuesta: Que lo hecho para un grupo (la rebaja de la acera para sillas de ruedas) lo usan muchos más: carritos, maletas, bicicletas.
- **¿Por qué un gris legible a los 20 años puede no serlo a los 70?**
  Respuesta: El cristalino amarillea y deja pasar menos luz, así que baja la sensibilidad al contraste.
- **¿Por qué una prueba con una persona usuaria de lector de pantalla debe hacerse con su propio equipo?**
  Respuesta: Porque una configuración ajena mide su torpeza con una herramienta desconocida y no la calidad de la app: quien lo usa a diario tiene su voz, sus atajos y sus hábitos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mide la sensibilidad al contraste de una persona (prueba Pelli-Robson) y qué se considera normal a los 70 años?
   Pista: busca «Pelli-Robson contrast sensitivity chart».
2. ¿Qué exige la Ley Europea de Accesibilidad (*European Accessibility Act*) a los servicios digitales y a qué tipo de empresas alcanza?
   Pista: busca «European Accessibility Act services requirements».
3. ¿Qué son los niveles A, AA y AAA de WCAG y qué nivel suelen exigir las leyes?
   Pista: busca «WCAG conformance levels A AA AAA».
4. ¿Qué es la lectura fácil y en qué se diferencia del lenguaje claro?
   Pista: busca «lectura fácil easy read Inclusion Europe».
5. ¿Qué es la comunicación aumentativa y alternativa y cómo la usa una persona con habla limitada?
   Pista: busca «comunicación aumentativa y alternativa».

## Para saber más

### Para saber más

- [Centro de Diseño Universal, Universidad Estatal de Carolina del Norte](https://design.ncsu.edu/research/center-for-universal-design/) · el origen de los siete principios, en inglés
- [W3C, «WCAG 2.2»](https://www.w3.org/TR/WCAG22/) · las pautas de accesibilidad del contenido web, con los criterios de contraste, tamaño del blanco y tiempo
- [W3C, «Involving users in evaluating web accessibility»](https://www.w3.org/WAI/test-evaluate/involving-users/) · cómo planear una prueba con personas con discapacidad, en inglés
- [LINGUIST List, «Error in the Fernandez Huerta readability formula»](https://listserv.linguistlist.org/pipermail/linguist/2011-June/053303.html) · la errata de la fórmula (F como frases por cada 100 palabras), en inglés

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
