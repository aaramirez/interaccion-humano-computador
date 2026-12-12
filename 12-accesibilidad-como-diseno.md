---
titulo: "Accesibilidad como diseño: diseño inclusivo y universal"
curso: "Interacción humano-computador"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
