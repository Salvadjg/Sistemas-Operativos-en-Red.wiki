### Actividad 1
#####Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor
      
   _**Ventajas**_ : Ofrecer servicios a los usuarios de esa red

   _**Desventajas**_ : Una caída del servidor puede ocasionar una perdida de información a los usuarios

### Actividad 2
#####¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor de red?
No, solo podremos usar como servidor de red las versiones Linux Ubuntu **SERVER** 

### Actividad 3
#####¿Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware? Indica los requisitos mínimos de instalación para cada uno de estos SO.
Se podrán instalar siempre y cuando cumplan los requisitos mínimos pertinentes que precisa el SO para funcionar.

**Server** : 

 ![server](http://i.gyazo.com/ae4c87a1a42d6ee7336cc6baeb9650c4.png)

**Desktop** : 

![desktop](http://i.gyazo.com/0977c5896a1b1bbc941b55258150f1bc.png)

### Actividad 4
#####¿Que sistema de archivos utilizaremos normalmente para instalar equipos en entorno Linux?
Utilizaremos los sistemas de archivos _**ext3/ext4**_

### Actividad 5
##### Si utilizamos el sistema de archivos _**ext4**_ en servidores Linux, ¿que ventajas y desventajas encontraremos respecto a los archivos _**ext3**_?

- Rendimiento y tasa de transferencia superior a la _**ext3**_
- Sistemas de fichero de mayor tamaño: - El tamaño máximo de _**ext3**_ es de 32 Tb mientras que el de _**ext4**_ permite tamaños de hasta 1 exabyite
- Se mejora la eficiencia de los descriptores de disco
- _**ext4**_ puede retrasar la ubicación de espacio de disco hasta el último momento, mejorando el rendimiento
- Más cantidad de subdirectorios   

### Actividad 6
##### ¿ De que tipo son las particiones que pueden gestionar los SO de la familia Linux?
[Video Tutorial Particiones Ubuntu](https://www.youtube.com/watch?v=hEKb7tk4uyU)

- Primarias

- Extendidas 

- Lógicas

### Actividad 7
####¿Que sistema de archivos puede gestionar Linux en sus particiones?

![sistema archivos](http://i.gyazo.com/050327245a55bceccba17122609c259f.png)

### Actividad 8
#####¿Puedo instalar un SO Linux en una partición que no esta activa?
No, necesitamos que este activa.

### Actividad 9
#####¿Se pueden redimensionar particiones durante el proceso de instalación en Linux Server?
En un linux SERVER no, durante la instalación de un Linux Desktop si.

### Actividad 10
#####¿QUe diferencias existe entre instalar el SO Linux Server de forma guiada o de forma manual?
En el guiado, disponemos de 3 opciones para la configuracion del disco, mientras que de forma manual nosotros mismos elegimos la configuración del disco.

### Actividad 11
#####¿Es obligatoria la partición de swap para instalar Linux server?
Si, ya que es el espacio de memoria reservado para la gestión de la memoria.

### Actividad 12
### Indica para que se instalan los siguientes servicios  durante la instalación de Linux Server: DNS, SAMBA, SHH y print server.

- _**DNS**_: Para llevar una gestión de nombres de dominio.

- _**Samba**_: Poder intercambiar información y servicios con clientes de otro el SO Windows

- _**SHH**_: Servicio para acceder a máquinas remotas desde una red.

- _**Print server**_: Servicio el cual nos ofrece para las impresoras en red

### Actividad 13
#####¿Que ocurre si durante la instalación de Linux Server instalamos un servicio el cual no vamos a utilizar después?

Nada, simplemente el proceso de instalación lo instalara, pero al finalizar la instalación nosotros mismos lo podremos desinstalar.

### Actividad 14
#####¿Se pueden instalar posteriormente en Linux Server los servicios no instalados durante el proceso de instalación?

Si, sin ningún problema, mediante una seria de comandos.  