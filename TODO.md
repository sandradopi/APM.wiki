### Prioritario
* Ciclo de vida
### Movidas del mapa
* **_Morano_:** Filtros de búsqueda con opciones premarcadas
* **_Morano_:** Me pide GPS y no hace nada, no me va al sitio: añadir acceso a los ajustes para activar el GPS. Ya implementado, solo falta añadirlo allí donde sea necesario.
* **_Manu_:** Añadir la lógica de solicitar localización para el perfil de usuario también.


### General
* **_Penita_** Notificaciones
* Pasar todos los textos al archivo `strings.xml`.
* Aforo ilimitado
* Ordenar por fecha eventos pasados y próximos.
* En recomendados mostrar la imagen del evento en la izquierda y no el icono por defecto.
* Revisar estrellas organizador. Creo que no se setea el valor.
* Mensaje de no tiene recomendados
* Volver a la lista original de recomendados (?)

### Bugs
* En recomendados hay eventos pasados
* "Cerrar sesión" con facebook no funciona (?)
* Cuando se eliminan eventos de la base de datos se siguen mostrando en la aplicación. (?)
* No actualización de los datos de un usuario cuando este decide sobrescribir su cuenta.
* No se edita bien el evento
* Notificacion endless
* Añadir toolbar a event info, mapa y resto
* Se desloguea al darle hacia atrás una vez logueado
* Scroll en EnventInfo


### Dudas (Morano)
* No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuenta: InstanceNotFoundException.




