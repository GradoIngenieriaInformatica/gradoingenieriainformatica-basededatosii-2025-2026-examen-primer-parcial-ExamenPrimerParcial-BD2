Pregunta 2

Respuesta:

Comando MongoDB para insertar el documento en la colección `libros`:

```
db.libros.insertOne({
	titulo: "Sistemas Distribuidos",
	autor: "Ana Torres",
	anio: 2022,
	categoria: "informatica"
})
```
