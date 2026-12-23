# NaturalDev

Un ingeniero de apoyo que te llevas a cualquier IDE y a cualquier agente.

> **Estado:** repositorio privado, primera versión. No es un programa que se instale: son instrucciones y conocimiento en Markdown.

## Qué es

Cada vez que empiezas una conversación nueva con un agente, hay que volver a contarle cómo quieres las cosas, y los fallos que ya te corrigieron se repiten. NaturalDev guarda ambas cosas en archivos que cualquier agente puede leer:

- **Cómo trabajar:** leer enunciado y rúbrica, preguntar solo lo que falte, hacer la tarea, revisarla a fondo y explicarla si se lo pides.
- **Qué se ha aprendido:** reglas para no repetir errores.

Cubre Java (con Programación de Servicios y Procesos, PSP, y Acceso a Datos, AD), Python, JavaScript/TypeScript, C#, un archivo para cualquier otro lenguaje e informes en Google Docs. Las reglas de Java, PSP y AD salen de correcciones reales; las del resto son principios y fallos típicos.

## Para quién

- Su autor, para sus prácticas y proyectos.
- Otras personas que estudian o programan y quieren el mismo apoyo. Si aún no tienen nada aprendido, el agente parte de las buenas prácticas y del enunciado.

## Cómo usarlo fuera de Cursor (o en cualquier parte)

Ten el repositorio clonado. Instrucciones cortas en [LEEME.md](LEEME.md).

**1. Abrir este repositorio en el IDE.** Pide al agente que lea `AGENTS.md` y `conocimiento/`, pásale el enunciado y la rúbrica e indica la carpeta donde va la tarea.

**2. Trabajar en el proyecto de la tarea y apuntar a NaturalDev** (recomendado: el conocimiento queda en un solo sitio):

```text
Lee y sigue <ruta>/NaturalDev/AGENTS.md. Este es el enunciado y esta la rúbrica: ...
```

Para no repetirlo, pon esa primera frase en el archivo de instrucciones del proyecto (`AGENTS.md` o el que use tu herramienta). Si ya existe, añade la línea sin borrar lo que hay.

**3. Copiarlo.** Si el agente no puede leer fuera del proyecto, copia `AGENTS.md` **y** la carpeta `conocimiento/` juntos. Lo que se aprenda ahí tendrás que devolverlo a este repositorio. Al entregar, incluye solo lo que pida el enunciado.

**Chat sin acceso a archivos:** adjunta `AGENTS.md`, `conocimiento/general.md` y los archivos de `conocimiento/` que apliquen.

Algunas herramientas leen `AGENTS.md` solas; si la tuya no, basta con pedírselo. En Cursor hay además una skill (`.cursor/skills/naturaldev/`), un extra que solo remite a estos mismos archivos.

## Contenido

```text
NaturalDev/
├── LEEME.md                     Cómo usarlo en cualquier IDE o chat
├── AGENTS.md                    Instrucciones para cualquier agente
├── conocimiento/
│   ├── README.md                Índice y cómo guardar correcciones
│   ├── general.md               Principios cuando no hay nada previo
│   ├── estilo-codigo.md         Código claro, como el de clase
│   ├── cualquier-lenguaje.md    Reglas para todo código
│   ├── java-psp-ad.md           Reglas de Java, PSP y AD
│   ├── segundo-trimestre.md     Riesgos previsibles de PSP y AD
│   ├── python.md
│   ├── javascript-typescript.md
│   ├── csharp.md
│   ├── revision-entrega.md      Lista de revisión
│   ├── google-docs.md           Redacción, formato y paso a PDF
│   └── plantilla-informe.md     Plantilla para pegar en Google Docs
└── docs/
    └── PLAN.md                  Plan del producto
```

## Cuando llegue una corrección

El texto completo se guarda en el repositorio privado de la asignatura y aquí solo la lección reutilizable. El procedimiento está en [conocimiento/README.md](conocimiento/README.md).

## Privacidad

Aquí solo hay reglas. Las correcciones, notas y material de cada curso se guardan en repositorios de apuntes aparte, que deben ser privados, y no se copian a este.

## Siguientes pasos

1. Usarlo en la próxima tarea de PSP o AD y anotar qué le falta.
2. Probarlo con un agente distinto y en otro IDE.
3. Ver [docs/PLAN.md](docs/PLAN.md) para las fases siguientes.

## Licencia

[MIT](LICENSE) © 2026 Iván Martín Molina
