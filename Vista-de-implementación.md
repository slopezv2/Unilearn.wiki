**Diagrama de despligue**

![](https://www.assembla.com/spaces/eafit-pi1-2015-1-unilearn/documents/dfAa_GcImr5ykSacwqjQYw/download/dfAa_GcImr5ykSacwqjQYw)


En este diagrama se presenta como se implementan los elementos hardware y software para que la aplicación funcione correctamente. Cada nodo(elemento hardware/software) tienen funciones/característica  especifica en los procesos que se dan a la ahora de poner en acción la aplicación. A continuación de brindará una breve descripción de dichas funciones:

**- Nodo phone:** Terminal que permite la interacción humano - programa. Estos terminales ejecutarán la aplicación, brindando facilidad de acceso a los usuarios. Estos terminales corren Android, iOS o Windows Phone, hay libertad de sistema operativo, lo esencial para que la aplicación pueda ejecutarse sin problemas es que tenga acceso a un navegador de internet. Se comunica con el servidor mediante mensajes _http_ encapsulado en los protoolos _TCP/IP_ de internet.

**- Nodo Web:** Computador con acceso a internet. Ejecutará la aplicación, dando acceso al usuario para que pueda interactuar con ella. Se comunica con el servidor mediante mensajes _http_ encapsulado en los protoolos _TCP/IP_ de internet.

**- Nodo Servidor:** En el servidor se encuentran los módulos MVC. Aquí se realizan todas las operaciones lógicas de la aplicación. Se comunica con los nodos de usuario final (phone y web) para obtener las acciones y datos que brinda el usuario, las procesa y envía los resultados de dicho procesamiento de nuevo al usuario. Para realizar el procesamiento de la información, debe obtener ciertos datos (como respuestas) del nodo Database server. La comunicación con la base de datos se da mediante querys SQL para solicitar datos, y las respuestas se llegan usando TCP/IP. 

**- Nodo Database server:** Aquí se encuentra almacenada información relevante y esencial para el correcto funcionamiento de la aplicación. Como se vio en la descripción del nodo anterior, recibe peticiones en querys SQL y envia la información solicitada usando TCP/IP. 