# Plan inicial de NaturalDev

Estado: **propuesta**. Antes de escribir código de producto hay que validar este documento y responder las [preguntas abiertas](#preguntas-abiertas).

## 1. Objetivo

Que una persona pase de «acabo de clonar esto» a «lo tengo funcionando» sabiendo qué hace cada paso.

## 2. Concepto

Una CLI (`natdev`, nombre provisional) que analiza un repositorio local y explica en lenguaje natural qué es, cómo se arranca y qué falta en la máquina, citando de dónde sale cada dato.

### Diferencia frente a lo que ya existe

| Alternativa | Limitación que NaturalDev intenta cubrir |
|---|---|
| README del proyecto | Puede estar incompleto o desactualizado |
| Devcontainers o gestores de versiones | Sirven si el proyecto ya los ha configurado |
| Preguntar a un asistente de IA | La respuesta puede variar o inventarse comandos |

El riesgo principal es precisamente el último: un asistente de IA ya puede responder «¿cómo arranco esto?». NaturalDev solo merece la pena si es **determinista, funciona sin conexión y demuestra cada afirmación**. Si en las pruebas reales no aporta más que preguntar a un asistente, habrá que replantear el enfoque.

No entra en el alcance: orquestar agentes de código, hacer de IDE ni gestionar aprobaciones para agentes.

## 3. Comandos

| Comando | Qué responde | Versión |
|---|---|---|
| `natdev explain [ruta]` | Qué es el proyecto, stack y pasos para arrancarlo | 0.1 |
| `natdev doctor [ruta]` | Qué falta: herramientas, versiones, dependencias, variables | 0.1 |
| `natdev explain --json` | La misma información para otras herramientas | 0.2 |
| `natdev ask "¿cómo paso los tests?"` | Preguntas libres sobre los hechos detectados | 0.3 |

## 4. Arquitectura

```text
repositorio ──► detectors ──► modelo de hechos ──► checks ──► report ──► terminal
```

- **`src/detectors/`**: leen archivos (`package.json`, lockfiles, `.env.example`, `README`...) y producen hechos. No ejecutan nada del proyecto.
- **`src/checks/`**: comparan los hechos con la máquina (¿está la herramienta?, ¿coincide la versión?, ¿están las dependencias?).
- **`src/report/`**: convierte hechos y resultados en texto claro, con plantillas en español e inglés.
- **`src/cli/`**: argumentos, códigos de salida y formato.

Cada hecho lleva su procedencia:

```json
{
  "tipo": "comando.arranque",
  "valor": "npm run dev",
  "evidencia": { "archivo": "package.json", "clave": "scripts.dev" },
  "certeza": "declarado"
}
```

`certeza` distingue lo **declarado** en un archivo de lo **deducido** por convención.

## 5. Stack propuesto

- **TypeScript sobre Node 22 o superior.**
- Argumentos con `util.parseArgs` y pruebas con `node:test`, ambos integrados en Node, para tener las mínimas dependencias posibles.
- Sin base de datos, sin servidor y sin IA en 0.1 y 0.2.

Rust sería la alternativa si fuera prioritario repartir un único ejecutable sin requerir Node.

## 6. Seguridad y privacidad

- Nunca ejecutar scripts del repositorio analizado. Las comprobaciones solo llaman a una lista cerrada de herramientas (por ejemplo, `node --version`), resueltas desde el `PATH` y nunca desde la carpeta analizada.
- De los archivos `.env` se leen solo los nombres de las variables; los valores no se guardan ni se muestran.
- Sin telemetría.
- Si en 0.3 se usa un modelo de IA, será opcional, se avisará de qué se envía y nunca se incluirán secretos.

## 7. Hitos

### 0.1 — Proyectos Node
- [ ] Base de TypeScript, pruebas y `package.json` con `"private": true`
- [ ] Detectores de `package.json`, lockfiles y `.env.example`
- [ ] Comprobaciones de Node, gestor de paquetes, dependencias y variables
- [ ] `explain` y `doctor` en español
- [ ] Proyectos de ejemplo en `tests/fixtures/`

**Se da por buena si:** en 5 proyectos reales se llega a arrancarlos siguiendo su salida, y no hace ninguna afirmación falsa.

### 0.2 — Más stacks
- [ ] Python y Rust
- [ ] Salida `--json`
- [ ] Salida en inglés
- [ ] Repositorios con varios proyectos dentro

### 0.3 — Preguntas en lenguaje natural
- [ ] `natdev ask` sobre el modelo de hechos
- [ ] Modelo de IA opcional, siempre citando evidencia

### Más adelante
Extensión de editor, aviso en CI cuando el README contradiga al proyecto y publicación del paquete (comprobando antes que el nombre esté libre).

## Preguntas abiertas

1. ¿Te encaja este enfoque, o prefieres otro (por ejemplo, notas de ingeniería o generación de proyectos nuevos)?
2. ¿Qué stacks usan tus proyectos? Eso decide qué se soporta primero.
3. ¿TypeScript/Node, o prefieres Rust para distribuir un único ejecutable?
