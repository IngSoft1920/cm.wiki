# Errores
Cuando algo vaya mal mandaremos un mensaje de error en el siguiente formato:
```javascript
{
  "error" : "soy un mensaje de error"  // Aquí el mensaje será diferente según el caso, lógicamente
}
```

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
### API hecha, por Julio Castro (falta probar funcionamiento)
