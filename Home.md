# Wiki del Joint Project: Hotel Las Palmeras

¡Bienvenido a la wiki del proyecto de aplicación web para el hotel Las Palmeras! Aquí encontrarás toda la documentación relacionada con el desarrollo, las características, y las decisiones de diseño de nuestra aplicación.


# Introducción

El Joint Project consiste en una aplicación web destinada a mejorar y automatizar labores de gestión y administración del hotel Las Palmeras. Dicho hotel consta de distintas necesidades, que serán descritas a lo largo de esta wiki, aportando la solución encontrada y su funcionamiento.

La aplicación web destinada para el hotel Las Palmeras consta de diversas funcionalidades, y dependiendo del tipo de empleado tendrá acceso a unas o a otras. En el siguiente diagrama podemos ver todas las funcionalidades planteadas, que deberán implementarse a lo largo del proceso de desarrollo.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/2d0d9e03-c090-458f-b6eb-306172a35716)

## Índice

- [Introducción](#introducción)
- [Tipos de usuario](#tipos-de-usuario)
  * [Personal de habitaciones](#personal-de-habitaciones)
  * [Personal de restaurante](#personal-de-restaurante)
  * [Personal de limpieza](#personal-de-limpieza)

- [Funcionalidades](#funcionalidades)
  * [Inicio de sesión](#inicio-de-sesión)

  * [Habitaciones](#habitaciones)
    * [Obtención de habitaciones disponibles](#obtención-de-habitaciones-disponibles)
    * [Realización de reserva de habitación](#realización-de-reserva-de-habitación)
    * [Obtención de reservas de habitaciones](#obtención-de-reservas-de-habitaciones)
    * [Realización del check-in y el check-out](#realización-del-check-in-y-el-check-out)

  * [Restaurante](#restaurante)
    * [Obtención de mesas disponibles](#obtención-de-mesas-disponibles)
    * [Reservar mesa en el restaurante](#reservar-mesa-en-el-restaurante)
    * [Obtener información sobre las reservas de mesas](#obtener-información-sobre-las-reservas-de-mesas)
    * [Añadir pedidos del restaurante](#añadir-pedidos-del-restaurante)
    * [Obtener pedidos realizados](#obtener-pedidos-realizados)

  * [Pagos](#pagos)
    * [Obtener pagos pendientes](#obtener-pagos-pendientes)
    * [Pagar un pago pendiente](#pagar-un-pago-pendiente)
    * [Añadir un pago pendiente](#añadir-un-pago-pendiente)
    * [Obtener los pagos realizados](#obtener-los-pagos-realizados)

  * [Limpieza](#limpieza)
    * [Limpieza pendiente](#limpieza-pendiente)
    * [Limpieza finalizada](#limpieza-finalizada)


# Tipos de usuario
## Personal de habitaciones

El personal de habitaciones puede realizar tareas relacionadas con las habitaciones (Obtener las habitaciones disponibles, realizar reservas, hacer check-ins y check-outs, etc). También puede realizar reservas de mesas del restaurante y obtener las mesas disponibles, así como realizar cobros, ver los cobros pendientes y los realizados.

* [Obtención de habitaciones disponibles](#obtención-de-habitaciones-disponibles)
* [Realización de reserva de habitación](#realización-de-reserva-de-habitación)
* [Obtención de reservas de habitaciones](#obtención-de-reservas-de-habitaciones)
* [Realización del check-in y el check-out](#realización-del-check-in-y-el-check-out)
* [Obtención de mesas disponibles](#obtención-de-mesas-disponibles)
* [Reservar mesa en el restaurante](#reservar-mesa-en-el-restaurante)
* [Obtener información sobre las reservas de mesas](#obtener-información-sobre-las-reservas-de-mesas)
* [Obtener pagos pendientes](#obtener-pagos-pendientes)
* [Pagar un pago pendiente](#pagar-un-pago-pendiente)
* [Añadir un pago pendiente](#añadir-un-pago-pendiente)
* [Obtener los pagos realizados](#obtener-los-pagos-realizados)


![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/627c4a7c-68e0-498d-936a-27a6aa06b605)

## Personal de restaurante

El personal de restaurante es el encargado de gestionar el servicio de restauración del hotel. Tienen las funciones de realizar reservas, obtener las mesas disponibles, añadir y consultar pedidos de los clientes y realizar pagos.


* [Obtención de mesas disponibles](#obtención-de-mesas-disponibles)
* [Reservar mesa en el restaurante](#reservar-mesa-en-el-restaurante)
* [Obtener información sobre las reservas de mesas](#obtener-información-sobre-las-reservas-de-mesas)
* [Obtener pedidos realizados](#obtener-pedidos-realizados)
* [Obtener pagos pendientes](#obtener-pagos-pendientes)
* [Pagar un pago pendiente](#pagar-un-pago-pendiente)
* [Añadir un pago pendiente](#añadir-un-pago-pendiente)
* [Obtener los pagos realizados](#obtener-los-pagos-realizados)

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/6baf4409-99a8-4475-9734-26c960d3edd3)
 

## Personal de limpieza

El personal de limpieza se encarga de limpiar las habitaciones del hotel y las instalaciones. Tienen acceso a la lista de habitaciones pendientes de limpiar y las habitaciones ya limpiadas.


* [Limpieza pendiente](#limpieza-pendiente)
* [Limpieza finalizada](#limpieza-finalizada)


![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/94e35185-b22c-4439-ad79-c0281ec7b24d)



# Funcionalidades

## Inicio de sesión

Para utilizar la aplicación web, es necesario que el usuario se identifique, introduciendo el correo y contraseñas asociados a su cuenta. Las cuentas de empleados solo podrán ser creadas por un administrador. En función del tipo de usuario con el que se inicie sesión, se tendrá acceso a unas funcionalidades u otras.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/b840cfd2-075d-45ab-a2c9-7d241ec5202c)

## Habitaciones

### Obtención de habitaciones disponibles

Esta función permite obtener todas las habitaciones disponibles para un rango de tiempo determinado, y especificando el tipo de habitación buscado. Para ello, debemos acceder al apartado de ``Habitaciones disponibles`` desde la ``homePage``. Aqui, deberemos seleccionar la fecha de entrada y de salida deseadas por el cliente, y seleccionar el tipo de habitación que este busca.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5dc691d6-641b-47a5-9a82-eb077be4a430)

Tras esto, se mostrarán todas las habitaciones que concuerdan con la búsqueda realizada.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5271c744-9d4d-4453-ad1b-86c634a680ec)



### Realización de reserva de habitación

Esta función permite reservar una determinada habitación para un cliente que la necesite. Para ello, deberemos obtener las habitaciones que cumplan con los requisitos aportados por el cliente, y deberemos seleccionar una de las habitaciones pulsando el botón ``Reservar``. Ahora se deberá rellenar el formulario con los datos necesarios, y se realizará la reserva.

<img width="1440" alt="CrearReservaHabitaciones" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/fdc0563e-c34a-4276-bc0f-ef596e8b1ea3">


### Obtención de reservas de habitaciones

Esta función permite obtener todas las reservas realizadas actualmente. Para ello deberemos ir al apartado de ``Habitaciones reservadas``, donde aparecerán todas las habitaciones que se encuentran reservadas.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/b521b758-cfb8-4272-bffb-2ca3479614c8)

Dándole a ``Ver detalles`` veremos los detalles específicos de dicha reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/efae979f-3240-48d2-bd28-2874c1d02c00)

Por otro lado, podremos cancelar la reserva pulsando en ``Cancelar``, y todas las reservas canceladas las veremos en el apartado de ``Reservas canceladas``.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/d32b2cd0-6dc8-4eb8-ab2a-741addbed9c2)

Estas reservas podremos volver a activarlas, y además podremos también acceder a toda la información que poseen.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/110f9dd7-76d7-4cac-a9a5-611758cb9625)

### Realización del check-in y el check-out

Esta función permite marcar como realizado el check-in y check-out de una reserva. Para ello deberemos obtener las reservas actuales, y acceder a la información de la reserva que nos interese. Allí, deberemos presionar el botón de check-in para marcarlo como realizado.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/d499b3a7-e293-4c93-85f7-df8e37a92709)

Además, podremos marcar como realizado el check-out (no está permitido realizar el check-out antes del check-in). Cuando se realiza el check-out, la reserva desaparece de la lista de reservas activas, y se marca automáticamente como pendiente de limpieza.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/fa2bc024-0be8-4f28-8d39-0ed90bd544a0)



## Restaurante

### Obtención de mesas disponibles

Esta función permite obtener las mesas del restaurante disponibles para reservar. Para ello, debemos acceder al apartado de ``Mesas disponibles``, dentro del apartado de ``Restaurante``. Aquí, deberemos elegir el día deseado, y el turno horario en el que se quiere reservar la mesa.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/d0debac6-8d99-4bba-81aa-6375d2aef629)

Tras seleccionar el día y hora, obtendremos todas las mesas disponibles y reservadas en ese momento.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/3b5550ac-50f8-46b9-aaad-d45abc4ee3a4)


### Reservar mesa en el restaurante

Esta función permite reservar una mesa en el restaurante para un cliente. Para ello, antes deberemos obtener todas las mesas disponibles, y allí clickar en el botón ``Reservar`` en la mesa que deseemos. Tras esto, deberemos rellenar un formulario con todos los datos necesarios para completar la reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5b48627e-31ae-4d41-8f6a-bb0348072e21)


### Obtener información sobre las reservas de mesas

Esta función permite obtener la información acerca de las reservas realizadas en el restaurante. Para ello, se debe acceder al apartado ``Mesas reservadas``, dentro del apartado de ``Restaurante``, y la aplicación nos mostrará todas las reservas realizadas.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/09aab664-e5ab-43f7-8a27-2b9f646d6b5e)

Ahora solo deberemos darle a ``Consultar reserva`` en la reserva que queramos consultar, y veremos toda la información sobre dicha reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/a57ac3f4-2132-4246-96d2-3344a086dbb9)


### Añadir pedidos del restaurante

Esta función permite añadir/registrar en la web los pedidos realizados en el restaurante. Para ello, deberemos acceder al apartado de ``Añadir pedido``, donde nos saldrán 2 opciones para añadir pedido.

<img width="1440" alt="AñadirPedidoRestaurante" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/6f88308b-f73b-481f-9a9e-fbd77369818f">


La primera opción es ``Añadir pedido a pagos pendientes del huesped`` es para que el pedido que se registra en la web, se le asigne a los pagos pendientes de el cliente en caso de que sea huésped del hotel, de forma que no sera necesario que que el cliente pague en el restaurante. 

<img width="1440" alt="AñadirPedidoCliente" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/3580cc23-f4fd-4220-8da3-de48bf02f875">


La segunda opción es ``Añadir pedido pagado en restaurante``, donde simplemente se añade el pedido sin estar asociado a ningún huésped, considerándose que se ha realizado el pago en el propio restaurante, esta es útil también para clientes que no sean huéspedes del hotel.

<img width="1440" alt="AñadirPedidoPagadoRestaurante" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/e43e87cb-0b7f-4441-9bc7-3f46f11eebdc">



### Obtener pedidos realizados

Esta función permite obtener los pedidos realizados en el restaurante. Para ello, deberemos acceder al apartado de ``Pedidos realizados``, donde nos saldrán todos los pedidos que han realizado los clientes.

<img width="1438" alt="PedidosRealizados" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/aa70bb36-09c8-4131-8f2b-ea6515bc7b4c">


Ahora deberemos seleccionar el pedido que queramos ver más en profundidad, y obtendremos todos los datos de dicho pedido.

<img width="1440" alt="DetallesPedidos" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/9b806534-6e03-4ebb-a464-7eac80d273b1">




## Pagos

 ### Obtener pagos pendientes

Esta función permite obtener los pagos pendientes de cada cliente. Para ello, deberemos acceder al apartado ``Pagos pendientes``, donde nos aparecerán todos los pagos pendientes de pagar.

<img width="1440" alt="PagosPendientes" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/c419b063-6597-4184-a8ca-b2725d2fa126">


Ahora deberemos seleccionar el cliente deseado para ver sus pagos pendientes.

<img width="1438" alt="PagoPedienteCliente" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/83295831-6a06-4bf2-9bb0-032b32564b30">



### Pagar un pago pendiente

Esta función permite marcar como pagado un pago pendiente. Para ello, deberemos acceder a todos los ``Pagos pendientes``, y allí seleccionar el pago que queramos marcar como pagado. Al marcarlo como pagado, el pago se elimina de la lista de pagos pendientes.

### Añadir un pago pendiente

Esta función permite añadir a un cliente un pago pendiente. Para ello, deberemos acceder al apartado de ``Añadir pago``, donde deberemos rellenar la información necesaria para poder añadirle a ese cliente dicho pago.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/da4409fd-4b15-4472-a7ac-794f897b5c6d)

Una vez introducidos los datos, solo deberemos confirmar el pago,

### Obtener los pagos realizados

Esta función permite obtener los pagos realizados de cada cliente. Para ello, deberemos acceder al apartado ``Pagos realizados``, donde nos aparecerán todos los pagos que ya se han pagado.

<img width="1440" alt="PagosRealizados" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/7aff8637-d0ce-4210-8b3f-7c615141d08e">



Ahora deberemos seleccionar el cliente deseado para ver sus pagos realizados.

<img width="1440" alt="PagosRealizadosDetalles" src="https://github.com/arnaums02/Joint-Project---Grup-B/assets/155188920/dec836a3-f121-4989-9617-737716b67028">



## Limpieza

### Limpieza pendiente

Esta función permite obtener todas las limpiezas pendientes, ordenadas por planta. Para ello, deberemos acceder al apartado de ``Limpieza pendiente`` y seleccionar el piso deseado, donde nos aparecerán todas las habitaciones por limpiar.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/870a2a32-cb4d-419e-b6e1-87027ec93dde)

Ahora podremos marcar una habitación como limpiada, desapareciendo de entre las pendientes de limpieza.


### Limpieza finalizada

Esta función permite obtener todas las limpiezas realizadas. Para ello deberemos acceder al apartado de ``Limpieza finalizada``, y seleccionar la planta deseada.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/a695ce37-7160-4968-aee1-b8d6c6da9fe1)

En caso de que queramos volver a marcar una habitación como pendiente de limpieza (porque se ha marcado por error, o porque se tiene que volver a limpiar o cualquier otro percance) solo deberemos pulsar el botón ``Marcar como pendiente``. La habitación volverá a marcarse como pendiente de limpieza.