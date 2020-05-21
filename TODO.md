## Prioritario
* **_Manu_:** **La Coruña y A Coruña!!!! Al crear perfil y eventos**
* **_Penita_:** Organizador el problema es que al crearlo no se me busca la localización de organización, exploramos en el mapa y peta "AdressFatalException" -> Adresses = 0 SI **NO TENGO LOCALIZACION ACTIVADA PETA**
* **_Sandra_:** USARME DE COMODÍN, CUANDO ACABE MI PARTE OS AVISO Y AYUDO

## UX
#### Ciclo de vida
* **_Manu_:** Ciclo de vida: Cuando pulsas sobre un evento pasado y le das hacia atrás vuelve al perfil con el tab seleccionado el de próximos no en la lista de pasados.
* **_Manu_:** Ciclo de vida: Cuando se inicia la app y va al perfil, si das hacia atrás vuelve a la splash activity
* **_Manu_:** Ciclo de vida: Cierro sesión, le doy para atrás y vuelvo al perfil y sigo dando atrás y vuelve a ajustes
#### Otros
* Colores: _Material Design_ (gris oscuro como primario y violeta como secundario) (?)
* Recorte de las imágenes para mantener la proporción, mantener su tamaño original (?)
* **_Estela y Josefina_:** UX, la wiki y seguir los principios de material design


## Movidas del mapa
* **_Morano_:** Falta añadir filtro de rango de fechas.
* Los eventos que están en el mismo lugar se superponen y solo se ve uno (forzar que se vea el más cercano en el tiempo? mostrar el texto de todos en uno solo?)
* Detalle menor: no mostrar nada cuando se usan los valores de precio por defecto en el diálogo de filtros.

## General
* **_Penita_:** Notificaciones
* **_Josefina_:** Pasar todos los textos al archivo `strings.xml`.

## Bugs


## Próximos
* **_Sandra_:** No veo la utilidad de guardar los recomendados en el Persistent si total llamamos cada vez que entramos en Recomendados. En EventInfoActivity miraría siempre si está disponible en Persistent y si no obtenerlo de la base de datos, sin hacer la comprobación de recomendado. Sería mejor que devolviera una excepción en lugar de nulo si no lo encuentra InstanceNotFoundException.
* En recomendados mostrar la imagen del evento y no el icono por defecto en recomendados y perfil.
* Eliminar cuenta

## Dudas
* ¿Habría que poner el mismo locale siempre? Si los móviles tienen distinto locale guardarán la info de ubicación de distinta forma, algo que quizás afecte a la hora de interpretar las direcciones.
