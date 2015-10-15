# Inicio del servidor mediante NPM

## Requisitos
Para poder ejecutar el servidor mediante NPM hay que tener instalado los siguientes elementos:

1. [Node.js](https://nodejs.org/en/)

2. [MongoDB](https://www.mongodb.org)

## Ejecución del servidor mediante NPM
Para ejecutar el servidor mediante NPM realizar los siguientes pasos:

1.- Instalar las dependencias del servidor:
```
$> npm install
```
2.- Modificar el archivo _./conf/conf.json_ con el puerto del servidor y la url y puerto de la base de datos para poder realizar su conexión.

3.- Ejecutar los test para comprobar que todo funciona correctamente:
```
$> npm test
```

4.- Ejecutar el servidor - el servidor no muestra ninguna notificación por pantalla de que esta en funcionamiento -:
```
$> node app.js
```

 5.- Una vez se ha finalizado el trabajo con el servidor, parar su ejecución con _Control + C_