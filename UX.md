El diseño de la aplicación se centra en nuestro público objetivo, gente joven. Por ello se han escogido colores vivos y alegres, iconos familiares y creaciones de usuario con cuentas en Google o Facebook.
Además, el login con Google y Facebook nos permite reutilizar sus datos para facilitar el uso de nuestros formularios de creación de usuario.

Con el fin de darle un toque personal y único, se ha diseño un logo específico para la aplicación. Su diseño está inspirado en el contexto de la aplicación, intentado simular ondas acústicas y con colores acordes al tema principal de la app.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/Logotipos/find_my_rhytm_logo.png" width="200px"/>
</p>

La mayoría de usuarios móviles actuales utilizan sus aplicaciones con una mano. Basándonos en esto se han tomado ciertas decisiones:

* Los diálogos se muestran en el centro de la pantalla. 

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/dialog.jpeg" width="300px"/>
</p>

* Los botones o zonas de pantalla con más interacción con el usuario se encuentran en la zona inferior de la misma.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/WhatsApp Image 2020-06-03 at 18.52.36.jpeg" width="300px"/>
</p>

* Las pantallas principales se diseñan pensando en su usabilidad, permitiendo al usuario deslizar, sin necesidad de seleccionar botones.

Al contrario, para el caso de las pantallas en landscape, se diseñan pensando en su uso con dos manos: se divide el espacio en dos zonas, una para interactuar con la mano izquierda y otra para hacerlo con la derecha.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/landscape.jpeg" width="500px"/>
</p>

Por otro lado se ha tenido en cuenta el tamaño de las pantallas. Para que la aplicación fuera cómoda para los usuarios con pantallas pequeñas se han utilizado técnicas como el Micro reflow. Esta técnica permite que mostremos los elementos de listas en un tamaño reducido. 

Los textos utilizados son simples y concisos, de forma que sea más sencillo su uso para el usuario. En muchas ocasiones se han acompañado de iconos. Estos iconos se han seleccionado para que el usuario los considere intuitivos y habituales. Todos ellos se tratan de imágenes vectoriales, para evitar su mala percepción en los diferentes tamaños de pantalla.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/menu.jpeg" width="300px"/>
</p>

Con respecto a la navegabilidad, en general se sigue una estructura jerárquica permitiendo al usuario en todo momento volver a la pantalla anterior. Se puede realizar mediante la flecha en la parte superior izquierda o, en caso de contenerlo, el botón por defecto del dispositivo. Esta estructura tiene algunas excepciones como: no se permite volver a la pantalla de login sin cerrar sesión o volver a la edición de un evento una vez guardado.

Como es habitual en usuario jóvenes, el uso de la aplicación se puede ver interrumpido. Para ello se ha tenido el ciclo de vida de cada actividad. Un ejemplo serían los formularios, que en caso de minimizar la aplicación y volver al formulario más tarde, los datos ya introducidos se mantienen.



## Material Design

Se ha creado un tema en [styles](https://github.com/sandradopi/APM/blob/master/APP/app/src/main/res/values/styles.xml) para personalizar el estilo de la aplicación. Para mantener una coherencia entre todas las actividades se ha creado este tema en base a una [paleta](https://www.materialpalette.com/colors) de colores. A esta paleta se le han añadido colores básicos como negro, blanco o gris.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/paleta.PNG" height="600px"/>
</p>

Aprovechando algunas ventajas que tienen los dispositivos móviles, como el sensor de luz, se han utilizado temas oscuros, que mejoran la experiencia del usuario. 

En varias ocasiones se utilizan listas, que son una forma sencilla y clara de mostrar una gran cantidad de contenido al usuario sin saturarlo.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/Recomendados.jpeg" width="300px"/>
</p>

Con respecto a los botones, editamos su estilo dependiendo del estado. Un ejemplo sería un usuario que está apuntado a un evento. Estos cambios de estilo nos permiten indicar información sin necesidad de que el usuario lea el contenido.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/apuntarse.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UX/apuntado.jpeg" width="300px"/>
</p>
