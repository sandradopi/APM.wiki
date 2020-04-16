### Prioritario
 - **Quitar todos los elementos estáticos y sustituirlos por los datos reales.**
 - _Morano_: AsyncTask (o algo así) para el mapa.
 - _Morano_: Actividad de buscador.
 - _Morano_: Redactar lo de la wiki de AsyncTask para todas las llamadas a la base de datos con un ejemplo.
 - _Dani_: Modificar lo de recomendados en el EventDAO.
 - _Dani_: Modificar la clase de añadir evento. (Modificar la actividad de creación de Evento para utilizar el Tipo Date y no el tipo string). La fecha y la hora con LocalDateTime parece necesitar API 26 mínimo (actual: 19). **FOTO!!!!**.
 - _Dani_: Al añadir las localizaciones, la flecha de siguiente se convierte en un punto pequeño raro.
 - _Josefina_: Ajustes dinámicos.
 - _Josefina_: Deseleccionar Localidades.
 - _Josefina_: Que al seleccionar localidades ya seleccionadas anteriormente que no aparezcan otra vez.
 - _Josefina_: Borrar rueda de ajustes y acceder solo mediante el menu.
 - Una vez que se crea un evento y se vuelva hacia atrás para volver al perfil, que se actualice la lista con el evento creado.
 - Por alguna razón extraña NextEventFragmenOrg no se utiliza para la lista de eventos del organizador, si no que utiliza NextEventFragment. Mirar si es que simplemente no se usa y hay que cambiarla o si esta intercambiada con NextEventFragment y hay que cambiar el nombre de cada clase.

### General
 - _Estela_: Meter la foto del cartel del evento, entrada para añadir descripción del evento y meter el tipo de género del evento.
 - _Estela_: (Poco prioritario) Tanto en creación de perfil de organizadores como en creación de eventos actividad de mapa para escoger preguntando al organizador si en la creación de evento quiere usar su localización. Que el mapa empiece en la localización donde estoy.
 - _Estela_: Spinner (?) al cargar los recomendados.
 - _Manu_: Lo del mapa.
 - _Manu_: Quitar cronómetro. (done)
 - _Manu_: Valorar el evento y meter estrellas en las valoraciones y en la media del evento. (falta la lógica de crear y añadir la valoración).

### Pendientes de modificación
- Todos los eventos pasados están como no_rated por que está sin hacer tema valoraciones
- Los eventos próximos y pasados son los mismos, están sin filtrar por fecha.
- Poder Editar un evento
### _Bugs_
 - _Morano_: Hacer que al darle hacia atrás en el menú se marque la opción correcta (no la de la pantalla de la cual vienes).
 - _Manu_: Si se cierra sesión en la aplicación, al volver a entrar, redirige a crear una nueva cuenta.