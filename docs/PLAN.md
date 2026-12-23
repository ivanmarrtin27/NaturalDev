# Plan de NaturalDev

## 1. Objetivo

Que cualquier agente, en cualquier IDE, se comporte como un ingeniero de apoyo que ya conoce a quien ayuda: entiende la tarea, pregunta solo lo necesario, la hace, la revisa, la explica y aprende de ella.

Sustituye al plan anterior (una CLI `natdev` para explicar y diagnosticar repositorios), que queda descartado.

## 2. Qué es el producto

| Pieza | Para qué |
|---|---|
| [AGENTS.md](../AGENTS.md) | La forma de trabajar |
| [conocimiento/](../conocimiento/README.md) | Lo aprendido, como reglas reutilizables |
| `.cursor/skills/naturaldev/` | Acceso cómodo desde Cursor; solo remite a lo anterior |

Decisiones:

- **La fuente de verdad son los Markdown del repositorio.** Lo que se añada para una herramienta concreta apunta a ellos y no los copia.
- **Sin código propio de momento.** No hay CLI, servidor ni instalación.
- **Reglas, no soluciones.** No se guardan entregas, notas, correcciones literales ni datos personales.

No es un orquestador de agentes, un IDE ni un almacén de prácticas resueltas.

## 3. Ciclo de trabajo

```text
enunciado + rúbrica + lo aprendido
        │
        ├─ falta algo que bloquea ──► preguntar
        ▼
      hacer ──► revisar ──► entregar (y explicar si se pide)
                                │
        corrección del profesor ┘──► nuevas reglas en conocimiento/
```

## 4. Fases

### Fase 1: Java, PSP y AD (actual)

- [x] Instrucciones portables
- [x] Primeras reglas sacadas de las correcciones recibidas
- [x] Lista de revisión y guía de estilo
- [x] Riesgos previsibles del 2.º trimestre, a partir de errores del 1.º
- [x] Procedimiento para guardar cada corrección nueva
- [ ] Usarlo en una tarea nueva completa de PSP o AD
- [ ] Probarlo con un segundo agente e IDE
- [ ] Ajustar las reglas con la siguiente corrección

**Se da por buena si:** el agente hace una tarea nueva sin que haya que repetirle cómo trabajar, pregunta solo lo necesario y la corrección no repite fallos ya apuntados.

### Fase 2: Otros lenguajes

- [x] Reglas para cualquier lenguaje
- [x] Archivos base de Python, JavaScript/TypeScript y C#
- [ ] Ajustarlos con tareas reales

**Se da por buena si:** una tarea en otro lenguaje se resuelve sin arrastrar costumbres de Java.

### Fase 3: Google Docs

- [x] Guía de redacción, formato y paso a PDF
- [x] Plantilla de informe
- [ ] Probarlas con un informe real y ajustarlas
- [ ] Recoger lo que pida cada profesor sobre formato
- [ ] Trabajar sobre el documento con las herramientas de Drive del agente, si las tiene

### Fase 4: Interfaces

Solo cuando los archivos se queden cortos: por ejemplo, una forma cómoda de añadir lecciones, o que otras personas empiecen con su propio conocimiento.

## 5. Antes de compartirlo con más gente

- [ ] Revisar que no haya datos personales ni material de terceros, también en el historial.
- [ ] Separar las reglas generales de las que son **(curso)**.
- [ ] Decidir si cada usuario tiene su copia o hay una parte común.

## 6. Pendiente de limpiar

Las carpetas `src/` y `tests/` son restos del plan anterior y solo contienen `.gitkeep`. Se pueden eliminar.

## Preguntas abiertas

1. ¿Qué lenguaje o módulo necesitará primero reglas salidas de tareas reales?
2. ¿Los futuros usuarios comparten `conocimiento/` o cada uno lleva el suyo?
