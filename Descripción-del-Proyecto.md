MathSocket es un juego de mesa para dos jugadores simultáneos. En primera instancia, se crean dos ventanas iniciales donde el jugador dos se conecta con el jugador uno mediante sockets; una vez que el jugador uno tiene ambos nombres da paso a la ventana de juego, en la cual cada jugador activa un dado virtual que genera un número entre uno y cuatro el cual le asigna la cantidad de casillas que avanza. El desplazamiento es en zigzag, tablero tiene una dimensión de 4 filas y 4 columnas, cuenta con cinco tipos de casillas diferentes las cuales son:

1. Inicio.
2. Reto.
3. Trampa.
4. Túnel.
5. Fin.

Cada una de las casillas tiene su función respectiva las cuales son las siguientes.

1. Inicio: No tiene ninguna función o método, pero es la casilla que indica el comienzo del tablero.
2. Reto: Hace que el jugador que caiga en ella, avance una casilla y además le da la posibilidad de plantearle un reto matemático al otro jugador, en caso de que este lo falle retrocede una casilla. Es la casilla más común del juego aparece al menos siete veces y los campos que van ocupar en el tablero se asignan aleatoriamente.
3. Trampa: Esta casilla tiene como función que el jugador que caiga en ella retroceda en el tablero una cantidad de casillas que se asignan al azar entre uno y tres.
4. Túnel: El método de esta casilla hace que el jugador que caiga en ella se le asigne una cantidad de casillas de forma aleatoria mínimo de 1 y máximo 3.
5. Fin: Esta casilla cierra el juego asignado como ganador al jugador que caiga en ella.

Cada jugador va tener un turno a la vez y las funciones de cada casilla solo se activan cuando el jugador cae en una de ellas por el dado, no cuando otra casilla los envía a una de ellas para así evitar que se caiga en un ciclo de movimientos entre casillas que, por ser aleatorio la asignación de casillas podría darse el caso de que sea infinito por eso se contempla la restricción anterior.

El programa se va ejecutar en dos partes, en la primera se van a desplegar dos ventanas diferentes en las cuales cada cual será en la que cada jugador ingrese su nombre, ambas están conectadas a través de sockets y hasta que ambos jugadores se conecten e ingresen sus nombres se va continuar el desarrollo del programa.

En la segunda parte del desarrollo del juego se despliega la ventana del juego, esta contiene un panel donde se desarrolla el Tablero del juego, acá cada casilla va tener un color en función del tipo de casilla que se le haya asignado, el orden se asigna de forma aleatoria a excepción de las casillas Inicio y Fin las cuales ambas van estar al principio y final del tablero respectivamente. Para hacer la impresión, del orden y color de cada casilla del tablero se usa una lista doblemente enlazada ya que se puede retroceder en dicho tablero, aunque después de la impresión del tablero este no cambia se usa la misma lista que se usa para manejar el desplazamiento de cada jugador.

En la ventana de juego también se imprime un panel al costado derecho el cual va indicar instrucciones básicas del juego, como cuas es el color de cada casilla (azul para Reto, rojo para Trampa, verde para Túnel y magenta tanto para Inicio como para Final), además de cual ficha representa a cada jugador y el turno de cada cual.

En la esquina inferior derecha estará el botón que activa el dado virtual, este es el mismo para cada jugador; lo que determina en función de cual se está ejecutando el dado es el turno en cuestión del jugador en juego.´

En el demás espacio que no ocupa el dado, de la parte inferior de la ventana está toda la interfaz necesaria para ejecutar los retos, tanto para el que envía el reto como para el que lo responde. Este panel solo se va activar cuando se active la función de las casillas retos y cada parte puede ser usada por cualquiera de los jugadores lo que va determinar quien los usa es el turno del juego ya que un jugador puede enviar un reto solo durante su turno pero la interfaz si va contemplar indicar quien esta usando cada parte de ella según sea necesario.


