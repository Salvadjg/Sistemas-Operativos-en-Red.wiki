###Comandos

**pwd**= muestra la ruta absoluta el que se esá situado

**clear**= limpiar la pantalla del comando

**man**= ayuda del comando

**ls**= Contenido de la carpeta

**ls -R**= Visualiza la estructura de directorios o carpetas

**ls -ls**= muestra los atrivutos de los archivos

**ls -la**= muestra los atrivutos con los directorios ocultos

**mkdir**= Crear directorios

**rm**= eliminar fichero

**rmdir**= Eliminar directorios

**rmdir** -R= Eliminar directorios con contenido

**chmod**= aplicar atributos a archivos o directorios 

	ej: chmod ugo+x Archivo1.txt

**nano**= edita o crea archivos

**cat**= ver el contenido de los archivos

**gedit**= editor de texto gráfico

**mv**= cambiar el nombre a un archivo/directorio

**cp**= copiar archivos o directorios

**tar**= compromir archivo

	ej: tar -cvf (nombre archivo)= Comprimir archivo

	    tar -xvf (nombre archivo)= Descomprimir archivo

**umount**: desmontar dispositivos USB

	ej: sudo umonunt /media/"nombre del dispositivo"

**mount**: montar dispositivos USB

	ej: sudo mount /dev/sdc1/ media/miusb

**ifconfig**: configuración de la red

		-a: Muestra todas, tanto las activas como las inactivas 

 **&&**: Unir 2 comandos en 1:

         ej: sudo apt-get upgrade && upgrate

**Who**: Lista los usuarios conectados en ese preciso momento a la red, el tiempo que llevan conectados y el nombre del host.

**Who am i**: Muestra el nombre del usuario el cual invoca el comando

**Finger**: Muestra el nombre de acceso de usuario, el nombre real del terminal y el estado de escritura, el tiempo parado, la hora de acceso, la localozación de la oficina y el teléfono de la oficina.

**passwd**: Comando usado para cambiar tu contraseña

**wc**: Comando utilicado para saber el número de palabras que compone uno o mas archivos.



##### Todos los comandos y su información:
[Comandos Linux](http://es.hscripts.com/tutoriales/linux-commands/)

###Configuración
##### Fichero /etc/hosts
Es un fichero de texto que asocia direcciones Ip con nombres de host, con una linea para cada dirección Ip.
Los campos de cada entrada están separados un número de espacios en blanco y/o caracteres. El texto que sigue con un caracter "#" es un comentario y es ignorado. Los nombres de hosts pueden contener sólo caracteres alfabéticos, signos menos "-" y puntos "."
El formato de la tabla hosts está descrito en RFC 952*

*RFC 952= "Programa de Implantación del Sistema de Nombres de Dominio"

##### Fichero /etc/hostname
Fichero utilizado para mostrar o establecer el nombre actual del sistema. Muchos programas de trabajo de red usan dicho fichero para identificar a la máquina.
En pocas palabras, muestra o establece el nombre del sistema.

##### Fichero /etc/interfaces
[ifup]:http://es.wikipedia.org/wiki/Ifup "ifup" 
[ifdown]:http://es.wikipedia.org/wiki/Ifup "ifdown"

Fichero utilizado para la configuración de la interfaz de red para [ifup] y [ifdown]. También contiene la configuración de interfaz de red, aquí es donde se configura como el sistema esta conectado a la red.

##### Fichero /etc/environment
Archivo destinado específicamente para le configuración de variables de entorno para todo el sistema. No es un archivo de comandos,sino que se compone de expresiones de asignación, uno por linea.

##### Diferencias entre Interface Loopback y Interface ethernet0

Interface Loop`back es una interfaz de red virtual. Las direcciones de rango "127.0.0.0/8" son direcciones de loopback, de la cual la que se utiliza de forma mayoritaria es la "127.0.0.1" por ser la primera de dicho rango.
[Loopback](https://www.youtube.com/watch?v=Bl-Vc3lIn2s)

