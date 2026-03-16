Pregunta 9

Respuesta:

Consulta que devuelve solo el campo `titulo` de todos los libros:

```
db.libros.find({}, { titulo: 1, _id: 0 })
```
