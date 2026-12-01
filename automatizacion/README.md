# Fase 5: reporte semanal automatizado (n8n + IA)

Flujo en **n8n** que cada lunes a las 7:00 genera y envía por correo un resumen en español de los segmentos de clientes (RFM, Fase 2).

![Flujo en n8n](flujo_n8n.png)

## Cómo funciona

1. **Disparador semanal** (Schedule Trigger): lunes, 7:00.
2. **Código (JavaScript):** toma la tabla de segmentos RFM de la Fase 2 (clientes e ingreso por segmento) y calcula el porcentaje de clientes y de ingreso de cada uno.
3. **IA (Gemini, Basic LLM Chain):** redacta un resumen de máximo 120 palabras con 2 acciones recomendadas. El prompt le prohíbe inventar cifras, causas o tendencias, porque solo recibe una foto del momento.
4. **Gmail:** envía el resumen por correo.

## Importante

- Los datos son un **corte histórico** (Online Retail II), no una fuente en vivo. El flujo demuestra la automatización; en un caso real, el segundo paso leería datos actualizados (una base de datos o una hoja de cálculo).
- Las cifras del correo salen de los datos; el modelo solo redacta.

## Cómo usarlo

1. En n8n: **Import from file** y elige `flujo_reporte_semanal.json`.
2. Conecta tu propia cuenta de Gmail y un modelo de IA en las credenciales (las credenciales no se incluyen en el archivo).
3. Cambia el destinatario en el nodo de Gmail.

Herramientas: n8n · JavaScript · Google Gemini · Gmail
