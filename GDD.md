# 1. Overview

"Dear Keeper" es un videojuego de aventura y puzles en primera persona ambientado en una pequeña isla. El jugador llega a la isla tras recibir una carta del farero, quien afirma estar investigando unas cuevas y teme haber descubierto algo extraño. Al llegar, el farero ha desaparecido. El jugador deberá explorar la isla, investigar sus instalaciones y resolver diferentes puzles mediante la asociación lógica entre objetos y elementos del entorno para descubrir qué ocurrió.

A medida que avance la investigación aparecerán diferentes pistas que harán pensar que algo extraño o incluso sobrenatural está ocurriendo en la isla. Sin embargo, los acontecimientos tendrán explicaciones reales. El descubrimiento de una colonia de pingüinos viviendo en una cueva de la isla será uno de los principales misterios de la investigación. Paralelamente, el jugador irá encontrando fotografías, notas y objetos relacionados con el farero.

Finalmente, al acceder a la habitación privada del farero en el interior del faro, el jugador descubrirá que él mismo es el farero que estaba buscando. Debido a una enfermedad que afecta progresivamente a su memoria, el protagonista ha perdido sus recuerdos y ya no recuerda quién es. Antes de que su memoria empeorase, el propio farero escribió la carta y preparó diferentes obstáculos y pistas por la isla. De esta forma, si algún día regresaba sin recordar quién era, podría volver a descubrir su propia identidad mediante asociaciones y elementos que le resultasen familiares.

Género: Aventura, puzles, exploración y misterio

# 2. Project pillars

## Asociación

La resolución de problemas se basa principalmente en que el jugador observe el entorno y establezca relaciones entre objetos, animales y elementos del escenario. El jugador no recibe directamente la solución, sino que debe pensar: "Tengo esto y allí hay aquello. ¿Podrían estar relacionados?"

Por ejemplo, un perro bloquea un camino y el jugador encuentra posteriormente un hueso. La solución surge al relacionar ambos elementos. Este pilar también está presente narrativamente, ya que el protagonista deberá asociar pistas y recuerdos para reconstruir su propia identidad.

## Exploración

La isla debe resultar interesante de recorrer y observar. El jugador deberá desplazarse constantemente entre diferentes zonas para encontrar objetos y pistas necesarios para resolver los puzles. Las zonas no funcionan como niveles independientes, sino como un espacio conectado donde una pista encontrada en un lugar puede ser útil mucho más adelante y en otra zona.

## Misterio

La información se revela progresivamente. Durante la primera parte del juego, el jugador debe preguntarse:
* ¿Dónde está el farero?
* ¿Qué encontró en las cuevas?
* ¿Por qué desapareció?
* ¿Qué ocurre en la isla?
* ¿Por qué hay cosas aparentemente imposibles?
El juego proporcionará pistas suficientes para que el jugador pueda construir sus propias teorías.

## Narrativa ambiental

La historia se cuenta principalmente mediante:
* Objetos.
* Fotografías.
* Notas.
* Espacios.
* Sonidos.
* Cambios en el entorno.
* Pistas visuales.
No existen personajes vivos con los que conversar ni diálogos hablados. El entorno funciona como una fuente constante de información narrativa.

## Descubrimiento

El juego busca que las principales revelaciones sean consecuencia de la propia investigación del jugador. La identidad del protagonista no se explica directamente hasta el final. Las pistas anteriores deben adquirir un nuevo significado cuando el jugador descubre la verdad.

# 3. Project flow

El jugador llega a la isla y comienza a investigar la desaparición del farero, explorando sus diferentes zonas y resolviendo puzles mediante la asociación de objetos y elementos del entorno. A medida que avanza, descubrirá pistas sobre las cuevas, la presencia de los pingüinos y el propio farero, hasta conseguir acceder a su habitación en el faro, donde descubrirá finalmente que él mismo es el farero desaparecido.

# 4. Features y sistemas

## 4.1. Exploración

### Descripción general 

El jugador puede explorar libremente la isla y desplazarse entre sus diferentes zonas. La isla es pequeña y concentrada, por lo que el faro actúa como referencia visual constante desde gran parte del mapa.
Las principales zonas son:
* Faro.
* Casa del farero.
* Embarcadero.
* Playa.
* Cementerio.
* Cuevas.

### Objetivos

La exploración tiene como objetivo:
* Permitir descubrir nuevas pistas.
* Encontrar objetos.
* Conectar las diferentes zonas.
* Incentivar la observación del entorno.
* Construir progresivamente el misterio.
La exploración está directamente relacionada con los pilares de Exploración, Misterio y Descubrimiento.
Reglas
El jugador puede:
* Caminar por la isla.
* Observar objetos.
* Interactuar con elementos.
* Recoger objetos.
* Utilizar objetos sobre elementos del entorno.
* Entrar en nuevas zonas cuando haya encontrado la forma de acceder.

## 4.2. Asociación de objetos

### Descripción general

Es el sistema principal del juego. El jugador encuentra objetos que pueden utilizarse sobre determinados elementos del entorno para solucionar problemas. Los objetos no se combinan entre sí. Se utilizan directamente sobre elementos del escenario.
Ejemplo:
Cementerio → encuentra comida → pájaro → obtiene llave → casa del farero.

### Objetivos

El sistema pretende:
* Fomentar la observación.
* Hacer que el jugador establezca relaciones lógicas.
* Crear una sensación de descubrimiento.
* Integrar la jugabilidad con la narrativa.
También representa la forma en la que el protagonista recupera progresivamente conexiones con su propio pasado.
Reglas
* El jugador puede transportar un objeto en la mano.
* Los objetos pueden almacenarse en el inventario.
* Cada objeto tiene principalmente un uso previsto.
* Los objetos se utilizan sobre elementos del entorno.
* El jugador puede intentar asociaciones incorrectas.
* Las interacciones incorrectas tendrán respuestas coherentes.
* No existe una combinación directa entre dos objetos del inventario.

## 4.3. Inventario

### Descripción general

El jugador dispone de un inventario pequeño que permite conservar objetos encontrados durante la exploración. El inventario aparece en la parte derecha de la pantalla.

### Objetivos

Permitir al jugador recordar y transportar los elementos encontrados sin necesidad de volver inmediatamente al lugar donde los consiguió.
Reglas
* Los objetos recogidos pasan al inventario.
* El jugador puede consultar el inventario.
* Los objetos pueden seleccionarse para utilizarlos.
* El jugador puede llevar un objeto en la mano.

## 4.4. Investigación

### Descripción general

La investigación consiste en encontrar pistas que permitan comprender progresivamente qué ha ocurrido en la isla.
Las pistas pueden aparecer mediante:
* Notas.
* Fotografías.
* Objetos personales.
* Marcas en el entorno.
* Sonidos.
* Elementos relacionados con las cuevas.
* Huellas y plumas de animales.

### Objetivos

La investigación permite desarrollar el misterio y proporcionar contexto narrativo sin necesidad de personajes o diálogos. Está directamente relacionada con los pilares de Misterio, Narrativa ambiental y Descubrimiento.
Reglas
Las pistas no requieren ser recogidas siempre para poder avanzar. Algunas son necesarias para comprender determinados acontecimientos, mientras que otras sirven para proporcionar contexto adicional.

## 4.5. Narrativa ambiental

### Descripción general

El entorno cuenta parte de la historia mediante su diseño.
Por ejemplo:
* Fotografías antiguas en la casa.
* Herramientas abandonadas.
* Objetos personales.
* Habitaciones utilizadas durante años.
* Marcas relacionadas con la investigación de las cuevas.
* Restos y huellas de animales.
* Elementos que muestran que el farero llevaba tiempo investigando.

### Objetivos

Reducir la necesidad de exposición directa y permitir que el jugador interprete la información.
Además, algunos elementos adquirirán un nuevo significado después del giro final.

# 5. Tutorialización + Accesibilidad

El aprendizaje será principalmente directo y contextual. Al principio del juego se introducirá una situación extremadamente sencilla que enseñará la mecánica principal de asociación.

Por ejemplo:
Animal bloqueando un camino → encontrar alimento → utilizar alimento con el animal → camino desbloqueado.

De esta forma, el jugador aprende sin necesidad de una explicación extensa que:
1. Los elementos del escenario pueden tener una función.
2. Los objetos pueden utilizarse sobre ellos.
3. Las soluciones dependen de establecer relaciones lógicas.

# 6. Objetivos usuario

## Objetivo principal

Descubrir qué ha ocurrido con el farero. El jugador comienza la partida creyendo que debe encontrar a una persona desaparecida. Durante la investigación aparecen objetivos secundarios naturales:
* Explorar la isla.
* Encontrar objetos.
* Resolver obstáculos.
* Investigar las cuevas.
* Descubrir el origen de los sonidos y fenómenos extraños.
* Comprender la presencia de los pingüinos.
* Encontrar pistas sobre el farero.
* Acceder finalmente a su habitación.

## Objetivo final

Descubrir la identidad del protagonista. El jugador descubre que: El farero que estaba buscando es él mismo. La enfermedad que afecta a su memoria explica por qué no reconoce la isla ni su propia historia. El juego termina con la reconstrucción de esta identidad y el cierre de la investigación.

# 7. Controles

El juego está diseñado exclusivamente para teclado y ratón.
Moverse -> WASD
Mirar -> Ratón
Interactuar/recoger -> E
Inventario -> Tab
Menú -> Esc
