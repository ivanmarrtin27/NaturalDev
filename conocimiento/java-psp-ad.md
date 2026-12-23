# Java: PSP y Acceso a Datos

Reglas destiladas de correcciones de Programación de Servicios y Procesos (PSP) y Acceso a Datos (AD). Lo marcado como **(curso)** depende del profesor.

Para los temas del 2.º trimestre, lee además [segundo-trimestre.md](segundo-trimestre.md).

## Enunciado y estructura

- Respeta nombre del proyecto Gradle, paquetes, clases y métodos tal como vienen.
- Implementa todos los métodos pedidos, en la clase que diga el enunciado. No dejes su lógica suelta en `main`.
- Identificadores sin `ñ`.
- Rutas y nombres de ficheros exactos: `datos/clientes.xml` no es lo mismo que `clientes.xml` en la raíz.
- Si hay diagrama de clases, ajústate a él. Añadir métodos que no salen en el diagrama ha restado puntos. Si uno es imprescindible, avisa.
- Si piden "la última versión" de una librería o conector, compruébala antes de entregar.
- Si piden menú, menú real: elegir operación, introducir datos y repetir.

## Modelo y validación

- Crea clases de dominio con atributos encapsulados y constructores y setters que validen y lancen excepciones. No uses `Map<String, Object>` en su lugar.
- Rechaza textos en blanco con `isBlank()`, no solo vacíos.
- Comprueba con `Objects.requireNonNull` los objetos que reciben los constructores, también en las clases `Runnable`.
- No devuelvas arrays ni listas internas: devuelve una copia.

## Excepciones y argumentos

- Valida los argumentos (número, tipo, negativos, combinaciones imposibles) antes de crear ficheros o arrancar hilos y procesos.
- Captura en `main` los errores de argumentos y muestra un ejemplo de uso válido, sin traza.
- No declares `throws` en `main`. Trata las excepciones dentro de los métodos que pide el enunciado.
- Usa `long` cuando una suma pueda pasar del límite de `int`. Prueba con dos valores de 1 500 000 000: debe dar 3 000 000 000.
- Cierra flujos, sentencias y resultados con `try-with-resources`, no con `close()` al final del bloque.

## Procesos

- Valida el código de salida de cada hijo. Si un dato no es válido, el hijo termina con un código de error; el padre no publica un resultado incompleto.
- Evita bloqueos: consume la salida del hijo o redirígela, y redirige `stderr` (`redirectError(ProcessBuilder.Redirect.INHERIT)`).
- Al escribir al hijo: `flush`, cerrar su entrada cuando acabes y `waitFor()`. No lo mates con `destroy()` a ciegas.
- Tras cerrar un `PrintWriter` hacia un hijo, comprueba `checkError()`.
- Trata `readLine()` nulo como cierre inesperado y valida el rango de lo que responde.
- Para trabajar en paralelo, arranca todos los procesos antes de leer o esperar al primero.
- Si falla el arranque del segundo, no dejes el primero funcionando sin control.

## Hilos y sincronización

- **(curso)** Usa solo mecanismos vistos en clase. Si dudas, búscalo en los ejemplos o apuntes antes de usarlo, o pregunta. Saltarse esto puede dejar un apartado a cero.
- Arranca todos los hilos antes de hacer `join()`.
- Comprobar y modificar un recurso compartido va en la misma sección crítica.
- Las esperas simuladas van fuera del bloqueo, salvo que representen el uso exclusivo del recurso.
- `wait()` siempre dentro de un `while` que compruebe la condición, sobre el mismo monitor que notifica.
- `synchronized` no garantiza orden de llegada. Si hay cola, reparte turnos al entrar y comprueba que se atiende en ese orden.
- El hilo monitor solo lee el progreso. Los `Future` se recogen en el hilo principal; si el monitor se queda en `Future.get()`, deja de informar.
- No esperes a que algo termine con un `sleep` fijo. Usa `join()` o `awaitTermination()` y mira el resultado.
- Cierra los ejecutores.
- No anuncies el final ni imprimas el informe hasta confirmar que todos han terminado.
- Trata aparte el primer y el último turno (el último no pasa el relevo ni espera a nadie).

### Interrupciones

- Restaura la marca con `Thread.currentThread().interrupt()` y avisa.
- Decide qué pasa después: cancelar o completar. No vuelvas a `wait()`, `sleep()` o `join()` con la marca activa, porque saltará otra vez. Cuidado con un `catch` dentro de un `while` que sigue esperando.
- Si se interrumpe un `join()`, no muestres el informe como si hubieran terminado todos.
- Piensa qué pasa con el trabajo pendiente (clientes en cola, tareas sin recoger).

## Ficheros, JSON y XML

- Comprueba si el registro existe antes de escribir. Un alta repetida no sobrescribe. Si no existe, no se escribe nada después.
- Si el fichero no se puede abrir, no sigas como si nada. Si está dañado, no lo pises: falla de forma controlada o entra en modo restringido.
- Distingue un fichero de 0 bytes (error) de una colección vacía `[]` (válido).
- Valida lo que lees. `JsonNode` acepta sin protestar un código negativo o escrito como texto; deserializa a las clases del modelo para aprovechar sus validaciones.
- Con subtipos, configura Jackson para el polimorfismo (`@JsonTypeInfo`). Un campo sin valor, como la fecha de fin de algo abierto, se guarda como `null`.
- Fechas con formato estricto (`dd/MM/uuuu`).
- Pide confirmación antes de sobrescribir si tiene sentido en el programa.

## JDBC y MySQL

- `PreparedStatement` siempre que haya valores variables.
- Si la conexión falla, detén el arranque o permite reintentar. No devuelvas `null` y sigas.
- Si una consulta falla, el error llega al que llama. Nada de devolver lista vacía, cero o `false`.
- Confirma una escritura solo si se ha guardado; comprueba las filas afectadas.
- Antes de un borrado con historial, compruébalo **antes del primer `DELETE`**, revisando todas las capas (también las que borran en cascada). Si hay datos asociados, cancela. Si no se puede comprobar, cancela también, con otro mensaje.
- Transacciones: `autoCommit` en `false`, una sola conexión, `commit` cuando todo haya ido bien y avisar del éxito después. Si falla el propio `rollback()`, no reactives `autoCommit`: cierra esa conexión y no la reutilices.
- Protege las actualizaciones que dependen de un valor (por ejemplo, `WHERE ... AND STOCK >= ?`).
- Si un listado debe salir aunque falte una tabla relacionada, no lo hagas depender de un `JOIN` obligatorio: muestra los datos propios e indica qué detalle falta.

## Documentación

Suele pesar mucho y es fácil perderla entera.

- Comentario en cada clase y método: para qué sirve, parámetros, qué devuelve y qué errores puede dar.
- Explica la comunicación entre procesos, los hilos, el estado compartido y las transacciones.
- Un `README` y los mensajes por pantalla no sustituyen a los comentarios.

## Pruebas

- Repite los ejemplos del enunciado.
- En una copia, quita una tabla o estropea un fichero y repite arranque, listados y bajas.
- Antes de probar un duplicado, comprueba que el registro existe. Después de cada operación, mira el estado real de los datos.
- Comprueba que los datos generados al azar varían de verdad y respetan los límites.
- Interrumpe una espera y prueba con un solo recurso compartido (una caja, una silla) para sacar fallos de orden.

## Herramientas del curso

- **(curso)** Lectura por teclado con `org.iesalandalus.programacion.utilidades.Entrada` cuando el proyecto o el enunciado lo usen (JitPack, `com.github.JRJimenezReyes:entrada:1.0.3`).
