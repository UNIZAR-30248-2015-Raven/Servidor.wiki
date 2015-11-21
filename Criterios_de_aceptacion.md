# Criterios de aceptación
## Primer Sprint
### Crear usuario cuenta
1. Se dispone de una GUI, en la aplicación Android, diseñada para la creación de cuenta de usuario. - Si
2. La cuenta de usuario tendrá los siguientes campos de usuario: número de teléfono, email, contraseña, nombre, apellido, información del usuario, lugar de residencia, fecha de nacimiento, nombre de una persona de contacto, apellido de una persona de contacto, teléfono de una persona de contacto. - Si
3. Se cuenta con un documento en la base de datos que refleja todos los campos asociados a una cuenta de usuairo (apartado 2). - Si
4. Tras la creación de una cuenta de usuario está se vera reflejada en la base de datos. - Si
5. El servidor debe contar con una interfaz para la creación del usuario. - Si
6. Existe test automatizados que permite comprobar que el servidor responde correctamente a las peticiones de crear un usuario. - Si
7. En caso de que el usuario introduzca datos erróneos o tenga campos vacíos, se le mostrar al usuario un aviso indicando que los datos introducidos son erróneos, este mensaje tiene carácter general. - Si

### Log in / log out
1. Se dispone de una GUI, en la aplicación Android, para que el usuario pueda logearse. - Si
2. Un usuario se podrá logear dentro de la aplicación, si la cuenta existe previamente en la base de datos de la aplicación, con su email y contraseña. -Si
3. En caso de que exista un problema y el usuario no pueda logearse con su cuenta de usuario, el email y/o contraseña son incorrectos, la cuenta de usuario no existe, etc. Se mostrara un aviso, un pop-up, al usuario indicando que no se ha podido realizar el login. Este aviso es general y no entrará en detalles de por que no se ha podido realizar correctamente el login. - Si
4. Existe un opción en la pantalla principal de aplicación, aquella que aparece nada más realizar login en la aplicación (ver bocetos de la aplicación), que permite al usuario hacer log out de la aplicación Android.
5. El servidor cuenta con una interfaz para la creacion del usuario. - Si
7. Existe test automatizados que permite comprobar que el servidor responde correctamente a las peticiones de crear un usuario. - Si

### Crear calendario
1. Se dispone una GUI, en la aplicación Android, que muestra un calendario. - Si

### Crear evento calendario
1. Se dispone de una GUI, en la aplciación Android, en la que el usuario podrá crear un evento. - Si
2. Un evento dispondra de los siguientes campos: Mensaje del event, fecha del evento, hora del evento y un checkbox para cada día de la semana. - Si
3. El usuario podrá especificar que días de la semana se repetira ese evento. - Si
4. El servidor contará con una interfaz, a la cual se enviará los datos de un evento desde la aplicación. - Si
5. Tras la creación del evento esté quedará reflejado en la base de datos. - Si
6. Existen test automaitzados qeu comprueban que el servidor funciona correctamente para la creación del evento. - Si
### Visualizar evento calendario
### Visualizar evento
### Visualizar usuario cuenta