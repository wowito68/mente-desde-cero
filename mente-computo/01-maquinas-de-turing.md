---
title: "01 · Máquinas de Turing y la tesis de Church y Turing"
layout: default
nav_order: 1
permalink: /mente-computo/maquinas-de-turing/
parent: "02 · La mente como cómputo"
---
# 01 · Máquinas de Turing y la tesis de Church y Turing

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** el módulo 01, sobre todo la clase de funcionalismo y su tabla de máquina.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir una máquina de Turing y seguir su ejecución a mano.
- Programar en Python un simulador y una máquina que suma 1 a un número binario.
- Explicar qué afirma la tesis de Church y Turing y qué no afirma sobre la mente.
- Reconstruir el argumento de que el problema de la detención no tiene solución mecánica.
- Encontrar por búsqueda exhaustiva el castor afanoso de dos estados y entender por qué esa búsqueda no se puede generalizar.

## 1. Intuición: un empleado con lápiz y reglas

En 1936, Alan Turing quiso precisar una idea que los matemáticos usaban sin definir: la de un procedimiento **efectivo**, uno que se puede seguir sin ingenio, solo obedeciendo reglas. Su punto de partida fue una persona que calcula con lápiz y papel. Esa persona mira unos pocos símbolos a la vez, recuerda en qué parte del procedimiento va, escribe o borra un símbolo y desplaza la atención un poco. Turing redujo cada uno de esos rasgos a su mínimo y obtuvo una máquina.

Lo notable del punto de partida es que ya es una idea sobre la mente: la máquina de Turing se diseñó como modelo de lo que hace una persona cuando calcula. La pregunta de este módulo es si se puede invertir la dirección, y decir que lo que hace una mente en general es calcular.

## 2. La definición

Una máquina de Turing tiene:

- Una **cinta** infinita dividida en casillas; cada casilla tiene un símbolo de un alfabeto finito Γ, que incluye un símbolo en blanco.
- Un **cabezal** que lee la casilla en la que está.
- Un conjunto finito Q de **estados**, con un estado inicial y un estado de detención.
- Una **tabla de transición** que, para el estado actual y el símbolo leído, dice qué escribir, hacia dónde moverse y a qué estado pasar:

$$
\delta : Q \times \Gamma \to \Gamma \times \{L, R\} \times Q
$$

L significa izquierda y R derecha. La máquina empieza en el estado inicial, aplica la tabla una y otra vez, y se detiene si llega al estado de detención. Puede no detenerse nunca.

Compárala con la tabla de máquina de la clase de funcionalismo. La diferencia esencial es la cinta: una memoria externa sin límite. La máquina expendedora solo podía estar en dos estados; una máquina de Turing tiene finitos estados, pero su cinta puede guardar cualquier cantidad de información.

## 3. Ejemplo a mano: sumar 1 en binario

Queremos que la máquina reciba un número binario, por ejemplo 1011, que es 11, y lo convierta en 1100, que es 12. La estrategia es la que usarías a mano: ir al último dígito y sumar con acarreo de derecha a izquierda.

- Estado A, ir al final: con 0 o con 1, deja el símbolo y avanza a la derecha. Con blanco, retrocede una casilla y pasa a B.
- Estado B, sumar con acarreo: con 1, escribe 0 y sigue a la izquierda, porque el acarreo continúa. Con 0, escribe 1 y se detiene. Con blanco, escribe 1 y se detiene: el número creció un dígito, como 111 + 1 = 1000.

Sigue 1011 a mano: A recorre los cuatro dígitos y encuentra el blanco (5 pasos), B cambia los dos últimos 1 por 0 (2 pasos) y cambia el 0 por 1 y se detiene (1 paso). En total, 8 pasos.

## 4. Una máquina que lee máquinas

Turing dio un paso más. La tabla de una máquina se puede escribir como una lista de símbolos y ponerse en la cinta. Entonces es posible construir una **máquina universal**: una sola máquina que lee en su cinta la descripción de cualquier otra y la imita paso a paso. El programa y los datos viven en la misma memoria y los maneja el mismo mecanismo. Es la idea de la computadora de programa almacenado, y es también la razón por la que el simulador de la sección 6 funciona: una función de Python que recibe una tabla como dato y la ejecuta es, en pequeño, una máquina universal.

Para la filosofía de la mente, la universalidad tiene una consecuencia llamativa. Si la mente es una máquina de Turing, cualquier computadora con memoria suficiente podría ejecutarla. Esa es la independencia del sustrato que el funcionalismo anunciaba, ahora con una prueba matemática detrás.

## 5. La tesis de Church y Turing

Ese mismo año, Alonzo Church propuso otra definición de procedimiento efectivo, con su cálculo lambda, y pronto se demostró que ambas definen exactamente las mismas funciones. A esa coincidencia se sumaron otras: todas las definiciones razonables de cómputo que se han propuesto resultan equivalentes. La **tesis de Church y Turing** afirma que todo lo que se puede calcular por un procedimiento efectivo lo puede calcular una máquina de Turing.

Es una tesis y no un teorema, porque "procedimiento efectivo" es una noción informal. Y aquí está la confusión que conviene evitar desde el principio. La tesis habla de lo que puede hacer **una persona que sigue reglas**. No dice que todo lo que hace la naturaleza, ni todo lo que hace un cerebro, sea calculable por una máquina de Turing. Pasar de la tesis a "la mente es una máquina de Turing" es un salto que requiere argumentos adicionales. Jack Copeland, en la entrada de la Stanford Encyclopedia sobre la tesis, insiste en que muchas versiones que circulan con el nombre de Church y Turing son parientes lejanas de la original.

## 6. Ejemplo en Python sin dependencias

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

## 7. Lo que muestra el castor afanoso

Con n estados y dos símbolos, cada una de las 2n casillas de la tabla elige un símbolo para escribir, una dirección y uno de los n estados o la detención:

$$
N(n) = \big(4\,(n + 1)\big)^{2n}
$$

Para n = 2 son 12⁴ = 20 736 máquinas, y el programa las prueba todas. Entre las que se detienen, ninguna deja más de 4 unos en la cinta ni tarda más de 6 pasos. Esos dos números son el castor afanoso de dos estados: Σ(2) = 4 y S(2) = 6. El límite de 100 pasos del programa basta porque S(2) = 6: cualquier máquina de dos estados que se detiene lo hace en 6 pasos o menos, y las que siguen corriendo después de 100 no se detendrán nunca.

Esa última frase es la trampa. Para n = 2 sabemos cuál es el límite seguro porque alguien ya lo demostró. Para n en general no hay manera mecánica de saberlo: si hubiera una función calculable que acotara S(n), podríamos decidir si cualquier máquina se detiene, corriéndola ese número de pasos. Por eso S(n) crece más rápido que cualquier función calculable. Para cinco estados, un proyecto colaborativo terminó en 2024 una demostración verificada por computadora de que S(5) = 47 176 870; para seis estados se sabe que el valor es astronómicamente mayor.

## 8. El problema de la detención

¿Existe una máquina que, dada la descripción de cualquier máquina y su entrada, diga si se detendrá? Turing demostró que no. El argumento, en la versión que usa el programa:

- P1. Supón que existe un decisor d que, para cualquier programa p, responde correctamente si p se detiene o se queda en un bucle.
- P2. Con d se puede construir un programa g que pregunta a d qué hará g y hace lo contrario: si d dice que g se detiene, g entra en un bucle; si dice que no se detiene, g se detiene.
- P3. Entonces d se equivoca sobre g, sea cual sea su respuesta.
- C. Ningún decisor acierta con todos los programas.

El programa de la sección 6 no prueba el teorema, porque solo examina tres candidatos; ilustra por qué ningún candidato puede escapar. Para cada uno, g se construye a partir de d y lo contradice. La estructura es la misma del argumento diagonal de Cantor y del teorema de incompletitud de Gödel.

## 9. ¿Dice algo sobre la mente?

Algunos filósofos, como John Lucas en 1961 y después Roger Penrose, argumentaron que los teoremas de limitación muestran que la mente no es una máquina: una persona puede "ver" que la oración de Gödel de un sistema es verdadera, y la máquina que corresponde a ese sistema no puede demostrarla. Turing anticipó esta objeción en 1950 y la llamó la objeción matemática.

La respuesta más común tiene dos partes. Primero, el argumento supone que la persona sabe que el sistema es consistente, y no hay razón para pensar que conocemos con certeza la consistencia del sistema que nos describiría. Segundo, el teorema dice que ninguna máquina acierta en **todos** los casos, no que una persona sí lo haga; nosotros tampoco decidimos todos los casos. La conclusión prudente es que los resultados de Turing ponen límites a cualquier sistema que siga reglas, y que no está demostrado que las mentes humanas escapen a esos límites ni que estén sujetas a ellos.

## 10. Por qué importa para la computación

El simulador de la sección 6 es la prueba más corta de la universalidad: la misma función ejecuta la suma binaria y las veinte mil máquinas del castor afanoso, sin cambiar una línea. Y el problema de la detención explica limitaciones prácticas que cualquier programador conoce: no hay un analizador estático que diga con certeza si un programa arbitrario termina, y por eso los compiladores y los verificadores trabajan con aproximaciones que a veces responden "no sé".

## 11. Ejercicios

1. Sigue a mano la máquina de sumar 1 con la entrada 111. ¿Cuántos pasos da y en qué estado está en cada uno?
2. Escribe una máquina que reciba una cadena de unos, como 111, y la deje con un 1 más al final. ¿Cuántos estados necesita?
3. Modifica el programa para contar cuántas de las 20 736 máquinas se detienen en exactamente un paso. Explica el número sin ejecutar el programa.
4. ¿Por qué la tesis de Church y Turing no es un teorema? ¿Qué haría falta para refutarla?
5. Formula con la forma P1, P2, C el argumento de Lucas contra el mecanicismo e indica la premisa que la respuesta de la sección 9 rechaza.
6. Un compañero dice: "Como un cerebro es un sistema físico y todo sistema físico se puede simular, la tesis de Church y Turing demuestra que la mente es un programa". Encuentra dos saltos en el argumento.

## 12. Respuestas razonadas

1. A lee los tres 1 y avanza (3 pasos), encuentra el blanco y retrocede pasando a B (1 paso). B cambia los tres 1 por 0 moviéndose a la izquierda (3 pasos) y encuentra un blanco, donde escribe 1 y se detiene (1 paso). Son 8 pasos, y la cinta queda en 1000.
2. Basta con un estado de trabajo: con 1 avanza a la derecha y sigue en el mismo estado; con blanco escribe 1 y se detiene. Un estado más la detención.
3. Una máquina se detiene en un paso si su primera transición, la del estado A con blanco, va directamente a la detención. Esa casilla tiene 2 × 2 = 4 opciones con detención, y las otras tres casillas pueden ser cualquiera de las 12 opciones: 4 × 12³ = 6 912 máquinas.
4. Porque relaciona una noción matemática, la de máquina de Turing, con una informal, la de procedimiento efectivo, y solo se pueden demostrar teoremas sobre nociones definidas. Para refutarla habría que mostrar un procedimiento que cualquiera reconocería como efectivo, seguible con reglas y sin ingenio, que calculara una función que ninguna máquina de Turing calcula.
5. P1. Para cualquier máquina M que pretenda modelar la mente, hay una oración que M no puede demostrar y que una persona puede reconocer como verdadera. P2. Si la mente fuera M, la persona no podría hacer nada que M no haga. C. La mente no es M, para ninguna M. La respuesta rechaza P1: reconocer esa oración como verdadera exige saber que M es consistente, y no está claro que podamos saberlo sobre la máquina que nos describiría.
6. Primero, que un sistema se pueda simular no significa que sea un cómputo: una simulación del clima no moja. Segundo, la tesis habla de procedimientos efectivos seguidos por una persona, no de todo proceso físico; que todo sistema físico sea simulable por una máquina de Turing es una tesis distinta y discutida, sobre todo para sistemas continuos o cuánticos.

## 13. Conexión con la investigación

La pregunta de qué significa que un sistema físico calcule, y no solo que se pueda describir como si calculara, es hoy un área activa de la filosofía de la computación, con propuestas mecanicistas que exigen partes con funciones específicas. En neurociencia computacional, la pregunta reaparece cuando se discute si las redes neuronales recurrentes implementan algoritmos definidos o si "algoritmo" es solo una descripción útil de su dinámica.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Turing Machines"](https://plato.stanford.edu/entries/turing-machine/) — definición, máquina universal e historia (inglés).
- [Stanford Encyclopedia of Philosophy, "The Church-Turing Thesis"](https://plato.stanford.edu/entries/church-turing/) — qué dice la tesis y las confusiones frecuentes sobre ella (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — de la máquina de Turing a la mente como cómputo (inglés).

**Libro comercial opcional**

- Petzold, *The Annotated Turing* — el artículo de 1936 de Turing comentado línea por línea (inglés).
