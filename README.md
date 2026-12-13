# Calificador — Inventario de Autoestima de Coopersmith (Forma Escolar)

Herramienta web estática (100 % sin conexión, en un solo archivo `index.html`) para aplicar, calificar e interpretar el **Inventario de Autoestima de Coopersmith, Forma Escolar** (Coopersmith, 1967), en la **adaptación peruana de María Panizo (1985)** y con los baremos del manual de escolares de secundaria de Arequipa (N = 5 852).

## Características principales

- **58 enunciados completos** de la adaptación peruana de María Panizo (1985), con vista en lista continua o en 3 columnas (1–20, 21–40 y 41–58) y entrada rápida por teclado.
- **Motor de calificación fiel al manual**:
  - 4 subescalas (**Sí mismo general** 26 ítems, **Social–pares** 8, **Hogar–padres** 8, **Escuela** 8) y **Escala de Mentiras L** (8 ítems, no suma al total).
  - Fórmula total: `(SM + SOC + H + SCH) × 2` (máximo 100).
  - Validación por Escala L (`0–4` consistente, `5` dudable, `6–8` invalidado) y advertencia sobre el ítem 36.
  - Percentiles y rangos (Baremo I, pp. 9–11), eneatipos por área y total (Baremos I–V, pp. 12–14), eneatipo total por edad (Baremo VI, p. 15) y categorías de Panizo (1985).
  - Selector transparente para la errata impresa del ítem 21 (clave corregida **F** por defecto vs. literal **V** del manual p. 7).
- **Pestaña «Cómo se calificó»** con trazabilidad en vivo del caso actual, plantillas de las 5 claves, hoja de corrección filtrable con enunciados completos y resaltado en vivo dentro de los baremos del manual.
- **Informe psicométrico editable** listo para copiar, descargar para Word (`.doc`) o imprimir/guardar en PDF.

## Uso local y despliegue

- Abre `index.html` directamente en cualquier navegador moderno.
- Al ser un sitio estático puro (`index.html` en la raíz), se despliega directamente en **Vercel** sin pasos de compilación.
