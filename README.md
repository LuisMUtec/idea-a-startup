# De una idea a una startup: skills para Claude

Skills para conversar con Claude sobre tu idea de negocio y terminar con un documento de una
página, `mi-startup.md`, con tu problema, tus supuestos, tu cliente, tu propuesta de valor, tu
plan de validación y tu Business Model Canvas. Acompañan el taller **"De una idea a una
Startup: innovación y validación de modelos de negocio"**.

Claude no te dice si tu idea es buena. Te hace las preguntas del taller, una por una, te pide
ejemplos concretos y te ayuda a separar lo que sabes de lo que supones.

## Diapositivas del taller

[De una idea a una Startup](https://claude.ai/artifact/C4kbAD5QPw9VX3Jyst1r1t): las láminas de la
charla, para verlas en el navegador.

## Qué incluye

| Skill | Pregunta que responde |
|---|---|
| `idea-a-startup` | Recorre los seis pasos en orden y arma `mi-startup.md` |
| `startup-problema` | ¿Qué problema existe de verdad, y por qué? (cinco porqués) |
| `startup-idea` | ¿Qué estamos dando por cierto sin haberlo comprobado? |
| `startup-cliente` | ¿Quién, exactamente, tiene este problema hoy? |
| `startup-valor` | ¿Por qué nos elegirían a nosotros y no lo que usan hoy? |
| `startup-validar` | ¿Qué averiguamos primero, y qué le preguntamos a la gente? |
| `startup-canvas` | ¿Cómo creamos, entregamos y capturamos valor? |

## Cómo usarlas

### Con Claude Code

Desde una carpeta nueva para tu idea:

```bash
git clone https://github.com/LuisMUtec/idea-a-startup /tmp/idea-a-startup
mkdir -p .claude/skills
cp -r /tmp/idea-a-startup/skills/* .claude/skills/
```

Abre Claude Code en esa carpeta y escribe:

```
/idea-a-startup
```

También puedes correr un solo paso, por ejemplo `/startup-validar`.

### Sin Claude Code

Abre el archivo `skills/idea-a-startup/SKILL.md` de este repositorio, copia todo su contenido
y pégalo como primer mensaje de un chat nuevo en [claude.ai](https://claude.ai), seguido de tu
idea. Funciona igual con cualquier paso suelto.

## Qué obtienes

Un archivo `mi-startup.md` de una página que puedes llevar a tu equipo o a tu mentor. Además,
`startup-canvas` dibuja tu Business Model Canvas en un archivo `canvas.html` que abres en el
navegador y puedes imprimir o guardar como PDF. Incluye
una sección obligatoria, "Lo que todavía no sabemos", y una bitácora para registrar lo que
aprendes en cada entrevista.

Vuelve a correr `/startup-validar` después de conversar con clientes: Claude te ayuda a separar
lo que la gente hizo de lo que solo opinó, y a actualizar el documento.

## Límites

- Claude no conoce a tus clientes. Si le pides que invente sus dolores, las skills le indican
  que no lo haga; la evidencia la consigues tú, conversando con personas reales.
- Esto no reemplaza a un mentor ni a las bases de tu competencia. Si tus bases piden un
  formato específico, manda ese formato.

## Libros detrás del taller

Running Lean (Ash Maurya), Lean Impact (Ann Mei Chang), Value Proposition Design y Business
Model Generation (Osterwalder y otros), Testing Business Ideas (Bland y Osterwalder) y Lean
Customer Development (Cindy Alvarez).

## Autor

Luis Maquera · [LinkedIn](https://www.linkedin.com/in/luis-maquera/)
