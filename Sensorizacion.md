### Sensor de Iluminación
Para nuestra aplicación se ha decidido añadir un sensor de iluminación en el apartado del menú `Buscador` iniciando sesión en la aplicación como un usuario. De esta manera, si se posee un bajo nivel de iluminación, el mapa del buscador de eventos se pondrá en modo noche, favoreciendo así su correcta visualización. Para ello se han realizado los siguientes cambios en la clase `SearchEventsActivity`:

Primero accedemos al dispositivo sensors mediante SensorManager. Luego obtenemos el sensor por defecto de tipo `TYPE_LIGHT` en nuestro caso.
```Java
    sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
    light = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);

```
Luego registramos un SensorEventListener para el sensor indicado en el método `onResume()` y lo desregistramos en el método `onPause()`.
```Java
@Override
    protected void onResume() {
        super.onResume();
        sensorManager.registerListener(this, light, SensorManager.SENSOR_DELAY_NORMAL);
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
```

Finalmente, en el momento que el sensor detecte un cambio en la iluminación, en el caso de que la cantidad de luz sea poca se cambiará el estilo del mapa y se utilizará el modo oscuro, en caso contrario, se dejará el estilo del mapa estandar.
 ```Java
 @Override
    public void onSensorChanged(SensorEvent sensorEvent) {
        float amountOfLight = sensorEvent.values[0];

        if(sensorEvent.sensor.getType() == Sensor.TYPE_LIGHT){
            if((amountOfLight > 20000)){
                if(mMap!=null){
                    boolean success = mMap.setMapStyle(
                            MapStyleOptions.loadRawResourceStyle(
                                    this, R.raw.style_json_default));}
            }else{
                if(mMap!=null){
                boolean success = mMap.setMapStyle(
                        MapStyleOptions.loadRawResourceStyle(
                                this, R.raw.style_json));
                }
            }
        }
    }
```
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Sensorica/estandar.png" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/Sensorica/oscuro.png" width="300px"/>
  
</p>

### GPS
La base del GPS es la triangulación por satélite. Para triangular, el GPS precisa de distintas métricas proporcionadas por distintos sensores incorporados en los dispositivos, como sensores de posición, giroscopios y acelerómetros.  

En el caso de __FindMyRythm__, existen diversas funcionalidades que implican geolocalización: obtención de la ubicación de un organizador, ubicación de los eventos en el mapa, etc. Para obtener dicha información, la aplicación no hace uso de los sensores directamente, ya que escoger la combinación de sensores/señales para uan tarea específica bajo condiciones distintas es muy complejo, así como buscar una solución que haga un uso eficiente de la batería. __FindMyRythm__ se sirve del API de Fused Location Provider, de Google Play Services, el cual combina de manera inteligente y optimizada diferentes señales del dispositivo para obtener su localización y proporcionar la información que la aplicación precisa. El API de Fused Location Provider gestiona las tecnologías de geolocalización subyacentes, como el GPS y el Wi-Fi, haciendo su uso transparente para los desarrolladores.  
 
Para utilizar los servicios de localización, es necesario solicitar permisos al usuario de la aplicación para hacer uso de la información obtenida del GPS. En el apartado de [Geolocalización](https://github.com/sandradopi/APM/wiki/Geolocalizaci%C3%B3n) de la wiki se desarrolla más en profundidad cómo se ha de utilizar este API para solicitar la última ubicación conocida y solicitar los permisos adecuados.  

Más información: [https://developers.google.com/location-context](https://developers.google.com/location-context)
