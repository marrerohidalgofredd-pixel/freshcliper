# freshcliper

Laboratorio de clipping y distribución de videos (cortos y largos) para TikTok, Instagram y YouTube, con empleados IA organizados por departamentos.

## Idea
- Cada **departamento** = un nicho = una cuenta por plataforma.
- Cada departamento tiene un **encargado** que gestiona a cazador, cortador, editor y publicador, y da el visto bueno final.
- El **núcleo** (director, control de calidad, analista, operaciones, legal) es común a todos.
- Crear un departamento nuevo = copiar `departments/_template` y rellenar su `config.yaml`.

## Estructura
```
core/                  # roles comunes (director, QC, analista, operaciones, legal)
departments/
  _template/           # plantilla para nuevos nichos
  gta-vi/              # piloto
  cocina/              # pendiente
  animales/            # pendiente
  infantil-ia/         # pendiente
sources/streamers.yaml # fuentes autorizadas (permiso de clips)
quality/checklist.yaml # reglas de visto bueno
docs/arquitectura.md
docs/monetizacion.md
```

## Flujo de una pieza
`hallado -> cortado -> editado -> revisión del encargado -> aprobado (QC) -> programado -> publicado -> medido`

## Estado
Fase 0: estructura y reglas. Siguiente: piloto GTA VI.
