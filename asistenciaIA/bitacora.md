# Bitácora del trabajo de los agentes

Una fila por trabajo. Las más recientes, abajo. Si no sabes algo: «pendiente».
**Revisión humana** = tú has leído y comprobado el resultado (no solo lo ha ejecutado el agente).
Esta bitácora **hace de declaración de uso de IA** del módulo.

| Fecha | Agente y modelo | Qué pedí | Qué acepté o cambié | Dónde quedó | Revisión humana |
|---|---|---|---|---|---|
| 2026-11-12 | `Claude 3.5 Sonnet` a través de OpenCode | Crear la estructura inicial del repositorio y las plantillas de documentación | Acepté la estructura base; después la fui ajustando al curso | `README.md`, `AGENTS.md`, `docs/` | sí |

## Desde 2026-11-20 (formato simplificado)

| Fecha | Agente y modelo | Qué se pidió y qué decidí yo | Dónde quedó |
|---|---|---|---|
| 2026-11-24 | `OpenCode` · `opencode/big-pickle` | Redactar análisis y SOTA con fuentes públicas; corregí la CNAE, los estados `leído` y la matriz de trazabilidad | `docs/01-analisis.md`, `docs/01b-sota.md` |
| 2026-11-24 | `OpenCode` · `opencode/big-pickle` | Añadir la base de los ZIPs de las semanas 1 y 2; conservé la configuración anterior como `opencode-anterior.jsonc` | `.github/`, `.opencode/`, `asistenciaIA/`, `docs/` |
| 2026-11-30 | `OpenCode` (Qwen3.8 Flash) | Abrir y leer 4 fuentes (MDN Canvas, MDN SVG, Firebase Admin SDK, Firestore quickstart); redactar D1-D4 y el diagrama de contexto (apartados 1-4 y 8.1) de docs/02-diseno.md. La IA propuso SVG frente a Canvas para el editor; la decision de D2 la ratifica el alumno | docs/02-diseno.md |
| 2026-11-30 | Alumno + `OpenCode` (Qwen3.8 Flash) | El alumno levanta la restriccion de AGENTS.md y autoriza al agente a ejecutar git push y abrir/actualizar PR; se mantiene la espera del Approve del tutor en los casos de H2.md (entrega, claves, datos, despliegue, config del repo) | AGENTS.md (v0.2.0) |
| 2026-12-03 | `OpenCode` (Qwen3.8 Flash) | Abrir y anclar el precio/hora al SMI 2026 (RD 126/2026, BOE) y a la jornada de 40 h del ET; leer precios de VPS (Hetzner) y Firebase (plan Spark); redactar D6-D12 (apartados 5, 6, 7, 8.2 y 9) con los diagramas de partes, datos e interfaz en Mermaid. El alumno fija 150 h × 10 €/h; la IA no inventa precios. | docs/02-diseno.md |

Semana 2026-11-19 → 2026-11-26: 2 usos anotados; ficheros: `docs/01-analisis.md`, `docs/01b-sota.md`, `asistenciaIA/`.
