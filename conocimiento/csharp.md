# C\#

Junto con [cualquier-lenguaje.md](cualquier-lenguaje.md). Son principios y fallos típicos: todavía no salen de correcciones propias.

## Estilo

- El del proyecto o la clase. Si no hay: `PascalCase` en clases, métodos y propiedades; `camelCase` en variables locales y parámetros; interfaces con `I` delante.
- Una clase por fichero y propiedades en vez de campos públicos.
- Comentarios `///` en clases y métodos públicos.

## Validación

- Texto a número con `int.TryParse` (o `decimal.TryParse`) y comprobando el resultado; después, el rango.
- `string.IsNullOrWhiteSpace` para textos obligatorios.
- En constructores y métodos: `ArgumentNullException`, `ArgumentException` o `ArgumentOutOfRangeException` con un mensaje concreto.
- No calles los avisos de nulos con `!` sin haberlo comprobado.

## Excepciones y recursos

- Ningún `catch` vacío ni que devuelva lista vacía o `null` como si todo hubiera ido bien.
- Para relanzar, `throw;` y no `throw ex;`, que pierde la traza original.
- Todo lo desechable con `using` (o `await using`).

## Asincronía y paralelismo

- `await` hasta arriba. Evita `.Result` y `.Wait()`, que pueden bloquear la aplicación.
- `async void` solo en manejadores de eventos.
- Estado compartido con `lock` sobre un objeto privado.

## Fallos típicos

- La suma de enteros que se desborda no avisa por defecto: usa `long` o `checked`.
- Dinero con `double`: usa `decimal`.
- Una consulta LINQ no se ejecuta hasta recorrerla: ahí aparecen sus errores, y recorrerla dos veces la repite.
- SQL concatenado: usa parámetros.
- Modificar una colección dentro de un `foreach`.

## Comprobar

- `dotnet build` sin errores y leyendo los avisos; `dotnet run` con los casos normales y los que fallan; `dotnet test` si hay pruebas.
