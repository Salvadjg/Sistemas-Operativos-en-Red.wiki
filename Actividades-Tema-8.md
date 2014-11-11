### Actividad 1
**¿Qué nombre recive el servicio SAMBA?**

El servicio SAMBA recibia el nombre de SMB (Server Message Block) en la actualidad recibe el nombre de CIFS (Common Internet File Sistem), ya que se puede utilizar en cualquier sistema Linux

### Actividad 2
**¿Es necesario reiniciar el equipo cuadno terminamos de instalar SAMBA?**

No es necesario, el sistema reconoce directamente el servicio SAMBA sin necesidad de reiniciar

###Actividad 3
**¿Es necesario el paquete smbclient en el Servidor SAMBA?**

No, no es necesario

###Actividad 4
**¿Se puede administrar SAMBA sin instalar SWAT?**
Si

###Actividad 5
**La contraseña de root para administrar SWAT, ¿tiene que ser obligatoriamente la misma que la que se utiliza para entrar al sistema?**
No, pueden ser contraseñas completamente diferentes

###Actividad 6
**¿Qué usuarios pueden hacer que un equipo Linux se convierta en controlador de Dominio?**

Los usuarios que tengan permisos de administradores.

###Actividad 7
**¿Con que comando se establecen contraseñas para los usuarios que desean administrar SWAT?**
```bash
$ sudo -s
$ passwd
```

###Actividad 8
**¿De qué forma se puede administrar SWAT desde otro equipo de red?**
COn la aplicación dcpromo

###Actividad 9
**¿En que ubicacion podemos encontrar el fichero de configuración smb.conf de SAMBA?**
```bash
#Lo encontramos dentro de 
$ /etc/samba
```

###Actividad 10
**¿Que indican los caracteres # y ; en el fichero smb.conf?**
Indica que son comentarios, lo cual no hace referencia a nada de la configuración

###Actividad 11
**¿Qué significa cada una de las partes de esta línea: http://localhost:901?**

###Actividad 12 
**¿Puede cualquier usuario administrar el SWAT?**
No, solo los usuarios con permisos de superusuario o administradores

###Actividad 13
**¿En que parte de SWAT podemos modificar la configuración del servidor Samba?**


###Actividad 14
**¿Que significa cada uno de los siguientes parámetros en el fichero smb.conf?**

* a) workgroup: Grupo de trabajo de la red local
* b) netbios name: Nombre del equipo de red
* c) security: Seguridad para SAMBA
* d) preferred master: Controla si SAMBA es un examinador principal de listas para su grupo de trabajo
* e) domain loggons: Poner al servidor SAMBA como controlador primario de dominios

###Actividad 15
**¿Como se reinician los servicios de SAMBA?**

Los servicios de samba se reinician de la siguiente forma:
```bash
$ /etc/init.d/samba restart
```



