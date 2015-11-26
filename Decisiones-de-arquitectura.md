# Decisiones tácticas de arquitectura

***

1. **Interactividad pre-indentificación:** Se opta por manejar sesiones locales. En este caso, el framework de python para web: Flask, facilita el manejo de sesiones locales con lo que será posible migrar los datos o resultados de un usuario que aún no se haya registrado, a su perfil cuando lo realice.

2. **Registrarse:** Se implementará conexión a las APIs de las redes sociales más usadas con validaciones de datos para agilizar el registro de los usuarios. Esto es, incluir módulos independientes que se encarguen de esa parte y no modifiquen la lógica de negocio de Unilearn.

3. **Seguridad en los cuestionarios:**  