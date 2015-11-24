# Arquitectura de la aplicación

## Diagrama de despliegue

Se ha optado por el siguiente diagrama de despliegue debido a que presenta los siguientes puntos fuertes:

1. Se trata de una aplicación que sigue una estructura de cliente-servidor.
2. Se ha separado el servidor y la base de datos en dos máquinas diferentes con el fin de conseguir una mayor escalabilidad.
3. El tener un único servidor permite la centralización de los recursos, y que en una primera instacia, consiguiendo que la integración sea sencilla.
4. Facilidad de mantenimiento e integración de todos los servicios.
5. Puede escalar facilmente al poder aumentar el número de servidores.
6. Es facil conseguir toleracia a fallos.
7. Es un estructura conocida por todos los desarrolladores de la aplicación.

## Diagrama de componentes

### Servidor

Se ha optado por ese diagrama de compomentes debido a las siguientes razones:

1. La configuración de la aplicación se mantiene en único componente - app.js - de manera que sufra los menores cambios posibles a lo largo del desarrollo, y en caso de que los sufra, sea facil su modificación y no se vea afectado por el resto de la aplicación.
2. Los controladores están separados según su naturaleza, usuario o eventos en el primer sprint, de manera que cada uno de los elementos tenga acotados su rango de acción y evitar el desarrollo de grandes componentes que aglutinan muchas servicios, dificultando el mantenimiento del código. 
3. Escalabilidad: puesto que cada controlador se puede poner en distintos servidores sin que suponga ningún problema. 
3. La conexión con la base de datos se hace atraves de eventsModel.js y usersModel.js, de manera que se consigue desacoplar la interfaz y lógica de la aplicación - controladores - y la conexión con la base de datos.
4. Aquellos métodos o elementos que podrían utilizarse entre varios elementos del servidor - controladores o modelos - están incluidos en util.
5. Se ha intentado conseguir que los componentes esten lo más desacoplado entre ellos, de manera a que la modificaicón de un elemento, siempre y cuando cumpla especificación y funcione correctamente, no afecte al resto de elementos.
6. Se ha intentado conseguir una aplicación mantenible, con capacidad para escalar, facilidad de despliegue y la menor deuda técnica posible.
7. Permite mantener la aplicación sencilla facilitando su futuro desarrollado, y que nuevos desarrolladores se puedan unir posteriormente al proyecto sin grandes complicaciones. 

### Cliente