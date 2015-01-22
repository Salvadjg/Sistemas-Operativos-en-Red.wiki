Para realizar la conexión remota entre estos dos sistemas operativos necesitamos:

* Máquina con Win Server 2008 instalado 
* Máquina con Win 7 instalado

En la máquina con Win Server 2008 tenemos que buscar y ejecutar el paquete DCPROMO ya instalado en la máquina

![dcpromo](http://i.gyazo.com/15131de986eaaccd3f10c43e7d59ae9f.png)

Con este paquete tendremos instalados los servicios de dominio de Active Directory (AD DS).

Finalizada la instalación del paquete DCPROMO y para poder llegar a conectarnos remotamente necesitamos habilitar las conexiones con acceso remoto. 

![remoto](http://i.gyazo.com/e3d0c394052ceec5eff84c9637a245b3.png)

El siguiente paso que tenemos que realizar es el crear un dominio y darle nombre al equipo del Win Server 2008



