# Atributos de calidad
Para relatar mejor los atributos del proyecto, se usarán escenarios.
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

***
## Escenario 2: Registrarse
### Descripción:
La aplicación debe propiciar un registro rápido para el usuario, quien podría decidir registrarse desde su smartphone.
### Afecta:
Usuario, integridad de información, interfaz de usuario, validaciones internas.
### Origen del Estímulo:
Usuario  
### Estímulo:    
Seleccionar la opción de registrar que saldrá si el usuario no está logueado. También si se realizó una actividad y se presenta el Escenario #1.  
### Entorno:
Conexión a internet desde cualquier dispositivo y no está registrado. 
### Artefacto    
Formulario de registro de usuarios con posibilidad de registrarse con redes sociales (Facebook, Google, Twitter). Llamadas a los servidores de las aplicaciones para  petición de datos . 
### Respuesta:
Mensaje de confirmación, ya sea positiva o negativa, eso depende si cumple con las validaciones del formulario. Validaciones como, correo, nombre de usuario no existente, aceptación de los términos de uso.
Medida de la Respuesta
El servidor debe registrar, validar y notificar su registro.

![Imagen de registro](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/registro.png)
***

## Escenario 3: Seguridad en los cuestionarios
### Descripción:	 	 	
Un usuario no debe poder modificar el estado de una pregunta por medio de la URL o el servicio expuesto.
### Afecta:
Seguridad, integridad, autenticidad.
### Origen del Estímulo:		 	 	 	
Un usuario que responde preguntas en cualquiera de los cursos.
### Estímulo:    
El usuario intenta modificar la URL de la pregunta.
### Entorno:
Condiciones normales de operación. La plataforma corre en el explorador del dispositivo  del cliente.
### Artefacto:    	 	
Cuestionarios o pregunta actual.
### Respuesta:    
Ninguna modificación en el estado de la pregunta.
### Medida de la Respuesta:
Se realizarán pruebas para intentar inyectar por la URL una modificación en las preguntas desde cada perfil en los cuestionarios.

![Imagen pregunta](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/pregunta.png)

***

## Escenario 4: Pasar de ser estudiante a maestro
### Descripción: 
Un usuario común, después de haber manejado la plataforma un tiempo, decide que quiere entrar en la red de maestros de Unilearn, así que comprá el paquete para serlo. 
### Afecta: 
Usabilidad, integridad, desempeño, accesibilidad.	
### Origen del Estímulo
Un usuario compra el paquete Profesor en la tienda.
### Estímulo:    
El usuario presiona el botón comprar paquete.
### Entorno:    
Plataforma,en condiciones de uso normales.
### Artefacto:    
Perfil de usuario que será modificado.
### Respuesta:
El usuario obtiene más permisos de los que tenía antes, los cuales le permiten crear cursos y modificarlos.
### Medida de la Respuesta:
En menos de tres segundos, se deben efectuar los cambios necesarios en la base de datos para que el perfil de usuario obtenga los permisos que se adquieren al comprar el paquete de profesor. Dichos permisos deben estar funcionales a partir de dichos tres segundos.

![Imagen cambio de rol](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/cambio.png)

***

