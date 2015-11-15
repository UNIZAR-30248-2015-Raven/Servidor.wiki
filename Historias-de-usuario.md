# Historias de usuario / requisitos
## Primer Sprint
### Crear usuario cuenta
El usuario es capaz de crear una cuenta de usuario en la aplicación:

1. Se dispone de una GUI, en la aplicación Android, diseñada para la creación de cuenta de usuario. - Si
2. La cuenta de usuario tendrá los siguientes campos de usuario: número de teléfono, email, contraseña, nombre, apellido, información del usuario, lugar de residencia, fecha de nacimiento, nombre de una persona de contacto, apellido de una persona de contacto, teléfono de una persona de contacto. - Si
3. Se cuenta con un documento en la base de datos que refleja todos los campos asociados a una cuenta de usuairo (apartado 2). - Si
4. Tras la creación de una cuenta de usuario está se vera reflejada en la base de datos. - Si
5. El servidor debe contar con una interfaz, petición POST, cuyo cuerpo es un JSON que contiene la información de esa cuenta de usuario (apartado 2). - Si
6. Existe test automatizados que permite comprobar que el servidor responde correctamente a las peticiones de crear un usuario. - Si
7. En caso de que el usuario introduzca datos erróneos o tenga campos vacíos, se le mostrar al usuario un aviso indicando que los datos introducidos son erróneos, este mensaje tiene carácter general. - Si

### Log in / log out
El usuario es capaz de logearse y salir de una cuenta de usuario dentro de la aplicación:

1. Se dispone de una GUI, en la aplicación Android, para que el usuario pueda logearse. - Si
2. Un usuario se podrá logear dentro de la aplicación, si la cuenta existe previamente en la base de datos de la aplicación, con su email y contraseña. -Si
3. En caso de que exista un problema y el usuario no pueda logearse con su cuenta de usuario, el email y/o contraseña son incorrectos, la cuenta de usuario no existe, etc. Se mostrara un aviso, un pop-up, al usuario indicando que no se ha podido realizar el login. Este aviso es general y no entrará en detalles de por que no se ha podido realizar correctamente el login. - Si
4. Existe un opción en la pantalla principal de aplicación, aquella que aparece nada más realizar login en la aplicación (ver bocetos de la aplicación), que permite al usuario hacer log out de la aplicación Android.
5. El servidor cuenta con una interfaz, petición POST, cuyo cuerpo es un JSON que contiene el correo electrónico y la contraseña del usuario, que permite comprobar el email y la contraseña enviadas con la base de datos. - Si
6. El servidor devuelve un código 200 si la petición post del punto 5 es correcta, el email y la contraseña coincide con los almacenados en la base de datos, y un código 400 en caso contrario y/o que exista algún tipo de problemas en la petición. - Si
7. Existe test automatizados que permite comprobar que el servidor responde correctamente a las peticiones de crear un usuario. - Si

### Crear calendario
La aplicación dispondrá de un calendario:

1. Se dispone una GUI, en la aplicación Android, que muestra un calendario. -

### Crear evento calendario
