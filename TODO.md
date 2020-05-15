### Prioritario
* ~~**_Manu_:** Añadir la lógica de solicitar localización para el perfil de usuario también, búsqueda de tu ubicación.~~
* ~~**_Manu_:** Ciclo de vida (Se desloguea al darle hacia atrás una vez logueado ).~~
* **_Manu_:** Cuando pulsas sobre un evento pasado y le das hacia atras vuelve al perfil con el tab seleccionado el de proximos no en la lista de pasados.
* **_Manu_:** Cuando se inicia la app y va al perfil, si das hacia atras vuelve a la splash activity
* ~~**_Manu_:** Fotos wiki no se ven y la wiki de sensorica~~
* No puede haber eventos pasados en el mapa.
* La Coruña


### Movidas del mapa
* **_Morano_:** Filtros de búsqueda con opciones premarcadas
* ~~**_Morano_:** Me pide GPS y no me va a mi ubicación. Añadir acceso a los ajustes para activar el GPS en buscador, crear evento y crear organizador.~~
* **_Morano_:** Agrupar el código para crear marcadores en una función.


### General
* **_Penita_** Notificaciones
* **_Josefina_:** Pasar todos los textos al archivo `strings.xml`.
* ~~**_Morano_:** Añadir toolbar a event info~~: Ya la tiene, pero sin acceso a los elementos del menú.

### Bugs
* ~~**_Morano_:**"Cerrar sesión" con facebook no funciona (?): Falta probarlo~~
* **_Estela_:**  No se edita bien el evento
* **_Estela_:** Scroll en EnventInfoOrganicer, EventInfo y EventInfoFineshed en las descripciones


### Próximos
* Cuando se eliminan eventos de la base de datos se siguen mostrando en la aplicación.
* En recomendados mostrar la imagen del evento y no el icono por defecto en recomendados y perfil.
* No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuenta: InstanceNotFoundException.

### Dudas
* ¿Habría que poner el mismo locale siempre? Si los móviles tienen distinto locale guardarán la info de ubicación de distinta forma, algo que quizás afecte a la hora de interpretar las direcciones.
