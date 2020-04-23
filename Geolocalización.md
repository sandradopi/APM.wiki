## Funcionalidades que implican geolocalización
Las principales funcionalidades que requieren del uso de geolocalización son las siguientes:  

**_Creación del perfil de organizador_**.   

Cuando un usuario se registra en la aplicación como organizador, se utilizan las funciones de geolocalización para obtener la ubicación de éste por defecto. Si el usuario no tuviese activada la ubicación o simplemente quisiese seleccionar una ubicación distinta (p.ej: porque está de vacaciones y su local se encuentra en su país de origen), se le ofrece la posibilidad de hacerlo a través de un mapa con un buscador. El organizador podrá navegar por el mapa manualmente o través de dicho buscador para obtener las coordenadas de la ubicación deseada.

**_Creación de eventos_**.   

Del mismo modo que para el caso de uso anterior, en la creación de eventos es necesario seleccionar una ubicación para dichos eventos, lo cual se puede hacer de dos formas: de manera automática y por defecto, se cogerá la ubicación del organizador del evento; si el organizador desease utilizar otra ubicación, podrá hacerlo nuevamente a través de una actividad con un mapa y un buscador. Al guardar el evento creado en base de datos, se guarda la información relativa a su localización.

**_Búsqueda de eventos_**.  

Para la búsqueda de eventos, una vez más, se hace uso de una actividad con mapa. En concreto, se cargan de base de datos los eventos creados y se sitúan como "markers" sobre el mapa.  
 
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/geo/geo1.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/geo/geo2.jpeg" width="300px"/>
</p>

<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/geo/geo3.jpeg" width="300px"/>
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/geo/geo4.jpeg" width="300px"/>
</p>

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
**_createLocationRequest_**. Este método se utiliza para hacer una petición al API de Google para hacer la primera petición de localización.

```Java
    private void getLastLocation() {
        mFusedLocationClient.getLastLocation().addOnCompleteListener(this, new OnCompleteListener<Location>() {
            @Override
            public void onComplete(@NonNull Task<Location> task) {
                if (task.isSuccessful() && task.getResult() != null) {
                    lastLocation = task.getResult();
                    completeAddress = geoUtils.getAddressFromLocation(lastLocation);
                    location.setText(completeAddress.getLocality());
                } else {
                    Log.w(TAG, task.getException());
                }
            }
        });
    }
```

**getLastLocation**. Este segundo método se utiliza para pedir la última localización conocida, a través de un "OnCompleteListener". En el momento en que éste reciba la respuesta satisfactoria con la localización, guardará su valor y lo mostrará por pantalla.

```Java
    private void requestPermissions() {
        String[] permissions = {ACCESS_FINE_LOCATION};
        if (ContextCompat.checkSelfPermission(this.getApplicationContext(),
                ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            startLocationPermissionsRequest();
        }
    }  
    
    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {

        if (requestCode == LOCATION_PERMISSION_CODE) {

            // If grantResults lenght is > 0 is that something was granted
            if (grantResults.length > 0) {
                for (int item : grantResults) {
                    if (item == PackageManager.PERMISSION_DENIED) {
                        return;
                    }
                }
                geoUtils = new GeoUtils(this, Locale.getDefault());
                createLocationRequest();
                getLastLocation();
            }
        }
    }
```

**requestPermissions**. El método para obtener la última localización es invocado una vez que el usuario ha dado los permisos que se le han requerido, o si ya se disponía de dichos permisos y es valor de la variable "useMyLocation" es true.

```Java
   FusedLocationProviderClient mFusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
```
Esta última línea es la primera que ha de ser llamada para inicializar el cliente (FusedLocationProviderClient) de los Google Play Services que es utilizado en métodos anteriores para pedir la última localización conocida.

## Obtener la localización en creación de eventos
Como se ha comentado antes, la ubicación por defecto de un nuevo evento es la ubicación del organizador de dicho evento. Si el organizador desea cambiar la ubicación, podrá hacerlo pulsando el botón "Explorar en el mapa".

```Java
   // Send control back to organizer log activity with the new location value
        submit_location.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent pickedLocation = new Intent();
                pickedLocation.putExtra("pickedAddress", selectedAddress);
                setResult(RESULT_OK, pickedLocation);
                finish();
            }
        });
```
Esta funcionalidad está disponible también en la vista para registrarse como organizador.  
  
Finalmente, mencionar la clase "GeoUtils" utilizada en varios puntos del código anterior. Dicha clase hace uso de varios métodos de la clase "Geocoder", haciendo su uso transparente para aquellos módulos que los utilizan. En concreto, dispone de distintos métodos para obtener información de localización a partir de nombres o coordenadas:  

```Java
   public class GeoUtils {

    private static final String TAG = "Geolocation Utils";
    private Context context;
    private Locale locale;

    public GeoUtils(Context context, Locale locale) {
        this.context = context;
        this.locale = locale;
    }

    public Address getAddressFromLocation(Location location) {
        Address address = new Address(this.locale);
        try {
            Geocoder geocoder = new Geocoder(this.context, this.locale);
            address =  geocoder.getFromLocation(location.getLatitude(), location.getLongitude(), 1).get(0);
            return address;
        } catch (IOException exception) {
            Log.w(TAG, exception.toString());
            return address;
        }
    }

    public Address getAddressFromLocationName(String locationName) {
        Address address = new Address(this.locale);
        try {
            Geocoder geocoder = new Geocoder(this.context, this.locale);
            address =  geocoder.getFromLocationName(locationName, 1).get(0);
            return address;
        } catch (IOException exception) {
            Log.w(TAG, exception.toString());
            return address;
        }
    }

    public static String getAddressString(Address fullAddress) {
        String address = fullAddress.getAddressLine(0);
        String city = fullAddress.getLocality();
        String country = fullAddress.getCountryName();
        String postalCode = fullAddress.getPostalCode();
        String street = fullAddress.getThoroughfare();
        String streetNumber = fullAddress.getSubThoroughfare();
        return address; // street + ", " + streetNumber + ", " + postalCode + ", " + city + ", " + country;
    }

}
```