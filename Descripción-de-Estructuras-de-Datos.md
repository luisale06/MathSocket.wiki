El tablero que se despliega en pantalla está compuesto por instancias de una clase Casilla creada por los programadores. Esta clase guarda tanto el tipo como la posición de la casilla, además de un método "acción" y sobre esta super-clase casilla se heredan 3 subclases llamadas: Reto, Túnel y Trampa y cada una de estas sobrescribe el método "acción" a conveniencia de la programación. Sabiendo esto, la estructura de datos del proyecto viene dada de la siguiente forma:

**Clase "DoubleNodeObj":** Esta clase se encarga de crear los nodos donde se almacenarán los objetos de tipo casilla individualmente. Al ser un nodo doble, se puede acceder tanto al nodo siguiente como al anterior, lo cuál es de más utilidad que un nodo simple. Contiene métodos como: 
* ".getObj"
* ".getNext" / "getPrev"