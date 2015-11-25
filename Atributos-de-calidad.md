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

## Escenario 5: Retroalimentación para el estudiante
### Descripción:
Cada usuario posee la opción de ver el resultado de los ejercicios que ha realizado. Se necesita que el servidor bajo estrés (aproximadamente 5000 usuarios en línea a la vez) pueda mostrar la retroalimentación al usuario.
### Afecta:
Desempeño, rendimiento.
### Origen del Estímulo
El deseo del usuario por saber cómo va en determinado curso.
### Estímulo:    
El usuario selecciona la opción Perfil de su menú.
### Entorno:  
El sistema está bajo carga pico de aproximadamente 5000 (dicha cantidad puede cambiar debido a que es un número ideal lejano de la realidad) usuarios a la vez, pero el usuario tiene una conexión rápida.
### Artefacto:
Test de respuesta bajo estrés para el sistema y base de datos
### Respuesta:    
Si cumple, debería de mostrar los resultados de un usuario. Si el sistema colapsó, debería mostrar una página de error.
### Medida de la Respuesta:
Si cumple, debería de mostrar los resultados de un usuario con un retraso no mayor a 10 segundos. Si no, podría demorar más de 10 segundos o es que el sistema colapsó.

![Imagen de consulta pefil](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/perfil.png)
***
## Escenario 6: Creación de un grupo
### Descripción:
Cuando un usuario de tipo profesor llena el formulario para crear un curso este se debe ver
reflejado en el sistema con la creación un nuevo grupo y permitirle al dueño la posibilidad de
modificarlo.
### Afecta:
Desempeño, Autenticidad, Robustez de contenidos de la plataforma.
### Origen del Estímulo:
Un usuario de tipo profesor llena el formulario para crear un grupo del panel de control.
### Estímulo:
Crear un curso para luego añadir estudiantes y ponerles ejercicios.
### Entorno:
Debe ser un usuario logueado de tipo profesor (o superior [admin]) en el panel de
control en el formulario de creación de grupos.
### Artefacto:
Test de respuesta bajo estrés para el sistema y base de datos
### Respuesta:
El sistema lanza una alerta del resultado de la operación y de ser exitosa el cambio se ve reflejado con la puesta del grupo en el panel.
### Medida de la Respuesta:
Si el curso se crea exitosamente debe aparecer inmediatamente en el panel y el
usuario ha de poder entrar al mismo a hacer cambios.

![imagen grupo ejemplo ](https://github.com/slopezv2/Unilearn/blob/master/Escenarios/grupo.png)
***

## Escenario 7: Portabilidad de la plataforma a diferentes dispositivos
### Descripción:
El sistema debe ser portable con el fin de poder acceder a él desde diferentes dispositivos, tanto móviles como de escritorio.
### Afecta:
Diseño, Modelo de conexión a la plataforma.
### Origen del estimulo:
Un usuario desea ingresar al sitio tanto desde cu computadora personal, como de su tablet o smartphone.
### Estímulo:
Navegador de dispositivo móvil hace conexión con el servidor.
### Entorno:
Condiciones normales del servidor y la terminal del usuario cuenta con internet.
### Artefacto:
Test de conectividad por medio de varias terminales inteligentes con acceso a internet.
### Respuesta:
Página web desplegada.
### Medida de respuesta:
En caso de que la página cargue bien en el dispositivo, debe permitir el uso de todas las funcionalidades al usuario. En caso contrario, debe mostrar una página de error por incompatibilidad.

![Imagen web responsive](https://github.com/slopezv2/Unilearn/blob/master/Prototipos/Web_Responsitive_modulos.png)

***

## Escenario 8: Internacionalización de la aplicación
### Descripción:
El sistema debe ser capaz de enviar los datos en diferentes idiomas de acuerdo a las configuraciones del usuario con el fin de poder transmitir la información de forma entendible para él y que la barrera del idioma no sea un limitante para su uso.
### Afecta:
Accesibilidad, internacionalización, diseño, Almacenamiento de datos.
### Origen del estimulo:
La plataforma se habilita en otros países.
### Estímulo:
Persona que probablemente habla otro idioma en otra parte del mundo accede al portal.
### Entorno:
Condiciones normales del servidor y la terminal del usuario cuenta con internet.
### Artefacto:
Test de internacionalización con diferentes lugares e idiomas.
### Respuesta:
Página web traducida
### Medida de respuesta:
La plataforma debe estar disponible en español e inglés mínimamente.

***

## Escenario 9: Seguridad de la aplicación y la plataforma
### Descripción:
El sistema debe ser capaz de garantizar la protección de la información personal que los usuarios depositan en él.
### Afecta:
Desempeño, rendimiento, acceso a base de datos.
### Origen del estimulo:
La plataforma recibe datos sensibles de un usuario como datos personales.
### Estímulo:
Registro de datos personales por parte de un usuaurio.
### Entorno:
Condiciones normales del servidor sin bloqueos  y la terminal del usuario cuenta con internet y no está comprometida en términos de seguridad.
### Artefacto:
Test de cifrado de datos.
### Respuesta:
Entrega de datos cifrados
### Medida de respuesta:
Seguridad en los datos privados cifrados.

***

## Escenario 10: Disponibilidad
### Descripción:
El sistema debe estar disponible un 95% del tiempo, dejando el 5% para mantenimientos y eventualidades.
### Afecta:
Desempeño, rendimiento, acceso a base de datos, infraestructura.
### Origen del estimulo:
Mantenimientos o fallos imprevistos.
### Estímulo:
Un fallo o mantenimiento que requiere deshabilitar el servidor al público.
### Entorno:
Cambio repentino de las condiciones óptimas del servidor a una afectación.
### Artefacto:
Test de disponibilidad y cálculo de tiempo offline.
### Respuesta:
Tiempo online y offline
### Medida de respuesta:
Se espera un tiempo online igual o mayor al 95% si pasa. En otro caso, no pasa