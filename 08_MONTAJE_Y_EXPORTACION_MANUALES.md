# 8 · Montaje y exportación manuales

Este documento explica acciones que realiza el usuario. La IA puede preparar la tabla de montaje y ayudarte a interpretar el resultado.

## Recuperar y ordenar

1. Abre el proyecto correcto y revisa el formato del lienzo.
2. Ve a Media Library → My Media → **My AI Videos** para los clips generados. La carpeta Videos o la pestaña Video pueden contener otro material y no equivalen a My AI Videos.
3. Identifica cada clip por imagen, prompt, nombre o registro. El orden en que termina de renderizar no es el orden narrativo.
4. Usa el menú contextual del clip → Add to Timeline cuando exista. Comprueba que aparece una sola copia en la posición prevista antes de añadir el siguiente.
5. Revisa que están todas las escenas y guarda el proyecto.

Para un montaje de clips consecutivos, Auto Align Clips puede cerrar huecos. Después comprueba orden y sincronía. En un montaje ya ajustado a una locución larga, una alineación automática puede mover los cortes fuera de sus tiempos; consérvalos y ajusta manualmente según 06.

## Tres disposiciones de audio

| Caso | Qué hay en la línea de tiempo | Qué revisar |
| --- | --- | --- |
| Narración o diálogo integrado en MP4 | El vídeo ya contiene su voz | No añadir una segunda copia de la misma voz |
| Locución larga sobre imágenes | Vídeos y una pista de voz que atraviesa varios | Silenciar solo audio sobrante de esos vídeos; conservar al presentador si habla |
| Canción sobre acciones | Vídeos y una pista musical | Cortes y movimientos según la canción; evitar diálogo generado accidental |

La carpeta Voiceover vacía no significa que un MP4 carezca de audio. Reproduce un clip o inspecciona su sonido con las herramientas normales del editor. Un altavoz en Mute suele nombrar la acción disponible; verifica si la pista está silenciada antes de cambiarla.

## Uniones y recortes

Comprueba palabras completas, pausas naturales, cambios de voz, continuidad de objetos y duración real. Si separas Audio and Video para recortar un diálogo, aplica el mismo inicio y final a ambas partes. No alinees por separado trozos alternos de dos actores: podrías romper el tiempo de la conversación.

Para un [mini drama de ritmo rápido](16_MINI_DRAMAS.md), localiza en cada clip el primer fotograma con acción útil o el inicio de la primera palabra. Recorta el arranque inmóvil y el tiempo sobrante después de la última acción o palabra. Conserva una pequeña entrada y salida para que no se corten sílabas ni reacciones. Puedes dividir con Cut en el cabezal y borrar cada fragmento sobrante con el menú contextual, o arrastrar los bordes del clip. Según S8, borrar deja un hueco: revisa el resultado y usa Auto Align Clips si ese montaje es de clips consecutivos. S8 actualizó en diciembre el ajuste de zoom: cada ampliación duplicó la escala en su prueba. Si necesitas medirla, divide el ancho de un clip conocido por su duración y vuelve a medir tras cambiar el zoom. Guíate por la regla visible y por la reproducción. Una pausa intencionada de tensión no es material sobrante.

Para una pista continua aprobada, ajusta la imagen a la voz. Si sobra vídeo al final: coloca el cabezal en el final real del audio, selecciona solo el vídeo que cruza ese punto, usa Cut y retira únicamente el fragmento visual sobrante de la línea de tiempo. Conserva el archivo fuente y el audio aprobado.

Si falta imagen, necesitamos más cobertura o replantear su duración. No aceleres la voz ni congeles una escena por defecto para ocultar una planificación corta.

## Vista previa negra

Primero revisa el cabezal: si está después del último clip, el negro puede ser normal. Sitúalo en la **regla de tiempo** dentro de un clip y espera a que se actualice el fotograma. Seleccionar la tarjeta de un clip no siempre mueve el cabezal. Si dentro del rango sigue negro, revisa visibilidad de pista, carga del medio y reproducción del archivo antes de deducir que falló el render.

## Exportar y conservar

1. Guarda el proyecto correcto y verifica su nombre.
2. Revisa el montaje con audio, formato, textos y duración final.
3. Abre Export Video. Elige nombre, MP4 y la calidad/resolución incluida que necesites. Las fuentes suelen elegir High y FullHD; no presupongas dimensiones hasta ver el archivo exportado.
4. Usa Create una vez y espera la cola. Una exportación aceptada **aún no es un vídeo terminado**.
5. Busca el nombre exacto en My Videos cuando termine y abre el resultado.
6. Descarga con el control visible si quieres conservarlo. Comprueba que abre, tiene el formato esperado y se oye.

La interfaz observada por S8 el 18 de diciembre muestra New/Open dentro del menú ≡ en anchuras estrechas; después de New hay que elegir explícitamente el lienzo. El primer Save de ese proyecto abrió Save project con un campo de nombre. El diálogo de exportación ofrecía Create; si ya aparece una caja Progress de un export anterior, Close permite esperar sin detenerlo. My Videos abrió un diálogo con opciones Play y Download. Comprueba los controles de tu cuenta.

Si quieres dos orientaciones o dos estéticas, usa la planificación de [20](20_FOTOS_HISTORIAS_TEMATICAS_Y_FORMATOS.md). Para montaje con una voz clonada en Videosly, consulta [21](21_CLONEVOICE_Y_VIDEOSLY.md).

La orientación del proyecto, generador y medios debe coincidir. Las fuentes trabajan con 9:16 o 16:9; el rango que muestre tu cuenta es el que puedes usar. La exportación y la publicación en la galería son operaciones distintas; para conservar el vídeo no necesitas publicarlo.

El aviso observado por S8 en diciembre ofrecía hasta 50 días de conservación de archivos. Revisa el que muestre VideoExpress en ese momento; no supongas almacenamiento indefinido. Conserva también guion, referencias y prompts de las escenas aprobadas.

Procedencia: S1 §8–9, S2 montaje, S3 §7–8, S5 §10–13, S6 §15–18 y S7 pasos 5–7. La revisión del cabezal y la carpeta correcta incorpora la experiencia del proyecto Enodi, identificada en 13.
