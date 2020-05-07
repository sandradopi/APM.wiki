## Introducción
En este apartado se comentará acerca de las herramientas utilizadas para el almacenamiento de los datos en nuestra aplicación. En nuestro caso optamos por la utilización de **Firebase** como BD debido a la integración dinámica de los usuarios usando Firebase Authentication y la utilización de **JSONs** y **Shared Preferences** para el almacenamiento interno ya que, en el caso de los JSONs, solo los utilizamos para persistencia, no vamos a realizar búsquedas dentro de estos, por eso decidimos utilizar esta opción ya que nos era la más fácil de implementar y cubría nuestras necesidades.

## Firebase
Primero tuvimos que agregar Firebase mediante Firebase console, creando un proyecto de Firebase y conectándolo a la aplicación. Luego agregamos el archivo de de configuración de Firebase para Android en la aplicación y añadimos el complemento de google-services y la dependencia para el SDK principal de Firebase a nuestros archivos de Gradle.

### Entidades
En esta aplicación será necesario almacenar:
* Usuarios
* Organizadores
* Eventos creados por los organizadores
* Cartel del evento creado
* Eventos a los que se ha apuntado el usuario
* Valoraciones de los usuarios una vez a tenido lugar el evento

Para ello será necesario gestionar las siguientes entidades:
<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/Almacenamiento/Captura de pantalla 2020-05-04 a las 17.14.09.png" width="800px"/>
</p>

### DAOs
Para poder realizar las operaciones sobre la base de datos Firebase desde nuestra aplicación, se ha optado por la generación de un DAO general para todas las operaciones CRUD que son comunes para todas nuestras clases, y un DAO específico para cada entidad para aquellos métodos que son de una entidad en concreto. Esta clase se llama `GenericDAO`, y en ella tenemos los métodos `insert`,`modify`,`findById`,`update` y `delete`. A mayores tenemos un método `getTable` que se encarga de ir a buscar a Firebase la tabla que le corresponde según el objeto con el que estemos tratando. El `tableName` viene definido en en el DAO específico de la entidad, por ejemplo, en el caso que se expone abajo, en el `PhotoDAO` le indicamos que se trata de la tabla en Firebase llamada "photos":
```Java
FirebaseDatabase.getInstance().getReference(tableName)
```
```Java
public PhotoDAO() { super(Photo.class, "photos"); }
```
### Ejemplo
A continuación se va a mostrar un acceso a la BD para realizar una operación. En este ejemplo se va a plasmar como se ha realizado la operación de apuntarse a un evento. Para ello desde la actividad `EventInfoActivity` se realiza la tarea asíncrona `Subscribe`, donde principalmente nos vamos a centrar en la llamada `createAttendee`.
```Java
 private class Subscribe extends AsyncTask<Void, Void, Void> {
        @Override
        protected Void doInBackground(Void... voids) {
            Event eventSelect;
            eventSelect  = persistentUserInfo.getEventRecommended(eventSelectId);
            attendeeService.createAttendee(currentUser.getUid(), eventSelect.getId());
            persistentUserInfo.addEvent(getApplicationContext(),eventSelect);
            persistentUserInfo.deleteRecommendedEvent(getApplicationContext(), eventSelect);

            return null;
        }
    }
```
Luego en `AttendeeService` tenemos el método `createAttendee`, donde se creará el attendee, que es la relación entre usuario y evento, en definitiva, un asistente, y hacemos la llamada al método `insert` que hereda el `AttendeeDAO` del `GenericDAO`.
```Java
public boolean createAttendee(String idUser, String idEvent) {

        Attendee attendee = new Attendee(
                idUser,
                idEvent
        );

        try {
            attendeeDAO.insert(attendee);
        } catch (DuplicatedInstanceException e) {
            Log.e(TAG, "tried to insert an existing id");
            return false;
        }

        return true;
    }
```
En este método se recuperará la referencia a la tabla, verificamos si tiene id, si tiene comprobamos si existe, y si existe, no lo puede insertar, en caso contrario se inserta en la BD. En el caso de no tener un id preestablecido, se le asigna un nuevo id y se inserta en la BD.
```Java
public String insert (T entity) throws DuplicatedInstanceException {
        DatabaseReference table = getTable();
        if (entity.hasId()) {
            try {
                findById(entity.getId());
                throw new DuplicatedInstanceException();
            } catch (InstanceNotFoundException e) {
                table.child(entity.getId()).setValue(entity);
                return entity.getId();
            }
        }
        else {
            String newId = table.push().getKey();
            entity.setId(newId);
            table.child(newId).setValue(entity);
            return newId;
        }
    }
```

## Almacenamiento interno

### Shared Preferences

Se utilizará esta interfaz para guardar los datos más básicos del usuario. Existe una única instancia de esta clase a la que todas las demás clases pueden acceder. De esta manera, siempre estarán accesibles los datos más usados en la aplicación.

En nuestro caso, utilizamos esta interfaz para guardar los siguientes datos. Respecto al usuario de firebase, se guardará el id, el email y el nombre. Además, se guardará el nombre completo, el email y el nombre de usuario introducidos por el usuario en la propia aplicación. Por último, se guarda un parámetro para diferenciar el tipo de cuenta: "user" u "organizer".

Las modificaciones de estos valores deben pasar por un objeto Editor para asegurar que se mantengan en un estado consistente.
Un ejemplo de la modificación de estos campos se puede ver en el siguiente ejemplo, que corresponde a la función de guardar los cambios en los ajustes de un usuario.
```Java
SharedPreferences preferences = getSharedPreferences("PREFERENCES", MODE_PRIVATE);
            SharedPreferences.Editor editor = preferences.edit();
            editor.putString("name", nameView.getText().toString());
            editor.putString("email", emailView.getText().toString());
            editor.putString("nickname", usernameView.getText().toString());
            editor.commit();
```

### JSONs

Se utiliza este tipo de almacenamiento para reducir las llamadas a la base de datos. Para esto, guardamos en un archivo JSON distintos tipos de datos que son requeridos a menudo por la aplicación, como por ejemplo, la lista de eventos a los que está apuntado un usuario.
Se han creado distintas clases, llamadas "PersistentUserInfo" y "PersistentOrganizerInfo", para separar las funcionalidades de "User" y "Organizer", respectivamente. En el siguiente diagrama se muestra, para una de estas clases, los datos que se ha decidido guardar.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/Almacenamiento/DiagramPersistent.jpg" width="500px"/>
</p>

Para trabajar con este tipo de almacenamiento utilizamos Gson, que es una librería Java de código abierto que nos permite convertir facilmente objetos Java a y desde JSON.

A continuación veremos un ejemplo de escritura y otro de lectura para este tipo de almacenamiento.

```Java
    public static PersistentUserInfo getPersistentUserInfo(Context context) {
        Gson gson = new Gson();
        PersistentUserInfo persistentUserInfo = null;
        try {
            persistentUserInfo = gson.fromJson(new FileReader(context.getFilesDir().getPath() + "persistent_info.json"), PersistentUserInfo.class);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
        return persistentUserInfo;
    }
```

```Java
    public static void setPersistentUserInfo(Context context, PersistentUserInfo persistentUserInfo) {
        try (Writer writer = new FileWriter(context.getFilesDir().getPath() + "persistent_info.json")) {
            Gson gson = new GsonBuilder().create();
            gson.toJson(persistentUserInfo, writer);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
```