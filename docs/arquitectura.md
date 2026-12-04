# Arquitectura

## Núcleo común (core/)
| Rol | Responsabilidad |
|---|---|
| Director general | Reparte recursos, revisa métricas, decide escalar o cerrar departamentos |
| Control de calidad | Aplica `quality/checklist.yaml` a todo lo que sale |
| Analista | Mide vistas, retención, RPM por departamento y realimenta |
| Operaciones | Cola de publicación, horarios, cuentas por plataforma |
| Legal y plataformas | Permisos de streamers, políticas de TikTok/Instagram/YouTube |

## Departamento tipo
| Rol | Responsabilidad |
|---|---|
| Encargado | Gestiona al equipo y aprueba según el checklist |
| Cazador | Monitoriza fuentes del nicho y puntúa los mejores momentos |
| Cortador | Extrae el clip con contexto |
| Editor | Subtítulos, encuadre, transiciones; exporta formato corto (9:16) y largo (capítulos) |
| Publicador | Títulos, descripciones, hashtags, programación |

## Estados de una tarea
hallado, cortado, editado, en_revision, rechazado (con motivo), aprobado, programado, publicado, medido.

## Escalabilidad
- Un departamento es una carpeta con `config.yaml`.
- Las reglas de estilo y calidad viven en configuración, no en código.
- Cada departamento tiene sus propias cuentas y métricas, así se puede cerrar o escalar sin afectar a los demás.
