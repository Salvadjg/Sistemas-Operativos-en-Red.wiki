##### Actividad 1: ¿Con qué herramienta crearemos usuarios en un equipo Windows Server que ha sido promovida a controlador de dominio?

Dentro de herramientas administrativas, la herramienta administración de equipos

##### Actividad 2: ¿En qué equipo de la red podrán iniciar sesión estos usuarios?

En el equipo que se haya creado localmente

##### Actividad 3:  Cuando tenemos promovido en equipo en Windows Server a controlador de dominio, ¿podemos creear usuarios locales para iniciar sesión en el equipo?

No, en ese equipo no se podrán crear usuarios locales, solo globales que estos tambien podrán entrar en el equipo

##### Actividad 4: ¿ Desde dónde podemos crear grupos en el Directorio Activo?

En la herramienta usuarios y grupos del active directory, dentro de las unidades organizativas

##### Actividad 5:¿ Es necesario crear los grupos en la unidad organizativa en la que vienen creados los grupos integrados en el sistema?

No, se pueden crear en cualquier uo

##### Actividad 6: ¿Cuántos grupos podemos crear en un equipo con Directorio Activo?

Todos los que se quieran, no hay límite

##### Actividad 7: SI eliminamos un grupo de usuarios, ¿eliminamos los usuarios que pertenecen al mismo?

No, simplemente esos usuarios dejaran de pertenecer a dicho grupo

##### Actividad 8: ¿Podemos añadir grupos a ortos grupos de usuarios?

Si

##### Actividad 9: ¿Podemos tener creados dos grupos con el mismo nombre en dos unidades organizativas diferentes?

Si, sin ningún problema 

##### Actividad 10: ¿Es obligatorio asignar una contraseña cuando se crea un usuario de Directorio Activo?

Si, no puede haber un usuario sin contraseña, ya que servirá para que ningún usuario que no sepa la contraseña pueda iniciar con ese usuario

##### Actividad 11: ¿Para qué sirve el nombre NetBios de un usuario de Directorio Activo?

Para identificarse

##### Actividad 12: ¿Qué ocurre si modificamos el login de un usuario de Directorio Activo?

Que cambiara el nombre de inicio de sesión

##### Actividad 13: ¿Se pueden crear dos usuarios con el mismo nombre pero con diferente login?

No, el nombre nunca puede ser el mismo

##### Actividad 14: Si una cuenta de usuario está deshabilitada, ¿este podrá iniciar sesión en el sistema?

No, la cuenta tendrá que estar habilitada para poder ingresar en ella

##### Actividad 15: ¿Es obligatorio configurar el servicio DNS para los usuarios se puedan validar en el dominio?

No, ya se valida con el Active Directory

##### Actividad 16: ¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?

Si, para los reenviadores

##### Actividad 17: ¿Quienes pueden establecer relaciones de confianza entre dominios?

Los Administradores

##### Actividad 18: Si montamos una relación de confianza bidireccional del _dominio1_ con el _dominio2_ y del _dominio3_, ¿qué implicaciones tendrá este proceso?

Que es una transitividad 

##### Actividad 19: ¿Cuántas plantillas de usuario se pueden crear en Directorio Activo?



##### Actividad 20: Si eliminamos la plantilla de usuario con la que hemos creado otros usuarios, ¿estos se eliminarán también?



##### Actividad 21: ¿Se puede utilizar el nombre **paco/user** como nombre de usuario de Directorio Activo?



##### Actividad 22: ¿Quienes pueden establecer delegaciones de uso y administración de dominio?

Los usuarios adminitradores

##### Actividad 23: Una vez realizada la delegación de control, ¿se podrá administrar un dominio desde un cliente?

Si,con permisos de administrador 