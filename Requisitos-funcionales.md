* Planificación de rutas
> El sistema le mostrará al usuario todas las posibles rutas que pueda realizar.
De todas las rutas que mostramos el usuario tendrá que seleccionar una y seguido de esto, se le mostrarán todos los negocios disponibles dentro de esa ruta. 
De esta manera el usuario puede organizar su propia planificación con la ruta que desee seguir, los lugares que quiera visitar, restaurantes donde quiera comer y hostales donde dormir.
Posteriormente, en esa ruta planificada entrará en accion el requisito funcional "Mostrar negocios de las rutas".
* Mostrar listado negocios
> El sistema proporciona un listado con los negocios que se encuentren en la ruta previamente añadidos de utilidad (restaurantes, hoteles...) 
Se podrán mostrar en la vista del mapa y en listado
Búsqueda por tipo de negocio o por el nombre
Uno de los aspectos que no debe realizar nuestro sistema es, mostrar más allá de lo seleccionado, es decir, no mostrar negocios disponibles fuera de la ruta seleccionada. 

* Mostrar información sobre los negocios de las rutas
> El sistema deberá proporcionar al usuario la información del negocio seleccionado. 
Una vez esté seleccionada uno de los negocios, el sistema accederá a la base de datos de los negocios disponibles en dicha ruta y proporcionará al cliente la información necesaria del negocio seleccionado. 
En caso de que uno de los negocios no esté disponible ese día, se mostrará por pantalla el aviso de indisponibilidad del negocio dicho día.
Cada negocio tendrá que indicar la dirección exacta, servicios y teléfono de contacto y otras opcionales dependiendo el tipo de negocio, por ejemplo un restaurante la carta o un hotel los precios por habitación

* Responder a los comentarios:
> El sistema nos permitirá realizar reservas en los negocios disponibles que se encuentran en la ruta elegida, una vez elegida la ruta, el usuario puede ver los negocios disponibles de esa ruta y tendrá la opción de realizar una petición de reserva en un negocio a una hora y fecha concretas, una vez realizada, esa petición llegará al responsable del negocio el cual podrá aceptar o rechazar esa petición.
Si la petición es aceptada se almacena la reserva y se dejará de mostrar por pantalla el hueco libre que habia para reservar a esa hora y fecha, ya que ha sido ocupado.
Si la petición es rechazada, se le indicará al usuario de que se ha podido realizar la reserva.
 

* Añadir, borrar, editar sobre negocios con su información más importante
>El sistema deberá permitirle a los dueños añadir, borrar o editar un negocio. En el primer caso, el sistema solicitará al usuario que introduzca los datos referentes al nuevo negocio a añadir. En el caso de que se desee borrar o editar un negocio se le pedirá al usuario que introduzca los datos que identifican al mismo para, posteriormente, realizar la acción pertinente. Si los datos introducidos son incorrectos se indicará al usuario que el negocio no existe en el sistema.

* Numero de peregrinos que están satisfechos con los diferentes servicios.
> El sistema ha de mostrar  los dueños de Pilgrimfy un numero en base a las estrellas que den a la aplicación. Ese numero solo incrementara cuando las estrellas sean entre 4 y 5. 

* Supuesto: suponemos que el negocio no necesita hacer las reservas en una primera versión (Duda)