### Prioritario
* **_Manu_:** Añadir la lógica de solicitar localización para el perfil de usuario también, búsqueda de tu ubicación. (La Coruña)
* **_Manu_:** Ciclo de vida: Cuando pulsas sobre un evento pasado y le das hacia atrás vuelve al perfil con el tab seleccionado el de próximos no en la lista de pasados.
* **_Manu_:** Ciclo de vida: Cuando se inicia la app y va al perfil, si das hacia atrás vuelve a la splash activity
* **_Manu_:** Ciclo de vida: Cierro sesión, le doy para atrás y vuelvo al perfil y sigo dando atrás y vuelve a ajustes
* **_Morano_:** No puede haber eventos pasados en el mapa.
* **_Penita_:** Organizador el problema es que al crearlo no se me busca la localización de organización, exploramos en el mapa y peta "AdressFatalException" -> Adresses = 0 SI **NO TENGO LOCALIZACION ACTIVADA PETA**
* **_ALGUIEN SOS_:** Buscar en el mapa Coruña en crear organizador casca en el emulador

### Movidas del mapa
* **_Morano_:** Filtros de búsqueda con opciones premarcadas
* **_Morano_:** Agrupar el código para crear marcadores en una función.

### General
* **_Penita_:** Notificaciones
* **_Josefina_:** Pasar todos los textos al archivo `strings.xml`.
* **_Josefina_:** Quitar de `strings.xml` los parametros de Intents.
* **_Josefina_:** Toast en ingles a la hora de crear usuarios
* **_Estela_:** Evitar modificar el correo
* **_Estela y Josefina_:** UX, la wiki y seguir los principios de material design

### Bugs
* **_Estela_:**  No modifica la fecha del evento y cuando edite fecha aparezca marcada en el dialog de la fecha la fecha que tenia
* **_Estela_:** Scroll en EnventInfoOrganicer, EventInfo y EventInfoFineshed



### Próximos
* **_Sandra_:** No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuentra InstanceNotFoundException.
* En recomendados mostrar la imagen del evento y no el icono por defecto en recomendados y perfil.
* Eliminar cuenta

### Dudas
* ¿Habría que poner el mismo locale siempre? Si los móviles tienen distinto locale guardarán la info de ubicación de distinta forma, algo que quizás afecte a la hora de interpretar las direcciones.
