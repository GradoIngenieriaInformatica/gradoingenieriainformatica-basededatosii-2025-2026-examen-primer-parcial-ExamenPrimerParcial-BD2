Pregunta 3

Respuesta:

Consulta MongoDB que devuelve solo `titulo` y `autor` de la categoría "informatica":

```
db.libros.find(
	{ categoria: "informatica" },
	{ titulo: 1, autor: 1, _id: 0 }
)
```
