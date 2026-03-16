Pregunta 8

Respuesta:

Ejecutar `explain("executionStats")` sobre la consulta de categoría "informatica":

```
db.libros.find({ categoria: "informatica" }).explain("executionStats")
```

Esto devuelve estadísticas de ejecución (número de documentos examinados, nReturned, tiempo, etc.).
