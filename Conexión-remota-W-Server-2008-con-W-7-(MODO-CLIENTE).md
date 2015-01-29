En este apartado vamos a ver como creamos un usuario en nuestro servidor de Windows Server y mediante este nuevo cliente/usuario nos conectaremos remotamente desde nuestro equipo con Windows 7.

Para empezar iniciamos nuestra máquina con Windows Server 2008 y en el buscador de la pestaña inicio introducimos lo siguiente:

![a](http://i.gyazo.com/292f54ef74c81a51c6fdb62932602f76.png)

Entramos en Usuarios y equios de Active Directory, una vez dentro veremos nuestro dominio ya creado anteriormente

![d](http://i.gyazo.com/db11f83d389b04912ff7a0ef24b7a077.png)

Una vez seccionado nuestro dominio tenemos que agregar un nuevo usuario desde el siguiente botón:

![G](http://i.gyazo.com/a7c94362ac1c6bfa75e5ad91fff0efe0.png)

Introducimos la información de nuestro nuevo usuario

![D](http://i.gyazo.com/a7c94362ac1c6bfa75e5ad91fff0efe0.png)

Al darle a **SIGUIENTE** podremos introducir la contraseña con la que entrará el usuario nuevo, o bien indicarle que modifique su contraseña al iniciar sesión por primera vez.

![D](http://i.gyazo.com/260e5827c4bfa8cbacdef3140d25422e.png)

Una vez le demos a **Siguiente** le damos a **Finalizar** y ya tendremos nuestro usuario creado para funcionar desde nuestra máquina con Windows 7.

Para entrar con nuestro nuevo usuario arrancamos nuestra máquina de Windows 7 y cuando nos pida identificarnos con el usuario le damos a **Otro Usuariio**

![f](http://i.gyazo.com/f75b7be698cdca1fee41bddbdf197d36.png)

Ahora entraremos con nuestro usuario introduciendo: **TAMEFO\salva** y la contraseña

![bv](http://i.gyazo.com/b697dc1c4490243a435487d32d0e44de.png)

De esta forma nos conectaremos a nuestro usuario creado en nuestro servidor que al mismo tiempo estará dentro de nuestro dominio.









