### Sensor de Iluminación
Para nuestra aplicación se ha decidido añadir un sensor de iluminación en el apartado del menú `Buscador` iniciando sesión en la aplicación como un usuario. De esta manera, si se posee un bajo nivel de iluminación, el mapa del buscador de eventos se pondrá en modo noche, favoreciendo así su correcta visualización. Para ello se han realizado los siguientes cambios en la clase `SearchEventsActivity`:

Primero accedemos al dispositivo sensors mediante SensorManager. Luego obtenemos el sensor por defecto de tipo `TYPE_LIGHT` en nuestro caso.
```Java
    sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
    light = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT);

```
Luego registramos un SensorEventListener para el sensor indicado en el método `onResume()` y lo desregistramos en el método `onPause()`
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