---
titulo: "Tabla de contenido"
curso: "Interacción humano-computador"
url: https://aaramirez.github.io/interaccion-humano-computador/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
