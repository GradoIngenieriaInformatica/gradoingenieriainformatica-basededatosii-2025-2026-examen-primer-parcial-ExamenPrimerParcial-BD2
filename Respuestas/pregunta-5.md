Pregunta 5

Respuesta:

Usando Aggregation Framework para calcular el total de libros por categoría:

```
db.libros.aggregate([
	{ $group: { _id: "$categoria", total: { $sum: 1 } } },
	{ $project: { categoria: "$_id", total: 1, _id: 0 } }
])
```
