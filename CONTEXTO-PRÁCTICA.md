**Nombre del Equipo:** FindMyRhythm

**Miembros, roles y funcionalidades:**
1. Sandra Dopico Cantarero -> CEO
2. Juan Manuel Rey Escobar -> Responsable UX
3. José Morano Sánchez -> Responsable de Social Media y APIs
4. Daniel Pena Docampo -> CTO
5. Estela Surís Graña -> Responsable de sensórica y geolocalización
6. Josefina Noya Vecino -> Responsable de BD

**Descripción breve del proyecto y funcionalidades básicas:**

La aplicación ofrecerá a los usuarios que se han dado de alta en la plataforma una serie de eventos musicales, que han sido creados por otros usuarios o recuperados a partir de Facebook, acordes a los gustos musicales y preferencias geográficas de estos. Los usuarios podrán apuntarse, visualizar donde tendrán lugar y asistir finalmente a estos eventos. Una vez finalizado, se podrá valorar con una puntuación e incluso añadiendo elementos multimedia sobre este. 

Además nos ofrece una visión más general de los eventos a través de un mapa, donde podremos buscar los eventos de cualquier temática musical que van a tener lugar en una zona en concreto. A mayores, cada evento dispondrá de un muro donde los usuarios apuntados podrán dejar una serie de comentarios sobre este y además este usuario recibirá una serie de notificaciones sobre los eventos en los que va a participar (p.e: el día anterior al evento se le avisará al usuario que mañana deberá asistir a este).

**Target:**
* **Género:** Esta aplicación va dirigida a cualquier género, ya que cualquier persona del género que sea va a querer asistir a eventos musicales.
* **Rango de edad:** Está pensada para personas entre un rango de edad de 16 a 35 años. Está dirigida a gente joven, que suele ser el perfil de usuario en la mayoría de los casos que suele asistir a festivales de música, conciertos y fiestas.
* **Estatus socio-económico:** En este caso el rango es muy amplio, ya que se ofrecerán desde conciertos gratis en algún bar, como festivales o conciertos de alto coste.

**Distribución equitativa de funcionalidades:**
1. **Funcionalidades comunes a todo grupo:** Diseño de Interfaces.
2. **Funcionalidades que requieren sub-grupos:**
 * Conexión y Gestión de la BD: Josefina y Daniel.
 * Geolocalización: Estela y Daniel.
3. **Funcionalidades individuales:**
 * Login y operaciones CRUD de Perfiles: Sandra.
 * Operaciones CRUD de Eventos: Josefina.
 * Suscripciones a Eventos y Valoración de estos: Manuel.
 * Creación del muro de comentarios, Notificaciones de los eventos y Extracción de eventos de Facebook: Jose.

**Arquitectura:**
![](https://github.com/sandradopi/APM/blob/master/DOC/Arquitectura.png)
**Estudio del estado del arte:**

**1. EventBrite:**
* Recomienda eventos en tu zona
* Permite buscar eventos por hora, lugar y categoría
* Ver a que eventos asisten tus amigos
* Gestionar la compra de entradas y almacenarlas
* Compartir eventos
* Seguir a locales

En caso de ser organizador de eventos permite:
* Disponer de una lista de asistentes
* Validar los códigos de barras de las entradas
* Ver estadísticas de asistencia y ventas

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventbrite/IMG_1501.PNG" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventbrite/IMG_1500.PNG" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventbrite/IMG_1504.PNG" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventbrite/IMG_1505.PNG" width="300px"/>
</p>

**2. TicketMaster:**
* Recomienda eventos en tu zona
* Permite buscar eventos por categoría, artista y lugar
* Gestionar la compra de entradas y almacenarlas es su principal funcionalidad
* Activación de notificaciones con cuenta atrás para la salida a la venta de entradas

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/ticketmaster/IMG_1507.PNG" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/ticketmaster/IMG_1506.PNG" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/ticketmaster/IMG_1508.PNG" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/ticketmaster/IMG_1509.PNG" width="300px"/>
</p>

**3. Wegow Conciertos:**
* Recomienda eventos según tus gustos (género, artistas y localización)
* Permite conexión con spotify para mejorar sistema de recomendación
* Subscripciones a eventos (Voy a ir / Me interesa / No me interesa)
* Seguir a artistas
* Añadir amigos a tu red y ver que eventos les interesan
* Chat público de personas que van a asistir a un concierto
* Chat privado con tus amigos
* Gestiona la venta de entradas

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image1.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image2.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image3.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image4.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image5.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/wegow/Image6.jpeg" width="300px"/>
</p>

**4. Stubhub: entradas de eventos:**
* Recomienda eventos según tus gustos (artistas favoritos y localización)
* Subscripciones a eventos y artistas (Me gusta)
* Permite compartir eventos en Facebook
* Compra y venta de entradas

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image1.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image2.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image3.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image4.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image5.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/stubhub/Image6.jpeg" width="300px"/>
</p>

**5. EventSeeker:**
* Recibir notificaciones de eventos de tus artistas favoritos
* Recomendaciones de artistas y eventos
* Ver vídeos y calendarios completos de grupos
* Comprar los tickets de forma inmediata
* Descubrir eventos por todo el mundo
* Creación de un calendario personalizado en base a gustos y localización

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventseeker/seeker1.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventseeker/seeker2.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventseeker/seeker3.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventseeker/seeker4.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventseeker/seeker5.jpeg" width="300px"/>
</p>

**6. All Events in City:**
* Avisos por correo de eventos en tu ciudad
* Chat con asistentes a los mismos eventos
* Creación de un calendario personalizado
* Proporciona un listado de los eventos más populares en todo el mundo o en tu ciudad
* Búsqueda de eventos a los que asisten tus amigos
* Compra de tickets inmediata

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventscity/city1.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventscity/city2.jpeg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventscity/city3.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/eventscity/city4.jpeg" width="300px"/>
</p>

**7. Bandsintown:**
* Establecer la ubicación, con la posibilidad de utilizar la ubicación actual (ubicación dinámica, en función de dónde esté el usuario).
* Buscar eventos cercanos a la ubicación establecida.
* Escuchar parte de una canción representativa de un artista.
* Definir asistencia o interés en un evento (mutuamente excluyentes).
* Seguir a artistas.
* Seguir a amigos.
* Invitar a amigos a un evento.
* Buscar amigos utilizando la información de los contactos del teléfono.
* Recomendación de artistas relacionados con aquellos a los que sigue el usuario.
* Incorporación de avisos de los eventos y creación de un calendario con los mismos.
* Listado de eventos para los que se ha mostrado interés o para los que se ha confirmado asistencia.
* Publicación manual y automática de comentarios en un muro asociado al perfil.
* Buscar eventos por género musical o alguna otra característica (e.g. popularidad).
* Comentar acerca de los eventos, con posibilidad de incluir contenido multimedia.
* Añadir información básica acerca de los eventos.
* Integración con Waze y stay22 para la planificación del viaje y de la estancia en un lugar cercano a donde se produce el evento.
* Integración con Google Maps: posibilidad de abrir la ubicación del evento en la aplicación de Google Maps. Se muestra un minimapa con la ubicación del evento.
* Posibilidad de compartir un evento a través de otras aplicaciones, entre las que se incluyen aplicaciones de mensajería y redes sociales.
* Valorar un evento (solo a posteriori).
* Visualuizar información básica y enlaces de interés de los artistas.
* Visualizar los eventos de un artista.
* Vincular aplicación con otras cuentas de otras aplicaciones o con la biblioteca del teléfono, de forma que se encuentren artistas a los que poder tener en cuenta. 

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Busqueda.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Busqueda_Lugar.png" width="300px"/><br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Artistas.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Conciertos_Lugar.png" width="300px"/><br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Menu_Configuracion.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Publicaciones.png" width="300px"/><br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/bandsintown/Bandsintown_Ubicacion.png" width="300px"/>
</p>

**8. Songkick**
* Establecer la ubicación o ubicaciones de interés (estáticas).
* Buscar eventos cercanos a la ubicación establecida.
* Definir la asistencia o interés en un evento (mutuamente excluyentes).
* Seguir a artistas.
* Recomendación de artistas relacionados con aquellos a los que sigues.
* Recomendación de eventos en función de los artistas a los que sigues y los eventos para los que has mostrado interés o confirmado asistencia.
* Incorporación de avisos de los eventos.
* Añadir eventos a los distintos calendarios provistos por las distintas aplicaciones del teléfono (e.g. Google Calendar).
* Listado de eventos para los que se ha mostrado interés o para los que se ha confirmado asistencia.
* Buscar artistas. Obtención de artistas a seguir mediante la comprobación de artistas escuchados en Spotify por el usuario y artistas disponibles en la biblioteca musical del teléfono.
* Visualizar información básica acerca de los eventos (título, lugar, fecha, artistas y páginas de venta de entradas).
* Integración con Google Maps: posibilidad de abrir la ubicación del evento en la aplicación de Google Maps. Se muestra un minimapa con la ubicación del evento.
* Navegación integrada dentro de la aplicación para el acceso a las páginas de venta de entradas de los eventos.
* Posibilidad de compartir un evento a través de otras aplicaciones, entre las que se incluyen aplicaciones de mensajería y redes sociales.
* Visualizar los eventos de un artista.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/songkick/Songkick_Artists.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/songkick/Songkick_Concerts.png" width="300px"/><br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/songkick/Songkick_Locations.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/songkick/Songkick_Locations_menu.png" width="300px"/><br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/songkick/Songkick_Plans.png" width="300px"/>
</p>

**9. DICE: Entradas a conciertos**
* Recomendación de eventos musicales en función de una ubicación seleccionada.
* Búsqueda de eventos por palabras clave.
* Recomendación de eventos musicales según preferencias de género o artista basándose en 
datos recogidos de Spotify.
* Reserva y/o compra de entradas a eventos musicales a través de la aplicación.
* Devolución de entradas y reintegros a través de la aplicación.
* Listas de espera a eventos, actualizadas en tiempo real en función de las asistencias/reintegros percibidos.
* Planificación de avisos a eventos a través de Google Calendar.
* Guardar/marcar eventos como favoritos.
* Recomendación de eventos en función de eventos favoritos.
* Personalización de perfil e interacción con otros perfiles.
* Indicar asistencia a eventos, con posibilidad de especificar si ésta es individual o en grupo.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-intro.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-main.jpg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-location.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-spotify.jpg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-search.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/dice/dice-event.jpg" width="300px"/>
</p>


**10. Streo**
* Búsqueda de conciertos por zona/ubicación.
* Búsqueda de eventos por artista.
* Opciones de filtrado de eventos (por región, ciudad, género musical, etc).
* Búsqueda de eventos según sean en directo, futuros o pasados.
* Posibilidad de subir contenido multimedia a la aplicación.
* Visualización de contenido multimedia relativo a eventos pasados.
* Perfil y funciones sociales: posibilidad de configurar "playlists" de eventos favoritos y compartilas con otros perfiles.
* Seguir perfiles de artistas, eventos u organizadores.
* Suscripción a eventos y obtención de notificaciones relativas a los mismos.
* Sugerir artistas, eventos o localizaciones no disponibles en la aplicación ("feedback" de los usuarios).

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/streo/streo-main.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/streo/streo-list.jpg" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/streo/streo-upcoming.jpg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/streo/streo-menu.jpg" width="300px"/>
</p>

**11. Xceed:**
* Escoger ciudad en la que buscar eventos
* Ver clubs y discotecas de la ciudad elegida.
* Ver fiestas, eventos y festivales programados en cada ciudad o club, filtrado por gustos musicales, de ambiente, proximidad y amigos asistenetes.
* Consultar precios de entradas y mesas VIP con botellas.
* Posibilidad de compra de entrada anticipada, mesa VIP con botella o apuntarte en la lista gratis de invitados.
* Guardar eventos en favoritos para poder acceder a ellos en cualquier momento.
* Búsqueda de eventos a través de mapa.
* Búsqueda de eventos por nombre.
* Sistema de notificaciones.

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Xceed/popular.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Xceed/mapa.png" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Xceed/genero.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Xceed/busqueda.png" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Xceed/favorito.png" width="300px"/>
</p>

**12. Orquestas de Galicia:**
* Calendario con todos los eventos de orquestas y grupos en Galicia.
* Listado de orquestas, grupos, trios y duos en Galicia.
* Búsqueda de eventos a través de mapa.
* Posibilidad de ver vídeos sobre eventos anteriores
* Información sobre altas y bajas de artistas de las diferentes orquestas.
* Información sobre el ranking de las orquestas siguiendo un sistema de puntos

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/principal1.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/principal2.png" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/calendario.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/mapa.png" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/lista.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/fichajes.png" width="300px"/>
  <br>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/ranking.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Orquestas%20de%20galicia/videos.png" width="300px"/>
</p>