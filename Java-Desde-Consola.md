
***

1. Necesitamos tener instalado un JDK en nuestra computadora, este lo podemos encontrar directamente en la pagina de oracle.
>![JDK](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura1.PNG)

2. Después necesitar copiar la dirección del directorio en donde instalamos el JDK(hasta la carpeta bin)
>![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura2.PNG)
> * Necesitamos agregar la variable de entorno path a la pc(si es que no se tiene), esto desde:
> Equipo -> Clic derecho -> Propiedades -> Configuración Avanzada del Sistema -> [Pestaña] Opciones Avanzadas -> Variables de Entorno -> Nuevo
>  ![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura3.PNG)
>* En el nombre ponemos path y valor ponemos la dirección que acabamos de copiar, si ya existe(que por lo general ya existe) debemos de presionar editar y agregar la dirección del directorio que copiamos.
>* En mi caso funciono desde este paso, pero si no otra cosa que encontré en muchos foros era el ir a la ventana de abajo, y editar la variable path e igualmente presionamos editar y copiamos la dirección del directorio.
> 
> >![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura4.PNG)
> >
>> Aquí debemos agregar el directorio que copiamos con la siguiente sintaxis ;"Directorio" (Sin las comillas dobles).
3. Después de esto ya estaría todo listo para compilar nuestros programa. Ahora bien, debemos tener el código en un bloc de notas con extencion .java, por ejemplo, tenemos un programa para saber si un numero es par o impar y si es negativo o positivo, lo tengo guardado en una determinada carpeta, tiene que ser extencion .java si o si. Estando en la carpeta donde tenemos el archivo presionamos shift y botón derecho del mouse, nos abrirá una ventana y presionaremos la opción de abrir power shell
> ![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura5.PNG)
4. Después se abrirá la consola, en ella debemos poner javac y el nombre del archivo de texto junto con la extencion .java
> ![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura6.PNG) 
Se nos creara un archivo con extensión .class en la misma carpeta con el mimo nombre del archivo .java
> ![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura7.PNG)


> Después en consola debemos poner java seguido del nombre del archivo, esta vez sin extencion. Si ponemos mal el nombre nos sale un mensaje de que no se encuentra el archivo class, por eso es importante usar exactamente el mismo nombre.
> ![](https://github.com/programmingII/helloworld-UlisesRH/blob/master/FOTOS/Captura8.PNG)
De esta manera ya podremos compilar el programa.

***

# NOTA IMPORTANTE
* El archivo en el bloc de notas es el que se compila con la instrucción javac, crea un punto class y con la instrucción java lo ejecutamos, así que si cambiamos el bloc de notas, significa que debemos actualizar el archivo. class para que los cambios se puedan ver al momento de la ejecución del programa.
