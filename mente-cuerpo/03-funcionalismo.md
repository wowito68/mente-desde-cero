---
title: "03 · Funcionalismo y realización múltiple"
layout: default
nav_order: 3
permalink: /mente-cuerpo/funcionalismo/
parent: "01 · Mente y cuerpo"
---
# 03 · Funcionalismo y realización múltiple

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 y 02 de este módulo. Ayuda haber visto una máquina de estados finitos o una neurona de umbral.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir un estado mental por su papel causal: lo que lo produce, lo que produce y cómo se relaciona con otros estados.
- Escribir una tabla de máquina y realizarla de tres maneras físicamente distintas.
- Explicar por qué el funcionalismo acepta la realización múltiple y cómo hace concebible la inteligencia artificial.
- Distinguir el funcionalismo de máquina, el psicofuncionalismo y el funcionalismo analítico.
- Presentar las objeciones de los qualia invertidos y de la nación china, que preparan el módulo 03.

## 1. Intuición: definir por lo que hace

¿Qué es una trampa para ratones? No hay un material ni una forma que todas compartan: las hay de resorte, de pegamento, de jaula. Lo que tienen en común es lo que hacen: reciben un ratón y lo retienen. "Trampa para ratones" es un **concepto funcional**. Lo mismo pasa con "corazón", "reloj" o "memoria de una computadora": cada uno se define por su papel, y ese papel puede cumplirlo una gran variedad de cosas.

El **funcionalismo** propone que los conceptos mentales son así. El dolor sería el estado que suelen causar las lesiones del cuerpo, que produce la creencia de que algo va mal y el deseo de que pare, y que lleva a quejarse y a proteger la zona herida. Cualquier estado que cumpla ese papel, en cualquier soporte, es dolor.

## 2. Qué conserva y qué corrige

El funcionalismo toma una idea de cada teoría anterior y corrige su defecto:

- Del conductismo conserva que los estados mentales se relacionan con entradas y salidas, pero admite estados internos que se causan entre sí. Eso disuelve la objeción de la circularidad: que la sed se defina en relación con creencias y deseos ya no es un problema, porque se define el sistema entero a la vez.
- De la teoría de la identidad conserva que los estados mentales son internos y causalmente eficaces, pero los identifica con papeles, no con un tejido. Eso acepta la realización múltiple: el dolor del pulpo y el nuestro pueden ser físicamente distintos y funcionalmente iguales.

## 3. La tabla de máquina

Putnam formuló la primera versión con las máquinas de estados de la teoría de la computación. Una **tabla de máquina** dice, para cada estado y cada entrada, a qué estado se pasa y qué salida se produce:

$$
\delta : S \times I \to S \times O
$$

donde S es el conjunto de estados, I el de entradas y O el de salidas. Un ejemplo clásico de los manuales es una máquina expendedora. Un refresco cuesta 10 pesos y la máquina acepta monedas de 5 y de 10. Tiene dos estados: S0, cuando no lleva nada, y S5, cuando ya recibió 5.

- En S0, con una moneda de 5: pasa a S5 y no entrega nada.
- En S0, con una moneda de 10: se queda en S0 y entrega un refresco.
- En S5, con una moneda de 5: vuelve a S0 y entrega un refresco.
- En S5, con una moneda de 10: vuelve a S0 y entrega un refresco y 5 de cambio.

Lo importante es que S5 no se define por ser un engrane o un voltaje, sino por su lugar en la tabla: es el estado que una moneda de 5 produce desde S0 y que hace que la siguiente moneda de 5 dé un refresco. Para el funcionalismo de máquina, tener una mente es realizar una tabla de este tipo, enormemente más grande, y estar en un estado mental es estar en uno de sus estados.

## 4. Ejemplo a mano: la tabla como circuito

Codifica el estado con un bit s, que vale 1 en S5, y la moneda con un bit c, que vale 1 si es de 10. Mirando la tabla:

- Hay refresco cuando c vale 1 o s vale 1: es un O lógico.
- Hay cambio cuando c y s valen 1: es un Y lógico.
- El siguiente estado es S5 solo si la máquina estaba en S0 y entró una moneda de 5: ni c ni s.

Cada una de esas compuertas se puede hacer con una neurona de umbral, la de McCulloch y Pitts, que se activa cuando la suma ponderada de sus entradas alcanza un umbral θ:

$$
y = H\left( \sum_i w_i x_i - \theta \right)
$$

donde H vale 1 si su argumento es mayor o igual que cero y 0 si no. Con pesos 1 y 1, el umbral 0.5 da el O lógico y el umbral 1.5 da el Y. Con pesos −1 y −1 y umbral −0.5, la neurona se activa solo cuando ambas entradas valen cero.

## 5. Ejemplo en Python sin dependencias

El programa realiza la misma máquina de cuatro maneras: como diccionario, como tres neuronas de umbral, como una alcancía que suma dinero y como una tabla gigante que guarda la respuesta para cada historia completa de monedas, al estilo de la máquina de Block.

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

Las cuatro realizaciones dan las mismas salidas en las 510 secuencias de hasta ocho monedas. Las tres primeras, además, comparten la organización: usan dos estados internos que se corresponden uno a uno, S0 con s = 0 y con un total de 0, S5 con s = 1 y con un total de 5, y en las tres esos estados se transforman igual ante cada moneda. Son **funcionalmente isomorfas**: para el funcionalista, están en los mismos estados aunque estén hechas de cosas diferentes.

La cuarta tiene la misma conducta, pero no esa organización: su estado interno es la historia completa, que crece con cada moneda, y para cubrir historias de hasta ocho monedas necesita 510 entradas. Esto muestra en pequeño la diferencia entre el funcionalismo y el conductismo. El conductismo solo mira entradas y salidas; el funcionalismo exige además una estructura de estados internos y transiciones, y por eso puede negar que la máquina de Block piense.

## 6. Tres funcionalismos

- **Funcionalismo de máquina:** la mente es una tabla de máquina, como la de esta clase pero con probabilidades. Es la versión original de Putnam.
- **Psicofuncionalismo:** los papeles funcionales los describe la psicología científica. Si la ciencia cognitiva descubre que la memoria de trabajo tiene cierta capacidad y cierta dinámica, eso forma parte de lo que es la memoria de trabajo. Es la versión de Jerry Fodor y Zenon Pylyshyn.
- **Funcionalismo analítico:** los papeles se obtienen de lo que todos sabemos sobre la mente, la llamada psicología popular: que los golpes causan dolor, que el dolor hace quejarse, que quien quiere agua y cree que hay agua en el vaso tiende a beberla. Es la versión de David Lewis y David Armstrong.

## 7. Por qué hace pensable la inteligencia artificial

Si la mente es una organización funcional, no importa si la realiza carbono o silicio; importa qué estados hay y cómo se transforman. Esta tesis, llamada **independencia del sustrato**, es la base filosófica de la ciencia cognitiva clásica y de buena parte de la inteligencia artificial: si se reproduce la organización correcta, se reproduce la mente. El módulo 02 desarrolla esta idea con las máquinas de Turing y la hipótesis de los sistemas de símbolos.

## 8. Objeciones que prepararán el módulo 03

**Los qualia invertidos.** Imagina a alguien cuya experiencia del rojo es como tu experiencia del verde, y al revés, pero que nombra los colores, los distingue y reacciona ante ellos exactamente como tú. Funcionalmente son idénticos y, sin embargo, parece que sus experiencias difieren. Si eso es posible, el carácter cualitativo de la experiencia no queda fijado por la función.

**La nación china.** Block imaginó que toda la población de China se organiza para realizar la tabla de máquina de un cerebro humano: cada persona sigue unas pocas instrucciones y se comunica por radio con otras. El sistema completo sería funcionalmente isomorfo a ti. ¿Sentiría dolor la nación entera? A muchos les parece absurdo, y si lo es, la organización funcional no basta para la experiencia.

**El problema de la descripción.** Casi cualquier sistema físico complejo, como una pared o una tormenta, se puede describir de forma que realice alguna tabla de máquina. Si realizar una tabla es tan barato, el funcionalismo necesita decir qué cuenta como una realización genuina; la respuesta suele apelar a las relaciones causales contrafácticas, no solo a la secuencia de estados que de hecho ocurre.

Estas objeciones no dicen que el funcionalismo falle para las creencias o los deseos; apuntan a la conciencia. Esa es la división del trabajo que verás en el módulo 03, con la habitación china y el problema difícil.

## 9. Por qué importa para la computación

El funcionalismo es, quizá sin saberlo, la filosofía de quien diseña sistemas: un programa se define por su especificación y puede correr en cualquier máquina que la cumpla. La comparación entre la tabla de historias y las otras tres realizaciones es también una lección de ingeniería: dos sistemas con la misma conducta observada pueden diferir enormemente en memoria, en capacidad de generalizar y en cómo se comportan ante algo nuevo.

## 10. Ejercicios

1. Agrega a la máquina monedas de 2 pesos, con el mismo precio de 10. ¿Cuántos estados necesita la tabla mínima?
2. Comprueba a mano la neurona que calcula el siguiente estado: escribe sus cuatro casos de entrada y su salida.
3. Escribe una quinta realización de la máquina original que no use números ni bits: por ejemplo, con una lista que guarda una moneda pendiente. Compruébala con el mismo examen.
4. ¿Por qué la tabla de historias no es funcionalmente isomorfa a la tabla de dos estados, si da las mismas salidas?
5. Formula con la forma P1, P2, C el argumento de los qualia invertidos contra el funcionalismo.
6. Un funcionalista responde a la nación china que nuestra intuición se equivoca porque el sistema es demasiado grande y lento para imaginarlo bien. ¿Te convence? Da una razón a favor y una en contra.

## 11. Respuestas razonadas

1. Con monedas de 2, 5 y 10, lo que importa es cuánto lleva acumulado la máquina antes de llegar a 10: puede llevar 0, 2, 4, 5, 6, 7, 8 o 9, porque las combinaciones de 2 y 5 alcanzan todos esos totales. Son ocho estados. Si se exige que nunca acepte de más, la tabla cambia; vale la pena discutir el diseño.
2. Con pesos −1 y −1 y umbral −0.5: si c y s valen 0, la suma es 0, que alcanza el umbral, y la salida es 1. En los otros tres casos la suma es −1 o −2 y la salida es 0. Solo se pasa a S5 desde S0 con una moneda de 5.
3. Una opción: una lista vacía representa S0; al recibir 5 con la lista vacía, se agrega un elemento y no se entrega nada; en cualquier otro caso se vacía la lista y se entrega lo que dicta la tabla. Debe dar True en las 510 secuencias y usar dos estados.
4. Porque el isomorfismo funcional exige una correspondencia entre estados que respete las transiciones. La tabla de historias tiene un estado distinto para cada historia, y muchas historias diferentes, como 5 y 10 o 10 sola, llevan al mismo estado de la máquina de dos estados. Hay una función que lleva cada historia al estado S0 o S5, pero no es uno a uno: la tabla de historias distingue lo que la máquina no distingue.
5. P1. Si el funcionalismo es verdadero, dos sistemas funcionalmente idénticos tienen las mismas experiencias. P2. Es posible que dos sistemas funcionalmente idénticos tengan experiencias de color invertidas. C. Por lo tanto, el funcionalismo es falso. La discusión suele centrarse en P2: un funcionalista puede argumentar que, como los colores tienen relaciones asimétricas entre sí, una inversión perfecta no es posible.
6. A favor: las intuiciones sobre sistemas que no podemos imaginar bien son poco fiables, y un cerebro también parece una colección de células sin experiencia si se mira de cerca. En contra: el argumento no depende del tamaño, sino de que no vemos cómo las relaciones entre las partes producirían una experiencia, y esa dificultad parece la misma a cualquier escala.

## 12. Conexión con la investigación

El funcionalismo sigue siendo la posición mayoritaria en ciencia cognitiva, y la pregunta sobre qué cuenta como realizar un cómputo es hoy un área propia, la teoría de la implementación, con propuestas que exigen estructura causal y no solo una correspondencia de estados. En neurociencia computacional, comparar modelos con cerebros mediante el análisis de similitud de representaciones es, en el fondo, preguntar si dos sistemas comparten organización funcional aunque estén hechos de cosas distintas.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Functionalism"](https://plato.stanford.edu/entries/functionalism/) — las tres variantes y las objeciones principales (inglés).
- [Stanford Encyclopedia of Philosophy, "Multiple Realizability"](https://plato.stanford.edu/entries/multiple-realizability/) — el argumento de Putnam y el debate actual (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — el paso del funcionalismo a la mente como cómputo, que abre el módulo 02 (inglés).

**Libro comercial opcional**

- [Kim, *Philosophy of Mind*](https://www.routledge.com/Philosophy-of-Mind/Kim/p/book/9780813344584) — el capítulo sobre funcionalismo (inglés).
