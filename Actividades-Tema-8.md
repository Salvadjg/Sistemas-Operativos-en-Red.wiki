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
**¿En que ubicacion podemos encontrar el fichero de configuración smb.conf de SAMBA?
```bash
#Lo encontramos dentro de 
$ /
