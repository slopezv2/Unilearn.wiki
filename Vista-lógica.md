**## Diagrama de clases**

![](https://www.assembla.com/spaces/eafit-pi1-2015-1-unilearn/documents/aAMhV2cIer5ykZacwqjQWU/download/aAMhV2cIer5ykZacwqjQWU)

**Catalogo de elementos:**

**Topic:** Se encarga de representar los temas o tópicos ofrecidos en la plataforma. Posee preguntas, teoria y ecuaciones que cambian, por lo que para el modelo de negocio, conviene tomarse como una identidad.

**HelpTheory:** Es una clase que representa el material, tanto de cada profesor, como también de los cursos ofrecidos al público en general. Es editable por el profesor, esto implica la necesidad de tratarla como entidad.

**HelpEquation:** Representa las ecuaciones asociadas a un tópico. Cuando el profesor dicta el curso, podrá hacer modificaciones sin necesidad de borrar la ecuación entera. Su edición y asociaciones con tópicos y cursos y su independencia de estos respecto a su existencia la hacen candidata a ser una entidad.
**Course:** Representa el curso dictado. Compuesto de tópicos y de usuarios. Necesariamente debe ser una entidad para permitir el cambio entre sus miembros.

**User:** Es la entidad del usuario. Posee una serie de atributos muy dinámicos como lo es su puntuación (scores) o la asociación con un curso. Además posee todo lo relacionado con la gamificación, este puede editar sus datos y el sistema actualiza a medida que su historial en la aplicación avanza.

**HelpReport:** Representa el reporte o mensaje que un usuario decide dar respecto a un problema o sugerencia sobre el curso. No es necesario que sea dinámico por lo que es un objeto de valor.

**HelpVideo:** Representa un video asociado a una pregunta. Debido a que se requiere solamente su persistencia y consulta para cada pregunta, es un objeto de valor asociado a una pregunta.

**Question y descendientes:** Representan las diferentes posibilidades para las preguntas. Cada pregunta es editable, tanto en enunciado como en respuesta, esto los hace entidades.

**UserScore:** Es la puntuación de un usuario respecto a una pregunta. Esto se hace de esta manera por la necesidad de saber en qué preguntas le fue mejor y retroalimentar al usuario. Como las preguntas permiten múltiples intentos, la puntuación puede cambiar por lo que se trata como entidad. Además esta clase permite registrar en el historial que preguntas ha realizado un usuario, cuál fue su puntuación, con esto poder mostrar las estadísticas y progreso. 

**Answer:** Son las respuestas que contienen los diferentes tipos de preguntas, estas pueden ser, solo una respuesta correcta, o varias correctas y así dependiendo de qué tipo de pregunta es la respuesta. Las respuesta solo se pueden eliminar o agregar por consiguiente es un objeto de valor. 


******

**Diagrama de paquetes**

![](https://github.com/slopezv2/Unilearn/blob/master/paquetes.jpg?raw=true)

Catalogo de elementos:

**Unilearn:** Es el paquete global que contiene los archivos que especifican las dependencias, los paquetes internos y demás archivos temporales y necesarios que la aplicación por sí misma crea.
Existe aquí el archivo app.py el cual contiene la ejecución global de la aplicación. Se puede asumir que este archivo es el equivalente al main.

**resources:** Este paquete contiene los XML con las preguntas y sus opciones de respuesta. Se tratan de archivos planos en formato XML que serán utilizados como recursos de la aplicación. Estas preguntas son provistas por Proyecto 50

**JSON:** Puesto que como equipo de trabajo consideramos que es mejor trabajar con formatos .json por su simpleza y facilidad de uso, en esta carpeta se encuentran los archivos de resources convertidos a JSON.

**migrations:** Este paquete contiene toda la información de los modelos a través del tiempo, tanto cambios, adiciones y sustracciones en los mismos. los archivos de esta carpeta son generados de forma automatica por alembic (un modulo de migración) el cual lo usa entre muchas cosas para la comunicación con la base de datos, instanciación de objetos obtenidos de la misma y otras funciones; en sí cada archivo que pertenece a este paquete es un mapeo del estado del modelo en un momento puntual y el cual sirve de referencia para las operaciones sobre el mismo.

**versions:** Este paquete es un soporte al paquete migrations y en él se encuentran las revisiones que hacen que el modelo sea válido y evita la mayoría de errores comunes como errores de tipos o atributos que contengan variables inexistentes.

**app:** En el paquete app se encuentran tanto los paquetes de los HTML, como los archivos de Python que definen los modelos y las vistas. El archivo rest.py define los recursos de la aplicación en cuanto a su API. Como equipo de trabajo consideramos que es mejor trabajar con un API que permita tanto como crear los cursos, las preguntas, sus respuestas, y que califique las soluciones a dichas preguntas. Dicha API retorna como respuesta archivos JSON.

**static:** En el paquete static se encuentran los estilos CSS y demás que se utilizan en los archivos HTML. Utilizamos un tema de Twitter Bootstrap el cual puede ser visible en http://unilearn.heroku.com . En este paquete también se encuentran los subpaquetes IMG (que contiene las imágenes necesarias), CSS (hojas de estilo en cascada), y JS (scripts de javascript).

**templates:** En el paquete templates están implementadas las vistas: archivos HTML con responsive design que son necesarios para el funcionamiento en distintas plataformas.




