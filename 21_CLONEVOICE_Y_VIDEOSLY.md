# 21 · Voz propia en vídeos sin presentador: CloneVoice, VideoExpress y Videosly

S12 (Your Voice, Your Video) combina tres aplicaciones. CloneVoice suministra una voz autorizada; VideoExpress crea imágenes iniciales y clips visuales; Videosly organiza esos clips con la locución y, si se elige, subtítulos. Este recurso amplía nuestra preparación de voces y montaje. Puede adaptarse al editor que utilice el usuario. S13 aplica parte de ese mecanismo a documentales ([22](22_DOCUMENTALES_CON_EVIDENCIA.md)).

## Cuándo resulta útil

- El protagonista de la narración es la voz, mientras las imágenes muestran una explicación, historia, ejemplo o acción.
- El usuario desea continuidad de timbre entre clips sin tener un actor pronunciando frente a cámara.
- Los clips son visuales y se pueden rehacer individualmente, manteniendo el texto y su orden.
- El montaje puede incorporar narración, subtítulos editables y música independiente según convenga.

Esta técnica tampoco impide alternar con personajes que hablan. Reserva los planos de labios sincronizados para una ruta apropiada de [04](04_DIALOGO_Y_SINCRONIZACION_LABIAL.md). TalkingPhotos puede ser otro recurso de producción del usuario, pero este repositorio de origen no documenta sus controles ni su integración.

## Elegir y preparar la voz

Decide idioma, interpretación (didáctica, íntima, documental, humorística), tempo y si se usará la voz del usuario, una voz autorizada ya clonada o una voz de catálogo. Un ejemplo de audio limpio, con un solo hablante, poco ruido de fondo y pronunciación natural, ayuda a reconocer el timbre. Para voz ajena confirma su permiso antes de clonar.

La interfaz de CloneVoice documentada el 4 de diciembre de 2026 permite usar **My Voices** para reutilizar un clon que figure como **Completed**. En **Clone Voice** aparecen Voice Name, Language, guion de muestra opcional, carga de archivo, Gender y el consentimiento de sus términos. La fuente registra MP3, WAV, WEBM, OGG y M4A, archivos de hasta 10 minutos y micrófono de hasta 1 minuto. Verifica los límites visibles al producir. El usuario gestiona la muestra, la aceptación de condiciones y la conexión de sus aplicaciones.

Después, escucha una lectura de prueba: nombres, énfasis, pausas, palabras en otros idiomas y ritmo. Conserva el nombre, idioma y versión elegida en la ficha del proyecto. La conexión CloneVoice → Videosly estaba ya establecida en la prueba de S12. Para reutilización con ese sistema, el autor observó que el identificador numérico del clon era el válido y que su UUID causaba un fallo durante la generación. Si el selector visual solo ofrece voces de catálogo, confirma la identidad y la conexión antes de sustituir la voz. La configuración manual de la conexión y el selector alternativo siguen pendientes en esa fuente.

## Guion por unidades visuales

1. Acordar tema, público, formato y tono. Escribir un guion limpio con frases que evoquen imágenes concretas. Mide una lectura natural para ajustar el tiempo.
2. Dividir la locución aprobada en segmentos según el sentido. Para S12 cada segmento corresponde a un clip de 3–10 s, con una acción visual legible.
3. Preparar por segmento el primer fotograma, el movimiento, su estado final y la frase que la imagen ilustra. Una duración orientativa de 30 s puede repartirse en 7, 8, 8 y 7 s. Si la voz dura más o menos, ajusta la imagen o el montaje al audio, sin alterar su sentido.
4. Si necesitas exactitud de nombres o datos, revisa antes de generar la locución. La frase aprobada no debe cambiar inadvertidamente al dividirla o al copiarla.

Ejemplo original para breve explicación audiovisual de cómo viaja una carta:

| Segmento | Voz exacta | Visual | Duración inicial |
| --- | --- | --- | --- |
| 1 | Una carta empieza su viaje cuando la dejas en el buzón. | Mano deposita un sobre | 6 s |
| 2 | En la oficina, se agrupan los envíos según su destino. | Sobres avanzan por una cinta de clasificación | 7 s |
| 3 | Después, los lotes recorren la distancia que separa ambas ciudades. | Vehículo se aleja por una carretera | 8 s |
| 4 | Al llegar, alguien encuentra tus palabras al abrir el sobre. | Persona abre el sobre y reacciona | 8 s |

La voz real determina la duración. S12 cita 2,9 palabras/s como estimación de planificación según la guía. S13 observó que las voces clonadas de sus pruebas rondaron 2,2 palabras/s (unos 130 por minuto). El idioma, la voz, la puntuación y la interpretación cambian sustancialmente la velocidad.

## Crear clips en VideoExpress para narración externa

Create with AI → Create Video From Prompt. Selecciona la relación de aspecto correcta y el estilo. Desactiva las opciones de publicación o mejora automática que correspondan a tu flujo. En la receta S12, Advanced Mode y **Video Only (No Sound)** están encendidos, Lipsync HD y Narration apagados, Manual Video Length encendido y ajustado a la duración del segmento. Los clips se generan sin pista de voz ni efectos; si quieres ambiente bajo la locución puedes añadirlo en otra pista de montaje.

**Image Prompt — ejemplo original:**

    Soft cinematic 3D illustration of an open blue mailbox on a residential street in morning light. A hand holds one cream paper envelope immediately above its opening; the envelope is blank and the background is simple, with room for the downward movement.

**Video Prompt:**

    A steady close-up shows the hand lowering the single envelope into the mailbox, releasing it and withdrawing slowly. The flap settles closed. Morning light and the street remain still. The last frame holds briefly on the mailbox.

Mantén el formato y acabado entre segmentos. Guarda el clip elegido e identifica el segmento y la toma; la fuente usa un código al principio del prompt para localizar el render. En nuestro flujo normal, el identificador puede mantenerse en la ficha de escena y utilizarse como nombre si el editor lo admite.

## Montaje y revisión

El autor de S12 observó que una conexión de VideoExpress con Videosly permitía localizar los clips terminados y organizarlos en un único proyecto narrado. En preparación manual:

- Relaciona cada frase con su clip aprobado y crea un orden único para el montaje. No elijas por orden de render: verifica miniatura y toma.
- En Videosly, si se utiliza, confirma que los clips están accesibles mediante la integración y que el proyecto usa el narrador correcto, el formato, la opción de subtítulos y la pista musical elegida. El uso del editor para revoz y ciertas conexiones sigue pendiente de prueba en la fuente; consulta las opciones actuales o monta manualmente con locución separada en VideoExpress según [08](08_MONTAJE_Y_EXPORTACION_MANUALES.md).
- Reproduce todo y revisa inicio, últimas sílabas, acentos, volumen, tiempos de las imágenes y subtítulos. La transcripción de una voz clonada puede diferir del guion aprobado.
- Si reemplazas un clip, conserva el segmento; si modificas la frase, revisa la nueva duración. Guarda y comprueba la exportación antes de considerarla terminada.

## Qué está respaldado por la evidencia

S12 registra una prueba el 4 de diciembre con un clon existente, dos clips silenciosos de VideoExpress y un proyecto Videosly de 19 s con voz y subtítulos en 16:9. También se reportan películas de 60–150 s con clips subidos y la misma voz clonada; una estimación de 60 s de 149 palabras terminó en 69 s. La conexión a Videosly y el uso de voz por identificador numérico funcionaron en esas pruebas. Algunas generaciones simultáneas quedaron atascadas; un nuevo intento individual concluyó después de comprobar el estado previo. Conviene conservar proyecto e intentos pendientes antes de duplicar trabajos y gastar recursos.

Quedaron sin probar en esa ejecución la variante vertical, la carga de la muestra por el agente (el clon ya existía), los cambios de voz dentro del editor y su conexión desde cero. El uso de otro producto y su disponibilidad en la cuenta requieren comprobación. Esta ficha sintetiza la producción creativa y manual; el repositorio de origen contiene los detalles de herramientas automáticas para quien los necesite.

Fuente: [S12, PLAYBOOK y prueba del 4 de diciembre](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos/tree/4170dd6d46c6440f45a9465d4fdaa2d8c3e39121).
