# Estilo de código

Código como el de clase: claro, ordenado y sin florituras. Que quien lo entrega lo pueda leer de arriba abajo y explicarlo.

## En cualquier lenguaje

- Si hay proyecto o plantilla, sigue su estructura, sangrado, llaves, idioma y nombres. Eso manda sobre lo de abajo.
- Nombres que digan lo que hay: `numeroClientes`, `sumarResultados`, mejor que `n` o `proc`. En español si el enunciado está en español.
- Métodos cortos que hacen una cosa.
- Constantes con nombre para tiempos, límites y rutas (`TIEMPO_ATENCION_MS`).
- La construcción más directa que se haya visto en clase. Un `for` claro es mejor que una cadena de operaciones que aún no se ha explicado.
- Sin patrones, capas, interfaces ni librerías que no pida la tarea.
- Sin código muerto, pruebas sueltas ni mensajes de depuración al entregar.
- Comentarios breves y naturales, para explicar por qué. Nada de comentar cada línea.

## Java

- Un fichero por clase, paquetes en minúsculas, clases en `PascalCase`, métodos y variables en `camelCase`, constantes en `MAYUSCULAS_CON_GUION_BAJO`.
- Atributos privados, `final` si no cambian.
- Validación en el constructor o en el setter, con mensaje concreto:

```java
public Sala(String nombre, int aforo) {
    Objects.requireNonNull(nombre, "ERROR: El nombre no puede ser nulo.");
    if (nombre.isBlank()) {
        throw new IllegalArgumentException("ERROR: El nombre no puede estar vacío.");
    }
    if (aforo <= 0) {
        throw new IllegalArgumentException("ERROR: El aforo debe ser mayor que 0.");
    }
    this.nombre = nombre;
    this.aforo = aforo;
}
```

- `NullPointerException` (con `requireNonNull`) para nulos, `IllegalArgumentException` para valores no válidos y la excepción propia del proyecto si la hay.
- En AD, separa como en clase: modelo (dominio y acceso a datos), vista y controlador, cuando el proyecto venga así.
- Javadoc corto en clases y métodos.
