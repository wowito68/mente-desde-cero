---
title: "03 · Símbolos y lenguaje del pensamiento"
layout: default
nav_order: 3
permalink: /mente-computo/lenguaje-del-pensamiento/
parent: "02 · La mente como cómputo"
---
# 03 · Símbolos y lenguaje del pensamiento

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** las clases 01 y 02 de este módulo. Ayuda haber visto una gramática o un intérprete sencillo.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Enunciar la hipótesis de los sistemas físicos de símbolos de Newell y Simon.
- Explicar la teoría representacional y computacional de la mente y la hipótesis del lenguaje del pensamiento de Fodor.
- Distinguir productividad, sistematicidad del pensamiento y sistematicidad de la inferencia.
- Programar un pequeño lenguaje composicional con su intérprete y medir su productividad y su sistematicidad.
- Presentar el reto que estos argumentos plantean a las redes neuronales, que retomará el módulo 05.

## 1. Intuición: pensar con piezas

Si puedes pensar que Juan ama a María, puedes pensar que María ama a Juan. No conoces a nadie que pueda pensar lo primero y sea incapaz de pensar lo segundo. Si entiendes "el gato está sobre la alfombra" y "el perro duerme", entiendes "el perro está sobre la alfombra" aunque nunca lo hayas oído. Y no hay un límite a los pensamientos nuevos que puedes formar: "el perro que duerme sobre la alfombra que compró la tía de Juan".

Una explicación natural es que los pensamientos están hechos de piezas que se recombinan, como las oraciones de un idioma están hechas de palabras. Esta clase examina esa explicación y su consecuencia más fuerte: que pensar es manipular símbolos según reglas.

## 2. La hipótesis de los sistemas físicos de símbolos

En 1976, Allen Newell y Herbert Simon, pioneros de la inteligencia artificial, recibieron el Premio Turing y lo aceptaron con una tesis: "un sistema físico de símbolos tiene los medios necesarios y suficientes para la acción inteligente general".

Un **sistema físico de símbolos** es un sistema físico que contiene símbolos, los combina en expresiones y tiene procesos que crean, modifican, copian y destruyen expresiones. Una computadora que ejecuta un programa es el ejemplo obvio. La hipótesis tiene dos mitades:

- **Suficiencia:** un sistema así, con la organización adecuada, puede ser inteligente. Es la apuesta de la inteligencia artificial simbólica.
- **Necesidad:** todo sistema inteligente, incluido el cerebro, es un sistema de símbolos. Es una tesis empírica sobre la mente, y es la más discutida.

Newell y Simon la presentaron como una hipótesis que la investigación podía confirmar o refutar, no como una definición. Esa actitud es la misma de Turing con su prueba.

## 3. La teoría representacional y computacional de la mente

Jerry Fodor dio a la idea su forma filosófica. Su libro de 1975, *The Language of Thought*, defiende dos tesis que se suelen enunciar juntas:

- **Teoría representacional:** tener una actitud, como creer que llueve o desear un café, es estar en una relación con una representación mental que significa que llueve o que hay café.
- **Teoría computacional:** los procesos mentales, como inferir o decidir, son cómputos sobre esas representaciones, sensibles a su forma, del mismo modo que una computadora procesa expresiones por su sintaxis.

La combinación explica algo que parecía misterioso: cómo un proceso físico puede respetar el significado. Una computadora no sabe qué significan sus símbolos, pero si las reglas están bien diseñadas, sus transformaciones preservan la verdad. Un sistema que deriva "p" a partir de "p y q" no necesita entender nada para no equivocarse nunca. La mente, según Fodor, funciona así.

La **hipótesis del lenguaje del pensamiento** añade que esas representaciones tienen una estructura parecida a la de un lenguaje: símbolos simples que se combinan en símbolos complejos, cuyo significado depende del significado de las partes y de cómo se combinan. A ese lenguaje interno se le ha llamado a veces "mentalés".

## 4. Productividad y sistematicidad

Los argumentos clásicos a favor del lenguaje del pensamiento parten de tres rasgos de nuestra capacidad de pensar:

- **Productividad:** con recursos finitos podemos, en principio, pensar una cantidad ilimitada de pensamientos distintos.
- **Sistematicidad del pensamiento:** la capacidad de pensar ciertos pensamientos viene junto con la capacidad de pensar otros relacionados. Quien puede pensar que Juan ama a María puede pensar que María ama a Juan.
- **Sistematicidad de la inferencia:** quien sabe inferir p a partir de "p y q" sabe inferir m a partir de "m y n". La capacidad de inferir depende de la forma, no del contenido.

El argumento tiene la forma de una inferencia a la mejor explicación:

- P1. El pensamiento es productivo y sistemático.
- P2. La mejor explicación de la productividad y la sistematicidad es que las representaciones mentales tienen estructura composicional y los procesos mentales son sensibles a esa estructura.
- C. Las representaciones mentales tienen estructura composicional: hay un lenguaje del pensamiento.

En 1988, Fodor y Zenon Pylyshyn usaron este argumento contra las redes neuronales: si una red no tiene representaciones composicionales, no explica la sistematicidad; si las tiene, solo es una manera de implementar un sistema de símbolos. El módulo 05 examina las respuestas a ese dilema.

## 5. Una advertencia sobre la productividad

La productividad habla de lo que podríamos pensar **en principio**. Nadie piensa de hecho oraciones con mil cláusulas anidadas; la memoria y la atención lo impiden. Los críticos señalan que el argumento depende de una competencia infinita que nunca se observa en la conducta real, y que una explicación de la conducta finita observada podría no necesitar una gramática recursiva. La sistematicidad no tiene este problema, porque se observa en casos pequeños, y por eso es el argumento más fuerte de los dos.

## 6. Ejemplo en Python sin dependencias

El programa define un lenguaje con tres nombres, dos verbos, la negación y la conjunción. Calcula cuántas oraciones hay hasta cierta profundidad de anidamiento, evalúa la verdad de cualquier oración en un mundo pequeño a partir de sus partes, y compara la sistematicidad del lenguaje composicional con la de una tabla que memorizó nueve oraciones sueltas.

```python
import random
from itertools import product

NOMBRES = ["juan", "maría", "ana"]
VERBOS = ["ama", "ve"]

# Un lenguaje composicional: oraciones atómicas, negación y conjunción.
def oraciones(profundidad):
    """Todas las oraciones con a lo sumo esa profundidad de anidamiento."""
    atomicas = [(v, a, b) for v in VERBOS for a in NOMBRES for b in NOMBRES]
    nivel = list(atomicas)
    todas = set(nivel)
    for _ in range(profundidad):
        nuevas = [("no", p) for p in todas] + [("y", p, q) for p in todas for q in todas]
        todas |= set(nuevas)
    return todas

def leer(o):
    if o[0] == "no":
        return "no es cierto que " + leer(o[1])
    if o[0] == "y":
        return leer(o[1]) + " y " + leer(o[2])
    v, a, b = o
    return f"{a} {v} a {b}"

# Un mundo: quién ama y quién ve a quién.
MUNDO = {("ama", "juan", "maría"), ("ama", "maría", "maría"), ("ve", "ana", "juan")}

def verdad(o):
    """La verdad de una oración compleja se calcula a partir de sus partes."""
    if o[0] == "no":
        return not verdad(o[1])
    if o[0] == "y":
        return verdad(o[1]) and verdad(o[2])
    return o in MUNDO

for d in range(3):
    print(f"profundidad {d}: {len(oraciones(d))} oraciones")

ejemplo = ("y", ("ama", "juan", "maría"), ("no", ("ama", "maría", "juan")))
print(leer(ejemplo), "->", verdad(ejemplo))

# Sistematicidad: si el sistema puede representar "a R b", ¿puede representar "b R a"?
def sistematicidad(repertorio):
    atomicas = [o for o in repertorio if o[0] in VERBOS]
    pares = [(v, a, b) for (v, a, b) in atomicas if a != b]
    return sum((v, b, a) in repertorio for (v, a, b) in pares) / len(pares)

composicional = oraciones(1)
random.seed(0)
# Una tabla que memorizó oraciones sueltas, sin estructura que las relacione.
memorizadas = set(random.sample(sorted(oraciones(0)), 9))
print("sistematicidad, composicional:", sistematicidad(composicional))
print("sistematicidad, tabla memorizada:", round(sistematicidad(memorizadas), 2))

# Sistematicidad de la inferencia: de "p y q" se sigue "p", para cualquier p y q.
def eliminar_y(o):
    return o[1] if o[0] == "y" else None

conjunciones = [o for o in oraciones(1) if o[0] == "y"]
valida = all(not verdad(o) or verdad(eliminar_y(o)) for o in conjunciones)
print("conjunciones revisadas:", len(conjunciones), "; la regla nunca falla:", valida)

# Salida:
# profundidad 0: 18 oraciones
# profundidad 1: 360 oraciones
# profundidad 2: 129978 oraciones
# juan ama a maría y no es cierto que maría ama a juan -> True
# sistematicidad, composicional: 1.0
# sistematicidad, tabla memorizada: 0.0
# conjunciones revisadas: 324 ; la regla nunca falla: True
```

## 7. Lo que muestra el programa

**Productividad.** Con tres nombres y dos verbos hay 2 × 3 × 3 = 18 oraciones atómicas. Si N(d) es el número de oraciones con profundidad a lo sumo d, las de profundidad d + 1 son las atómicas, la negación de cada oración anterior y la conjunción de cada par:

$$
N(d+1) = 18 + N(d) + N(d)^{2}
$$

De 18 se pasa a 360 y de 360 a 129 978. Cinco palabras y dos reglas bastan para un crecimiento sin límite.

**Composicionalidad.** La función verdad nunca consulta una lista de oraciones complejas: calcula la verdad de "juan ama a maría y no es cierto que maría ama a juan" a partir de la de sus partes. Esa es la propiedad que la teoría computacional atribuye a la mente: procesos que solo miran la forma y aun así respetan el significado.

**Sistematicidad.** En el lenguaje composicional, cada oración "a R b" viene acompañada de "b R a": la medida da 1.0. La tabla que memorizó nueve oraciones al azar no tiene ninguna estructura que relacione unas con otras, y con la semilla usada en el programa no contiene ningún par invertido: la medida da 0.0. Con otra semilla podría acertar alguno por casualidad, pero nunca por necesidad.

**Inferencia.** La regla que de "p y q" deriva "p" se aplica a las 324 conjunciones de profundidad 1 y nunca lleva de una verdad a una falsedad. Funciona sin saber de qué hablan p y q.

## 8. Objeciones

**¿Dónde está el mentalés?** Nadie ha encontrado en el cerebro símbolos discretos que se combinen como palabras. El defensor responde que la hipótesis es sobre la organización funcional, no sobre la anatomía, como el funcionalismo enseñó: un programa en Python no se ve en los transistores.

**El problema del marco.** Un sistema de símbolos que razona sobre el mundo necesita saber qué cambia y qué permanece igual después de cada acción, y qué información es relevante para cada decisión. Escribir esas reglas resultó enormemente difícil en la inteligencia artificial simbólica. El propio Fodor llegó a pensar que la teoría computacional explica bien los procesos modulares, como el análisis sintáctico, y mal los procesos globales, como decidir qué creer.

**¿De dónde sale el significado?** El sistema manipula símbolos por su forma. Pero ¿qué hace que el símbolo "juan" se refiera a Juan? Para la computadora del programa, el significado lo pusimos nosotros. Este es el problema del anclaje de los símbolos, y es el punto de partida de la habitación china en el módulo 03 y de la teoría del contenido en el módulo 04.

## 9. Por qué importa para la computación

El intérprete de la sección 6 es el corazón de cualquier lenguaje de programación: una gramática que genera infinitas expresiones y una función recursiva que les da valor a partir de sus partes. La pregunta de esta clase reaparece hoy en el aprendizaje automático con otro nombre, la **generalización composicional**: si una red entrenada entiende "salta" y "camina dos veces", ¿entiende "salta dos veces"? Muchos conjuntos de pruebas modernos miden exactamente la sistematicidad que Fodor y Pylyshyn describieron.

## 10. Ejercicios

1. Agrega un tercer verbo al lenguaje. ¿Cuántas oraciones atómicas hay y cuántas de profundidad a lo sumo 1? Calcúlalo con la fórmula antes de ejecutar el programa.
2. Agrega la disyunción "o" a la gramática y a la función verdad. ¿Cómo cambia la fórmula de N(d + 1)?
3. Cambia la semilla de la tabla memorizada y repite la medida de sistematicidad con varias semillas. ¿Qué valores aparecen y por qué la tabla nunca es sistemática de forma garantizada?
4. Escribe la regla de inferencia que de "no es cierto que no es cierto que p" deriva p y comprueba que nunca falla en las oraciones de profundidad 2 que empiezan con dos negaciones.
5. Reconstruye con la forma P1, P2, C el dilema de Fodor y Pylyshyn contra el conexionismo.
6. Un crítico dice: "Los niños no piensan con sistematicidad perfecta; a veces entienden una frase y no su inversa". ¿Refuta eso el argumento? ¿Qué premisa ataca?

## 11. Respuestas razonadas

1. Con tres verbos hay 3 × 3 × 3 = 27 oraciones atómicas. Con la fórmula ajustada, N(1) = 27 + 27 + 27² = 783.
2. La disyunción agrega un par por cada par de oraciones anteriores, así que N(d + 1) = 18 + N(d) + 2 N(d)². Con profundidad 1: 18 + 18 + 648 = 684.
3. Con nueve oraciones elegidas entre 18, la proporción de pares invertidos cambia con la semilla: en las primeras 50 semillas aparecen valores desde 0 hasta 1.0, pasando por 0.33, 0.5, 0.67 y otros. A veces llega a 1.0, pero por casualidad: nada en la tabla obliga a que cada oración venga con su inversa, y con otra semilla la propiedad desaparece. El sistema composicional, en cambio, da 1.0 con cualquier mundo y cualquier vocabulario, porque la sistematicidad se sigue de cómo construye sus oraciones. Esa es la diferencia que el argumento destaca.
4. La regla es: si o empieza con "no" y lo que sigue también, devolver lo que hay dentro. Como verdad(("no", ("no", p))) es not not verdad(p), que es igual a verdad(p), la regla preserva la verdad en todos los casos. Entre las oraciones de profundidad a lo sumo 2 hay 18 de esa forma, una por cada oración atómica, y en las 18 la regla acierta.
5. P1. O las representaciones de una red son composicionales, o no lo son. P2. Si no lo son, la red no explica la sistematicidad del pensamiento. P3. Si lo son, la red es solo una implementación de un sistema de símbolos, y la explicación psicológica está en ese nivel. C. Las redes o fallan como teoría de la mente o no ofrecen una alternativa a los sistemas de símbolos. Las respuestas del módulo 05 atacan P3: sostienen que una red puede tener estructura composicional sin ser una mera implementación.
6. No lo refuta directamente: ataca P1, la afirmación de que el pensamiento es sistemático, al menos en la forma estricta. El defensor puede responder que la sistematicidad describe una capacidad que madura y que las fallas de los niños son de memoria o atención, no de la estructura de sus representaciones. La discusión se vuelve empírica: hay que medir cuánta sistematicidad muestran de hecho las personas, y la respuesta no es "toda".

## 12. Conexión con la investigación

La disputa entre representaciones simbólicas y distribuidas no se ha cerrado; se ha desplazado. Hay programas de investigación que buscan en las redes neuronales profundas estructuras que funcionen como símbolos, otros que combinan redes con módulos simbólicos explícitos, y en neurociencia hay propuestas sobre cómo el cerebro podría vincular roles y contenidos, como quién ama y quién es amado, con patrones de actividad. La pregunta de Fodor sigue siendo la prueba que cualquier teoría de las representaciones tiene que pasar.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "The Language of Thought Hypothesis"](https://plato.stanford.edu/entries/language-thought/) — las tesis de Fodor y los argumentos de productividad y sistematicidad (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — la teoría computacional clásica y sus rivales (inglés).
- [Stanford Encyclopedia of Philosophy, "Connectionism"](https://plato.stanford.edu/entries/connectionism/) — el debate con Fodor y Pylyshyn que retoma el módulo 05 (inglés).

**Libro comercial opcional**

- Fodor, *The Language of Thought* — el libro de 1975 que da nombre a la hipótesis (inglés).
