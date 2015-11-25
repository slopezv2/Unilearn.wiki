# Atributos de calidad

***

## Escenario 1: Interactividad pre-indentificación
### Descripción:
Se requiere que el usuario pueda interactuar con el sistema en ciertas funciones, aún cuando no se haya registrado para motivarlo a hacerlo.
### Afecta:
Integridad, mayor cubrimiento de toda la plataforma.
### Origen de estimulo:
Usuario sin registro
### Entorno:
Llamado de browser desde una terminal inteligente con conexión a internet, para realizar actividades.
### Artefacto:
Validación interna si el usuario está logueado, por medio de consultas a la sesión local del usuario y la base de datos.
### Respuesta:
![Respuesta para Escenario 1](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/tryAgain.png)
### Medida de la respuesta:
EL mensaje para el registro siempre debe aparecer cuando un usuario sin registro realice una actividad