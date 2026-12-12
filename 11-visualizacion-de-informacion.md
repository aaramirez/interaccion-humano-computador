---
titulo: "Visualización de información interactiva"
curso: "Interacción humano-computador"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/11-visualizacion-de-informacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
