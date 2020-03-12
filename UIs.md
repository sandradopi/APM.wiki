En esta sección se van a añadir el diseño de las pantallas realizadas desde el editor de UIs de Android Studio, su división teórica en componentes de la App, la relación entre ellos y, si es el caso, los fragmentos por los que está formado el componente (estos en los diagramas se representarán de color rojo).

---

* **Login.java:** Es la actividad que va a permitir al usuario loguearse en el sistema a través de Google o Facebook. Esta actividad te redirige a un pop-up de Google para rellenar tus datos en caso de elegir esa opción, o a la página de Facebook, donde una vez logueado, este vuelve a la aplicación. Si es la primera vez que el usuario accede a nuestra aplicación, este será enviado a la actividad **Profile.java**. 

1. **OnCreate:** Comenzamos estableciendo el diseño xml para esta actividad, establecemos la toolbar, ya que en el caso del Login es diferente al resto de la app. Luego para poder iniciar sesión con _**Google**_ configuramos el Google Sign-In para solicitar los datos del usuario necesarios para nuestra aplicación, como es el caso de la dirección de correo (requestEmail). Posteriormente se crea un objeto GoogleSignInClient con  las opciones que especificamos anteriormente. Por último, establecemos el botón de logueo de google con sus propiedades. En cuanto a la parte de autenticación de _**Facebook**_, registramos la devolución de llamada en CallbackManager.Factory.create(), establecemos el botón de logueo con Facebook, luego para responder al resultado de inicio de sesión,  registramos la devolución de llamada con la clase LoginButton y si todo se realiza correctamente el LoginResult tendrá el nuevo token de acceso. Finalmente, en cuanto a _**Firebase**_, inicializamos la instancia FirebaseAuth.

2. **OnStart:** Verificaremos si un usuario ya inició sesión en su aplicación con Google. 
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/Login.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/Login1.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/LoginGoogle.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/LoginFacebook.png" width="300px"/>
</p>

---

* Una vez que el usuario se autentique, se le enseñara una pantalla en la que podrá elegir si quiere crearse un perfil como usuario o como organizador dentro de la aplicación.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/profile.PNG" width="300px"/>
</p>

---

* Si accede como usuario de la aplicación, se le preguntará por las localizaciones y géneros musicales de los eventos de los que queire ser notificado. Además, se le pedirá que añada información adicional para crearle un perfil completo asociado.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/locations2.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/locations.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/genres.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/userLog.png" width="300px"/>
</p>

---

* Si accede como organización, se le preguntará por información adicional sobre ésta, que será enseñada a los usuarios cuando se les notifique de sus eventos creados.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/orglogin.PNG" width="300px"/>
</p>


---

* **OrgProfile.java:** Es la actividad que muestra el perfil de los organizadores. Si clickeamos en el icono de información aparecerá en pantalla el fragmento **DialogInfoOrg.java** en primer plano, quedando **OrgProfile.java** en segundo plano, para poder mirar su media de valoraciones, descripción y dirección. Si pulsamos sobre el icono de ajustes, nos enviará a la actividad **AjustesOrganizador.java** donde podremos ver y modificar sus ajustes. Si pulsamos sobre el botón flotante con el símbolo "+" nos enviará a la actividad **CrearEvento.java** dónde el organizador podrá crear nuevos eventos. Luego dependiendo del tab que pulse el usuario le mostrará en la zona de las listas de eventos un fragmento u otro, si toca "Próximos" aparecerá el fragmento **NextEventsFragmentOrg.java**, si toca "Pasados" aparecerá el fragmento **PastEventsFragmentOrg.java** y finalmente en el caso de tocar "Valoraciones", aparecerá el fragmento **ValorationEventsFragment.java**. Por último, si estamos en "Próximos" y clickeamos un evento, nos enviará a la actividad **PerfilEventoOrganizador.java**, en caso de estar en "Pasados" y clickear un evento, se nos enviará a la actividad **PerfilEventoFinalizado.java**.
1. **OnCreate():** Comenzamos indicando el diseño xml para esta actividad, añadimos la toolbar, establecemos cada página (Eventos Próximos, Eventos Pasados y Valoraciones) del viewPager (la lista inferior de la pantalla ) como un Fragmento y por último establecemos las propiedades de los botones y sus respectivos comportamientos.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/Perfil.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilOrg.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/InfoOrg.jpg" width="300px"/>

</p>

---

* Desde el perfil de un organizador se podrá crear un nuevo evento. Para ello debe cubrir información sobre el mismo (lugar, precio, fecha, nombre...).

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento1.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento2.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento3.jpg" width="300px"/>

</p>

**CrearEvento.java**: Es la actividad que muestra el formulario a cubrir para poder crear un evento.
La mayoriía de campos se cubren con texto. En el caso de la fecha, al clickar, se abre un diálogo del tipo
datePickerDialog, dejando en segundo plano a la actividad. En el caso de la hora es similar, se abre un diálogo
del tipo timePickerDialog, que deja en segundo plano a la actividad.
1. OnCreate(): Se indica el diseño xml para esta actividad, se añade la toolbar y se añaden los comportamientos
de fecha y hora (onCLickListeners).
2. OnStop(): Se guarda en memoria la información cubierta en los campos.
3. OnRestart(): Se carga de la memoria la información almacenada de los campos.
Al finalizar la creación del evento, se iniciará un servicio con Firebase, la base de datos, para registrar el nuevo evento creado.

---

* Los usuarios pueden hacer búsquedas por el nombre del evento y por la ubicación en la que este se produce. Además, dispondrán de un menú lateral a través del cual se podrá transitar entre las diferentes opciones y pantallas disponibles (perfil del usuario, pantalla de eventos recomendados, etc.). Las cuentas de organizadores de eventos dispondrán del mismo menú, pero restringido, es decir, sin algunas de sus secciones (e.g. Recomendados).

**MenuDrawerActivity**: Esta es la actividad base que extienden todas las actividades que van a tener el menú lateral. Principalmente, en ella se establecen la vista de navegación (NavigationView) y el *drawer* necesario para el correcto funcionamiento del menú durante la interacción (DrawerLayout). Desde este menú se puede ir acceder a 5 actividades distintas, en el caso de los usuarios (4 en el caso de los organizadores). Estas actividades son **AjustesUsuario** (o **AjustesOrganizador**), **SearchActivity**, **EventosRecomendados**, **Notificaciones** (por implementar), y **PerfilUsuario** (u **OrgProfile**).

**SearchActivity**: 

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/menu_organizador.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/menu_usuario.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/busqueda_fragmento.png" width="300px"/>
</p>

---

**AjustesUsuario.java** y **AjustesOrganizador.java:** Los usuarios (y organizadores) podrán acceder a los ajustes de su perfil para modificarlos si fuese necesario. La diferencia entre ambas es únicamente la información que se le pide al usuario. 

1. onCreate(): Los pasos que se siguen en este método son: indicar el diseño xml para esta actividad, y establecer las propiedades de los botones y sus respectivos comportamientos.

2. onStop(): En este método es necesario guardar en memoria los datos mostrados en pantalla si estos han sido modificados, para poder así recuperarlos si la aplicación vuelve al estado "Started".

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/AjustesUsuario.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/AjustesOrg.jpeg" width="300px"/>
</p>

---

* En el perfil de usuario se mostrarán dos pestañas: eventos próximos y pasados (indicando para estos últimos si ya han sido valorados o no).

**PerfilUsuario.java:** Es la actividad que muestra el perfil de los usuarios. Al hacer click sobre el icono de ajustes, nos enviará a la actividad **AjustesUsuario.java** donde podremos ver y modificar la información relacionada con el usuario. Luego dependiendo del tab que se pulse, se mostrará en la zona de las listas de eventos un fragmento u otro, si toca "Próximos" aparecerá el fragmento **NextEventsFragment.java**, si toca "Pasados" aparecerá el fragmento **PastEventsFragment.java**. Por último, si estamos en "Próximos" y hacemos click en un evento, nos enviará a la actividad **PerfilEvento.java** la cual mostrará la información de un evento que aún no ha tomado lugar, en caso de estar en la pestaña "Pasados" y pulsamos sobre un evento, se nos enviará a la actividad **PerfilEventoFinalizado.java**, que muestra información relacionada con un evento pasado.
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/UsuarioProfileDiagram.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_Proximo.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_Pasados.jpg" width="300px"/>
</p>


---

* Los usuarios también podrán acceder a un listado de eventos recomendados para ellos

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/recomendados.PNG" width="300px"/>
</p>

**EventosRecomendados.java**: Es la actividad que muestra los eventos recomendados para cada usuario.

1. OnCreate(): Se indica el diseño xml para esa actividad, se añade la toolbar y se añade la ListView, con su adaptador correspsondiente. Se deberá solicitar un servicio a FireBase, la base de datos, para obtener la información de todos los eventos mostrados al usuario.

* Haciendo "click" sobre un evento se accede a la vista de información del evento. Esta vista en el caso de un evento al que estamos apuntados mostrará una descripción del evento, así como su ubicación en un mapa y una cuenta atrás. Desde el punto de vista de un organizador de un evento se muestra el precio de adquisición de una entrada y el aforo limitado a este que pueden editar en cualquier comento. En el caso de eventos ya finalizados, permitirá al usuario acceder a la lista de valoraciones y aportar su propia valoración incluyendo tanto un comentario como añadir elementos multimedia:

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento-organizador.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento-finalizado.png" width="300px"/>
</p>