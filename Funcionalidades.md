# Introducción

La aplicación web destinada para el hotel Las Palmeras consta de diversas funcionalidades, y dependiendo del tipo de empleado tendrá acceso a unas o a otras. En el siguiente diagrama podemos ver todas las funcionalidades planteadas, que deberán implementarse a lo largo del proceso de desarrollo.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/2d0d9e03-c090-458f-b6eb-306172a35716)

## Índice

- [Introducción](#introducción)
- [Tipos de usuario](#tipos-de-usuario)
  * [Personal de habitaciones](#personal-de-habitaciones)
- [Funcionalidades](#funcionalidades)
  * [Inicio de sesión](#inicio-de-sesión)
  * [Obtención de habitaciones disponibles](#obtención-de-habitaciones-disponibles)
  * [Realización de reserva de habitación](#realización-de-reserva-de-habitación)
  * [Obtención de mesas disponibles](#obtención-de-mesas-disponibles)
  * [Reservar mesa en el restaurante](#reservar-mesa-en-el-restaurante)
  * [Obtener información sobre las reservas de mesas](#obtener-información-sobre-las-reservas-de-mesas)


# Tipos de usuario
## [Personal de habitaciones](https://github.com/arnaums02/Joint-Project---Grup-B/wiki/Personal-de-habitaciones)

El personal de habitaciones puede realizar tareas relacionadas con las habitaciones (Obtener las habitaciones disponibles, realizar reservas, hacer check-ins y check-outs, etc). También puede realizar reservas de mesas del restaurante y obtener las mesas disponibles, así como realizar cobros, ver los cobros pendientes y los realizados.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/627c4a7c-68e0-498d-936a-27a6aa06b605)


# Funcionalidades

## Inicio de sesión

Para utilizar la aplicación web, es necesario que el usuario se identifique, introduciendo el correo y contraseñas asociados a su cuenta. Las cuentas de empleados solo podrán ser creadas por un administrador. En función del tipo de usuario con el que se inicie sesión, se tendrá acceso a unas funcionalidades u otras.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/b840cfd2-075d-45ab-a2c9-7d241ec5202c)


## Obtención de habitaciones disponibles

Esta función permite obtener todas las habitaciones disponibles para un rango de tiempo determinado, y especificando el tipo de habitación buscado. Para ello, debemos acceder al apartado de ``Habitaciones disponibles`` desde la ``homePage``. Aqui, deberemos seleccionar la fecha de entrada y de salida deseadas por el cliente, y seleccionar el tipo de habitación que este busca.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5dc691d6-641b-47a5-9a82-eb077be4a430)

Tras esto, se mostrarán todas las habitaciones que concuerdan con la búsqueda realizada.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5271c744-9d4d-4453-ad1b-86c634a680ec)



## Realización de reserva de habitación

Esta función permite reservar una determinada habitación para un cliente que la necesite. Para ello, deberemos obtener las habitaciones que cumplan con los requisitos aportados por el cliente, y deberemos seleccionar una de las habitaciones pulsando el botón ``Reservar``. Ahora se deberá rellenar el formulario con los datos necesarios, y se realizará la reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/4e7acab1-7757-4520-8181-9311f11648c8)


## Obtención de mesas disponibles

Esta función permite obtener las mesas del restaurante disponibles para reservar. Para ello, debemos acceder al apartado de ``Mesas disponibles``, dentro del apartado de ``Restaurante``. Aquí, deberemos elegir el día deseado, y el turno horario en el que se quiere reservar la mesa.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/d0debac6-8d99-4bba-81aa-6375d2aef629)

Tras seleccionar el día y hora, obtendremos todas las mesas disponibles y reservadas en ese momento.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/3b5550ac-50f8-46b9-aaad-d45abc4ee3a4)


## Reservar mesa en el restaurante

Esta función permite reservar una mesa en el restaurante para un cliente. Para ello, antes deberemos obtener todas las mesas disponibles, y allí clickar en el botón ``Reservar`` en la mesa que deseemos. Tras esto, deberemos rellenar un formulario con todos los datos necesarios para completar la reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/5b48627e-31ae-4d41-8f6a-bb0348072e21)


## Obtener información sobre las reservas de mesas

Esta función permite obtener la información acerca de las reservas realizadas en el restaurante. Para ello, se debe acceder al apartado ``Mesas reservadas``, dentro del apartado de ``Restaurante``, y la aplicación nos mostrará todas las reservas realizadas.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/09aab664-e5ab-43f7-8a27-2b9f646d6b5e)

Ahora solo deberemos darle a ``Consultar reserva`` en la reserva que queramos consultar, y veremos toda la información sobre dicha reserva.

![image](https://github.com/arnaums02/Joint-Project---Grup-B/assets/114426285/a57ac3f4-2132-4246-96d2-3344a086dbb9)

