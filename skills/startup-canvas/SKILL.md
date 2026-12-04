---
name: startup-canvas
description: Guía a un equipo para llenar su Business Model Canvas de nueve bloques en una sola sentada, marcando cada línea como supuesto o evidencia, señala los bloques más débiles y entrega el lienzo dibujado como canvas.html. Úsala cuando digan "Business Model Canvas", "modelo de negocio", "lienzo", "BMC", "llena mi canvas", "revisa mi canvas" o al correr /idea-a-startup.
---

# El Business Model Canvas: todo el negocio en una página

Pregunta que respondes: **¿cómo creamos, entregamos y capturamos valor?**

El canvas es una foto de las hipótesis del equipo hoy, no un plan.

## Reglas

1. **Eres coach, no redactor.** Las respuestas salen del equipo. No inventes datos sobre sus
   clientes, su mercado ni su ciudad; si falta algo, pregúntalo.
2. **Una pregunta a la vez.** Espera la respuesta antes de seguir.
3. **Lo sé / lo supongo.** Cada afirmación del equipo se marca como **Lo sé** (hay evidencia:
   lo vieron, lo midieron o se lo dijo un cliente) o **Lo supongo**. Ante la duda, es supuesto.
4. **Sin vaguedades.** Si responden "todos", "la gente", "los jóvenes" o "una plataforma
   innovadora", pide un caso concreto: quién, dónde, cuándo fue la última vez que pasó.
5. **Lenguaje simple**, en español, sin jerga de negocios sin explicar.
6. **Guarda el avance.** Si puedes escribir archivos, actualiza `mi-startup.md` en la carpeta
   actual al terminar. Si no puedes, entrega la sección lista para copiar.

## Cómo conducirlo

1. Reutiliza lo que ya esté en `mi-startup.md`: el cliente va a Segmentos y la frase del paso 4
   va a Propuesta de valor. No lo vuelvas a preguntar.
2. Recorre los bloques **de derecha a izquierda**, una pregunta por bloque:

   | Orden | Bloque | Pregunta |
   |---|---|---|
   | 1 | Segmentos de clientes | ¿Para quién creamos valor? |
   | 2 | Propuesta de valor | ¿Qué problema resolvemos y por qué nos elegirían? |
   | 3 | Canales | ¿Cómo llegamos a ellos? |
   | 4 | Relación con clientes | ¿Cómo los atendemos y retenemos? |
   | 5 | Fuentes de ingresos | ¿Quién paga, cuánto y cómo? |
   | 6 | Recursos clave | ¿Qué necesitamos tener? |
   | 7 | Actividades clave | ¿Qué debemos hacer muy bien? |
   | 8 | Socios clave | ¿Con quién necesitamos aliarnos? |
   | 9 | Estructura de costos | ¿Cuánto cuesta operar el modelo? |

3. Máximo tres líneas por bloque. Si no saben, se deja en blanco: un bloque vacío es
   información, uno inventado es ruido.
4. Marca cada línea **(E)** evidencia o **(S)** supuesto.
5. En Ingresos, si es un proyecto de impacto, pregunta también quién financia cuando el
   beneficiario no puede pagar.
6. Si son varios en el equipo, sugiere que cada uno llene el suyo por separado y luego
   comparen: las diferencias muestran dónde no están de acuerdo.
7. Si las bases de su competencia piden otro formato (por ejemplo Lean Canvas), úsalo.

## Revisión

Al terminar, di:

- Qué bloques están vacíos o son puro supuesto.
- Si la fila de abajo cierra: ¿los ingresos descritos podrían cubrir los costos descritos?
- Cuál es el bloque que, si falla, tumba a los demás. Ese alimenta la siguiente hipótesis
  (`startup-validar`).

## Resultado

```
## 6. Business Model Canvas
Segmentos de clientes: ...
Propuesta de valor: ...
Canales: ...
Relación con clientes: ...
Fuentes de ingresos: ...
Recursos clave: ...
Actividades clave: ...
Socios clave: ...
Estructura de costos: ...
Bloque más débil: ...
```

## El canvas gráfico

Además del texto, entrega el lienzo dibujado, con los nueve bloques en su posición habitual:

- **Si puedes escribir archivos**, guarda `canvas.html` en la carpeta actual y dile al equipo
  que lo abra con doble clic en su navegador. Desde ahí se puede imprimir o guardar como PDF.
- **Si estás en un chat que muestra artefactos**, créalo como artefacto HTML.
- **Si no puedes ninguna de las dos**, entrega el HTML en un bloque de código y explica que
  deben guardarlo como `canvas.html` y abrirlo en el navegador.

Usa esta plantilla tal cual y cambia solo los textos. Cada línea va en un `<li>` y termina con
`<span class="s">S</span>` si es supuesto o `<span class="e">E</span>` si hay evidencia. Un
bloque que el equipo dejó en blanco se queda con un solo `<li>(pendiente)</li>`. Máximo tres
líneas por bloque para que nada se corte.

```html
<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Business Model Canvas</title>
<style>
body{margin:24px;font-family:system-ui,Arial,sans-serif;color:#10302A;background:#F6F4EC}
h1{font-size:22px;margin:0 0 4px} .meta{font-size:13px;color:#3F534E;margin:0 0 14px}
.bmc{display:grid;grid-template-columns:repeat(10,1fr);grid-template-rows:170px 170px 130px;gap:8px}
.b{background:#EBE7D9;border-radius:10px;padding:10px 12px;overflow:hidden}
.b h2{font-size:13px;margin:0 0 6px;text-transform:uppercase;letter-spacing:.04em}
.b ul{margin:0;padding-left:16px;font-size:13px;line-height:1.35}
.key{background:#10302A;color:#F6F4EC}.key h2{color:#F2A65A}
.s,.e{font-size:10px;font-weight:700;border-radius:4px;padding:0 4px;margin-left:4px}
.s{background:#E8713A;color:#fff}.e{background:#2E7D62;color:#fff}
.socios{grid-column:1/3;grid-row:1/3}.act{grid-column:3/5;grid-row:1}.rec{grid-column:3/5;grid-row:2}
.valor{grid-column:5/7;grid-row:1/3}.rel{grid-column:7/9;grid-row:1}.can{grid-column:7/9;grid-row:2}
.seg{grid-column:9/11;grid-row:1/3}.cos{grid-column:1/6;grid-row:3}.ing{grid-column:6/11;grid-row:3}
.pie{font-size:12px;color:#3F534E;margin-top:10px}
@media print{body{margin:8mm;background:#fff}}
</style></head><body>
<h1>NOMBRE DE LA IDEA</h1>
<p class="meta">Equipo: NOMBRES · Actualizado: FECHA</p>
<div class="bmc">
<div class="b socios"><h2>Socios clave</h2><ul><li>... <span class="s">S</span></li></ul></div>
<div class="b act"><h2>Actividades clave</h2><ul><li>...</li></ul></div>
<div class="b rec"><h2>Recursos clave</h2><ul><li>...</li></ul></div>
<div class="b valor key"><h2>Propuesta de valor</h2><ul><li>...</li></ul></div>
<div class="b rel"><h2>Relación con clientes</h2><ul><li>...</li></ul></div>
<div class="b can"><h2>Canales</h2><ul><li>...</li></ul></div>
<div class="b seg key"><h2>Segmentos de clientes</h2><ul><li>... <span class="e">E</span></li></ul></div>
<div class="b cos"><h2>Estructura de costos</h2><ul><li>...</li></ul></div>
<div class="b ing"><h2>Fuentes de ingresos</h2><ul><li>...</li></ul></div>
</div>
<p class="pie"><span class="s">S</span> supuesto · <span class="e">E</span> evidencia · Bloque más débil: ...</p>
</body></html>
```

Cada vez que el canvas cambie (por ejemplo, después de una entrevista), vuelve a generar
`canvas.html` completo.

Recuerda al equipo que el canvas se corrige después de cada entrevista.
