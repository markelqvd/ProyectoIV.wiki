# 1. Objetivos técnicos

El objetivo técnico principal es desarrollar un videojuego de aventura y puzles en 3D para PC utilizando Unity 6. El proyecto deberá contar con un sistema de interacción con objetos y elementos del escenario, inventario, exploración en primera persona, guardado automático y diferentes sistemas de interacción necesarios para resolver los puzles. Se buscará mantener una estructura de código organizada y sencilla que permita desarrollar el proyecto individualmente y facilitar futuras modificaciones.

# 2. Riesgos técnicos

Uno de los principales riesgos es la implementación del sistema de interacción y asociación de objetos, ya que será uno de los sistemas fundamentales del juego. También pueden surgir dificultades relacionadas con la gestión del inventario, las interacciones entre objetos y elementos del escenario, el guardado del progreso y la optimización de un escenario 3D con diferentes elementos ambientales. Para reducir estos riesgos se priorizará la creación de prototipos sencillos de cada sistema antes de desarrollar su versión definitiva.

# 3. Guías de estilo

Se utilizará C# para la programación del proyecto y se mantendrá una nomenclatura homogénea durante todo el desarrollo. Las variables y funciones utilizarán nombres descriptivos y se evitarán nombres ambiguos. Se priorizará el uso de variables privadas y se utilizarán propiedades o métodos públicos cuando sea necesario acceder a ellas desde otros sistemas.
El código se organizará en clases con responsabilidades concretas, evitando concentrar demasiada funcionalidad en un único script. Las condiciones y bucles seguirán una estructura clara y se utilizarán llaves {} incluso en bloques de una sola instrucción para mantener la legibilidad.
Los comentarios se utilizarán únicamente cuando sea necesario explicar una decisión o funcionamiento que no resulte evidente a partir del propio código.

# 4. Librerías externas

En esta primera fase no se establece ninguna librería externa obligatoria. Se priorizarán las herramientas y sistemas proporcionados por Unity 6.
Si durante el desarrollo fuese necesario incorporar alguna librería externa, se evaluará previamente su utilidad, compatibilidad y necesidad para el proyecto.

# 5. Organización de código (UML)

El código se organizará mediante diferentes sistemas independientes que permitan gestionar las principales funcionalidades del juego.
De forma inicial, se prevé contar con sistemas relacionados con:
* Interacción.
* Objetos.
* Inventario.
* Jugador.
* Puzles.
* Gestión del juego.
* Guardado.
* Interfaz.
La estructura UML se irá concretando durante el desarrollo a medida que se implementen los diferentes sistemas y se conozcan sus relaciones definitivas.

# 6. Política de ramas (git)

Se utilizará Git para controlar las diferentes versiones del proyecto.
Al tratarse de un proyecto individual, se mantendrá una estructura sencilla de ramas. La rama principal contendrá las versiones estables del proyecto, mientras que las nuevas funcionalidades o cambios importantes podrán desarrollarse en ramas independientes antes de incorporarse a la rama principal.
Los commits deberán describir de forma breve y clara el cambio realizado.

# 7. Presupuesto de performance

Como objetivo inicial, el juego deberá mantener un rendimiento estable de aproximadamente 60 FPS en un ordenador que cumpla los requisitos recomendados.
Se prestará especial atención a:
* Cantidad de objetos presentes simultáneamente.
* Iluminación y sombras.
* Efectos de niebla.
* Elementos ambientales.
* Uso de memoria.
* Tiempo de carga de las escenas.

# 8. Método de entrega de builds

Las builds se generarán para PC y se utilizarán para comprobar periódicamente el estado del proyecto.
Las versiones importantes se almacenarán de forma organizada y se identificarán mediante su número de versión. Antes de realizar una entrega se comprobará que el juego puede iniciarse correctamente y que sus sistemas principales funcionan.

# 9. Versionado

Se utilizará un sistema de versiones progresivo para identificar el estado del proyecto.
Inicialmente se pueden utilizar versiones como:
* v0.1 — Prototipo inicial.
* v0.2 — Sistemas principales implementados.
* v0.3 — Primer nivel jugable.
* v0.5 — Vertical slice.
* v0.8 — Contenido completo.
* v1.0 — Versión final.

# 10. Plataforma y requisitos

El proyecto estará dirigido exclusivamente a PC.

# 11. Elección de engine

El proyecto se desarrollará utilizando Unity 6.
La elección se debe principalmente a la experiencia previa con el motor, su capacidad para desarrollar videojuegos 3D y la disponibilidad de herramientas para gestionar escenas, físicas, iluminación, interacción, interfaz y programación mediante C#.