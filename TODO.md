### Prioritario
 - **_Manu_**: Buscador en el mapa de creación de eventos y perfiles de organizador. (en proceso)
- **_Morano_**: Buscador en el mapa de buscar eventos. (en proceso)
 - **_Penita_**: Comprobar fecha en recomendados del EventDAO.
 - **_Sandra_**: Los eventos próximos y pasados son los mismos, están sin filtrar por fecha.


### General
* ****_Manu:_** Tanto en creación de perfil de organizadores como en creación de eventos actividad de mapa para escoger preguntando al organizador si en la creación de evento quiere usar su localización. Que el mapa empiece en la localización donde estoy. (Done -> solo falta añadir la posibilidad de usar el buscador)**
* **_Josefina:_** Valorar el evento y meter estrellas en las valoraciones y en la media del evento. (falta la lógica de crear y añadir la valoración).
* **_Estela:_** Mirar pantalla tablet recomendados, que liste bien y cuando pulses salga el fragmento
* **_Estela:_** Poder Editar un evento
* **_Estela:_** Poner bonico el dialogo de la info del organizador

### Pendientes de modificación
* **_Josefina:_** Todos los eventos pasados están como no_rated por que está sin hacer tema valoraciones
* **_Penita_** Notificaciones
* Spinner (?) al cargar los recomendados.

### _Bugs_

 - Lo de los SharedPreferences a veces funciona mal, y hace que se tenga que reinstalar la aplicación.
 - A veces hay un error de malformación de JSON.
 - Modificar pantallas landscapes y tablets
 - Al apuntarse un evento y después desapuntarse este no aparece de nuevo en recomendados. (?)

## Ideas
 - Se podrían descargar las imágenes a una carpeta local y guardar en el objeto del JSON la ruta.
 - Utilizar JSON en lugar de SharedP (ahora mismo peta al no actualizar el JSON con el nuevo Login de elegir cuentas). -> Ahora mirar lo de [ROOM](https://developer.android.com/training/data-storage/room/index.html)
 - Utilizar Geocoder para todo «a mano».

## _Bugs_ solucionados

- **_Morano:_** No se está cogiendo/descargando la foto de perfil para los organizadores en el momento después de crearlo.

 - La aplicación peta al poner el móvil en apaisado en la vista de perfil de organizador.

 - **_Morano_:** Hacer que al darle hacia atrás en el menú se marque la opción correcta (no la de la pantalla de la cual vienes). 


* **_**Morano: Si se cierra sesión en la aplicación, al volver a entrar, no tiene que ir a crear una nueva cuenta. Hay que comprobar si ese usuario ya se ha dado de alta con ese correo (o ID, no estoy seguro) en la aplicación alguna vez en el momento de darle a usuario/organizador.**_**