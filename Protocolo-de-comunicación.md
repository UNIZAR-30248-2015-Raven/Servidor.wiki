# Protocolo de comunicación

## Aspectos básicos del protocolo

A la hora de realizar la comunicación entre la aplicación Android y el servidor se han optado por lo siguiente:

1. La comunicación se realizara sobre el protocolo HTTP.
2. El envió de datos se realizaran mediante JSON.
3. Las peticiones se harán a métodos POST.
4. El servidor podrá devolver uno de los siguientes código:

	1. 200: Todo ha ido bien.
	2. 400: Algunos de los campos del JSON enviado estan mal formados.
	3. 406: Algunos de los campos del JSON son nulos.


## Creación de usuario
Para la creación la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion POST a la dirección del servidor + '/createUser' con los datos del usuario en formato JSON en el cuerpo de la petición.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.
	3. 406: Hay algun campo nulo del servidor.

El JSON con la información cuenta con los siguientes campos:
```
{
	tlf: -String con el teléfono del usuario-,
	email: -String con el correo del usuario-,
	nombre: -String con el nombre del usuario-,
	apellido: -String con el apellido del usuario-,
	pass: -String con la contraseña codificada del usuario-,
	nacimiento: -fecha de nacimiento en ms del usuario-,
	info: -String con la información medica del usuario-,
	contacto: {
		nombre: -String con el nombre del contacto del usuario-,
		apellidos: -String con el apellido del contacto del usuario-,
		tlf: -String con el teléfono del usuario-
	}
}
```

Ejemplo de fichero JSON con la información para crear un usuario:

```
{
	tlf: "000000000",
	email: "test@test.com",
	nombre: "Doctor",
	apellido: "Who",
	pass: "asdfadfadsfadfad",
	nacimiento: -fecha de nacimeinto en ms desde 1980-,
	info: "The Doctor is a Time Lord from the planet of Gallifrey who travels through time and space",
	contacto: {
		nombre: "River",
		apellidos: "Song",
		tlf: "111111111"
	}
}
```

Esquema con el protocolo cliente servidor:
![](https://github.com/UNIZAR-30248-2015-Raven/Servidor/blob/master/doc/img/creacion_usuario.png?raw=true)