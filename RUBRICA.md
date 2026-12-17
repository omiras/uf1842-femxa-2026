# Rúbrica de corrección

La puntuación de los tres ejercicios suma **10 puntos**. Cada fila indica el máximo y la evidencia que da derecho a puntuación parcial. Se otorgan **0 puntos** en el criterio cuando falta esa evidencia. Si el práctico tiene otro peso en la plataforma, se multiplica la nota sobre 10 por dicho peso y se divide entre 10.

### 1. Diferencia de edad · 3 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Diferencia entre edades distintas | 2,00 | Usa las dos edades recibidas y devuelve la diferencia numérica positiva en ambos órdenes, también con otros valores distintos. | **1,00** si calcula correctamente la diferencia solo cuando la primera edad es mayor o solo cuando la segunda es mayor. | CE1.3, CE1.4 |
| Edades iguales | 1,00 | Devuelve el número cero cuando se pasan dos edades iguales, también con otros valores iguales. | **0,50** si obtiene el valor correcto, pero lo muestra en consola o lo devuelve como texto. | CE1.1, CE1.4 |

### 2. Pasa el mensaje · 4 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Evento del botón | 1,00 | Cada clic en «ENVIAR» ejecuta el manejador. | **0,50** si se identifica el botón y se intenta asociar el manejador, pero el clic no lo ejecuta correctamente. | CE1.1 |
| Lectura | 1,00 | Se obtiene el texto actual del campo en cada clic. | **0,50** si se identifica el campo y se intenta leer su valor, pero no se obtiene el texto actual en cada clic. | CE1.1 |
| Actualización | 1,00 | El texto aparece en `#last-message` y sustituye al anterior en envíos sucesivos. | **0,50** si se muestra el nuevo texto en el destino, pero el anterior se conserva o los envíos sucesivos fallan. | CE1.1 |
| Limpieza | 1,00 | El campo queda vacío tras pasar el mensaje. | **0,50** si se borra el campo, pero antes de leer el texto o en un momento distinto al envío. | CE1.1 |

### 3. Rick and Morty API · 3 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Imagen | 1,50 | La imagen se actualiza con la URL del personaje de cada respuesta. | **0,75** si se obtiene la URL correcta o se actualiza la imagen en el elemento correcto, pero no se logra vincular ambos pasos. | CE1.1, CE1.3 |
| Origen | 1,50 | Se muestra el nombre del origen del personaje de cada respuesta, incluido «unknown» cuando corresponda. | **0,75** si se obtiene el dato correcto sin mostrarlo o se actualiza el elemento con una representación incorrecta del origen. | CE1.1, CE1.3 |

El bonus de una sola línea es opcional y no puntúa. En el ejercicio de API se evalúan las dos modificaciones solicitadas sobre el código de partida. Si el servicio no responde durante la corrección, se pueden comprobar con una respuesta de ejemplo de la misma estructura.

Referencia curricular: [Real Decreto 1531/2011, anexo VIII, módulo MF0491_3](https://www.boe.es/buscar/doc.php?id=BOE-A-2011-19503), UF1842.
