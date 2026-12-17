# Ejercicio: Rick and Morty API

En este ejercicio trabajarás con [la API de Rick and Morty](https://rickandmortyapi.com/) para obtener los datos de un personaje aleatorio de la famosa serie Rick and Morty.

## La aplicación ya está montada

La estructura HTML, el diseño, el botón y la petición a la API ya están preparados. El archivo `app.js` contiene la lógica necesaria para:

- Escuchar el clic del botón.
- Generar un identificador aleatorio de personaje.
- Hacer una petición a la API de Rick and Morty.
- Convertir la respuesta a JSON.
- Mostrar en la consola del navegador los datos recibidos.

No es necesario crear la aplicación desde cero ni añadir nuevas funciones.

## Ejercicio

1. La imagen procedente de la API con un dibujo del personaje no se carga adecuadamente en el DOM.
2. El _origen_ del personaje tampoco se carga adecuadamente. El origen de los personajes suele ser la Tierra (Earth) u otros planetas del sistema solar , "unknown" (desconocido).

[Video demostrativo](https://oscarm.tinytake.com/df/188d2f2/thumbnail?type=attachments&version_no=0&file_version_no=0&thumbnail_size=preview)

## Rúbrica de corrección · 1,4 puntos

Se otorgan 0 puntos en cada criterio cuando falta la evidencia parcial indicada.

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Imagen | 0,70 | La imagen se actualiza con la URL del personaje de cada respuesta. | **0,35** si se obtiene la URL correcta o se actualiza la imagen en el elemento correcto, pero no se logra vincular ambos pasos. | CE1.1, CE1.3 |
| Origen | 0,70 | Se muestra el nombre del origen del personaje de cada respuesta, incluido «unknown» cuando corresponda. | **0,35** si se obtiene el dato correcto sin mostrarlo o se actualiza el elemento con una representación incorrecta del origen. | CE1.1, CE1.3 |

[Consulta la rúbrica completa de la UF1842](../RUBRICA.md).
