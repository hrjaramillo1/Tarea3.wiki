# Realizar el método de autentificación y encriptación  

## Ubicación del proyecto WS

[Ws](https://github.com/hrjaramillo1/holamundoWS)

## Ubicación del proyecto Cliente WS

[Cliente Ws](https://github.com/hrjaramillo1/clienteholamundoWS)

# Autentificación

Para la autenficación lo primero que hay que hacer es en nuestro servicio WS tenemos que crear una operación de servicio web

![](https://github.com/hrjaramillo1/holamundoWS/blob/1b18386bf6e9f9978ecd978957b0c42114c8748e/Captura%20de%20pantalla%20(75).png)

y Realizamos la operación necesaria para que los datos que nos lleguen sean verificados si son los correctos

![](https://github.com/hrjaramillo1/holamundoWS/blob/1b18386bf6e9f9978ecd978957b0c42114c8748e/Captura%20de%20pantalla%20(76).png)

Ahora en el cliente WS lo que tenemos que crear un servicio web

![](https://github.com/hrjaramillo1/clienteholamundoWS/blob/95c87964e6cec747ec1d4808fa9d980df0e7e2b1/Captura%20de%20pantalla%20(77).png)

Y en nuestra clase de control creamos un método donde se va a enviar los datos a nuestro servicio y si nos devuelve el valor correcto nos deja entrar al sistema a la vista creada para el usuario

![](https://github.com/hrjaramillo1/clienteholamundoWS/blob/95c87964e6cec747ec1d4808fa9d980df0e7e2b1/Captura%20de%20pantalla%20(78).png)

Ahora en la pagina principal vamos a capturar los valores de usuario y contraseña con un botón de ingreso

![](https://github.com/hrjaramillo1/clienteholamundoWS/blob/95c87964e6cec747ec1d4808fa9d980df0e7e2b1/Captura%20de%20pantalla%20(79).png)

Y en la parte de la vista de cliente se aumenta un botón de Cerrado de sesión 

![](https://github.com/hrjaramillo1/clienteholamundoWS/blob/95c87964e6cec747ec1d4808fa9d980df0e7e2b1/Captura%20de%20pantalla%20(80).png)

# Encriptación

Para la encriptación es necesario agregar la libreria commons-codec ya sea en el cliente como en el servicio

![](https://github.com/hrjaramillo1/holamundoWS/blob/f0d7da27c350a3794d433de386019ced04cb8fbf/Captura%20de%20pantalla%20(81).png)

Una vez agregada la libreria podemos hacer uso para la encripcacion ahora crearemos una clase de desencriptación en el servicio