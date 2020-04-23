### Prioritario
 - **_Penita_**: Comprobar fecha en recomendados del EventDAO.
 - **_Sandra_**: Los eventos próximos y pasados son los mismos, están sin filtrar por fecha.


### General
* **_Josefina:_** Valorar el evento y meter estrellas en las valoraciones y en la media del evento. (falta la lógica de crear y añadir la valoración).
* **_Estela:_** Mirar pantalla tablet recomendados, que liste bien y cuando pulses salga el fragmento
* **_Estela:_** Poder Editar un evento
* **_Estela:_** Poner bonico el dialogo de la info del organizador

### Pendientes de modificación
* **_Josefina:_** Todos los eventos pasados están como no_rated por que está sin hacer tema valoraciones
* **_Penita_** Notificaciones
* Spinner (?) al cargar los recomendados.
* Notificaciones on/off en ajustes. Guardar en persistentInfo?

### _Bugs_

 - Lo de los SharedPreferences a veces funciona mal, y hace que se tenga que reinstalar la aplicación. (?)
 - Modificar pantallas landscapes y tablets
 - Al apuntarse un evento y después desapuntarse este no aparece de nuevo en recomendados. (?)
 - Cambiar boton importar foto cuando ya se ha importado
 - Al pulsar en un sitio en el mapa, salir y entrar que el marcador aparezca donde pulse antes


## Ideas
 - Se podrían descargar las imágenes a una carpeta local y guardar en el objeto del JSON la ruta.
 - Utilizar JSON en lugar de SharedP (ahora mismo peta al no actualizar el JSON con el nuevo Login de elegir cuentas). -> Ahora mirar lo de [ROOM](https://developer.android.com/training/data-storage/room/index.html)


## _Bugs_ solucionados

- **_Morano:_** No se está cogiendo/descargando la foto de perfil para los organizadores en el momento después de crearlo.

 - La aplicación peta al poner el móvil en apaisado en la vista de perfil de organizador.

 - **_Morano_:** Hacer que al darle hacia atrás en el menú se marque la opción correcta (no la de la pantalla de la cual vienes). 


* **_**Morano: Si se cierra sesión en la aplicación, al volver a entrar, no tiene que ir a crear una nueva cuenta. Hay que comprobar si ese usuario ya se ha dado de alta con ese correo (o ID, no estoy seguro) en la aplicación alguna vez en el momento de darle a usuario/organizador.**_**