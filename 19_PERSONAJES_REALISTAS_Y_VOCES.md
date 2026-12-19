# 19 · Personas realistas, identidad, interpretación y acento

S11 amplía la consistencia de personajes de [02](02_PERSONAJES_Y_CONTINUIDAD.md) y el habla nativa de [04](04_DIALOGO_Y_SINCRONIZACION_LABIAL.md). Su objetivo es un vídeo de ficción realista, aproximadamente 30 s, con uno o dos adultos de referencia reconocibles y una voz relativamente estable. Los personajes inventados también pueden usar esta disciplina.

## Crear una identidad estable

1. Usa una fotografía frontal, nítida, con el rostro visible, de alguien que haya autorizado su uso. Si la persona tiene varias fotos, selecciona las que coincidan en rasgos estables. Una toma de cuerpo entero puede dificultar la identidad facial.
2. Describe la edad aparente y complexión, forma del rostro, frente y mandíbula, ojos y separación, cejas, nariz, labios, tono y textura de piel, orejas, cabello y señas particulares realmente visibles. No inventes rasgos ocultos. Fija ropa y accesorios para la historia, diferenciando a los dos protagonistas por colores, siluetas y pelo.
3. Escribe una ficha visual completa, de unas 90–140 palabras en la receta S11, y una etiqueta física breve de unas 8–12 palabras para identificar al personaje durante el vídeo. Mantén estable el contenido esencial en imágenes posteriores. Para un primer plano usa la ficha de torso superior de [20](20_FOTOS_HISTORIAS_TEMATICAS_Y_FORMATOS.md) y evita describir prendas fuera del cuadro.
4. Prepara una imagen maestra individual en la estética y vestuario de la película, con una sola persona del pecho hacia arriba. La foto suministra cara y cabello; el prompt define ropa, escenario e iluminación.
5. Compara los resultados con la foto (mandíbula, mejillas, nariz, ojos, edad, piel, cabello). Selecciona la imagen de referencia más fiel antes de construir escenas. No inviertas en muchos clips si falla el ancla.

## Pasos manuales observados por S11

En el editor de noviembre de 2026: Media Library → My Media → Images → Upload file permite incorporar las fotos. En Create with AI → Create Video From Prompt, elige formato, Image Type **Photorealistic (Cinematic)** y activa **Use Creative mode**. Según S11, Creative mode mejoró la semejanza en sus pruebas fotográficas. Si el selector de tipo queda gris, elige tipo antes de activar ese modo. Desmarca la mejora de imagen y vídeo. Activa Use Consistent Character y coloca una foto individual en Reference Photo para generar el ancla. Selecciona una de las imágenes del carrusel. S11 documenta + Consistent Character para convertirla en referencia; las pruebas del 18 de diciembre de S8 y S14 documentan también Save Image y selección posterior desde My AI Images. Usa la opción que muestre tu interfaz.

Para un plano conjunto, coloca las dos anclas en Reference Photo y Reference Photo 2 y descríbelas explícitamente. Para los encuadres individuales conserva la referencia del personaje visible. Mantén fijos lugar, distribución de elementos y luz, además del eje de acción. Antes de cada generación mira la miniatura, el formato y los interruptores. Cuando una modificación de controles cambia o conserva texto en el campo, verifica el prompt completo antes de continuar.

## Habla nativa, actuación y voz

Fija una descripción vocal por actor: edad aproximada de la voz, tesitura, textura, velocidad y acento (idioma explícito). Repite exactamente esa descripción cuando habla. Por ejemplo, para un personaje ficticio:

    The woman with short curly black hair in the forest-green coat speaks Spanish with a natural northern Spanish accent, in a low, gently textured voice at a calm conversational pace: "No era eso lo que esperaba."

No se ha demostrado que esta descripción seleccione una voz clonada concreta. Si el timbre exacto es esencial, consulta [21](21_CLONEVOICE_Y_VIDEOSLY.md); para voz visible con sincronización labial, consulta la ruta de [04](04_DIALOGO_Y_SINCRONIZACION_LABIAL.md) y verifica su audio real.

El oyente debe tener una acción muda concreta: bajar la mirada, asentir o apretar los labios. Una única persona hablando por clip es un buen punto de partida para evitar que ambas bocas se animen. Describe emoción a través de gestos, respiración, postura y cambios del rostro. Escribe las palabras exactas en su idioma y deja un breve instante antes y después de pronunciar. Evita repartir una misma oración entre cortes.

## Dos ritmos de rodaje

| | Plano continuo | Varios planos internos |
| --- | --- | --- |
| Duración de la receta | 5 s | 8 s |
| Habla orientativa | hasta 10 palabras | hasta 16 en total, con una frase corta por plano |
| Propósito | diálogo legible, gesto continuado o emoción sostenida | intervención breve seguida de reacción o detalle |
| Cámara | quieta o movimiento suave mientras habla | 2–3 planos, cada cambio de escala o ángulo descrito en prosa |

Para 30 s S11 prepara cuatro clips de 8 s y recorta cabezas y colas hasta aproximadamente 28–31 s. Cada clip puede empezar por la intervención en la composición que ya fija la imagen inicial; un corte posterior muestra la reacción del oyente o un detalle. Introduce los cortes de forma natural en el párrafo de Video and Audio Prompt (por ejemplo “A hard cut reveals a close-up of…”), reidentifica a las personas con la misma etiqueta visible y conserva dirección de luz, espacio y sonido. La mejora automática de vídeo puede modificar cortes y descripciones, según S11; prueba desactivada.

En esta ruta, Advanced Mode y Manual Video Length están encendidos, Video Only (No Sound) apagado, y las opciones de Narration y Lipsync HD apagadas porque el habla se genera dentro del vídeo. Ajusta la duración después de activar el control. La receta de octubre de S10 usaba Creative mode apagado; la de S11 lo enciende por su objetivo de fidelidad a fotografías. No generalices un ajuste a todos los estilos.

## Plantilla original de preparación multishot

**Imagen inicial:** plano medio de la persona de la chaqueta verde a la izquierda; hombre de pelo canoso y camisa beige a la derecha, ambos frente a un mapa doblado sobre una mesa. Repite sus fichas de identidad, luz y distribución exacta del lugar. Elige una composición en que el hablante ya esté visible.

**Video and Audio Prompt:**

    In a medium two-shot, the woman with short curly black hair and a forest-green coat steadies the folded map with her fingertips, looking at the man in the beige shirt. She takes a short breath and speaks Spanish with a natural northern Spanish accent, in a low, gently textured voice at a calm conversational pace: "La salida está detrás de nosotros." He listens with his lips closed, his fingers pausing over the map. A hard cut reveals an eye-level close-up of the grey-haired man in the beige shirt as his eyebrows rise and he turns his eyes toward the entrance. The camera stays still. A final detail shot shows his hand gently refolding the same map. Paper rustles in the quiet room; no music or on-screen dialogue.

## Diagnosticar fallos

- Semejanza débil: mejora el ancla, revisa foto, Creative mode y rasgo que se desvió. Reprueba antes de las demás escenas.
- Mezcla de rostros: comprueba orden de referencias, etiquetas, diferencias visuales y posición en pantalla; reduce a un plano individual si no se sostiene.
- Voz o acento cambiante: repite el ancla vocal sin variaciones, comprueba los ajustes y la frase, selecciona el mejor clip escuchándolo.
- Cambio de plano omitido: describe el corte explícito, reduce el número de movimientos y revisa la mejora automática.
- Texto dibujado sobre un diálogo: mira el vídeo y regenera si afecta al plano, indicando que la frase se oye y no se muestra escrita.
- Duración excesiva: recorta silencios sobrantes en montaje sin cortar la última sílaba o una reacción importante.

Fuente: [S11, PLAYBOOK y referencias](https://github.com/ai-playbooks/realistic-consistent-character-videos/tree/e8a47b8269d1fb6d8e5be6a27bec7d2cf9714d90). El mapa de interfaz identifica observaciones del 6 de noviembre. Sus números, estilo y formatos son de esa receta; la fidelidad y el acento deben comprobarse en cada generación.
