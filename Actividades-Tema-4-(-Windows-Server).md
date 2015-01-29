##### Actividad 1: Una vez que tengamos integrado un equipo en un dominio, ¿podemos configurarlo para que forme solamente parte de un grupo de trabajo?

##### Actividad 2: ¿Qué hay que tener en cuenta antes de integrar un cliente en un dominio?

* El nombre de cada equipo de la misma red física tiene que ser diferente
* La dirección ip de cada equipo dentro de una misma dirección física no puede ser la misma
* La máscara de subred de los equipos en una misma red física debe ser la misma.

##### Actividad 3: ¿De qué forma se pueden unir clientes Windows a un dominio con Windows Server?

Primero tenemos que crear el cliente en Windows Server una vez hecho esto procedemos a introducirlo en el mismo dominio:
En INICIO>MI EQUIPO(Botón derecho)>PROPIEDADES>CAMBIAR CONFIGURACIÓN>CAMBIAR

##### Actividad 4: ¿Es necesario que el cliente que se va a integrar en un dominio cuente con una dirección IP válida?

##### Actividad 5: ¿Podemos integrar un equipo en dos dominios diferentes?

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