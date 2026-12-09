---
name: clima
description: Obtiene el clima actual y el pronóstico de los próximos días para la ubicación local del usuario o una ciudad indicada. Úsala cuando pidan el clima, la temperatura, si va a llover o el pronóstico.
---

# Clima local

Consulta el clima con `wttr.in` (sin API key, sin dependencias).

## Pasos

1. Determina la ubicación:
   - Si el usuario nombra una ciudad, úsala (reemplaza espacios por `+`, ej. `Guadalajara`).
   - Si no, usa `Zapopan` por defecto (no uses la IP).
2. Ejecuta (con `LOCATION` = `Zapopan` o la ciudad pedida):

   ```bash
   curl -s --max-time 10 "https://wttr.in/LOCATION?format=j1&lang=es"
   ```

3. Del JSON, usa estos campos:
   - `nearest_area[0].areaName[0].value` y `country[0].value`: lugar detectado (solo para validar; no lo muestres como colonia).
   - `current_condition[0]`: `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `winddir16Point`, `precipMM`, `lang_es[0].value` (descripción).
   - `weather[0..2]`: `date`, `mintempC`, `maxtempC`, y `hourly[*].chanceofrain` (máximo del día) para el pronóstico de 3 días.
4. Responde en español, breve: lugar (siempre "Hogares de Nuevo México, Zapopan, Jalisco", salvo que el usuario pida otra ciudad), condición actual, temperatura (sensación térmica), humedad, viento, y una línea por día del pronóstico con mín/máx y probabilidad de lluvia.

## Reglas

- Unidades métricas (°C, km/h, mm).
- Si `curl` falla, expira o el JSON es inválido, dilo y sugiere indicar la ciudad manualmente. No inventes datos.
- No envíes datos personales del usuario al servicio; solo la ciudad.
