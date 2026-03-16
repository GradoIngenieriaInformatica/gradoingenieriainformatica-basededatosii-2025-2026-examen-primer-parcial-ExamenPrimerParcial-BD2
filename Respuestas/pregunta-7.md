Pregunta 7

Respuesta:

Crear un índice compuesto sobre `categoria` y `anio` (orden según necesidad):

```
db.libros.createIndex({ categoria: 1, anio: 1 })
```
