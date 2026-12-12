---
title: "01 · El problema mente–cuerpo y el dualismo"
layout: default
nav_order: 1
permalink: /mente-cuerpo/dualismo/
parent: "01 · Mente y cuerpo"
---
# 01 · El problema mente–cuerpo y el dualismo

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** ninguno. Para el código basta saber leer funciones y diccionarios de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Formular el problema mente–cuerpo y distinguir lo mental de lo físico por sus rasgos típicos.
- Reconstruir tres argumentos clásicos a favor del dualismo de sustancias.
- Detectar la falacia del enmascarado con la ley de Leibniz y comprobarla con un programa.
- Explicar el problema de la interacción y el principio de clausura causal de lo físico.
- Distinguir el dualismo de sustancias, el dualismo de propiedades y el epifenomenismo.

## 1. Intuición: dos descripciones de lo mismo, o de dos cosas

Piensa en un pinchazo en el dedo. Desde dentro, hay un dolor agudo, localizado, desagradable, que solo tú sientes de esa manera. Desde fuera, un neurólogo podría describir receptores que se activan, señales que viajan por la médula y regiones de la corteza que cambian su actividad. La primera descripción habla de cómo se siente; la segunda, de lo que pasa. El **problema mente–cuerpo** pregunta qué relación hay entre ambas: si el dolor es esa actividad, si la acompaña, si la causa o si es otra cosa.

La pregunta no es solo académica. Si la mente es actividad del cerebro, en principio se puede estudiar con los métodos de la neurociencia y quizá reproducir en otro soporte, como una computadora. Si no lo es, habrá algo de nosotros que ninguna simulación capture.

## 2. Qué hace mental a un estado

No hay una definición aceptada por todos, pero los estados mentales suelen reunir algunos de estos rasgos:

- **Intencionalidad:** muchos son acerca de algo. Una creencia es sobre la lluvia; un deseo, sobre un café.
- **Carácter cualitativo:** algunos tienen una manera de sentirse, como el rojo de un atardecer o el sabor de la canela. A esos aspectos se les llama **qualia**.
- **Acceso privilegiado:** cada quien parece saber de sus propios estados de un modo que no tiene sobre los ajenos.
- **Unidad:** ves, oyes y piensas a la vez, y todo eso le pasa a un mismo sujeto.

Los estados físicos, en cambio, se describen por su posición, su masa, su carga, su actividad eléctrica: rasgos públicos que cualquiera con el instrumento adecuado puede medir. El problema es encajar las dos listas.

## 3. El dualismo de sustancias

René Descartes defendió en el siglo XVII que existen dos clases de sustancias: la **materia**, cuya esencia es ocupar espacio, y la **mente**, cuya esencia es pensar. Tú serías, ante todo, una mente unida a un cuerpo. Sus argumentos siguen siendo un buen entrenamiento, porque cada uno falla, si falla, de una manera instructiva.

**El argumento de la duda.**

- P1. Puedo dudar de que mi cuerpo exista: podría estar soñando.
- P2. No puedo dudar de que mi mente exista: dudar ya es pensar.
- C. Por lo tanto, mi mente no es mi cuerpo.

**El argumento de la concebibilidad.**

- P1. Puedo concebir con claridad que mi mente exista sin mi cuerpo.
- P2. Lo que puedo concebir con claridad es posible.
- P3. Si es posible que A exista sin B, entonces A no es idéntico a B.
- C. Por lo tanto, mi mente no es idéntica a mi cuerpo.

**El argumento de la divisibilidad.**

- P1. Todo cuerpo es divisible en partes.
- P2. La mente no tiene partes: no hay media creencia ni un tercio de un deseo.
- C. Por lo tanto, la mente no es un cuerpo.

## 4. La ley de Leibniz y la falacia del enmascarado

Los tres argumentos se apoyan en el mismo principio: si dos cosas son idénticas, tienen exactamente las mismas propiedades. Es la **ley de Leibniz** o indiscernibilidad de los idénticos:

$$
\forall x \, \forall y \, \big( x = y \rightarrow ( F(x) \leftrightarrow F(y) ) \big)
$$

La ley es correcta cuando F es una propiedad de la cosa misma, como su masa o su posición. Falla cuando F depende de cómo pensamos en la cosa. Lois Lane cree que Superman vuela y cree que Clark Kent no vuela; de eso no se sigue que sean dos personas. "Ser algo que Lois cree que vuela" no es una propiedad del hombre, sino de la manera en que Lois lo nombra. Usar la ley de Leibniz con propiedades así es la **falacia del enmascarado**: no reconozco al enmascarado, sí reconozco a mi padre, luego el enmascarado no es mi padre.

El argumento de la duda tiene exactamente esa forma. "Ser algo de cuya existencia puedo dudar" depende de mi perspectiva, así que de las premisas no se sigue la conclusión. El argumento de la concebibilidad es más fuerte, porque no habla de lo que creo, sino de lo que es posible; ahí la discusión se traslada a P2, la idea de que concebir algo garantiza que sea posible.

## 5. Ejemplo a mano: contar contraejemplos

Un argumento es inválido si existe al menos una situación en la que sus premisas son verdaderas y su conclusión falsa. Para el argumento de la duda, imagina un mundo con un solo objeto y dos nombres, "mente" y "cuerpo", que apuntan a ese mismo objeto. Si la propiedad P se asigna a los nombres, puede valer para "mente" y no para "cuerpo": las premisas se cumplen y, sin embargo, los dos nombres designan lo mismo. Ese mundo basta como contraejemplo. Si P se asigna a los objetos, no hay manera: si los dos nombres apuntan al mismo objeto, P vale para ambos o para ninguno.

## 6. Ejemplo en Python sin dependencias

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

## 7. El problema de la interacción

En 1643 la princesa Isabel de Bohemia le escribió a Descartes una pregunta que todavía no tiene una respuesta aceptada por los dualistas: si la mente no ocupa espacio ni tiene masa, ¿cómo puede mover un cuerpo? Empujar algo parece requerir contacto, y la mente cartesiana no puede tocar nada.

La física moderna agrava el problema con el principio de **clausura causal de lo físico**: todo efecto físico que tiene causa tiene una causa física suficiente. Si eso es verdad y la decisión de levantar el brazo es no física, la decisión sobra, porque las neuronas ya tenían una causa física completa para mover el músculo. El dualista tiene tres salidas, todas costosas: negar la clausura, aceptar que el efecto está causado dos veces o aceptar que la mente no causa nada.

## 8. Variantes del dualismo

- **Dualismo de sustancias:** dos clases de cosas, la mente y la materia. Es la posición de Descartes.
- **Dualismo de propiedades:** una sola clase de cosas, las físicas, pero con dos clases de propiedades. El cerebro tendría propiedades físicas y, además, propiedades mentales que no se reducen a ellas. David Chalmers defiende una versión de esta idea para la conciencia, que veremos en el módulo 03.
- **Epifenomenismo:** las propiedades mentales existen, pero no causan nada; son como el humo de una locomotora, que acompaña a la máquina sin moverla. Respeta la clausura causal, pero tiene una consecuencia extraña: tus palabras sobre tu dolor no estarían causadas por el dolor.

La alternativa general es el **fisicalismo**: todo lo que existe es físico o depende de lo físico. Las próximas dos clases examinan tres maneras de desarrollarlo.

## 9. Por qué importa para la computación

Si el dualismo de sustancias fuera verdadero, ninguna máquina hecha de materia podría tener mente, por más bien que imitara la conducta humana. Si el fisicalismo es verdadero, queda abierta la pregunta de qué rasgo físico importa: la química del carbono, la estructura del cerebro o la organización de sus procesos. Esa pregunta es la que el funcionalismo de la clase 03 responde de una forma que hace concebible la inteligencia artificial.

## 10. Ejercicios

1. Escribe con la forma P1, P2, C el argumento del enmascarado, y señala qué propiedad hace el papel de F.
2. ¿Es válido este argumento? "El agua es potable. El H2O es una sustancia que un niño de cinco años no sabe nombrar. El agua es una sustancia que un niño de cinco años sabe nombrar. Por lo tanto, el agua no es H2O."
3. En el argumento de la concebibilidad, ¿qué premisa atacarías y con qué ejemplo?
4. Responde al argumento de la divisibilidad con un caso clínico: ¿qué pasa en los pacientes con el cuerpo calloso seccionado?
5. Modifica el programa para que haya tres objetos. ¿Cuántos contraejemplos encuentra cada versión?
6. Explica con tus palabras por qué el epifenomenismo hace difícil explicar que hablemos de la conciencia.

## 11. Respuestas razonadas

1. P1: no sé quién es el enmascarado. P2: sé quién es mi padre. C: el enmascarado no es mi padre. La propiedad F es "ser alguien a quien yo reconozco", que depende de cómo se me presenta la persona y no de la persona.
2. No es válido. Comete la misma falacia: "ser algo que un niño sabe nombrar" depende de la palabra usada, no de la sustancia. La primera premisa, además, no interviene.
3. Lo más común es atacar P2. Alguien que no sabe química puede concebir que el agua no sea H2O y, sin embargo, no es posible que el agua no sea H2O. Concebir algo puede reflejar lo que ignoramos, no lo que es posible.
4. En esos pacientes, cada hemisferio puede recibir información que el otro no tiene y actuar en consecuencia, de modo que la unidad de la mente parece poder dividirse, al menos en parte. Eso debilita P2.
5. Con tres objetos hay nueve maneras de asignar los dos nombres, y en tres de ellas apuntan al mismo objeto. La versión con propiedades de los objetos sigue sin contraejemplos. La de los nombres encuentra tres: uno por cada objeto compartido, con P igual a la propiedad que solo tiene el nombre "mente".
6. Si la conciencia no causa nada, tampoco causa que digamos "estoy consciente". Nuestras afirmaciones sobre ella serían las mismas aunque no existiera, y entonces cuesta ver cómo podrían ser conocimiento de ella.

## 12. Conexión con la investigación

El problema de la interacción reaparece hoy en el debate sobre la causalidad mental, y el argumento de la concebibilidad volvió con fuerza en los años noventa con los "zombis filosóficos" de Chalmers: seres físicamente idénticos a nosotros pero sin experiencia. En neurociencia, los estudios con pacientes de cerebro dividido y con estimulación cerebral directa son la fuente principal de datos sobre la unidad de la conciencia y la relación entre actividad neuronal y experiencia.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Dualism"](https://plato.stanford.edu/entries/dualism/) — panorama de las variantes del dualismo y sus argumentos (inglés).
- [Stanford Encyclopedia of Philosophy, "Qualia: The Knowledge Argument"](https://plato.stanford.edu/entries/qualia-knowledge/) — anticipa el argumento del conocimiento del módulo 03 (inglés).
- [Chalmers, "Facing Up to the Problem of Consciousness"](https://consc.net/papers/facing.html) — el artículo de 1995 que presenta el problema difícil (inglés).

**Libro comercial opcional**

- [Kim, *Philosophy of Mind*](https://www.routledge.com/Philosophy-of-Mind/Kim/p/book/9780813344584) — manual de referencia; los primeros capítulos tratan el dualismo y la causalidad mental (inglés).
