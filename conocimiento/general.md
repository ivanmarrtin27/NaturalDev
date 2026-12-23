# Principios generales

Valen para cualquier lenguaje. Son la base cuando todavía no hay correcciones de ese profesor o asignatura.

## Entender

- Lee todo antes de empezar. Los requisitos pequeños (nombres, rutas, formato) suelen estar a mitad de un párrafo o en un ejemplo.
- Convierte el enunciado y la rúbrica en una lista comprobable.
- Separa lo que se pide de lo que se te ocurre. Primero lo pedido; lo demás, solo si el usuario lo quiere.

## Hacer

- La solución más sencilla que cumpla todo.
- Si piden un método, una clase o un fichero, créalo con ese nombre y en ese sitio. No dejes su lógica en el programa principal.
- Si piden un menú o interacción, el usuario tiene que poder elegir, introducir datos y repetir sin tocar el código. Una secuencia fija de pruebas no lo sustituye.

## Datos de entrada

Todo lo que viene de fuera (teclado, argumentos, ficheros, base de datos, otro proceso) puede venir mal. Comprueba según el caso:

- Que existe (no nulo, no falta).
- Que no está vacío ni es solo espacios.
- Que el tipo y el formato son correctos.
- Que está en el rango permitido (negativos, cero, máximos).
- Que los valores son compatibles entre sí.

No descartes datos en silencio: avisa.

## Errores

- Cada error se trata donde se puede hacer algo con él. Si no, se pasa al que llama.
- El mensaje dice qué ha fallado y, si se puede, qué hacer.
- Al usuario final no le llega una traza por un dato mal escrito.
- "No hay resultados" y "no he podido consultarlo" son cosas distintas y se dicen distinto.
- Confirma una operación solo cuando se ha completado.
- Ante la duda, no borres ni sobrescribas.

## Recursos

Todo lo que se abre se cierra, también cuando hay una excepción. Usa el mecanismo del lenguaje para eso.

## Probar

- El caso normal y los ejemplos del enunciado.
- Entradas vacías, mal escritas, negativas, cero y muy grandes.
- Lo que falla fuera del programa: fichero que no está o está roto, conexión caída, proceso que termina con error.
- El estado que queda después: qué se ha guardado y qué no.

## Explicar y documentar

Comenta para qué sirve cada parte y por qué se ha decidido así. No comentes lo que ya se lee en la línea.
