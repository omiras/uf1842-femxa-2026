# Rúbrica de corrección

La puntuación máxima de la parte práctica es de **7 puntos**. Cada criterio vale **0,70 puntos** si se cumple por completo, **0,35 puntos** si se alcanza la evidencia parcial y **0 puntos** en los demás casos.

### 1. Diferencia de edad · 2,8 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Primera edad mayor | 0,70 | Devuelve 5 para `loveDifference(25, 20)` usando los argumentos. | **0,35** si calcula correctamente 5 en este caso y lo muestra, pero la función no lo devuelve como número. | CE1.3, CE1.4 |
| Segunda edad mayor | 0,70 | Devuelve 5 para `loveDifference(20, 25)` usando los argumentos. | **0,35** si calcula la diferencia y obtiene −5 con las edades invertidas, o muestra 5 sin devolverlo como número. | CE1.3, CE1.4 |
| Edades iguales | 0,70 | Devuelve 0 para `loveDifference(30, 30)` usando los argumentos. | **0,35** si calcula 0 y lo muestra, pero la función no lo devuelve como número. | CE1.1, CE1.4 |
| Edades superiores | 0,70 | Devuelve 20 para `loveDifference(100, 80)` usando los argumentos. | **0,35** si calcula 20 y lo muestra, pero la función no lo devuelve como número. | CE1.3, CE1.4 |

### 2. Pasa el mensaje · 2,8 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Envío del formulario | 0,70 | Se gestiona `submit` al pulsar «ENVIAR» o Intro desde el campo de texto, sin recargar la página. | **0,35** si se intenta gestionar `submit` en el formulario, pero el manejador falla o la página se recarga. | CE1.1 |
| Lectura | 0,70 | Se obtiene el texto actual del campo en cada envío. | **0,35** si se identifica el campo y se intenta leer su valor, pero no se obtiene el texto actual en cada envío. | CE1.1 |
| Actualización | 0,70 | El texto aparece en `#last-message` y sustituye al anterior en envíos sucesivos. | **0,35** si se muestra el nuevo texto en el destino, pero el anterior se conserva o los envíos sucesivos fallan. | CE1.1 |
| Limpieza | 0,70 | El campo queda vacío tras pasar el mensaje. | **0,35** si se borra el campo, pero antes de leer el texto o en un momento distinto al envío. | CE1.1 |

### 3. Rick and Morty API · 1,4 puntos

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Imagen | 0,70 | La imagen se actualiza con la URL del personaje de cada respuesta. | **0,35** si se obtiene la URL correcta o se actualiza la imagen en el elemento correcto, pero no se logra vincular ambos pasos. | CE1.1, CE1.3 |
| Origen | 0,70 | Se muestra el nombre del origen del personaje de cada respuesta, incluido «unknown» cuando corresponda. | **0,35** si se obtiene el dato correcto sin mostrarlo o se actualiza el elemento con una representación incorrecta del origen. | CE1.1, CE1.3 |

El bonus de una sola línea es opcional y no puntúa. En el ejercicio de API se evalúan las dos modificaciones solicitadas sobre el código de partida. Si el servicio no responde durante la corrección, se pueden comprobar con una respuesta de ejemplo de la misma estructura.

Referencia curricular: [Real Decreto 1531/2011, anexo VIII, módulo MF0491_3](https://www.boe.es/buscar/doc.php?id=BOE-A-2011-19503), UF1842.
