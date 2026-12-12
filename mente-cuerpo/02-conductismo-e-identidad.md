---
title: "02 · Conductismo y teoría de la identidad"
layout: default
nav_order: 2
permalink: /mente-cuerpo/conductismo-e-identidad/
parent: "01 · Mente y cuerpo"
---
# 02 · Conductismo y teoría de la identidad

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 01 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Explicar el conductismo lógico y por qué prometía disolver el problema mente–cuerpo.
- Presentar las tres objeciones principales al conductismo, incluida la máquina de Ned Block.
- Construir dos programas con la misma conducta en un examen finito y distinta organización interna.
- Explicar la teoría de la identidad entre mente y cerebro y la diferencia entre tipos y casos.
- Formular el argumento de la realización múltiple, que abre paso al funcionalismo.

## 1. Intuición: lo que se ve desde fuera

Si quieres saber si alguien tiene sed, no le abres el cráneo: miras si busca agua, si dice que tiene sed, si bebe con ganas cuando le ofreces un vaso. En la vida diaria atribuimos estados mentales por la conducta. El **conductismo** convierte esa práctica en una tesis: tener un estado mental no es tener algo escondido detrás de la conducta, sino estar dispuesto a comportarse de ciertas maneras.

## 2. El conductismo lógico

En los años cuarenta y cincuenta, Gilbert Ryle y Carl Hempel propusieron que las palabras mentales se pueden traducir a afirmaciones sobre conducta. Decir que el vidrio es frágil es decir que se rompería si lo golpearas; decir que Ana tiene sed sería decir que, si le ofrecieran agua, la bebería, y otras afirmaciones de ese tipo. Los estados mentales serían **disposiciones**: hechos sobre lo que alguien haría en ciertas circunstancias.

Para Ryle, el dualismo cometía un **error categorial**: tratar a la mente como una cosa más, un "fantasma en la máquina", cuando es una manera de describir lo que la máquina hace. La propuesta tenía una ventaja enorme: no hay problema de interacción, porque no hay dos cosas que interactúen.

No hay que confundirlo con el conductismo de la psicología, el de John Watson y B. F. Skinner, que era sobre todo una propuesta de método: estudiar solo estímulos y respuestas observables. El conductismo lógico es una tesis sobre el significado de las palabras mentales.

## 3. Tres objeciones

**La circularidad.** Ana tiene sed, pero no beberá el vaso si cree que está envenenado, o si quiere demostrar que aguanta. Cada traducción de un estado mental a conducta necesita mencionar otros estados mentales: creencias, deseos, intenciones. La traducción nunca termina en conducta pura.

**El superespartano.** Hilary Putnam imaginó una comunidad que siente dolor como nosotros pero que ha aprendido a no expresarlo jamás: ni gestos, ni quejas, ni disposición a quejarse. Si eso es concebible, el dolor no puede ser una disposición a la conducta de dolor. Y al revés, un actor puede tener toda la conducta del dolor sin sentir nada.

**La máquina de Block.** Ned Block propuso en 1981 un experimento que ataca la versión más sofisticada del conductismo, la que dice que ser inteligente es tener la capacidad de responder con sensatez a cualquier pregunta. Imagina una tabla que guarda, para cada conversación posible de una hora, una respuesta sensata escrita de antemano por personas inteligentes. Una máquina que solo consulta esa tabla tendría la capacidad de conversar con sensatez y, sin embargo, no piensa nada: es, en palabras de Block, tan inteligente como una tostadora. Si eso es correcto, la inteligencia depende de cómo se producen las respuestas, no solo de cuáles son. Al sistema se le conoce como *Blockhead*, la cabeza de bloque.

## 4. Ejemplo a mano: cuánto mide la tabla

Supón que en cada turno de una conversación hay k mensajes posibles y que la conversación dura N turnos. La tabla necesita una entrada por cada historia posible de uno, dos y hasta N turnos:

$$
T(N) = \sum_{n=1}^{N} k^{n} = \frac{k^{N+1} - k}{k - 1}
$$

Con k = 10 y N = 3, son 10 + 100 + 1000 = 1110 entradas. Con un vocabulario realista, k es enorme y la tabla crece tan rápido que no cabría en el universo. Block lo sabía y no le importa: su argumento es sobre qué significa ser inteligente, no sobre qué se puede construir. Aun así, el cálculo muestra algo interesante: un sistema que calcula sus respuestas puede comprimir una cantidad de conducta que ninguna tabla podría guardar.

## 5. Ejemplo en Python sin dependencias

Dos sistemas responden un examen de sumas de una cifra. Uno calcula; el otro tiene las cien respuestas guardadas.

```python
# 1. Dos sistemas que suman números de una cifra.
def sumador(a, b):                 # calcula
    return a + b

tabla = {(a, b): a + b for a in range(10) for b in range(10)}
def cabeza_de_bloque(a, b):        # solo busca la respuesta guardada
    return tabla.get((a, b), "no sé")

examen = [(a, b) for a in range(10) for b in range(10)]
aciertos_s = sum(sumador(a, b) == a + b for a, b in examen)
aciertos_t = sum(cabeza_de_bloque(a, b) == a + b for a, b in examen)
print("examen de 100 preguntas:", aciertos_s, "y", aciertos_t)
print("fuera del examen, 12 + 7:", sumador(12, 7), "y", cabeza_de_bloque(12, 7))

# 2. Lo que guarda cada uno por dentro.
print("entradas guardadas por la tabla:", len(tabla))
print("líneas de cálculo del sumador: 1")

# 3. Cuánto crece una tabla de conversación.
#    k mensajes posibles por turno y N turnos: hace falta una entrada
#    por cada historia posible de n turnos, para n de 1 a N.
def tamano_tabla(k, N):
    return sum(k ** n for n in range(1, N + 1))

for k, N in [(10, 3), (1000, 3), (1000, 10)]:
    t = tamano_tabla(k, N)
    print(f"k={k}, N={N}: {t:.3e} entradas")

atomos_universo = 10 ** 80
print("con k=1000 y N=27 supera los átomos del universo:",
      tamano_tabla(1000, 27) > atomos_universo)

# Salida:
# examen de 100 preguntas: 100 y 100
# fuera del examen, 12 + 7: 19 y no sé
# entradas guardadas por la tabla: 100
# líneas de cálculo del sumador: 1
# k=10, N=3: 1.110e+03 entradas
# k=1000, N=3: 1.001e+09 entradas
# k=1000, N=10: 1.001e+30 entradas
# con k=1000 y N=27 supera los átomos del universo: True
```

En el examen son indistinguibles: cien de cien cada uno. La diferencia aparece fuera del examen, donde el sumador generaliza y la tabla no tiene nada que decir. Para un conductista que solo mira las respuestas al examen, los dos sistemas tienen la misma capacidad. La lección se parece a una que conoces del aprendizaje automático: un modelo que memoriza el conjunto de prueba puede tener una puntuación perfecta sin haber aprendido la regla.

## 6. La teoría de la identidad

A finales de los cincuenta, U. T. Place y J. J. C. Smart propusieron una salida distinta: los estados mentales son estados del cerebro. No es que el dolor vaya acompañado de cierta actividad neuronal; el dolor **es** esa actividad, del mismo modo que el relámpago es una descarga eléctrica y el agua es H2O. Son identidades descubiertas por la ciencia, no verdades que se sepan analizando las palabras, y por eso la teoría no tiene que traducir "dolor" a ningún otro vocabulario.

El ejemplo de manual, que hoy sabemos que es demasiado simple, es "el dolor es el disparo de las fibras C". La forma de la tesis es esta: para cada tipo de estado mental M hay un tipo de estado cerebral B tal que

$$
\forall x \, \big( M(x) \leftrightarrow B(x) \big)
$$

y además M y B son la misma propiedad. La teoría resuelve el problema de la interacción, porque las causas mentales son causas físicas, y es compatible con la clausura causal.

## 7. Tipos y casos

Conviene distinguir dos tesis:

- **Identidad de tipos:** cada tipo de estado mental, como el dolor en general, es idéntico a un tipo de estado físico.
- **Identidad de casos:** cada caso concreto de dolor, como el que sentiste ayer, es idéntico a algún estado físico concreto, aunque los dolores de distintas criaturas puedan ser estados físicos de tipos distintos.

La segunda es mucho más débil y casi todos los fisicalistas la aceptan. La primera es la que tiene problemas.

## 8. La realización múltiple

En 1967 Putnam objetó que la identidad de tipos es demasiado restrictiva. Un pulpo parece sentir dolor, pero su sistema nervioso está organizado de una manera muy distinta del nuestro. Si el dolor fuera idéntico a un estado específico de cerebros como el humano, el pulpo no podría sentir dolor; tampoco un extraterrestre hecho de otra química, ni una máquina. Un mismo estado mental parece poder **realizarse** en soportes físicos muy distintos.

- P1. Si el dolor es idéntico a un tipo de estado cerebral B, todo lo que siente dolor está en el estado B.
- P2. Hay criaturas que sienten dolor y no están en el estado B.
- C. Por lo tanto, el dolor no es idéntico a B.

El argumento es válido. La discusión actual se centra en P2: algunos fisicalistas responden que, si se mira con la precisión adecuada, la realización múltiple es menos común de lo que parece, o que se puede identificar el dolor humano con un estado y el del pulpo con otro. La próxima clase presenta la respuesta que tuvo más éxito: definir los estados mentales por lo que hacen, no por aquello de lo que están hechos.

## 9. Por qué importa para la computación

El conductismo es la filosofía implícita en muchas evaluaciones de inteligencia artificial: si el sistema da las respuestas correctas, decimos que sabe. La máquina de Block recuerda que la conducta en un examen finito no basta para saber qué hay dentro. La teoría de la identidad, en cambio, cierra la puerta a las mentes artificiales, porque ata la mente a un tipo de tejido. El funcionalismo será el intento de quedarse con lo mejor de ambas.

## 10. Ejercicios

1. Intenta traducir "Luis cree que va a llover" a pura conducta. ¿En qué paso necesitas mencionar otro estado mental?
2. Calcula T(4) para k = 2 y comprueba el resultado con la fórmula cerrada.
3. ¿Cuántas entradas necesitaría la tabla del código para sumar números de dos cifras? ¿Y de tres?
4. Un crítico dice que la máquina de Block sí es inteligente, porque la inteligencia de quienes escribieron la tabla está en ella. ¿Qué responderías?
5. Explica por qué la teoría de la identidad no sufre el problema de la interacción que tenía Descartes.
6. ¿Es la realización múltiple un argumento contra todo fisicalismo, o solo contra la identidad de tipos?

## 11. Respuestas razonadas

1. "Si le preguntan si va a llover, dirá que sí" falla si Luis quiere mentir; "llevará paraguas" falla si no le importa mojarse. Cada condición necesita añadir que Luis desea algo o cree algo más, y esa es la circularidad.
2. T(4) = 2 + 4 + 8 + 16 = 30. Con la fórmula: (32 − 2) / (2 − 1) = 30.
3. Con dos cifras hay 100 × 100 = 10 000 pares; con tres, 1000 × 1000 = un millón. El sumador sigue siendo una sola línea.
4. Block acepta esa observación: la tabla refleja la inteligencia de sus autores, como un libro refleja la de quien lo escribió. Pero eso muestra justamente su punto: la máquina misma no hace nada inteligente, solo consulta. La inteligencia estaba en el proceso que produjo las respuestas, no en el que las entrega.
5. Porque para ella las causas mentales son causas cerebrales. Cuando tu decisión mueve tu brazo, un estado del cerebro causa un movimiento del cuerpo, y eso es una interacción física ordinaria.
6. Solo contra la identidad de tipos. Es compatible con la identidad de casos: cada dolor del pulpo sería un estado físico del pulpo, aunque no del mismo tipo que los nuestros.

## 12. Conexión con la investigación

La discusión sobre la realización múltiple sigue viva en la filosofía de la neurociencia: hay trabajos que examinan si estructuras distintas, como el cerebro de las aves y la corteza de los mamíferos, realizan las mismas funciones cognitivas. En inteligencia artificial, el problema de la máquina de Block reaparece en la discusión sobre si los modelos de lenguaje memorizan o generalizan, y en el diseño de evaluaciones que no se puedan resolver consultando datos de entrenamiento.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Behaviorism"](https://plato.stanford.edu/entries/behaviorism/) — las variantes del conductismo y sus objeciones (inglés).
- [Stanford Encyclopedia of Philosophy, "The Mind/Brain Identity Theory"](https://plato.stanford.edu/entries/mind-identity/) — Place, Smart y el debate posterior (inglés).
- [Block, "Psychologism and Behaviorism"](https://www.nedblock.us/papers/Psychologism.htm) — el artículo de 1981 con la máquina de la tabla (inglés).

**Libro comercial opcional**

- [Kim, *Philosophy of Mind*](https://www.routledge.com/Philosophy-of-Mind/Kim/p/book/9780813344584) — los capítulos sobre conductismo y teoría de la identidad (inglés).
