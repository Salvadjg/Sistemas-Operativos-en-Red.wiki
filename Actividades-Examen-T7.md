##### 1. Puede iniciar root sesión en el equipo directamente?
No, para poder ingresar en root se tiene que hacer mediante terminal y introduciendo el usuario y contraseña pertinente.

#####2. Qué significa un $ al final del prompt del símbolo del sistema en Linux?
Que estas logueado como usuario normal

#####3. Y si aparece el carácter #?
Que estas logueado como superusuario o administrador

#####4. Di al menos dos formas de apagar el equipo si hemos iniciado sesión como root.
```bash
apagar sistema inmediatamente
# shutdown -h now

apaga sistema en 5 minutos
#shutdown -h 5
```

##### 5. Puede cualquier usuario programar el apagado del SO? 
Si, si que es posible, siempre y cuando introduzca el comando correcto

##### 6. Los comandos _shutdown_ y _reebot_ pueden utilizarse para lo mismo?

Si, pero solo shutdown puede hacer funciones de reboot, pero reboot no puede realizar las mismas funciones que shutdown.

##### 7. Que hay que tener en configurado en el equipo Linux Server para poder instalar paquetes adicionales?
El archivo Sources.list

#####. 8. Como podemos saber que puertos están abiertos en el equipo Linux Server?
Con el comando _netstat_ -anp --tcp

##### 9. Que paquetes son estrictamente necesarios para instalar la compartición de archivos y compatibilidad con Windows?

Con Samba-server

##### 10. Es necesario reiniciar el equipo tras instalar Samba?

No, lo que se puede hacer es reiniciar el servicio SAMBA

##### 11. Que significa CUPS? 

Common Unix Printing System (Sistema de impresión común de Unix)

##### 13. Cual es el protocolo que se utiliza para iniciar sesión en forma remota en un equipo Linux Server?

El protocolo SSH

##### 14. Que herramientas se utiliza habitualmente para iniciar sesión de forma remota en Linux Server?

 La herramienta Putty

##### 15. Es lo mismo iniciar sesion con Telnet que con SSH?

No, la diferencia esta en la seguridad. SSH es un protocolo con seguridad

##### 16. Si iniciamos sesión con un usuario estándar de forma remota en Linux Server, ¿podemos instalar software en Linux Server?
Si, siemrpe y cuando el usuario tenga los privilegios pertinentes

##### 17. Si eliminamos un grupo, ¿que ocurre con los usuarios que pertenecen al mismo?

Pierden los privilegios que tuviesen en este y son expulsados del grupo ya que no existe, pero como usuarios no les pasa nada. 

##### 18. Que comandos se utilizan para gestionar contraseñas?
```bash
#sudo passwd "nombre de usuario" (y sus variaciones)

#sudo chage (y sus variaciones)
```

##### 19. Pueden grupos contener otros grupos?

No, lo que si que se puede es que varios usuarios formen parte de diferentes grupos

##### 21. Puede tener un usuario dos entradas en el fichero /etc/psswd?

No, ya que cada usuario tiene una única contraseña

