En nuestra aplicación se utilizan las AsyncTasks para dos cuestiones principales: la descarga de archivos (principalmente, la foto del usuario) y el acceso a la base de datos (normalmente, para recuperar información acerca de los eventos). A continuación se explicará cada una de estas cuestiones con el nivel de detalle necesario; no obstante, en el caso de la conexión con la base de datos, se presentará tan solo un ejemplo representativo, puesto que el procedimiento para tal acceso, y por tanto la forma de utilizar las AsyncTasks, es el mismo en todos los casos.


## Descarga de archivos

Uno de los usos más comunes de las AsyncTasks es para la descarga de archivos. Este hecho se debe a que, si se hiciera una descarga en primer plano, el tiempo de respuesta de la aplicación dependería directamente de la velocidad de la red, algo que no es, en muchos casos, estable. Una velocidad lenta podría dar lugar a un «congelamiento» de la interfaz, es decir, a que no se visualizaran de forma inmediata las respuestas a las acciones del usuario, precisamente por estar la aplicación ocupada con la descarga. Por el contrario, cuando esta descarga se hace en segundo plano, se consigue que el usuario pueda continuar interactuando con la interfaz de forma normal, mostrando los datos en el momento en que estos están disponibles (se hayan descargado).

Este enfoque es el que hemos aplicado para la **descarga de la foto de perfil del usuario**. Debido a que en la gran mayoría de las pantallas se muestra esta foto, hemos considerado conveniente, en lugar de descargarla todas las veces que fuera necesario, hacerlo únicamente al iniciar la aplicación, en la pantalla de carga o _splash screen_ (hemos considerado esta frecuencia para asegurar que si el usuario actualiza su foto de perfil, esta actualización se vea adecuadamente reflejada en la aplicación). Así, todas las situaciones posteriores en que sea necesario mostrar esta fotografía, esta será leída directamente del almacenamiento permanente.

El código 


## Conexión con la base de datos