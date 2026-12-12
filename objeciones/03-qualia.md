---
title: "03 · Qualia: el cuarto de Mary y el espectro invertido"
layout: default
nav_order: 3
permalink: /objeciones/qualia/
parent: "03 · Objeciones: la habitación china y la conciencia"
---
# 03 · Qualia: el cuarto de Mary y el espectro invertido

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** las clases 01 y 02 de este módulo y la clase de funcionalismo del módulo 01, donde apareció por primera vez el espectro invertido.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir qué son los qualia y por qué son el blanco de las objeciones al materialismo y al funcionalismo.
- Reconstruir el argumento del conocimiento de Frank Jackson y sus tres respuestas clásicas.
- Explicar el argumento del espectro invertido y por qué la estructura del espacio de colores lo pone en duda.
- Calcular en Python qué inversiones de color conservan todas las relaciones entre colores.
- Distinguir un argumento sobre lo que sabemos de uno sobre lo que existe.

## 1. Intuición: el rojo del rojo

Los **qualia** son las cualidades de la experiencia tal como se vive: el rojo de ver un tomate, el dolor de una quemadura, el sabor del café. La palabra es el plural latino de *quale*, "de qué tipo". Si el funcionalismo y el materialismo dejan algo fuera, eso serían los qualia. Esta clase examina los dos argumentos más famosos que intentan mostrarlo.

## 2. El cuarto de Mary

En 1982, Frank Jackson publicó "Epiphenomenal Qualia" con este experimento mental. Mary es una neurocientífica brillante que, por alguna razón, ha vivido siempre en un cuarto en blanco y negro y ha visto el mundo a través de un monitor en blanco y negro. Se ha especializado en la visión del color y sabe todo lo físico que hay que saber: longitudes de onda, conos de la retina, vías neuronales, qué dice la gente cuando ve rojo. Un día sale del cuarto y ve un tomate. ¿Aprende algo nuevo?

Casi todos responden que sí: aprende **cómo es** ver rojo. Si es así:

- P1. Antes de salir, Mary sabe todos los hechos físicos sobre la visión del color.
- P2. Al salir, aprende un hecho nuevo sobre la visión del color.
- C. Hay hechos sobre la visión del color que no son físicos.

## 3. Tres respuestas

**La hipótesis de la habilidad.** David Lewis y Laurence Nemirow respondieron que Mary no aprende un hecho, sino una habilidad: la de recordar, imaginar y reconocer el rojo. Saber cómo es una experiencia es un saber hacer, como saber andar en bicicleta, no un saber que. Si es así, P2 es falsa: Mary gana habilidades, no información sobre hechos.

**La hipótesis de la familiaridad.** Earl Conee propuso que Mary adquiere un conocimiento por familiaridad, el que tienes de una persona o un lugar que has visitado, que no es ni un saber que ni una habilidad. Tampoco implica hechos nuevos.

**La estrategia de los conceptos fenoménicos.** Mary aprende algo nuevo, pero no un hecho nuevo: aprende a pensar en un hecho que ya conocía con un concepto nuevo, el concepto fenoménico de rojo, que solo se adquiere teniendo la experiencia. Es como saber que el lucero de la tarde es Venus: un mismo hecho, dos maneras de pensarlo. Esta respuesta acepta P2 en un sentido y la niega en otro, y es la versión del materialismo de tipo B de la clase anterior.

Un dato curioso: el propio Jackson cambió de opinión. En los años noventa concluyó que el argumento tenía que fallar, porque si los qualia no causan nada, como él había sostenido, no se entiende cómo Mary podría llegar a saber algo sobre ellos.

## 4. El espectro invertido

La idea es más antigua: John Locke la planteó en 1689. Imagina que lo que tú ves como rojo yo lo veo como tú ves el verde, y al revés, pero los dos llamamos "rojo" a los tomates y "verde" al pasto, y reaccionamos igual. Funcionalmente somos idénticos; si nuestras experiencias difieren, el funcionalismo deja fuera algo.

Para que el argumento funcione, la inversión tiene que ser **indetectable**: debe conservar todas las relaciones que se reflejan en la conducta, como qué colores nos parecen más parecidos, cuáles más claros, cuáles combinan. La pregunta es entonces matemática: ¿existe una transformación del espacio de colores que conserve todas esas relaciones y no sea la identidad?

## 5. Ejemplo en Python sin dependencias

El programa toma seis tonos del círculo cromático, separados 60 grados, y prueba las 720 maneras de permutarlos. Primero cuenta cuáles conservan todas las distancias de tono. La distancia entre dos tonos con ángulos θ₁ y θ₂ es el arco menor:

$$
d(\theta_1, \theta_2) = \min\big( |\theta_1 - \theta_2|,\; 360 - |\theta_1 - \theta_2| \big)
$$

Después agrega una relación más: la luminancia relativa del color más saturado de cada tono, que en el estándar sRGB se calcula a partir de los primarios:

$$
Y = 0.2126\,R + 0.7152\,G + 0.0722\,B
$$

```python
from itertools import permutations

# Seis tonos en el círculo cromático, cada 60 grados.
TONOS = ["rojo", "amarillo", "verde", "cian", "azul", "magenta"]
ANGULO = {t: 60 * i for i, t in enumerate(TONOS)}

# Luminancia relativa del color más saturado de cada tono en el estándar sRGB.
# Cada secundario es la suma de dos primarios: amarillo = rojo + verde, etc.
R, G, B = 0.2126, 0.7152, 0.0722
LUZ = {"rojo": R, "amarillo": R + G, "verde": G,
       "cian": G + B, "azul": B, "magenta": R + B}

def distancia(a, b):
    d = abs(ANGULO[a] - ANGULO[b]) % 360
    return min(d, 360 - d)

def conserva_tono(f):
    return all(distancia(a, b) == distancia(f[a], f[b]) for a in TONOS for b in TONOS)

def conserva_luz(f, tolerancia=0.05):
    return all(abs(LUZ[a] - LUZ[f[a]]) <= tolerancia for a in TONOS)

inversiones = [dict(zip(TONOS, p)) for p in permutations(TONOS)]
solo_tono = [f for f in inversiones if conserva_tono(f)]
tono_y_luz = [f for f in solo_tono if conserva_luz(f)]

print("permutaciones de los seis tonos:", len(inversiones))
print("conservan todas las distancias de tono:", len(solo_tono))
print("conservan además la luminancia:", len(tono_y_luz))

# Dos inversiones candidatas.
# Giro de 180 grados: cada tono por su complementario.
giro = {t: TONOS[(i + 3) % 6] for i, t in enumerate(TONOS)}
# Reflejo que deja fijos el amarillo y el azul: rojo por verde, cian por magenta.
reflejo = {t: TONOS[(2 - i) % 6] for i, t in enumerate(TONOS)}
for nombre, f in [("giro de 180 grados", giro), ("reflejo rojo-verde", reflejo)]:
    print(f"{nombre}: conserva tono {conserva_tono(f)}, conserva luz {conserva_luz(f)}")
    for t in ["rojo", "amarillo", "azul"]:
        print(f"  {t} -> {f[t]}: luminancia {LUZ[t]:.3f} -> {LUZ[f[t]]:.3f}")

# Salida:
# permutaciones de los seis tonos: 720
# conservan todas las distancias de tono: 12
# conservan además la luminancia: 1
# giro de 180 grados: conserva tono True, conserva luz False
#   rojo -> cian: luminancia 0.213 -> 0.787
#   amarillo -> azul: luminancia 0.928 -> 0.072
#   azul -> amarillo: luminancia 0.072 -> 0.928
# reflejo rojo-verde: conserva tono True, conserva luz False
#   rojo -> verde: luminancia 0.213 -> 0.715
#   amarillo -> amarillo: luminancia 0.928 -> 0.928
#   azul -> azul: luminancia 0.072 -> 0.072
```

## 6. Lo que muestra el programa

Si solo importa el tono, el círculo es muy simétrico: 12 de las 720 permutaciones conservan todas las distancias. Son los 6 giros y los 6 reflejos del hexágono. Entre ellas están el giro de 180 grados, que cambia cada color por su complementario, y el reflejo que cambia el rojo por el verde dejando fijos el amarillo y el azul, que es la inversión de la que se habla en los libros.

Pero en cuanto se agrega la luminancia, solo queda una permutación: la identidad. El amarillo saturado es mucho más claro que el azul saturado, 0.928 contra 0.072, y el rojo más oscuro que el verde, 0.213 contra 0.715. Una persona con el rojo y el verde invertidos vería los tomates maduros más claros que las hojas, y eso se notaría en su conducta, por ejemplo al ordenar objetos por claridad.

La entrada sobre qualia invertidos de la Stanford Encyclopedia recoge más asimetrías del espacio de colores humano: el amarillo oscuro se ve café mientras el azul oscuro sigue viéndose azul, hay más tonos distinguibles entre el azul y el rojo que entre el amarillo y el verde, y unos colores se viven como cálidos y otros como fríos. Hay autores que sostienen que todo espacio de cualidades posible tiene que ser asimétrico.

## 7. ¿Qué muestra y qué no?

El cálculo debilita la versión ingenua del argumento: una inversión rojo-verde en un espacio como el nuestro no sería indetectable. Pero el defensor de los qualia tiene dos salidas. Puede proponer criaturas con un espacio de colores simétrico, donde la inversión sí sería indetectable, y el argumento solo necesita que sea posible en principio. O puede decir que, aunque toda inversión fuera detectable, seguiría siendo concebible que dos criaturas con las mismas relaciones estructurales tuvieran experiencias distintas.

El funcionalista responde que, si todas las relaciones se conservan, no queda nada que pueda ser diferente: un color no es más que su lugar en la red de semejanzas, contrastes y efectos. Esa es una tesis estructuralista sobre la experiencia, y es la que la clase de lenguaje del módulo 09, con Saussure, llevará al terreno de los signos: el valor de un elemento está en sus diferencias con los demás.

## 8. Por qué importa para la computación

En aprendizaje automático se compara a menudo la estructura de las representaciones de dos sistemas, por ejemplo de una red y de un cerebro, con matrices de similitud. Esas comparaciones son invariantes a ciertas transformaciones, igual que las distancias de tono son invariantes a los giros y reflejos. El programa muestra la pregunta técnica que hay detrás: qué transformaciones deja libres la estructura que medimos, y si agregar una medida más, como la luminancia, basta para fijar la correspondencia.

## 9. Ejercicios

1. Cambia el programa para usar doce tonos separados 30 grados. Sin ejecutar la búsqueda completa, ¿cuántas permutaciones conservarán las distancias de tono?
2. Quita del programa la luminancia y agrega otra asimetría: marca el rojo, el amarillo y el magenta como "cálidos" y los demás como "fríos". ¿Cuántas permutaciones conservan el tono y la temperatura?
3. Reconstruye la hipótesis de la habilidad como un argumento contra P2 del cuarto de Mary.
4. Un crítico dice que Mary, si de verdad sabe todo lo físico, podría deducir cómo es ver rojo. ¿Qué premisa está atacando y qué tiene que suponer?
5. ¿Por qué Jackson pensó que los qualia, si existen, no causan nada? ¿Por qué eso amenaza su propio argumento?
6. Explica con tus palabras por qué la estrategia de los conceptos fenoménicos dice que Mary aprende algo nuevo sin aprender un hecho nuevo.

## 10. Respuestas razonadas

1. Las simetrías de un polígono regular de n lados forman un grupo con 2n elementos: n giros y n reflejos. Con doce tonos, 24 permutaciones conservan todas las distancias. No hace falta probar las 12! permutaciones, que son casi quinientos millones.
2. Hay que agregar una función que compruebe que cada tono va a otro de la misma temperatura. De las 12 simetrías, solo sobreviven las que mandan el conjunto {rojo, amarillo, magenta} en sí mismo: la identidad y el reflejo que deja fijo el rojo y cambia el amarillo por el magenta. Comprueba con el programa que el resultado es 2. Como esa asimetría es más débil que la luminancia, deja libre una inversión.
3. P1. Saber cómo es una experiencia es tener ciertas habilidades: recordarla, imaginarla y reconocerla. P2. Tener una habilidad no es conocer un hecho. C. Al salir, Mary no aprende un hecho nuevo, y la premisa P2 del argumento es falsa. La objeción habitual es que Mary parece ganar también algo que puede ser verdadero o falso, como "así es como se veía el tomate", y las habilidades no son verdaderas ni falsas.
4. Ataca P2: si Mary puede deducir cómo es ver rojo, no aprende nada nuevo al salir. Tiene que suponer que el saber físico completo incluye, o permite deducir, el saber fenoménico. Es la posición del materialismo de tipo A, y Dennett la defendió con una versión del caso en la que Mary no se sorprende al ver el tomate.
5. Porque, si todo efecto físico tiene una causa física suficiente, no queda trabajo causal para propiedades no físicas. Pero si los qualia no causan nada, tampoco causan las creencias de Mary sobre ellos, y entonces no se ve cómo podría saber algo sobre ellos. Si no puede saberlo, el argumento del conocimiento pierde su premisa clave.
6. Porque distingue dos niveles: los hechos y las maneras de pensar en ellos. Mary ya conocía el hecho físico que ocurre cuando alguien ve rojo, pensado con conceptos de la neurociencia. Al salir adquiere otra manera de pensar en ese mismo hecho, desde la experiencia. Aprende un pensamiento nuevo, que es verdadero, sin que el mundo contenga un hecho más.

## 11. Conexión con la investigación

La pregunta de si la estructura basta para fijar la experiencia es hoy un programa de investigación con nombre propio, el **estructuralismo de los qualia**, que compara las relaciones de semejanza entre experiencias de distintas personas para ver si se pueden alinear sin residuo. En ciencia del color, las diferencias individuales, como el daltonismo y las variaciones en los fotopigmentos, dan casos reales de espacios de colores distintos que permiten poner a prueba qué se conserva y qué no.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Qualia: The Knowledge Argument"](https://plato.stanford.edu/entries/qualia-knowledge/) — el cuarto de Mary y todas sus respuestas (inglés).
- [Stanford Encyclopedia of Philosophy, "Inverted Qualia"](https://plato.stanford.edu/entries/qualia-inverted/) — el argumento desde Locke y las asimetrías del espacio de colores (inglés).
- [Stanford Encyclopedia of Philosophy, "Qualia"](https://plato.stanford.edu/entries/qualia/) — panorama general del concepto (inglés).

**Libro comercial opcional**

- Ludlow, Nagasawa y Stoljar (eds.), *There's Something About Mary* — los artículos principales sobre el argumento del conocimiento (inglés).
