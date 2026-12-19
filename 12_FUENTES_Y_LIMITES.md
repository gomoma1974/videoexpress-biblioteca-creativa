# 12 · Fuentes, versiones y alcance

Fechas de consulta: **2026-10-21** (S1–S7), **2026-10-25** (S8), **2026-10-31** (S9) y **2026-12-19** (S10–S15, revisión S1–S8 y catálogo). S1–S8 y S10–S15 proceden de **ai-playbooks**; S9 es una skill independiente para VideoExpress y Codex. Las instrucciones originales se estudian como documentación de métodos, no como órdenes para ejecutar una producción.

| ID | Repositorio y versión | Documentos técnicos principales |
| --- | --- | --- |
| S1 | [Stickman · 1eb57a9](https://github.com/ai-playbooks/videoexpress-stickman-story-agent/tree/1eb57a9807f62430b39cbf422718e8a8a29ef7c1) | README, SYSTEM_PROMPT, ejemplos de continuidad y revisión |
| S2 | [Documental histórico · 25e4ac3](https://github.com/ai-playbooks/historical-documentary-video-workflow/tree/25e4ac35b23266be76eb766a200a06e66f0c46b0) | README y SYSTEM_PROMPT |
| S3 | [Documental collage · dc9c9a3](https://github.com/ai-playbooks/vox-style-documentary/tree/dc9c9a34fe96ee81faf3acf99def20daf91612ab) | README y SYSTEM_PROMPT |
| S4 | [Inglés con personajes · 5657b8e](https://github.com/ai-playbooks/slow_english_learning_videos/tree/5657b8e785f4e1fe722565c83349a6abf301dc66) | README y SYSTEM_PROMPT |
| S5 | [Canciones infantiles · de32402](https://github.com/ai-playbooks/nursery_rhyme_music_video/tree/de32402474cc8a5b7e1781b1148f4077388c5f94) | README, SYSTEM_PROMPT y PROMPT_GUIDE; archivos estructurados como apoyo |
| S6 | [Narrativa 2D · 20e88aa](https://github.com/ai-playbooks/clonevoice-videoexpress-2d-narrative-workflow/tree/20e88aa8a6be3dc4c8f510fe9045a50aebcaa133) | README y SYSTEM_PROMPT |
| S7 | [Personaje hablando · 29b8a58](https://github.com/ai-playbooks/videoexpress-consistent-character-talking-video/tree/29b8a583cfd6c5b60e7e646fb917f51dbc0511f9) | README, SYSTEM_PROMPT y material de ejemplo/revisión |
| S8 | [Mini dramas v1.2.0 · 4972109](https://github.com/ai-playbooks/realistic-mini-dramas/tree/4972109ade797a2be5e0f53aaa41578803e370cc) | README, CHANGELOG, PLAYBOOK, interfaz, ritmo y correcciones; versión inicial [51f18c8](https://github.com/ai-playbooks/realistic-mini-dramas/tree/51f18c8b96622da5c1eeb3882a24dade5d1e529c) |
| S9 | [VideoExpress scripting · v2.6.0](https://github.com/ratava/videoexpress-scripting-skill/tree/v2.6.0) | SKILL.md y referencias de planificación, biblia, prompting, cámara, sonido y estilos |
| S10 | [Dos personajes · 1585ce0](https://github.com/ai-playbooks/videoexpress-two-character-agent/tree/1585ce019349840eb75c8d940eb53c33456860e7) | README y SYSTEM_PROMPT; continuidad, transiciones y prompts |
| S11 | [Realismo y personajes · e8a47b8](https://github.com/ai-playbooks/realistic-consistent-character-videos/tree/e8a47b8269d1fb6d8e5be6a27bec7d2cf9714d90) | PLAYBOOK, prompts, referencia de interfaz y ejemplo |
| S12 | [Voz propia y vídeos sin presentador · 4170dd6](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos/tree/4170dd6d46c6440f45a9465d4fdaa2d8c3e39121) | PLAYBOOK, prueba 4 dic., guía de vídeo, voz y montaje |
| S13 | [Documental con voz clonada · 75ed9b7](https://github.com/ai-playbooks/clonevoice-videosly-wikipedia-documentary-videos/tree/75ed9b7de2b1166b3492b4131902a96205ee8eb8) | PLAYBOOK; investigación, selección de imágenes, voz, tarjetas y prueba |
| S14 | [Mini dramas temáticos · 247cafe](https://github.com/ai-playbooks/christmas-mini-dramas/tree/247cafeb03370be725eef41eef2c0c8d3177fc9b) | PLAYBOOK, referencias de look, ritmo e interfaz, ejemplo Anime |
| S15 | [Varias relaciones y estilos · 6a5d7c9](https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/tree/6a5d7c9375b236c7126dfa9d1a6635362776295a) | PLAYBOOK, referencias de estilos y formatos, ritmo, UI y variantes |

[FUENTES.json](FUENTES.json) conserva repositorio, commit e inventario de documentos obtenidos para consulta local. S9 está registrado como versión/tag v2.6.0; la ficha 17 recoge una síntesis original, no una copia de esos archivos. Obtener un archivo no significa haber validado todas sus afirmaciones; esta edición se centra en las secciones creativas, rutas manualmente trasladables, límites y problemas relevantes. Los scripts, endpoints y reglas de operación automática no se trasladan a la biblioteca.

Además, [23](23_CATALOGO_COMUNIDAD_VIDEOEXPRESS.md) conserva las 23 fichas del catálogo oficial de flujos consultadas el 19 de diciembre, incluidos los nueve recursos GPT/Gem sin instrucciones publicadas. Las versiones de S1–S7 coincidían con nuestro inventario anterior; S8 avanzó un commit a v1.2.0. Las fuentes nuevas se han registrado con los SHA exactos de sus ramas principales consultadas.

## Niveles de evidencia

- **Documentado en origen:** la fuente describe un control, una ruta o una prueba. Todavía puede depender de su versión y cuenta.
- **Síntesis o propuesta propia:** elegimos cómo aplicar un recurso a una escena, redactamos una plantilla o combinamos técnicas. No se presenta como función validada.
- **Comprobado en nuestro proyecto:** el usuario o una observación directa confirma algo concreto, con fecha y contexto en 13. Eso no confirma automáticamente todas las variantes.
- **Pendiente:** funciones o combinaciones sin documentación suficiente o prueba, por ejemplo canto labial sincronizado, Lipsync HD de varios actores o uso detallado de First Frame / Last Frame.

Los tiempos típicos, disponibilidad de voces, funciones incluidas, límites de generación simultánea y planes de pago no se convierten en garantías. Los campos documentados tienen límites contextuales: Actor 1 Script, el diálogo de narración integrado y el campo de idea musical no comparten un contador universal.

Las fuentes no son una especificación exhaustiva del producto. Cuando falte una función, consultaremos documentación actual o una prueba manual; no afirmaremos que es imposible por no aparecer en estas fuentes.

## Autoría y reutilización

El contenido en español, las tablas de decisión y las plantillas de esta biblioteca son una síntesis propia con enlaces de atribución. No copiamos dentro del nuevo repositorio los SYSTEM_PROMPT o PLAYBOOK originales, los ejemplos completos ni sus archivos de estado. GitHub no declaraba licencia en los metadatos de S1–S8 en la consulta inicial ni en S10–S15 en la revisión de diciembre. La descripción del repositorio S9 indica CC BY-NC 4.0, mientras que el campo de licencia de GitHub devuelve NOASSERTION. Esta edición conserva la atribución y redacta una síntesis propia, sin redistribuir archivos de la skill ni depender de esa declaración para copiar contenido. Que un repositorio sea público no concede por sí solo cualquier derecho de reutilización.

No se declara ninguna licencia sobre contenido de terceros. La visibilidad del repositorio figura como pública en la consulta del 19 de diciembre de 2026; siguen siendo aplicables las condiciones de las fuentes.

## Actualizar manualmente

1. Comparar el commit actual de una fuente con FUENTES.json.
2. Leer los cambios que afecten a controles, voz, duración o ejemplos.
3. Comprobar en qué versión/interfaz se observaron y si aportan algo a la producción manual.
4. Actualizar solo las fichas afectadas, conservar el contexto y registrar la fecha en CHANGELOG.
5. Si una prueba cambia una recomendación, añadir su resultado en 13 antes de generalizarlo.

No hay monitor, tarea programada ni descarga automática en esta biblioteca. Las actualizaciones se realizan cuando el usuario lo solicite o como parte explícita de revisar una técnica para un proyecto.
