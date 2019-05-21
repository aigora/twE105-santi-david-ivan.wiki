# Wiki
## Introducción
Nuestro programa consiste en un combate por turnos contra un enemigo controlado por el ordenador. El programa está organizado en varias librerías donde están almacenadas las funciones necesarias para el funcionamiento del juego.
Las funciones usadas en el proyecto tienen usos muy variados, operaciones sencillas, asignación de valores (con ayuda de punteros), control de las decisiones del enemigo permitiendo a este poder desarrollar estrategias de combate a lo largo del juego además de una función que irá leyendo ficheros que servirán como ayuda al jugador durante la partida y para, de alguna manera, ambientar el combate contando una historia según avance la partida.

![](https://github.com/aigora/twE105-santi-david-ivan/blob/Santi/imagenes/inform%C3%A1tica%201.PNG)
## Dificultad
Al iniciar el programa aparece un menú inicial en el que podemos elegir comenzar la partida, ajustar la dificultad o salir del programa. Una vez elegido la opcion de ajuste de dificultad se abre la primera librería que se usa en el juego. En ella podemos encontrar una función que, al ejecutar el programa, nos muestra en pantalla tres modos de juego modo fácil , normal, difícil. Cada uno de estos niveles dota tanto al jugador como al enemigo de estadísticas reguladas acorde con la dificultar elegida. Si se comienza la partida sin haber especificado una dificultad en concreto, el juego iniciará en el nivel de dificultad intermedio.

![](https://github.com/aigora/twE105-santi-david-ivan/blob/Santi/imagenes/informatica%2017.PNG)
## Stats
Una vez se ha decido empezar el juego se abre la librería stats compuesta por menú en el cual el jugador puede ver el valor de sus estadísticas básicas en función a la dificultad elegida y modificar algunos de sus atributos (ataque, salud, curación, evasión y defensa). Con ayuda de punteros con el propósito de asignar valores, el jugador puede canjear 10 "puntos" para aumentar 5 unidades el atributo que se desee (50 unidades en caso de la salud) y así permitir que cada vez que se juegue se pueda elegir una estrategia distinta para intentar derrotar al enemigo.
![](https://github.com/aigora/twE105-santi-david-ivan/blob/Santi/imagenes/informatica%203.PNG)

## Jugador
Como jugador tu objetivo es derrotar al enemigo antes de que él acabe contigo. Para ello dispones de la posibilidad, en primer lugar, de personalizar tus estadísticas de combate antes de la partida además de disponer de una pequeña ventaja al ser tuyo el primer turno de la partida. Durante tus turnos dispondrás de 5 opciones para elegir. Podrás atacar, curarte, modificar tus atributos (aumentar el ataque, aumentar la curación, aumentar la evasión o aumentar la defensa), ver tus tanto tus estadísticas como las del enemigo o rendirte. Tanto las opciones de ataque, curación y los modificadores están regulados por funciones, que mediante la obtención de un valor aleatorio positivo acotado por un valor máximo, dañarán al enemigo (en caso del ataque), aumentarán la salud del jugador (en caso de la curación) o añadirán dicho valor al atributo que se quiera mejorar (en caso de los modificadores).  
![](https://github.com/aigora/twE105-santi-david-ivan/blob/Santi/imagenes/informatica%204.PNG)

## Enemigo 
Las funciones incluidas en la librería del enemigo son análogas a las del jugador aunque con ciertas diferencias. Una de esas diferencias es el cambio de las funciones reguladoras de los modificadores de aumento de evasión y aumento de defensa del jugador por funciones de reducción de la curación del jugador y de reducción del ataque del jugador. La toma de decisiones también es distinta, como dije anteriormente, hemos creado una función que otorga al enemigo de la capacidad de desarrollar estrategias simples de combate. El funcionamiento de estas estrategias viene regulado por una función que hace elegir al enemigo si atacar, curarse o modificar sus estadísticas. Todo ello con igual probabilidad de elección. En caso de elegir modificar sus atributos, inicialmente, se comporta igual que en el caso anterior teniendo cada elección la misma probabilidad de ser elegida hasta el momento en el cual alguno de esos atributos llega al máximo valor elegido. En este caso, cuando el enemigo tenga que elegir de nuevo entre los modificadores, se omitirá el atributo que tenga el máximo valor reajustando las probabilidades para volver a una situación en la cual, las opciones de modificación restantes, vuelvan a tener la misma probabilidad de ser elegidas.

## Partida
La librería "partida" sostiene las bases del juego ya que usa las librerías del enemigo y del jugador haciéndola transversal a todas las demás librerías ya que en ella se encuentran las funciones responsables de el sistema de turnos, como realizar las acciones además de la inteligencia artificial del enemigo (código visible en la imagen).
![](https://github.com/aigora/twE105-santi-david-ivan/blob/Santi/imagenes/informatica%205.PNG)
 
