# Vista general de arquitectura - Unilearn

***

## Diagrama de contexto
![Diagrama de contexto](https://github.com/slopezv2/Unilearn/blob/master/DiagramaContexto.png)

### Explicación:
* **Usuario Móvil:** Representan los usuarios que ingresan a la plataforma por medio de un dispositivo móviles. Se encarga de proporcionar información para el acceso a su cuenta y emplea la plataforma, ya sea como estudiante interesado en un curso, o como profesor que dicta el curso.

* **Usuario de computadora de escritorio o laptop:** Solamente difiere del móvil en la terminal que emplea. Claro está que por ser un computador el medio que emplea, su explorador web es más potente y visualiza mejor la plataforma.

* **Explorador Web:** Se encarga del procesamiento que se hace en el dispositivo del usuario, visualizar datos y disparador de eventos al servidor. Dependiendo del equipo, tiene más o menos capacidades y herramientas disponibles.

* **Base de Datos:** La base de datos almacenará toda la información sobre los cursos, datos de registro de usuarios, cambios hechos en ciertas partes de la administración de los cursos (historial), etc. También se ejecutarán modificaciones, inserciones y eliminaciones de la información contenida.

* **Redes sociales:** Con el acceso a redes sociales como Facebook, se espera agilizar el proceso de registro de los usuarios. En un futuro se podría buscar maneras interesantes de aprovechar mejor el acceso de la aplicación a los datos suministrados por Facebook de la persona.

* **Plataforma Virtual:** Representa al servidor que aloja la plataforma. Recibe las peticiones que llegan de los exploradores para realizar consultas o cambios sobre la base de datos, conectar con redes sociales o procesar información del usuario. 

***

## Tipo de aplicación
**RIA: Rich Internet Application**
Unilearn es una aplicación de internet enriquecida lo que permite acceder tanto a recursos de la máquina, como procesar información desde el servidor. A continuación se explicarán algunas razones para la elección de este tipo de aplicación.

* Cuando se trata de plataformas educativas de apoyo, es muy importante que el usuario se vea interesado en usar frecuentemente la aplicación. Una forma de lograr esto es por medio de "Gamification" con lo que se logra motivar al usuario a aprender para obtener más puntos. La gamification implica ejecución de animaciones y actividades variadas dentro de la presentación que, de no ser porque vaya a correr en el cliente, sería muy costoso para el servidor hacer esa parte.

* La plataforma requiere para explotar su máximo potencial acceder a servicios de los dispositivos como renderizado, geolocación, almacenamiento, etc. Con la finalidad de brindarle una experiencia más real de aprendizaje a la persona.

* Separar la presentación en el sentido de que corra desde el explorador web y no que esté instalada dentro del cliente, facilita labores de mantenimiento y se preserva una estética parecida independiente del dispositivo.

* La facilidad para implementar cambios de lógica de negocio o cálculos dentro del servidor no afectaría o muy poco la presentación o lo visible por el usuario.

* Una aplicación de internet enriquecida no cierra las puertas al desarrollo específico de la presentación para una plataforma en específico

## Patrón general
Los componentes del proyecto se encuentran separados por recursos, cada recurso se divide en modelo, vista y controlador. Por lo que es posible afirmar que se implementa HMVC. Lo que se busca con este patrón dentro del proyecto es:

* Mayor modularización para reducir las dependencias entre las partes.

* Organización jerarquica para cada elemento o recurso de la aplicación.

* Reusabilidad entre los módulos de la aplicación

Aunque HMVC es el patrón predominante en la estructura interna, la plataforma está concebida para seguir la arquitectura orientada a servicios (SOA) dado que la conexión entre la presentación y el servidor es por medio de servicios consumibles lo que facilita la implementación de nuevas presentaciones y proporciona seguridad al no exponer directamente la lógica de negocio.