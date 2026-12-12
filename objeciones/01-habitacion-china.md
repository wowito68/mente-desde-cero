---
title: "01 · La habitación china"
layout: default
nav_order: 1
permalink: /objeciones/habitacion-china/
parent: "03 · Objeciones: la habitación china y la conciencia"
---
# 01 · La habitación china

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** el módulo 02, sobre todo la prueba de Turing y la teoría computacional de la mente.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Reconstruir el argumento de la habitación china en forma de premisas y conclusión.
- Distinguir la inteligencia artificial fuerte de la débil, en el sentido de Searle.
- Evaluar las respuestas principales: la del sistema, la del robot y la del simulador del cerebro.
- Programar una habitación china mínima y comprobar que su libro de reglas funciona igual bajo cualquier reinterpretación de sus símbolos.
- Relacionar el argumento con el problema del anclaje de los símbolos.

## 1. Intuición: seguir reglas sin entender

Imagina que estás encerrado en un cuarto con un libro de reglas escrito en español. Por una ranura te pasan hojas con signos chinos. No sabes chino: para ti son garabatos. El libro dice, para cada combinación de garabatos, qué otra combinación copiar en una hoja y devolver por la ranura. Afuera, unas personas que sí saben chino escriben preguntas y reciben respuestas perfectas. Para ellas, en el cuarto hay alguien que entiende chino. Pero tú no entiendes nada.

John Searle publicó este experimento mental en 1980, en el artículo "Minds, Brains, and Programs" de la revista *The Behavioral and Brain Sciences*, acompañado de veintisiete comentarios críticos y su respuesta. Pocas ideas de la filosofía de la mente han generado tanta discusión.

## 2. Qué ataca exactamente

Searle distingue dos tesis:

- **Inteligencia artificial débil:** la computadora es una herramienta útil para estudiar la mente; un programa puede **simular** procesos mentales, como un programa simula el clima.
- **Inteligencia artificial fuerte:** una computadora con el programa adecuado **tiene** una mente, en el mismo sentido en que nosotros la tenemos; el programa no simula el entendimiento, lo constituye.

El argumento no va contra la débil. Va contra la fuerte, que es la consecuencia natural del funcionalismo de máquina y de la teoría computacional del módulo 02. Tampoco dice que las máquinas no puedan pensar: Searle sostiene que el cerebro es una máquina que piensa. Dice que ningún sistema piensa **solo por ejecutar un programa**.

## 3. El argumento

Searle lo resumió después en tres premisas:

- P1. Los programas son puramente formales: se definen por la manipulación de símbolos según su forma.
- P2. Las mentes tienen contenido: sus estados son acerca de cosas, tienen significado.
- P3. La sintaxis, por sí sola, no constituye el significado ni basta para producirlo.
- C. Los programas, por sí solos, no constituyen mentes ni bastan para producirlas.

El argumento es válido. Toda la discusión está en P3, y la habitación china es el experimento mental que la apoya: tú ejecutas el programa, toda su sintaxis pasa por tus manos, y no aparece ningún significado.

## 4. Ejemplo en Python sin dependencias

La habitación del programa tiene un libro de cinco reglas. Para el lector se incluye una traducción, que la habitación nunca consulta. Después se cambia cada carácter por otro de forma arbitraria, uno a uno, y se comprueba que el operador, siguiendo el mismo procedimiento con el libro transformado, produce exactamente las respuestas transformadas.

```python
import random
from math import lgamma, log

# El libro de reglas de la habitación: si llega esta cadena, devuelve esta otra.
# El operador no sabe chino; solo compara formas.
REGLAS = {
    "你好吗？": "我很好，谢谢。",
    "你叫什么名字？": "我叫小明。",
    "汉堡好吃吗？": "好吃。",
    "二加三是几？": "五。",
    "你懂中文吗？": "懂。",
}
POR_DEFECTO = "请再说一遍。"

# Solo para el lector: lo que significan las cadenas. La habitación nunca lo usa.
SIGNIFICADO = {
    "你好吗？": "¿Cómo estás?", "我很好，谢谢。": "Estoy bien, gracias.",
    "汉堡好吃吗？": "¿Está rica la hamburguesa?", "好吃。": "Está rica.",
    "你懂中文吗？": "¿Entiendes chino?", "懂。": "Sí, entiendo.",
}

def habitacion(pregunta, reglas=REGLAS, defecto=POR_DEFECTO):
    return reglas.get(pregunta, defecto)

for p in ["你好吗？", "汉堡好吃吗？", "你懂中文吗？"]:
    r = habitacion(p)
    print(f"{p} -> {r}   ({SIGNIFICADO[p]} -> {SIGNIFICADO[r]})")

# Reinterpretación: cambia cada carácter por otro, de forma uno a uno.
simbolos = sorted(set("".join(REGLAS) + "".join(REGLAS.values()) + POR_DEFECTO))
random.seed(1)
imagen = simbolos[:]
random.shuffle(imagen)
f = dict(zip(simbolos, imagen))
def traducir(texto):
    return "".join(f[c] for c in texto)

reglas_2 = {traducir(k): traducir(v) for k, v in REGLAS.items()}
defecto_2 = traducir(POR_DEFECTO)

# El operador sigue exactamente el mismo procedimiento con el libro transformado.
# Se prueban todas las preguntas del libro y una que no está en él.
pruebas = list(REGLAS) + ["你好吃吗？"]
iguales = all(
    habitacion(traducir(p), reglas_2, defecto_2) == traducir(habitacion(p))
    for p in pruebas)
print("símbolos distintos:", len(simbolos))
print("la habitación transformada responde lo mismo, transformado:", iguales)
print("ejemplo transformado:", traducir("你好吗？"), "->", habitacion(traducir("你好吗？"), reglas_2, defecto_2))
digitos = (lgamma(len(simbolos) + 1)) / log(10)
print(f"reinterpretaciones uno a uno posibles: unas 10^{digitos:.0f}")

# Salida:
# 你好吗？ -> 我很好，谢谢。   (¿Cómo estás? -> Estoy bien, gracias.)
# 汉堡好吃吗？ -> 好吃。   (¿Está rica la hamburguesa? -> Está rica.)
# 你懂中文吗？ -> 懂。   (¿Entiendes chino? -> Sí, entiendo.)
# símbolos distintos: 33
# la habitación transformada responde lo mismo, transformado: True
# ejemplo transformado: 二吃汉你 -> 五是吃么中中三
# reinterpretaciones uno a uno posibles: unas 10^37
```

## 5. Lo que muestra el programa

La habitación responde "懂。", que significa "sí, entiendo", a la pregunta "¿entiendes chino?". La respuesta es correcta en chino y falsa sobre la habitación, que solo busca una cadena en un diccionario.

La segunda parte es más interesante. Con 33 símbolos distintos hay 33! maneras de reinterpretarlos uno a uno:

$$
33! \approx 8.7 \times 10^{36}
$$

Para cada una, el libro transformado funciona exactamente igual: el procedimiento no cambia porque solo depende de qué formas son iguales a qué otras. Para la habitación, "你好吗？" y "二吃汉你" son igual de buenos; lo que los distingue es una interpretación que viene de fuera. Ese es el punto de P3 en versión técnica: la sintaxis queda fija bajo todas esas reinterpretaciones, y el significado no. Algo más, que el programa no contiene, tiene que escoger una.

Esto no prueba que Searle tenga razón. Un defensor de la teoría computacional responderá que en un sistema real el significado no viene de los símbolos aislados, sino de cómo están conectados con percepciones y acciones, y que esas conexiones sí distinguen una interpretación de otra. Esa es la respuesta del robot.

## 6. Las respuestas principales

**La respuesta del sistema.** Tú no entiendes chino, pero no eres el sistema: eres como la CPU de una computadora. Quien entiende es el sistema completo, que incluye el libro, las hojas y tu trabajo. Searle respondió que podría memorizar el libro entero y hacer todo de cabeza; entonces él sería el sistema completo y seguiría sin entender, por ejemplo, sin saber cuál es la palabra china para "hamburguesa". La réplica a la réplica: memorizar el programa podría crear un segundo sistema dentro de la misma cabeza, que entiende sin que Searle lo sepa, como un intérprete puede ejecutar un programa sin conocer su lógica.

**La respuesta del robot.** Pon el programa en un robot con cámaras y brazos, de modo que los símbolos se conecten con el mundo: el símbolo de "hamburguesa" se activa ante hamburguesas y guía la mano hacia ellas. Searle respondió que las cámaras solo agregan más símbolos de entrada: si él está dentro del robot, recibe otros garabatos y sigue sin entender. La respuesta del robot conecta con el problema del anclaje de los símbolos, que Stevan Harnad formuló en 1990 y que verás en el módulo 04.

**La respuesta del simulador del cerebro.** Supón que el programa no imita conversaciones, sino que simula, neurona por neurona, el cerebro de una persona china mientras conversa. Searle respondió que simular las propiedades formales del cerebro no reproduce sus poderes causales, igual que simular una tormenta no moja.

**La respuesta de las otras mentes.** ¿Cómo sabes que otras personas entienden chino? Por su conducta. Entonces deberías aplicar el mismo criterio a la habitación. Searle respondió que la pregunta no es cómo sabemos que algo entiende, sino qué es entender.

## 7. ¿Qué es lo que según Searle sí produce significado?

Searle no es dualista. Sostiene que la intencionalidad es un fenómeno biológico, causado por los poderes causales específicos del cerebro, como la fotosíntesis es causada por la química de la hoja. Una máquina con esos poderes causales podría pensar; un programa, que es independiente del sustrato, no los tiene por sí mismo. La objeción habitual es que no está claro qué poderes causales serían esos, ni por qué la organización funcional no los captura. Así, la habitación china deja una pregunta abierta en vez de cerrarla: qué tiene que añadirse a la sintaxis para que haya significado.

## 8. Por qué importa para la computación

Los modelos de lenguaje actuales reavivan el argumento. Se entrenan con texto y producen texto, sin percepción ni acción propias en su versión básica. Quien sigue a Searle dirá que son habitaciones chinas enormes; quien prefiere la respuesta del robot dirá que la pregunta cambia cuando los modelos se conectan con imágenes, herramientas y acciones en el mundo. La sección 5 da una manera precisa de hacer la pregunta: ¿hay algo en el sistema que fije una interpretación de sus símbolos y excluya las demás?

## 9. Ejercicios

1. Agrega al libro tres reglas nuevas y comprueba que la prueba de la reinterpretación sigue dando True. ¿Cuántos símbolos distintos hay ahora y cuántas reinterpretaciones?
2. Escribe una regla que haga que la habitación responda "no" a la pregunta "¿entiendes chino?". ¿Cambia eso en algo lo que la habitación entiende?
3. Reconstruye la respuesta del sistema con la forma P1, P2, C, y luego la réplica de Searle.
4. ¿Por qué la prueba de la reinterpretación no funcionaría igual si la habitación tuviera una cámara que asocia el símbolo "汉堡" con imágenes de hamburguesas?
5. Searle dice que simular una tormenta no moja. Un crítico responde que simular una calculadora sí calcula. ¿Cuál de los dos casos se parece más a pensar? Da una razón.
6. ¿Es la habitación china un argumento contra la prueba de Turing, contra la inteligencia artificial fuerte, o contra ambas? Justifica.

## 10. Respuestas razonadas

1. El número de símbolos depende de los caracteres nuevos que uses; con n símbolos hay n! reinterpretaciones, que puedes calcular con math.factorial o con lgamma, como en el programa. La prueba debe seguir dando True, porque el argumento no depende del contenido de las reglas, sino de que el operador solo compara formas.
2. Basta con cambiar el valor de la regla "你懂中文吗？" por "不懂。". La habitación no entiende más ni menos: su respuesta sobre sí misma es tan formal como las demás. Eso muestra que la conducta verbal, incluida la que habla de entender, no decide el caso.
3. Respuesta del sistema: P1. El operador es solo una parte del sistema. P2. Una propiedad del todo no tiene por qué ser propiedad de cada parte. C. Que el operador no entienda no muestra que el sistema no entienda. Réplica de Searle: P1. Si el operador memoriza el libro, él es todo el sistema. P2. El operador sigue sin entender. C. El sistema no entiende. La réplica a la réplica ataca su P1: memorizar el programa no hace que el operador y el sistema sean la misma cosa.
4. Porque una reinterpretación de los símbolos rompería la correspondencia con las imágenes: si "汉堡" se reinterpreta como otra cosa, la cámara seguiría asociándolo con hamburguesas. Las conexiones causales con el mundo distinguen interpretaciones que la sintaxis sola no distingue. Searle diría que la cámara solo da más símbolos; el defensor del robot diría que son símbolos con causas, y que eso es lo que faltaba.
5. Una respuesta posible: pensar se parece más a calcular, porque es manipular información, y la información se conserva cuando se simula. Otra: pensar se parece más a mojar, porque incluye la experiencia consciente, que podría depender del sustrato. La elección depende de qué crees que es la mente, y por eso el argumento es circular para algunos críticos.
6. Contra ambas, pero de forma distinta. Contra la inteligencia artificial fuerte, directamente: ejecutar el programa no basta para entender. Contra la prueba de Turing leída como definición: la habitación pasaría la prueba sin entender. No va contra la prueba leída como evidencia revisable, que acepta que la evidencia pueda engañar.

## 11. Conexión con la investigación

La pregunta de cómo los símbolos de un sistema adquieren significado sigue abierta y hoy se estudia con modelos de lenguaje: hay trabajos que buscan si sus representaciones internas codifican propiedades del mundo, como la geografía o el tiempo, y otros que discuten si aprender solo de texto puede bastar para el significado. En robótica cognitiva, el anclaje de los símbolos en la percepción y la acción es un programa de investigación propio.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "The Chinese Room Argument"](https://plato.stanford.edu/entries/chinese-room/) — el argumento, todas las respuestas y la historia del debate (inglés).
- [Stanford Encyclopedia of Philosophy, "The Computational Theory of Mind"](https://plato.stanford.edu/entries/computational-mind/) — la tesis que el argumento ataca (inglés).

**Libro comercial opcional**

- Searle, *Minds, Brains and Science* — las conferencias de 1984 donde resume el argumento en tres premisas (inglés).
