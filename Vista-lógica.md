**## Diagrama de clases**

![](https://www.assembla.com/spaces/eafit-pi1-2015-1-unilearn/documents/aAMhV2cIer5ykZacwqjQWU/download/aAMhV2cIer5ykZacwqjQWU)

**Cátalogo de elementos:**

Topic: Se encarga de representar los temas o tópicos ofrecidos en la plataforma. Posee preguntas, teoria y ecuaciones que cambian, por lo que para el modelo de negocio, conviene tomarse como una identidad.

HelpTheory: Es una clase que representa el material, tanto de cada profesor, como también de los cursos ofrecidos al público en general. Es editable por el profesor, esto implica la necesidad de tratarla como entidad.

HelpEquation: Representa las ecuaciones asociadas a un tópico. Cuando el profesor dicta el curso, podrá hacer modificaciones sin necesidad de borrar la ecuación entera. Su edición y asociaciones con tópicos y cursos y su independencia de estos respecto a su existencia la hacen candidata a ser una entidad.
Course: Representa el curso dictado. Compuesto de tópicos y de usuarios. Necesariamente debe ser una entidad para permitir el cambio entre sus miembros.

User: Es la entidad del usuario. Posee una serie de atributos muy dinámicos como lo es su puntuación (scores) o la asociación con un curso. Además posee todo lo relacionado con la gamificación, este puede editar sus datos y el sistema actualiza a medida que su historial en la aplicación avanza.

HelpReport: Representa el reporte o mensaje que un usuario decide dar respecto a un problema o sugerencia sobre el curso. No es necesario que sea dinámico por lo que es un objeto de valor.

HelpVideo: Representa un video asociado a una pregunta. Debido a que se requiere solamente su persistencia y consulta para cada pregunta, es un objeto de valor asociado a una pregunta.

Question y descendientes: Representan las diferentes posibilidades para las preguntas. Cada pregunta es editable, tanto en enunciado como en respuesta, esto los hace entidades.

UserScore: Es la puntuación de un usuario respecto a una pregunta. Esto se hace de esta manera por la necesidad de saber en qué preguntas le fue mejor y retroalimentar al usuario. Como las preguntas permiten múltiples intentos, la puntuación puede cambiar por lo que se trata como entidad. Además esta clase permite registrar en el historial que preguntas ha realizado un usuario, cuál fue su puntuación, con esto poder mostrar las estadísticas y progreso. 

Answer: Son las respuestas que contienen los diferentes tipos de preguntas, estas pueden ser, solo una respuesta correcta, o varias correctas y así dependiendo de qué tipo de pregunta es la respuesta. Las respuesta solo se pueden eliminar o agregar por consiguiente es un objeto de valor. 


******

**Diagrama de paquetes**

![](https://github.com/slopezv2/Unilearn/blob/master/paquetes.jpg?raw=true)
