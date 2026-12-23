# Cualquier lenguaje

Las reglas de siempre aplicadas al código, tenga o no archivo propio el lenguaje. Completa a [general.md](general.md) y [estilo-codigo.md](estilo-codigo.md).

## Antes de escribir

- Lee el enunciado entero y la rúbrica. Saca la lista de requisitos.
- Averigua la versión del lenguaje, cómo se compila, se ejecuta y se prueba.
- Sigue la estructura y el estilo del proyecto o de los ejemplos de clase.
- Usa las librerías y mecanismos vistos en clase o ya presentes en el proyecto.
- Si no conoces bien una función o una librería, consulta su documentación. No inventes nombres ni parámetros.

## Validación

- Todo lo que viene de fuera puede venir mal: teclado, argumentos, ficheros, red, base de datos, otro proceso.
- Comprueba que existe, que no está en blanco, el tipo, el formato, el rango y que los valores son compatibles entre sí.
- Valida antes de crear ficheros, abrir conexiones, arrancar tareas en paralelo o modificar datos.
- No descartes ni conviertas datos en silencio.

## Excepciones y errores

- Ningún bloque de captura vacío, ni que imprima y siga con datos malos.
- Un fallo no se devuelve como resultado válido: ni lista vacía, ni cero, ni `false`, ni nulo sin explicar.
- Captura lo concreto y donde se pueda hacer algo. Si no, deja que llegue al que llama sin perder la causa.
- El usuario ve un mensaje claro, no una traza. Si el programa termina mal, con código de salida distinto de 0.
- Confirma una operación solo cuando se ha completado.

## Recursos y trabajo en paralelo

- Cierra lo que abras también cuando hay error, con el mecanismo propio del lenguaje.
- Protege los datos compartidos entre hilos o tareas; comprobar y modificar van juntos.
- Espera a que el trabajo termine de verdad y mira si ha fallado. Una pausa fija no lo garantiza.

## Datos

- Consultas con parámetros, nunca concatenando valores en el texto.
- Comprueba antes de sobrescribir o borrar. Si no puedes comprobarlo, no lo hagas.
- Sin contraseñas ni claves escritas en el código, salvo que la práctica lo pida así.

## Fallos típicos en casi todos

- Convertir texto a número sin tratar lo que no es un número.
- Desbordar un entero, o usar decimales binarios para dinero.
- Pasarse o quedarse corto en uno al recorrer o repartir.
- Comparar referencias cuando se quería comparar valores.
- Modificar una colección mientras se recorre.
- Depender de la carpeta desde la que se ejecuta o de la codificación por defecto.
- Fechas aceptadas con formato equivocado o sin pensar en la zona horaria.

## Antes de entregar

- Compila o pasa el comprobador del lenguaje sin errores, y lee los avisos.
- Ejecuta el caso normal y los que deben fallar.
- Recorre [revision-entrega.md](revision-entrega.md).
