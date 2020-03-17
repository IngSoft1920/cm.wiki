# getDatosHotel(fecha)
Devuelve devuelve id, ciudad, tipo de habitaciones, nota feedback, regimen de comidas, ocupación y (política del hotel, para próximo sprint).

***

# setPrecio(id_hotel, tipo_habitacion, fecha, precio)
Inserta el precio en la base de datos, no devuelve nada.

*Terminado--> Está en dao/Precio_HabitacionDAO

***

# DatosPrecios: get(idPeticion)
Devuelve todas la filas con idPeticion de la tabla DatosPrecios.

*Terminado--> Está en dao/DatosPrecioDAO


***

# DatosPrecios: cambiaEstado(id)
Cambia el valor del estado de del id correspondiente de la tabla DatosPrecios, no devuelve nada.

*Terminado--> Está en dao/DatosPrecioDAO

***

# Peticion: add(ciudad, fechaIN, fechaOUT, tipo_habitacion, estado)
Inserta en la tabla Peticion, devuelve el id del elemento insertado.

*Terminado--> Está en dao/PeticionDAO

***

# Peticion:  cambiaEstado(id)
Cambia el valor del estado de del id correspondiente de la tabla Peticion, no devuelve nada.

*Terminado--> Está en dao/PeticionDAO

***

# Peticion: getPeticiones()
Devuelve todas las peticiones de la tabla Peticion.

*Terminado--> Está en dao/PeticionDAO





