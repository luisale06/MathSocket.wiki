El tablero que se despliega en pantalla está compuesto por instancias de una clase Casilla creada por los programadores. Esta clase guarda tanto el tipo como la posición de la casilla, además de un método "acción" y sobre esta super-clase casilla se heredan 3 subclases llamadas: Reto, Túnel y Trampa y cada una de estas sobrescribe el método "acción" a conveniencia de la programación. Sabiendo esto, la estructura de datos del proyecto viene dada de la siguiente forma:

**1. Lista Doblemente enlazada de instancias de la clase Casilla.**

_Clase "DoubleNodeObj":_ Esta clase se encarga de crear los nodos donde se almacenarán los objetos de tipo casilla individualmente. Al ser un nodo doble, se puede acceder tanto al nodo siguiente como al anterior, lo cuál es de más utilidad que un nodo simple. Contiene métodos como:
* _".getObj":_ retorna la instancia de la clase casilla guardada en dicho nodo.
* _".getNext" / "getPrev":_ retorna la instancia de la clase casilla que está adelante o atrás de dicho nodo, respectivamente.
* _".setNext" / ".setPrev":_ cambia el nodo siguiente o anterior por el nuevo nodo introducido, con su respectiva instancia de la clase casilla.