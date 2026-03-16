Pregunta 4

Respuesta:

Actualizar el libro "Sistemas Distribuidos" para que el campo `anio` sea 2023:

```
db.libros.updateOne(
	{ titulo: "Sistemas Distribuidos" },
	{ $set: { anio: 2023 } }
)
```
