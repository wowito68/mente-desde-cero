---
title: "02 · El problema difícil de la conciencia"
layout: default
nav_order: 2
permalink: /objeciones/problema-dificil/
parent: "03 · Objeciones: la habitación china y la conciencia"
---
# 02 · El problema difícil de la conciencia

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** la clase 01 de este módulo y el funcionalismo del módulo 01. Ayuda saber qué es una distribución normal.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Distinguir los problemas fáciles de la conciencia del problema difícil, en el sentido de Chalmers.
- Explicar qué quiso decir Nagel con "cómo es ser" un murciélago.
- Reconstruir el argumento de los zombis y el de la brecha explicativa, e identificar la premisa que cada respuesta ataca.
- Usar la teoría de detección de señales para modelar la visión ciega y ver qué se puede medir y qué no.
- Ubicar las posiciones principales: materialismo, dualismo de propiedades, ilusionismo y monismo russelliano.

## 1. Intuición: hay algo que se siente

Una cámara registra la luz roja. Un termostato reacciona al calor. Ninguno, suponemos, siente nada. Tú, en cambio, cuando ves un atardecer, no solo procesas longitudes de onda: hay algo que es **cómo es** verlo. En 1974, Thomas Nagel lo planteó con su artículo "¿Cómo es ser un murciélago?": un organismo tiene experiencia consciente si hay algo que es cómo es ser ese organismo. Podemos saber todo sobre la ecolocalización del murciélago y seguir sin saber cómo es, para él, percibir el mundo así.

## 2. Problemas fáciles y problema difícil

En 1995, David Chalmers propuso una distinción que organizó el campo. Los **problemas fáciles** son explicar funciones:

- Cómo discriminamos estímulos y reaccionamos a ellos.
- Cómo integramos información de distintas fuentes.
- Cómo podemos reportar nuestros estados internos.
- Cómo dirigimos la atención y controlamos la conducta.
- Qué diferencia hay entre estar despierto y dormido.

Son "fáciles" no porque estén resueltos, sino porque sabemos qué tipo de respuesta buscamos: un mecanismo que cumpla la función. El **problema difícil** es explicar por qué todo ese procesamiento va acompañado de experiencia, por qué no ocurre "a oscuras". Aunque expliquemos cada función, parece quedar una pregunta: ¿por qué se siente algo?

## 3. La brecha explicativa

Joseph Levine llamó en 1983 **brecha explicativa** a esa sensación de que falta algo. Si te dicen que el agua es H₂O, entiendes por qué el agua hierve a 100 grados: la química lo explica sin residuo. Si te dicen que el dolor es la activación de ciertas fibras, la identidad puede ser verdadera, pero no entiendes por qué esa activación se siente así y no de otra manera, o por qué se siente en absoluto.

Levine no concluyó que el materialismo fuera falso. Concluyó que hay algo que nuestras explicaciones físicas no nos permiten entender. Es una tesis sobre nuestro conocimiento, no necesariamente sobre el mundo.

## 4. El argumento de los zombis

Un **zombi filosófico** es un ser físicamente idéntico a ti, átomo por átomo, que se comporta exactamente como tú, incluso cuando dice "qué rojo tan intenso", pero sin experiencia alguna: por dentro, todo está a oscuras. El argumento:

- P1. Los zombis son concebibles: no hay contradicción en imaginarlos.
- P2. Si algo es concebible, es metafísicamente posible.
- P3. Si los zombis son posibles, los hechos físicos no fijan los hechos sobre la conciencia.
- C. El materialismo, que dice que los hechos físicos fijan todos los hechos, es falso.

Las respuestas se reparten entre las premisas. Hay quien niega P1: si entendiéramos de verdad la física del cerebro, el zombi dejaría de parecer concebible, como un mundo con H₂O sin agua. Lo más común es negar P2: que algo sea concebible para nosotros no muestra que sea posible, igual que antes de la química era concebible que el agua no fuera H₂O. Y los ilusionistas niegan que la conciencia sea lo que el argumento supone, como verás en la sección 8.

## 5. Un caso real: la visión ciega

Hay pacientes con lesiones en la corteza visual primaria que dicen no ver nada en una parte de su campo visual. Sin embargo, si se les pide que adivinen, por ejemplo, si apareció una luz o hacia dónde se movió, aciertan bastante más de lo que daría el azar. Lawrence Weiskrantz y sus colaboradores estudiaron este fenómeno desde los años setenta y lo llamaron **visión ciega**.

El caso es valioso porque separa dos cosas que solemos ver juntas: discriminar un estímulo, que es un problema fácil, y reportar haberlo visto. Pero hay que tener cuidado con lo que se concluye, y para eso sirve un modelo.

## 6. La teoría de detección de señales

En cada ensayo, el sistema visual produce un valor interno x. Sin estímulo, x sigue una normal con media 0; con estímulo, una normal con media d. El observador dice "sí" cuando x supera un criterio c. La **sensibilidad** d' se estima a partir de la tasa de aciertos H y la de falsas alarmas F:

$$
d' = z(H) - z(F)
$$

donde z es la inversa de la función de distribución normal estándar. Lo importante es que d' no depende del criterio: un observador cauteloso y uno arriesgado con la misma sensibilidad tienen el mismo d'. En una tarea de elección forzada entre dos intervalos, la proporción de aciertos esperada es:

$$
P_{\text{correcta}} = \Phi\left( \frac{d'}{\sqrt{2}} \right)
$$

## 7. Ejemplo en Python sin dependencias

El programa usa el mismo valor interno con dos criterios: uno para "si tuvieras que apostar, ¿hubo estímulo?" y otro, mucho más alto, para "¿viste algo?". Calcula aciertos, falsas alarmas y d' en cada caso, y luego simula un experimento de 400 ensayos.

```python
import random
from statistics import NormalDist

N = NormalDist()      # normal estándar
d = 1.5               # separación entre "hay estímulo" y "no hay estímulo"

# Modelo de detección de señales: en cada ensayo el sistema recibe un valor
# interno x. Sin estímulo, x ~ N(0, 1); con estímulo, x ~ N(d, 1).
# El mismo valor interno se usa con dos criterios distintos.
CRITERIO_ADIVINAR = d / 2   # "si tuvieras que apostar, ¿hubo estímulo?"
CRITERIO_REPORTE = 3.0      # "¿viste algo?"

def tasas(criterio):
    aciertos = 1 - N.cdf(criterio - d)      # dice "sí" cuando hubo estímulo
    falsas_alarmas = 1 - N.cdf(criterio)    # dice "sí" cuando no hubo
    return aciertos, falsas_alarmas

def d_prima(aciertos, falsas_alarmas):
    return N.inv_cdf(aciertos) - N.inv_cdf(falsas_alarmas)

for nombre, c in [("apostar", CRITERIO_ADIVINAR), ("reportar", CRITERIO_REPORTE)]:
    h, fa = tasas(c)
    print(f"{nombre}: aciertos {h:.3f}, falsas alarmas {fa:.4f}, d' = {d_prima(h, fa):.2f}")

print(f"elección forzada entre dos intervalos: {N.cdf(d / 2 ** 0.5):.3f} de aciertos")

# Simulación de un experimento de 400 ensayos.
random.seed(3)
ensayos = [(s, random.gauss(d if s else 0, 1)) for s in [True, False] * 200]
def estimar(criterio):
    con = [x for s, x in ensayos if s]
    sin = [x for s, x in ensayos if not s]
    h = sum(x > criterio for x in con) / len(con)
    fa = sum(x > criterio for x in sin) / len(sin)
    return h, fa
h, fa = estimar(CRITERIO_ADIVINAR)
print(f"simulado, apostar: aciertos {h:.3f}, falsas alarmas {fa:.3f}, d' = {d_prima(h, fa):.2f}")
h, fa = estimar(CRITERIO_REPORTE)
print(f"simulado, reportar: dice 'vi algo' en {h:.3f} de los ensayos con estímulo")

# Salida:
# apostar: aciertos 0.773, falsas alarmas 0.2266, d' = 1.50
# reportar: aciertos 0.067, falsas alarmas 0.0013, d' = 1.50
# elección forzada entre dos intervalos: 0.856 de aciertos
# simulado, apostar: aciertos 0.760, falsas alarmas 0.215, d' = 1.50
# simulado, reportar: dice 'vi algo' en 0.075 de los ensayos con estímulo
```

Con el criterio de apuesta, el observador acierta el 77 % de los ensayos con estímulo; con el de reporte, dice haber visto algo solo el 7 % de las veces. Parece una disociación entre discriminar y ver. Pero el d' es 1.50 en los dos casos: la información disponible es la misma, y lo único que cambia es el criterio. En la simulación, con 400 ensayos, la estimación también da 1.50.

¿Qué se sigue? Este modelo describe una visión ciega que **no** necesita una diferencia de experiencia: basta con que el paciente exija mucha evidencia antes de decir "vi algo". Los investigadores del tema conocen este riesgo, y por eso diseñan experimentos para distinguir un cambio de criterio de una pérdida real de conciencia, por ejemplo midiendo la confianza en cada respuesta. El modelo no resuelve el problema difícil, pero muestra algo importante: todo lo que un experimento mide directamente son funciones, como discriminar y reportar. Pasar de ahí a la experiencia exige supuestos, y la ciencia de la conciencia, que verás en el módulo 08, consiste en buena parte en hacer explícitos esos supuestos.

## 8. El mapa de posiciones

- **Materialismo de tipo A:** no hay problema difícil más allá de los fáciles; una vez explicadas todas las funciones, no queda nada. Daniel Dennett es su defensor más conocido.
- **Materialismo de tipo B:** la conciencia es física, pero la brecha explicativa es real porque nuestros conceptos de la experiencia funcionan de manera distinta a los conceptos físicos. Es la respuesta que niega P2 del argumento de los zombis.
- **Dualismo de propiedades:** las propiedades de la experiencia no son físicas, aunque dependan de lo físico por leyes de la naturaleza. Es la posición que Chalmers defendió en *The Conscious Mind*, de 1996.
- **Ilusionismo:** la experiencia, tal como creemos que es, no existe; lo que existe es un sistema que se representa a sí mismo como si tuviera propiedades fenoménicas misteriosas. Keith Frankish le dio ese nombre en 2016. El problema difícil se convierte en el **problema de la ilusión**: explicar por qué creemos que hay algo inefable.
- **Monismo russelliano:** la física describe solo la estructura y las relaciones; la naturaleza intrínseca de la materia podría ser, en algún sentido, fenoménica o protofenoménica. Recupera una idea de Bertrand Russell.

## 9. Por qué importa para la computación

Si alguien pregunta si un modelo de lenguaje es consciente, la distinción de esta clase evita confusiones. El modelo resuelve problemas fáciles: discrimina, integra, reporta. Que diga "siento curiosidad" es un dato sobre su función de reporte, no sobre su experiencia, igual que el criterio de reporte del programa no era un dato sobre la experiencia del observador. Las teorías del módulo 08 intentan dar criterios que vayan más allá del reporte; ninguna tiene aceptación general.

## 10. Ejercicios

1. Cambia d a 0.5 y a 3 en el programa. ¿Cómo cambian las tasas de aciertos con cada criterio y el d'?
2. ¿Qué criterio debería usar el observador para que la tasa de falsas alarmas sea exactamente 1 %? Calcúlalo con N.inv_cdf.
3. Un paciente acierta el 76 % de las veces en una elección forzada entre dos intervalos. ¿Qué d' corresponde?
4. Reconstruye el argumento de la brecha explicativa con la forma P1, P2, C, y di en qué se diferencia del argumento de los zombis.
5. ¿Por qué el ejemplo del agua y el H₂O se usa para atacar la premisa P2 del argumento de los zombis?
6. Un ilusionista dice que el problema difícil es un error de introspección. Da una consideración a favor y una en contra.

## 11. Respuestas razonadas

1. Con d = 0.5 las dos distribuciones casi se superponen: con el criterio de apuesta, la tasa de aciertos baja a cerca de 0.6 y la de falsas alarmas sube a cerca de 0.4, y con el criterio de reporte casi nunca dice "vi algo". Con d = 3, el criterio de reporte coincide con la media de la señal y el observador reporta haber visto algo en la mitad de los ensayos con estímulo. En todos los casos, el d' estimado es igual a d, porque el modelo es exactamente el que supone la fórmula.
2. Las falsas alarmas son 1 − Φ(c), así que c = z(0.99) = N.inv_cdf(0.99), aproximadamente 2.33.
3. De Φ(d'/√2) = 0.76 se obtiene d'/√2 = z(0.76), cerca de 0.71, así que d' es aproximadamente 1.0.
4. P1. Una explicación física de la conciencia debería permitirnos entender por qué un proceso físico se siente como se siente. P2. Ninguna explicación física conocida, ni concebible, nos permite entenderlo. C. Hay una brecha entre las explicaciones físicas y la experiencia. La diferencia es que la conclusión es sobre nuestro entendimiento, no sobre lo que existe; el argumento de los zombis concluye que el materialismo es falso.
5. Porque antes de la química era concebible que el agua no fuera H₂O, y sin embargo no es posible: el agua es H₂O. Si lo concebible no siempre es posible, P2 es falsa en general, y el defensor de los zombis tiene que explicar por qué en el caso de la conciencia sí lo sería. Chalmers responde que el caso es distinto, porque el concepto de experiencia no deja lugar a una diferencia entre cómo se presenta y lo que es.
6. A favor: la introspección se equivoca a menudo sobre los procesos mentales, como muestran muchos experimentos, así que no es raro que se equivoque también sobre la naturaleza de la experiencia. En contra: parece que para que haya una ilusión de experiencia tiene que haber alguna experiencia de la ilusión, y el ilusionismo tiene que explicar por qué esa objeción no es tan fuerte como parece.

## 12. Conexión con la investigación

La ciencia de la conciencia trabaja hoy sobre todo con el método del contraste: se comparan condiciones en las que el estímulo es el mismo pero el sujeto lo reporta o no, y se buscan los correlatos neuronales de la diferencia. La teoría de detección de señales y las medidas de metacognición, que comparan la confianza con el acierto, son herramientas centrales para separar la conciencia de los cambios de criterio que el programa de esta clase ilustra. Desde 2023 se han publicado los primeros resultados de colaboraciones adversariales que ponen a prueba teorías rivales con experimentos acordados de antemano, un tema del módulo 08.

## Recursos para profundizar

**Gratuitos**

- [Stanford Encyclopedia of Philosophy, "Consciousness"](https://plato.stanford.edu/entries/consciousness/) — los conceptos de conciencia y los problemas principales (inglés).
- [Stanford Encyclopedia of Philosophy, "Zombies"](https://plato.stanford.edu/entries/zombies/) — el argumento y sus respuestas (inglés).
- [Stanford Encyclopedia of Philosophy, "Qualia: The Knowledge Argument"](https://plato.stanford.edu/entries/qualia-knowledge/) — el tema de la clase siguiente (inglés).

**Libro comercial opcional**

- Chalmers, *The Conscious Mind* — el problema difícil, los zombis y el dualismo de propiedades, en el libro de 1996 (inglés).
