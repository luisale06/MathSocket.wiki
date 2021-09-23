Cada clase cuenta con algoritmos que favorecen la funcionalidad de la misma. Tanto bucles, como acciones asignadas a botones y movimiento. A continuación se detallan los algoritmos principales implementados en la programación del proyecto.

* Clase _Client y Server:_ en estas clases se implementaron acciones asignadas a botones mediante el método ActionListener. Una de estas acciones en la ventana Server (nuestro segundo jugador) es abrir un socket con un puerto que envía el nombre que este jugador introdujo; por último, el socket se cierra. Seguidamente, en la ventana Client (nuestro primer jugador) y mediante un hilo (Thread), se creó un bucle while que abre un ServerSocket que se encarga de recibir el nombre enviado por el segundo jugador. Finalmente, al haber dos jugadores listos, se habilita el botón de iniciar que comienza el tablero. Este último guarda ambos nombres para imprimirlos en pantalla.
* Clases _DoubleNodeObj y DoubleNodeSuper:_ mediante los métodos explicados en la sección de estructuras de datos, estas clases se encargan de crear los nodos necesarios para almacenar la información deseada, ya sea objetos de tipo Casilla para DoubleNodeObj u objetos de tipo DoublyLinkedListObj para DoubleNodeSuper. Además sus algoritmos están pensados de manera doble, valga la redundancia, lo cuál permite poder acceder no solo al nodo siguiente, sino al anterior y poder implementar más algoritmos sobre ellos también. Para conocer el nombre y explicación de cada método, diríjase a la sección anteriormente mencionada.
* Clases _DoublyLinkedListObj y DoublyLinkedListSuper:_ estas dos clases son las listas doblemente enlazadas que se utilizan en el programa, su función es encadenar nodos creados por las clases explicadas en el párrafo anterior como un mismo objeto. Esto permite que el programa pueda entender el tablero como una estructura de casillas ordenadas y que esta se recorra para extraer sus funciones y variables. Además, permite la creación de otros algoritmos explicados a continuación. La explicación correspondiente de cada método y su nombre se detalla en la sección de Estructuras de Datos de la Wiki.
* Clase _randomCasillas:_ se comienza con un contador para cada casilla (7 Retos, 4 Trampas y 3 Tuneles), esto porque, al ser un tablero 4x4, 14 de las casillas deben ser (Trampa, Tunel y Reto). Después un bucle while que corre hasta que existan 14 casillas, asigna la creación de casillas, el "seteo" de sus tipos y su respectiva  implementación en la lista enlazada de acuerdo a un valor aleatorio del 1 al 3. Después de crear cada una evalúa cambia el valor aleatorio para crear una diferente. Cabe recalcar que la condición para que se cree la casilla también depende de si el contador de cada una sigue siendo mayor o igual a 1, ya que si no lo es, significa que ya se crearon suficientes casillas de ese tipo. Finalmente se le añade al principio y al final de la lista enlazada las instancias de Casilla de tipo "Inicio" y "Final", respectivamente, se llama al método .setPosition anteriormente explicado para que las enumere del 0 al 15 y la lista se crea de manera exitosa.
* Clase _Avatar:_ 
Esta clase construye el objeto que se va utilizar para representar los movimientos de los jugadores, se le asigna uno diferente a cada uno.
El método “public Avatar(Lienzo game, int temp) “ es el que instancia a dicho objeto, recibe como parámetro  un objeto de clase “Lienzo” que es el “Canvas” donde se va dibujar el “Avatar”, y una variable entera que se le va asignar a otra a lo interno de la clase en cuestión, para posicionarlo en el eje y, esto se hace para que a la hora de  construir el avatar para ambos jugadores no se dibujen uno encima de otro.
Para poder ubicar el avatar en el tablero se usa una variable que es la referencia de la posición de la lista doblemente enlazada que maneja la lógica del juego pero esta clase “Avatar “ es solo para visualizar los movimientos por eso no tiene una interacción directa con dicha lista. La variable de la posición se le agrega con el método “void setPos(int p) { pos = p;}”.
Por último está el método "void move() {…}". Este método se encarga de mover, mediante coordenadas, al avatar tanto del primer jugador como del segundo. Esto lo realiza mediante condicionales que identifican si el jugador está en la primera, segunda, tercera o cuarta fila y, finalmente, un contador mueve el objeto horizontalmente de 45 en 45 píxeles hasta que logra llegar al final de la fila, cayendo así a la condicional siguiente.
* Clase _Lienzo:_
Esta es una herencia de “Canvas”, en ella se va dibujar el tablero y agregar los objetos avatares que serán las fichas de los jugadores. Recibe como parámetro la lista doblemente enlazada porque es la referencia para asignar los colores y se aprovecha la naturaleza de la misma para devolverse al campo de inicio antes de repintar el tablero.“public Lienzo(DoublyLinkedListObj l,DoublyLinkedListObj l2) {list = l }”.
Se utiliza el método “Paint” propio de la clase “Canvas” y en él se define un ciclo, en el cual va tener condicionales para comparar el tipo de casilla de la lista en ese momento para asignar un color al cuadro del tablero, al final de cada iteración se corre un campo de la lista .
Cuando termina todo el ciclo anterior se inicia otro solo para retroceder en la lista y dejarla en el orden original para el siguiente “repaint”.
* Clase _Casilla:_
Esta es una clase Genérica, para heredar sus atributos y métodos a las clases Inicio, Reto, Trampa, Túnel y Fin. Se le puede agregar un “String” que para usarlo como identificador de que tipo de casilla es, además de una variable tipo entera que es una referencia para el orden en la lista doblemente enlazada. Tiene un método que recibe como parámetro la lista doblemente enlazada que maneja la lógica del juego, en este caso el método es “accion(DoublyLinkedListObj l)”, y va afectar la posición del jugador según la función de cada casilla.
* Subclase _Casilla Reto:_
Es una subclase de casilla y hereda todos sus métodos.
Lo primero que hace es que el jugador que caiga en ella avance una casilla en el tablero y luego activa toda la interfaz necesaria para desarrollar los retos matemáticos del juego.
* Subclase _Casilla Trampa:_
También es una subclase de casilla, y su método “acción”, genera un numero aleatorio el cual indica cuantos espacios retrocede el jugador este numero va ser las veces que se itera un ciclo en el cual cada ves que se ejecuta retrocede un nodo en la lista encargada de llevar el desplazamiento del jugador en turno.
* Subclase _Casilla Túnel:_
La lógica de esta casilla es muy parecida a la Trampa, lo que cambia es que avanza en vez de retroceder. Se genera un numero aleatorio que determina el numero de iteraciones de un ciclo en el cual se avanza un nodo en cada iteración.
* Subclase _Casilla Inicio:_
Esta casilla solo se encarga de ser la referencia de que inicia el tablero.

* Subclase _Casilla Fin:_
En el momento que un jugador llegue a esta casilla gana el juego.

* Clase _MathSocket:_ Esta es la clase principal del juego la que se encarga de integrar todas las demás clases involucradas. En su instancia se crean los objetos necesarios para lógica de la ventana donde se desarrolla el juego.

El método encargado de crear los objetos que se encargan de la interfaz se llama inter (“public void inter(String nombre1, String nombre2) {}”).
Esta clase tienen un botón que es el que genera el Dado virtual, justamente después de esto se genera el recorrido del objeto que representa la ficha del jugador y al caer en la casilla se activa el método de esta a través de una método llamado “jugada” que recibe de parámetro la casilla donde cayo el jugador. 

En la Función “Jugada” se emplean condicionales, como esta:
“if (c.getTipo() == "Trampa") {“ 
Que por medio de “Strings” y el método propio de las Casillas que retorna su tipo, ejecuta lo que corresponde en función de la casilla donde cayó el jugador, esto es para procurar hacer una separación de eventos, para que cuando se de que alguno pueda generar el triunfo de un jugador no desplegar el método acción de la “casilla” o en el caso de “Reto” que después de ejecutar su método  “acción”, se debe desplegar la interfaz del reto que esto es una tare de la clase “Math Socket” y no de la casilla propiamente.

El método que se encarga de hacer que el jugador avance cuando se activa el dado es independiente y es único que activa las acciones de las casillas se llama avanzar, este recibe el numero aleatorio creado por el método “dado”, guardado en una variable global y a través de un ciclo se va correr un nodo las veces de dicho número. 

   public void avanzar(int a, DoublyLinkedListObj l) {

        while (a != 0) {

            l.getNext();

            a--;} }

