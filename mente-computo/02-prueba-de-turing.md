---
title: "02 · La prueba de Turing y sus objeciones"
layout: default
nav_order: 2
permalink: /mente-computo/prueba-de-turing/
parent: "02 · La mente como cómputo"
---
# 02 · La prueba de Turing y sus objeciones

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** la clase 01 de este módulo y la clase de conductismo del módulo 01.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Describir el juego de la imitación tal como Turing lo propuso en 1950 y distinguirlo de sus versiones populares.
- Explicar por qué Turing cambió la pregunta "¿pueden pensar las máquinas?" por otra que se puede poner a prueba.
- Clasificar las nueve objeciones que Turing respondió y evaluar las más fuertes.
- Programar una versión mínima de ELIZA y ver por qué engaña a veces y falla pronto.
- Calcular cuántas conversaciones hacen falta para que el resultado de una prueba signifique algo, e interpretar el estudio de 2025 con modelos de lenguaje.

## 1. Intuición: cambiar la pregunta

"¿Pueden pensar las máquinas?" Turing empezó su artículo de 1950, "Computing Machinery and Intelligence", diciendo que la pregunta era demasiado vaga para discutirla: depende de lo que cada quien entienda por "máquina" y por "pensar". Propuso sustituirla por un juego en el que nadie necesita definir el pensamiento, solo reconocerlo.

El juego tiene tres participantes: un interrogador, una persona y una máquina, en cuartos separados y comunicados solo por texto. El interrogador hace preguntas a los dos y al final debe decir cuál es la máquina. La máquina gana si el interrogador se equivoca tan a menudo como lo haría ante dos personas.

## 2. La predicción de Turing

Turing no dijo que en 1950 hubiera máquinas que ganaran el juego. Hizo una predicción cuantitativa: en unos cincuenta años, decía, se podría programar una computadora para jugar tan bien que un interrogador promedio no tendría más del 70 % de probabilidad de identificarla correctamente después de cinco minutos de preguntas.

Fíjate en lo modesto del criterio. No pide que el interrogador falle siempre, sino que acierte a lo sumo 7 de cada 10 veces. Y no pide conversaciones largas, sino cinco minutos. Mucho de la discusión posterior viene de leer la prueba como algo más exigente o menos exigente de lo que Turing escribió.

## 3. ¿Es una prueba conductista?

La prueba juzga solo por la conducta verbal, y por eso parece un criterio conductista como los de la clase 02 del módulo anterior. Hay dos maneras de leerla:

- **Como definición:** pensar es, por definición, pasar la prueba. Esta lectura hereda los problemas del conductismo. La máquina de Block, la tabla gigante que guarda una respuesta para cada conversación posible, pasaría la prueba sin pensar.
- **Como evidencia:** pasar la prueba es una buena razón, revisable, para atribuir pensamiento, igual que la conversación es nuestra razón para atribuir mente a otras personas. Esta lectura es más defendible y parece la de Turing, que dice que espera que la pregunta original deje de parecer discutible, no que quede definida.

La máquina de Block es lógicamente posible, pero físicamente imposible: la clase 02 del módulo 01 calculó que, con un vocabulario realista, la tabla tendría más entradas que átomos hay en el universo. Si una máquina pasa la prueba con recursos físicos razonables, la objeción de Block pierde buena parte de su fuerza práctica, aunque conserva su fuerza conceptual.

## 4. Las nueve objeciones

Turing dedicó la mitad del artículo a responder objeciones. Las nombró así:

1. **Teológica:** pensar es función de un alma inmortal, y Dios no se la dio a las máquinas.
2. **Cabeza en la arena:** las consecuencias de que las máquinas piensen serían terribles, así que es mejor creer que no pueden.
3. **Matemática:** los teoremas de limitación, como el de Gödel y el de la detención de la clase anterior, muestran límites de las máquinas.
4. **Desde la conciencia:** una máquina no siente lo que dice; producir las palabras no es tener la experiencia.
5. **Desde las incapacidades:** una máquina nunca podrá hacer X, donde X es enamorarse, disfrutar una fresa, equivocarse o aprender de la experiencia.
6. **De Lady Lovelace:** una máquina solo hace lo que le ordenamos; no puede originar nada.
7. **Desde la continuidad del sistema nervioso:** el cerebro no es una máquina de estados discretos.
8. **Desde la informalidad de la conducta:** no hay reglas que describan todo lo que una persona haría en cada circunstancia.
9. **Desde la percepción extrasensorial:** la telepatía, que Turing consideraba bien documentada, daría ventaja a los humanos.

Las tres que siguen pesando son la 4, la 6 y la 8. La objeción de la conciencia es el núcleo del módulo 03, con la habitación china y el problema difícil; Turing respondió que, llevada al extremo, nos obligaría al solipsismo, porque tampoco vemos la conciencia de otras personas. Contra la de Lovelace, Turing propuso **máquinas que aprenden**: si una máquina adquiere conductas que su programador no previó, ya no hace solo lo que se le ordenó. Es, setenta años antes, el programa del aprendizaje automático. La objeción de la informalidad la retomó Hubert Dreyfus en los años setenta contra la inteligencia artificial basada en reglas, y la verás de nuevo en el módulo 05, con el conexionismo.

## 5. ELIZA: engañar sin entender

En 1966, Joseph Weizenbaum publicó ELIZA, un programa que conversaba aplicando reglas de patrón y respuesta. Su guion más conocido imitaba a un psicoterapeuta que devuelve las frases del paciente en forma de pregunta. Weizenbaum quería mostrar lo superficial del mecanismo, y le inquietó que muchas personas le atribuyeran comprensión.

El programa de la sección 6 reproduce la técnica en unas veinte líneas: una lista de patrones, cada uno con una plantilla de respuesta, y un cambio de persona para que "mi trabajo" se convierta en "tu trabajo".

## 6. Ejemplo en Python sin dependencias

La primera parte es una ELIZA mínima. La segunda calcula cuántas conversaciones hacen falta para distinguir, con una prueba estadística, a un juez que acierta el 70 % de las veces de uno que adivina.

```python
import re
from math import comb

# Una ELIZA mínima: reglas de patrón y respuesta, y un cambio de persona.
REFLEJOS = {"yo": "tú", "me": "te", "mi": "tu", "mis": "tus", "estoy": "estás",
            "soy": "eres", "tengo": "tienes", "tú": "yo", "tu": "mi"}
REGLAS = [
    (r"me siento (.*)", "¿Desde cuándo te sientes {0}?"),
    (r"estoy (.*)", "¿Por qué crees que estás {0}?"),
    (r"(?:.* )?mi (madre|padre|hermana|hermano) .*", "Cuéntame más de tu {0}."),
    (r"no puedo (.*)", "¿Qué pasaría si pudieras {0}?"),
    (r"(.*)\?", "¿Por qué lo preguntas?"),
    (r"(.*)", "Entiendo. Sigue, por favor."),
]

def reflejar(texto):
    return " ".join(REFLEJOS.get(p, p) for p in texto.split())

def eliza(frase):
    frase = frase.lower().strip(" .!")
    for patron, plantilla in REGLAS:
        m = re.fullmatch(patron, frase)
        if m:
            return plantilla.format(*[reflejar(g) for g in m.groups()])

conversacion = [
    "Me siento cansado de mi trabajo",
    "Estoy harto de que mi jefe no me escuche",
    "Mi madre dice que debería cambiar de empleo",
    "No puedo dormir bien",
    "¿Cuánto es 17 por 23?",
    "Ayer llovió en Monterrey",
]
for frase in conversacion:
    print("> " + frase)
    print("  " + eliza(frase))

# ¿Cuántas conversaciones hacen falta para distinguir a un juez que acierta
# el 70 % de las veces de uno que adivina al 50 %?
def cola_superior(n, k, p):
    """Probabilidad de k o más aciertos en n conversaciones."""
    return sum(comb(n, i) * p**i * (1 - p)**(n - i) for i in range(k, n + 1))

for n in [10, 30, 100]:
    # el menor umbral k que un adivinador supera menos del 5 % de las veces
    k = next(k for k in range(n + 1) if cola_superior(n, k, 0.5) < 0.05)
    print(f"n = {n}: umbral {k} aciertos; adivinador lo pasa {cola_superior(n, k, 0.5):.3f}, "
          f"juez del 70 % lo pasa {cola_superior(n, k, 0.7):.3f}")

# Salida:
# > Me siento cansado de mi trabajo
#   ¿Desde cuándo te sientes cansado de tu trabajo?
# > Estoy harto de que mi jefe no me escuche
#   ¿Por qué crees que estás harto de que tu jefe no te escuche?
# > Mi madre dice que debería cambiar de empleo
#   Cuéntame más de tu madre.
# > No puedo dormir bien
#   ¿Qué pasaría si pudieras dormir bien?
# > ¿Cuánto es 17 por 23?
#   ¿Por qué lo preguntas?
# > Ayer llovió en Monterrey
#   Entiendo. Sigue, por favor.
# n = 10: umbral 9 aciertos; adivinador lo pasa 0.011, juez del 70 % lo pasa 0.149
# n = 30: umbral 20 aciertos; adivinador lo pasa 0.049, juez del 70 % lo pasa 0.730
# n = 100: umbral 59 aciertos; adivinador lo pasa 0.044, juez del 70 % lo pasa 0.993
```

## 7. Lo que muestra ELIZA

Las cuatro primeras respuestas son razonables. Las dos últimas delatan al programa: ante una pregunta de aritmética responde "¿Por qué lo preguntas?", y ante un dato sobre el clima, una fórmula genérica. Un interrogador que sabe que puede estar ante una máquina encuentra el límite en pocas preguntas; quien conversa de buena fe, con el tono de una terapia, puede no buscarlo nunca. Esa es la diferencia que señala la Stanford Encyclopedia: engañar a observadores casuales durante un rato no es pasar la prueba, que supone un interrogador atento.

La técnica de ELIZA tiene un nombre en la discusión actual: el **efecto ELIZA**, la tendencia a atribuir comprensión a un sistema que produce frases con forma de comprensión. Conviene tenerlo presente al leer cualquier conversación con un modelo de lenguaje.

## 8. Cuántas conversaciones bastan

Si un juez solo adivina, acierta cada vez con probabilidad 1/2. Para saber si un juez acierta más que eso, se cuentan los aciertos en n conversaciones y se calcula la probabilidad de obtener k o más aciertos por azar:

$$
P(X \ge k) = \sum_{i=k}^{n} \binom{n}{i} \, p^{i} (1 - p)^{n - i}
$$

El programa busca el umbral k que un adivinador supera menos del 5 % de las veces y calcula con qué frecuencia lo supera un juez que acierta el 70 %. Con 10 conversaciones, el juez del 70 % pasa el umbral solo el 15 % de las veces: la prueba casi nunca lo distingue del azar. Con 30, lo pasa el 73 %; con 100, más del 99 %. Una sola conversación, o un puñado, no dice nada; las afirmaciones de que "una máquina pasó la prueba" tienen sentido solo con muchas conversaciones y un análisis como este.

## 9. Lo que pasó en 2025

Durante décadas hubo concursos, como el Premio Loebner, cuyos ganadores se detectaban con preguntas poco sutiles. En 2025, Cameron Jones y Benjamin Bergen, de la Universidad de California en San Diego, publicaron un estudio preregistrado con la versión de tres participantes y conversaciones de cinco minutos. Los interrogadores eligieron como humano a GPT-4.5, instruido para adoptar una personalidad humana, el 73 % de las veces: más a menudo que a las personas reales. LLaMa-3.1-405B, con la misma instrucción, fue elegido el 56 % de las veces. ELIZA y GPT-4o sin esa instrucción quedaron por debajo del azar, con 23 % y 21 %.

¿Qué se sigue? Según el criterio que Turing escribió, al menos un sistema lo cumple con holgura. Pero las preguntas filosóficas no se cierran. Quien lee la prueba como definición debe aceptar que esos sistemas piensan, o abandonar la definición. Quien la lee como evidencia debe preguntar si hay razones en contra, como la forma en que se entrenan los modelos o su dependencia de la instrucción de personalidad. Y quien sostiene la objeción de la conciencia dirá que nada de esto toca su argumento. Las clases del módulo 10 vuelven sobre estas preguntas con más detalle.

## 10. Por qué importa para la computación

Toda evaluación de un sistema de inteligencia artificial enfrenta las dos dificultades de esta clase. La primera es qué mide realmente la prueba: un sistema puede aprender a explotar los rasgos de una prueba sin tener la capacidad que se quería medir, como ELIZA explota la cortesía de quien conversa. La segunda es estadística: un resultado con pocas muestras no distingue entre un sistema bueno y la suerte, y por eso la sección 8 importa tanto como la 7.

## 11. Ejercicios

1. Agrega a la ELIZA una regla para frases que empiezan con "creo que" y pruébala con dos frases.
2. Encuentra una frase con la que la ELIZA produzca una respuesta gramaticalmente incorrecta por el cambio de persona. ¿Qué regla falla?
3. Usando la función cola_superior, encuentra el menor número de conversaciones con el que un juez del 70 % pasa el umbral al menos el 80 % de las veces.
4. ¿Por qué la máquina de Block es un problema para la lectura de la prueba como definición, pero mucho menos para la lectura como evidencia?
5. Reconstruye con la forma P1, P2, C la respuesta de Turing a la objeción de Lady Lovelace.
6. En el estudio de 2025, GPT-4.5 fue elegido como humano más a menudo que las personas. ¿Significa eso que es "más humano que los humanos"? Propón otra explicación.

## 12. Respuestas razonadas

1. Una regla posible es (r"creo que (.*)", "¿Por qué crees que {0}?"), colocada antes de la regla general. Con "Creo que mi jefe me odia" debe responder "¿Por qué crees que tu jefe te odia?".
2. "Estoy seguro de que tú me entiendes" produce "¿Por qué crees que estás seguro de que yo te entiendes?": el cambio de persona sustituye pronombres, pero no conjuga los verbos. Falla porque la regla trabaja palabra por palabra, sin gramática. Es un ejemplo pequeño de la objeción de la informalidad: para cubrir todos los casos haría falta una cantidad enorme de reglas.
3. Hay que recorrer n desde 1, calcular el umbral k como en el programa y detenerse cuando cola_superior(n, k, 0.7) sea al menos 0.8. El resultado es n = 37, con un umbral de 24 aciertos y una probabilidad de 0.81. Como los aciertos son números enteros, la probabilidad no crece de forma perfectamente regular con n, así que conviene recorrer todos los valores y no saltar de diez en diez.
4. Como definición, basta con que la máquina de Block sea lógicamente posible para mostrar que pasar la prueba no es lo mismo que pensar. Como evidencia, lo que importa es qué tan probable es que un sistema real que pasa la prueba sea una tabla gigante, y la física hace esa probabilidad prácticamente nula.
5. P1. Si una máquina adquiere por aprendizaje conductas que nadie le programó, entonces no hace solo lo que le ordenamos. P2. Es posible construir máquinas que aprendan de esa manera. C. No es cierto que una máquina solo pueda hacer lo que le ordenamos. Una réplica posible ataca P1: el procedimiento de aprendizaje también fue programado.
6. Una explicación alternativa es que los interrogadores usan ideas equivocadas sobre cómo conversan las personas y las máquinas, y la instrucción de personalidad aprovecha esas ideas, por ejemplo con errores de tipeo y un tono despreocupado. El resultado mide qué tan bien el sistema encaja con lo que los jueces esperan de un humano, no una propiedad de ser humano.

## 13. Conexión con la investigación

La evaluación de modelos de lenguaje se ha alejado de la prueba de Turing hacia conjuntos de tareas específicas, pero esos conjuntos tienen el mismo problema que ELIZA a mayor escala: un modelo puede resolver las tareas por atajos estadísticos. En ciencia cognitiva, el debate sobre si los modelos de lenguaje "entienden" se plantea hoy con experimentos que buscan disociar la forma de las respuestas de las capacidades que deberían estar detrás, una versión moderna de la pregunta de Turing.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "The Turing Test"](https://plato.stanford.edu/entries/turing-test/) — el artículo de 1950, sus lecturas y las objeciones (inglés).
- [Jones y Bergen, "Large Language Models Pass the Turing Test" (arXiv, 2025)](https://arxiv.org/abs/2503.23674) — el estudio de la sección 9 (inglés).
- [Stanford Encyclopedia of Philosophy, "The Chinese Room Argument"](https://plato.stanford.edu/entries/chinese-room/) — la objeción que abre el módulo 03 (inglés).

**Libro comercial opcional**

- Weizenbaum, *Computer Power and Human Reason* — el autor de ELIZA explica por qué le inquietó su programa (inglés).
