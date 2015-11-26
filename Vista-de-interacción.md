**Diagrama de interacción número 1, mostrando como responder una pregunta:**

![](https://www.assembla.com/spaces/eafit-pi1-2015-1-unilearn/documents/dqmqficImr5BZdacwqjQXA/download/dqmqficImr5BZdacwqjQXA)

El diagrama 1 muestra que sucede dentro de la aplicación en uno de los casos de uso más importantes de la aplicación, responder una pregunta. El usuario interactúa con la vista de la pregunta, y envia una respuesta en formato JSON (este objeto JSON varía dependiendo del tipo de pregunta) al evaluador (:REvaluate) que se encarga de solicitar a la clase pregunta (:Question) que califique la respuesta. Luego de calificar, envía un puntaje al evaluador para que solicite la actualización de la información del usuario (puntaje y vidas) a la clase :User. Después que se realiza la actualización, la clase :Userscore almacena los puntajes y vidas que fueron modificados por :User, y se envía una respuesta al evaluador, informando que se actualizaron correctamente los puntajes y vidas del usuario. Esta actualización se presenta en las vistas, para que el usuario pueda enterarse si acertó o fallo al responder.

**Diagrama de interacción número 2, mostrando como unirse a un grupo:**

![](https://www.assembla.com/spaces/eafit-pi1-2015-1-unilearn/documents/dDJ0SqcImr5ybracwqjQYw/download/dDJ0SqcImr5ybracwqjQYw)

El diagrama 2 presenta el comportamiento de la aplicación cuando un usuario se une a un grupo de estudio. El usuario da clic en unirse a un grupo, en ese instante la vista se encarga de enviar al controlador, la clase :RRegister, los datos correspondientes al grupo para verificar si se el usuario puede acceder a éste. El contorlador se comunica con la clase :User, que hace parte del modelo, para que haga la comprobación. :User le responde al controlador, si no pudo acceder, informa con un mensaje negativo, y el controlador envía a la vista el mensaje para que lo muestre, de que no se pudó registrar. En caso de que si haya sido registrado en el grupo sin problemas, se envía una confirmación de éxito en la operación realizada.
