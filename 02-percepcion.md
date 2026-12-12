---
titulo: "Percepción: lo que el ojo ve y lo que el cerebro completa"
curso: "Interacción humano-computador"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/02-percepcion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
