# getDatosHotel(Date fecha)
Devuelve devuelve id, ciudad, tipo de habitaciones, nota feedback, regimen de comidas, ocupación y (política del hotel, para próximo sprint).

***

# setPrecio(id_hotel, tipo_habitacion, fecha, precio)
Inserta el precio en la base de datos, no devuelve nada.

*TErminado--> Está en dao/Precio_Habitacion

***

# DatosPrecios: get(idPeticion)
Devuelve todas la filas con idPeticion de la tabla DatosPrecios.

***

# DatosPrecios: cambiaEstado(id)
Cambia el valor del estado de del id correspondiente de la tabla DatosPrecios, no devuelve nada.

***

# Peticion: add(ciudad, fechaIN, fechaOUT, tipo_habitacion, estado)
Inserta en la tabla Peticion, devuelve el id del elemento insertado.
(Ya está hecho)

***

# Peticion:  cambiaEstado(id)
Cambia el valor del estado de del id correspondiente de la tabla Peticion, no devuelve nada.
(Ya está hecho)

***

# Peticion: get()
Devuelve todas las peticiones de la tabla Peticion.
(Ya está hecho)






