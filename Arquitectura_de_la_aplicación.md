# Arquitectura de la aplicación

## Diagrama de despliegue

Se ha optado por el siguiente diagrama de despliegue debido a que presenta los siguientes puntos fuertes:

1. Se trata de una aplicación, que hablando de manera general, sigue una estructura de cliente-servidor.
2. Se ha intentado dividir el despliegue en distintos elementos físicos con el fin de mejorar la escalabilidad general de la aplicación, por lo tanto se decidio desplegar en distintos equipos físicos el servidor y la base de datos.
3. La aplicación android se encontrará en el dispositivo de cada uno de los usuarios.
4. Se ha intentado conseguir que los componentes del servidor esten lo más desacoplados posibles de forma que, en caso de ser necesario, estos puedan ser desplegados en distintos servidores físicos en los cuales permitiendo mejorar la escalabilidad del servidor.

## Diagrama de componentes

### Servidor

Se ha optado por ese diagrama de compomentes debido a las siguientes razones:

1. La configuración de la aplicación se mantiene en unico fichero - app.js - de manera que sufra los menores cambios posibles a lo largo del desarrollo, y en caso de que los sufra, sea facil su modificación y no se vea afectado por el resto de la aplicación.
2. Los controladores están separados según su naturaleza, usuario o eventos en el primer sprint, de manera que cada uno de los elementos tenga acotados su rango de acción y evitar la creación de grandes ficheros como muchos elementos juntos. Además de esta forma se consigue que la aplicación sea más fácil de mantener, y en caso necesario, es más escalable, puesto que cada controlador se puede poner en distintos servidores sin que suponga ningún problema. Además como el enrutamiento se realiza a través de app.js, y este esta separado el despliegue del servidor en distintos servidores físicos sería más sencillo que mantenerlo todo únido en un único servidor.
3. La conexión con la base de datos se hace atraves de eventsModel.js y usersModel.js, de manera que se consigue desacoplar la interfaz y lógica de la aplicación - controladores - y la conexión con la base de datos.
4. Aquellos métodos o elementos que podrían utilizarse entre varios elementos del servidor - controladores o modelos - están incluidos en util.
5. Se ha intentado conseguir que los ficheros y paquetes - carpetas - esten lo más desacoplado entre ellos, de manera a que la modificaicón de un elemento, siempre y cuando cumpla especificación y funcione correctamente, no afecte al resto de elementos.
6. Se ha intentado conseguir una aplicación mantenible, con capacidad para escalar, facilidad de despliegue y la menor deuda técnica posible.

### Cliente