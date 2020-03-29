# getDatosRM()
Devuelve un List&#60;Properties&#62;, cada Properties tiene los siguientes campos:

-id : int // Del hotel <br>
-ciudad : String  <br>
-nota : double <br>
-ocupacion : Map<Date,Double> <br>

Cada ocupación viene dada en porcentaje (ej: [2020-02-01,0.25] -> el hotel tiene tiene ocupado un cuarto de sus habitaciones ese día). Esta hecho para que se os de la ocupación desde el día actual hasta dentro de un año
pero se puede modificar para que os de un intervalo más corto (que es recomendable pues el método con 365 días tarda bastante)

-habitaciones : List&#60;Properties&#62; <br>

Cada una de estas Properties a su vez tendrán los siguientes campos: <br>
     --id: int // Del tipo de habitación <br>
     --nombre_tipo: String <br>
     --num_disponibles: int // Esto sería su capacidad de ese tipo <br>
	 	
OBSERVACIONES <br>						 
-Lo de política de hotel lo dejaremos para más adelante <br>
-Os damos los tipos de cada atributo del Properties porque para cogerlos vais a ir teniendo que hacer casts pues
el método get os devuelve un Object. Por ejemplo:

```java
  HotelDAO dao = new HotelDAO();
  Properties p = dao.getDatosRM().get(0);
  Map<Date,Double> ocupacion =  (Map<Date,Double>) p.get("ocupacion");
```
*Terminado--> Está en dao/HotelDAO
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





