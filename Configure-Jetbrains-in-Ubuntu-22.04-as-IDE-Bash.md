## 1 - Descargar e instalar cualquier programa de JetBrains ( Pycharm, PhpStorm, Webstorm, IntelliJDea ...:

Para seguir el tutorial lo hare con Pycharm 
   

## 2 - Crear una carpeta en el sistema ( nuestro proyecto) y poner en su interior un fichero ( nuestro script) por ejemplo: test.sh


![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/ProyectoScript.png)


## 3 - Abrir Pycharm, y abrir nuestro proyecto ( la carpeta creada en el paso anterior)
   
   
## 3 - Instalar el plugin ShellCheck

Evidentemente este paso solo lo haremos una vez, una vez tengamos instalado el plugin, no hace falta instalarlo cada vez.

Vamos a los plugins:

![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/InstalarPlugin.png)


Alternativamente una vez abierto el proyecto en Pycharm, para instalar plugins:

![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/Plugins2.png)

Buscas ShellCheck en el Marketplace y lo instalas:

![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/InstalarMarketPlace.png)

## 4 - Añades una configuración de ejecución de ShellScript :

Editas las configuraciones de ejecucion :+1: 


![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/configurarRun.png)

Añades la configuracion del tipo ShellScript :

![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/AddConfiguration.png)

Configuras para que ejectute nuestro script:

1. * Tienes que configurar el path completo del script que vamos a ejecutar.
1. * Script options -> Parametros en caso de querer o precisar pasar parametros.
1. * Working directory -> Directorio de trabajo.


![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/configurarscript.png)

Te tendria que salir algo similar al boton run en la primera linea del script y ya posibles errores o warnings :+1: 
![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/ErroresyEjecutarscript.png)

Finalmente ejecutas y ya en terminal te da el resultado.

![](https://github.com/ejgutierrez74/bashCourseASIX/blob/main/.capturas/Ejecucionscript.png)
