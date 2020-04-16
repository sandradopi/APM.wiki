En nuestra aplicación se utilizan las AsyncTasks para dos cuestiones principales: la descarga de archivos (principalmente, la foto del usuario) y el acceso a la base de datos (normalmente, para recuperar información acerca de los eventos). A continuación se explicará cada una de estas cuestiones con el nivel de detalle necesario; no obstante, en el caso de la conexión con la base de datos, se presentará tan solo un ejemplo representativo, puesto que el procedimiento para tal acceso, y por tanto la forma de utilizar las AsyncTasks, es el mismo en todos los casos.


## Descarga de archivos

Uno de los usos más comunes de las AsyncTasks es para la descarga de archivos. Este hecho se debe a que, si se hiciera una descarga en primer plano, el tiempo de respuesta de la aplicación dependería directamente de la velocidad de la red, algo que no es, en muchos casos, estable. Una velocidad lenta podría dar lugar a un «congelamiento» de la interfaz, es decir, a que no se visualizaran de forma inmediata las respuestas a las acciones del usuario, precisamente por estar la aplicación ocupada con la descarga. Cuando esta descarga se hace en segundo plano, se consigue que el usuario pueda seguir interactuando con la interfaz de forma normal, mostrando los datos cuando estos estén disponibles (se hayan descargado).

```python
a
```



## Conexión con la base de datos