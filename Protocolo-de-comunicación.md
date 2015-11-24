# Protocolo de comunicación
## Primer Sprint

### Aspectos básicos del protocolo

A la hora de realizar la comunicación entre la aplicación Android y el servidor se han optado por lo siguiente:

1. La comunicación se realizara sobre el protocolo HTTP.
2. El envió de datos se realizaran mediante JSON.
3. El servidor podrá devolverá códigos HTTP acompañados de un JSON, opcional, al cliente. 

### Creación de usuario
Para la creación de un usuario en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion POST a la dirección del servidor + '/createUser' con los datos del usuario en formato JSON en el cuerpo de la petición.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.
	
El JSON con la información cuenta con los siguientes campos:

```JSON
{
	tlf: <Teléfono del usuario>,
	email: <Correo del usuario>,
	nombre: <Nombre del usuario>,
	apellido: <Apellido del usuario>,
	pass: <Contraseña codificada del usuario>,
	nacimiento: <Fecha de nacimiento en ms del usuario>,
	info: <Información medica del usuario>,
	contactoNombre: <Nombre del contacto del usuario>,
	contactoApellidos: <Apellido del contacto del usuario>,
	contactoTelefono: <Teléfono del usuario>
}
```

URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/createUser
```

### Login del usuario
Para el login de un usuario en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion POST a la dirección del servidor + '/loginUser' con los datos del usuario en formato JSON en el cuerpo de la petición.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.
	
El JSON con la información cuenta con los siguientes campos:

```JSON
{
	email: <Correo del usuario>,
	pass: <Contraseña codificada del usuario>
}
```

URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/loginUser
```

### Buscar a un usuario
Para la busqueda de un usuario en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion GET a la dirección del servidor + '/findUser' + email del usuario.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.

URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/findUser/$email
```

### Crear evento

Para la creación de un evento en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion POST a la dirección del servidor + '/createEvent' con los datos del usuario en formato JSON en el cuerpo de la petición.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.
	
El JSON con la información cuenta con los siguientes campos:

```JSON
{
	texto: <Texto del evento>,
	day: <Día del evento>,
	hour: <Hora del evento>,
	periodicidad: <Periodicidad del evento>,
	email: <Email del usuario que ha creado el evento>
}
```


URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/createEvent
```

### Buscar los evento de un usuario
Para la busqueda de los eventos de un usuario en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion GET a la dirección del servidor + '/getEvents' + email del usuario.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.

URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/getEvents/$email
```

### Buscar un evento
Para la busqueda el evento de un usuario en la aplicación móvil deberá realizar los siguientes pasos:

1. Enviar una peticion GET a la dirección del servidor + '/getEvent' + id del evento.
2. Esperar la respuesta del servidor que podrá ser alguna de las siguientes:

	1. 200: El usario ha sido creado correctamente.
	2. 400: Alguno de los campos no es correcto.

URL actual de login:

```
http://www.raven-sirbargus.rhcloud.com/getEvent/$id_evento
```
