
## Cliente asociado a una reserva
### http://piedrafita.ls.fi.upm.es:7000/reserva/getCliente/7 (GET)

El formato de la url es /reserva/getCliente/{reserva_id}

### Enviamos:
``` Java
{
  "cliente_id" : 7,
  "nombre" : "Guillermo",
  "apellidos" : "Muñoz",
  "DNI" : "12345678l",
  "email" : "yo@hotmai.com",
  "password" : "contraseña",
  "nacionalidad" : "España",
  "telefono" : "674672792"
}
```
### API funcionando, hecha por Guillermo Muñoz

# Enviar ausencia a cm
### http://piedrafita.ls.fi.upm.es:7000/ausencia (POST)
Nos tenéis que enviar lo siguiente:
```javascript
{
  "ausencia_id" : 21,
  “motivo” : “vacaciones”,   //Siempre será “vacaciones” o bien “baja”
  “fecha_inicio” : “2020-03-01”,
  “fecha_fin” : “2020-03-08”,
  “empleado_id” : 21
}
```
### API hecha, por Julio Castro

## Cliente asociado a una reserva
### http://piedrafita.ls.fi.upm.es:7000/clientes (GET)

El formato de la url es /clientes

### Enviamos:
```javascript
[{"id":1,"nombre":"Juan"},
{"id":2,"nombre":"Alfonso"},
{"id":3,"nombre":"gorka"},
{"id":4,"nombre":"luis"}]
```

### API funcionando, hecha por Jacobo

# Enviar a cm un cliente (registro)
### http://piedrafita.ls.fi.upm.es:7000/cliente  (POST)

Este es el formato que tenéis que enviarnos:
```javascript
{
  "nombre" : "Juan",
  "apellidos" : "Rodríguez López",
  "DNI" : "51265703F",
  "email" : "juan@gmail.com",
  “telefono” : “1234567”,
  “nacionalidad” : “España”,
  "password" : "patata"
}
```
Si no ha habido problemas, os responderemos con el id generado para dicho cliente, con este formato:
```javascript
{
  "id":21
}
```
### API funcionando, hecha por Julio Castro

# Hacer login
### http://piedrafita.ls.fi.upm.es:7000/cliente/login  (POST)
Este es el formato que tenéis que enviarnos:
```javascript
{
  "email" : "juan@gmail.com",
  "password" : "patata"
}
```
Si no han habido problemas, entonces os responderemos con la info del cliente:
```javascript
{
  “id” : 32,
  "nombre" : "Juan",
  "apellidos" : "Rodríguez López",
  "DNI" : "51265703F",
  "email" : "juan@gmail.com",
  “telefono” : “1234567”,
  “nacionalidad” : “España”,
  "password" : "patata"
}
```
### API funcionando, hecha por Julio Castro

# Recibir de cm todos los hoteles
### http://piedrafita.ls.fi.upm.es:7000/hotel/ge  (GET)

Los enviaremos en el siguiente formato:
```javascript
[
 {
  "id" : 1,
  "nombre" : "Sol Creciente",
  "descripcion" : "Calurosa experiencia",
  "estrellas" : 4,
  "continente" : "Europa",
  "pais" : "España",
  "ciudad" : "Madrid",
  "direccion" : "Calle Gran Vía,21",
  “categorias” : [
     {“id” : 1 , “nombre” : “pet-friendly” },
     {“id” : 2 , “nombre” : “adult-only”}
    ]
 },
 {
  "id" : 2,
  "nombre" : "Noche Creciente",
  "descripcion" : "No tan calurosa experiencia",
  "estrellas" : 3,
  "continente" : "Europa",
  "pais" : "España",
  "ciudad" : "Madrid",
  "direccion" : "Calle Sol,1",
  “categorias” : [ ]
 }
]
```
### API funcionando, hecha por Julio Castro

# Recibir de cm los hoteles con habitaciones disponibles entre dos fechas
### http://piedrafita.ls.fi.upm.es:7000/hotel/disponibles?fecha_inicio=2020-02-10&fecha_fin=2020-02-15  (GET)
El formato de la url es /hotel/disponibles?fecha_inicio=yyyy-mm-dd&fecha_fin=yyyy-mm-dd
La respuesta tiene el siguiente formato

```javascript
[
 {
  "hotel_id" : 1,
  “habitaciones” : [
     {"tipo_hab_id" : 1, "nombre": “normal”, "precio_total" : 300},
     {"tipo_hab_id" : 2, "nombre" : “premium”, "precio_total" : 400}
    ]
 },
 {
  "hotel_id" : 2,
  "habitaciones" : [
     {"tipo_hab_id" : 1, "nombre": “normal”, "precio_total" : 100},
     {"tipo_hab_id":3, "nombre" : "presidencial" , "precio_total" : 600}
   ]
 }
]
```
### API "funcionando" (no es realista con los datos pero funciona), hecha por Julio Castro


# Recibir de cm los servicios de un hotel
### http://piedrafita.ls.fi.upm.es:7000/hotel/servicios/21 (GET)
El formato de la url es /hotel/servicios/{hotel_id}, en el ejemplo de la línea anterior os devolveríamos los servicios del hotel con hotel_id=21

```javascript
[
 { “id” : 1 , “nombre” : “piscina” , “precio”: 10 , “unidad_medida” : “por_dia”  },
 { “id” : 2 , “nombre” : “restaurante” , “precio” : null , “unidad_medida” : null }
]

```
### API funcionando, hecha por Julio Castro

# Enviar reserva a cm (NO ANÓNIMA)
### http://piedrafita.ls.fi.upm.es:7000/reserva (POST)
Nos tenéis que pasar esto:
```javascript
{
 "fecha_entrada" : “2020-02-10”,
 "fecha_salida" : “2020-02-15”,
 "importe" : 400,
 "regimen" : “no_aplica”, // Valores posibles:"no_aplica","media_pension","pension_completa","todo_incluido"
 "cliente_id" : 14,
 "hotel_id" : 11,
 "tipo_hab_id" : 9,
 "numero_acompanantes" : 21,
 "metodo_pago" : "efectivo"  // Valores posibles: "efectivo","pagado"
}
```
En la respuesta os mandaremos el id generado por la reserva:
```javascript
{
  "id" : 21
}
```
### API funcionando, hecha por Julio Castro

# Enviar reserva ANÓNIMA a cm
### http://piedrafita.ls.fi.upm.es:7000/reserva/anonima (POST)
Nos tenéis que pasar esto:
```javascript
{
 "fecha_entrada" : “2020-02-10”,
 "fecha_salida" : “2020-02-15”,
 "importe" : 400,
 "regimen" : “no_aplica”, // Valores posibles:"no_aplica","media_pension","pension_completa","todo_incluido"
 "email_cliente" : "juan@gmail.com",
 "hotel_id" : 11,
 "tipo_hab_id" : 9,
 "numero_acompanantes" : 21,
 "metodo_pago" : "pagado"  // Valores posibles: "efectivo","pagado"
}
```
En la respuesta os mandaremos el id generado por la reserva y del cliente asociado (el cliente sólo tendrá relleno el email, al hacer check-in hará falta solicitar su nombre,apellidos,etc para completar los datos):
```javascript
{
  "id_reserva" : 21,
  "cliente_id" : 27
}
```
### API funcionando, hecha por Julio Castro

# Enviar reserva a cm desde hotel (para dho)
### http://piedrafita.ls.fi.upm.es:7000/reserva/dho (POST)
Nos tenéis que pasar esto:
```javascript
{
 "fecha_entrada" : “2020-02-10”,
 "fecha_salida" : “2020-02-15”,
 "regimen" : “no_aplica”, // Valores posibles:"no_aplica","media_pension","pension_completa","todo_incluido"
 "cliente_id" : 14,
 "hotel_id" : 11,
 "tipo_hab_id" : 9,
 "numero_acompanantes" : 21,
 "metodo_pago" : "efectivo"  // Valores posibles: "efectivo","pagado"
}
```
En la respuesta os mandaremos el id generado por la reserva:
```javascript
{
  "id" : 21
}
```
### API funcionando, hecha por Julio Castro

# Recibir de cm las reservas asociadas a un cliente
### http://piedrafita.ls.fi.upm.es:7000/reserva/cliente/10 (GET)
El formato de la url es /reserva/cliente/{cliente_id}, en el ejemplo de la línea anterior os devolveríamos las reservas del cliente con cliente_id=10

Responderemos así:
```javascript
[
 {
  reserva_id : 21,
  hotel_id : 1,
  hotel_nombre: "New Japón",
  tipo_hab_id: 1,
  tipo_hab_nombre : “normal”,
  regimen : “no_aplica”,
  importe : “300”,
  fecha_entrada : “2020-02-10”,
  fecha_salida : “2020-02-15”,
  valoracion: 4
 },
 {
  reserva_id : 10,
  hotel_id : 14 ,
  hotel_nombre: "Viejo Japan",
  tipo_hab_id: 2
  tipo_hab_nombre : “premium”,
  regimen : “media_pension”,
  importe : “750”,
  fecha_entrada : “2020-07-10”,
  fecha_salida : “2020-07-15”,
  valoracion: -1
 }
]
```
Nota: valoración es la media de las valoraciones de ese cliente en ese hotel (redondeado a int). Si no hay ninguna valoración en cuestión ponemos -1.0 en ese campo (-1 en double)
### API funcionando, hecha por Julio Castro

# Cancelar una reserva
### http://piedrafita.ls.fi.upm.es:7000/reserva/eliminar/10 (POST)
El formato de la url es /reserva/eliminar/{reserva_id}, en el ejemplo de la línea anterior se eliminará la reserva con reserva_id = 10
### API funcionando, hecha por Julio Castro


# Realizar valoración
### http://piedrafita.ls.fi.upm.es:7000/valoracion (POST)

Nos tenéis que mandar esto:
```javascript
{
  "cliente_id" :1,
  "hotel_id" : 2,
  "cabecera" : “Muy bueno”,
  "cuerpo" : “Maravilloso…”,
  "nota" : 5
}
```
### API funcionando, hecha por Julio Castro

# Obtener preferencias de un cliente
### http://piedrafita.ls.fi.upm.es:7000/preferencias/1 (GET)
La url es /preferencias/{cliente_id}

Respondemos así:
```javascript
{
  "preferencias" : "alergia al tomate, sábanas azules, café muy caliente"
}
```
Si el cliente no tiene preferencias se devuelve null 
### API funcionando, hecha por Julio Castro

# Registrar nuevas preferencias a un cliente
### http://piedrafita.ls.fi.upm.es:7000/preferencias/1 (POST)
La url es /preferencias/{cliente_id}

Nos tenéis que mandar esto:
```javascript
{
  "preferencias" : "miedo a las arañas,amante del vino"
}
```
*Las preferencias separadas por comas
### API funcionando, hecha por Julio Castro

# Registrar facturas (reservas de servicios)
### http://piedrafita.ls.fi.upm.es:7000/facturas (POST)

Nos tenéis que mandar esto:
```javascript
[
  {
   "importe": "int",
   "pagado": "boolean",  //true o false
   "cantidad_consumida": "int",
   "nombre_servicio": "String",
   "reserva_id": "int"
  },
  { //Ejemplo
  "importe": 100,
  "pagado": true,
  "cantidad_consumida": 2,
  "nombre_servicio": "piscina",
  "reserva_id": 12
  }
]
```
Esto nos lo manda dho todas las noches luego la fecha es la de recibimiento
### Api funcionando, hecha por Julio Castro


# Enviar a cm pedidos
### http://piedrafita.ls.fi.upm.es:7000/pedido (POST)

Nos tenéis que mandar esto:
```javascript
{
  "fecha": "2020-03-25",
  "hotel_id": 25,
  "proveedor_id": 14
  "productos": [
    {
      "producto_id": 1,
      "cantidad": 30,
      "especificaciones": null
    },
    {
      "producto_id": 13,
      "cantidad": 2,
      "especificaciones": "en cajas pequeñas si es posible"
    }
  ]
}
```
### Api funcionando, hecha por Jacobo Mata


# Recibir de cm los proveedores de un hotel junto con los productos
### http://piedrafita.ls.fi.upm.es:7000/hotel-proveedores/{hotel_id} (GET)

Respondemos con este formato:
```javascript
[
  {
    "proveedor_id": 1,
    "empresa": "Vegetales SA",
    "productos": [
      {
        "id": 10,
        "nombre": "tomates",
        "precio_venta": 300,
        "unidad_medida": "tonelada"
      },
      {
        "id": 11,
        "nombre": "lechuga",
        "precio_venta": 10,
        "unidad_medida": "kilo"
      }
    ]
  },
  {
    "proveedor_id": 3,
    "empresa": "Licores SA"
    "productos": [
      {
        "id": 20,
        "nombre": "vino",
        "precio_venta": 40,
        "unidad_medida": "litro"
      },
      {
        "id": 21,
        "nombre": "ron",
        "precio_venta": 80,
        "unidad_medida": "litro"
      },
      {
        "id": 21,
        "nombre": "ron",
        "precio_venta": 80,
        "unidad_medida": "litro"
      }
    ]
  }
]
```
### Api funcionando, hecha por Guillermo Muñoz