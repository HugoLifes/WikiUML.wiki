# Welcome to the WikiUML wiki!
###  Métodos formales en especificaciones y diseño de software.

 ## Stakeholders:
Se refiere a todas las personas u organizaciones afectadas por las actividades y decisiones de una empresa

## Extend:
Son requerimientos que forman parte del proyecto que pasan por un proceso de alta si quieres dar de baja a un cliente, “Es opcional” que la funcionalidad se implemente.

## include:
Implica que uno tiene que estar forzosamente “requiere” o tiene que estar asociado.

## Actores:
Actores que están relacionados con otro tipo de artefactos, el tiempo puede ser un factor,

## Actores Primarios:
Inician y tienen el control de los casos de uso

## Actores secundarios:
Utilizan los casos de uso que tienen una afectación adicional

## Use case:
Especificación de una secuencia, Los casos de uso encapsulan una mayor parte del sistema y debe cumplir con ciertas funcionalidades

## Asociación:
Si dos clases en un modelo necesitaran comunicarse entre una y otra, será necesario un link para unirlos, eso se puede representar cómo una asociación
la asociación se puede representar con una linea entre las dos clases.

![](https://image.slidesharecdn.com/diagramadeclases-160628003907/95/diagrama-de-clases-22-638.jpg?cb=1467074875)

href: https://www.slideshare.net/jmachado614/diagrama-de-clases-63504919

## realización:
linea punteada

## Link:
El link es la única instancia de la clase que deja una asociación 

## Agregación y composición
Cuando se requieren componer objetos que son instancias de clases definidas por el desarrollador
de la aplicación tenemos dos posibilidades:
   
   1.Por valor: Es un tipo de relación estática, este tipo de relación es,
   comúnmente llamada composición(El objeto base se construye a partir del objeto incluido).

   

![](https://image.slidesharecdn.com/diagramadeclases-160628003907/95/diagrama-de-clases-31-638.jpg?cb=1467074875)
   
 

## Aggregation: 
Implica un relación donde un niño puede existir independientemente de un padre
ejemplo el (padre) es una clase y el student (un joven). si borras la clase el estudiante aun existirá.

*  Por referencia: Es un tipo de relación estática, 
   donde el tiempo de vida es independiente de quien lo incluye, este tipo es comúnmente llamada agregación (el objeto base utiliza al incluido para su funcionamiento ).

## Composición:
Implica una relación donde un niño no puede existir si no hay padre, ejemplo la clase es la casa y el cuarto (niño), el cuarto no puede existir sin la casa.

*  Por valor: Es un tipo de relación estática, este tipo de relación es,
   comúnmente llamada composición(El objeto base se construye a partir del objeto incluido).

### Ejemplo de Agregación y composición..

![](https://image.slidesharecdn.com/diagramadeclases-160628003907/95/diagrama-de-clases-31-638.jpg?cb=1467074875)

## Diagrama de clase:
Es un tipo de diagrama estático estructural que describe el comportamiento de 
un sistema mostrando clases, sus atributos, operaciones(o métodos), y 
la relación que tienen estos con los objetos y consta por un par de clases y relaciones entre clases.

## Características estructurales (atributos):
Definen que objetos “saben” representar el estado de un objeto de la clase 
son descripciones de las características  estructurales o estáticas de una clase. 

## Características de comportamiento (operaciones):
Definen que objetos de la clase “todo lo que puede hacer”
definir la forma en que los objetos pueden interactuar, las operaciones son descriptores de características de comportamiento o dinámica de una clase.

## Diagrama de secuencia:
Es un tipo de diagrama de interacción, los diagramas de interacción abordan 
la vista dinámica de un sistema. Un diagrama de secuencia es un diagrama de interacción que enfatiza 
el ordenamiento temporal de los mensajes. Representa los objetos y las clases involucradas en el escenario y la secuencia 
de mensajes intercambiados entre los objetos necesarios para llevar a cabo la funcionalidad del escenario.

