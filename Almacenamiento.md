## Introducción
En este apartado se comentará acerca de las herramientas utilizadas para el almacenamiento de los datos en nuestra aplicación. En nuestro caso optamos por la utilización de **Firebase** como BD debido a la integración dinámica de los usuarios usando Firebase Authentication y la utilización de **JSONs** y **Shared Preferences** para el almacenamiento interno.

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

Para esta aplicación serán necesarias las siguientes principales entidades:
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
