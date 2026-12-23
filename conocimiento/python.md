# Python

Junto con [cualquier-lenguaje.md](cualquier-lenguaje.md). Son principios y fallos típicos: todavía no salen de correcciones propias.

## Estilo

- El del proyecto o la clase. Si no hay, PEP 8: `snake_case` en funciones y variables, `PascalCase` en clases, `MAYUSCULAS` en constantes.
- Punto de entrada con `if __name__ == "__main__":`.
- Docstrings cortos en módulos, clases y funciones.
- Dependencias anotadas como lo haga el proyecto (por ejemplo, `requirements.txt` o `pyproject.toml`) y en un entorno virtual.

## Validación

- `input()` y los argumentos llegan como texto: quita espacios con `strip()`, comprueba que no está vacío y trata el `ValueError` de `int()` o `float()`.
- Comprueba rangos aparte: `int("-5")` es válido para Python.
- `if not x` mezcla `None`, `0`, `""` y `[]`. Si te importa la diferencia, usa `is None`.
- No uses `assert` para validar datos: se desactiva al ejecutar con `-O`.

## Excepciones y recursos

- Nada de `except:` a secas ni `except Exception: pass`.
- Al relanzar como otro tipo, conserva la causa: `raise MiError("...") from e`.
- Ficheros y conexiones con `with` e indica `encoding="utf-8"` al abrir texto.
- En `sqlite3`, `with conexion:` confirma o deshace la transacción, pero no cierra la conexión.
- En `subprocess`, mira el código de salida (`check=True` o `returncode`).

## Fallos típicos

- Valor por defecto mutable (`def f(lista=[])`): usa `None` y crea la lista dentro.
- `is` para comparar valores: es para identidad; los valores se comparan con `==`.
- Consultas SQL montadas con f-strings: usa los parámetros del conector.
- Dinero con `float`: usa `Decimal` creado desde texto.
- Devolver `None` o `[]` cuando algo ha fallado.
- Datos compartidos entre hilos sin `Lock`; hilos sin `join()`.
- Sangrado que deja un `return` dentro del bucle sin querer.

## Comprobar

- Ejecútalo desde limpio con la versión pedida y prueba las entradas que deben fallar.
- Si el proyecto tiene pruebas o comprobador (`pytest`, `unittest`, `mypy`...), pásalos.
