### 1. Introducción a los SO en red, Linux en red
        
La distribución Linux dispone de dos distribuciones diferentes:
####           Ubuntu Cliente: 
Equipos configurados con sistemas operativos monopuestos (desktop), que se conectan y validan al servidor para empezar a trabajar con o sin red
####           Ubuntu Server: 
Configurados con distribuciones de sistemas operativos en red (Server), contienen recursos para el cliente y el software de red , La red y el sistema operativo del cliente están coordinados de forma que todos los elementos de la red funcionen correctamente.
##### Video Tutorial Diferencias entre Cliente-Servidor:
[Tutorial Cliente-Servidor](https://www.youtube.com/watch?v=bQ_OPHasO3w)

![](http://e-ducativa.catedu.es/44700165/aula/archivos/repositorio//1000/1057/html/Cliente-servidor-2.jpg)

#### 1.1 Software de un sistema en red
En un entorno de red, los servidores proporcionan recursos a los clientes de la red y el software de red del cliente permite que estos recursos estén disponibles para los equipos del cliente. La red y el sistema operativo del cliente están coordinados.

Normalmente un sistema operativo en red esta en un sistema operativo multitarea, los sistemas operativos actuales están diseñados para poder trabajar con mas de un procesador.

En cuanto al sofware de red necesario para trabajar con estos sistemas operativos, tenemos que considerar:
##### El software en los clientes: 
Para los usuarios que trabajan como clientes normalmente usan sistemas con UBUNTU Desktop, estos sistemas vienen preparados para no necesitar instalar demasiadas cosas en ellos para conectar con servidores.
##### El software de los servidores: 
Los sistemas operativos servidores traen incorporados todo el software necesario para que los clientes puedan conectarse a ellos, también incluyen software específico para suministrar servicios a estos clientes.

Tenemos que tener en cuenta que para la gestión de este tipo de infraestructuras informáticas, aparece la figura del **administrador de red**, llamado root en Linux.

Las características que aportan los sistemas operativos en red son:

- **Compartir recursos**
- **Gestión de ususarios**
- **Gestión de la red**

#### 1.2. Características de Linux Ubuntu Server y Desktop. Versiones

En este apartado vamos a ver las características más importantes y requisitos de estos SO en red, en la tabla inferior no aparecen los requisitos mínimos que necesitamos para poder poner en funcionamiento nuestro SO

![características](http://i.gyazo.com/9404de24774a2cdeb255dabc9b204805.png)

#### 1.3 Sistema de archivos en Linux Ubuntu Server

Los SO Linux gestionan varios tipos diferentes de sistemas de archivos, que determinan de que forma se va a gestionar la seguridad y el rendimiento del propio equipo.
El sistema de archivos utilizado para la distribución Ubuntu es la ext4, la cual es una versión mejorada de la ext3, que a su vez esta es la mejora de la ext2

![Características de los sistemas de archivos](http://i.gyazo.com/eb6367cac15f957ce4c3396965b425b1.png)

Linux tambien utiliza un espacio de memoria para realizar la paginación de los programas. Esta zona es la llamada **swap** o  de **intercambio**, es un espacio de disco que se configura durante el proceso de instalación y que tiene su propia estructura.

### 2.  Instalación de Linux Ubuntu Server
- 1r Paso: Seleccionar La instalación
 ![1r Paso](http://i.gyazo.com/ebaf04e76d9204124ee2d6348e371142.png)

- 2º Paso: Selección de Idioma y configuración del taclado
![2º Paso](http://i.gyazo.com/2d002b387ff89e38cc7569636e205fb4.png)

- 3r Paso: Crear Cuenta de Usuario y contraseña
![3r paso](http://i.gyazo.com/db77d7031e5d2369466cc12731e84387.png)

- 4º Paso: Particionar el Disco Duro
![4º paso](http://i.gyazo.com/d85480110d11d0f210fd394e5fdeeb3d.png)

-5º Paso: Instalación en curso
![5º paso](http://i.gyazo.com/93f879cd08cb3eeb634a5e5a54f0dde4.png)

- 6º Paso: Seleccion del los servicios que nos ofrecerá el servidor
![6º Paso](http://i.gyazo.com/1e93d364c355444705e3b57ceb4ca039.png)

- 7º Paso: Terminar la Instalación
![7º paso](http://i.gyazo.com/888ee3a57f424451f8eeac1520e2cf5b.png)

### 3.  Personalización del servidor Linux
#### 3.3 Cambiar o configurar la red del equipo 
Por defecto en cada instalación del SO de distribuciones Linux, la red se configura automáticamente. Esta configuración automática llamada **itinerante** incluye la configuración de una dirección Ip automaticamente o forma dinámica.
Para introducir a nuestro equipo una IP estática procedemos a modificar el archivo _**interfaces**_, dicho fichero lo podemos encontrar en la ruta: **/etc/network/interfaces**, llegados a este punto modificaremos mediante el editor         **nano** el fichero introduciendo los siguientes datos:
![interface](http://i.gyazo.com/e7675eb178e9570b5c0c2c2cc717f4fb.png)
- En el apartado donde pone en la imagen _static_ nos encontraremos que pone _DHCP_ el cual lo modificamos

- Después introducimos los datos pertinentes para la configuración de nuestra red privada 

Después de estos pasos tendremos que reiniciar nuestra configuración de red para que la nueva configuración se haga efectiva, pondremos el siguiente comando:

**sudo /etc/init.d/networking restar**, con esto ya tendremos la configuración asiganda

NOTA: si utilizamos un programa de máquina virtual para crear el servidor, deberemos configurar la tarjeta de red en modo _BRIDGE_ no en modo _NAT_
### 4.  Actualización del servidor

Actualizamos el SO UBUNTU Linux mediante el terminal con el comando:

      **sudo apt-get update**
      Este comando lo que hace es revisar el archivo situado en _/etc/apt/sources.list_si en los repositorios que contiene existe algun tipo de actualización.

      **sudo apt-get upgrade**
        El cual lo utilizamos para la instalación de las actualizaciones que se descarguen referentes con el archivo _sources.list_

      **sudo do-release-upgrade**: 
      Utilizado para actualizar nuestra versión antigua de UBUNTU a la actual.
sudo do-release-upgrade**: Utilizado para actualizar nuestra versión antigua de UBUNTU a la actual.

### 5. Glosario

- [LTS](https://github.com/Salvadjg/Sistemas-Operativos-en-Red/wiki/Instalaci%C3%B3n-Uuntu-Desktop-y-Server)

- [Memoria SWAP](https://github.com/Salvadjg/Sistemas-Operativos-en-Red/wiki/Instalaci%C3%B3n-Uuntu-Desktop-y-Server#2-memoria-swap)

- [MAAS](https://github.com/Salvadjg/Sistemas-Operativos-en-Red/wiki/Instalaci%C3%B3n-Uuntu-Desktop-y-Server#3-maas)

- [LVM (Logical Volume Manager)](https://github.com/Salvadjg/Sistemas-Operativos-en-Red/wiki/Instalaci%C3%B3n-Uuntu-Desktop-y-Server#4-lvm-logical-volume-manager) 

### 6. Actividades del Tema

[Actividades del Tema](https://github.com/Salvadjg/Sistemas-Operativos-en-Red/wiki/Actividades-Tema-6)