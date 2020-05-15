### Prioritario
* **_Manu_:** Añadir la lógica de solicitar localización para el perfil de usuario también, búsqueda de tu ubicación. (La Coruña)
* **_Manu_:** Ciclo de vida: Cuando pulsas sobre un evento pasado y le das hacia atras vuelve al perfil con el tab seleccionado el de proximos no en la lista de pasados.
* **_Manu_:** Ciclo de vida: Cuando se inicia la app y va al perfil, si das hacia atras vuelve a la splash activity
* No puede haber eventos pasados en el mapa.
* Organizador el problema es que al crearlo no se me busca la localizacion de organizacion, exploramos en el mapa y peta "AdressFatalException" -> Adresses = 0 SI **NO TENGO LOCALIZACION ACTIVADA PETA**
* Toast en ingles a la hora de crear usuarios
* Evitar modificar el correo
* Buscar en el mapa Coruña en crear organizador casca
* Cuando no acabas de crearte el organizador casca "java.lang.NullPointerException: Attempt to invoke virtual method 'boolean java.lang.String.equals(java.lang.Object)' on a null object reference"


### Movidas del mapa
* **_Morano_:** Filtros de búsqueda con opciones premarcadas
* **_Morano_:** Agrupar el código para crear marcadores en una función.


### General
* **_Penita_:** Notificaciones
* **_Josefina_:** Pasar todos los textos al archivo `strings.xml`.

### Bugs
* **_Estela_:**  * No modifica la fecha del evento y cuando edite fecha aparezca marcada en el dialog de la fecha la fecha que tenia
* **_Estela_:** Scroll en EnventInfoOrganicer, EventInfo y EventInfoFineshed


### Próximos
* En recomendados mostrar la imagen del evento y no el icono por defecto en recomendados y perfil.
* No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuenta: InstanceNotFoundException.

### Dudas
* ¿Habría que poner el mismo locale siempre? Si los móviles tienen distinto locale guardarán la info de ubicación de distinta forma, algo que quizás afecte a la hora de interpretar las direcciones.
