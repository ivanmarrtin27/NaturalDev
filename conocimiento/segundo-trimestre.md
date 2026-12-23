# Segundo trimestre: PSP y AD

> **Todavía no hay correcciones del 2.º trimestre.** Todo lo de aquí son riesgos previsibles: errores ya vistos en el 1.er trimestre, trasladados a los temas nuevos. No son requisitos del profesor. Si el enunciado o la clase dicen otra cosa, mandan ellos.

Léelo junto con [java-psp-ad.md](java-psp-ad.md). Cuando llegue una corrección, marca como **Confirmado** lo que se cumpla, corrige lo que no y añade lo que falte.

## De dónde sale cada riesgo

| Código | Error ya visto en el 1.er trimestre |
|---|---|
| V | Validación incompleta: en blanco, nulos, negativos, rangos, combinaciones imposibles, datos corruptos aceptados |
| E | Error tragado o presentado como resultado válido |
| R | Requisito del enunciado sin seguir: nombres, rutas, métodos, menú, diagrama, versión |
| D | Código sin documentar |
| C | Recurso sin cerrar o proceso sin controlar |
| S | Coordinación: final anunciado antes de tiempo, interrupciones, orden de llegada, bloqueos |
| H | Mecanismo no visto en clase |
| W | Escribir o borrar sin comprobar antes; transacciones mal cerradas |
| P | Pruebas que no comprueban lo que dicen |

## En cualquier tarea nueva

- (R) Lista de requisitos antes de programar, con nombres y rutas copiados del enunciado.
- (H) Antes de usar una clase o librería nueva, búscala en los ejemplos o apuntes de clase.
- (D) Documenta mientras escribes: qué hace cada clase y método, qué puede fallar y por qué se ha decidido así.
- (P) Prueba también con el servidor o la base de datos apagados y con datos estropeados, y mira el estado real después.

## PSP

### Sockets (TCP, UDP, multicast)

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Puerto, host o número de clientes sin validar | V | Valida antes de abrir sockets o arrancar hilos (puerto entre 1 y 65535). Error con ejemplo de uso, sin traza |
| Dar por bueno lo recibido | V, E | Trata `readLine()` nulo como cierre; valida formato y rango; define respuestas de error en el protocolo |
| Mensaje cortado tratado como completo | E | TCP es un flujo: define dónde acaba cada mensaje. En UDP usa `getLength()` del datagrama |
| `PrintWriter` que falla en silencio | E | Comprueba `checkError()` |
| Los dos extremos esperándose | S | Acuerda quién habla primero y haz `flush()`. Con objetos, crea `ObjectOutputStream` antes que `ObjectInputStream` y vacíalo |
| Espera infinita por un datagrama perdido o un cliente mudo | S | `setSoTimeout` y decidir qué hacer al vencer |
| Sockets o hilos abiertos al terminar | C | `try-with-resources` en quien es dueño del socket; no lo cierres desde fuera mientras otro hilo lo usa |
| Falla el segundo recurso y el primero queda abierto | C | Cierra lo ya abierto antes de salir |
| Servidor que no atiende a varios a la vez o pierde datos compartidos | S | Un hilo por cliente, comprobación y cambio en la misma sección crítica |
| Cierre del servidor antes de acabar los clientes | S | `join()` o `awaitTermination()`. `accept()` y `receive()` pueden no reaccionar a la interrupción: cierra el socket o usa tiempo límite |

### Servicios en red (correo, FTP, SSH, servidores)

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Falla la conexión o el acceso y el programa sigue | E | Detente o permite reintentar; no habilites operaciones |
| Decir "enviado" o "subido" sin saberlo | E | Comprueba la respuesta del servidor o la excepción antes de confirmar |
| "No hay correos" cuando no se pudo leer | E | Distingue resultado vacío de fallo |
| Direcciones, rutas o ficheros sin comprobar | V | Valida formato, existencia y que no esté vacío antes de conectar |
| Descarga o subida que pisa un fichero | W | Comprueba antes y pide confirmación; no dejes ficheros a medias como buenos |
| Dar el servicio por disponible tras una pausa | S | Comprueba el estado real con un cliente y un tiempo límite |
| Librería o versión distinta de la pedida | R, H | Usa la de clase; si piden la última, compruébala |

### Programación segura

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Fallo al descifrar o verificar mostrado como éxito o texto vacío | E | El error llega al que llama. "La firma no es válida" y "no se pudo verificar" se dicen distinto |
| Permitir el acceso cuando la comprobación falla | W | Si no se puede comprobar el permiso o el rol, deniega |
| Sobrescribir el original o una clave existente | W | Escribe en un fichero nuevo y sustituye solo si terminó bien |
| Cifrado incompleto por no cerrar el flujo | C | `try-with-resources`; el último bloque se escribe al cerrar |
| Clave, contraseña o fichero sin validar | V | Vacío, ausente, dañado y tamaño de clave no válido |
| Algoritmo, modo o tamaño distintos de los pedidos | R, H | Copia los del enunciado o los de clase |
| No explicar qué se protege | D | Documenta algoritmo, motivo y dónde se guarda cada clave |
| Probar solo el camino bueno | P | Clave equivocada, un byte cambiado, fichero que falta |

## Acceso a Datos

### Hibernate (ORM)

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Falla el arranque de Hibernate y se abre el menú | E | Detente; no anuncies que el modelo ha comenzado |
| Consulta fallida convertida en lista vacía o cero | E | Deja llegar la excepción; "no encontrado" es otra cosa |
| Confirmar antes del `commit` o transacción a medias | W | Avisa después del `commit`; `rollback` si falla y descarta la sesión |
| Un alta que actualiza un registro existente | W | Comprueba que no existe; `merge` actualiza sin avisar |
| Borrado en cascada que se lleva el historial | W | Revisa `cascade` y `orphanRemoval`; comprueba antes de borrar, también si la comprobación falla |
| `join fetch` que oculta filas sin relación | E | Usa `left join fetch` si deben salir igualmente |
| Acceder a una relación perezosa con la sesión cerrada | C | Carga lo necesario antes de cerrar; no tapes la excepción |
| Entidades sin validación | V | Constructores y setters que validen; recuerda que con acceso por campo Hibernate no pasa por los setters al cargar |
| Herencia o nulos mal mapeados | V | Prueba cada subtipo y los registros abiertos, con columnas que admitan nulo donde toque |
| Sesiones sin cerrar | C | `try-with-resources` |
| Clases, métodos o mapeo distintos del diagrama | R | Ajústate a él y a la forma de mapear que pidan (XML o anotaciones) |

### Objeto-relacionales y orientadas a objetos (PostgreSQL, Matisse, OQL)

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Tipos estructurados o arrays con nulos sin comprobar | V | Valida cada parte al leer y antes de escribir |
| Consulta montada concatenando valores | V | Parámetros donde la herramienta lo permita |
| Fallos de conexión o consulta ocultos | E | Misma regla que en JDBC |
| Conexiones y resultados abiertos | C | Ciérralos siempre, también con error |
| Cambios sin transacción controlada | W | `commit` al final y `rollback` si falla |

### Spring Boot (API REST y MongoDB)

| Riesgo previsible | Viene de | Cómo evitarlo |
|---|---|---|
| Cuerpo, parámetros o identificadores sin validar | V | Valida al entrar y responde con un error claro |
| Responder 200 cuando algo ha fallado | E | Código según el caso: datos mal (400), no existe (404), duplicado o conflicto (409), fallo interno (500) |
| Un alta que sobrescribe | W | `save()` actualiza si el identificador ya existe: compruébalo antes |
| Modificar o borrar algo que no existe | W | Responde que no existe y no escribas |
| `@Transactional` que confirma pese al error | W | Por defecto solo deshace con `RuntimeException` y `Error`; no captures la excepción dentro sin relanzarla |
| Borrar con datos asociados | W | Comprueba antes; si no se puede, cancela |
| JSON mal formado por relaciones bidireccionales o subtipos | V | Usa los DTO que se pidan y prueba la entrada y la salida |
| Rutas, métodos o paquetes distintos de los pedidos | R | Cópialos del enunciado y prueba cada uno |
