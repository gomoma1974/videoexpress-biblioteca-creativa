# 20 · Convertir fotos en personajes, historias temáticas y varios formatos

S14 (Christmas Mini Dramas) y S15 (Bonus Skill) aportan un flujo para convertir la foto de una persona en un protagonista estilizado, generar su historia con una identidad común y preparar 9:16 y 16:9, incluso en dos tratamientos artísticos. La Navidad es el tema por defecto de esas recetas; el método sirve para otros temas, acontecimientos o ambientes.

## Del tema a una historia con corazón

Prepara un tema reconocible (por ejemplo invierno, feria o cumpleaños) con una pequeña guía de ambiente: prendas, tres objetos recurrentes, dos lugares, paleta, luz y sonidos. El tema afecta las circunstancias y el conflicto. Un objeto o detalle mostrado al principio debe reaparecer con una función narrativa.

Secuencia útil para 30–90 s:

- Gancho en plena complicación.
- Deseo claro, indicio visual que más tarde interviene y dos o tres intentos que empeoran la situación.
- Punto bajo, giro preparado por el indicio, una reacción emotiva que respire y desenlace. Puede cerrar con un pequeño remate cómico.
- El protagonista aparece en los momentos decisivos. Alterna acciones y reacciones mudas con frases muy breves. S14 usa unos diez planos para 30 s, quince para 45 s, un giro cerca del 70 % y alrededor de 40 % sin diálogo; prueba esas proporciones según historia e idioma.

## De la foto al ancla individual

Usa una foto propia o autorizada, clara, frontal y de adulto. Si no hace falta una persona real, diseña un protagonista ficticio. Separa la transformación de estilo de la creación del retrato que usarán los planos.

| Estética | Preset Stylize Character, si está disponible | Image Type de Create Video From Prompt |
| --- | --- | --- |
| Dibujo 3D de largometraje | 3D Pixar (nombre del preset de la interfaz) | 3D |
| Realista | Foto original | Photorealistic (Cinematic) |
| Anime | Anime | 2D |
| Cómic | Comic Book | 2D |
| Acuarela | Watercolor | Other |
| Línea | Line Art | 2D |
| Cartoon 2D | Smart Edit (alternativa documentada, pendiente de validación) | 2D |
| Otros acabados (arcilla, fieltro, pixel art) | Smart Edit (alternativa pendiente) | Other |

Pasos de la fuente:

1. Media Library → My Media → Images → Upload file: incorpora la foto autorizada con un nombre inequívoco.
2. Create with AI → Stylize Character. Selecciona la foto, el preset del estilo, crea imagen y guarda el resultado que conserva identidad. Para realismo usa la foto original. Si no existe preset, S14 propone Smart Edit con el acabado escrito, pero su ruta no está verificada en vivo; si no está disponible, ensaya una referencia original adecuada.
3. Abre Create Video From Prompt. Selecciona Image Type antes de Use Creative mode, que puede bloquear el selector. S14/S15 activan Creative mode para todas sus estéticas y desactivan la mejora automática. Activa Consistent Character y usa solo la imagen del protagonista como referencia.
4. Genera un retrato individual del pecho hacia arriba con el vestuario definitivo, fondo sencillo, expresión neutra y ojos reconocibles. Compara con la foto o el diseño de origen. Selecciona el resultado correcto y usa Save Image en el carrusel. Localiza el ancla en My AI Images; el nombre mostrado puede ser el principio del prompt. Repite con cada personaje y cada estética.
5. En escenas posteriores usa el ancla, que ya tiene el vestuario y acabado de la película, como referencia. Si hay un único personaje, quita referencias que no deban aparecer. Para animales, un ancla de cuerpo completo puede ser más apropiada.

Los autores registran problemas de semejanza con fotos lejanas, y de encuadre cuando el retrato incluye pantalones o zapatos en texto. Para primer plano conserva una segunda versión fija de la ficha con solo cara, pelo, ropa visible y accesorios por encima del pecho. En plano medio o general utiliza la ficha completa. Así evitas que el modelo abra la cámara para mostrar las prendas mencionadas. Si una herramienta rechaza una foto por identidad, edad o consentimiento, una descripción de la misma persona no sustituye una referencia válida.

## Guía de estilo y voz

Define el acabado con materiales, línea, proporciones, tipo de piel o sombreado, detalles de ropa, paleta y luz. Usa una descripción larga estable para imágenes y una frase corta equivalente para movimiento. Ejemplos propios:

| Estética | Rasgos para el prompt |
| --- | --- |
| 3D animado | formas legibles, materiales mates, ojos expresivos con reflejos y ropa con tejido visible |
| Realista | proporciones naturales, textura de piel, luz práctica motivada, profundidad de campo moderada |
| Anime | línea limpia, cel shading, reflejos de ojos y fondos pintados |
| Cómic | tinta de contorno, tramas, masas de sombra gráfica |
| Acuarela | lavado translúcido, grano del papel y bordes húmedos |
| Dibujo de línea | líneas firmes, pocos acentos de color, composiciones claras |
| Cartoon 2D | formas expresivas, color plano y fondo dibujado coherente |

La descripción vocal estable puede diferenciar edad, altura, textura, velocidad y acento. Para animación, dirige la interpretación expresiva y, para realismo, una dicción y actuación naturales. Una voz diseñada desde texto no es la voz real de la persona fotografiada. Mantén una etiqueta corta con rasgos observables por personaje; úsala antes de cada línea.

S14/S15 generan acción sin diálogo de 4 s y con diálogo de 5 s antes de recortar. Se usa una acción por plano, movimiento desde el comienzo y una sola persona hablando, con una frase orientativa de 4–8 palabras. Mantén Advanced Mode encendido, Manual Video Length ajustado, Video Only apagado y mejora automática de imagen/vídeo apagada. Narration y Lipsync HD se dejan apagados para su habla nativa. Selecciona formato y referencia antes de generar.

## Variaciones de una misma historia (S15)

| Variante | Relación | Estética |
| --- | --- | --- |
| A | 9:16 | Principal |
| B | 16:9 | Principal |
| C | 9:16 | Segunda (por defecto realista en S15) |
| D | 16:9 | Segunda |

Selecciona solo las que necesite el proyecto. Se comparten guion, líneas vocales, intención, lista de planos y transiciones. Por cada estilo se diseña la apariencia y se crea un ancla por personaje; las anclas se pueden aprovechar entre relaciones de aspecto del mismo estilo. Por cada relación y estilo, replantea las imágenes iniciales y los encuadres (p. ej. personajes verticalmente escalonados en 9:16 o separados lateralmente en 16:9). La receta genera clips y proyectos independientes para esas composiciones. Preparar dos o cuatro versiones completas puede implicar aproximadamente dos o cuatro veces el trabajo y las generaciones, según lo que ya exista. El usuario decide si basta una versión recortada o necesita nueva composición.

| Plano | Acción y frase (compartidas) | 9:16 | 16:9 |
| --- | --- | --- | --- |
| S01 | Un personaje levanta un objeto que sorprende al otro | Rostros a distinta altura y objeto en zona central | Plano medio de ambos, separados horizontalmente |
| S02 | El objeto revela un indicio sin habla | Detalle central y reacción superior | Detalle a un lado con reacción legible al otro |

Cada versión debe mantener todos los elementos importantes dentro de su zona segura. Ajusta los selectores de formato del generador y del editor. La prueba del 18 de diciembre incluyó ambos formatos y un estilo 3D, pero los distintos estilos y una película completa en cuatro variantes siguen pendientes de prueba en nuestra cuenta. Usa nombres claros por formato y estilo, y registra qué imágenes, clips y proyecto pertenecen a cada versión.

## Ejemplos originales

**Prompt de ancla (imagen, ejemplo):**

    A clay-styled animated character portrait of an adult woman with oval face, dark auburn wavy hair, warm brown eyes, a slight dimple and round amber glasses. She wears a forest-green knitted cardigan over a cream shirt, in a softly modeled clay aesthetic with subtle handmade textures. Medium close-up from the chest upward, head slightly turned, calm closed lips, plain warm-grey studio backdrop and diffused light from the left. Her likeness is preserved while the materials and wardrobe match the story.

**Prompt de vídeo (plano de una sorpresa, ejemplo):**

    The woman with auburn waves and amber glasses immediately lifts the little lantern in both hands and catches her breath; a warm glow touches her cheeks. Her eyebrows rise and she says softly in Spanish, "¡Todavía funciona!" The camera stays at chest height and eases toward her expression. Quiet wind and the lantern's faint click accompany the movement. The spoken words are heard as dialogue only, with the picture free of captions and lettering.

Revisa el retrato, las manos, el objeto, la semejanza, la actuación, la voz, las palabras completas y cualquier texto dibujado accidentalmente. Los subtítulos editoriales, si se quieren, se pueden añadir después. Para montar, identifica planos por etiquetas de organización, selecciona la relación correcta, ordena, recorta solo el sobrante y usa Auto Align Clips para cerrar huecos cuando convenga. S8 actualizó las instrucciones de guardado y exportación ([16](16_MINI_DRAMAS.md)).

Fuentes: [S14, Christmas Mini Dramas v2.1.0](https://github.com/ai-playbooks/christmas-mini-dramas/tree/247cafeb03370be725eef41eef2c0c8d3177fc9b); [S15, Bonus Skill v1.1.0](https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/tree/6a5d7c9375b236c7126dfa9d1a6635362776295a); sus guías de estilo, interfaz, ritmo, resolución de problemas y ejemplos. Los controles reflejan la documentación de diciembre y pueden cambiar.
