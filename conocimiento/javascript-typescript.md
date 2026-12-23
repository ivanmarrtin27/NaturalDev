# JavaScript y TypeScript

Junto con [cualquier-lenguaje.md](cualquier-lenguaje.md). Son principios y fallos típicos: todavía no salen de correcciones propias.

## Estilo

- El del proyecto: mismo gestor de paquetes, tipo de módulos (`import` o `require`), formateador y linter.
- `camelCase` en variables y funciones, `PascalCase` en clases, tipos y componentes.
- `const` por defecto, `let` si cambia, nunca `var`.

## Validación

- `Number("")` da `0` y `parseInt("12abc")` da `12`. Comprueba que el texto no está en blanco y valida el número entero (`Number.isInteger`) y su rango.
- `NaN` no es igual a nada: usa `Number.isNaN` o `Number.isFinite`.
- Compara con `===`.
- `||` sustituye también `0`, `""` y `false`; para sustituir solo `null` o `undefined`, usa `??`.
- Los tipos de TypeScript no existen al ejecutar: lo que llega de fuera (formulario, API, JSON) hay que validarlo igual.

## Errores y asincronía

- Toda promesa se espera (`await`) o se trata su rechazo.
- `forEach` no espera a una función `async`: usa `for...of` si van en orden o `Promise.all` si van a la vez.
- `fetch` no falla con un 404 o un 500: comprueba `response.ok` antes de usar la respuesta.
- `JSON.parse` lanza excepción con texto mal formado.
- Lanza objetos `Error`, no textos. Un `catch` no devuelve `[]` ni `null` como si todo hubiera ido bien.

## TypeScript

- Modo `strict` si el proyecto es tuyo.
- Evita `any`; no calles un error del compilador con `as`, `!` o `@ts-ignore` sin motivo.

## Fallos típicos

- `sort()` sin comparador ordena como texto: `[10, 9, 1].sort()` da `[1, 10, 9]`.
- Copiar un objeto por referencia o solo en la superficie y modificar el original.
- Sumas de enteros por encima de `Number.MAX_SAFE_INTEGER`; decimales como `0.1 + 0.2` en importes.
- Insertar datos del usuario con `innerHTML`: usa `textContent` o el escapado del framework.
- SQL concatenado: usa consultas con parámetros.
- Secretos en el código que se envía al navegador.

## Comprobar

- Ejecuta los scripts del proyecto: compilación o comprobación de tipos (`tsc --noEmit`), linter y pruebas.
- En web, prueba en el navegador y mira la consola y las peticiones fallidas.
