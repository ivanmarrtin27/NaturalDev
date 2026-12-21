# NaturalDev

Entiende y arranca cualquier proyecto en lenguaje natural.

> **Estado:** repositorio privado, en fase de diseño. Todavía no hay código de producto ni nada publicado.

## El problema

Abres un proyecto que no es tuyo (o uno tuyo de hace seis meses) y pierdes un buen rato averiguando qué es, qué hay que instalar, qué comando lo arranca y por qué falla. El README suele estar incompleto o desactualizado.

## La idea

NaturalDev será una herramienta de línea de comandos (nombre provisional: `natdev`) que lee un repositorio y responde en lenguaje claro, en español o inglés:

- **¿Qué es esto y cómo lo arranco?** (`natdev explain`)
- **¿Qué me falta en esta máquina?** (`natdev doctor`)

Cada afirmación irá acompañada de su **evidencia** (el archivo del que sale). Si algo no se puede deducir, lo dirá en vez de inventarlo.

Ejemplo de lo que se busca (ilustrativo, aún no funciona):

```text
$ natdev doctor
Proyecto web con Node.

  OK     Node instalado y compatible        (package.json: engines.node)
  FALTA  Dependencias sin instalar          (no existe node_modules/)
  FALTA  Variable DATABASE_URL sin definir  (.env.example)

Siguiente paso: npm install
```

## Para quién

- **Iván**, para retomar sus proyectos sin tener que recordar cómo funcionaba cada uno.
- Quien se incorpora a un repositorio ajeno.
- Estudiantes y personas que están aprendiendo y se atascan antes de llegar al código.
- Mantenedores que quieren comprobar si su proyecto se entiende desde cero.

## Principios

- **Local primero:** la versión inicial no necesita IA, cuenta ni conexión, y no envía datos fuera.
- **Solo lectura:** no modifica archivos ni ejecuta código del proyecto analizado.
- **Verificable:** sin evidencia no hay afirmación.

## Qué no es

No es un orquestador de agentes de código, ni un IDE, ni un sistema de aprobaciones humanas para agentes. Es una herramienta para que las personas entiendan y arranquen proyectos.

## Estructura

```text
NaturalDev/
├── docs/
│   └── PLAN.md        Plan del producto y del código
├── src/
│   ├── cli/           Comandos y argumentos
│   ├── detectors/     Extraen hechos del repositorio
│   ├── checks/        Comparan esos hechos con la máquina
│   └── report/        Redactan la respuesta
└── tests/
    └── fixtures/      Proyectos de ejemplo para las pruebas
```

## Próximos pasos

1. Cerrar las preguntas abiertas de [docs/PLAN.md](docs/PLAN.md).
2. Montar la base de TypeScript y las pruebas.
3. Construir `explain` y `doctor` para proyectos Node.

## Licencia

[MIT](LICENSE) © 2026 Iván Martín Molina
