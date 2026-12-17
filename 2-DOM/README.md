# Pasa el mensaje

Implementa un paso de mensajes del _input_ a otro elemento HTML. Implementa tu solución en el fichero app.js.

## Funcionalidades deseadas

1. Gestiona el evento `submit` de `#message-form` al pulsar «ENVIAR» o Intro desde el campo de texto. Evita que la página se recargue.
2. Lee el valor actual del campo en cada envío.
3. Muestra el mensaje en `#last-message`, sustituyendo el anterior.
4. Vacía el campo después de mostrar el mensaje.

[Vídeo funcionalidad esperada](https://drive.google.com/file/d/1RREmLlUzLsdI1EE_d92AcbtruykuXbl9/view?usp=sharing)

## Rúbrica de corrección · 2,8 puntos

Se otorgan 0 puntos en cada criterio cuando falta la evidencia parcial indicada.

| Criterio | Puntos | Evidencia para la puntuación completa | Puntuación parcial | IFCD0210 |
| --- | ---: | --- | --- | --- |
| Envío del formulario | 0,70 | Se gestiona `submit` al pulsar «ENVIAR» o Intro desde el campo de texto, sin recargar la página. | **0,35** si se intenta gestionar `submit` en el formulario, pero el manejador falla o la página se recarga. | CE1.1 |
| Lectura | 0,70 | Se obtiene el texto actual del campo en cada envío. | **0,35** si se identifica el campo y se intenta leer su valor, pero no se obtiene el texto actual en cada envío. | CE1.1 |
| Actualización | 0,70 | El texto aparece en `#last-message` y sustituye al anterior en envíos sucesivos. | **0,35** si se muestra el nuevo texto en el destino, pero el anterior se conserva o los envíos sucesivos fallan. | CE1.1 |
| Limpieza | 0,70 | El campo queda vacío tras pasar el mensaje. | **0,35** si se borra el campo, pero antes de leer el texto o en un momento distinto al envío. | CE1.1 |

[Consulta la rúbrica completa de la UF1842](../RUBRICA.md).
