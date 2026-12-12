---
title: "01 · Máquinas de Turing y la tesis de Church y Turing"
layout: default
nav_order: 1
permalink: /mente-computo/maquinas-de-turing/
parent: "02 · La mente como cómputo"
---
# 01 · Máquinas de Turing y la tesis de Church y Turing

**Duración sugerida:** 3 a 4 horas, repartidas en dos o tres sesiones. Casi la mitad del tiempo es lectura de fuentes.

**Requisitos previos:** el módulo 01, sobre todo la clase de funcionalismo, con su tabla de máquina y las lecturas de Hobbes y de Lovelace.

**Herramientas:** papel y lápiz para anotar las lecturas y seguir las máquinas a mano; Python recomendado.

## Cómo leer esta clase

El módulo 01 terminó con una tesis: un estado mental es lo que es por el papel que cumple dentro de un sistema, no por la materia que lo realiza. Este módulo da el paso siguiente, el que convirtió el funcionalismo en un programa de investigación: si los estados mentales son estados de un sistema organizado, quizá la organización que importa es la de un **cómputo**, y la mente es lo que hace un programa que corre en el cerebro. Para evaluar esa idea hace falta saber con precisión qué es un cómputo, y esa precisión la dio Alan Turing en 1936 con la máquina que lleva su nombre.

La máquina de Turing es una definición matemática, pero no salió de la nada. Es la respuesta a una pregunta que la filosofía llevaba trescientos años haciéndose: ¿se puede reducir el razonamiento a un procedimiento mecánico? Por eso esta clase empieza con cuatro lecturas de autores que se hicieron esa pregunta antes de que existieran las computadoras. La primera es de Thomas Hobbes, que en 1655 escribió que razonar es sumar y restar ideas. La segunda reúne tres fragmentos de Gottfried Wilhelm Leibniz, que construyó una calculadora y soñó con un lenguaje en el que las disputas filosóficas se resolverían haciendo cuentas. La tercera es el primer párrafo de las leyes del pensamiento de George Boole, que en 1854 convirtió la lógica en álgebra. La cuarta es de Charles Babbage, que diseñó la primera computadora de propósito general y explicó cómo una máquina finita podía hacer cálculos de extensión ilimitada. Todas son de dominio público y las traducciones al español son propias: la de Leibniz, desde el latín; la de Hobbes, desde la versión inglesa de 1656 que él mismo revisó; las de Boole y Babbage, desde el inglés original.

A Hobbes y a Ada Lovelace ya los leíste en la clase 03 del módulo 01. Aquí aparecen otros textos suyos, o se los menciona para conectar, pero no se repiten los fragmentos. Los autores del siglo XX que todavía no son de dominio público, como Turing, Alonzo Church, Kurt Gödel, Robin Gandy, John Lucas y Roger Penrose, aparecen resumidos con cuidado y sin citas largas; al final están las referencias para leerlos completos.

Como en el módulo anterior, cada lectura va precedida de una nota de **contexto** y seguida de **preguntas guía** y de un **comentario**. Lo más útil es leer el fragmento, responder las preguntas por escrito y solo después leer el comentario. Los corchetes dentro de una cita marcan aclaraciones mías; los puntos suspensivos entre corchetes, texto omitido.

## Qué aprenderás

- Reconocer en Hobbes, Leibniz, Boole y Babbage las piezas que Turing reunió: el razonamiento como cálculo, el lenguaje simbólico, la lógica como álgebra, la separación entre programa y datos y el salto condicional.
- Reconstruir el análisis de Turing del "computador humano" y explicar por qué cada restricción de la máquina corresponde a un límite de una persona que calcula con lápiz y papel.
- Definir una máquina de Turing y seguir su ejecución a mano, paso por paso.
- Programar en Python un simulador y una máquina que suma 1 a un número binario.
- Explicar qué afirma la tesis de Church y Turing, qué no afirma, y en qué se distingue de la tesis de que todo lo que hace una máquina física es computable.
- Reconstruir el argumento de que el problema de la detención no tiene solución mecánica.
- Encontrar por búsqueda exhaustiva el castor afanoso de dos estados y entender por qué esa búsqueda no se puede generalizar.
- Evaluar el argumento de Lucas y Penrose, que usa el teorema de Gödel para concluir que la mente no es una máquina.

## 1. Intuición: un empleado con lápiz y reglas

Hasta mediados del siglo XX, la palabra inglesa computer no designaba una máquina sino una persona. Los observatorios astronómicos, las oficinas de seguros y los ejércitos empleaban a decenas de "computadores", muchas veces mujeres, que pasaban el día haciendo cuentas siguiendo instrucciones escritas. Sus jefes dividían un cálculo largo en pasos tan simples que no hacía falta entender para qué servían: multiplica la columna 3 por la 7, apunta el resultado en la columna 12, si es negativo pasa a la hoja B. Lo que se pedía a esos empleados no era ingenio sino exactitud.

En 1936, Alan Turing quiso precisar una idea que los matemáticos usaban sin definir: la de un procedimiento **efectivo**, uno que se puede seguir sin ingenio, solo obedeciendo reglas. Su punto de partida fue justamente una persona que calcula con lápiz y papel. Esa persona mira unos pocos símbolos a la vez, recuerda en qué parte del procedimiento va, escribe o borra un símbolo y desplaza la atención un poco. Turing redujo cada uno de esos rasgos a su mínimo y obtuvo una máquina.

Lo notable del punto de partida es que ya es una idea sobre la mente: la máquina de Turing se diseñó como modelo de lo que hace una persona cuando calcula. La pregunta de este módulo es si se puede invertir la dirección, y decir que lo que hace una mente en general es calcular. Las lecturas que siguen muestran que esa pregunta tiene una historia larga, y que la respuesta afirmativa se fue armando por piezas: primero la idea de que razonar es una especie de cuenta, después la de un lenguaje en el que esa cuenta se pudiera escribir, después la de un álgebra que la gobernara, y por último la de una máquina que la ejecutara.

## 2. Lectura 1: Hobbes, *Elementos de filosofía*, primera sección, *Sobre el cuerpo*, capítulo I

**Contexto.** En la clase 03 del módulo 01 leíste el capítulo V del *Leviatán*, de 1651, donde Hobbes dice que la razón no es más que cálculo con las palabras. Cuatro años después, en 1655, publicó en latín la primera parte de su sistema filosófico, *De Corpore*, y al año siguiente apareció una traducción inglesa que él mismo revisó. La primera parte del libro se titula "Cómputo o lógica", y el título ya es una tesis: la lógica, el arte de razonar bien, es una forma de computar. El fragmento que sigue es del capítulo I, artículos 2 y 3. Lo nuevo respecto del *Leviatán* es que aquí Hobbes sostiene que se puede razonar **sin palabras**: sumamos y restamos ideas en silencio, antes de tener nombres para ellas.

> 2. La filosofía es el conocimiento de los efectos o apariencias que adquirimos por un razonamiento correcto a partir del conocimiento que tenemos primero de sus causas o de su generación; y, a la inversa, de las causas o generaciones que pueden existir, a partir de conocer primero sus efectos.
>
> Para entender mejor esta definición, hay que considerar, primero, que aunque la sensación y la memoria de las cosas, que son comunes al hombre y a todos los seres vivos, sean conocimiento, no son filosofía, porque nos las da directamente la naturaleza y no se adquieren por razonamiento.
>
> En segundo lugar, puesto que la experiencia no es más que memoria, y la prudencia, o previsión del tiempo futuro, no es más que la expectativa de cosas como las que ya hemos experimentado, tampoco la prudencia debe tenerse por filosofía.
>
> Por razonamiento entiendo cómputo. Y computar es o bien reunir la suma de muchas cosas que se añaden unas a otras, o bien saber qué queda cuando se quita una cosa de otra. Razonar, por lo tanto, es lo mismo que sumar y restar; y si alguien añade la multiplicación y la división, no me opondré, puesto que la multiplicación no es más que la suma de iguales entre sí, y la división no es más que la resta de iguales, tantas veces como sea posible. De modo que todo razonamiento se reduce a estas dos operaciones de la mente: la suma y la resta.
>
> 3. Pero es necesario que haga comprensible con un ejemplo o dos cómo sumamos y restamos con el razonamiento de nuestra mente, en nuestros pensamientos silenciosos, sin usar palabras. Si un hombre ve algo a lo lejos y de manera oscura, aunque todavía no se le hubiera dado nombre a ninguna cosa, tendrá de todos modos la misma idea de esa cosa por la que ahora, al ponerle un nombre, la llamamos cuerpo. Después, cuando al acercarse ve que esa misma cosa está ahora en un lugar y luego en otro, tendrá de ella una idea nueva, a saber, aquella por la que ahora llamamos animada a una cosa así. En tercer lugar, cuando, más cerca todavía, percibe la figura, oye la voz y ve otras cosas que son signos de una mente racional, tiene una tercera idea, aunque todavía no tenga nombre, a saber, aquella por la que ahora llamamos racional a algo. Por último, cuando al mirarla de lleno y con claridad concibe todo lo que ha visto como una sola cosa, la idea que tiene ahora está compuesta de sus ideas anteriores, que se juntan en la mente en el mismo orden en que estos tres nombres simples, cuerpo, animado, racional, se componen en el discurso en este único nombre: cuerpo-animado-racional, u hombre. Del mismo modo, de las distintas concepciones de cuatro lados, igualdad de los lados y ángulos rectos se compone la concepción de un cuadrado. [...]
>
> A la inversa, quien ve a un hombre de pie cerca de él concibe la idea completa de ese hombre; y si, mientras el hombre se aleja, lo sigue solo con los ojos, perderá la idea de aquellas cosas que eran signos de que era racional, mientras que la idea de cuerpo animado sigue todavía ante sus ojos; de modo que la idea de racional se resta de la idea completa de hombre, es decir, de cuerpo-animado-racional, y queda la de cuerpo animado; y un rato después, a mayor distancia, se perderá la idea de animado y quedará solo la de cuerpo; de modo que al final, cuando ya no se puede ver nada, la idea entera desaparece de la vista. Por estos ejemplos, creo, queda bastante claro qué es el razonamiento interno de la mente sin palabras.
>
> No hay que pensar, por lo tanto, que el cómputo, es decir, el razonamiento, solo tiene lugar en los números, como si el hombre se distinguiera de los demás seres vivos solo por la facultad de contar, que se dice que fue la opinión de Pitágoras; porque la magnitud, el cuerpo, el movimiento, el tiempo, los grados de una cualidad, la acción, la concepción, la proporción, el discurso y los nombres, en los que consisten todas las clases de filosofía, admiten la suma y la resta. Y de las cosas que sumamos o restamos, es decir, que ponemos en una cuenta, se dice que las consideramos, en griego logízesthai, lengua en la que syllogízesthai significa también computar, razonar o calcular.
>
> — Hobbes, *Elementos de filosofía. Sobre el cuerpo*, parte I, capítulo I, artículos 2 y 3 (traducción propia desde la versión inglesa de 1656)

**Preguntas guía.**

1. Hobbes excluye de la filosofía la sensación, la memoria y la prudencia. ¿Qué tienen en común esas tres cosas, y qué tiene el razonamiento que ellas no tienen?
2. En el ejemplo del hombre que se acerca, ¿qué se está "sumando"? ¿Qué propiedad tienen las ideas de cuerpo, animado y racional que permite combinarlas de esa manera?
3. En el ejemplo del hombre que se aleja, la resta ocurre sola, sin que la persona decida nada. ¿Es eso razonar, según la definición del artículo 2? ¿Por qué crees que Hobbes lo usa como ejemplo?
4. Compara este texto con el del *Leviatán* que leíste en el módulo 01. Allí, la razón trabajaba con nombres; aquí, con ideas sin nombre. ¿Qué gana y qué pierde Hobbes con el cambio?
5. ¿Qué tendría que ser una idea para que se la pudiera sumar y restar como Hobbes propone? Piensa en si "rojo" o "dolor" se dejan descomponer así.

**Comentario.** El texto tiene dos ideas que conviene separar. La primera es la que da título a la parte I del libro: razonar es computar. Hobbes no está diciendo que razonar se parezca a hacer cuentas; está dando una definición, y la definición es tan amplia como la lista del último párrafo. Todo lo que admite composición y descomposición, sean magnitudes, movimientos o nombres, admite razonamiento. Eso convierte la pregunta de qué es pensar en la pregunta de qué operaciones se pueden hacer con ciertas piezas, y esa conversión es el primer paso de la teoría computacional de la mente.

La segunda idea es más discutible y más interesante: hay un razonamiento sin palabras, que opera directamente con ideas. El ejemplo del hombre que se acerca es un modelo de lo que hoy llamaríamos **composicionalidad**: una idea compleja se forma juntando ideas simples, y se puede volver a descomponer en ellas. La idea de hombre es la suma de cuerpo, animado y racional, como el nombre compuesto cuerpo-animado-racional se forma juntando tres nombres. Lo que Hobbes da por supuesto es que las ideas tienen esa estructura de piezas que encajan. La pregunta 5 apunta al límite de ese supuesto: algunas ideas parecen simples y no se dejan descomponer en otras, y algunas, como la de un color, parecen tener propiedades que no se suman como las piezas de una definición.

El ejemplo del hombre que se aleja es todavía más revelador, porque en él la "resta" la hace la percepción, no la voluntad. Hobbes no distingue entre un proceso que la persona dirige, como sumar una columna, y uno que simplemente le ocurre, como perder de vista un detalle. Para él, los dos son cómputo. Esa falta de distinción será importante en la clase 03 de este módulo: Jerry Fodor sostendrá que buena parte del pensamiento es un cómputo que ocurre sin que nos demos cuenta, sobre representaciones que nunca formulamos en voz alta. Hobbes, en este punto, está más cerca de Fodor que del Hobbes del *Leviatán*.

Lo que falta en Hobbes es precisamente lo que aportará Turing: una explicación de **cómo** se hacen esas sumas y restas. Hobbes dice qué operaciones son, pero no qué mecanismo las ejecuta ni qué reglas las gobiernan. Sus ideas se suman "en la mente", y la mente queda como una caja que hace lo que hace. Las tres lecturas siguientes llenan esa caja por partes: Leibniz busca un lenguaje en el que las sumas se puedan escribir, Boole un álgebra que diga qué sumas son válidas, y Babbage una máquina que las ejecute sin entender nada.

## 3. Lectura 2: Leibniz, tres fragmentos sobre el cálculo del razonamiento

**Contexto.** Leibniz leyó a Hobbes de joven y tomó de él la idea de que razonar es calcular, pero la llevó mucho más lejos. En 1666, con veinte años, publicó una disertación sobre el arte combinatorio en la que proponía descomponer todos los conceptos en conceptos simples, como los números se descomponen en primos, y representar cada concepto complejo por la combinación de sus elementos. Durante el resto de su vida trabajó en dos proyectos ligados a esa idea: una **característica universal**, un sistema de signos en el que cada signo mostrara la composición del concepto que representa, y un **cálculo del razonamiento**, un conjunto de reglas para operar con esos signos. Al mismo tiempo diseñó y mandó construir una calculadora mecánica que sumaba, restaba, multiplicaba y dividía, y que presentó en la Royal Society de Londres en 1673.

Los tres fragmentos que siguen son breves y vienen de escritos distintos. El primero es de un texto de 1685 en el que describe su calculadora. El segundo, de un ensayo de hacia 1677 sobre la característica universal. El tercero, de un fragmento sin título que se suele citar por la página de la edición de Gerhardt, y es el más famoso de todos: el de las palabras "calculemos".

> Porque es indigno de hombres excelentes perder horas como esclavos en el trabajo de calcular, que podría confiarse con seguridad a cualquier otro si se usara una máquina.
>
> — Leibniz, "Máquina aritmética" (1685) (traducción propia del latín)

> [Una vez establecidos los números característicos de la mayoría de los conceptos,] el género humano tendrá una especie nueva de instrumento, que aumentará el poder de la mente mucho más de lo que los lentes ópticos fortalecen los ojos, y que superará a los microscopios y a los telescopios tanto como la razón supera a la vista.
>
> — Leibniz, "Sobre la característica universal" (hacia 1677)

> Hecho esto, cuando surjan controversias, no hará más falta una disputa entre dos filósofos que entre dos contadores. Bastará, en efecto, con tomar las plumas en la mano, sentarse ante los ábacos y decirse uno a otro (llamando a un amigo, si se quiere): calculemos.
>
> — Leibniz, *Escritos filosóficos*, edición de Gerhardt, vol. VII, p. 200

**Preguntas guía.**

1. En el primer fragmento, ¿qué se supone que es el trabajo de calcular, comparado con otras actividades intelectuales? ¿Qué te dice eso sobre lo que Leibniz pensaba que una máquina podía y no podía hacer?
2. El segundo fragmento compara la característica universal con el microscopio y el telescopio. ¿Qué tienen en común un instrumento óptico y un sistema de signos? ¿Qué "ve" uno que no vería sin el otro?
3. El tercer fragmento empieza con "Hecho esto". ¿Qué tendría que estar hecho antes para que dos filósofos pudieran resolver su disputa calculando?
4. Si una disputa se resuelve calculando, ¿qué pasa con los desacuerdos que no son sobre consecuencias lógicas sino sobre hechos? ¿Y sobre valores?
5. Compara a Leibniz con Hobbes. Los dos dicen que razonar es calcular. ¿Qué agrega Leibniz que Hobbes no tenía?

**Comentario.** Los tres fragmentos muestran una tensión que recorre toda la historia de la computación. En el primero, calcular es un trabajo de esclavos, mecánico y sin valor intelectual, del que conviene librar a los hombres excelentes. En el tercero, calcular es la manera de resolver las disputas más altas de la filosofía. Las dos cosas son coherentes solo si se acepta la tesis de fondo de Leibniz: que todo razonamiento correcto se puede reducir a pasos tan simples como los de una suma, y que lo difícil no es dar esos pasos sino encontrar el lenguaje adecuado para escribir el problema. Una vez encontrado ese lenguaje, la parte creativa ya está hecha, y el resto lo puede hacer un esclavo o una máquina.

Esa es la respuesta a la pregunta 3. Lo que tiene que estar "hecho" es la característica universal: un sistema de signos tan perfecto que la forma de cada signo muestre la composición del concepto, y que cualquier error de razonamiento se vea como un error de cuentas. Leibniz nunca terminó ese sistema, y probablemente no se puede terminar, porque no hay acuerdo sobre cuáles serían los conceptos simples de los que se componen todos los demás. Pero la idea de un lenguaje formal en el que el razonamiento se vuelve cálculo es la que, dos siglos después, desarrollaron Boole, Frege y Hilbert, y la que hace posible la lógica matemática.

La conexión con Turing es directa. A principios del siglo XX, David Hilbert planteó un programa que era, en parte, el sueño de Leibniz en términos precisos: formalizar las matemáticas en un lenguaje simbólico y encontrar un procedimiento mecánico que decidiera, para cualquier enunciado de ese lenguaje, si se sigue de los axiomas. En 1928, Hilbert y Wilhelm Ackermann llamaron a esta pregunta el Entscheidungsproblem, el problema de la decisión. Para responderla hacía falta saber qué es un procedimiento mecánico, y eso es lo que Turing definió en 1936. Su respuesta fue negativa: no existe un procedimiento así. El "calculemos" de Leibniz tiene un límite que se puede demostrar, y la sección 13 muestra cuál es.

La pregunta 4 apunta a otro límite, que no es matemático. Aun si la característica universal existiera, solo resolvería los desacuerdos sobre qué se sigue de qué. Dos personas que discrepan sobre un hecho no lo resuelven calculando, sino mirando; y dos que discrepan sobre lo que vale la pena tampoco parecen poder resolverlo así. Leibniz era consciente de esto y distinguía las verdades de razón, que se demuestran, de las verdades de hecho, que requieren experiencia. Pero su optimismo sobre el alcance del cálculo dejó una marca en la teoría computacional de la mente: la tendencia a pensar que la parte difícil de la inteligencia es la de razonar correctamente, cuando muchas veces lo difícil es saber qué hechos importan.

Hay un último detalle que vale la pena notar. Leibniz, el gran optimista del cálculo, es también el autor de uno de los argumentos más conocidos contra la idea de que una máquina pueda pensar: el del molino, en la *Monadología*, según el cual si entráramos en una máquina que piensa, agrandada al tamaño de un molino, solo veríamos piezas que se empujan y nunca una percepción. No hay contradicción: para Leibniz, el cálculo es una herramienta de la mente, no su naturaleza. Una máquina puede hacer los cálculos; percibir y entender son otra cosa. El módulo 03 vuelve sobre ese argumento.

## 4. Lectura 3: Boole, *Investigación de las leyes del pensamiento*, capítulo I

**Contexto.** George Boole fue un matemático inglés casi autodidacta, hijo de un zapatero, que llegó a ser profesor en Cork, en Irlanda. En 1847 publicó un folleto sobre el análisis matemático de la lógica, y en 1854 el libro completo, cuyo título entero es *Investigación de las leyes del pensamiento, en las que se fundan las teorías matemáticas de la lógica y de las probabilidades*. Lo que Boole hizo fue lo que Leibniz había soñado sin conseguirlo: escribir las reglas del razonamiento como ecuaciones de un álgebra. El fragmento que sigue es el primer párrafo del libro, en el que Boole dice qué se propone. Es breve, pero cada una de sus cláusulas anuncia un programa entero.

> El propósito del tratado que sigue es investigar las leyes fundamentales de aquellas operaciones de la mente por las que se lleva a cabo el razonamiento; darles expresión en el lenguaje simbólico de un cálculo, y sobre ese fundamento establecer la ciencia de la lógica y construir su método; hacer de ese método mismo la base de un método general para aplicar la doctrina matemática de las probabilidades; y, finalmente, reunir, a partir de los distintos elementos de verdad que salgan a la luz en el curso de estas investigaciones, algunos indicios probables acerca de la naturaleza y la constitución de la mente humana.
>
> — Boole, *Investigación de las leyes del pensamiento*, capítulo I, § 1 (traducción propia)

Para ver cómo se cumple ese programa basta con una de las ecuaciones del libro. Boole representa una clase de cosas, por ejemplo "los hombres", con una letra, x. El producto xy representa las cosas que están a la vez en las dos clases: si y son "los blancos", xy son "los hombres blancos". El 1 representa el universo de todo aquello de lo que se habla, y el 0, la clase vacía. Entonces 1 − x son las cosas que no son x. Ahora bien, tomar dos veces la misma clase no cambia nada: "los hombres que son hombres" son los hombres. Eso da la ecuación característica del álgebra de Boole, que no vale para los números en general:

$$
x^2 = x
$$

Boole hace notar que esa ecuación se puede reescribir así:

$$
x \, (1 - x) = 0
$$

y la lee como una ley del pensamiento: la clase de las cosas que son x y a la vez no son x está vacía. Es el principio de no contradicción de Aristóteles, obtenido como consecuencia de una ecuación. La lógica, que durante dos mil años había sido una colección de formas de silogismo que se aprendían de memoria, se convierte en un álgebra con la que se calcula.

**Preguntas guía.**

1. Boole dice que va a investigar "las leyes fundamentales de aquellas operaciones de la mente por las que se lleva a cabo el razonamiento". ¿Son esas leyes descripciones de cómo razonamos de hecho, o normas de cómo deberíamos razonar? Busca en el párrafo algún indicio de la respuesta.
2. La última cláusula promete "indicios" sobre la naturaleza de la mente. ¿Qué se podría aprender sobre la mente a partir de un álgebra de la lógica?
3. Comprueba con un ejemplo que x² = x es verdadera para clases y falsa para la mayoría de los números. ¿Para qué números sí es verdadera?
4. ¿Qué tiene que ver el principio de no contradicción con la ecuación x(1 − x) = 0? Explícalo en una frase sin símbolos.
5. Compara el programa de Boole con el de Leibniz. ¿Qué parte del sueño de Leibniz realiza Boole, y qué parte deja fuera?

**Comentario.** La pregunta 1 toca la ambigüedad más importante del libro. Boole llama a su obra una investigación de las leyes del pensamiento, como si fuera psicología, y en la última cláusula promete aprender algo sobre la constitución de la mente humana. Pero lo que desarrolla son las leyes del razonamiento **válido**, que muchas personas violan con frecuencia. Medio siglo después, Gottlob Frege criticó esa confusión con dureza y separó para siempre la lógica, que dice qué se sigue de qué, de la psicología, que dice cómo pensamos de hecho. La teoría computacional de la mente hereda la ambigüedad de Boole: cuando dice que pensar es computar, a veces quiere decir que el cerebro sigue reglas lógicas, lo cual es dudoso, y a veces que el cerebro realiza procesos que se pueden describir con reglas, sean lógicas o no, lo cual es mucho más plausible.

La respuesta a la pregunta 3 es que x² = x solo vale para x = 0 y x = 1. Por eso el álgebra de Boole se puede leer de dos maneras: como un álgebra de clases, donde las letras son conjuntos, o como un álgebra de valores de verdad, donde las letras solo pueden valer 0 o 1, falso o verdadero. Esa segunda lectura es la que importó para la computación. En 1937, Claude Shannon mostró en su tesis de maestría del MIT que los circuitos de relés eléctricos obedecen exactamente el álgebra de Boole: un relé está abierto o cerrado, dos relés en serie realizan el producto, dos en paralelo realizan la suma. Desde entonces, toda computadora digital es una realización física del álgebra que Boole presentó como una investigación de las leyes del pensamiento. Y seis años después, en 1943, Warren McCulloch y Walter Pitts propusieron que las neuronas, al dispararse o no dispararse, realizan también funciones de Boole, lo que cerraba el círculo: la misma álgebra describiría la lógica, las máquinas y el cerebro. Ya viste ese modelo de neurona en la clase 03 del módulo 01.

En cuanto a la pregunta 5, Boole realiza la parte del cálculo del razonamiento: da reglas precisas para operar con símbolos y obtener conclusiones válidas. Lo que deja fuera es la característica universal, el sistema de conceptos simples del que se compondrían todos los demás. Las letras de Boole pueden representar cualquier clase, y el álgebra no dice nada sobre cuáles son las clases fundamentales del mundo. Esa renuncia es, en el fondo, la razón de su éxito: un sistema que no pretende saber de qué hablan sus símbolos puede aplicarse a cualquier cosa. Es la misma indiferencia respecto del contenido que viste en Lovelace, y que la máquina de Turing llevará al extremo.

## 5. Lectura 4: Babbage, *Pasajes de la vida de un filósofo*, capítulo VIII

**Contexto.** En la clase 03 del módulo 01 leíste las notas de Ada Lovelace sobre la máquina analítica. Aquí habla su inventor. Charles Babbage, matemático de Cambridge, empezó en 1823 a construir una máquina de diferencias que calculaba tablas numéricas sin error humano, y hacia 1834 concibió algo mucho más ambicioso: una máquina que pudiera ejecutar cualquier secuencia de operaciones que se le indicara con tarjetas perforadas. Nunca la terminó, por falta de dinero y por las limitaciones de la mecánica de precisión de su época. En 1864, ya mayor y resentido con el gobierno británico, que había retirado su apoyo, publicó un libro de recuerdos con un capítulo dedicado a explicar la máquina al público.

El capítulo tiene tres partes que interesan aquí. En la primera, Babbage describe la estructura de la máquina con la analogía del telar de Jacquard. En la segunda, enfrenta un problema que parece insalvable: ¿cómo puede una máquina finita hacer cálculos de extensión ilimitada? En la tercera, cuenta una discusión en Turín, en 1840, con el físico Ottaviano Mossotti, que le planteó la objeción más profunda que recibió nunca: una máquina puede seguir instrucciones, pero ¿cómo podría decidir por sí misma qué camino tomar cuando el cálculo se bifurca?

> La analogía de la máquina analítica con este proceso tan conocido [el del telar de Jacquard] es casi perfecta.
>
> La máquina analítica consta de dos partes: primera, el almacén, en el que se colocan todas las variables sobre las que se va a operar, así como todas las cantidades que han resultado de otras operaciones; segunda, el molino, al que se llevan siempre las cantidades sobre las que se va a operar.
>
> [...] Hay por lo tanto dos juegos de tarjetas: el primero, para indicar la naturaleza de las operaciones que se van a efectuar, y que se llaman tarjetas de operación; el otro, para indicar las variables particulares sobre las que esas tarjetas deben operar, y que se llaman tarjetas de variable. [...]
>
> La máquina analítica es, por lo tanto, una máquina de la naturaleza más general. Sea cual sea la fórmula que se le pida desarrollar, la ley de su desarrollo debe comunicársele mediante dos juegos de tarjetas. Una vez colocadas, la máquina es especial para esa fórmula en particular. [...] Así, la máquina analítica poseerá una biblioteca propia. Cada juego de tarjetas, una vez hecho, reproducirá en cualquier momento futuro los cálculos para los que se preparó al principio.
>
> — Babbage, *Pasajes de la vida de un filósofo*, capítulo VIII, pp. 117–119 (traducción propia)

> [Las ocho condiciones que debe cumplir la máquina son tales que] cada una de ellas es absolutamente ilimitada en cuanto al número de sus combinaciones.
>
> Ahora bien, es evidente que ninguna máquina finita puede contener el infinito. [...] Es imposible construir una maquinaria que ocupe un espacio ilimitado; pero es posible construir una maquinaria finita y usarla durante un tiempo ilimitado. Es esta sustitución del infinito del espacio por el infinito del tiempo la que he utilizado para limitar el tamaño de la máquina y conservar, sin embargo, su poder ilimitado.
>
> [...] Así parece que todas las condiciones que permiten a una máquina finita hacer cálculos de extensión ilimitada se cumplen en la máquina analítica. Los medios que he adoptado son uniformes. He convertido el infinito del espacio, que exigían las condiciones del problema, en el infinito del tiempo.
>
> — *Pasajes*, capítulo VIII, pp. 124 y 128

> [Mossotti] observó que ya estaba del todo dispuesto a admitir el poder de un mecanismo sobre las relaciones numéricas, e incluso sobre las algebraicas, en cualquier medida. Pero añadió que no tenía ninguna idea de cómo podría la máquina realizar el acto de juicio que a veces se requiere en una investigación analítica, cuando se presentan dos o más caminos distintos, sobre todo porque en muchos casos no se puede saber cuál es el camino correcto hasta haber recorrido toda la parte anterior.
>
> [...] Su verdadera dificultad consistía en enseñar a la máquina a saber cuándo pasar de un juego de tarjetas a otro, y volver atrás repetidamente, a intervalos que no conocía la persona que dio las órdenes.
>
> [...] La explicación de la dificultad del señor Mossotti es esta: se han previsto medios mecánicos para hacer retroceder o avanzar las tarjetas de operación en cualquier medida. Existen medios para expresar las condiciones bajo las cuales se debe poner en juego cada uno de esos procesos. Ni siquiera es necesario que solo haya dos caminos posibles. Puede haber cualquier número de caminos posibles a la vez, y la elección de cada uno puede depender de cualquier número de condiciones.
>
> — *Pasajes*, capítulo VIII, pp. 131–135

Entre el segundo y el tercer fragmento, Babbage explica el truco mecánico que resuelve la dificultad de Mossotti. Cuando la máquina resta un número mayor a uno menor, el acarreo "se escapa" por encima de la rueda más alta, como cuando un contador de kilómetros pasa de 00000 a 99999 hacia atrás. Una palanca colocada en ese lugar se mueve solo si el resultado ha cruzado el cero, y ese movimiento es el que hace avanzar o retroceder las tarjetas. La máquina, por lo tanto, decide qué hacer a continuación según el signo de un número que ella misma acaba de calcular.

**Preguntas guía.**

1. Babbage distingue el almacén del molino, y las tarjetas de operación de las tarjetas de variable. Haz una lista de las partes de una computadora actual que corresponden a cada una de esas cuatro cosas.
2. ¿Qué quiere decir que, una vez colocadas las tarjetas, "la máquina es especial para esa fórmula en particular"? ¿Es entonces una máquina general o una máquina especial?
3. Explica con tus palabras la sustitución del infinito del espacio por el infinito del tiempo. ¿Qué parte de la máquina de Turing cumple la misma función?
4. Reformula la objeción de Mossotti. ¿Por qué parece que elegir entre dos caminos requiere juicio, y no solo seguir instrucciones?
5. La respuesta de Babbage es que la máquina puede elegir el camino según el resultado de un cálculo anterior. ¿Responde eso del todo a la objeción, o queda algo del "acto de juicio" sin explicar?

**Comentario.** La primera parte del texto contiene la arquitectura de casi todas las computadoras que existen. El almacén es la memoria, el molino es el procesador, las tarjetas de operación son el programa y las tarjetas de variable son las direcciones de memoria de los datos. Babbage no tenía las palabras, pero tenía las distinciones. Y tenía, sobre todo, la idea que hace a la máquina general: la máquina no está construida para calcular ninguna fórmula en particular, sino que se vuelve especial para una fórmula cuando se le dan las tarjetas correspondientes. Es la misma idea que Turing precisará con la máquina universal en la sección 9.

La segunda parte es una observación filosófica de primer orden, y se suele pasar por alto. Babbage se da cuenta de que hay un problema con el infinito: los cálculos que quiere hacer no tienen un tamaño máximo, pero cualquier máquina real sí lo tiene. Su solución es que la máquina no necesita contener todo el cálculo a la vez, sino solo la parte en la que está trabajando, siempre que pueda seguir trabajando el tiempo que haga falta y guardar en tarjetas lo que no le cabe. Turing resuelve el mismo problema de otra manera: le da a su máquina una cinta infinita. Pero la diferencia es menor de lo que parece, porque en cualquier momento de un cálculo que termina, la máquina de Turing solo ha usado una porción finita de la cinta. La cinta infinita es una manera de decir que nunca le falta papel, que es exactamente lo que Babbage conseguía con su provisión ilimitada de tarjetas. En los dos casos, lo que es ilimitado es el tiempo, y por eso la teoría de la computabilidad trata de lo que se puede calcular **en principio**, sin poner límite a la memoria ni al tiempo.

La tercera parte es la más interesante para la filosofía de la mente. La objeción de Mossotti es la versión más antigua que conozco de una objeción que se repetirá durante un siglo y medio: las máquinas siguen instrucciones, pero no juzgan. La respuesta de Babbage es lo que hoy llamamos un **salto condicional**: una instrucción que dice "si el resultado es negativo, pasa a tal tarjeta; si no, sigue". Con esa instrucción, la máquina puede tomar caminos distintos según los datos, y el programador no necesita saber de antemano qué camino se tomará. Eso es lo que Mossotti pedía, y es también lo que distingue una máquina de Turing de una calculadora: la tabla de transición de la sección 7 dice qué hacer según el símbolo leído, y ese símbolo puede ser el resultado de un cálculo anterior.

La pregunta 5 queda abierta, y conviene dejarla abierta. La máquina de Babbage elige el camino según una condición, pero la condición la escribió el programador. ¿Es eso juicio? Se puede responder que sí, que el juicio humano también consiste en aplicar criterios que aprendimos de otros, y que no hay un acto de juicio puro detrás de las condiciones. O se puede responder que no, que juzgar es precisamente decidir qué condición importa en un caso nuevo, y que eso no lo hace una máquina que solo verifica las condiciones que le dieron. Es la misma discusión que dejó abierta la nota G de Lovelace, y que Turing intentará cerrar en 1950 con la idea de una máquina que aprende.

## 6. Del empleado a la máquina: el análisis de Turing

En 1936, cuando Turing escribió su artículo "Sobre los números computables, con una aplicación al Entscheidungsproblem", no conocía en detalle el trabajo de Babbage. Su punto de partida fue otro: no una máquina que hiciera el trabajo de un empleado, sino un análisis del empleado mismo. En la sección 9 del artículo, Turing se pregunta qué procesos puede llevar a cabo una persona que calcula siguiendo reglas, y responde enumerando sus limitaciones. El argumento es tan importante que conviene reconstruirlo paso a paso. Lo que sigue es un resumen, no una cita.

Imagina a una persona que calcula con lápiz y papel. Turing observa lo siguiente:

- **El papel se puede pensar como una cinta.** Un cuaderno es bidimensional, pero cualquier cosa escrita en dos dimensiones se puede reescribir en una sola fila de casillas, como un texto se escribe en una línea larga. No se pierde nada esencial.
- **Los símbolos son finitos.** Si hubiera infinitos símbolos distintos, algunos serían tan parecidos entre sí que la persona no podría distinguirlos. Siempre se puede usar un número finito de símbolos y combinarlos, como hacemos con los diez dígitos para escribir cualquier número.
- **La atención abarca pocas casillas a la vez.** La persona solo puede mirar un número limitado de símbolos en cada momento. Si necesita ver más, tiene que desplazar la vista, y eso es un paso más del cálculo.
- **Los estados mentales son finitos.** La persona recuerda en qué parte del procedimiento va, pero solo puede distinguir un número finito de situaciones así. Si hubiera infinitas, algunas serían tan parecidas que las confundiría. Lo que no cabe en la memoria se escribe en el papel, y Turing observa que una persona puede dejar el trabajo, anotar dónde iba y retomarlo después, de modo que el estado mental se puede reemplazar por una nota.
- **Cada paso es simple.** En cada paso, la persona cambia como mucho un símbolo, desplaza la atención como mucho un poco, y pasa a otro estado mental. Lo que hace depende solo del estado en que está y de los símbolos que mira.

Cada una de esas observaciones se convierte en una pieza de la máquina: la cinta, el alfabeto finito, el cabezal que lee una casilla, el conjunto finito de estados y la tabla que dice qué hacer en cada caso. La máquina de Turing no es, por lo tanto, una idealización arbitraria. Es el resultado de quitarle a una persona que calcula todo lo que no es esencial para calcular, y su fuerza como definición viene de ahí: si aceptas que esas limitaciones valen para cualquier persona que sigue reglas sin ingenio, tienes que aceptar que cualquier cosa que esa persona calcule la puede calcular una máquina de Turing.

El lógico Robin Gandy, que fue alumno de Turing, insistió en 1980 en un punto que suele olvidarse: el análisis de Turing es un análisis de una persona que calcula, no de una máquina cualquiera ni de un cerebro. Las limitaciones que Turing enumera son limitaciones de la atención y de la memoria humanas cuando alguien sigue un procedimiento. Que un mecanismo físico arbitrario esté sujeto a las mismas limitaciones es otra cuestión, que Gandy trató por separado. Y que la mente entera, y no solo la persona en el acto de calcular, esté sujeta a ellas es una tercera cuestión, que es la de este módulo.

## 7. La definición

Una máquina de Turing tiene:

- Una **cinta** infinita dividida en casillas; cada casilla tiene un símbolo de un alfabeto finito Γ, que incluye un símbolo en blanco.
- Un **cabezal** que lee la casilla en la que está.
- Un conjunto finito Q de **estados**, con un estado inicial y un estado de detención.
- Una **tabla de transición** que, para el estado actual y el símbolo leído, dice qué escribir, hacia dónde moverse y a qué estado pasar:

$$
\delta : Q \times \Gamma \to \Gamma \times \{L, R\} \times Q
$$

L significa izquierda y R derecha. La máquina empieza en el estado inicial, aplica la tabla una y otra vez, y se detiene si llega al estado de detención. Puede no detenerse nunca.

Compara cada pieza con el análisis de la sección 6. La cinta es el papel en una sola fila. El alfabeto finito Γ son los símbolos distinguibles. El cabezal que lee una casilla es la atención limitada, llevada al mínimo de una sola casilla; Turing muestra que mirar varias casillas a la vez no permite calcular nada nuevo, solo hacerlo más rápido. Los estados de Q son los estados mentales de la persona que calcula. Y la tabla δ dice que cada paso depende solo del estado actual y del símbolo leído, y que cambia como mucho un símbolo y mueve el cabezal como mucho una casilla.

Compárala también con la tabla de máquina de la clase de funcionalismo. La diferencia esencial es la cinta: una memoria externa sin límite. La máquina expendedora solo podía estar en dos estados; una máquina de Turing tiene finitos estados, pero su cinta puede guardar cualquier cantidad de información. Es la misma diferencia que había entre la máquina de diferencias de Babbage, que calculaba un tipo fijo de tabla, y la máquina analítica, que con tarjetas ilimitadas podía calcular cualquier cosa.

## 8. Ejemplo a mano: sumar 1 en binario

Queremos que la máquina reciba un número binario, por ejemplo 1011, que es 11, y lo convierta en 1100, que es 12. La estrategia es la que usarías a mano: ir al último dígito y sumar con acarreo de derecha a izquierda.

- Estado A, ir al final: con 0 o con 1, deja el símbolo y avanza a la derecha. Con blanco, retrocede una casilla y pasa a B.
- Estado B, sumar con acarreo: con 1, escribe 0 y sigue a la izquierda, porque el acarreo continúa. Con 0, escribe 1 y se detiene. Con blanco, escribe 1 y se detiene: el número creció un dígito, como 111 + 1 = 1000.

Sigue 1011 a mano. Escribe la cinta en una línea, marca la casilla del cabezal y anota el estado en cada paso. La cinta empieza con el cabezal en el primer dígito:

1. Estado A, lee 1 (casilla 0): deja 1, avanza a la casilla 1.
2. Estado A, lee 0: deja 0, avanza a la casilla 2.
3. Estado A, lee 1: deja 1, avanza a la casilla 3.
4. Estado A, lee 1: deja 1, avanza a la casilla 4.
5. Estado A, lee blanco: deja blanco, retrocede a la casilla 3 y pasa a B.
6. Estado B, lee 1: escribe 0, retrocede a la casilla 2. La cinta dice 1010.
7. Estado B, lee 1: escribe 0, retrocede a la casilla 1. La cinta dice 1000.
8. Estado B, lee 0: escribe 1 y se detiene. La cinta dice 1100.

En total, 8 pasos: A recorre los cuatro dígitos y encuentra el blanco (5 pasos), B cambia los dos últimos 1 por 0 (2 pasos) y cambia el 0 por 1 y se detiene (1 paso).

Fíjate en el paso 5. Es un salto condicional en el sentido de Babbage: la máquina deja de avanzar y empieza a sumar porque ha leído un blanco, y nadie le dijo de antemano en qué paso iba a pasar eso. Si el número tuviera cuarenta dígitos, el cambio ocurriría en el paso 41, con la misma tabla. Y fíjate también en lo poco que "sabe" la máquina. No tiene la idea de número, ni de suma, ni de acarreo. Tiene seis reglas que relacionan pares de estado y símbolo con acciones. La suma aparece cuando nosotros leemos la cinta como un número binario; para la máquina, solo hay símbolos que cambian. Es la misma indiferencia respecto del contenido que había en el álgebra de Boole y en las tarjetas de Babbage, y es la que el módulo 03 pondrá en duda: ¿puede un sistema que solo cambia símbolos según su forma pensar en algo?

## 9. Una máquina que lee máquinas

Turing dio un paso más. La tabla de una máquina se puede escribir como una lista de símbolos y ponerse en la cinta. Entonces es posible construir una **máquina universal**: una sola máquina que lee en su cinta la descripción de cualquier otra y la imita paso a paso. El programa y los datos viven en la misma memoria y los maneja el mismo mecanismo. Es la idea de la computadora de programa almacenado, y es también la razón por la que el simulador de la sección 11 funciona: una función de Python que recibe una tabla como dato y la ejecuta es, en pequeño, una máquina universal.

Compara esto con Babbage. En la máquina analítica, las tarjetas de operación eran el programa, y estaban separadas del almacén, donde iban los números. La máquina podía avanzar y retroceder en las tarjetas, pero no podía escribir tarjetas de operación nuevas a partir de sus resultados. En la máquina universal de Turing, en cambio, la descripción de la máquina que se imita está en la misma cinta que los datos, escrita con los mismos símbolos. Eso significa que un programa puede tratar a otro programa como dato: leerlo, copiarlo, modificarlo o construirlo. Esa posibilidad, que parece un detalle técnico, es la que hace posibles los compiladores, los intérpretes y los sistemas operativos, y es también la que usa el argumento de la detención de la sección 13.

Para la filosofía de la mente, la universalidad tiene una consecuencia llamativa. Si la mente es una máquina de Turing, cualquier computadora con memoria suficiente podría ejecutarla. Esa es la independencia del sustrato que el funcionalismo anunciaba, ahora con una prueba matemática detrás. Pero la universalidad tiene también un precio que conviene ver desde ahora: si una sola máquina puede imitar a todas las demás, entonces "ser una máquina de Turing" no dice casi nada sobre qué hace un sistema. Decir que la mente es una máquina de Turing es como decir que un libro está escrito con letras; lo interesante es cuál, y eso es lo que la ciencia cognitiva tiene que averiguar.

## 10. La tesis de Church y Turing

Ese mismo año, Alonzo Church propuso otra definición de procedimiento efectivo, con su cálculo lambda, y pronto se demostró que ambas definen exactamente las mismas funciones. A esa coincidencia se sumaron otras: las funciones recursivas de Gödel y Herbrand, los sistemas de Post, y después los algoritmos de Markov y los lenguajes de programación. Todas las definiciones razonables de cómputo que se han propuesto resultan equivalentes. La **tesis de Church y Turing** afirma que todo lo que se puede calcular por un procedimiento efectivo lo puede calcular una máquina de Turing.

Es una tesis y no un teorema, porque "procedimiento efectivo" es una noción informal. Hay tres razones para creerla, y conviene distinguirlas porque tienen pesos distintos. La primera es la convergencia: definiciones muy distintas, propuestas por personas que trabajaban por separado, dan las mismas funciones. La segunda es la ausencia de contraejemplos: en noventa años nadie ha encontrado un procedimiento que cualquiera reconozca como efectivo y que no se pueda programar en una máquina de Turing. La tercera, y la más fuerte, es el análisis de la sección 6: si aceptas las limitaciones que Turing atribuye a una persona que calcula, la tesis se sigue casi de inmediato. Church mismo reconoció que el análisis de Turing era más convincente que el suyo, porque mostraba por qué la definición captaba la noción intuitiva y no solo que coincidía con otras definiciones.

Y aquí está la confusión que conviene evitar desde el principio. La tesis habla de lo que puede hacer **una persona que sigue reglas**. No dice que todo lo que hace la naturaleza, ni todo lo que hace un cerebro, sea calculable por una máquina de Turing. Jack Copeland, en la entrada de la Stanford Encyclopedia sobre la tesis, insiste en que muchas versiones que circulan con el nombre de Church y Turing son parientes lejanas de la original, y distingue al menos tres afirmaciones:

- **La tesis de Church y Turing propiamente dicha.** Todo lo que una persona puede calcular siguiendo un procedimiento efectivo, sin ingenio y con papel ilimitado, lo calcula una máquina de Turing. Es la que tiene a su favor el análisis de Turing.
- **La tesis de las máquinas**, que Gandy llamó tesis M. Todo lo que puede calcular una máquina física, sea cual sea su mecanismo, lo calcula una máquina de Turing. Es una tesis sobre la física, no sobre las personas, y no se sigue de la anterior. Gandy mostró que se cumple para una clase amplia de mecanismos discretos que respetan ciertos principios, como que las señales no viajen infinitamente rápido, pero no está demostrada en general, y hay modelos teóricos de "hipercomputación" que la violarían si fueran físicamente realizables.
- **La tesis de la simulación.** Todo proceso físico, o al menos todo proceso que ocurre en un cerebro, se puede simular con la precisión que se quiera en una máquina de Turing. Es más débil que decir que el proceso es un cómputo, y a la vez es discutible para sistemas continuos o caóticos.

Pasar de la primera tesis a "la mente es una máquina de Turing" es un salto que requiere argumentos adicionales. Hay que mostrar al menos dos cosas: que lo que hace la mente es seguir algo parecido a un procedimiento, y que el cerebro que lo realiza no tiene capacidades que excedan las de una máquina de Turing. Ninguna de las dos se sigue de la tesis.

## 11. Ejemplo en Python sin dependencias

El programa hace tres cosas. Simula la máquina de sumar 1. Recorre todas las máquinas de dos estados y dos símbolos para encontrar la que escribe más unos antes de detenerse, el llamado castor afanoso. Y pone a prueba el argumento de la detención contra varios decisores candidatos.

```python
from itertools import product

def ejecutar(programa, cinta="", estado="A", limite=1000):
    """Simula una máquina de Turing.
    programa: {(estado, símbolo): (escribir, mover, siguiente)}; "H" es detenerse."""
    celdas = {i: s for i, s in enumerate(cinta)}
    pos, pasos = 0, 0
    while estado != "H" and pasos < limite:
        leido = celdas.get(pos, "_")
        escribir, mover, estado = programa[(estado, leido)]
        celdas[pos] = escribir
        pos += 1 if mover == "R" else -1
        pasos += 1
    texto = "".join(celdas.get(i, "_") for i in range(min(celdas), max(celdas) + 1))
    return texto.strip("_"), pasos, estado == "H"

# Máquina 1: suma 1 a un número binario.
# A recorre hacia la derecha hasta el final; B suma con acarreo hacia la izquierda.
SUMAR_UNO = {
    ("A", "0"): ("0", "R", "A"),
    ("A", "1"): ("1", "R", "A"),
    ("A", "_"): ("_", "L", "B"),
    ("B", "1"): ("0", "L", "B"),   # 1 + acarreo = 0 y sigue el acarreo
    ("B", "0"): ("1", "L", "H"),   # 0 + acarreo = 1 y termina
    ("B", "_"): ("1", "L", "H"),   # el acarreo crea un dígito nuevo
}
for n in ["1011", "111", "0"]:
    resultado, pasos, _ = ejecutar(SUMAR_UNO, n)
    print(f"{n} + 1 = {resultado}  ({pasos} pasos; {int(n, 2)} + 1 = {int(resultado, 2)})")

# Máquina 2: el castor afanoso de dos estados, por búsqueda exhaustiva.
# La cinta empieza en blanco ("_"). Cada una de las 4 casillas elige qué escribir (_ o 1), hacia dónde
# moverse (2) y a qué estado pasar (A, B o H): 12 opciones, 12^4 máquinas.
opciones = [(w, m, s) for w in "_1" for m in "LR" for s in "ABH"]
casillas = [("A", "_"), ("A", "1"), ("B", "_"), ("B", "1")]
total, se_detienen, max_unos, max_pasos = 0, 0, 0, 0
for eleccion in product(opciones, repeat=4):
    programa = {c: e for c, e in zip(casillas, eleccion)}
    total += 1
    texto, pasos, paro = ejecutar(programa, "", "A", limite=100)
    if paro:
        se_detienen += 1
        unos = texto.count("1")
        max_unos = max(max_unos, unos)
        max_pasos = max(max_pasos, pasos)
print("máquinas de 2 estados:", total, "; se detienen en 100 pasos:", se_detienen)
print("máximo de unos al detenerse:", max_unos, "; máximo de pasos:", max_pasos)

# El argumento de la detención, con decisores candidatos.
# Para cualquier decisor d, g hace lo contrario de lo que d predice sobre g.
def construir_g(d):
    def g():
        return "se queda en un bucle" if d(g) == "se detiene" else "se detiene"
    return g

candidatos = {
    "siempre dice que se detiene": lambda p: "se detiene",
    "siempre dice que no": lambda p: "se queda en un bucle",
    "decide por el largo del nombre": lambda p: "se detiene" if len(p.__name__) % 2 else "se queda en un bucle",
}
for nombre, d in candidatos.items():
    g = construir_g(d)
    print(f"{nombre}: predice '{d(g)}', g en realidad '{g()}', acierta: {d(g) == g()}")

# Salida:
# 1011 + 1 = 1100  (8 pasos; 11 + 1 = 12)
# 111 + 1 = 1000  (8 pasos; 7 + 1 = 8)
# 0 + 1 = 1  (3 pasos; 0 + 1 = 1)
# máquinas de 2 estados: 20736 ; se detienen en 100 pasos: 9784
# máximo de unos al detenerse: 4 ; máximo de pasos: 6
# siempre dice que se detiene: predice 'se detiene', g en realidad 'se queda en un bucle', acierta: False
# siempre dice que no: predice 'se queda en un bucle', g en realidad 'se detiene', acierta: False
# decide por el largo del nombre: predice 'se detiene', g en realidad 'se queda en un bucle', acierta: False
```

## 12. Lo que muestra el castor afanoso

Con n estados y dos símbolos, cada una de las 2n casillas de la tabla elige un símbolo para escribir, una dirección y uno de los n estados o la detención:

$$
N(n) = \big(4\,(n + 1)\big)^{2n}
$$

Para n = 2 son 12⁴ = 20 736 máquinas, y el programa las prueba todas. Entre las que se detienen, ninguna deja más de 4 unos en la cinta ni tarda más de 6 pasos. Esos dos números son el castor afanoso de dos estados: Σ(2) = 4 y S(2) = 6. El límite de 100 pasos del programa basta porque S(2) = 6: cualquier máquina de dos estados que se detiene lo hace en 6 pasos o menos, y las que siguen corriendo después de 100 no se detendrán nunca.

Esa última frase es la trampa. Para n = 2 sabemos cuál es el límite seguro porque alguien ya lo demostró. Para n en general no hay manera mecánica de saberlo: si hubiera una función calculable que acotara S(n), podríamos decidir si cualquier máquina se detiene, corriéndola ese número de pasos. Por eso S(n) crece más rápido que cualquier función calculable. Para cinco estados, un proyecto colaborativo terminó en 2024 una demostración verificada por computadora de que S(5) = 47 176 870; para seis estados se sabe que el valor es astronómicamente mayor.

El castor afanoso tiene una moraleja que vuelve sobre Babbage. Babbage creía que el único límite de su máquina era el tiempo: con tiempo ilimitado, la máquina finita podía hacer cualquier cálculo. El castor muestra que eso es verdad para cada cálculo que termina, pero que no hay manera general de saber cuánto tiempo hará falta, ni siquiera si hará falta un tiempo finito. El infinito del tiempo resuelve el problema de la capacidad, pero crea uno nuevo: el de no saber si se está esperando algo que va a llegar.

## 13. El problema de la detención

¿Existe una máquina que, dada la descripción de cualquier máquina y su entrada, diga si se detendrá? Turing demostró que no. El argumento, en la versión que usa el programa:

- P1. Supón que existe un decisor d que, para cualquier programa p, responde correctamente si p se detiene o se queda en un bucle.
- P2. Con d se puede construir un programa g que pregunta a d qué hará g y hace lo contrario: si d dice que g se detiene, g entra en un bucle; si dice que no se detiene, g se detiene.
- P3. Entonces d se equivoca sobre g, sea cual sea su respuesta.
- C. Ningún decisor acierta con todos los programas.

El programa de la sección 11 no prueba el teorema, porque solo examina tres candidatos; ilustra por qué ningún candidato puede escapar. Para cada uno, g se construye a partir de d y lo contradice. La estructura es la misma del argumento diagonal de Cantor y del teorema de incompletitud de Gödel.

Observa que el paso P2 depende de la universalidad de la sección 9. El programa g tiene que poder "preguntarle a d" sobre sí mismo, es decir, tiene que poder tratar su propia descripción como dato y pasársela a d. En una máquina como la de Babbage, donde las tarjetas de operación no se pueden leer como números, ese paso no se podría dar tan directamente. Lo que hace posible el teorema es lo mismo que hace poderosa a la máquina universal: que los programas sean datos.

Y observa también qué significa el resultado para el sueño de Leibniz. Hilbert quería un procedimiento que decidiera, para cualquier enunciado matemático, si es demostrable. Turing mostró que, si existiera, se podría usar para resolver el problema de la detención, porque "la máquina M se detiene con la entrada x" se puede escribir como un enunciado matemático. Como el problema de la detención no tiene solución, el Entscheidungsproblem tampoco. Hay preguntas bien planteadas, con una respuesta de sí o no, que ningún "calculemos" puede responder en general.

## 14. ¿Dice algo sobre la mente?

Algunos filósofos argumentaron que los teoremas de limitación muestran que la mente no es una máquina. La versión más conocida es de John Lucas, en un artículo de 1961 titulado "Mentes, máquinas y Gödel", y Roger Penrose la desarrolló en dos libros de 1989 y 1994. Turing anticipó esta objeción en 1950 y la llamó la objeción matemática. El argumento, reconstruido:

- P1. El teorema de Gödel dice que, para cualquier sistema formal consistente que contenga la aritmética, hay una oración, la oración de Gödel del sistema, que el sistema no puede demostrar y que es verdadera.
- P2. Cualquier máquina de Turing que demuestre teoremas de aritmética corresponde a un sistema formal así.
- P3. Una persona que entiende la demostración de Gödel puede "ver" que la oración de Gödel de ese sistema es verdadera.
- P4. Por lo tanto, para cualquier máquina, hay algo que la persona puede saber y la máquina no puede demostrar.
- C. La mente humana no es equivalente a ninguna máquina de Turing.

La respuesta más común ataca P3 y tiene dos partes. Primero, el teorema de Gödel no dice que la oración de Gödel sea verdadera sin más, sino que es verdadera **si el sistema es consistente**. Para "ver" que es verdadera, la persona tiene que saber que el sistema es consistente, y no hay razón para pensar que conocemos con certeza la consistencia del sistema que nos describiría, que sería enormemente complicado. Segundo, el teorema dice que ninguna máquina acierta en **todos** los casos, no que una persona sí lo haga; nosotros tampoco decidimos todos los casos, y nos equivocamos a menudo sobre la consistencia de sistemas mucho más simples. El argumento de Lucas necesita una mente que sea a la vez consistente y capaz de saber que lo es, y eso es justamente lo que el segundo teorema de Gödel dice que ningún sistema de ese tipo puede tener sobre sí mismo.

El propio Gödel, en una conferencia de 1951, fue más cauto que Lucas. Su conclusión fue una disyunción: o la mente humana supera infinitamente a cualquier máquina finita, o existen problemas matemáticos que la mente humana no puede resolver nunca. Gödel se inclinaba por la primera opción, pero reconoció que su teorema no permitía elegir entre las dos.

Turing, por su parte, tenía una respuesta que vale la pena recordar porque cambia el planteamiento. En una conferencia de 1947 sostuvo que, si se espera que una máquina sea infalible, no se puede esperar también que sea inteligente. Los teoremas de limitación valen para sistemas que nunca se equivocan; las personas se equivocan, corrigen y vuelven a intentar, y una máquina que aprende podría hacer lo mismo. Dicho de otro modo: el teorema de Gödel limita a los sistemas que deducen sin error a partir de axiomas fijos, y no está claro que la mente humana sea un sistema así, ni que una máquina inteligente tenga que serlo.

La conclusión prudente es que los resultados de Turing ponen límites a cualquier sistema que siga reglas, y que no está demostrado que las mentes humanas escapen a esos límites ni que estén sujetas a ellos.

## 15. Por qué importa para la computación

El simulador de la sección 11 es la prueba más corta de la universalidad: la misma función ejecuta la suma binaria y las veinte mil máquinas del castor afanoso, sin cambiar una línea. Y el problema de la detención explica limitaciones prácticas que cualquier programador conoce: no hay un analizador estático que diga con certeza si un programa arbitrario termina, y por eso los compiladores y los verificadores trabajan con aproximaciones que a veces responden "no sé".

Las lecturas de esta clase muestran además que las piezas de una computadora no se inventaron de golpe. La separación entre memoria y procesador está en Babbage; el salto condicional, en su respuesta a Mossotti; el álgebra de los circuitos, en Boole; la idea de un lenguaje formal en el que el razonamiento es cálculo, en Leibniz. Lo que Turing aportó fue la definición precisa que permitió demostrar qué pueden y qué no pueden hacer todas esas piezas juntas, y por eso su artículo es a la vez el fundamento de la informática y un texto de filosofía de la mente.

Una consecuencia más: la equivalencia entre modelos de cómputo tiene un límite. Todas las definiciones razonables coinciden en **qué** se puede calcular, pero no en **cuánto cuesta** calcularlo. Una máquina de Turing de una sola cinta, una computadora con memoria de acceso directo y una red neuronal pueden calcular las mismas funciones con costos muy distintos. Para la ciencia cognitiva, que quiere explicar cómo hace el cerebro lo que hace en milisegundos, esa diferencia importa tanto como la equivalencia.

## 16. Ejercicios

1. Sigue a mano la máquina de sumar 1 con la entrada 111. ¿Cuántos pasos da y en qué estado está en cada uno?
2. Escribe una máquina que reciba una cadena de unos, como 111, y la deje con un 1 más al final. ¿Cuántos estados necesita?
3. Modifica el programa para contar cuántas de las 20 736 máquinas se detienen en exactamente un paso. Explica el número sin ejecutar el programa.
4. ¿Por qué la tesis de Church y Turing no es un teorema? ¿Qué haría falta para refutarla?
5. Formula con la forma P1, P2, C el argumento de Lucas contra el mecanicismo e indica la premisa que la respuesta de la sección 14 rechaza.
6. Un compañero dice: "Como un cerebro es un sistema físico y todo sistema físico se puede simular, la tesis de Church y Turing demuestra que la mente es un programa". Encuentra dos saltos en el argumento.
7. Hobbes dice que la idea de hombre es la suma de cuerpo, animado y racional. Escribe esa "suma" en la notación de Boole, usando el producto de clases, y explica por qué Boole usaría un producto y no una suma.
8. Identifica en la máquina de sumar 1 de la sección 8 lo que Babbage llamaría el almacén, el molino, las tarjetas de operación y el salto condicional que resolvía la dificultad de Mossotti.
9. Turing reemplaza los estados mentales de la persona que calcula por notas en el papel. ¿Qué consecuencia tiene eso para la idea de que una máquina de Turing es un modelo de la mente?
10. Leibniz quería resolver las disputas filosóficas calculando. Usa el resultado de la sección 13 para explicar por qué, aun si existiera la característica universal, habría disputas que no se podrían resolver así.

## 17. Respuestas razonadas

1. A lee los tres 1 y avanza (3 pasos), encuentra el blanco y retrocede pasando a B (1 paso). B cambia los tres 1 por 0 moviéndose a la izquierda (3 pasos) y encuentra un blanco, donde escribe 1 y se detiene (1 paso). Son 8 pasos, y la cinta queda en 1000.
2. Basta con un estado de trabajo: con 1 avanza a la derecha y sigue en el mismo estado; con blanco escribe 1 y se detiene. Un estado más la detención.
3. Una máquina se detiene en un paso si su primera transición, la del estado A con blanco, va directamente a la detención. Esa casilla tiene 2 × 2 = 4 opciones con detención, y las otras tres casillas pueden ser cualquiera de las 12 opciones: 4 × 12³ = 6 912 máquinas.
4. Porque relaciona una noción matemática, la de máquina de Turing, con una informal, la de procedimiento efectivo, y solo se pueden demostrar teoremas sobre nociones definidas. Para refutarla habría que mostrar un procedimiento que cualquiera reconocería como efectivo, seguible con reglas y sin ingenio, que calculara una función que ninguna máquina de Turing calcula.
5. P1. Para cualquier máquina M que pretenda modelar la mente, hay una oración que M no puede demostrar y que una persona puede reconocer como verdadera. P2. Si la mente fuera M, la persona no podría hacer nada que M no haga. C. La mente no es M, para ninguna M. La respuesta rechaza P1: reconocer esa oración como verdadera exige saber que M es consistente, y no está claro que podamos saberlo sobre la máquina que nos describiría.
6. Primero, que un sistema se pueda simular no significa que sea un cómputo: una simulación del clima no moja. Segundo, la tesis habla de procedimientos efectivos seguidos por una persona, no de todo proceso físico; que todo sistema físico sea simulable por una máquina de Turing es una tesis distinta y discutida, sobre todo para sistemas continuos o cuánticos. Es la diferencia entre la primera y la tercera tesis de la sección 10.
7. Si c es la clase de los cuerpos, a la de las cosas animadas y r la de las racionales, la clase de los hombres es cra, el producto de las tres: las cosas que están a la vez en las tres clases. Boole usa el producto porque "cuerpo animado racional" no significa "un cuerpo más un animal más un ser racional", tres cosas distintas, sino una sola cosa que cumple las tres condiciones a la vez. La "suma" de Hobbes es en realidad una intersección. La resta del hombre que se aleja, en cambio, no tiene un equivalente tan claro: pasar de cra a ca es quitar una condición, lo que agranda la clase en lugar de achicarla.
8. El almacén es la cinta, donde están los datos y los resultados. El molino es el mecanismo que lee una casilla, escribe y se mueve. Las tarjetas de operación son las seis reglas de la tabla. El salto condicional es la regla del estado A con blanco: la máquina pasa de avanzar a sumar según lo que lee, sin que el programador sepa de antemano en qué paso ocurrirá.
9. Significa que, en el modelo de Turing, la frontera entre lo que está en la mente y lo que está en el papel es móvil: cualquier estado interno se puede sustituir por una marca externa. Eso apoya la idea de que lo que importa es la organización del proceso completo y no dónde está guardado cada estado. Pero también muestra que la máquina de Turing modela a la persona con su papel, no a la persona sola, y que su "mente" incluye la cinta. Esa idea reaparece hoy en la tesis de la mente extendida.
10. Algunas disputas se podrían escribir como preguntas sobre si un enunciado se sigue de unos axiomas, o sobre si un procedimiento termina. La sección 13 muestra que no hay un procedimiento general que responda todas esas preguntas. Dos filósofos que se sentaran a calcular podrían quedarse esperando para siempre un resultado que no llega, sin saber si llegará. La característica universal, aun perfecta, no garantizaría que el cálculo termine.

## 18. Conexión con la investigación

La pregunta de qué significa que un sistema físico calcule, y no solo que se pueda describir como si calculara, es hoy un área activa de la filosofía de la computación, con propuestas mecanicistas que exigen partes con funciones específicas. En neurociencia computacional, la pregunta reaparece cuando se discute si las redes neuronales recurrentes implementan algoritmos definidos o si "algoritmo" es solo una descripción útil de su dinámica.

La historia de esta clase también sigue viva. Los historiadores discuten cuánto conocía Turing del trabajo de Babbage y de Lovelace cuando escribió su artículo de 1950, en el que sí los cita, y si la máquina analítica habría sido universal en el sentido de Turing de haberse construido; la opinión mayoritaria es que sí, gracias precisamente al salto condicional y a la provisión ilimitada de tarjetas. Y la pregunta de Gödel sigue abierta: no se sabe si hay problemas matemáticos absolutamente irresolubles para la mente humana, ni si la mente supera de alguna manera a las máquinas.

## Recursos para profundizar

**Textos completos de las lecturas (gratuitos, dominio público)**

- [Hobbes, *The English Works*, vol. I, *Elements of Philosophy*, en Project Gutenberg](https://gutenberg.org/files/73877/73877-h/73877-h.htm) — la versión inglesa de *De Corpore*; el capítulo I son doce páginas (inglés).
- [Boole, *An Investigation of the Laws of Thought*, en Project Gutenberg](https://www.gutenberg.org/ebooks/15114) — el libro completo en PDF y en TeX; el capítulo I son ocho páginas (inglés).
- [Babbage, *Passages from the Life of a Philosopher*, en Project Gutenberg](https://gutenberg.org/files/57532/57532-h/57532-h.htm) — el capítulo VIII completo, con la tarjeta perforada del ejemplo de los logaritmos (inglés).
- [Lovelace, notas a la descripción de la máquina analítica, en Classics in the History of Psychology](https://psychclassics.yorku.ca/Lovelace/lovelace.htm) — para releer las notas A y G junto con Babbage (inglés).

Los fragmentos de Leibniz están en latín en la edición de Gerhardt de sus escritos filosóficos, en el volumen VII. Hay una selección en inglés en la antología de Leroy Loemker, *Philosophical Papers and Letters*, y en español en la de Ezequiel de Olaso, *Escritos filosóficos*.

**Panoramas y artículos (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Turing Machines"](https://plato.stanford.edu/entries/turing-machine/) — definición, máquina universal e historia (inglés).
- [Stanford Encyclopedia of Philosophy, "The Church-Turing Thesis"](https://plato.stanford.edu/entries/church-turing/) — qué dice la tesis, la tesis M de Gandy y las confusiones frecuentes (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — de la máquina de Turing a la mente como cómputo (inglés).

**Para leer completos los textos del siglo XX**

El artículo de Turing de 1936, "On Computable Numbers, with an Application to the Entscheidungsproblem", y el de 1950, "Computing Machinery and Intelligence", están reunidos con introducciones en *The Essential Turing*, editado por Jack Copeland (Oxford University Press). El artículo de Lucas, "Minds, Machines and Gödel", está en muchas antologías de filosofía de la mente. Para la crítica más detallada del argumento de Lucas y Penrose, el libro de Torkel Franzén, *Gödel's Theorem: An Incomplete Guide to Its Use and Abuse*, es claro y riguroso.

**Libros comerciales opcionales**

- Petzold, *The Annotated Turing* — el artículo de 1936 de Turing comentado línea por línea (inglés).
- Davis, *The Universal Computer: The Road from Leibniz to Turing* — la historia de esta clase, de Leibniz a Boole, Frege, Cantor, Hilbert, Gödel y Turing, contada por un lógico (inglés).
