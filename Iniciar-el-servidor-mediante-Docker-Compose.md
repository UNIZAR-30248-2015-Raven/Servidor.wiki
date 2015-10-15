# Utilización de Docker para lanzar el servidor


## Instalación de Docker

Puedes ver al guia de instalación de Docker para los distintos O.S en los siguientes links:
1. [Mac OS X](https://docs.docker.com/installation/mac/)
2. [Windows] (https://docs.docker.com/installation/windows/)
3. [Ubuntu] (https://docs.docker.com/installation/ubuntulinux/)
4. [Debian] (https://docs.docker.com/installation/debian/)
5. [Fedora] (https://docs.docker.com/installation/fedora/)
6. [Arch] (https://docs.docker.com/installation/archlinux/)

## Iniciar el servidor
Para iniciar el servidor debes seguir los siguientes pasos:
1. Inicia una consola de Docker, en las guías de instalación hay una pequeña introducción de docker, para iniciarlo y usarlo.
2. Para iniciar el servidor, en la carpeta principal del servidor escribe el siguiente comando - el flag _-d_ hace que corra en segundo plano se puede omitir -, esta acción puede llevar cierto tiempo la primera vez que se realiza (puesto que tiene que descargar todo la maquina virtual y mongoDB, alrededor de 1GB):

```
$> docker-compose up -d
```

3. Comprueba la ip de Docker mediante el siguiente comando:

```
$> docker-machine ip default
```

4. En los ficheros de configuración de la APP móvil remplaza la ip del servidor por la devuelta por el comando anterior (e.g.: 192.168.99.100) y el puerto por el 8080

## Pasar test
Si se quiere comprobar que el servidor funciona correctamente pueden pasarse los test que comprueba el correcto funcionamiento del servidor ejecutar el siguiente comando:

```
$> docker-compose run server npm test
```

## Parar el servidor
Si se inicia el servidor con la opción _-d_ ejecutar el siguiente comando para detenerlo:

```
$> docker-compose stop
```

## Errores comunes en docker
1. Al intentar ejecutar el docker, se queda esperando la descarga: Esto ocurre por que demasiados usuarios están intentado obtener la misma imagen a la vez, sólo queda esperar, o matar el proceso e intentarlo más tarde.