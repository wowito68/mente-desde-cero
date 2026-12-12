---
title: "03 · Funcionalismo y realización múltiple"
layout: default
nav_order: 3
permalink: /mente-cuerpo/funcionalismo/
parent: "01 · Mente y cuerpo"
---
# 03 · Funcionalismo y realización múltiple

**Duración sugerida:** 3 a 4 horas, repartidas en dos o tres sesiones. La mitad del tiempo es lectura de fuentes.

**Requisitos previos:** clases 01 y 02 de este módulo. Ayuda haber visto una máquina de estados finitos o una neurona de umbral, aunque la clase explica las dos desde cero.

**Herramientas:** papel y lápiz para anotar las lecturas; Python recomendado.

## Cómo leer esta clase

La clase 02 terminó con un argumento que parecía derrotar a la teoría de la identidad: si el dolor del pulpo y el nuestro son el mismo estado mental, pero están hechos de tejidos distintos, el dolor no puede ser idéntico a ningún tejido en particular. Esta clase presenta la teoría que nació de ese argumento, el **funcionalismo**, que desde los años sesenta es la posición más extendida en filosofía de la mente y la que está detrás, casi siempre sin decirlo, de la ciencia cognitiva y de la inteligencia artificial.

El funcionalismo es una teoría del siglo XX, pero su idea central es muy antigua, y por eso las lecturas de esta clase vienen de cuatro épocas distintas. La primera es de Aristóteles, que hace veinticuatro siglos definió el alma como la forma de un cuerpo vivo y no como una cosa metida dentro de él. La segunda es de William James, que en 1890 propuso reconocer la mente por lo que hace: perseguir un fin cambiando de medios. La tercera vuelve a Thomas Hobbes, al que ya leíste en la clase 02, ahora en el capítulo donde dice que razonar no es más que calcular. La cuarta es de Ada Lovelace, que en 1843 escribió que una máquina de calcular podía operar sobre cualquier cosa, no solo sobre números, y también que no podía originar nada. Todas son de dominio público y las traducciones al español son propias: la de Aristóteles, desde el griego; las demás, desde el inglés original.

Los autores del siglo XX que todavía no son de dominio público, como Hilary Putnam, David Lewis, David Armstrong, Jerry Fodor, Ned Block, Sydney Shoemaker y David Chalmers, aparecen resumidos con cuidado y sin citas largas; al final están las referencias para leerlos completos.

Como en las clases anteriores, cada lectura va precedida de una nota de **contexto** y seguida de **preguntas guía** y de un **comentario**. Lo más útil es leer el fragmento, responder las preguntas por escrito y solo después leer el comentario. Los corchetes dentro de una cita marcan aclaraciones mías; los puntos suspensivos entre corchetes, texto omitido.

## Qué aprenderás

- Definir un estado mental por su papel causal: lo que lo produce, lo que produce y cómo se relaciona con otros estados.
- Reconocer la idea funcionalista en sus antecedentes: la forma de Aristóteles, el criterio de James, el cálculo de Hobbes y la ciencia de las operaciones de Lovelace.
- Escribir una tabla de máquina y realizarla de tres maneras físicamente distintas, y explicar por qué una cuarta realización con la misma conducta no tiene la misma organización.
- Construir la definición funcional de un estado con el método de Ramsey y Lewis, y distinguir el estado como papel del estado como ocupante del papel.
- Distinguir el funcionalismo de máquina, el psicofuncionalismo y el funcionalismo analítico.
- Reconstruir paso a paso las objeciones de los qualia invertidos, de la nación china, del dilema entre liberalismo y chovinismo y del problema de la implementación, que preparan el módulo 03.

## 1. Intuición: definir por lo que hace

¿Qué es una trampa para ratones? No hay un material ni una forma que todas compartan: las hay de resorte, de pegamento, de jaula, de cubeta con una rampa. Lo que tienen en común es lo que hacen: reciben un ratón y lo retienen. "Trampa para ratones" es un **concepto funcional**. Lo mismo pasa con "corazón", "reloj", "llave", "termostato" o "memoria de una computadora": cada uno se define por su papel, y ese papel puede cumplirlo una gran variedad de cosas. Un corazón artificial de titanio es un corazón, aunque no tenga una sola célula de músculo, porque bombea la sangre. Un reloj de arena y uno atómico son relojes, aunque no compartan ni una pieza, porque los dos sirven para medir el tiempo.

Fíjate en dos rasgos de estos conceptos. El primero es que no dicen de qué está hecha la cosa, sino qué relaciones tiene con otras: la trampa se define por su relación con los ratones; el corazón, por su relación con la sangre y con el resto del cuerpo; la llave, por su relación con una cerradura. El segundo es que, una vez que fijas esas relaciones, cualquier cosa que las tenga cuenta: no hay una lista cerrada de materiales permitidos. Esos dos rasgos son los que el funcionalismo va a atribuir a los conceptos mentales.

El **funcionalismo** propone que los conceptos mentales son así. El dolor sería el estado que suelen causar las lesiones del cuerpo, que produce la creencia de que algo va mal y el deseo de que pare, y que lleva a quejarse y a proteger la zona herida. La creencia de que va a llover sería el estado que suelen causar las nubes negras y el pronóstico del tiempo, que junto con el deseo de no mojarse lleva a tomar el paraguas, y que junto con la creencia de que la ropa está tendida lleva a recogerla. Cualquier estado que cumpla ese papel, en cualquier soporte, es dolor o es esa creencia.

Hay un detalle importante en estas definiciones: mencionan otros estados mentales. El dolor produce un deseo; la creencia produce una acción junto con un deseo. En la clase 02 viste que eso era un problema grave para el conductismo, porque lo obligaba a definir cada estado mental con ayuda de otros y nunca terminaba. Esta clase muestra cómo el funcionalismo convierte ese defecto en una virtud: no define los estados uno por uno, sino todos a la vez, como las piezas de un sistema.

## 2. Lectura 1: Aristóteles, *Acerca del alma*

**Contexto.** Aristóteles escribió *Acerca del alma* hacia el 350 antes de nuestra era. La palabra griega psyché, que traducimos por "alma", no tenía el sentido religioso que adquirió después: significaba aquello por lo que un ser está vivo. Por eso una planta tiene alma, en el sentido de que se nutre y crece, y un animal tiene un alma más rica, porque además siente y se mueve. El libro II empieza con un intento de dar una definición general del alma, y lo que Aristóteles propone es que el alma no es un cuerpo ni una cosa dentro del cuerpo, sino su forma: lo que hace que un cuerpo organizado sea un ser vivo de cierta clase y pueda hacer lo que hace.

Hay dos términos que conviene tener presentes. Aristóteles distingue en cada cosa la **materia**, aquello de lo que está hecha, y la **forma**, lo que la hace ser lo que es. Además distingue la **potencia**, la capacidad de llegar a ser o hacer algo, del **acto**, su realización. Y distingue dos grados de acto: tener una capacidad lista para usarse, como quien sabe griego aunque esté dormido, y ejercerla, como quien está leyendo griego. El alma, dice, es acto en el primer sentido.

El primer fragmento es del libro I, donde Aristóteles explica por qué el estudio del alma pertenece a la ciencia natural. Los otros son del capítulo 1 del libro II, casi completo. Los números entre corchetes son las páginas de la edición de Bekker, con las que se cita siempre a Aristóteles.

> Las afecciones del alma, como la ira, la mansedumbre, el miedo, la compasión, la audacia, y también la alegría, el amor y el odio, parecen darse todas con el cuerpo: cuando se producen, el cuerpo padece algo a la vez. [...] Si esto es así, es evidente que las afecciones son formas que están en la materia. Por eso las definiciones tendrán que ser de este tipo: la ira es un cierto movimiento de un cuerpo de tal clase, o de una parte o de una capacidad suya, causado por tal cosa y en vista de tal otra. [...] Pero el estudioso de la naturaleza y el dialéctico definirían de manera distinta cada una de estas afecciones; por ejemplo, qué es la ira. Uno dirá que es el deseo de devolver el agravio, o algo así; el otro, que es la ebullición de la sangre y del calor que rodean el corazón. De estos, uno da la materia; el otro, la forma y la definición.
>
> — Aristóteles, *Acerca del alma*, I, 1 [403a16–b2] (traducción propia)

> Llamamos sustancia a uno de los géneros de lo que es, y en varios sentidos: en uno, como materia, que por sí misma no es algo determinado; en otro, como forma y especie, por la cual se dice ya que algo es algo determinado; y en un tercero, como lo compuesto de ambas. La materia es potencia, y la forma es acto [entelécheia]; y esto en dos sentidos: uno como el saber, otro como el ejercer el saber. [...]
>
> De los cuerpos naturales, unos tienen vida y otros no; y llamamos vida a nutrirse, crecer y decaer por sí mismo. Así que todo cuerpo natural que participa de la vida será sustancia, y sustancia en el sentido de compuesto. Pero, puesto que es un cuerpo de tal clase, es decir, que tiene vida, el cuerpo no puede ser el alma, porque el cuerpo no es algo que se dice de un sujeto, sino que más bien es sujeto y materia. Por lo tanto, el alma tiene que ser sustancia en el sentido de forma de un cuerpo natural que tiene vida en potencia. [...] Por eso el alma es el acto primero de un cuerpo natural que tiene vida en potencia. Y un cuerpo así es el que está organizado [organikón, provisto de órganos]. [...]
>
> Por eso no hay que preguntar si el alma y el cuerpo son una sola cosa, como tampoco si lo son la cera y la figura, ni en general la materia de cada cosa y aquello de lo que es materia.
>
> — *Acerca del alma*, II, 1 [412a6–b9]

> Supongamos que alguno de los instrumentos fuera un cuerpo natural, por ejemplo, un hacha. Lo que es ser hacha sería su sustancia, y eso sería su alma; si se le quitara, ya no sería un hacha, salvo de nombre. Pero de hecho es un hacha, porque el alma no es lo que es ser y la definición de un cuerpo así, sino de un cuerpo natural de tal clase que tiene en sí mismo el principio de su movimiento y de su reposo.
>
> Hay que mirar también lo dicho en las partes. Si el ojo fuera un animal, su alma sería la vista, porque esta es la sustancia del ojo según su definición. El ojo es la materia de la vista; si esta le falta, ya no es un ojo, salvo de nombre, como el ojo de piedra de una estatua o el ojo pintado. [...] Lo que la parte es respecto de la parte, eso es la facultad entera de sentir respecto del cuerpo entero que siente. [...]
>
> Así como el ojo es la pupila y la vista, así, en el otro caso, el animal es el alma y el cuerpo. Que el alma no es separable del cuerpo, o al menos algunas de sus partes, si es que tiene partes, no es dudoso, porque el acto de algunas de ellas es el acto de las partes mismas del cuerpo. [...] Además, no está claro si el alma es el acto del cuerpo como el navegante lo es del barco.
>
> — *Acerca del alma*, II, 1 [412b10–413a9]

Y una frase del capítulo siguiente que resume la posición:

> Por eso tienen razón quienes piensan que el alma no existe sin un cuerpo, pero que no es un cuerpo: no es cuerpo, sino algo del cuerpo.
>
> — *Acerca del alma*, II, 2 [414a19–21]

**Preguntas guía.**

1. En el primer fragmento hay dos definiciones de la ira. Escríbelas una al lado de la otra. ¿Cuál de las dos podría aplicarse a un ser sin sangre ni corazón?
2. ¿Qué quiere decir que un hacha sin su capacidad de cortar solo sería hacha "de nombre"? ¿Qué le falta al ojo de una estatua para ser un ojo?
3. Aristóteles compara la pregunta "¿son una sola cosa el alma y el cuerpo?" con la pregunta "¿son una sola cosa la cera y la figura?". ¿Por qué cree que la segunda pregunta está mal planteada? ¿Te convence la comparación?
4. ¿En qué se diferencian el hacha y el ojo, según el texto? ¿Por qué el hacha no tiene alma aunque tenga una función?
5. Al final, Aristóteles deja abierta la posibilidad de que el alma sea al cuerpo lo que el navegante es al barco. ¿Qué tendría de distinto esa relación respecto de la de la cera y la figura? ¿A qué teoría de la clase 01 se parece?

**Comentario.** El texto ofrece una salida al dilema que viste en las dos clases anteriores, aunque fue escrito dos mil años antes de que el dilema existiera. Descartes decía que el alma es una cosa distinta del cuerpo; el materialista dice que el alma, o la mente, es el cuerpo, o una parte de él. Aristóteles dice que las dos posiciones cometen el mismo error: tratan el alma como si fuera una cosa, para luego preguntar si es la misma cosa que el cuerpo o una cosa distinta. Para él, el alma es la forma del cuerpo vivo, y la forma no es una cosa más, sino la manera en que la materia está organizada para hacer lo que hace. La vista no es un objeto escondido en el ojo; es lo que el ojo hace cuando funciona. Por eso preguntar si el alma y el cuerpo son una sola cosa es como preguntar si la figura de un sello y la cera son una sola cosa: no son dos cosas, pero tampoco son la misma descripción.

La definición doble de la ira es casi un manifiesto funcionalista. El dialéctico, que aquí quiere decir el que analiza los conceptos, define la ira por su papel: el deseo de devolver el agravio. El estudioso de la naturaleza la define por lo que la realiza en el cuerpo: la sangre que hierve alrededor del corazón. Aristóteles dice que una definición completa necesita las dos, porque la ira es una forma en una materia. Pero el detalle interesante es que la primera definición es independiente de la segunda: si existiera un ser que deseara devolver el agravio con otro tipo de cuerpo, la definición del dialéctico le seguiría valiendo. Eso es exactamente lo que el funcionalismo moderno llama realización múltiple.

En 1992, Hilary Putnam, el fundador del funcionalismo, y Martha Nussbaum publicaron un ensayo en el que defendían que la filosofía de la mente de Aristóteles era, en lo esencial, funcionalista, y que por eso seguía siendo una opción viva. Myles Burnyeat les respondió en el mismo volumen con un argumento que conviene conocer: la materia de Aristóteles no es neutral. Para él, la carne y el ojo vivos son materia que ya está, por así decirlo, cargada de capacidad de sentir; la percepción ocurre cuando el ojo "recibe la forma" del color, sin ningún proceso fisiológico que la medie. En la física moderna, en cambio, la materia es la misma en un ojo, en una piedra y en un chip. Si Burnyeat tiene razón, el parecido entre Aristóteles y el funcionalismo es real en la estructura de la definición, pero se apoya en una idea de la materia que ya nadie acepta.

El hacha y el ojo marcan otra diferencia que volverá al final de la clase. El hacha tiene función, pero no alma, porque su función se la damos nosotros: no tiene en sí misma el principio de su movimiento. El ojo, en cambio, forma parte de un ser que se mueve y se conserva a sí mismo. Esa distinción, entre la función que algo tiene para otro y la función que tiene para sí, es la que reaparece cuando se pregunta si un programa tiene estados mentales o solo los simula.

## 3. Qué conserva y qué corrige el funcionalismo

El funcionalismo moderno nació a principios de los años sesenta, en artículos de Hilary Putnam que comparaban la mente con las máquinas de estados de la teoría de la computación. Su éxito se explica porque tomaba lo mejor de las dos teorías de la clase 02 y corregía su defecto principal.

Del conductismo conserva que los estados mentales se relacionan con entradas y salidas: el dolor tiene que ver con las lesiones y con las quejas. Pero, a diferencia del conductismo, admite estados internos reales que se causan entre sí. Para el conductista lógico, tener sed era estar dispuesto a beber; para el funcionalista, tener sed es estar en un estado interno que, junto con la creencia de que hay agua cerca, causa que bebas. Eso disuelve la objeción de la circularidad que viste en la clase 02: que la sed se defina en relación con creencias y deseos ya no es un problema, porque el funcionalista no define cada estado por separado, sino el sistema entero a la vez. Verás cómo se hace en la sección 10.

También disuelve la objeción del superespartano, el que siente dolor pero no lo manifiesta nunca. Para el conductista, eso era imposible: si el dolor es la disposición a quejarse, quien nunca se queja no tiene dolor. Para el funcionalista, el superespartano está en el estado que normalmente causa quejas, pero otro estado, su decisión de no mostrar nada, bloquea ese efecto. Las conexiones causales siguen ahí; simplemente hay otras que compiten con ellas.

De la teoría de la identidad conserva que los estados mentales son internos y causalmente eficaces: el dolor causa de verdad la queja, no es solo una manera de describirla. Pero no lo identifica con un tejido, sino con un papel, y eso le permite aceptar la realización múltiple: el dolor del pulpo y el nuestro pueden ser físicamente distintos y funcionalmente iguales. Del mismo modo que "ser una llave" no es "ser de latón", aunque muchas llaves sean de latón, "tener dolor" no sería "tener las fibras C activas", aunque en los humanos el dolor se realice en buena parte de esa manera.

Esa es la posición que Aristóteles anticipaba con la doble definición de la ira. El funcionalista diría que la definición del dialéctico, la del papel, es la que dice qué es la ira, y que la del estudioso de la naturaleza dice cómo se realiza la ira en los seres que tienen sangre y corazón. Las dos son verdaderas, pero responden a preguntas distintas.

## 4. Lectura 2: James, *Principios de psicología*, capítulo I

**Contexto.** William James publicó los *Principios de psicología* en 1890, después de doce años de trabajo. Eran dos volúmenes de casi mil cuatrocientas páginas y se convirtieron en el manual de referencia de la psicología en lengua inglesa. James era médico de formación, enseñaba en Harvard y había fundado uno de los primeros laboratorios de psicología experimental de Estados Unidos. En el primer capítulo intenta decir cuál es el objeto de la psicología, y para eso necesita un criterio que distinga lo mental de lo puramente mecánico. El criterio que propone no habla de lo que la mente es por dentro, sino de lo que hace.

> ¿Podemos decir con más precisión de qué manera la vida mental parece intervenir entre las impresiones que el exterior produce en el cuerpo y las reacciones con las que el cuerpo responde, a su vez, sobre el mundo exterior? Veamos algunos hechos.
>
> Si se esparcen limaduras de hierro sobre una mesa y se les acerca un imán, volarán por el aire cierta distancia y se pegarán a su superficie. Un salvaje que viera el fenómeno lo explicaría como el resultado de una atracción o de un amor entre el imán y las limaduras. Pero cúbranse los polos del imán con una tarjeta, y las limaduras se apretarán para siempre contra su superficie sin que se les ocurra nunca rodear sus bordes para entrar en contacto más directo con el objeto de su amor. Soplen burbujas con un tubo en el fondo de una cubeta de agua: subirán a la superficie y se mezclarán con el aire. [...] Pero si se invierte sobre la cubeta un frasco lleno de agua, subirán y se quedarán alojadas bajo su fondo, encerradas lejos del aire exterior, aunque una ligera desviación de su trayectoria al principio, o un nuevo descenso hacia el borde del frasco al encontrar impedido su camino hacia arriba, las habría liberado fácilmente.
>
> Si ahora pasamos de acciones como estas a las de los seres vivos, notamos una diferencia sorprendente. Romeo quiere a Julieta como las limaduras quieren al imán, y si no se interpone ningún obstáculo se dirige hacia ella en una línea tan recta como la de ellas. Pero Romeo y Julieta, si se levanta un muro entre ellos, no se quedan apretando tontamente la cara contra sus lados opuestos, como el imán y las limaduras con la tarjeta. Romeo encuentra pronto un camino indirecto, escalando el muro o de otro modo, para tocar directamente los labios de Julieta. En las limaduras el camino está fijo; que alcance o no el fin depende de accidentes. En el enamorado lo que está fijo es el fin; el camino puede modificarse indefinidamente.
>
> Supongamos una rana viva en la posición en que pusimos nuestras burbujas de aire, es decir, en el fondo de un frasco con agua. La falta de aire pronto le hará desear también volver a reunirse con la atmósfera, y tomará el camino más corto hacia su fin nadando derecho hacia arriba. Pero si se invierte sobre ella un frasco lleno de agua, no apretará perpetuamente la nariz contra su techo inflexible, como las burbujas, sino que explorará inquieta los alrededores hasta que, bajando de nuevo, descubra un camino alrededor del borde hacia la meta de sus deseos. ¡Otra vez el fin fijo y los medios variables!
>
> — William James, *Principios de psicología*, vol. 1, cap. I, pp. 6–7 (traducción propia)

> Con los agentes inteligentes, cambiar las condiciones cambia la actividad que despliegan, pero no el fin que alcanzan, porque aquí la idea del fin todavía no realizado colabora con las condiciones para determinar cuáles serán las actividades.
>
> La persecución de fines futuros y la elección de medios para alcanzarlos son, así, la marca y el criterio de la presencia de mentalidad en un fenómeno. Todos usamos esta prueba para distinguir entre un desempeño inteligente y uno mecánico. No atribuimos mentalidad a los palos y a las piedras, porque nunca parecen moverse para conseguir algo, sino siempre cuando se los empuja, y entonces con indiferencia y sin señal de elección. Por eso los llamamos sin dudar insensibles.
>
> — *Principios*, cap. I, p. 8

Después James discute un experimento muy citado en su época. Si a una rana a la que se le ha quitado el cerebro se le pone ácido en la rodilla derecha, el pie derecho se lo limpia. Si se le amputa ese pie, la rana muchas veces levanta el pie izquierdo para limpiarse:

> Pflüger y Lewes razonan a partir de hechos como estos de la siguiente manera. Si la primera reacción fuera resultado de un mero mecanismo, dicen; si la parte irritada de la piel disparara la pata derecha como el gatillo dispara su propio cañón de una escopeta, entonces amputar el pie derecho frustraría, en efecto, la limpieza, pero no haría moverse a la pata izquierda. [...] El gatillo derecho no hace ningún esfuerzo por disparar el cañón izquierdo si el derecho está descargado; ni una máquina eléctrica se inquieta nunca porque solo puede emitir chispas y no puede hacer dobladillos en las fundas de almohada como una máquina de coser.
>
> — *Principios*, cap. I, p. 9

**Preguntas guía.**

1. Formula con tus palabras el criterio de James. ¿Dice qué es la mente o cómo reconocerla?
2. ¿Por qué las limaduras y las burbujas no pasan la prueba, aunque también "tienden" hacia algo? ¿Qué tendrían que hacer para pasarla?
3. En el caso de la rana sin cerebro, ¿qué parte del razonamiento de Pflüger depende de que la pata izquierda haga algo distinto de lo que haría si le pusieran el ácido en la rodilla izquierda?
4. Piensa en un termostato que, si se descompone la calefacción, enciende una segunda caldera. ¿Pasa la prueba de James? ¿Y un programa de ajedrez que, si le bloquean una jugada, busca otra que gane?
5. James dice que la "idea del fin todavía no realizado" colabora con las condiciones. ¿Puede un funcionalista aceptar esa frase sin aceptar que el futuro causa el presente?

**Comentario.** James no es un funcionalista en el sentido técnico de la palabra: escribió antes de que existiera la teoría de la computación, y en otros capítulos del mismo libro defiende que la conciencia no se reduce a nada físico. Pero su criterio tiene la forma de una definición funcional. No pregunta de qué está hecha la rana ni qué siente, sino qué relación hay entre lo que le pasa y lo que hace. Y la relación que señala es muy precisa: en un sistema mental, el resultado se mantiene constante cuando cambian las condiciones, porque el sistema cambia de medios para conseguirlo. En un sistema mecánico simple pasa lo contrario: si cambias las condiciones, cambia el resultado.

La rana sin cerebro es, además, un caso de realización múltiple dentro de un solo organismo. La limpieza del ácido se realiza primero con la pata derecha y, cuando esa vía se corta, con la izquierda, con otros músculos y otros nervios. Si lo que define el estado es el fin y no el mecanismo, el estado sobrevive al cambio de mecanismo. Hoy diríamos que es un ejemplo de lo que en teoría de control se llama **equifinalidad**: alcanzar el mismo estado final por caminos distintos.

El criterio de James tiene dos problemas que el funcionalismo heredó. El primero es que es demasiado generoso: un misil que corrige su trayectoria para alcanzar un avión, o el termostato de la pregunta 4, cambian de medios para mantener un fin, y no parece que tengan mente. Algunos funcionalistas aceptan la consecuencia y dicen que la mentalidad viene en grados; otros añaden condiciones, como que el sistema tenga representaciones de su entorno. El segundo problema es el de la palabra "fin". Para que el criterio no sea circular, hay que decir qué significa que algo tenga un fin sin presuponer que tiene mente. Una respuesta, el **teleofuncionalismo** que desarrollaron en los años ochenta Ruth Millikan, William Lycan y David Papineau, apela a la evolución: la función de un órgano o de un estado es aquello para lo que fue seleccionado. Así, el corazón tiene la función de bombear sangre y no la de hacer ruido, aunque haga las dos cosas, porque los antepasados que bombeaban mejor sobrevivieron.

Por último, el pasaje sobre el gatillo y la máquina de coser es un buen ejemplo de lo que la clase 02 llamó disposiciones. James no dice que la rana tenga un deseo oculto, sino que su conducta varía de cierta manera cuando cambian las circunstancias. La diferencia con el conductismo es que James no se conforma con describir esa variación: la atribuye a algo interno, "la idea del fin", que colabora con las condiciones. Ese algo interno, que el conductismo rechazaba y que James no sabía describir, es lo que el funcionalismo va a describir como un estado de una máquina.

## 5. La tabla de máquina

Aristóteles y James describen la idea funcionalista con ejemplos; Putnam le dio una forma precisa con una herramienta que no existía en sus épocas: las máquinas de estados de la teoría de la computación. En un artículo de 1960, "Mentes y máquinas", Putnam señaló que entre los estados lógicos de una máquina de Turing y sus estados físicos hay la misma relación que entre los estados mentales y los cerebrales: un mismo estado lógico se puede realizar con relés, con tubos de vacío o con engranes, y para describir lo que la máquina hace basta la tabla, sin mencionar la física. En otro de 1967, publicado primero como "Predicados psicológicos" y conocido después como "La naturaleza de los estados mentales", convirtió la analogía en una hipótesis: tener una mente es realizar cierto tipo de tabla de máquina, y estar en un estado mental es estar en uno de sus estados.

Una **tabla de máquina** dice, para cada estado y cada entrada, a qué estado se pasa y qué salida se produce:

$$
\delta : S \times I \to S \times O
$$

donde S es el conjunto de estados, I el de entradas y O el de salidas. Putnam hablaba de autómatas probabilísticos, en los que la tabla no dice a qué estado se pasa, sino con qué probabilidad se pasa a cada uno; para entender la idea basta la versión determinista. Un ejemplo clásico de los manuales es una máquina expendedora. Un refresco cuesta 10 pesos y la máquina acepta monedas de 5 y de 10. Tiene dos estados: S0, cuando no lleva nada, y S5, cuando ya recibió 5.

- En S0, con una moneda de 5: pasa a S5 y no entrega nada.
- En S0, con una moneda de 10: se queda en S0 y entrega un refresco.
- En S5, con una moneda de 5: vuelve a S0 y entrega un refresco.
- En S5, con una moneda de 10: vuelve a S0 y entrega un refresco y 5 de cambio.

Lo importante es que S5 no se define por ser un engrane o un voltaje, sino por su lugar en la tabla: es el estado que una moneda de 5 produce desde S0 y que hace que la siguiente moneda de 5 dé un refresco. Esa definición tiene los tres ingredientes de una definición funcional del dolor: menciona entradas (las monedas), salidas (el refresco y el cambio) y otros estados (S0). Y, como en el caso del dolor, los estados se definen juntos: S0 es el estado al que se vuelve después de entregar un refresco, y S5 es el estado al que se llega desde S0 con una moneda de 5. Ninguno de los dos se puede definir sin el otro, pero los dos quedan perfectamente determinados por la tabla completa.

Para el funcionalismo de máquina, tener una mente es realizar una tabla de este tipo, enormemente más grande. Putnam no pensaba que la tabla de un cerebro humano se pudiera escribir; su punto era que, si existe, es lo que hay que conocer para saber qué estados mentales tiene un organismo, y que dos organismos con la misma tabla tienen los mismos estados mentales aunque estén hechos de cosas distintas.

## 6. Ejemplo a mano: la tabla como circuito

Codifica el estado con un bit s, que vale 1 en S5, y la moneda con un bit c, que vale 1 si es de 10. Mirando la tabla:

- Hay refresco cuando c vale 1 o s vale 1: es un O lógico.
- Hay cambio cuando c y s valen 1: es un Y lógico.
- El siguiente estado es S5 solo si la máquina estaba en S0 y entró una moneda de 5: ni c ni s.

Cada una de esas compuertas se puede hacer con una neurona de umbral, la que propusieron Warren McCulloch y Walter Pitts en 1943, que se activa cuando la suma ponderada de sus entradas alcanza un umbral θ:

$$
y = H\left( \sum_i w_i x_i - \theta \right)
$$

donde H vale 1 si su argumento es mayor o igual que cero y 0 si no. Con pesos 1 y 1, el umbral 0.5 da el O lógico y el umbral 1.5 da el Y. Con pesos −1 y −1 y umbral −0.5, la neurona se activa solo cuando ambas entradas valen cero.

Haz la cuenta para el O. Si c = 0 y s = 0, la suma es 0, que no alcanza 0.5, y la salida es 0. Si una de las dos vale 1, la suma es 1, que sí alcanza 0.5. Si las dos valen 1, la suma es 2, que también. Para el Y, solo la suma 2 alcanza el umbral 1.5. La misma tabla, entonces, se puede leer como una lista de reglas, como un circuito de compuertas y como una pequeña red de neuronas. Las tres descripciones son de la misma organización.

## 7. Ejemplo en Python sin dependencias

El programa realiza la misma máquina de cuatro maneras: como diccionario, como tres neuronas de umbral, como una alcancía que suma dinero y como una tabla gigante que guarda la respuesta para cada historia completa de monedas, al estilo de la máquina de Block que viste en la clase 02.

```python
from itertools import product

# Tabla de máquina: un refresco cuesta 10 y la máquina acepta monedas de 5 y 10.
# Estados: "S0" (no lleva nada) y "S5" (lleva 5).
# Salidas: "nada", "refresco" o "refresco + 5".

# Realización A: un diccionario que es la tabla misma.
TABLA = {
    ("S0", 5): ("S5", "nada"),
    ("S0", 10): ("S0", "refresco"),
    ("S5", 5): ("S0", "refresco"),
    ("S5", 10): ("S0", "refresco + 5"),
}
def maquina_tabla(monedas):
    estado, salidas, visitados = "S0", [], {"S0"}
    for m in monedas:
        estado, salida = TABLA[(estado, m)]
        salidas.append(salida)
        visitados.add(estado)
    return salidas, len(visitados)

# Realización B: neuronas de umbral con un bit de memoria.
def neurona(pesos, umbral, entradas):
    return int(sum(w * x for w, x in zip(pesos, entradas)) >= umbral)

def maquina_neuronas(monedas):
    s, salidas, visitados = 0, [], {0}      # s = 1 si lleva 5
    for m in monedas:
        c = 1 if m == 10 else 0                  # c = 1 si la moneda es de 10
        refresco = neurona((1, 1), 0.5, (c, s))  # O lógico
        cambio = neurona((1, 1), 1.5, (c, s))    # Y lógico
        s = neurona((-1, -1), -0.5, (c, s))      # ni c ni s
        salidas.append("nada" if not refresco else
                       "refresco + 5" if cambio else "refresco")
        visitados.add(s)
    return salidas, len(visitados)

# Realización C: un contador de dinero, como una alcancía.
def maquina_alcancia(monedas):
    total, salidas, visitados = 0, [], {0}
    for m in monedas:
        total += m
        if total >= 10:
            salidas.append("refresco" if total == 10 else "refresco + 5")
            total = 0
        else:
            salidas.append("nada")
        visitados.add(total)
    return salidas, len(visitados)

# Realización D: una tabla gigante indexada por la historia completa.
def construir_tabla_historias(largo):
    t = {}
    for n in range(1, largo + 1):
        for historia in product([5, 10], repeat=n):
            t[historia] = maquina_tabla(historia)[0][-1]
    return t
HISTORIAS = construir_tabla_historias(8)
def maquina_historias(monedas):
    salidas = [HISTORIAS[tuple(monedas[:i + 1])] for i in range(len(monedas))]
    return salidas, len(monedas) + 1

# Mismo comportamiento en todas las secuencias de hasta 8 monedas.
secuencias = [list(p) for n in range(1, 9) for p in product([5, 10], repeat=n)]
iguales = all(
    maquina_tabla(s)[0] == maquina_neuronas(s)[0]
    == maquina_alcancia(s)[0] == maquina_historias(s)[0]
    for s in secuencias)
print("secuencias probadas:", len(secuencias), "; mismas salidas:", iguales)

ejemplo = [5, 5, 10, 5, 10]
print("ejemplo", ejemplo, "->", maquina_tabla(ejemplo)[0])

# Cuántos estados internos distintos usa cada una en la secuencia más larga.
larga = [5, 10, 5, 5, 5, 10, 10, 5]
for nombre, f in [("tabla", maquina_tabla), ("neuronas", maquina_neuronas),
                  ("alcancía", maquina_alcancia), ("historias", maquina_historias)]:
    print(f"{nombre}: {f(larga)[1]} estados")
print("entradas de la tabla de historias:", len(HISTORIAS))

# Salida:
# secuencias probadas: 510 ; mismas salidas: True
# ejemplo [5, 5, 10, 5, 10] -> ['nada', 'refresco', 'refresco', 'nada', 'refresco + 5']
# tabla: 2 estados
# neuronas: 2 estados
# alcancía: 2 estados
# historias: 9 estados
# entradas de la tabla de historias: 510
```

Las cuatro realizaciones dan las mismas salidas en las 510 secuencias de hasta ocho monedas. Las tres primeras, además, comparten la organización: usan dos estados internos que se corresponden uno a uno, S0 con s = 0 y con un total de 0, S5 con s = 1 y con un total de 5, y en las tres esos estados se transforman igual ante cada moneda. Son **funcionalmente isomorfas**: para el funcionalista, están en los mismos estados aunque estén hechas de cosas diferentes. Un diccionario, tres neuronas y una suma de dinero no se parecen físicamente en nada, pero, descritos a la altura de la tabla, son la misma máquina.

La cuarta tiene la misma conducta, pero no esa organización: su estado interno es la historia completa, que crece con cada moneda, y para cubrir historias de hasta ocho monedas necesita 510 entradas. Esto muestra en pequeño la diferencia entre el funcionalismo y el conductismo. El conductismo solo mira entradas y salidas, y para él las cuatro máquinas son idénticas. El funcionalismo exige además una estructura de estados internos y transiciones, y por eso puede negar que la máquina de Block piense aunque converse como una persona.

Fíjate también en lo que pasa más allá de lo que se probó. La tabla de historias solo sabe responder a secuencias de hasta ocho monedas; ante una novena, el diccionario no tiene la entrada y el programa falla. Las otras tres funcionan para secuencias de cualquier largo, porque su organización captura la regla y no solo los casos vistos. Esa es una manera concreta de entender por qué la organización interna importa: dos sistemas que coinciden en todo lo que has observado pueden separarse en cuanto aparece algo nuevo.

## 8. Lectura 3: Hobbes, *Leviatán*, capítulo V, "De la razón y la ciencia"

**Contexto.** En la clase 02 leíste el capítulo I del *Leviatán*, donde Hobbes dice que la sensación no es más que movimiento. En los capítulos siguientes construye, sobre esa base, una explicación de la imaginación, del lenguaje y del razonamiento. El capítulo V empieza con una tesis que, trescientos años después, el filósofo John Haugeland llamó la del "abuelo de la inteligencia artificial": razonar es calcular. Para Hobbes, los nombres son marcas que ponemos a nuestros pensamientos, y razonar es combinar esas marcas según reglas, del mismo modo que un aritmético combina números.

> Cuando un hombre "razona", no hace otra cosa que concebir una suma total a partir de la "adición" de partes, o concebir un resto a partir de la "sustracción" de una suma a otra; lo cual, si se hace con palabras, es concebir la consecuencia que va de los nombres de todas las partes al nombre del todo, o de los nombres del todo y de una parte al nombre de la otra parte. [...] Estas operaciones no son propias solo de los números, sino de toda clase de cosas que se pueden sumar y restar unas de otras. Porque así como los aritméticos enseñan a sumar y restar en los "números", los geómetras enseñan lo mismo en las "líneas", las "figuras", sólidas y planas, [...] y los lógicos enseñan lo mismo en las "consecuencias de las palabras", sumando dos "nombres" para hacer una "afirmación", dos "afirmaciones" para hacer un "silogismo", y "muchos silogismos" para hacer una "demostración". [...] En suma, en cualquier materia en que haya lugar para la "adición" y la "sustracción", hay también lugar para la "razón"; y donde estas no tienen lugar, la "razón" no tiene nada que hacer.
>
> De todo lo cual podemos definir, es decir, determinar, qué es lo que se quiere decir con la palabra "razón" cuando la contamos entre las facultades de la mente. Porque la "razón", en este sentido, no es sino "cálculo", es decir, sumar y restar las consecuencias de los nombres generales convenidos para "marcar" y "significar" nuestros pensamientos; digo "marcar" cuando calculamos para nosotros mismos, y "significar" cuando demostramos o hacemos aprobar nuestros cálculos a otros hombres.
>
> — Hobbes, *Leviatán*, V, párrafos 1 y 2 (traducción propia)

> Y así como en la aritmética los hombres sin práctica tienen que equivocarse, y los maestros mismos pueden equivocarse a menudo y sacar mal las cuentas, así también en cualquier otra materia de razonamiento los hombres más capaces, más atentos y más ejercitados pueden engañarse e inferir conclusiones falsas. No porque la razón misma no sea siempre recta razón, como la aritmética es un arte cierto e infalible, sino porque la razón de ningún hombre, ni la de ningún número de hombres, produce la certeza; del mismo modo que una cuenta no está bien hecha porque muchos hombres la hayan aprobado unánimemente.
>
> — *Leviatán*, V, párrafo 3

> Cuando un hombre calcula sin usar palabras, lo que puede hacerse en cosas particulares, como cuando a la vista de una cosa conjeturamos qué es probable que la haya precedido o qué es probable que la siga, si lo que pensó que probablemente seguiría no sigue, o lo que pensó que probablemente la había precedido no la precedió, eso se llama "error", al que están sujetos aun los hombres más prudentes. Pero cuando razonamos con palabras de significado general y caemos en una inferencia general que es falsa, aunque comúnmente se la llame "error", es en realidad un "absurdo", o un discurso sin sentido. [...] Y las palabras con las que no concebimos nada más que el sonido son las que llamamos "absurdas", "insignificantes" y "sin sentido". Y por eso, si un hombre me hablara de un "cuadrángulo redondo", o de "accidentes del pan en el queso", o de "sustancias inmateriales", [...] no diría que está en un error, sino que sus palabras no tienen significado, es decir, que son absurdas.
>
> — *Leviatán*, V, párrafo 5

**Preguntas guía.**

1. Hobbes dice que la multiplicación y la división son "lo mismo" que sumar y restar. ¿En qué sentido es eso verdad? ¿Qué te dice sobre su idea de que todas las operaciones de la razón se reducen a unas pocas?
2. ¿Qué diferencia hay entre "marcar" y "significar" nuestros pensamientos? ¿Cuál de las dos funciones de los nombres es privada y cuál pública?
3. Hobbes distingue el "error" del "absurdo". Escribe un ejemplo propio de cada uno. ¿Cuál de los dos podría detectarse solo mirando la forma de las palabras, sin saber nada del mundo?
4. ¿Por qué crees que "sustancias inmateriales" aparece en la lista de absurdos? Relaciónalo con la clase 01.
5. Si razonar es combinar marcas según reglas, ¿qué tendría que pasar para que una máquina razonara? ¿Bastaría con que combinara las marcas, o haría falta además que las marcas significaran algo para ella?

**Comentario.** Lo que Hobbes propone es una definición funcional de la razón: la razón no se identifica por el material del que está hecha, sino por las operaciones que realiza. Y esas operaciones no dependen de qué se sume y qué se reste: números, líneas, palabras, pactos y leyes caben en el mismo esquema. Esa indiferencia respecto de la materia es la misma que tiene la tabla de máquina de la sección 5, que no dice si los estados son engranes o voltajes. Por eso Hobbes es un antecedente de la versión del funcionalismo que dominó la ciencia cognitiva en los años setenta y ochenta, la **teoría computacional de la mente**: pensar es manipular símbolos según reglas que atienden a su forma.

Jerry Fodor desarrolló esa idea con su hipótesis del "lenguaje del pensamiento": las creencias y los deseos serían relaciones con frases de un código interno, y el razonamiento, una transformación de esas frases que respeta su estructura, como hace una demostración lógica. La analogía con Hobbes es estrecha, porque los dos tratan el pensamiento como una combinación de marcas. Pero hay una diferencia que conviene ver: Hobbes cree que las marcas son palabras de un idioma, y que por eso los niños no razonan hasta que hablan; Fodor cree que el código interno es anterior a cualquier idioma, y que aprender a hablar es traducir a él.

La distinción entre error y absurdo es también muy moderna. Un error, para Hobbes, es una predicción que no se cumple: es un fallo en la relación entre el pensamiento y el mundo. Un absurdo es una combinación de palabras que no puede ser verdadera por su forma misma, como "cuadrángulo redondo". Los absurdos, por tanto, se pueden detectar sin mirar el mundo, solo examinando cómo se combinan las marcas. Esa es, en germen, la distinción entre la sintaxis, que trata de cómo se combinan los signos, y la semántica, que trata de su relación con aquello a lo que se refieren. La pregunta 5 apunta al problema que esa distinción deja abierto, y que en el módulo 03 se convertirá en el argumento de la habitación china de John Searle: un sistema puede manejar perfectamente la sintaxis de unos signos sin que esos signos signifiquen nada para él.

Por último, el párrafo 3 tiene una idea que se suele pasar por alto: la razón es "recta" e "infalible" como lo es la aritmética, pero ningún razonador concreto lo es. La aritmética no se equivoca; la gente que suma sí. Es la misma distinción que hará el funcionalismo entre la tabla de máquina y su realización física: la tabla es un objeto abstracto que no falla, mientras que cualquier máquina real que la realiza puede descomponerse. En la sección 13 verás que esa distinción crea un problema: si la tabla es abstracta, ¿qué hace falta para que una cosa física la realice de verdad?

## 9. Lectura 4: Lovelace, notas a la "Descripción de la máquina analítica"

**Contexto.** Charles Babbage diseñó en la década de 1830 la máquina analítica, una calculadora mecánica de propósito general que nunca llegó a construir. Tenía una unidad de cálculo, que él llamaba el molino, una memoria, que llamaba el almacén, y se programaba con tarjetas perforadas como las que usaba el telar de Jacquard para tejer dibujos en la tela. En 1842, el ingeniero italiano Luigi Federico Menabrea publicó en francés una descripción de la máquina, y al año siguiente Ada Lovelace, hija del poeta Byron y alumna del matemático Augustus De Morgan, la tradujo al inglés y le añadió unas notas, de la A a la G, que ocupaban más del doble que el artículo original. En la nota G aparece el programa para calcular los números de Bernoulli que suele considerarse el primer programa publicado. Los pasajes que siguen son de las notas A y G.

> Estas tarjetas, sin embargo, no tienen nada que ver con la regulación de los datos numéricos particulares. Solo determinan las operaciones que se van a efectuar, operaciones que pueden realizarse, por supuesto, sobre una variedad infinita de valores numéricos particulares. [...]
>
> Quizá convenga explicar que por la palabra operación entendemos cualquier proceso que altera la relación mutua de dos o más cosas, sea cual sea esa relación. Esta es la definición más general, y abarcaría todos los temas del universo. [...] Pero la ciencia de las operaciones, derivada sobre todo de las matemáticas, es una ciencia por derecho propio, y tiene su propia verdad y su propio valor abstractos, así como la lógica tiene su verdad y su valor propios, con independencia de los temas a los que podamos aplicar sus razonamientos y procedimientos.
>
> — Ada Lovelace, nota A (traducción propia)

> El mecanismo de operaciones puede incluso ponerse en marcha con independencia de cualquier objeto sobre el que operar (aunque, por supuesto, entonces no podría obtenerse ningún resultado). Además, podría actuar sobre otras cosas que no fueran números, si se encontraran objetos cuyas relaciones fundamentales mutuas pudieran expresarse con las de la ciencia abstracta de las operaciones, y que fueran también susceptibles de adaptarse a la acción de la notación y del mecanismo de operaciones de la máquina. Si, por ejemplo, las relaciones fundamentales entre los sonidos de distinta altura en la ciencia de la armonía y de la composición musical admitieran esa expresión y esas adaptaciones, la máquina podría componer piezas de música elaboradas y científicas de cualquier grado de complejidad o extensión.
>
> [...] Podemos decir con toda propiedad que la máquina analítica teje patrones algebraicos así como el telar de Jacquard teje flores y hojas.
>
> [...] Al permitir que un mecanismo combine símbolos generales en sucesiones de variedad y extensión ilimitadas, se establece un vínculo entre las operaciones de la materia y los procesos mentales abstractos de la rama más abstracta de la ciencia matemática.
>
> — Lovelace, nota A

> La máquina analítica no tiene pretensión alguna de originar nada. Puede hacer cualquier cosa que sepamos ordenarle que haga. Puede seguir un análisis, pero no tiene ningún poder de anticipar relaciones o verdades analíticas. Su función es ayudarnos a poner a nuestro alcance lo que ya conocemos.
>
> — Lovelace, nota G

**Preguntas guía.**

1. Lovelace separa las tarjetas que determinan las operaciones de los datos sobre los que se opera. ¿A qué parte de una computadora actual corresponde cada cosa?
2. ¿Qué condición pone Lovelace para que la máquina pueda operar sobre algo que no sean números, como la música? Formúlala con tus palabras.
3. Compara la "ciencia de las operaciones" de Lovelace con la razón como cálculo de Hobbes. ¿En qué se parecen? ¿Qué agrega Lovelace?
4. ¿Qué quiere decir que la máquina "no tiene pretensión alguna de originar nada"? ¿Es una afirmación sobre lo que la máquina hace o sobre lo que nosotros sabemos de antemano?
5. ¿Es compatible decir que la máquina puede componer música con decir que no puede originar nada? Busca una lectura del texto en la que las dos afirmaciones sean coherentes.

**Comentario.** La nota A contiene, con más de un siglo de anticipación, la idea que el funcionalismo llama **independencia del sustrato**, pero aplicada en una dirección distinta de la habitual. El funcionalista dice que la misma organización puede realizarse en materiales distintos: el dolor en neuronas o en silicio. Lovelace dice algo complementario: la misma máquina puede operar sobre contenidos distintos, números o notas musicales, siempre que las relaciones entre esos contenidos se puedan expresar con las operaciones de la máquina. En los dos casos, lo que importa son las relaciones, no aquello entre lo que se dan. La condición que pone es precisa: no basta con que la música exista; hace falta que sus relaciones fundamentales se puedan traducir a la "ciencia de las operaciones". Es exactamente lo que hoy llamamos codificar un problema para que una computadora lo resuelva.

La frase sobre el vínculo "entre las operaciones de la materia y los procesos mentales abstractos" muestra que Lovelace veía con claridad lo que estaba en juego. Si una máquina de engranes puede hacer lo que hace un matemático cuando desarrolla una fórmula, entonces al menos una parte de lo que llamamos pensar es una sucesión de operaciones que no depende de estar hecha de neuronas. Eso es la tesis de Hobbes, pero con una máquina diseñada para demostrarlo.

La nota G pone el límite. En 1950, Alan Turing dedicó una sección de su artículo sobre las máquinas que piensan a lo que llamó "la objeción de Lady Lovelace", y respondió con dos argumentos. El primero es que las máquinas nos sorprenden constantemente, porque no podemos prever todas las consecuencias de lo que les ordenamos. El segundo, más importante, es que una máquina puede aprender, y que una máquina que aprende hace cosas que nadie le ordenó en detalle. Fíjate en que Lovelace no dice que la máquina no pueda producir algo nuevo para nosotros, sino que no puede anticipar verdades que no estén ya contenidas en el análisis que le dimos. Por eso las dos afirmaciones de la pregunta 5 son compatibles: la máquina podría componer música de cualquier complejidad si alguien hubiera formulado las reglas de la armonía, pero las reglas no las inventaría ella.

La discusión sigue abierta con los sistemas de aprendizaje automático actuales. Un modelo entrenado con millones de partituras compone música que nadie le dictó nota por nota; ¿origina algo, o solo pone a nuestro alcance lo que ya estaba en los datos? La respuesta depende de qué entendamos por originar, y esa es una pregunta sobre la mente tanto como sobre las máquinas.

## 10. Cómo se define un sistema entero a la vez: el método de Ramsey y Lewis

En la sección 1 quedó pendiente una deuda: si el dolor se define por sus relaciones con creencias y deseos, y las creencias y los deseos por sus relaciones con el dolor y con otros estados, ¿no es circular la definición? La respuesta funcionalista más precisa es de David Lewis, que en 1970 y 1972 adaptó a la filosofía de la mente un método que el lógico Frank Ramsey había inventado en los años veinte para los términos teóricos de la física.

La idea es esta. Escribe primero, en una sola frase larga, todo lo que la teoría dice de los estados que quieres definir. Llámala T. Para la máquina expendedora, T sería la conjunción de las cuatro reglas:

- desde S0, una moneda de 5 lleva a S5 sin entregar nada;
- desde S0, una moneda de 10 deja la máquina en S0 y entrega un refresco;
- desde S5, una moneda de 5 lleva a S0 y entrega un refresco;
- desde S5, una moneda de 10 lleva a S0 y entrega un refresco y 5 de cambio.

Ahora sustituye cada nombre de estado por una variable y di que existen estados que cumplen esas relaciones. Eso es la **oración de Ramsey** de la teoría:

$$
\exists x \, \exists y \; T(x, y)
$$

que se lee: "hay dos estados, x e y, tales que desde x una moneda de 5 lleva a y sin entregar nada, desde x una moneda de 10 deja el sistema en x y entrega un refresco", y así con las cuatro reglas. Fíjate en que la oración ya no menciona S0 ni S5: solo menciona monedas, refrescos y cambio, que son las entradas y las salidas. Con ella se puede definir cada estado sin circularidad:

$$
\text{el sistema está en } S5 \iff \exists x \, \exists y \, \big[\, T(x, y) \land \text{el sistema está en } y \,\big]
$$

Lo mismo vale para la mente. Lewis proponía tomar como T el conjunto de lugares comunes de la psicología popular: que las lesiones suelen causar dolor, que el dolor suele causar el deseo de que pare, que quien desea algo y cree que cierta acción lo conseguirá tiende a realizarla, y miles de frases parecidas. Si en T aparecen n términos mentales, se sustituyen todos por variables:

$$
\exists x_1 \, \exists x_2 \ldots \exists x_n \; T(x_1, x_2, \ldots, x_n)
$$

y tener dolor es estar en el estado que ocupa el lugar de la variable correspondiente al dolor en una realización de esa oración. La circularidad desaparece porque la definición no presupone ningún término mental: todos han sido sustituidos por variables, y lo único que queda son las relaciones entre ellos y con las entradas y salidas, que se describen sin vocabulario psicológico.

## 11. Tres funcionalismos y dos maneras de entender el estado

Con las piezas anteriores se pueden distinguir las variantes principales del funcionalismo. La diferencia entre ellas está en de dónde sale la teoría T.

- **Funcionalismo de máquina:** T es una tabla de máquina, como la de la sección 5 pero con probabilidades. Es la versión original de Putnam. Su problema es que una tabla de máquina describe al sistema entero en un solo estado a la vez, y nuestra vida mental parece estar hecha de muchos estados simultáneos: puedes tener dolor de cabeza, creer que es martes y desear un café al mismo tiempo.
- **Psicofuncionalismo:** T es la mejor teoría que dé la psicología científica. Si la ciencia cognitiva descubre que la memoria de trabajo guarda unos pocos elementos y los pierde en pocos segundos si no se repasan, eso forma parte de lo que es la memoria de trabajo, aunque nadie lo supiera antes. Es la posición de Jerry Fodor y Zenon Pylyshyn; el nombre se lo puso Ned Block.
- **Funcionalismo analítico:** T es la psicología popular, lo que cualquier hablante sabe sobre la mente por el solo hecho de dominar los conceptos. Es la versión de David Lewis y David Armstrong, y tiene la ventaja de explicar cómo podemos entender la palabra "dolor" sin saber neurociencia.

Hay además una distinción que cruza a las tres y que cambia la respuesta a la pregunta de la clase 02. Cuando decimos que el dolor es "el estado que ocupa el papel del dolor", ¿es el dolor el papel, o lo que lo ocupa?

- Para Putnam y la mayoría de los funcionalistas, el dolor es **el papel**: una propiedad de segundo orden, la propiedad de estar en algún estado que cumple tales relaciones. Entonces el pulpo y tú tienen la misma propiedad, el dolor, aunque la realicen con estados físicos distintos. Esta versión acepta la realización múltiple de lleno.
- Para Lewis y Armstrong, el dolor es **el ocupante**: el estado físico que, de hecho, cumple el papel. Como en los humanos ese estado es, digamos, una actividad de ciertas neuronas, el dolor humano es esa actividad, y el funcionalismo termina en una teoría de la identidad. La realización múltiple se acepta en otra forma: "dolor" designa una cosa en los humanos y otra en los pulpos, del mismo modo que "el campeón del torneo" designa a una persona este año y a otra el siguiente. Es la respuesta de las identidades locales que viste al final de la clase 02.

La diferencia no es de palabras. Si el dolor es el papel, surge una pregunta difícil: ¿qué causa la queja, el papel o el estado físico que lo ocupa? Parece que el estado físico basta para causarla, y entonces el papel no añade nada. Jaegwon Kim convirtió esa sospecha en el **argumento de la exclusión causal**, que verás con detalle en el módulo 03. Si el dolor es el ocupante, ese problema desaparece, pero se pierde la idea de que el pulpo y tú tienen exactamente lo mismo.

## 12. Por qué hace pensable la inteligencia artificial

Si la mente es una organización funcional, no importa si la realiza carbono o silicio; importa qué estados hay y cómo se transforman. Esta tesis, llamada **independencia del sustrato**, es la base filosófica de la ciencia cognitiva clásica y de buena parte de la inteligencia artificial: si se reproduce la organización correcta, se reproduce la mente. Las cuatro lecturas de esta clase la anticipan cada una a su manera. Aristóteles separa la definición del papel de la definición de la materia; James reconoce la mente por los fines que persigue, no por el tejido que la produce; Hobbes reduce la razón a operaciones que valen para cualquier materia; y Lovelace dice que una máquina de engranes puede operar sobre cualquier cosa cuyas relaciones se puedan expresar en el lenguaje de las operaciones.

El funcionalismo convierte esas intuiciones en una tesis precisa con una consecuencia muy fuerte: si una computadora realizara la tabla correcta, no simularía una mente, tendría una. A esta tesis Searle la llamó, para atacarla, **inteligencia artificial fuerte**, en contraste con la débil, que solo afirma que las computadoras son buenas herramientas para estudiar la mente. El módulo 02 desarrolla la idea con las máquinas de Turing y la hipótesis de los sistemas de símbolos; el módulo 03 presenta los argumentos en contra.

Conviene notar que el funcionalismo no implica que las computadoras actuales tengan mente, ni siquiera que vayan a tenerla. Implica algo condicional: si tienen la organización correcta, la tienen. Toda la discusión se desplaza entonces a qué organización es la correcta, y ahí los funcionalistas no están de acuerdo. Para el funcionalismo analítico, basta con que el sistema cumpla los lugares comunes de la psicología popular; para el psicofuncionalismo, tiene que parecerse a nosotros en los detalles que la ciencia cognitiva considere importantes, como la arquitectura de la memoria o los errores típicos de razonamiento.

## 13. Objeciones, paso a paso

Las objeciones más importantes al funcionalismo no dicen que falle para las creencias o los deseos, sino que falla para la conciencia, o que la noción de realizar una tabla es demasiado barata. Esta sección las reconstruye con la forma de premisas y conclusión que usaste en la clase 02.

### Los qualia invertidos

La idea es antigua: John Locke ya se preguntaba, en 1690, si la idea que una violeta produce en una persona podría ser la que una caléndula produce en otra, sin que nadie pudiera notarlo nunca, porque las dos llamarían "morado" a lo mismo. En su versión moderna, se imagina a alguien cuya experiencia del rojo es como tu experiencia del verde, y al revés, pero que nombra los colores, los distingue y reacciona ante ellos exactamente como tú. La palabra técnica para el carácter de una experiencia, cómo se siente verla o tenerla, es **qualia**.

- P1. Si el funcionalismo es verdadero, dos sistemas funcionalmente idénticos tienen las mismas experiencias.
- P2. Es posible que dos sistemas funcionalmente idénticos tengan experiencias de color invertidas.
- P3. Dos sistemas con experiencias de color invertidas no tienen las mismas experiencias.
- C. Por lo tanto, el funcionalismo es falso.

El argumento es válido, así que la discusión está en las premisas, sobre todo en P2. Sydney Shoemaker defendió en los años setenta y ochenta una posición intermedia: aceptaba que la inversión fuera posible, pero sostenía que el funcionalismo podía al menos definir cuándo dos experiencias son cualitativamente iguales o distintas, aunque no qué carácter tiene cada una. Otros autores atacaron P2 directamente con datos de la ciencia del color. El espacio de los colores no es simétrico: el amarillo más puro es mucho más claro que el azul más puro, hay más matices distinguibles entre unos colores que entre otros, y el rojo y el verde no ocupan posiciones equivalentes. Si inviertes el rojo y el verde, la persona invertida encontraría, por ejemplo, que el color de las hojas tiene relaciones de claridad y de semejanza distintas de las que tú encuentras, y eso se notaría en su conducta. El filósofo Clyde Hardin desarrolló este argumento con detalle. La respuesta del defensor de P2 es que basta con imaginar una criatura con un espacio de colores simétrico, y entonces la discusión pasa a ser si lo concebible es posible, un tema que verás con el argumento de los zombis en el módulo 03.

### La nación china

En 1978, Ned Block publicó "Problemas del funcionalismo", donde propuso el experimento mental más citado contra la teoría. Imagina que la población de China, más de mil millones de personas, se organiza para realizar la tabla de máquina de tu cerebro durante una hora. Cada persona tiene un radio y unas instrucciones: si recibe tal señal, envía tal otra a tales personas. Unos satélites muestran en el cielo cuál es el estado actual del sistema, y el sistema está conectado a un cuerpo artificial que recibe las entradas de los sentidos y produce los movimientos.

- P1. Si el funcionalismo es verdadero, cualquier sistema que realice la misma organización funcional que un cerebro con dolor tiene dolor.
- P2. La nación china, organizada así, realiza la misma organización funcional que un cerebro con dolor.
- P3. La nación china, como un todo, no tiene dolor.
- C. Por lo tanto, el funcionalismo es falso.

P2 se acepta por construcción. La discusión está en P3, que no es una premisa demostrada, sino una intuición muy extendida: parece absurdo que un país entero sienta dolor. Los funcionalistas responden de varias maneras. Una es que la intuición no es fiable, porque el sistema es demasiado grande y lento para que podamos imaginarlo bien, y también un cerebro parecería una colección de células sin experiencia si lo miráramos desde dentro de una neurona. Otra es aceptar la conclusión con valentía: si la nación china realizara de verdad la organización completa, tendría dolor, y nuestra incredulidad es un prejuicio a favor de lo pequeño y lo húmedo. Block replica que el argumento no depende del tamaño: lo que nos falta es ver cómo las relaciones entre las partes producirían una experiencia, y esa dificultad parece la misma a cualquier escala.

### El dilema entre liberalismo y chovinismo

En el mismo artículo, Block formuló un dilema que afecta a todas las versiones del funcionalismo. Toda teoría de la mente tiene que trazar una línea entre los sistemas que tienen mente y los que no, y puede equivocarse de dos maneras: siendo **liberal**, si atribuye mente a sistemas que no la tienen, o **chovinista**, si se la niega a sistemas que sí la tienen. La teoría de la identidad era chovinista: le negaba el dolor al pulpo. El conductismo era liberal: se lo concedía a la máquina de Block.

- P1. Si el funcionalismo describe la organización de manera abstracta, como una tabla de máquina, entonces la realizan sistemas que intuitivamente no tienen mente, como la nación china. Es liberal.
- P2. Si el funcionalismo describe la organización con detalle, como el psicofuncionalismo con los datos de la psicología humana, entonces la tabla incluye rasgos propios de los humanos y excluye a seres con mente pero organizados de otra manera, como unos marcianos que pensaran y sintieran con otra arquitectura. Es chovinista.
- P3. Entre esos dos extremos no hay un nivel de descripción que evite los dos defectos.
- C. Por lo tanto, el funcionalismo es liberal o es chovinista.

El dilema es el mismo que la clase 02 planteó para la identidad y el conductismo, pero ahora dentro del funcionalismo: según lo fino que sea el grano de la tabla, se cae de un lado o del otro. La respuesta más común es negar P3, y decir que el nivel correcto existe aunque todavía no lo conozcamos. David Lewis, en un artículo de 1980 titulado "Dolor loco y dolor marciano", propuso una solución distinta: un estado es dolor para una población si ocupa el papel del dolor en los miembros típicos de esa población. Así, un marciano con otra arquitectura tiene dolor si en los marcianos ese estado cumple el papel, y un humano con un trastorno raro puede tener dolor aunque en él el estado no cause las conductas habituales, porque en los humanos típicos sí las causa.

### El problema de la implementación

La última objeción es la más técnica y, para quien viene de computación, quizá la más interesante. En el apéndice de su libro de 1988, *Representación y realidad*, Putnam, que para entonces había abandonado el funcionalismo, demostró algo inquietante: cualquier sistema físico abierto, como una piedra, realiza cualquier autómata finito durante cualquier intervalo de tiempo. La idea de la prueba es sencilla. Una piedra pasa por una sucesión de estados físicos distintos, porque las moléculas se mueven y la temperatura cambia. Si el autómata, durante el intervalo, pasa por los estados A, B, A, C, basta agrupar los estados físicos de la piedra en conjuntos y llamar "A" al conjunto de los estados que tuvo en los momentos 1 y 3, "B" al del momento 2, y así. La piedra "pasó" por A, B, A, C. Searle hizo una observación parecida: con una descripción suficientemente complicada, la pared de su oficina implementaría un procesador de textos.

- P1. Si el funcionalismo es verdadero, tener una mente es realizar cierta tabla de máquina.
- P2. Cualquier sistema físico suficientemente complejo realiza cualquier tabla de máquina, con la correspondencia adecuada entre sus estados físicos y los estados de la tabla.
- C. Por lo tanto, si el funcionalismo es verdadero, cualquier sistema físico complejo tiene cualquier mente, lo cual es absurdo.

La respuesta estándar ataca P2, y la formuló con detalle David Chalmers en 1996. La correspondencia de Putnam solo reproduce la secuencia de estados que de hecho ocurrió. Pero una tabla de máquina dice mucho más: dice qué habría pasado con otras entradas. La máquina expendedora no solo pasa de S0 a S5 con la moneda de 5 que de hecho entró; también pasaría a S0 con un refresco si hubiera entrado una de 10. Para realizar una tabla, un sistema tiene que tener una estructura causal que respete todas esas condiciones, las que ocurrieron y las que no, y la piedra no la tiene: si la empujas de otra manera, sus estados no se reorganizan como manda la tabla. Chalmers propuso además describir los estados de la tabla como combinaciones de muchas variables, en lugar de un solo estado global, lo que hace la condición todavía más exigente. Así, realizar una tabla es caro, no barato, y el funcionalismo se salva, aunque a cambio de depender de nociones causales y contrafácticas que hay que precisar.

## 14. Por qué importa para la computación

El funcionalismo es, quizá sin saberlo, la filosofía de quien diseña sistemas. Un programa se define por su especificación y puede correr en cualquier máquina que la cumpla; un protocolo de red se define por los mensajes que se intercambian y no por los cables; una interfaz se define por lo que promete, no por cómo se implementa. Cuando una ingeniera dice que dos implementaciones son "equivalentes", está usando la noción de isomorfismo funcional.

La comparación entre la tabla de historias y las otras tres realizaciones es también una lección de ingeniería: dos sistemas con la misma conducta observada pueden diferir enormemente en memoria, en capacidad de generalizar y en cómo se comportan ante algo nuevo. Y el problema de la implementación tiene una versión práctica: cuando un equipo de investigación dice que una red neuronal "implementa" cierto algoritmo, por ejemplo una búsqueda o una suma con acarreo, tiene que mostrar que la correspondencia entre las activaciones y los pasos del algoritmo se mantiene también en las entradas que no ha visto, y que si se interviene sobre esas activaciones el resultado cambia como el algoritmo predice. Es la respuesta de Chalmers, convertida en un método de laboratorio.

## 15. Ejercicios

1. Agrega a la máquina monedas de 2 pesos, con el mismo precio de 10. ¿Cuántos estados necesita la tabla mínima?
2. Comprueba a mano la neurona que calcula el siguiente estado: escribe sus cuatro casos de entrada y su salida.
3. Escribe una quinta realización de la máquina original que no use números ni bits: por ejemplo, con una lista que guarda una moneda pendiente. Compruébala con el mismo examen.
4. ¿Por qué la tabla de historias no es funcionalmente isomorfa a la tabla de dos estados, si da las mismas salidas?
5. Escribe, a la manera de Aristóteles, las dos definiciones de la sed: la del papel y la de la materia. ¿Cuál de las dos usarías para decidir si un pulpo tiene sed?
6. Aplica el criterio de James a tres casos: un termostato con una caldera de respaldo, un programa de ajedrez y un ratón en un laberinto. Ordénalos según qué tan claramente pasan la prueba y justifica el orden.
7. Da un ejemplo de "error" y uno de "absurdo" en el sentido de Hobbes, tomados de la programación. Pista: piensa en qué detecta el compilador y qué solo detectan las pruebas.
8. Escribe la oración de Ramsey de una máquina con tres estados que cuenta monedas de 5 y entrega un refresco al llegar a 15. Define con ella el estado "lleva 10".
9. Formula el dilema entre liberalismo y chovinismo para un sistema concreto: un modelo de lenguaje que conversa como una persona. ¿De qué lado caería una versión abstracta del funcionalismo? ¿Y una psicofuncionalista?
10. Explica con tus palabras por qué la piedra de Putnam no realiza la tabla de la máquina expendedora, aunque se pueda establecer una correspondencia entre sus estados y la secuencia S0, S5, S0.

## 16. Respuestas razonadas

1. Con monedas de 2, 5 y 10, lo que importa es cuánto lleva acumulado la máquina antes de llegar a 10: puede llevar 0, 2, 4, 5, 6, 7, 8 o 9, porque las combinaciones de 2 y 5 alcanzan todos esos totales. Son ocho estados. Si se exige que nunca acepte de más, la tabla cambia; vale la pena discutir el diseño.
2. Con pesos −1 y −1 y umbral −0.5: si c y s valen 0, la suma es 0, que alcanza el umbral, y la salida es 1. En los otros tres casos la suma es −1 o −2 y la salida es 0. Solo se pasa a S5 desde S0 con una moneda de 5.
3. Una opción: una lista vacía representa S0; al recibir 5 con la lista vacía, se agrega un elemento y no se entrega nada; en cualquier otro caso se vacía la lista y se entrega lo que dicta la tabla. Debe dar True en las 510 secuencias y usar dos estados.
4. Porque el isomorfismo funcional exige una correspondencia entre estados que respete las transiciones. La tabla de historias tiene un estado distinto para cada historia, y muchas historias diferentes, como 5 y 10 o 10 sola, llevan al mismo estado de la máquina de dos estados. Hay una función que lleva cada historia al estado S0 o S5, pero no es uno a uno: la tabla de historias distingue lo que la máquina no distingue.
5. La del papel: la sed es el deseo de beber que suele causar la falta de agua en el cuerpo y que, junto con la creencia de que hay agua cerca, lleva a buscarla y beberla. La de la materia: la sed es la activación de las neuronas que detectan la concentración de sales en la sangre y de las regiones que producen el impulso de beber. Para el pulpo usarías la del papel, porque la de la materia está escrita para un cerebro de mamífero; lo que harías es buscar en el pulpo un estado que cumpla esas relaciones.
6. Un orden razonable: el ratón primero, porque cambia de camino ante obstáculos nuevos que nadie previó; el programa de ajedrez después, porque busca otra jugada que gane cuando una está bloqueada, aunque su fin, ganar, se lo dieron; el termostato al final, porque solo tiene un medio alternativo, previsto de antemano, y no explora. La discusión muestra que el criterio de James es gradual y que hay que precisar qué cuenta como "elegir medios".
7. Un absurdo es un error de tipos o de sintaxis, como sumar un número y una función en un lenguaje que no lo permite: el compilador lo detecta sin ejecutar nada, solo por la forma del código. Un error es un programa que compila pero predice mal, como una función que calcula mal un impuesto: solo lo detectas comparando su resultado con el mundo, con una prueba.
8. Llama T(x, y, z) a la conjunción de las reglas: desde x, una moneda de 5 lleva a y sin entregar nada; desde y, una moneda de 5 lleva a z sin entregar nada; desde z, una moneda de 5 lleva a x y entrega un refresco. La oración de Ramsey dice que existen x, y, z que cumplen T. "El sistema lleva 10" significa: existen x, y, z que cumplen T, y el sistema está en z.
9. Una versión abstracta, que solo pida las relaciones de entrada y salida de una conversación y algunos estados internos, tendería a atribuirle mente al modelo: sería liberal si el modelo no la tiene. Una versión psicofuncionalista, que exija la arquitectura de la memoria y de la percepción humanas, se la negaría casi con seguridad, porque el modelo está organizado de otra manera: sería chovinista si el modelo la tiene. El dilema obliga a decir qué rasgos de la organización importan, y no hay acuerdo.
10. La correspondencia solo cubre la secuencia de estados que de hecho ocurrió. Realizar la tabla exige además que, si hubiera entrado otra moneda, el sistema habría pasado al estado que la tabla indica. La piedra no tiene esa estructura: sus cambios no dependen de qué moneda entra, así que no respeta las transiciones que no ocurrieron. Una máquina real sí, porque su mecanismo responde de manera distinta a cada entrada.

## 17. Conexión con la investigación

El funcionalismo sigue siendo la posición mayoritaria en ciencia cognitiva, y la pregunta sobre qué cuenta como realizar un cómputo es hoy un área propia, la teoría de la implementación, con propuestas que exigen estructura causal y no solo una correspondencia de estados. Gualtiero Piccinini, por ejemplo, ha defendido una teoría "mecanicista" del cómputo, según la cual un sistema computa cuando tiene partes que manipulan vehículos según reglas, y esa función se le puede atribuir sin hablar de lo que los vehículos representan.

En neurociencia computacional, comparar modelos con cerebros mediante el análisis de similitud de representaciones es, en el fondo, preguntar si dos sistemas comparten organización funcional aunque estén hechos de cosas distintas: se mide qué estímulos el cerebro trata como parecidos y se compara con los que trata como parecidos una red neuronal. Y en la interpretabilidad de los modelos de lenguaje, cuando se dice que un conjunto de neuronas artificiales "implementa" una operación, se usan técnicas de intervención causal que son la versión experimental de la respuesta de Chalmers a la piedra de Putnam: no basta con que las activaciones se correspondan con los pasos del algoritmo; tiene que ocurrir que, al cambiarlas, el modelo se comporte como el algoritmo modificado.

Por último, el debate sobre si los sistemas de inteligencia artificial pueden tener estados con valor moral, como el dolor, se ha vuelto un tema de investigación seria. Algunos informes recientes proponen evaluar a los sistemas artificiales con indicadores tomados de las teorías científicas de la conciencia, y casi todos parten explícitamente de un supuesto funcionalista: que lo que importa es la organización y no el sustrato. Si el funcionalismo es falso, esa manera de evaluar no sirve.

## Recursos para profundizar

**Textos completos de las lecturas (gratuitos, dominio público)**

- [Aristóteles, *De Anima*, libro II, en Classics in the History of Psychology](https://psychclassics.yorku.ca/Aristotle/De-anima/de-anima2.htm) — el libro II completo en una traducción inglesa clásica (inglés). En español, la traducción de Tomás Calvo en la Biblioteca Clásica Gredos es la de referencia.
- [James, *The Principles of Psychology*, vol. 1, en Project Gutenberg](https://gutenberg.org/cache/epub/57628/pg57628-images.html) — el primer volumen completo; el capítulo I son diez páginas (inglés).
- [Hobbes, *Leviathan*, capítulo V, "Of Reason and Science", en Standard Ebooks](https://standardebooks.org/ebooks/thomas-hobbes/leviathan/text/chapter-5) — el capítulo completo (inglés).
- [Lovelace, notas a la descripción de la máquina analítica, en Classics in the History of Psychology](https://psychclassics.yorku.ca/Lovelace/lovelace.htm) — las siete notas completas, incluido el programa de la nota G (inglés).

**Panoramas y artículos (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Functionalism"](https://plato.stanford.edu/entries/functionalism/) — las variantes, el método de Ramsey y Lewis y las objeciones principales (inglés).
- [Stanford Encyclopedia of Philosophy, "Multiple Realizability"](https://plato.stanford.edu/entries/multiple-realizability/) — el argumento de Putnam y el debate actual (inglés).
- [Stanford Encyclopedia of Philosophy, "Inverted Qualia"](https://plato.stanford.edu/entries/qualia-inverted/) — la historia del espectro invertido, de Locke a Shoemaker y Hardin (inglés).
- [Stanford Encyclopedia of Philosophy, "Computation in Physical Systems"](https://plato.stanford.edu/archives/win2024/entries/computation-physicalsystems/) — el problema de la implementación, la piedra de Putnam y las respuestas causales (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — el paso del funcionalismo a la mente como cómputo, que abre el módulo 02 (inglés).

**Para leer completos los textos del siglo XX**

Los artículos de Putnam ("Mentes y máquinas", 1960, y "La naturaleza de los estados mentales", 1967), Lewis ("Identificaciones psicofísicas y teóricas", 1972, y "Dolor loco y dolor marciano", 1980), Block ("Problemas del funcionalismo", 1978) y Shoemaker están reunidos en las antologías de filosofía de la mente, por ejemplo la de David Chalmers, *Philosophy of Mind: Classical and Contemporary Readings* (Oxford University Press). El ensayo de Putnam y Nussbaum sobre Aristóteles y la respuesta de Burnyeat están en *Essays on Aristotle's De Anima*, editado por Martha Nussbaum y Amélie Rorty (Oxford University Press, 1992).

**Libro comercial opcional**

- [Kim, *Philosophy of Mind*](https://www.routledge.com/Philosophy-of-Mind/Kim/p/book/9780813344584) — los capítulos sobre funcionalismo y sobre la exclusión causal (inglés).
