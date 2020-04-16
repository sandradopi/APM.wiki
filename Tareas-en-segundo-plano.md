En nuestra aplicación se utilizan las AsyncTasks para dos cuestiones principales: la descarga de archivos (principalmente, la foto del usuario) y el acceso a la base de datos (normalmente, para recuperar información acerca de los eventos o actualizar la información de asistencia). A continuación se explicará cada una de estas cuestiones con el nivel de detalle necesario; no obstante, en el caso de la conexión con la base de datos, se presentará tan solo un ejemplo representativo, puesto que el procedimiento para tal acceso, y por tanto la forma de utilizar las AsyncTasks, es el mismo en todos los casos.


## Descarga de archivos

Uno de los usos más comunes de las AsyncTasks es para la descarga de archivos. Este hecho se debe a que, si se hiciera una descarga en primer plano, el tiempo de respuesta de la aplicación dependería directamente de la velocidad de la red, algo que no es, en muchos casos, estable. Una velocidad lenta podría dar lugar a un «congelamiento» de la interfaz, es decir, a que no se visualizaran de forma inmediata las respuestas a las acciones del usuario, precisamente por estar la aplicación ocupada con la descarga. Por el contrario, cuando esta descarga se hace en segundo plano, se consigue que el usuario pueda continuar interactuando con la interfaz de forma normal, mostrando los datos en el momento en que estos están disponibles (se hayan descargado).

Este enfoque es el que hemos aplicado para la **descarga de la foto de perfil del usuario**. Debido a que en la gran mayoría de las pantallas se muestra esta foto, hemos considerado conveniente, en lugar de descargarla todas las veces que fuera necesario, hacerlo únicamente al crear una cuenta y al iniciar la aplicación, en la pantalla de carga o _splash screen_ (hemos considerado esta frecuencia para asegurar que si el usuario actualiza su foto de perfil, esta actualización se vea adecuadamente reflejada en la aplicación). Así, todas las situaciones posteriores en que sea necesario mostrar esta fotografía, esta será leída directamente del almacenamiento permanente.

El código utilizado para hacer la descarga es el siguiente:

```Java
public class BitmapDownloaderTask extends AsyncTask<String, Void, Bitmap> {

    @Override
    protected Bitmap doInBackground(String... urls) {
        URL url = null;
        Bitmap image = null;
        try {
            url = new URL(urls[0]);
            image = BitmapFactory.decodeStream(url.openConnection().getInputStream());
        } catch (Exception e) {
            e.printStackTrace();
        }
        return image;
    }
}
```

El contexto en el que se utiliza es el siguiente, dentro de la clase `IOFiles`, que contiene algunas funciones necesarias para la manipulación de distintos archivos:

```Java
    public static void downloadSaveBmp(Uri url, Context applicationContext) {
        Bitmap bmp = null;
        try {
            bmp = new BitmapDownloaderTask().execute(url.toString()).get();
        } catch (ExecutionException e) {
            e.printStackTrace();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        IOFiles.saveToInternalStorage(bmp, applicationContext);
    }
```

Esta función es llamada desde la actividad `SplashActivity` y desde las actividades de creación de cuenta `OrganizerLogActivity` y `UserLogActivity`.


## Acceso a la base de datos para la recuperación o actualización de la información

El segundo caso en el que hacemos uso de AsyncTasks es en el acceso a la base de datos Firebase (Realtime Database). Los motivos para ello son similares a los del caso anterior: como la resuperación o actualización de la información de la base de datos requiere transmitir datos a través de la red, y como puede haber algunas peticiones que impliquen un tiempo de tardanza significativo, se realiza la ejecución de estas peticiones en segundo plano, mostrando la información en el momento en el que esta esté disponible.

Para entender correctamente la aplicación de las tareas asíncronas a esta situación, antes es necesario exponer aquí brevemente cuáles son la estructura y el proceso planteados, en nuestra aplicación, para comunicación con la base de datos.

**_Data Transfer Objects_**. Para abstraer el funcionamiento concreto de la base de datos de las actividades de la aplicación, utilizamos DAOs (Data Transfer Objects). Estos objetos disponen de los métodos necesarios para recuperar la información necesaria en cada caso (p. ej. eventos recomendados) y devolverla de una forma adecuada, comprensible para las actividades (p. ej. objeto del tipo Event).

**Servicios**. Como capa de abstracción superior a los DAOs utilizamos servicios, que pueden hacer uso de distintos DAOs y contienen la lógica de las operaciones más complejas.

