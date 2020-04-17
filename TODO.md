### Prioritario
 - **Quitar todos los elementos estáticos y sustituirlos por los datos reales.**
 - _Morano_: AsyncTask (o algo así) para el mapa.
 - _Morano_: Actividad de buscador. Lo del mapa.
 - Comprobar fecha en recomendados del EventDAO.
 - _Dani_: Modificar la clase de añadir evento. (Modificar la actividad de creación de Evento para utilizar el Tipo Date y no el tipo string). La fecha y la hora con LocalDateTime parece necesitar API 26 mínimo (actual: 19). **FOTO!!!!**.
 - _Josefina_: Deseleccionar Localidades.
 - Una vez que se crea un evento y se vuelva hacia atrás para volver al perfil, que se actualice la lista con el evento creado.

### General
 - _Estela_: meter el tipo de género del evento como un select con los mismos géneros que da la opcián de seleccionar al principio.
 - _Estela_: (Poco prioritario) Tanto en creación de perfil de organizadores como en creación de eventos actividad de mapa para escoger preguntando al organizador si en la creación de evento quiere usar su localización. Que el mapa empiece en la localización donde estoy.
 - _Estela_: Spinner (?) al cargar los recomendados.
 - _Manu_: Valorar el evento y meter estrellas en las valoraciones y en la media del evento. (falta la lógica de crear y añadir la valoración).

### Pendientes de modificación
- No se está cogiendo/descargando la foto de perfil para los organizadores.
- Todos los eventos pasados están como no_rated por que está sin hacer tema valoraciones
- Los eventos próximos y pasados son los mismos, están sin filtrar por fecha.
- Poder Editar un evento
### _Bugs_
 - _Morano_: Hacer que al darle hacia atrás en el menú se marque la opción correcta (no la de la pantalla de la cual vienes).
 - _Manu_: Si se cierra sesión en la aplicación, al volver a entrar, redirige a crear una nueva cuenta. Hay que comprobar si ese usuario ya se ha dado de alta con ese correo (o ID, no estoy seguro) en la aplicación alguna vez en el momento de darle a usuario/organizador.
- _Manu_: Las estrellas se solapan con el título, hay que hacerlo responsive
 - _Estela_: El mes al seleccionar al crear un evento es un mes menos del que es realmente
*  **COMO PASAR RECOMENDADOS PETA EN SETTING** || No pasar persistentInfo, jugar con el ciclo de vida
*  Mirar pantalla tablet recomendados, que liste bien y cuando pulses salga el fragmento

## _Bugs_ solucionados
* **Recomendados sale lista vacía a alguno y a otros no**: esto sucedía a causa de la implementación de la comprobación; se ha pasado todo a comprobaciones con `contains`.
*  **APUNTARSE A EVENTOS RECOMENDADOS AÑADE EL EVENTO A LA LISTA RECOMENDADOS**. Parece que ya no sucede.