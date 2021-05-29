## Índice 
1. [Introducción](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#introducci%C3%B3n)
2. [Implementación](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#implementac%C3%B3n)
3. [Funcionamiento](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#funcionamiento)
4. [Imágenes](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#imágenes)
5. [Mejoras](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#mejoras)
6. [Licencias](https://github.com/anunezd/2020-2021-LTAW-Practicas/wiki/Documentaci%C3%B3n-Pr%C3%A1ctica-1#licencias)
## Introducción
* [Enunciado](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/L5:-Practica-2_1#introducci%C3%B3n)
* Las especificaciones indican añadir nuevos mecanismo que permitan interacciones entre cliente y servidor a la tienda creada en la P1.
* Se añade registro de usuario, carrito de compra, búsqueda con autocompletado y procesado de compra.
## Implementación
* **Base de datos**: Implementada en el fichero **tienda.json**. Tiene los datos de los usuarios, productos y pedidos.
* **Servidor**: Se implementa utilizando **node.js** y esta contenido en el fichero tienda.js en la carpeta P2. Cuenta con 5 productos
* **Cliente**: Se implementa utilizando html y css. Los archivos html están en la propia carpeta P2, el principal es **portada.html**. Los archivos css y las imágenes están contenidos en sus respectivas carpetas. 
* **Login**: Disponible en la página principal. El usuario **root ** y **anundezd** están previamente registrados. La contraseña del usuario **root ** es **0000**.
* **Carrito**: Disponible en todas las páginas(una vez se haya registrado el usuario). Esta pensando para añadir un único producto para simplificar el proceso.
* **Formulario compra**: Es lo que se mostrará al pulsar en el carrito, mostrará los productos a comprar, y pedirá la dirección de envio y la tarjeta de pago. Un vez se haya validado el pedido es aceptado. Esta página tiene un diseño cutre pero cumple las especificaciones.
* **Búsqueda con autocompletado**: Disponible en la página principal. Al introducir 3 letras buscará las coincidencias con los productos guardados en la base de datos.
## Funcionamiento
Para comenzar habrá que lanzar el comando `node tienda.js` en un terminal. Esto pondrá en marcha el servidor que hemos creado, en el puerto 900. Ahora se tendrá que abrir un navegador, y dirigirse a la url `http://localhost:9000/`, de está manera tendremos acceso a la tienda.
Lo primero que se recomienda hacer al cargar la web es borrar la cookies del navegador, ahora se podrá entrar con el usuario **root **y con la contraseña **0000**. Una vez logueado se podrá entrar la página de cualquier producto y añadirle al carrito de compra. Ahora se podrá pinchar en el carrito de compra y se nos redirigirá a otra página para completar el formulario final y terminar nuestro pedido.
## Imágenes
Aquí se pueden ver dos imágenes de la tienda terminada. Debido a los tipo de navegadores y a la diferente resolución de las pantallas, la web no se mostrará siempre de la misma manera, por eso se incluyen las muestras de como se diseño en un primer momento.
![portada](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P2/wiki/portada.JPG)
![formulario](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P1/wiki/formulariocompra.JPG)
## Mejoras
La única mejora incluida es la de autenticación con usuario y contraseña.
## Licencias
![licencia](https://github.com/anunezd/2020-2021-LTAW-Practicas/blob/main/P0/wiki/licencia2.png)