#TAREA: SwColaborativo
##Descripción del proyecto

Se parte de un proyecto ya desarrollado, y se pretende realizar una ampliación del mismo.

En la actualidad, el proyecto consta de cuatro clases:

* Point, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades.
* User, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones.
* DecimalCollection, maneja una colección de valores decimales de tipo double.
* Fraction, maneja fracciones matemáticas.

## Flujo de trabajo

- Develop es la rama de desarrollo, siempre estable y debe siempre superar todos los test. 

- Cada mejora tiene asociado un ticket y una entrada en la wiki. 

- Por cada mejora el programador asignado creará una rama a partir de develop con el nombre "feature#X" donde estabilizará el nuevo código asociado a la mejora. Una vez terminada la tarea, si develop hubiese evolucionado desde que se inició la tarea se incorporan los cambios de develop y se vuelve a estabilizar la rama "feature#X". Por último, en develop se incorporan los datos de nuestra tarea incorporando los cambios de la rama "feature#X" .

- Cada operación merge debería ir asociada a un nuevo commit (hay que forzar un nuevo commit al incorporar los cambios de la rama feature#X a develop).

- Preferiblemente el mensaje del commit incluirá una referencia al número de ticket (por ejemplo merge Feature#X reference #3).