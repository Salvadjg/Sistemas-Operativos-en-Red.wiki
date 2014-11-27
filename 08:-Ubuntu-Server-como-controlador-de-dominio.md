### 1. Samba en Ubuntu Server
Se considera Samba como una implementación libre del protocolo que Microsoft Windows utiliza para compartir archivos e impresoras.
Gracias a este protocolo, hacemos posible que ordenadores con Linux o Mac OS X se vean copmo servidores o actúen como clientes en redes de Windows, aunque el potencial de Samba es hacer que un equipo Linux, sea server o desktop, pueda funcionar como un controlador de dominios de Directorio activo e incluso como cliente de otros dominios. 

####1.1 Instalación de Samba
En este enlace tenemos una pequeña guía para hacer que nuestra instalación de Samba sea mas sencilla.

[Instalación y configuración SAMBA](http://www.howtoforge.com/samba-server-ubuntu-14.04-lts)

#### 1.2 Fichero de configuración Samba
Una vez instalado todo lo anterior y con el servicio samba funcionando en nuestra máquina, podemos proceder a configurar el fichero **_smb.conf_** que esta en la dirección:
```bash
$ /etc/samba/smb.conf
```
La mayor parte de la configuración de este servicio se realiza en dicho fichero.

####1.3 Administración Samba
Para administrar Samba, y sobre todo para tocar el fichero de configuración de este servicio hay 2 formas totalmente diferentes de hacerlo:

* **Localmente desde un terminal:** Como lo realizado anteriormente en el apartado de instalación.

* **Remotamente desde un navegador:** Mediante una herramienta y en un entorno gráfico llamada **SWAT** (Samba Web Administration Tool), la cual nos permite acceder remotamente a través de un navegador. 

### 2. Ubuntu Server como controlador de dominio

En este apartado vamos a tratar con un Ubuntu Server para utilizarlo como controlador de Dominios, en linux server a diferencia como en Windows no hay una aplicación determinada como es _**dcpromo**_ que nos permita realizar la promoción del servidor independiente a controlador de dominio.
En Linux Server configurar un equipo como controlador de dominios se lleva a cabo mediante la modificación y retoque del fichero _**smb.conf**_, también se puede trabajar desde SWAT.


#FOTO

####2.2 Acceder a recursos compartidos desde Windows o Linux
Para acceder a los recursos compartidos de otros equipos, tenemos que tener claro si lo vamos a hacer desde Windows o Linux y de si tienen interfaz gráfica o no.


