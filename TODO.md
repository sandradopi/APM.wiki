### Prioritario
* **_Morano y Sandra:_** **WIKI ALMACENAMIENTO CON DIAGRAMA DE LAS TABLAS Y GOOGLE PLAY SUBIR**

### Movidas del mapa
* **_Morano_:** Filtros de búsqueda con opciones premarcadas
* **_Morano_:** Me pide GPS y no hace nada, no me va al sitio: añadir acceso a los ajustes para activar el GPS. Ya implementado, solo falta añadirlo allí donde sea necesario.
* **_Manu_:** Añadir la lógica de solicitar localización para el perfil de usuario también.


### General
* **_Penita_** Notificaciones
* **_Sandra:_** Poder editar un evento
* **_Sandra:_** Que se ponga el logo por defecto en la imagen y no obligue a añadir foto
* **_Estela:_** Spinner al cargar los recomendados.
* **_Estela:_** Revisar TODAS las pantallas landscape y tablet que estén todas bien con las nuevas interfaces
* Pasar todos los textos al archivo `strings.xml`.
* Aforo ilimitado
* Ordenar por fecha eventos pasados y próximos.
* En recomendados mostrar la imagen del evento en la izquierda y no el icono por defecto.
* Revisar estrellas organizador. Creo que no se setea el valor.
* Mensaje de no tiene recomendados

### Bugs
* En recomendados hay eventos pasados
* "Cerrar sesión" en organizador no funciona (?)
* Cuando se eliminan eventos de la base de datos se siguen mostrando en la aplicación. (?)
* No actualización de los datos de un usuario cuando este decide sobrescribir su cuenta.
* No se edita bien el evento
* Notificacion endless
* Añadir toolbar a event info, mapa y resto
* Quitar titulo recomendados




### Dudas (Morano)
* No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuenta: InstanceNotFoundException.




