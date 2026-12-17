# Pasa el mensaje

Implementa un paso de mensajes del _input_ a otro elemento HTML. Implementa tu solución en el fichero app.js.

## Funcionalidades deseadas

1. Asociar un manejador de eventos _click_ al botón "ENVIAR"
2. Al hacer clic en el botón, se debe leer el valor del _input_
3. El valor del _input_ debe ser colocado en el contenedor #last-message, sobreescribiendo cualquier mensaje anterior
4. Debemos _limpiar_ el input después de pasar el mensaje

[Vídeo funcionalidad esperada](https://oscarm.tinytake.com/msc/OTY5NzE2OV8yMzMyOTg5Mg)

## Rúbrica de corrección · 4 puntos

Se otorgan 0 puntos en cada criterio cuando falta la evidencia parcial indicada.

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Evento del botón | 1,00 | Cada clic en «ENVIAR» ejecuta el manejador. | **0,50** si se identifica el botón y se intenta asociar el manejador, pero el clic no lo ejecuta correctamente. | CE1.1 |
| Lectura | 1,00 | Se obtiene el texto actual del campo en cada clic. | **0,50** si se identifica el campo y se intenta leer su valor, pero no se obtiene el texto actual en cada clic. | CE1.1 |
| Actualización | 1,00 | El texto aparece en `#last-message` y sustituye al anterior en envíos sucesivos. | **0,50** si se muestra el nuevo texto en el destino, pero el anterior se conserva o los envíos sucesivos fallan. | CE1.1 |
| Limpieza | 1,00 | El campo queda vacío tras pasar el mensaje. | **0,50** si se borra el campo, pero antes de leer el texto o en un momento distinto al envío. | CE1.1 |

[Consulta la rúbrica completa de la UF1842](../RUBRICA.md).
