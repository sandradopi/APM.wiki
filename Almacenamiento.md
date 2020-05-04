### Introducción
En este apartado se comentará acerca de las herramientas utilizadas para el almacenamiento de los datos en nuestra aplicación. En nuestro caso optamos por la utilización de **Firebase** como BD debido a la integración dinámica de los usuarios usando Firebase Authentication y la utilización de **JSONs** y **Shared Prefecrences** para el almacenamiento interno.

### Firebase
Primero tuvimos que agregar Firebase mediante Firebase console, creando un proyecto de Firebase y conectándolo a la aplicación. Luego agregamos el archivo de de configuración de Firebase para Android en la aplicación y añadimos el complemento de google-services y la dependencia para el SDK principal de Firebase a nuestros archivos de Gradle.

### DAOs
Para poder realizar las operaciones sobre la base de datos Firebase desde nuestra aplicación, se ha optado por la generación de un DAO general para todas las operaciones CRUD que son comunes para todas nuestras clases. Esta clase se llama `GenericDAO`, y en ella tenemos los métodos `insert`,`modify`,`findById`,`update` y `delete`. A mayores tenemos un método `getTable` que se encarga de ir a buscar a Firebase la tabla exactamente que le corresponde según el objeto con el que estemos tratando.

FirebaseDatabase.getInstance().getReference(tableName)