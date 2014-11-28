### Actividad 1
**¿Qué nombre recive el servicio SAMBA?**

El servicio SAMBA recibia el nombre de SMB (Server Message Block) en la actualidad recibe el nombre de CIFS (Common Internet File Sistem), ya que se puede utilizar en cualquier sistema Linux

### Actividad 2
**¿Es necesario reiniciar el equipo cuadno terminamos de instalar SAMBA?**

No es necesario, el sistema reconoce directamente el servicio SAMBA sin necesidad de reiniciar el pc, con reiniciar el servicio sobra

###Actividad 3
**¿Es necesario el paquete smbclient en el Servidor SAMBA?**

Si, si queremos explorar los recursos compartidos, sino es asi no.

###Actividad 4
**¿Se puede administrar SAMBA sin instalar SWAT?**

Si, basta con editar el fichero /etc/samba/smb.comf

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
Introduciendo en el navegador desde el que lo queremos administar: _http:://localhost:901_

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
* http: protocolo
* localhost: Máquina local a la cual nos pretendemos conectar
* :901: Puerto desde el cual trabajamos

###Actividad 12 
**¿Puede cualquier usuario administrar el SWAT?**
No, solo los usuarios con permisos de superusuario o administradores

###Actividad 13
**¿En que parte de SWAT podemos modificar la configuración del servidor Samba?**

En la sección Global, aquí trabajaremos para definir los parámetros de configuración generales del servidos SAMBA

###Actividad 14
**¿Que significa cada uno de los siguientes parámetros en el fichero smb.conf?**

* a) workgroup: Nombre del NetBios del dominio que queremos crear
* b) netbios name: Nombre del NetBios del equipo, no tiene porque coincidir con el de workgroup
* e) domain loggons: Poner al servidor SAMBA como controlador primario de dominios

###Actividad 15
**¿Como se reinician los servicios de SAMBA?**

Los servicios de samba se reinician de la siguiente forma:
```bash
$ /etc/init.d/samba restart
$ sudo smbd stop
$ sudo smbd start
```

###Actividad 16
**¿Qué entrada del fichero smb.conf se utiliza para habilitar el inicio de sesión de usuarios en el controlador de dominios?**

En la entrada _**domaing logons = yes**_

###Actividad 17
**¿Qué comando se utiliza para listar los usuarios de SAMBA en un equipo?**
Listaremos los usuarios de samba con el comando:
```bash
$ sudo pdbedit -L
$ sudo pdbedit -Lv
```

###Actividad 18 
**¿Cuantas contraseñas tiene root si es usuario Linux, administra SWAT y es usuario SAMBA?**
Con una contraseña es suficiente, pero no es lo racomendable ya que puedes utilizar diferentes contraseñas en cada servicio.

###Actividad 19
**¿De qué forma se asigna una contraseña SAMBA a un usuario?**
Se le otorga la contraseña a un usuario con el siguiente comando:
```bash
$ sudo smbpasswd -a (nombre usuario)
```

###Actividad 20
**¿Qué formas conoces de agregar usuarios SAMBA al sistema?**
Podemos agregar usuarios a SAMBA de la siguiente forma:
```bash
$ sudo adduser "nombre usuario"
$ sudo smbpasswd -a "nombre usuario"
```

###Actividad 21
**¿Cuantas formas conoces de administrar recursos compartidos en SAMBA?**
La forma mas común es, creando una carpeta, se le da permisos a la carpeta, se añade al fichero smb.conf y se reinicia el servicio samba para que todo esto tenga efecto.

###Actividad 22
**¿Qué parámetros hay que indicar para que cualquier usuario de la red pueda acceder a un recurso SAMBA y pueda escribir en el?**
Darle permisos a la carpeta con el comando:
```bash
$ sudo chmod 777 (nombnre del archivo o carpeta)
```

###Actividad 23 
**¿es correcto el comando $ sudo smbclient //192.168.1.0/world?**
El comando es el correcto

###Actividad 24
**¿Qué comandos se utiliza para saber qué equipos hay en la red en entorno comando?**
El comando utilizado para esto es el comando namp con algún parámetro, tal y como se muestra a continuación:
```bash  
sudo nmap -sP  
sudo nmap -sT -PI -PT
```

###Actividad 26
**¿Con qué comando podemos conocer los recursos compartidos de un equipo en la red?**
Con el comando smbclient

###Actividad 30
**¿De qué forma indicamos que cualquier usuario de la red tiene acceso a un recurso compartido en Linux?**

Marcando la casilla en el fichero smb.conf indicando guest ok = yes.

###Actividad 31
**¿Son iguales los usuarios Linux y los usuarios Samba?**

No. Aunque tienen relación, no son iguales, y se dan de alta para cuestiones diferentes.

###Actividad 32
**¿De qué forma se gestionan usuarios UNIX? ¿Y los usuarios Samba?**

Con los comandos adduser, deluser, addgroup y usermod

###Actividad 33
**¿Con qué herramienta se administran gráficamente los usuarios y recursos Samba?**

Con SWAT en las pestañas Pasword y Shares
