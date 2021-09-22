El tablero que se despliega en pantalla está compuesto por instancias de una clase Casilla creada por los programadores. Esta clase guarda tanto el tipo (String) como la posición (int) de la casilla, además de un método "acción" y sobre esta super-clase casilla se heredan 3 subclases llamadas: Reto, Túnel y Trampa y cada una de estas sobrescribe el método "acción" a conveniencia de la programación. También dentro de la programación se instancian dos objetos de tipo Casilla con tipo "Inicio" y "Final", sin embargo, estos objetos son instancias de la superclase, no herencias. Sabiendo esto, la estructura de datos del proyecto viene dada de la siguiente forma:

**1. Lista Doblemente enlazada de instancias de la clase Casilla.**

Clase _"DoubleNodeObj":_ Esta clase se encarga de crear los nodos donde se almacenarán los objetos de tipo Casilla individualmente. Al ser un nodo doble, se puede acceder tanto al nodo siguiente como al anterior, lo cuál es de más utilidad que un nodo simple. Contiene métodos como:
* _".getObj":_ retorna la instancia de la clase Casilla guardada en dicho nodo.
* _".getNext" / ".getPrev":_ retorna el nodo que está adelante o atrás, respectivamente.
* _".setNext" / ".setPrev":_ cambia el nodo siguiente o anterior por el nuevo nodo introducido, con su respectiva instancia de la clase Casilla.

Clase _"DoublyLinkedListObj":_ Esta clase se encarga de enlazar las instancias de tipo Casilla con ayuda de los métodos de "DoubleNodeObj". Realiza una cadena de nodos, los cuales contiene las instancias de la clase deseadas. Sus métodos principales son los siguientes:
* _".isEmpty":_ Verifica si la lista está vacía.
* _".addObjAtEnd" / ".addObjAtFront":_ Agrega un nodo que contiene una instancia de Casilla, ya sea al final de la lista o al principio, respectivamente.
* _".getNext" / ".getPrev":_ retorna el objeto dentro del nodo siguiente o anterior en la lista. Es un método directo sobre la lista, para extraer la instancia dentro de los nodos adyacentes, sin desordenarla o eliminar algún nodo.
* _".getNode":_ retorna la instancia dentro del nodo en cuestión.
* _".printList":_ imprime uno a uno el tipo que se le asignó a la instancia dentro del nodo (Túnel, Trampa, Reto, Inicio, Final). Este método es de referencia para corroborar que están barajadas.
* _".setPosition":_ le "setea" la posición a cada instancia dentro de cada nodo dentro de la lista, empezando por 0 y terminando en 15. Lo ideal es realizar este método cuando la lista ya está con las 14 casillas (Trampa, Reto, Tunel) barajadas (algoritmo explicado en la sección respectiva) y la instancia de Casilla de tipo "Inicio" añadida al frente y la de tipo "Final" de última, para que la asignación de posición sea la correcta.

**2. Lista Doblemente enlazada de listas doblemente enlazadas.**

Clase _"DoubleNodeSuper":_ Esta clase se encarga de crear los nodos donde se almacenarán las listas generadas por "DoublyLinkedListObj". De igual forma se puede acceder tanto al nodo anterior como al siguiente. Contiene métodos como:
* _".getList":_ retorna la instancia de la clase "DoublyLinkedListObj" guardada en dicho nodo.
* _".getNext" / ".getPrev":_ retorna el nodo que está adelante o atrás, respectivamente.
* _".setNext" / ".setPrev":_ cambia el nodo siguiente o anterior por el nuevo nodo introducido, con su respectiva instancia de la clase "DoublyLinkedListObj".

Clase _"DoublyLinkedListSuper":_ Esta clase se encarga de enlazar las instancias de "DoublyLinkedListObj" con ayuda de los métodos de "DoubleNodeSuper". Realiza una cadena de dos nodos (aunque podría crear las que se necesiten) los cuales contiene listas doblemente enlazadas de manera ordenada. Sus métodos principales son los siguientes:
* _".isEmpty":_ verifica si la lista está vacía.
* _".addListAtEnd":_ agrega un nodo que contiene una instancia de "DoublyLinkedListObj".
* _".getNext":_ retorna la lista dentro del nodo siguiente en la lista. Es un método directo sobre la lista, para extraer la instancia dentro del nodo adyacente, sin desordenarla o eliminar algún nodo.
* _".getNode":_ retorna la lista dentro del nodo en cuestión.
* _".printSuperList":_ imprime uno a uno el tipo (Túnel, Trampa, Reto, Inicio, Final) de casilla que está dentro de cada nodo de las listas enlazadas que estén dentro de la superlista, una por una. Este método es de referencia para corroborar que están barajadas.