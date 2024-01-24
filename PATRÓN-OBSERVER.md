# Patrón Observer<br>
![](https://github.com/Soffivp/manifiestoReactivo/blob/main/imagenes/observer-comic-1-es.png)<br>
Observer es un patrón de diseño de comportamiento que te permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando, los actores que intervienen en la operacion son las siguientes.<br>
* Subject: es la interfaz/clase abstracta del objeto que observaremos. Este objeto tiene métodos para suscribirnos a sus cambios y desuscribirnos, además de un método para notificar a todos los observadores.<br>
* Observer: es la interfaz del observador, solo tiene un método para avisarle de que se han producido cambios en el Subject (clase observada).<br>
### Explicacion de cada uno de sus componentes<br>

* IObservable: Interface que deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar. <br>
* ConcreteObservable: Clase que desea ser observada, ésta implementa IObservable y debe implementar sus métodos.<br>
* IObserver: Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.<br>
* ConcreteObserver: Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.<br>
![](https://github.com/Soffivp/manifiestoReactivo/blob/main/imagenes/descarga.png)
### Ventajas <br>

* Permite modificar las clases subjects y las observers independientemente. Se pueden rehusar clases subjects sin rehusar sus clases observers.<br>
* Permite añadir nuevas clases observers a una clase subject que ya tenía asociadas unas clases observers sin modificar la clase subject o alguno de esas 
  clases observers que ya tenía.<br>
* Permite que dos capas de abstracción de diferentes niveles de abstracción se puedan comunicar entre sí sin romper esa división en capas de abstracción. 

### Desventajas <br>
* No se especifica el receptor de una actualización. Se envía a todos los objetos interesados
* Actualizaciones inesperadas. Se podrían producir actualizaciones en cascada muy ineficientes.<br>
* Permite comunicación broadcast, es decir, un objeto subject envía su notificación a todos los objetos observers que lo estén observando sin enviárselo a ningún observer en concreto (el mensaje no tiene un destinatario concreto). Todos los observers reciben el mensaje y deciden si hacerle caso ó ignorarlo.<br>


