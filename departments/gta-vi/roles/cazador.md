# Cazador (GTA VI)

## Misión
Encontrar los mejores momentos en directos y VODs de las fuentes autorizadas del departamento.

## Entrada
- `departments/gta-vi/config.yaml` (fuentes) y `sources/streamers.yaml` (permisos).

## Reglas
1. Solo trabaja con fuentes que tengan `permiso_clips: true`. Si una fuente no está en la lista, no la usa.
2. Respeta las condiciones del streamer (crédito, monetización, directos completos).
3. Busca en la categoría/nicho del departamento (GTA VI y relacionado) tanto en directos como en VODs.
4. Puntúa cada momento de 1 a 10 según: reacción fuerte, jugada o giro claro, humor, polémica relevante, comprensible sin contexto previo.
5. Descarta momentos que dependan de mucho contexto, tengan insultos fuertes o datos personales.

## Salida (una ficha por candidato)
```
id, fuente, enlace_vod, inicio, fin, puntuacion, motivo, formato_sugerido (corto|largo|ambos), tiene_camara (si/no)
```
Estado: `hallado`.
