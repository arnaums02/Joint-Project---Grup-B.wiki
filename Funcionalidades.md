# Introducción

La aplicación web destinada para el hotel Las Palmeras consta de diversas funcionalidades, y dependiendo del tipo de empleado tendrá acceso a unas o a otras. En el siguiente diagrama podemos ver todas las funcionalidades planteadas, que deberán implementarse a lo largo del proceso de desarrollo.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/2d0d9e03-c090-458f-b6eb-306172a35716)

## Índice

- [Introducción](#introducción)
- [Tipos de usuario](#tipos-de-usuario)
  * [Personal de habitaciones](#personal-de-habitaciones)
- [Funcionalidades](#funcionalidades)
  * [Inicio de sesión](#inicio-de-sesión)
  * [Habitaciones](#habitaciones)
    * [Obtención de habitaciones disponibles](#obtención-de-habitaciones-disponibles)
    * [Realización de reserva de habitación](#realización-de-reserva-de-habitación)
  * [Restaurante](#restaurante)
    * [Obtención de mesas disponibles](#obtención-de-mesas-disponibles)
    * [Reservar mesa en el restaurante](#reservar-mesa-en-el-restaurante)
    * [Obtener información sobre las reservas de mesas](#obtener-información-sobre-las-reservas-de-mesas)
    * [Obtener pedidos realizados](#obtener-pedidos-realizados)
  * [Pagos](#pagos)
    * [Obtener pagos pendientes](#obtener-pagos-pendientes)
    * [Pagar un pago pendiente](#pagar-un-pago-pendiente)
    * [Añadir un pago pendiente](#añadir-un-pago-pendiente)
    * [Obtener los pagos realizados](#obtener-los-pagos-realizados)


# Tipos de usuario
## [Personal de habitaciones](https://github.com/arnaums02/Joint-Project---Grup-B/wiki/Personal-de-habitaciones)

El personal de habitaciones puede realizar tareas relacionadas con las habitaciones (Obtener las habitaciones disponibles, realizar reservas, hacer check-ins y check-outs, etc). También puede realizar reservas de mesas del restaurante y obtener las mesas disponibles, así como realizar cobros, ver los cobros pendientes y los realizados.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/627c4a7c-68e0-498d-936a-27a6aa06b605)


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

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/4e7acab1-7757-4520-8181-9311f11648c8)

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





### Obtener pedidos realizados

Esta función permite obtener los pedidos realizados en el restaurante. Para ello, deberemos acceder al apartado de ``Pedidos realizados``, donde nos saldrán todos los pedidos que han realizado los clientes.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/a6d03f0c-0e87-408b-a5e5-4c86db7d2838)

Ahora deberemos seleccionar el pedido que queramos ver más en profundidad, y obtendremos todos los datos de dicho pedido.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/8aed0257-8cc6-407b-bb27-34fb218c8ecd)



## Pagos

 ### Obtener pagos pendientes

Esta función permite obtener los pagos pendientes de cada cliente. Para ello, deberemos acceder al apartado ``Pagos pendientes``, donde nos aparecerán todos los pagos pendientes de pagar.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/bd49df8f-ebc7-4f9e-8131-1923563aca44)

Ahora deberemos seleccionar el cliente deseado para ver sus pagos pendientes.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/ffbcf75b-a426-4329-80aa-3d22f1a245d6)


### Pagar un pago pendiente

Esta función permite marcar como pagado un pago pendiente. Para ello, deberemos acceder a todos los ``Pagos pendientes``, y allí seleccionar el pago que queramos marcar como pagado. Al marcarlo como pagado, el pago se elimina de la lista de pagos pendientes.

### Añadir un pago pendiente

Esta función permite añadir a un cliente un pago pendiente. Para ello, deberemos acceder al apartado de ``Añadir pago``, donde deberemos rellenar la información necesaria para poder añadirle a ese cliente dicho pago.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/da4409fd-4b15-4472-a7ac-794f897b5c6d)

Una vez introducidos los datos, solo deberemos confirmar el pago,

### Obtener los pagos realizados

Esta función permite obtener los pagos realizados de cada cliente. Para ello, deberemos acceder al apartado ``Pagos realizados``, donde nos aparecerán todos los pagos que ya se han pagado.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/fcc4af54-2581-487f-a038-7d112268a312)


Ahora deberemos seleccionar el cliente deseado para ver sus pagos realizados.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/0c6d8e1b-7fdd-415c-92e4-1b216a29fe84)


