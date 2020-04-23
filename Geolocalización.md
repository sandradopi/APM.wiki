## Funcionalidades que implican geolocalización
Las principales funcionalidades que requieren del uso de geolocalización son las siguientes:  

**_Creación del perfil de organizador_**.   

Cuando un usuario se registra en la aplicación como organizador, se utilizan las funciones de geolocalización para obtener la ubicación de éste por defecto. Si el usuario no tuviese activada la ubicación o simplemente quisiese seleccionar una ubicación distinta (p.ej: porque está de vacaciones y su local se encuentra en su país de origen), se le ofrece la posibilidad de hacerlo a través de un mapa con un buscador. El organizador podrá navegar por el mapa manualmente o través de dicho buscador para obtener las coordenadas de la ubicación deseada.

**_Creación de eventos_**.   

Del mismo modo que para el caso de uso anterior, en la creación de eventos es necesario seleccionar una ubicación para dichos eventos, lo cual se puede hacer de dos formas: de manera automática y por defecto, se cogerá la ubicación del organizador del evento; si el organizador desease utilizar otra ubicación, podrá hacerlo nuevamente a través de una actividad con un mapa y un buscador. Al guardar el evento creado en base de datos, se guarda la información relativa a su localización.

**_Búsqueda de eventos_**.  

Para la búsqueda de eventos, una vez más, se hace uso de una actividad con mapa. En concreto, se cargan de base de datos los eventos creados y se sitúan como "markers" sobre el mapa.  
  
A continuación se explican de manera concisa los aspectos más técnicos.

## Obtener ubicación en creación de perfil de organizador

Para obtener la ubicación se ha hecho uso del API de Google Play Services. En concreto, se han utilizado los siguientes métodos:

```Java
    private void createLocationRequest() {
        mLocationRequest = new LocationRequest();
        mLocationRequest.setInterval(UPDATE_INTERVAL_IN_MILISECONDS);
        mLocationRequest.setFastestInterval(FASTEST_UPDATE_INTERVAL_IN_MILISECONDS);
        mLocationRequest.setPriority(LocationRequest.PRIORITY_HIGH_ACCURACY);
    }
```

## Obtener localización en creación de eventos