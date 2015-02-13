##### Actividad 1: Una vez que tengamos integrado un equipo en un dominio, ¿podemos configurarlo para que forme solamente parte de un grupo de trabajo?

No, solamente puedes formar parte de un grupo de trabajo o bien de un dominio

##### Actividad 2: ¿Qué hay que tener en cuenta antes de integrar un cliente en un dominio?

* El nombre de cada equipo de la misma red física tiene que ser diferente
* La dirección ip de cada equipo dentro de una misma dirección física no puede ser la misma
* La máscara de subred de los equipos en una misma red física debe ser la misma.

##### Actividad 3: ¿De qué forma se pueden unir clientes Windows a un dominio con Windows Server?

Primero tenemos que crear el cliente en Windows Server una vez hecho esto procedemos a introducirlo en el mismo dominio:
En INICIO>MI EQUIPO(Botón derecho)>PROPIEDADES>CAMBIAR CONFIGURACIÓN>CAMBIAR

##### Actividad 4: ¿Es necesario que el cliente que se va a integrar en un dominio cuente con una dirección IP válida?

Si

##### Actividad 5: ¿Podemos integrar un equipo en dos dominios diferentes?

No

##### Actividad 6: ¿Se puede iniciar sesión en modo local si el equipo cliente está unido a un dominio?

Si, en el cliente se podrá entrar de forma local 

##### Actividad 7: ¿El inicio de sesión **yaiza@midominio.com** es un nombre de inicio de sesión valido?¿En que tipo de clientes Windows?

Si, es una forma sin ayuda de las opciones de Windows

##### Actividad 8: Si hemos iniciado sesión en un dominio, ¿podemos iniciar una segunda sesión con otro usuario en modo local?

No, con un cliente solo podremos iniciar sesión una sola vez, tendremos que cerrar sesión del dominio y entrar de modo local.

##### Actividad 9: ¿Y con otro usuario del dominio?

Tampoco, tendremos que cerrar siempre sesión para poder entrar con otro.

##### Actividad 10: ¿Se puede iniciar sesión en un dominio con un usuario local del equipo?

No

##### Actividad 11: Cuando compartimos un recurso de un controlador de dominios, ¿estamos asignando permisos sobre el mismo?

Si, el de lectura porque compartimos de una forma en concreto.

##### Actividad 12: ¿Es cierto que los permisos sobre un recurso solamente se pueden aplicar cuando este está compartido?

No, puede realizarse desde la pestaña de seguridad

##### Actividad 13: ¿Qué implica que un usuario tenga concedido el permiso de control total sobre un recurso del controlador de dominio?

Que los usuarios pueden leer el contenido, cambiarlo, crearlo y ejecutar archivos en la carpeta.

##### Actividad 14: Si un usuario tiene concedido el permiso de lecturasobre una carpeta compartida en el dominio, ¿puede crear nuevas carpetas dentro del mismo?

No, ya que solo podrá ver y leer el contenido pero crear ni modificar el contenido de esa carpeta.

##### Actividad 15: ¿Qué grupo por defecto tiene concedido permisos sobre cualquier recurso del dominio?

El grupo de Administrador/es

##### Actividad 16: ¿Puede cualquier usuario local compartir recursos del equipo cliente con los usuarios del dominio?

No, para poder compartir tendrá que estar dentro del dominio

##### Actividad 17: ¿Que particularidad tienen los recursos compartidos cuyo nombre termina en $?

Deque no pueden ser vistos por la red.

##### Actividad 18: ¿Qué recursos se dan a compartir inmediatamente después de la instalación y promoción a controlador de dominio de un equipo con Windows Server?

Todos a los que tengan permiso

##### Actividad 19: Cuando compartimos un recurso de un cliente, ¿Qué usuarios podrán acceder a él: locales o usuarios del dominio?

Siempre y cuando esté dentro de un dominio sólo podrán acceder los usuarios del mismo dominio