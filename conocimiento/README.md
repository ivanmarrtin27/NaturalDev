# Conocimiento

Lo que se ha aprendido haciendo tareas y leyendo correcciones, escrito como reglas que se pueden volver a usar. El detalle de cada curso (correcciones, notas, material) vive en los repositorios privados de apuntes, no aquí.

## Índice

| Archivo | Cuándo leerlo |
|---|---|
| [general.md](general.md) | Siempre, y sobre todo cuando no hay correcciones previas |
| [revision-entrega.md](revision-entrega.md) | Antes de dar una tarea por terminada |

**Si hay código:**

| Archivo | Cuándo leerlo |
|---|---|
| [estilo-codigo.md](estilo-codigo.md) | Siempre que se escriba código |
| [cualquier-lenguaje.md](cualquier-lenguaje.md) | Siempre que se escriba código, haya o no archivo del lenguaje |
| [java-psp-ad.md](java-psp-ad.md) | Java, Programación de Servicios y Procesos (PSP) o Acceso a Datos (AD) |
| [segundo-trimestre.md](segundo-trimestre.md) | Sockets, servicios en red, seguridad, Hibernate, otras bases de datos o Spring Boot |
| [python.md](python.md) | Python |
| [javascript-typescript.md](javascript-typescript.md) | JavaScript o TypeScript |
| [csharp.md](csharp.md) | C# |

**Si hay informe o documento:**

| Archivo | Cuándo leerlo |
|---|---|
| [google-docs.md](google-docs.md) | Informes y documentos |
| [plantilla-informe.md](plantilla-informe.md) | Para empezar un informe |

## Cuando llega una corrección

Se actualizan **dos sitios**: el repositorio de la asignatura (texto completo) y NaturalDev (solo la lección).

1. **Repositorio de la asignatura:** `Apuntes-PSP` para PSP y `Apuntes-AD` para AD. Para otra asignatura, su repositorio privado; si no hay, pregunta.
2. **Comprueba que es privado** antes de subir nada: `gh repo view <usuario>/<repositorio> --json visibility`. Si es público o no puedes comprobarlo, no hagas `push` y avisa.
3. **Guarda el texto completo solo allí**, en `curso/feedback/`, y apunta la tarea en `curso/README.md`. Haz `commit` en ese repositorio y `push`.
4. **Destila en NaturalDev** las lecciones reutilizables, siguiendo el apartado de abajo. Si es del 2.º trimestre, actualiza [segundo-trimestre.md](segundo-trimestre.md).
5. **Revisa `git diff`:** sin notas, nombres, datos personales ni frases copiadas. Haz `commit` y `push` en NaturalDev.
6. Di qué se ha guardado en cada sitio y qué no se ha podido hacer.

## Cómo añadir una lección

1. Búscala primero. Si ya existe, mejórala en vez de repetirla.
2. Escríbela como una orden concreta: qué hacer y, si ayuda, cómo comprobarlo.
3. Ponla en su archivo y apartado. Para un lenguaje o módulo nuevo, crea un archivo y añádelo al índice y a `AGENTS.md`.
4. Si es una manía de un profesor o de un curso concreto y no una regla general, márcala con **(curso)**.

Ejemplo:

> - Si la consulta que protege un borrado falla, cancela el borrado. Compruébalo quitando la tabla en una copia de la base de datos.

## Qué no se guarda

- Notas, calificaciones ni datos personales.
- Texto de las correcciones copiado tal cual.
- Capturas, PDF de programaciones ni material del profesor.
- Soluciones completas o código entregado.
- Direcciones de servidores, usuarios ni contraseñas.

## Para usuarios nuevos

Las reglas técnicas sirven en general. Las marcadas como **(curso)** salen de un curso concreto: aplícalas solo si tu profesor pide lo mismo. Lo que aprendas tú puedes añadirlo con el mismo formato.
