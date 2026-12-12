---
title: "01 · El problema mente–cuerpo y el dualismo"
layout: default
nav_order: 1
permalink: /mente-cuerpo/dualismo/
parent: "01 · Mente y cuerpo"
---
# 01 · El problema mente–cuerpo y el dualismo

**Duración sugerida:** 3 a 4 horas, repartidas en dos o tres sesiones. La mitad del tiempo es lectura de fuentes.

**Requisitos previos:** ninguno. Para el código basta saber leer funciones y diccionarios de Python.

**Herramientas:** papel y lápiz para anotar las lecturas; Python recomendado.

## Cómo leer esta clase

Esta clase alterna explicación y lectura de fuentes. Las lecturas son fragmentos de textos clásicos: las *Meditaciones* de Descartes (1641), su correspondencia con Isabel de Bohemia (1643), la *Monadología* de Leibniz (1714) y un ensayo de Thomas Huxley (1874). Todos son de dominio público. Las traducciones al español son propias, hechas desde el francés original en el caso de Isabel, Descartes y Leibniz, y desde la traducción inglesa de John Veitch (1901) en el caso de las *Meditaciones*. Al final de la clase están los enlaces a los textos completos.

Cada lectura va precedida de una nota de contexto y seguida de **preguntas guía** y de un **comentario**. Lo más útil es leer el fragmento, intentar responder las preguntas por escrito, y solo después leer el comentario. Los corchetes dentro de una cita marcan aclaraciones mías; los puntos suspensivos entre corchetes, texto omitido.

## Qué aprenderás

- Formular el problema mente–cuerpo y distinguir lo mental de lo físico por sus rasgos típicos.
- Leer de primera mano los pasajes de Descartes donde nace el dualismo moderno: el cogito, la cera, la distinción real y la imagen del piloto en su nave.
- Reconstruir paso a paso tres argumentos clásicos a favor del dualismo de sustancias y localizar en cada uno la premisa discutible.
- Detectar la falacia del enmascarado con la ley de Leibniz y comprobarla con un programa.
- Seguir la objeción de Isabel de Bohemia y la respuesta de Descartes, y entender por qué el problema de la interacción sigue abierto.
- Explicar el principio de clausura causal de lo físico y el argumento de exclusión.
- Distinguir el dualismo de sustancias, el ocasionalismo, el paralelismo, el epifenomenismo y el dualismo de propiedades.
- Ver por qué estas discusiones del siglo XVII deciden si una máquina podría tener mente.

## 1. Intuición: dos descripciones de lo mismo, o de dos cosas

Piensa en un pinchazo en el dedo. Desde dentro, hay un dolor agudo, localizado, desagradable, que solo tú sientes de esa manera. Desde fuera, un neurólogo podría describir receptores que se activan, señales que viajan por los nervios hasta la médula y el tálamo, y regiones de la corteza que cambian su actividad. La primera descripción habla de cómo se siente; la segunda, de lo que pasa. El **problema mente–cuerpo** pregunta qué relación hay entre ambas: si el dolor es esa actividad, si la acompaña, si la causa o si es otra cosa.

Conviene notar que las dos descripciones no compiten como compiten dos hipótesis sobre el mismo hecho. El neurólogo puede describir con todo detalle lo que pasa en tu sistema nervioso sin usar nunca la palabra "doloroso", y tú puedes describir tu dolor con toda precisión sin saber que tienes un tálamo. Cada descripción parece completa en su propio terreno. Por eso la pregunta no se resuelve juntando más datos de un lado: lo que falta es entender cómo se conectan los dos lenguajes.

La pregunta tampoco es solo académica. Si la mente es actividad del cerebro, en principio se puede estudiar con los métodos de la neurociencia y quizá reproducir en otro soporte, como una computadora. Si no lo es, habrá algo de nosotros que ninguna simulación capture. Y la respuesta que demos afecta cuestiones muy prácticas: qué le debemos a un paciente en estado vegetativo, si un animal siente dolor, si un sistema de inteligencia artificial podría llegar a merecer consideración moral.

## 2. Qué hace mental a un estado

No hay una definición aceptada por todos, pero los estados mentales suelen reunir algunos de estos rasgos.

- **Intencionalidad.** Muchos estados mentales son acerca de algo. Una creencia es sobre la lluvia; un deseo, sobre un café; un miedo, sobre el examen de mañana. El filósofo Franz Brentano propuso en 1874 que esta "direccionalidad" era la marca de lo mental: las piedras no son acerca de nada, los pensamientos sí. Lo curioso es que un pensamiento puede ser acerca de algo que no existe, como un unicornio, cosa que ninguna relación física ordinaria permite: no puedes patear un unicornio.
- **Carácter cualitativo.** Algunos estados tienen una manera de sentirse, como el rojo de un atardecer, el sabor de la canela o la punzada de una muela. A esos aspectos se les llama **qualia**. Una creencia, en cambio, no parece tener un sabor particular: creer que París es la capital de Francia no se siente de ninguna manera especial.
- **Acceso privilegiado.** Cada quien parece saber de sus propios estados de un modo que no tiene sobre los ajenos. Sabes que te duele la cabeza sin observar tu conducta; para saber que a otro le duele, necesitas verlo o que te lo diga. Descartes llevó esta idea al extremo: lo que pienso es lo único de lo que no puedo dudar.
- **Unidad.** Ves, oyes y piensas a la vez, y todo eso le pasa a un mismo sujeto. No hay un "tú" para el color de la pantalla y otro para el sonido del ventilador.

Los estados físicos, en cambio, se describen por su posición, su masa, su carga o su actividad eléctrica: rasgos públicos que cualquiera con el instrumento adecuado puede medir, y que no son "acerca de" nada. El problema mente–cuerpo es, en buena parte, el problema de encajar estas dos listas. Ningún rasgo de la segunda parece, a primera vista, capaz de producir los de la primera.

## 3. Un poco de historia: del alma como forma al alma como cosa

Antes de Descartes, la tradición dominante en Europa seguía a Aristóteles. Para Aristóteles el alma no es una cosa que habita el cuerpo, sino la **forma** del cuerpo vivo: aquello que hace que una masa de carne sea un animal que se nutre, percibe y se mueve. El alma de un hacha, decía, sería su capacidad de cortar. En ese marco no hay un "problema de la interacción", porque la forma no empuja a la materia: la organiza.

El siglo XVII cambió el cuadro. La nueva física de Galileo y del propio Descartes explicaba los fenómenos por materia en movimiento, figuras y choques, sin formas ni cualidades ocultas. Descartes llevó ese programa al cuerpo: en su *Tratado del hombre* y en la quinta parte del *Discurso del método* (1637) describe el cuerpo humano como una máquina hidráulica, con nervios que funcionan como tubos y "espíritus animales" que inflan los músculos. La digestión, la respiración, los reflejos y buena parte de la conducta animal quedaban explicados mecánicamente. Los animales, concluyó, son autómatas.

Pero el pensamiento, el lenguaje y la razón no le parecían explicables de esa manera. El resultado fue una división nueva y tajante: de un lado, toda la naturaleza, incluido el cuerpo humano, entendida como mecanismo; del otro, una sola cosa que no es mecanismo, la mente. El problema mente–cuerpo, tal como lo conocemos, nace de ese corte.

## 4. Lectura 1: Descartes, *Meditaciones*, segunda meditación

**Contexto.** En la primera meditación, Descartes decide dudar de todo lo que pueda dudarse, para ver si queda algo cierto. Duda de los sentidos, porque a veces engañan; de que esté despierto, porque los sueños pueden ser muy vívidos; incluso de las matemáticas, suponiendo que un "genio maligno" muy poderoso se dedica a engañarlo. La segunda meditación empieza al día siguiente, en medio de esa duda total.

> Pero hay no sé qué ser, a la vez sumamente poderoso y sumamente astuto, que emplea todo su ingenio en engañarme siempre. Sin duda, entonces, yo existo, puesto que me engaña; y que me engañe cuanto quiera, nunca podrá hacer que yo no sea nada mientras yo piense que soy algo. De modo que, después de haberlo pensado bien y de haberlo examinado todo con cuidado, hay que concluir y tener por cierto que esta proposición, **yo soy, yo existo**, es necesariamente verdadera cada vez que la pronuncio o la concibo en mi mente.
>
> — Descartes, *Meditaciones*, II, §3 (traducción propia)

Ya sabe que existe; ahora pregunta qué es. Repasa lo que antes creía de sí mismo: que tenía un cuerpo, que se nutría, que caminaba, que sentía. Todo eso depende del cuerpo, y del cuerpo puede dudar. Queda una sola cosa:

> Pensar es otro atributo del alma, y aquí encuentro lo que me pertenece propiamente. Solo esto no puede separarse de mí. Yo soy, yo existo: es cierto; pero ¿cuánto tiempo? Mientras pienso; porque quizá sucedería que, si dejara por completo de pensar, dejaría al mismo tiempo por completo de existir. No admito ahora nada que no sea necesariamente verdadero. No soy, pues, hablando con precisión, más que una cosa que piensa, es decir, una mente o un alma [*mens sive animus*], un entendimiento o una razón, palabras cuyo significado antes ignoraba. Soy, sin embargo, una cosa real y verdaderamente existente; pero ¿qué cosa? Ya lo dije: una cosa que piensa.
>
> — *Meditaciones*, II, §6

> ¿Qué soy, entonces? Una cosa que piensa. ¿Y qué es una cosa que piensa? Es una cosa que duda, que entiende, que afirma, que niega, que quiere, que no quiere, que también imagina y que siente.
>
> — *Meditaciones*, II, §8

Unas líneas después, Descartes hace una precisión importante sobre la percepción: aunque esté soñando y la luz que veo no exista, "es cierto al menos que me parece ver luz, oír ruido y sentir calor; esto no puede ser falso, y esto es lo que en mí se llama propiamente sentir, que no es otra cosa que pensar" (II, §9).

Luego viene el famoso ejemplo de la cera. Descartes quiere mostrar que incluso los cuerpos los conocemos con la mente, no con los sentidos.

> Tomemos, por ejemplo, este trozo de cera recién sacado del panal: todavía no ha perdido la dulzura de la miel que contenía, conserva algo del olor de las flores de donde fue recogida; su color, su figura y su tamaño son visibles; es duro, está frío, se deja tocar fácilmente y, si lo golpeas con el dedo, suena. [...] Pero mientras hablo, lo acercan al fuego: lo que quedaba de sabor se evapora, el olor se va, el color cambia, la figura se pierde, el tamaño aumenta, se vuelve líquido, se calienta, apenas se puede tocar y, aunque lo golpees, ya no suena. ¿Sigue siendo la misma cera después de este cambio? Hay que reconocer que sí; nadie lo duda ni piensa otra cosa. ¿Qué era, entonces, lo que conocía con tanta claridad en este trozo de cera? Seguramente nada de lo que percibía por los sentidos, porque todo lo que caía bajo el gusto, el olfato, la vista, el tacto y el oído ha cambiado, y la cera sigue ahí.
>
> — *Meditaciones*, II, §11

Lo que queda, concluye, es solo "algo extenso, flexible y mudable", y como la cera puede adoptar infinitas figuras que no alcanzo a imaginar, la concibo con el entendimiento, no con la imaginación. El pasaje termina con una imagen que, leída hoy, resulta asombrosa:

> Si por casualidad miro desde una ventana a unos hombres que pasan por la calle, no dejo de decir que veo hombres, igual que digo que veo la cera; y sin embargo, ¿qué veo desde la ventana sino sombreros y capas, que podrían cubrir máquinas artificiales movidas por resortes? Pero juzgo que son hombres, y así comprendo, por la sola facultad de juzgar que está en mi mente, lo que creía ver con los ojos.
>
> — *Meditaciones*, II, §13

**Preguntas guía.**

1. En §3, ¿la certeza del "yo existo" depende de algún dato de los sentidos? ¿Por qué Descartes añade "cada vez que la pronuncio o la concibo"?
2. En §6, Descartes pasa de "no puedo dudar de que pienso" a "no soy más que una cosa que piensa". ¿Es el mismo enunciado? ¿Qué palabra hace el trabajo?
3. La lista de §8 incluye "imagina" y "siente". ¿Cómo encaja eso con que el cuerpo haya quedado en duda? Usa la precisión de §9.
4. ¿Qué pretende probar el ejemplo de la cera: algo sobre los cuerpos, algo sobre la mente, o ambas cosas?
5. En §13, ¿qué problema actual anticipa la frase sobre los sombreros y las capas?

**Comentario.** Lo primero que hay que notar es que el cogito establece una **certeza**, no todavía una tesis sobre la naturaleza de la mente. Que yo no pueda dudar de que pienso mientras pienso no implica, por sí solo, que yo sea algo distinto del cuerpo. Descartes lo sabía: en §7, que no se reproduce aquí, admite que quizá aquello de lo que duda no es en verdad distinto de lo que él es, y dice que todavía no entra en esa disputa. El salto de §6, "no soy más que una cosa que piensa", hay que leerlo, según su propio prefacio, como una afirmación sobre lo que él percibe con claridad de sí mismo, no todavía sobre lo que es. La prueba de que mente y cuerpo son realmente distintos la deja para la sexta meditación.

La precisión de §9 es clave para entender el concepto cartesiano de "pensamiento". Para Descartes, sentir no es tener una pierna que duele, sino tener la experiencia de que algo duele; esa experiencia sigue existiendo aunque la pierna no exista, como en un sueño o en el miembro fantasma. Por eso "pensamiento", en su vocabulario, abarca todo lo que hoy llamaríamos estados conscientes, no solo el razonamiento. Esta ampliación es la que da origen a la idea moderna de "lo mental" como el ámbito de lo que se presenta a una conciencia.

La frase de los sombreros y las capas plantea el **problema de las otras mentes**: lo que vemos de los demás es conducta, y la conducta podría producirla una máquina. Descartes cree que lo resolvemos por un juicio. Tres siglos después, la prueba de Turing convertirá esa intuición en un criterio operativo, y el módulo 02 de este curso trata precisamente de eso.

## 5. Lectura 2: Descartes, *Meditaciones*, sexta meditación

**Contexto.** En las meditaciones III a V, Descartes cree haber probado que existe un Dios bueno que no lo engaña y que, por lo tanto, todo lo que concibe "clara y distintamente" es verdadero. Con esa garantía vuelve a la pregunta pendiente: ¿es la mente distinta del cuerpo? En la sexta meditación da dos argumentos y luego matiza la conclusión con una imagen célebre.

**El argumento de la distinción real.**

> En primer lugar, como sé que todas las cosas que concibo clara y distintamente pueden ser producidas por Dios tal como las concibo, me basta poder concebir clara y distintamente una cosa sin la otra para estar seguro de que son distintas, puesto que al menos Dios puede ponerlas por separado; y no importa por qué potencia se haga esa separación para que esté obligado a juzgarlas distintas. Por lo tanto, solo porque sé con certeza que existo, y porque no advierto que pertenezca necesariamente a mi naturaleza o a mi esencia ninguna otra cosa sino ser una cosa que piensa, concluyo con razón que mi esencia consiste solo en ser una cosa que piensa. Y aunque quizá, o más bien, como diré enseguida, con toda seguridad, tengo un cuerpo al que estoy muy estrechamente unido, sin embargo, como por un lado tengo una idea clara y distinta de mí mismo en cuanto soy solo una cosa que piensa y no extensa, y por otro lado tengo una idea distinta del cuerpo en cuanto es solo una cosa extensa y que no piensa, es cierto que yo, es decir, mi mente, por la cual soy lo que soy, soy entera y verdaderamente distinto de mi cuerpo, y puedo existir sin él.
>
> — Descartes, *Meditaciones*, VI (traducción propia)

**El argumento de la divisibilidad.**

> Hay una gran diferencia entre la mente y el cuerpo, en que el cuerpo es por naturaleza siempre divisible y la mente es enteramente indivisible. Porque, en efecto, cuando considero mi mente, es decir, a mí mismo en cuanto soy solo una cosa que piensa, no puedo distinguir en mí ninguna parte, sino que me reconozco como una cosa absolutamente una y entera. Y aunque toda la mente parezca estar unida a todo el cuerpo, si se me corta un pie, un brazo o cualquier otra parte, sé que no por eso se ha quitado nada de mi mente. Tampoco las facultades de querer, sentir, concebir, etcétera, pueden llamarse propiamente sus partes, porque es una y la misma mente la que quiere, la que siente y la que concibe. Con las cosas corporales o extensas ocurre todo lo contrario: no puedo imaginar ninguna, por pequeña que sea, que no pueda dividir fácilmente en el pensamiento.
>
> — *Meditaciones*, VI

**El piloto y la nave.** Después de probar que la mente es distinta del cuerpo, Descartes se enfrenta a un hecho que su propia tesis vuelve extraño: el dolor, el hambre y la sed.

> La naturaleza me enseña también, por estas sensaciones de dolor, hambre, sed, etcétera, que no estoy alojado en mi cuerpo solo como un piloto en su nave, sino que estoy unido a él muy estrechamente, y como confundido y mezclado con él, de modo que compongo con él un solo todo. Porque si no fuera así, cuando mi cuerpo es herido yo no sentiría dolor, puesto que no soy más que una cosa que piensa, sino que percibiría la herida solo con el entendimiento, como un piloto percibe con la vista si algo se rompe en su barco; y cuando mi cuerpo necesita beber o comer, lo sabría simplemente, sin ser advertido por sensaciones confusas de hambre y de sed. Porque, en efecto, todas esas sensaciones de hambre, sed, dolor, etcétera, no son otra cosa que ciertas maneras confusas de pensar, que nacen de la unión y como mezcla de la mente con el cuerpo.
>
> — *Meditaciones*, VI

**Preguntas guía.**

1. En el argumento de la distinción real, ¿qué papel cumple Dios? ¿Podría reformularse el argumento sin mencionarlo?
2. Descartes dice que basta concebir una cosa "sin la otra". ¿Basta con no concebir que la mente sea extensa, o hace falta concebir positivamente que no lo es?
3. En el argumento de la divisibilidad, ¿qué tipo de evidencia usa para afirmar que la mente no tiene partes?
4. ¿Por qué la imagen del piloto sería la más natural para un dualista, y por qué Descartes la rechaza?
5. Si el dolor es una "manera confusa de pensar" que nace de la unión, ¿la unión es algo mental, algo corporal, o una tercera cosa?

**Comentario.** El argumento de la distinción real tiene dos pasos. El primero va de la concebibilidad a la posibilidad: si concibo clara y distintamente A sin B, entonces es posible que A exista sin B, y Dios es solo la garantía de ese paso. Un lector moderno puede sustituir a Dios por un principio filosófico, "lo que es concebible con claridad es posible", y el argumento conserva su forma. El segundo paso va de la posibilidad a la distinción: si A puede existir sin B, A no es B. Este segundo paso es casi indiscutible. Todo el peso recae en el primero, y ahí se concentraron las objeciones desde el principio. Antoine Arnauld, en las cuartas objeciones publicadas junto con las *Meditaciones*, propuso el caso de alguien que concibe con claridad un triángulo rectángulo sin saber que el cuadrado de la hipotenusa es igual a la suma de los cuadrados de los catetos: concebir una cosa sin otra puede reflejar solo lo que ignoramos.

El argumento de la divisibilidad usa una evidencia introspectiva: "no puedo distinguir en mí ninguna parte". Pero que no **perciba** partes en mi mente no prueba que no las tenga, del mismo modo que no percibir las neuronas no prueba que no existan. La neuropsicología del siglo XX ofreció contraejemplos inquietantes, como veremos en los ejercicios.

La imagen del piloto es reveladora porque muestra que Descartes era consciente del costo de su tesis. Si la mente fuera solo el piloto, la relación con el cuerpo sería la de un usuario con un instrumento: sabría que el cuerpo está dañado como sé que mi teléfono tiene la pantalla rota. Pero no es así: el dolor me pasa **a mí**. Descartes reconoce esa unión íntima, pero no explica cómo dos sustancias sin nada en común pueden "mezclarse". Esa es justamente la pregunta que le hará Isabel de Bohemia dos años después.

## 6. Los tres argumentos, paso a paso

Con las lecturas a la vista, podemos reconstruir los tres argumentos con más cuidado. Para cada uno escribimos las premisas, la conclusión y la premisa que suele atacarse.

**El argumento de la duda** (inspirado en la segunda meditación, aunque Descartes no lo presenta exactamente así).

- P1. Puedo dudar de que mi cuerpo exista: podría estar soñando o ser engañado.
- P2. No puedo dudar de que mi mente exista: dudar ya es pensar.
- P3. Si A tiene una propiedad que B no tiene, A no es B.
- C. Por lo tanto, mi mente no es mi cuerpo.

La propiedad que hace el trabajo es "ser algo de cuya existencia puedo dudar". P1 y P2 son plausibles. El problema, como veremos en la sección siguiente, está en aplicar P3 a una propiedad de ese tipo.

**El argumento de la concebibilidad** (la distinción real de la sexta meditación).

- P1. Puedo concebir con claridad que mi mente exista sin mi cuerpo.
- P2. Lo que puedo concebir con claridad es posible.
- P3. Si es posible que A exista sin B, entonces A no es idéntico a B.
- C. Por lo tanto, mi mente no es idéntica a mi cuerpo.

El argumento es válido. P3 se sigue de que la identidad es necesaria: si A es B, no hay situación posible en que uno exista sin el otro. La discusión se concentra en P2, y también en P1: ¿concebimos de verdad una mente sin cuerpo, o solo dejamos de pensar en el cuerpo?

**El argumento de la divisibilidad.**

- P1. Todo cuerpo es divisible en partes.
- P2. La mente no tiene partes: no hay media creencia ni un tercio de un deseo.
- P3. Si A tiene una propiedad que B no tiene, A no es B.
- C. Por lo tanto, la mente no es un cuerpo.

Aquí la propiedad, "ser divisible", sí es una propiedad de las cosas mismas, así que P3 se aplica sin problema. Lo discutible es P2. Un fisicalista puede responder de dos maneras: negar que la mente sea indivisible, apoyándose en casos clínicos, o aceptar que no tiene "partes mentales" y señalar que de eso no se sigue que el sistema que la realiza no tenga partes físicas.

## 7. La ley de Leibniz y la falacia del enmascarado

Los tres argumentos se apoyan en el mismo principio, P3 en las dos reconstrucciones donde aparece: si dos cosas son idénticas, tienen exactamente las mismas propiedades. Es la **ley de Leibniz** o indiscernibilidad de los idénticos:

$$
\forall x \, \forall y \, \big( x = y \rightarrow ( F(x) \leftrightarrow F(y) ) \big)
$$

Leída al revés, por contraposición, dice que si una cosa tiene una propiedad y otra no, no son idénticas. Es el principio que usa un detective: el sospechoso medía 1.90 y el acusado mide 1.65, así que no es el sospechoso.

La ley es correcta cuando F es una propiedad de la cosa misma, como su masa o su posición. Falla cuando F depende de cómo pensamos en la cosa. Lois Lane cree que Superman vuela y cree que Clark Kent no vuela; de eso no se sigue que sean dos personas. "Ser algo que Lois cree que vuela" no es una propiedad del hombre, sino de la manera en que Lois lo nombra. Usar la ley de Leibniz con propiedades así es la **falacia del enmascarado**: no reconozco al enmascarado, sí reconozco a mi padre, luego el enmascarado no es mi padre.

El argumento de la duda tiene exactamente esa forma. "Ser algo de cuya existencia puedo dudar" depende de mi perspectiva: de cómo se me presenta la cosa, no de la cosa. Alguien que no sabe química puede dudar de que el agua sea H2O sin dudar de que el agua exista, y no por eso el agua deja de ser H2O. De las premisas del argumento de la duda, entonces, no se sigue la conclusión.

El argumento de la concebibilidad es más fuerte, porque no habla de lo que creo, sino de lo que es posible, y la posibilidad sí parece una propiedad de las cosas. Por eso la discusión se traslada a P2, la idea de que concebir algo garantiza que sea posible. Es la objeción de Arnauld con el triángulo, y en el siglo XX la retomó Saul Kripke con ejemplos como el del agua y el H2O: podemos imaginar que el agua no sea H2O, pero si lo es, lo es necesariamente. Si Kripke tiene razón, la concebibilidad es una guía falible de la posibilidad, y el argumento cartesiano necesita algo más para funcionar. Chalmers intentó dar ese algo más en los años noventa, y lo veremos en el módulo 03.

## 8. Ejemplo a mano: contar contraejemplos

Un argumento es inválido si existe al menos una situación en la que sus premisas son verdaderas y su conclusión falsa. Para el argumento de la duda, imagina un mundo con un solo objeto y dos nombres, "mente" y "cuerpo", que apuntan a ese mismo objeto. Si la propiedad P se asigna a los nombres, puede valer para "mente" y no para "cuerpo": las premisas se cumplen y, sin embargo, los dos nombres designan lo mismo. Ese mundo basta como contraejemplo. Si P se asigna a los objetos, no hay manera: si los dos nombres apuntan al mismo objeto, P vale para ambos o para ninguno.

## 9. Ejemplo en Python sin dependencias

El programa muestra primero la diferencia entre identidad de objetos y nombres en Python, y luego cuenta todos los contraejemplos posibles en un mundo de dos objetos.

```python
from itertools import product

# 1. Dos nombres para un solo objeto: la identidad en Python.
class Persona:
    def __init__(self, fuerza):
        self.fuerza = fuerza

kal_el = Persona(fuerza=100)
superman = kal_el
clark = kal_el
print("superman is clark:", superman is clark)
print("misma fuerza:", superman.fuerza == clark.fuerza)

# 2. Lo que Lois cree depende del nombre que usa, no del objeto.
lois_cree_que_vuela = {"superman": True, "clark": False}
print("Lois cree lo mismo con ambos nombres:",
      lois_cree_que_vuela["superman"] == lois_cree_que_vuela["clark"])

# 3. Validez por fuerza bruta. Hay dos objetos posibles y dos nombres.
#    Premisas: P vale para "mente" y no vale para "cuerpo".
#    Conclusión: "mente" y "cuerpo" nombran objetos distintos.
objetos = [0, 1]
nombres = ["mente", "cuerpo"]

def subconjuntos(xs):
    return [set(c for c, b in zip(xs, bits) if b)
            for bits in product([0, 1], repeat=len(xs))]

def contraejemplos(propiedad_de_objetos):
    malos = 0
    for ref in product(objetos, repeat=2):      # a qué objeto apunta cada nombre
        r = dict(zip(nombres, ref))
        dominio = objetos if propiedad_de_objetos else nombres
        for P in subconjuntos(dominio):
            tiene = (lambda n: r[n] in P) if propiedad_de_objetos else (lambda n: n in P)
            premisas = tiene("mente") and not tiene("cuerpo")
            conclusion = r["mente"] != r["cuerpo"]
            if premisas and not conclusion:
                malos += 1
    return malos

print("propiedad de los objetos, contraejemplos:", contraejemplos(True))
print("propiedad de los nombres, contraejemplos:", contraejemplos(False))

# Salida:
# superman is clark: True
# misma fuerza: True
# Lois cree lo mismo con ambos nombres: False
# propiedad de los objetos, contraejemplos: 0
# propiedad de los nombres, contraejemplos: 2
```

El operador `is` de Python compara objetos, no nombres: `superman` y `clark` son dos variables que apuntan al mismo objeto, y todo lo que es propiedad del objeto coincide. El diccionario de Lois, en cambio, está indexado por nombres, y por eso puede dar respuestas distintas. El conteo final confirma la diferencia: con propiedades de los objetos el argumento no tiene contraejemplos, y con propiedades de los nombres tiene dos, uno por cada objeto al que pueden apuntar a la vez los dos nombres.

## 10. Lectura 3: la correspondencia entre Isabel de Bohemia y Descartes (1643)

**Contexto.** Isabel de Bohemia (1618–1680) era una princesa del Palatinado que vivía exiliada en La Haya. Había estudiado matemáticas y filosofía, y leyó las *Meditaciones* con mucha atención. En mayo de 1643 le escribió a Descartes una carta que inauguró una de las correspondencias filosóficas más importantes del siglo. Las cartas están en francés; las traducciones son propias, a partir de la edición de Adam y Tannery (tomo III, págs. 660–685).

**Isabel a Descartes, La Haya, 16 de mayo de 1643.**

> [...] os ruego que me digáis cómo el alma del hombre puede determinar a los espíritus del cuerpo para producir las acciones voluntarias, siendo solo una sustancia pensante. Porque parece que toda determinación de movimiento se hace por el impulso de la cosa movida, por la manera en que es empujada por la que la mueve, o bien por la cualidad y la figura de la superficie de esta última. Para las dos primeras condiciones se requiere el contacto, y para la tercera, la extensión. Vos excluís por completo la extensión de la noción que tenéis del alma, y el contacto me parece incompatible con una cosa inmaterial. Por eso os pido una definición del alma más particular que la de vuestra *Metafísica*, es decir, de su sustancia, separada de su acción, que es el pensamiento.

**Descartes a Isabel, Egmond, 21 de mayo de 1643.**

> Puedo decir con verdad que la pregunta que Vuestra Alteza propone me parece la que con más razón se me puede hacer, después de los escritos que he publicado. Porque, habiendo dos cosas en el alma humana de las que depende todo el conocimiento que podemos tener de su naturaleza, una de las cuales es que piensa, y la otra, que, estando unida al cuerpo, puede actuar y padecer con él, no he dicho casi nada de esta última, y solo me he esforzado por hacer entender bien la primera, porque mi principal propósito era probar la distinción que hay entre el alma y el cuerpo [...].
>
> En primer lugar, considero que hay en nosotros ciertas nociones primitivas, que son como originales sobre cuyo modelo formamos todos nuestros demás conocimientos. Y hay muy pocas nociones así: después de las más generales, la del ser, la del número, la de la duración, etcétera, que convienen a todo lo que podemos concebir, no tenemos, para el cuerpo en particular, más que la noción de la extensión, de la cual se siguen las de la figura y el movimiento; y para el alma sola no tenemos más que la del pensamiento, en la que están comprendidas las percepciones del entendimiento y las inclinaciones de la voluntad; por último, para el alma y el cuerpo juntos no tenemos más que la de su unión, de la cual depende la de la fuerza que tiene el alma para mover el cuerpo, y el cuerpo para actuar sobre el alma, causando sus sentimientos y sus pasiones.

Descartes añade que el error más común es usar una noción primitiva para explicar algo que corresponde a otra, como cuando queremos concebir cómo el alma mueve el cuerpo a la manera en que un cuerpo empuja a otro. Y propone una analogía: los escolásticos creían que la **pesantez** era una cualidad real que lleva a los cuerpos hacia el centro de la Tierra sin tocarlos. Descartes piensa que esa idea es falsa aplicada a la pesantez, pero sugiere que la tenemos porque es justamente la noción que nos sirve para concebir cómo el alma mueve al cuerpo.

**Isabel a Descartes, La Haya, 20 de junio de 1643.**

> [...] confieso que me sería más fácil conceder materia y extensión al alma que la capacidad de mover un cuerpo y de ser movido por él a un ser inmaterial. [...] Y aunque en vuestras *Meditaciones metafísicas* mostráis que lo segundo es posible, es sin embargo muy difícil de comprender que un alma como la habéis descrito, después de haber tenido la facultad y la costumbre de razonar bien, pueda perderlo todo por algunos vapores, y que, pudiendo subsistir sin el cuerpo y no teniendo nada en común con él, sea gobernada por él de tal modo.

**Preguntas guía.**

1. Isabel menciona tres maneras en que un cuerpo mueve a otro. ¿Cuáles son, y por qué ninguna está disponible para el alma cartesiana?
2. ¿Qué le pide exactamente Isabel a Descartes al final de la primera carta? ¿Por qué no le basta saber que el alma piensa?
3. Descartes responde con la idea de "nociones primitivas". ¿Responde a la pregunta de Isabel o explica por qué no puede responderse?
4. ¿Te convence la analogía de la pesantez? Isabel la rechaza; reconstruye su razón.
5. El argumento de los "vapores" es distinto del de la interacción. ¿Qué hecho señala, y por qué es incómodo para un dualista?
6. Isabel dice que le sería "más fácil" conceder extensión al alma. ¿Qué posición filosófica posterior anticipa esa frase?

**Comentario.** La objeción de Isabel es muy precisa. No dice que la interacción sea misteriosa en general; analiza qué se necesita, según la física cartesiana misma, para que algo mueva a otra cosa, y muestra que el alma cartesiana no cumple ninguna condición. Es una objeción interna: usa las premisas de Descartes contra su conclusión.

La respuesta de Descartes es honesta y, en el fondo, una concesión. Dice que la unión es una "noción primitiva" que no puede explicarse por otras, y más adelante en esa misma correspondencia añade que la unión se conoce mejor viviendo y conversando que meditando con el entendimiento puro. En otras palabras: el hecho de la interacción es evidente en la experiencia, pero su modo es inexplicable. Muchos lectores modernos ven ahí el punto débil del dualismo de sustancias. Isabel, por su parte, rechaza la analogía de la pesantez con una razón aguda: si la idea de una cualidad que mueve sin tocar resultó ser falsa para la pesantez, nació de ignorar la verdadera causa, y no hay motivo para confiar en ella cuando la aplicamos al alma.

La segunda carta de Isabel añade una observación que hoy llamaríamos neuropsicológica. Si el alma puede existir sin el cuerpo, ¿por qué unos "vapores", una fiebre, una borrachera o un golpe en la cabeza le quitan la capacidad de razonar? La dependencia de la mente respecto del cuerpo parece mucho más profunda que la de un piloto respecto de su nave. Toda la evidencia acumulada desde entonces, de las lesiones cerebrales a los anestésicos, ha reforzado esta observación. Y su confesión final, que le sería más fácil darle extensión al alma, anticipa el materialismo que Hobbes ya defendía en esos años y que La Mettrie radicalizaría un siglo después en *El hombre máquina* (1747).

## 11. El problema de la interacción hoy: clausura causal y exclusión

La física moderna agrava la objeción de Isabel. Ya Leibniz observó que Descartes creía que el alma podía cambiar la **dirección** del movimiento de los espíritus animales sin cambiar su **cantidad**, y que eso violaba la conservación del momento, que es una magnitud con dirección. Hoy el problema se formula con el principio de **clausura causal de lo físico**: todo efecto físico que tiene causa tiene una causa física suficiente.

El argumento que se apoya en ese principio, llamado **argumento de exclusión** y asociado sobre todo a Jaegwon Kim, puede escribirse así.

- P1. **Eficacia mental.** Mi decisión de levantar el brazo, M, causa que mi brazo se levante, F.
- P2. **Clausura.** F tiene una causa física suficiente, P: cierta actividad en la corteza motora y los nervios.
- P3. **Distinción.** M no es idéntica a P, como afirma el dualista.
- P4. **Exclusión.** Ningún efecto tiene dos causas suficientes distintas a la vez, salvo en casos de sobredeterminación genuina, como dos balas que matan a la vez.
- P5. **No sobredeterminación.** No es plausible que todas nuestras acciones estén sobredeterminadas de esa manera.

Las cinco premisas juntas son inconsistentes, así que al menos una es falsa y alguien tiene que ceder. El fisicalista niega P3: la decisión es la actividad cerebral, y no hay competencia entre dos causas porque solo hay una. El dualista tiene tres salidas, todas costosas.

- Negar la clausura (P2), y aceptar que hay huecos en la física que la mente llena. Hasta ahora ningún experimento ha encontrado esos huecos en el cerebro.
- Aceptar que todas nuestras acciones están sobredeterminadas (negar P5), con lo que la mente sería una causa siempre redundante.
- Negar la eficacia mental (P1): la mente existe, pero no causa nada. Es el epifenomenismo, que veremos en la lectura 5.

## 12. Lectura 4: Leibniz, *Monadología*, §14 y §17

**Contexto.** Gottfried Wilhelm Leibniz (1646–1716), matemático, inventor del cálculo a la par de Newton y constructor de una de las primeras calculadoras mecánicas, escribió la *Monadología* en francés en 1714. Leibniz no era dualista al modo de Descartes: pensaba que la realidad última está hecha de sustancias simples, las **mónadas**, cuya actividad es percibir. Pero su argumento más famoso sobre la mente es una crítica a cualquier intento de explicarla mecánicamente, y por eso pertenece a esta clase.

> 14. El estado pasajero que envuelve y representa una multitud en la unidad, o en la sustancia simple, no es otra cosa que lo que se llama **percepción**, que hay que distinguir de la apercepción o de la conciencia, como se verá más adelante. Y en esto se equivocaron mucho los cartesianos, al no tener en cuenta las percepciones de las que uno no se da cuenta.

> 17. Por lo demás, hay que confesar que la percepción, y lo que depende de ella, es inexplicable por razones mecánicas, es decir, por las figuras y los movimientos. Si imaginamos una máquina cuya estructura la haga pensar, sentir y tener percepción, podremos concebirla agrandada, conservando las mismas proporciones, de modo que podamos entrar en ella como en un molino. Supuesto esto, al visitarla por dentro no encontraremos más que piezas que se empujan unas a otras, y nunca nada con que explicar una percepción. Así, es en la sustancia simple, y no en lo compuesto o en la máquina, donde hay que buscarla.
>
> — Leibniz, *Monadología* (1714), traducción propia

**Preguntas guía.**

1. En §14, ¿qué distingue la percepción de la apercepción? ¿Por qué eso es una crítica a Descartes?
2. En §17, ¿qué cree Leibniz que encontraríamos al recorrer el molino? ¿Qué esperaría encontrar quien buscara una percepción?
3. ¿El argumento muestra que la máquina no percibe, o que no podríamos **ver** que percibe?
4. Imagina el molino sustituido por un cerebro agrandado hasta el tamaño de una fábrica. ¿Cambia algo?
5. ¿Qué relación tiene este pasaje con la frase de Descartes sobre los sombreros y las capas?

**Comentario.** La sección 14 contiene una idea muy moderna: hay percepciones de las que no nos damos cuenta. Para Descartes, todo pensamiento es consciente por definición; Leibniz separa la percepción, que es representar una multitud en una unidad, de la apercepción, que es darse cuenta de ella. Es un antecedente directo de lo que la psicología cognitiva llama procesamiento inconsciente, y de los experimentos de visión ciega que veremos en el módulo 03.

El molino de la sección 17 es probablemente el primer experimento mental sobre la inteligencia artificial. Su fuerza está en una intuición: por más que miremos engranajes, nunca vemos un pensamiento. Su debilidad, según los críticos, está en el salto de "no veo la percepción" a "no hay percepción". Un neurocientífico que recorriera un cerebro agrandado tampoco vería percepciones, solo neuronas que se disparan, y sin embargo sabemos que el cerebro percibe. El molino plantea, entonces, la pregunta de cómo se relacionan la descripción desde fuera y la experiencia desde dentro, que es la misma que abrió esta clase. En el módulo 03 veremos que la habitación china de John Searle es, en buena medida, un molino de Leibniz con un manual de instrucciones.

## 13. Lectura 5: Huxley, el silbato de la locomotora

**Contexto.** Thomas Henry Huxley (1825–1895), biólogo y defensor de Darwin, dio en 1874 una conferencia titulada "Sobre la hipótesis de que los animales son autómatas, y su historia". Repasa la fisiología de Descartes, describe experimentos con ranas a las que se les ha seccionado la médula o retirado parte del cerebro y que siguen nadando, saltando y limpiándose el ácido de la piel sin, al parecer, conciencia alguna, y concluye con una tesis que extiende a los humanos.

> La conciencia de los animales parecería relacionarse con el mecanismo de su cuerpo simplemente como un producto colateral de su funcionamiento, y carecer de todo poder para modificar ese funcionamiento, tanto como el silbato que acompaña el trabajo de una locomotora carece de influencia sobre su maquinaria. Su volición, si la tienen, es una emoción que indica cambios físicos, no una causa de esos cambios.

> Es verdad que, a mi juicio, el razonamiento que se aplica a los animales vale igualmente para los hombres; y, por lo tanto, que todos los estados de conciencia en nosotros, como en ellos, son causados inmediatamente por cambios moleculares de la sustancia cerebral. Me parece que en los hombres, como en los animales, no hay prueba de que ningún estado de conciencia sea la causa de un cambio en el movimiento de la materia del organismo. Si estas posiciones están bien fundadas, se sigue que nuestros estados mentales son simplemente los símbolos en la conciencia de los cambios que ocurren automáticamente en el organismo; y que, para dar un ejemplo extremo, el sentimiento que llamamos volición no es la causa de un acto voluntario, sino el símbolo del estado del cerebro que es la causa inmediata de ese acto. Somos autómatas conscientes.
>
> — Huxley, "On the Hypothesis that Animals Are Automata, and Its History" (1874), traducción propia

**Preguntas guía.**

1. ¿Qué hace el silbato en una locomotora? ¿Qué parte de la analogía corresponde a la conciencia y qué parte al cerebro?
2. Huxley no niega que haya conciencia. ¿Qué niega?
3. ¿Por qué esta posición respeta la clausura causal de la sección 11?
4. Si Huxley tiene razón, ¿qué causó que Huxley escribiera estas frases sobre la conciencia?
5. Huxley añade que somos libres en el único sentido inteligible de la palabra: podemos hacer, en muchos aspectos, lo que queremos. ¿Es compatible eso con que la volición no cause nada?

**Comentario.** Huxley da nombre e imagen a una de las salidas del argumento de exclusión: el **epifenomenismo**. La conciencia existe, y es causada por el cerebro, pero no causa nada a su vez. Es atractiva porque toma en serio los descubrimientos de la fisiología, que explicaban cada vez más conducta sin apelar a la mente, y a la vez no niega la experiencia.

El costo aparece en la pregunta 4. Si la conciencia no causa nada, tampoco causa que Huxley escriba sobre ella. Sus palabras sobre la conciencia habrían sido exactamente las mismas aunque no tuviera ninguna. Entonces es difícil ver cómo esas palabras podrían expresar **conocimiento** de la conciencia, y el epifenomenismo parece minar la evidencia en la que se apoya. William James, en sus *Principios de psicología* (1890), añadió un argumento evolutivo: si la conciencia no hiciera nada, la selección natural no podría haberla favorecido, y sin embargo parece estar finamente ajustada a lo que nos conviene, porque lo doloroso suele ser dañino y lo placentero, útil.

## 14. El mapa de las variantes del dualismo

Con todo lo leído, podemos ordenar las posiciones según cómo responden a la pregunta de Isabel: ¿cómo se relacionan causalmente la mente y el cuerpo?

- **Interaccionismo de sustancias.** Dos clases de cosas que se causan mutuamente. Es la posición de Descartes, y su problema es el de Isabel y el de la clausura causal.
- **Ocasionalismo.** Dos sustancias que no se causan nada; es Dios quien, con ocasión de cada movimiento del cuerpo, produce la sensación correspondiente en el alma, y al revés. Lo defendió Nicolas Malebranche a fines del siglo XVII. Resuelve el problema de la interacción trasladándolo a Dios.
- **Paralelismo y armonía preestablecida.** Mente y cuerpo no interactúan, pero marchan coordinados como dos relojes sincronizados desde el principio. Es la solución de Leibniz.
- **Epifenomenismo.** El cuerpo causa a la mente, pero la mente no causa nada. Es la posición de Huxley.
- **Dualismo de propiedades.** Una sola clase de cosas, las físicas, pero con dos clases de propiedades. El cerebro tendría propiedades físicas y, además, propiedades mentales que no se reducen a ellas. Hereda el problema de la causalidad mental, porque las propiedades mentales también compiten con las físicas. David Chalmers defiende una versión de esta idea para la conciencia, que veremos en el módulo 03.

La alternativa general a todas ellas es el **fisicalismo**: todo lo que existe es físico o depende de lo físico. En 1949 Gilbert Ryle, en *El concepto de lo mental*, bautizó la imagen cartesiana como "el dogma del fantasma en la máquina" y argumentó que nace de un error de categoría, como el del visitante que, después de ver los colegios, las bibliotecas y los laboratorios de una universidad, pregunta dónde está la universidad. Las próximas dos clases examinan tres maneras de desarrollar el fisicalismo: el conductismo de Ryle, la teoría de la identidad y el funcionalismo.

## 15. Por qué importa para la computación

Descartes no solo planteó el problema; también propuso, en la quinta parte del *Discurso del método*, dos pruebas para distinguir a un ser humano de una máquina que lo imitara. Según la primera, una máquina nunca podría usar palabras o signos para declarar sus pensamientos como lo hacemos nosotros, respondiendo con sentido a todo lo que se le dice; podría emitir palabras ante ciertos estímulos, pero no ordenarlas de maneras diversas para responder a cualquier cosa. Según la segunda, una máquina podría hacer ciertas cosas tan bien o mejor que nosotros, pero fallaría en otras, porque actuaría por la disposición de sus órganos y no por conocimiento, mientras que la razón es un instrumento universal que sirve en toda clase de situaciones.

Son, casi exactamente, las dos preguntas que hoy se hacen sobre los modelos de lenguaje: ¿responden con sentido a cualquier cosa que se les diga, y generalizan a situaciones nuevas o solo a las que se parecen a su entrenamiento? Descartes estaba seguro de que ninguna máquina pasaría esas pruebas. Si alguna las pasara, el dualista cartesiano tendría que elegir: aceptar que la máquina tiene mente o admitir que las pruebas no medían lo que él creía.

En términos generales, si el dualismo de sustancias fuera verdadero, ninguna máquina hecha de materia podría tener mente, por más bien que imitara la conducta humana. Si el fisicalismo es verdadero, queda abierta la pregunta de qué rasgo físico importa: la química del carbono, la estructura del cerebro o la organización de sus procesos. Esa pregunta es la que el funcionalismo de la clase 03 responde de una forma que hace concebible la inteligencia artificial.

## 16. Ejercicios

1. Escribe con la forma P1, P2, C el argumento del enmascarado, y señala qué propiedad hace el papel de F.
2. ¿Es válido este argumento? "El agua es potable. El H2O es una sustancia que un niño de cinco años no sabe nombrar. El agua es una sustancia que un niño de cinco años sabe nombrar. Por lo tanto, el agua no es H2O."
3. En el argumento de la concebibilidad, ¿qué premisa atacarías y con qué ejemplo?
4. Responde al argumento de la divisibilidad con un caso clínico: ¿qué pasa en los pacientes con el cuerpo calloso seccionado?
5. Modifica el programa para que haya tres objetos. ¿Cuántos contraejemplos encuentra cada versión?
6. Explica con tus palabras por qué el epifenomenismo hace difícil explicar que hablemos de la conciencia.
7. **Sobre la lectura 1.** El ejemplo de la cera concluye que conocemos los cuerpos con el entendimiento. ¿Ayuda eso al dualismo, o es independiente de él?
8. **Sobre la lectura 3.** Escribe una respuesta de Descartes a la segunda carta de Isabel, la de los vapores, que sea coherente con la imagen del piloto y la nave. ¿Qué tendría que conceder?
9. **Sobre la lectura 4.** Reconstruye el molino de Leibniz con premisas y conclusión. ¿En qué se parece a la falacia del enmascarado?
10. **Sobre el argumento de exclusión.** Un dualista dice: "la decisión y la actividad cerebral no compiten, porque la decisión es la causa y la actividad es solo su medio". ¿A qué premisa ataca? ¿Funciona?

## 17. Respuestas razonadas

1. P1: no sé quién es el enmascarado. P2: sé quién es mi padre. C: el enmascarado no es mi padre. La propiedad F es "ser alguien a quien yo reconozco", que depende de cómo se me presenta la persona y no de la persona.
2. No es válido. Comete la misma falacia: "ser algo que un niño sabe nombrar" depende de la palabra usada, no de la sustancia. La primera premisa, además, no interviene.
3. Lo más común es atacar P2. Alguien que no sabe química puede concebir que el agua no sea H2O y, sin embargo, no es posible que el agua no sea H2O. Concebir algo puede reflejar lo que ignoramos, no lo que es posible. Es la línea de Arnauld con el triángulo rectángulo.
4. En esos pacientes, cada hemisferio puede recibir información que el otro no tiene y actuar en consecuencia; en algunos experimentos, la mano izquierda elige un objeto que el paciente, al hablar, no sabe por qué eligió. La unidad de la mente parece poder dividirse, al menos en parte, y eso debilita P2. Descartes decía que si se le corta un brazo no se quita nada de su mente; el cuerpo calloso es un caso donde cortar algo físico sí parece dividir algo mental.
5. Con tres objetos hay nueve maneras de asignar los dos nombres, y en tres de ellas apuntan al mismo objeto. La versión con propiedades de los objetos sigue sin contraejemplos. La de los nombres encuentra tres: uno por cada objeto compartido, con P igual a la propiedad que solo tiene el nombre "mente".
6. Si la conciencia no causa nada, tampoco causa que digamos "estoy consciente". Nuestras afirmaciones sobre ella serían las mismas aunque no existiera, y entonces cuesta ver cómo podrían ser conocimiento de ella.
7. Es en buena parte independiente. Un fisicalista puede aceptar que identificar un objeto a través de sus cambios requiere juicio y no solo sensación, y atribuir ese juicio al cerebro. Lo que el ejemplo sí apoya es la tesis de que la mente se conoce mejor que el cuerpo, que es el título de la meditación; pero conocer algo mejor no prueba que sea de otra naturaleza.
8. Descartes podría decir que, mientras dura la unión, el alma usa el cerebro como instrumento para razonar, igual que usa los ojos para ver; los vapores dañan el instrumento, no el alma, como una niebla no le quita la vista al piloto pero le impide ver la costa. Tendría que conceder que, durante esta vida, el razonamiento depende del cerebro, lo que ya no encaja con la imagen del piloto que razona por su cuenta, y debilita la idea de que podemos saber qué hace el alma sin cuerpo.
9. P1: si una máquina percibiera, al recorrerla encontraríamos algo que explica la percepción. P2: al recorrerla solo encontramos piezas que se empujan. C: la máquina no percibe. El paso dudoso es de "no encuentro una explicación de la percepción" a "no hay percepción". Como en el enmascarado, una propiedad que depende de cómo accedemos a la cosa, "ser algo en lo que veo una percepción", se usa como si fuera una propiedad de la cosa.
10. Ataca P4, la exclusión, al decir que las dos causas no están al mismo nivel. Pero si la decisión es una causa y la actividad cerebral es su "medio", hay que explicar cómo la decisión mueve la actividad, y volvemos a la pregunta de Isabel. Si en cambio la decisión **es** la actividad vista de cierta manera, ya no es dualismo, sino una forma de fisicalismo.

## 18. Conexión con la investigación

El problema de la interacción reaparece hoy en el debate sobre la causalidad mental, que Kim formuló con el argumento de exclusión, y el argumento de la concebibilidad volvió con fuerza en los años noventa con los "zombis filosóficos" de Chalmers: seres físicamente idénticos a nosotros pero sin experiencia. La figura de Isabel de Bohemia, durante mucho tiempo tratada como una simple corresponsal, se estudia hoy como filósofa por derecho propio, y su objeción se considera una de las formulaciones más claras del problema.

En neurociencia, los estudios con pacientes de cerebro dividido, las lesiones que alteran la conciencia y la estimulación cerebral directa son la fuente principal de datos sobre la unidad de la mente y la relación entre actividad neuronal y experiencia. Los experimentos de Benjamin Libet en los años ochenta, que encontraron actividad cerebral preparatoria antes de que los sujetos reportaran haber decidido moverse, se leyeron durante años como apoyo al epifenomenismo de Huxley; hoy su interpretación es muy discutida, y es un buen ejemplo de cómo un debate del siglo XIX sigue moviendo la investigación experimental.

## Recursos para profundizar

**Textos completos de las lecturas (gratuitos, dominio público)**

- [Descartes, *Meditations on the First Philosophy*, traducción de John Veitch, en Standard Ebooks](https://standardebooks.org/ebooks/rene-descartes/philosophical-works/john-veitch/text/meditations-on-the-first-philosophy) — las seis meditaciones con sus preliminares (inglés).
- [Descartes, segunda meditación numerada por párrafos, Carnegie Mellon](https://www.andrew.cmu.edu/user/kk3n/80-300/descartes-meditation2.htm) — útil para ubicar los parágrafos citados (inglés).
- [Correspondencia de Descartes con Isabel, en Wikisource](https://fr.wikisource.org/wiki/Correspondance_avec_%C3%89lisabeth) — las cartas originales (francés).
- [Leibniz, *Monadologie*, en Wikisource](https://fr.wikisource.org/wiki/Monadologie) — el texto completo, de 90 secciones breves (francés).
- [Huxley, "On the Hypothesis that Animals Are Automata, and Its History"](https://mathcs.clarku.edu/huxley/CE1/AnAuto.html) — la conferencia completa de 1874, con los experimentos con ranas (inglés).

**Panoramas y artículos (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Dualism"](https://plato.stanford.edu/entries/dualism/) — panorama de las variantes del dualismo y sus argumentos (inglés).
- [Stanford Encyclopedia of Philosophy, "Qualia: The Knowledge Argument"](https://plato.stanford.edu/entries/qualia-knowledge/) — anticipa el argumento del conocimiento del módulo 03 (inglés).
- [Chalmers, "Facing Up to the Problem of Consciousness"](https://consc.net/papers/facing.html) — el artículo de 1995 que presenta el problema difícil (inglés).

**Libro comercial opcional**

- [Kim, *Philosophy of Mind*](https://www.routledge.com/Philosophy-of-Mind/Kim/p/book/9780813344584) — manual de referencia; los primeros capítulos tratan el dualismo y la causalidad mental (inglés).
