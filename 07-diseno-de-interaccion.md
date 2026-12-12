---
titulo: "Diseño de interacción"
curso: "Interacción humano-computador"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
