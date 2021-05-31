## Índice 
1. [Introducción](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#introducci%C3%B3n)
2. [Implementación](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#implementaci%C3%B3n)
3. [Funcionamiento](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#funcionamiento)
4. [Imágenes](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#imágenes)
5. [Mejoras](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#mejoras)
6. [Licencias](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-4#licencias)
## Introducción
* [Enunciado](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/L11:-Practica-4_1#pr%C3%A1ctica-4-especificaciones)
* Las especificaciones piden construir una aplicación Web de Chat, en la que se puedan mantener conversaciones entre varios usuarios mediante navegadores web. Para el intercambio de datos entre cliente y servidor se utilizará la biblioteca **socket.io** y para el desarrollo de la aplicación **Node**.
## Implementación
* **Servidor**: Se implementa utilizando **node.js** y esta contenido en el fichero **server.js** en la carpeta P3. El servidor se encarga de recibir los mensajes y reenviarlos a cada cliente. Tambien cuenta con comandos especiales que se podrán ver enviando un mensaje **/help**.
* **Cliente**: Se implementa utilizando JS, HTML y CSS y esta contenido en la carpeta P3. El cliente se encarga de registrar el nombre del participante y de enviar los mensajes que el usuario escribe en el display.
## Funcionamiento
Para comenzar habrá que lanzar el comando `node server.js` en un terminal. Esto pondrá en marcha el servidor en el puerto 8080. Ahora se tendrán que abrir varios  navegadores, y dirigirse a la url `http://localhost:8080/`, de está manera tendremos acceso al chat.
Primeramente nos va a pedir un nombre de usuario (si este ya existe nos pedirá otro) que tendremos que introducir, el servidor nos dará la bienvenida, este proceso habrá que hacerlo dos veces mínimo, para tener dos clientes que puedan comunicarse.
Con los dos clientes activos solo queda comprobar que el intercambio de mensajes es el correcto, enviando varios mensajes desde cada usuario. También se pueden probar las funciones especiales, se muestran enviando un mensaje **/help** desde cualquier cliente. Los mensajes se irán viendo tambien desde el terminal desde el que se lanzo el servidor.
## Imágenes
Aquí se pueden ver dos imágenes del chat terminado. Debido a los tipo de navegadores y a la diferente resolución de las pantallas, la web no se mostrará siempre de la misma manera, por eso se incluyen las muestras de como se diseño en un primer momento.
![chat](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P3/wiki/chat.JPG)
![comandos](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P3/wiki/comandos.JPG)
## Mejoras
La única mejora incluida es la de mostrar los usuarios conectados mediante el comando **/usr-online**.
## Licencias
![licencia](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia2.png)