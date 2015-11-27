# Decisiones tácticas de arquitectura

***

1. **Interactividad pre-indentificación:** Se opta por manejar sesiones locales. En este caso, el framework de python para web: Flask, facilita el manejo de sesiones locales con lo que será posible migrar los datos o resultados de un usuario que aún no se haya registrado, a su perfil cuando lo realice.

2. **Registrarse:** Se implementará conexión a las APIs de las redes sociales más usadas con validaciones de datos para agilizar el registro de los usuarios. Esto es, incluir módulos independientes que se encarguen de esa parte y no modifiquen la lógica de negocio de Unilearn.

3. **Seguridad en los cuestionarios:** Para evitar la modificación de un usuario sin permisos, se podría solicitar siempre información por medio de su sesión; otra posibilidad es evitar que el usuario vea específicamente la url o llamado al servidor, lo que le ocultaría los servicios expuestos para realizar el procesamiento.

4. **Pasar de ser estudiante a maestro:** Una forma de garantizar el histórico en el cambio de permisos es evitar la sobre-escritura de los permisos y el rol, sino mantenerlo como un historial aunque implique mayor espacio en disco.

5. **Retroalimentación para el estudiante:** El servidor y/o proveedor de hosting deberá permitir escalamiento en hardware y distribución de cargas, con lo que el procesamiento pesado de los resultados de los estudiantes pueda ser tratado de varios llamados a la vez. Esto basado en que se trata de consultas. Igualmente, sería posible recurrir a decisiones adicionales, como el uso de servidores distribuidos alrededor del mundo para las diferentes zonas del planeta, una vez se haya masificado la plataforma.

6. **Creación de un grupo:** La base de datos debe estar optimizada para inserciones y modificaciones con lo que se busca responder rápidamente a los cambio realizados en los grupos.

7. **Portabilidad de la plataforma a diferentes dispositivos:" Para la web con diseño adaptativo se usará HTML (en su versión 5) como lenguaje de marcado, CSS (en su versión 3) para el diseño (y mediante media-querys la adaptación),  y Javascript como lenguaje del lado del usuario para animaciones, peticiones y otros. Para la comunicación de datos entre la plataforma y las aplicaciones se usará JSON como lenguaje de transferencia.

8. **Internacionalización de la aplicación:** En la plataforma se manejara en la base de datos una estructura en la cual un texto sea una variable y dependiendo del idioma se le asigne el valor (el texto traducido correspondiente). En ambas implementaciones para soportar todos los diferentes idiomas se usará codificación UTF-8 (Unicode) para que interprete todos los caracteres correctamente.

9. **Seguridad de la aplicación y la plataforma:** Las peticiones y los datos personales tanto que reciba como que envíe el servidor se enviaran cifradas y tendrá como clave una variable no-estática pero si recuperable de forma que no se pueda encontrar un patrón en el cifrado de las mismas. para ello se han analizado varios algoritmo potenciales a utilizar. Otro apartado es que este tipo de peticiones e intercambios deben hacerse sobre HTTPS (sea con SSL o TLS).

10. **Disponibilidad:** Para esto se tomaron dos decisiones cruciales: la primera, la contratación de un servidor que garantice el “95% Uptime” o más; y la segunda, la implementación de la plataforma del lado del servidor en el lenguaje Python. Al ser posible que ocurran errores de tipos (al tener tipado dinámico), u otros, se debe implementar el manejo de excepciones y errores para cada parte del código factible a fallos.