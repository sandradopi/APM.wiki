En esta sección se van a añadir el diseño de las pantallas realizadas desde el editor de UIs de Android Studio, su división teórica en componentes de la App, la relación entre ellos y, si es el caso, los fragmentos por los que está formado el componente (estos en los diagramas se representarán de color rojo).

---
## Descripción de la funcionalidad
En esta tarea se va a realizar la autenticación del usuario a través de Google y Facebook dependiendo del botón que clickee el usuario
## Componentes y Transiciones
**Login.java:** Es la actividad que va a permitir al usuario loguearse en el sistema a través de Google o Facebook. Esta actividad te redirige a un pop-up de Google para rellenar tus datos en caso de elegir esa opción, o a la página de Facebook, donde una vez logueado, este vuelve a la aplicación. Si es la primera vez que el usuario accede a nuestra aplicación, este será enviado a la actividad **Profile.java**. 

**1. OnCreate:** Comenzamos estableciendo el diseño xml para esta actividad, establecemos la toolbar, ya que en el caso del Login es diferente al resto de la app. Luego para poder iniciar sesión con _**Google**_ configuramos el Google Sign-In para solicitar los datos del usuario necesarios para nuestra aplicación, como es el caso de la dirección de correo (requestEmail). Posteriormente se crea un objeto GoogleSignInClient con  las opciones que especificamos anteriormente. Por último, establecemos el botón de logueo de google con sus propiedades. En cuanto a la parte de autenticación de _**Facebook**_, registramos la devolución de llamada en CallbackManager.Factory.create(), establecemos el botón de logueo con Facebook, luego para responder al resultado de inicio de sesión,  registramos la devolución de llamada con la clase LoginButton y si todo se realiza correctamente el LoginResult tendrá el nuevo token de acceso. Finalmente, en cuanto a _**Firebase**_, inicializamos la instancia FirebaseAuth.

**2. OnStart:** Verificaremos si un usuario ya inició sesión en su aplicación con Google. 
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/Login.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/Login1.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/LoginGoogle.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/LoginFacebook.png" width="300px"/>
</p>

---
## Descripción de la funcionalidad
Una vez que el usuario se autentique, se le enseñara una pantalla en la que podrá elegir si quiere crearse un perfil como usuario o como organizador dentro de la aplicación.

## Componentes y Transiciones
**Profile.java:** Se accederá a esta actividad cuando se haga el login de usuario por primera vez para crear un perfil tanto de organización como de usuario. Esta actividad contiene dos botones, uno para crear perfil de organizador y otro para crear el perfil de usuario. Si el usuario pulsa el botón de organización, se creará un Intent para pasar a la actividad OrganizationLog para crear posteriormente un perfil de organización. En el caso de que pulse el botón de usuario, se pasará a una serie de actividades para la creación del perfil de usuario. En primera instancia, el intent creado pasará a la actividad Location.class. 

**1. OnCreate:** En este método se asigna una variable para los dos botones de la pantalla y se les añaden listeners para cuando el usuario pulse en ellos. 

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/profile.png" width="500px"/>
</p>

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/profile.PNG" width="300px"/>
</p>

---
## Descripción de la funcionalidad
Si accede como usuario de la aplicación, se le preguntará por las localizaciones y géneros musicales de los eventos de los que queire ser notificado. Además, se le pedirá que añada información adicional para crearle un perfil completo asociado.

## Componentes y Transiciones
**Location.java:** Se accederá a esta actividad una vez se haya escogido la opción de crear un perfil de tipo usuario. En esta pantalla, el usario escogerá las localidades en las que está interesado. Está compuesta por un AutoComplete buscador, dándole la opción de guardar la localidad de su ubicación actual. En caso de que el usuario pulse la ubicación actual, será preguntado por los permisos para activar GPS y acceder a los datos. A medida que vaya escogiendo localidades, estas iran apareciendo en pantalla, dándole al usuario la opción de pulsarlas para eliminarlas. Finalmente, tendrá un botón para pasar a la siguiente actividad de la creación de perfil que es Genres pasando la información de las localidades para posteriormente guardar toda la información en la base de datos.

**1. OnCreate:** En este método se asignan las variables correspondientes a el AutoCompleteTextView, al que se le asigna un adaptador custom para que siempre aparezca la opción de la coger la ubicación actual del usuario independientemente del texto introducido por el usuario; a las localidades existentes, a los TextView de las localidades y a el boton para ir a la siguiente actividad que va a ser un ImageView. Además, se crean los listeners correspondientes para todos estos elementos.

**2. OnStop:** En este método se deberían guardar en memoria las localidades escogidas por el usuario por si el este decidiera volver a esta actividad a posteriori para realizar algún cambio. Además, deberá de desconectarse del GPS para no seguir haciendo lecturas.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/location.png" width="500px"/>
</p>

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/locations2.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/locations.png" width="300px"/>
</p>

---
## Descripción de la funcionalidad
En esta actividad el usuario deberá elegir los géneros musicales por los que está interesado para luego tenerlos en cuenta a la hora de realizar las recomendaciones.
## Componentes y Transiciones
**Genres.java:** Se accede a esta actividad al pulsar el botón "next" de Locations. Genres es una actividad que esta formada por una serie de CardViews represenantdo los diferentes géneros musicales a los que el usuario se puede subscribir. Estos géneros serán marcados con un borde amarillo cuando sean seleccionados y no tendrán este borde cuando estén sin seleccionar. Cuando se pulse el botón "next" pasará a la actividad UserLog. A esta actividad se le pasarán una lista tanto de los géneros como de las localidades subscritas que provienen de la actividad Locations. Para mantener el control sobre los géneros seleccionados se utilizará un ArrayList<String>() al que se le irán añadiendo o eliminando géneros asi el usuario vaya seleccionando o deseleccionando géneros.

**1.  OnCreate:** En este método se asignan todas las variables correspondientes a las cardViews de los diferentes géneros y a la ImageView que va a funcionar como un botón. Además, todos estos elementos se subscriben OnClickListener.

**2. OnStop:** En este método se guardan en memoria los géneros escogidos por el usuario por si este decidiera volver posteriormente y realizar algún cambio.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/genres.png" width="500px"/>
</p>

<p align="center">
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/genres.png" width="300px"/>
</p>

---
## Descripción de la funcionalidad
Actividad utilizada para rellenar la información necesaria del usuario para poder crear su cuenta.
## Componentes y Transiciones
**UserLog.java:** Actividad a la que se accede pulsando el botón "next" de Genres. Esta actividad esta compuesta de unos EditText para rellenar los datos finales del perfil de usuario. Estos campos son: Nombre, usuario, correo, biografía y fecha de nacimiento. El usuario necesitará rellenar todos los campos para poder avanzar a la siguiente actividad. Cuando todos los campos estén rellenados, el usuario podrá darle al botón "next". Cuando esto ocurra, se creará un servicio para conectarse a la base de datos e insertar un nuevo perfil asociado a este usuario con toda la información introducida tanto en esta actividad como los géneros musicales y localidades escogidas en las actividades anteriores. Una vez creado el usuario, se pasará a la actividad PerfilUsuario.

**1. OnCreate:** En este método se asignan todas las variables correspondientes a los EditText que debe de rellenar el usuario y el botón para añadir el usuario a la base de datos y pasar a la siguiente actividad.

**2. OnStop:** En este método la actividad termina la conexión con la base de datos.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/userlog.png" width="500px"/>
</p>

<p align="center">
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/userLog.png" width="300px"/>
</p>

---
## Descripción de la funcionalidad
Si accede como organización, se le preguntará por información adicional sobre ésta, que será enseñada a los usuarios cuando se les notifique de sus eventos creados.
## Componentes y transiciones
**OrganizationLog.java:** Actividad a la que se accede pulsando el botón "organización" de la actividad Profile. Esta actividad esta compuesta de unos EditText para rellenar los datos finales del perfil de organizadores. Estos campos son: Nombre del local, usuario, correo, biografía y localización de la organización. A este último, se le añadira una opción de revoger la localización usando la ubicación actual a través del GPS. Si deciden utilizar esta opción, la aplicación pedirá permiso al usuario para acceder a la información de GPS (Si no ha dado permiso ya anteriormente) y recogerá su ubicación actual. Todos los campos deberán ser rellenados para poder avanzar a la siguiente actividad. Cuando todos los campos estén rellenados, el usuario podrá darle al botón "next". Cuando esto ocurra, se creará un servicio para conectarse a la base de datos e insertar un nuevo perfil asociado a este organizador en la tabla de organizadores con toda la información introducida. Una vez creado el organizador, se pasará a la actividad OrgProfile.

**1. OnCreate**:En este método se asignan todas las variables correspondientes a los EditText que debe de rellenar el usuario y el botón para añadir el usuario a la base de datos y pasar a la siguiente actividad.

**2. OnStop:** En este método la actividad termina la conexión con la base de datos y se desconecta del GPS si este ha sido utilizado para coger la localización de la organización.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/organizationlog.png" width="500px"/>
</p>

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/orglogin.PNG" width="300px"/>
</p>


---
## Descripción de la funcionalidad
En esta tarea se podrá observar el perfil de un usuario organizador de eventos, donde será visible sus datos básicos, las listas de los eventos creados que aún no ha tenido lugar, de eventos ya finalizados y las valoraciones que los usuarios que han asistido a los eventos. También se podrán crear nuevos eventos y editar los datos del organizador.

## Componentes y transiciones
**OrgProfile.java:** Es la actividad que muestra el perfil de los organizadores. Si clickeamos en el icono de información aparecerá en pantalla el fragmento **DialogInfoOrg.java** en primer plano, quedando **OrgProfile.java** en segundo plano, para poder mirar su media de valoraciones, descripción y dirección. Si pulsamos sobre el icono de ajustes, nos enviará a la actividad **AjustesOrganizador.java** donde podremos ver y modificar sus ajustes. Si pulsamos sobre el botón flotante con el símbolo "+" nos enviará a la actividad **CrearEvento.java** dónde el organizador podrá crear nuevos eventos. Luego dependiendo del tab que pulse el usuario le mostrará en la zona de las listas de eventos un fragmento u otro, si toca "Próximos" aparecerá el fragmento **NextEventsFragmentOrg.java**, si toca "Pasados" aparecerá el fragmento **PastEventsFragmentOrg.java** y finalmente en el caso de tocar "Valoraciones", aparecerá el fragmento **ValorationEventsFragment.java**. Por último, si estamos en "Próximos" y clickeamos un evento, nos enviará a la actividad **PerfilEventoOrganizador.java**, en caso de estar en "Pasados" y clickear un evento, se nos enviará a la actividad **PerfilEventoFinalizado.java**.

**1. OnCreate():** Comenzamos indicando el diseño xml para esta actividad, añadimos la toolbar, establecemos cada página (Eventos Próximos, Eventos Pasados y Valoraciones) del viewPager (la lista inferior de la pantalla ) como un Fragmento y por último establecemos las propiedades de los botones y sus respectivos comportamientos.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/Perfil.png" width="500px"/>
</p>
<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag1.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag2.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag3.png" width="300px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/InfoOrgFrag.png" width="300px"/>

</p>

---
## Descripción de la funcionalidad
Desde el perfil de un organizador se podrá crear un nuevo evento. Para ello debe cubrir información sobre el mismo (lugar, precio, fecha, nombre...).
## Componentes y transiciones
**CrearEvento.java**: Es la actividad que muestra el formulario a cubrir para poder crear un evento.
La mayoría de campos se cubren con texto. En el caso de la fecha, al clickar, se abre un diálogo del tipo
datePickerDialog, dejando en segundo plano a la actividad. En el caso de la hora es similar, se abre un diálogo
del tipo timePickerDialog, que deja en segundo plano a la actividad.

**1. OnCreate():** Se indica el diseño xml para esta actividad, se añade la toolbar y se añaden los comportamientos
de fecha y hora (onCLickListeners).

**2. OnStop():** Se guarda en memoria la información cubierta en los campos.

**3. OnRestart():** Se carga de la memoria la información almacenada de los campos.
Al finalizar la creación del evento, se iniciará un servicio con Firebase, la base de datos, para registrar el nuevo evento creado.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/CrearEvento.png" width="500px"/>
</p>

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento1.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento2.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/crearEvento3.jpg" width="300px"/>

</p>

---

## Descripción de la funcionalidad
Los usuarios pueden hacer búsquedas por el nombre del evento y por la ubicación en la que este se produce. Además, dispondrán de un menú lateral a través del cual se podrá transitar entre las diferentes opciones y pantallas disponibles (perfil del usuario, pantalla de eventos recomendados, etc.). Las cuentas de organizadores de eventos dispondrán del mismo menú, pero restringido, es decir, sin algunas de sus secciones (e.g. Recomendados).

## Componentes y transiciones
**MenuDrawerActivity**: Esta es la actividad base que extienden todas las actividades que van a tener el menú lateral. Principalmente, en ella se establecen la vista de navegación (NavigationView) y el *drawer* necesario para el correcto funcionamiento del menú durante la interacción (DrawerLayout). Desde este menú se puede ir acceder a 5 actividades distintas, en el caso de los usuarios (4 en el caso de los organizadores). Estas actividades son **AjustesUsuario** (o **AjustesOrganizador**), **SearchActivity**, **EventosRecomendados**, **Notificaciones** (por implementar), y **PerfilUsuario** (u **OrgProfile**).

**SearchActivity**: Esta actividad es la que permitirá realizar las búsquedas de los eventos utilizando diferentes criterios, pero principalmente la localización y el nombre. En ella se muestra una caja de texto para introducir las palabras de búsqueda, una lista con los resultados y un mapa. Este mapa es un fragmento (SupportMapFragment), tal y como se indica en la imagen, y su principal función es representar la localización de los eventos resultado de la búsqueda. Cuando se selecciona un evento de la lista, da comienzo la actividad PerfilEvento, que presenta la correspondiente a ese evento.

1. **onCreate**: en este método de la actividad SearchActivity se llama al método onCreate de la superclase (**MenuDrawerActivity**), donde se carga todo lo relativo al menú, y posteriormente se carga el layout con el contenido específico de esta actvididad: la caja de texto para realizar las búsquedas, la lista para mostrar los resultados y el mapa para indicar las localizaciones de los eventos de forma gráfica. También se puede utilizar el mapa para explorar los eventos resultado de la búsqueda o resultado de la aplicación de ciertos filtros.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/MenuDrawerActivity.png" width="500px"/>
</p>


## UIs
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/menu_organizador.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/menu_usuario.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/busqueda_fragmento.png" width="300px"/>
</p>

---
## Descripción de la funcionalidad
En esta actividad el usuario podrá editar sus datos personales.
## Componentes y transiciones
**AjustesUsuario.java** y **AjustesOrganizador.java:** Los usuarios (y organizadores) podrán acceder a los ajustes de su perfil para modificarlos si fuese necesario. La diferencia entre ambas es únicamente la información que se le pide al usuario. 

**1. OnCreate():** Los pasos que se siguen en este método son: indicar el diseño xml para esta actividad, y establecer las propiedades de los botones y sus respectivos comportamientos.

**2. OnStop():** En este método es necesario guardar en memoria los datos mostrados en pantalla si estos han sido modificados, para poder así recuperarlos si la aplicación vuelve al estado "Started".

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/AjustesUsuario.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/AjustesOrg.jpeg" width="300px"/>
</p>

---
## Descripción de la funcionalidad
En esta actividad el usuario podrá observar sus datos básicos, así como la lista de eventos a los que va a ir y los eventos a los que ya fue, donde se pueden diferenciar los eventos que ya ha valorado o los que están pendientes de valorar.
## Componentes y transiciones
**PerfilUsuario.java:** Es la actividad que muestra el perfil de los usuarios. Al hacer click sobre el icono de ajustes, nos enviará a la actividad **AjustesUsuario.java** donde podremos ver y modificar la información relacionada con el usuario. Luego dependiendo del tab que se pulse, se mostrará en la zona de las listas de eventos un fragmento u otro, si toca "Próximos" aparecerá el fragmento **NextEventsFragment.java**, si toca "Pasados" aparecerá el fragmento **PastEventsFragment.java**. Por último, si estamos en "Próximos" y hacemos click en un evento, nos enviará a la actividad **PerfilEvento.java** la cual mostrará la información de un evento que aún no ha tomado lugar, en caso de estar en la pestaña "Pasados" y pulsamos sobre un evento, se nos enviará a la actividad **PerfilEventoFinalizado.java**, que muestra información relacionada con un evento pasado.

**1. OnCreate():** Comenzamos indicando el diseño xml para esta actividad, añadimos la toolbar, establecemos cada página (Eventos Próximos, Eventos Pasados) del viewPager (la lista inferior de la pantalla ) como un Fragmento y por último establecemos las propiedades de los botones y sus respectivos comportamientos.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/UsuarioProfileDiagram.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_ProximosConFragmento.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_PasadosConFragmento.png" width="300px"/>
</p>


---
## Descripción de la funcionalidad
Los usuarios también podrán acceder a un listado de eventos recomendados para ellos

## Componentes y transiciones
**EventosRecomendados.java**: Es la actividad que muestra los eventos recomendados para cada usuario.

**1. OnCreate():** Se indica el diseño xml para esa actividad, se añade la toolbar y se añade la ListView, con su adaptador correspondiente. Se deberá solicitar un servicio a FireBase, la base de datos, para obtener la información de todos los eventos mostrados al usuario.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/Recomendados.png" width="500px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/recomendados.PNG" width="300px"/>
</p>



## Descripción de la funcionalidad
Haciendo "click" sobre un evento se accede a la vista de información del evento. Esta vista en el caso de un evento al que estamos apuntados mostrará una descripción del evento, así como su ubicación en un mapa y una cuenta atrás. Desde el punto de vista de un organizador de un evento se muestra el precio de adquisición de una entrada y el aforo limitado a este que pueden editar en cualquier comento. En el caso de eventos ya finalizados, permitirá al usuario acceder a la lista de valoraciones y aportar su propia valoración incluyendo tanto un comentario como añadir elementos multimedia:

## Componentes y transiciones

**PerfilEvento.java:** En esta actividad se muestra el perfil de los eventos con la información de interés para los usuarios normales de la aplicación: nombre y descripción del evento, localización en un mapa y cuenta atrás para el inicio del evento (en caso de estar apuntados a dicho evento). Toda esta información será encapsulada en un fragment - fragment Info. A través del botón superior, los usuarios podrán apuntarse a los eventos, activando el cronómetro y cambiando el estado y apariencia del botón a "apuntado". El mapa utilizado en esta vista para ubicar el evento está presente a través de un fragment- Fragment M (MapSupportFragment). Se ha decidido utilizar 2 fragmentos para esta vista dada su reutilización en las UIs horizontales.

**PerfilEventoOrganizador.java:** Es la actividad que muestra el perfil de los eventos, pero en este caso con la información necesaria para los usuarios organizadores: aforo y precio de las entradas, nombre y descripción y ubicación en el mapa. El botón para editar un evento, representado a través del icono del lápiz, permite al organizador modificar el precio y el aforo del evento. Del mismo modo que la actividad anterior, ésta dispone de un fragmento para mostrar la ubicación del evento en un mapa (MapSupportFragment).

**PerfilEventoFinalizado.java:** En esta actividad se muestra el perfil de los eventos que ya han tenido lugar, mostrando el nombre y descripción de los mismos, así como una lista de valoraciones aportadas por los usuarios que asistieron. El botón para apuntarse al evento permanecerá inhabilitado, mostrando el mensaje de "finalizado". Esta vista también cuenta con un botón para que los usuarios puedan aportar sus valoraciones. La parte inferior de la vista consiste en la lista de valoraciones, la cual se trata de un fragmento, el **ValorationEventsFragment.java**, que se cargará en el layout previsto para ello a través de la clase **ScoreAdapter.java**.


**1. OnCreate():** Todas las actividades anteriores inician este método del mismo modo, esto es, se indica el diseño xml de cada una de ellas y se carga la toolbar. Las actividades de **PerfilEvento.java** y **PerfilEventoOrganizador.java** obtienen la referencia al fragmento del mapa, que utilizarán para ubicar la localización de los eventos en el mismo (sobreescribiendo el método onMapReady). Por su parte, la actividad de **PerfilEventoFinalizado.java** obtiene la referencia del ViewPager en el que se carga el fragmento **ValorationEventsFragment.java** antes comentado. Finalmente, todas las actividades añaden un método onClick para los distintos botones que contienen, con el comportamiento de dichos botones.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Transiciones/EventProfileTransitions.png" width="600px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento-organizador.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento-finalizado.png" width="300px"/>
</p>