# 18 · Dos personajes, interacción y transiciones

Esta ficha adapta S10 (Two-Character Video Agent) a la preparación manual de historias. Sirve para animación 3D, 2D, anime, stop motion o imagen realista. Para actores fotográficos con habla y varios planos internos, consulta también [19](19_PERSONAJES_REALISTAS_Y_VOCES.md).

## Preparación

- Pide una imagen individual clara de cada personaje, con identidad y vestuario distinguibles. Para un personaje inventado, ayúdale al usuario a crearla primero. Elige un tratamiento visual coherente entre personajes.
- Fija una descripción de cada identidad (cara, cabello, ropa, silueta y rasgos visibles) y una etiqueta breve, por ejemplo «the woman with the copper braid and blue denim jacket». Repítelas donde corresponda. En escenas con ambos, asigna Reference Photo a A y Reference Photo 2 a B. Comprueba qué personaje contiene cada miniatura. En una escena individual usa solo la referencia pertinente y restáurala para el siguiente plano conjunto.
- Fija una distribución del lugar con 3–5 elementos inequívocos, sus lados y distancias relativas, eje de acción, dirección de la luz y posición de personajes y objetos. El mismo lugar mantiene esa descripción.
- Decide qué quiere cada personaje, qué complica su objetivo y qué se transforma al final. Dos personajes pueden distinguirse por su forma de actuar y por la manera de mirar, además de su ropa.

## Historia de uno o tres clips

S10 usa un plano continuo de 10 s con tres o cuatro fases visibles, o una historia de tres clips de 10 s (planteamiento, cambio y resolución). Es una estructura útil para una acción que necesita desarrollo. Cada clip empieza donde terminó el anterior, salvo un salto narrativo explícito. Podemos usar otros tiempos si la acción o la voz lo requieren.

| Clip | Función | Primer fotograma | Desarrollo | Último fotograma / enlace |
| --- | --- | --- | --- | --- |
| 1 | Planteamiento | A en izquierda, B en derecha frente a una mesa. A sostiene un único sobre | A despliega el sobre y B se inclina para verlo | Ambos miran el sobre entre sus manos |
| 2 | Cambio | Plano medio de esa posición, con las mismas manos sobre el sobre | B extrae una llave; A levanta las cejas y señala una puerta a la derecha | B gira la cabeza hacia la puerta y la llave sigue en su mano |
| 3 | Resolución | Frente a la puerta, B lleva la llave, A mantiene su lado | B la introduce y abre la puerta; ambos sonríen | Puerta abierta, personajes mirando hacia dentro |

El ejemplo es original. Al preparar cada clip, añade tamaño de plano, lado del eje, sonido, posición de los pies, orientación de cuerpo y mirada, propietario de cada objeto y estados de entrada/salida. Si cambia un objeto de mano, escríbelo como acción. Que la pose final y la inicial coincidan significa diseñar su continuidad; solo tendremos coincidencia de píxeles si se usa una función de fotograma o se importa la imagen final y la plataforma lo permite.

## Cuatro maneras de enlazar clips

| Enlace | Salida del clip anterior | Entrada del siguiente |
| --- | --- | --- |
| Corte sobre acción | Termina mientras una acción simple y legible ya está en marcha | Continúa la misma acción desde otro tamaño de plano en el mismo lado del eje |
| Puente de cámara | Acercamiento a una mano, cara u objeto reconocible | Abre con el mismo detalle y se aleja para descubrir el lugar o el siguiente gesto |
| Salida y entrada | El personaje sale del cuadro por el lado hacia el que viaja | Entra por el lado opuesto siguiendo la misma dirección de pantalla |
| Salto de lugar o tiempo | Pose asentada que permite cerrar el momento | Plano de situación nuevo; una disolución breve de 0,3–0,5 s puede indicar tiempo transcurrido si existe en el editor |

En cortes directos, cambiar un escalón de escala (general, medio, detalle) o un ángulo de unos 30° sin cruzar el eje ayuda a evitar un salto aparente. Conserva ambiente sonoro si el espacio continúa, evita cortar movimiento caótico y reserva espacio en el cuadro hacia donde irá el personaje. Si los clips tienen música generada independientemente, puede discontinuarse en cada corte. Una pista común en montaje facilita la continuidad.

Para 9:16, procura que el contenido importante quede apartado aproximadamente del 10 % superior y del 20 % inferior cuando el vídeo se vaya a ver con interfaz de redes. Para 16:9, deja margen lateral y altura para la cabeza. Estos márgenes son pautas de composición de S10 y se ajustan al canal y al material.

## Configuración manual documentada por S10

- Create with AI → Create Video From Prompt. Selecciona la misma relación 9:16 o 16:9 en proyecto, generador e imagen inicial. La relación puede restablecerse al volver al cuadro.
- Image Type correspondiente a la imagen de referencia (por ejemplo 3D o 2D). Use Consistent Character encendido y referencias correctas. S10 utiliza Creative mode apagado y Advanced Mode apagado con sus imágenes de dos personajes ya diseñadas. La mejora automática de ambos prompts y publicación en galería se mantienen desactivadas en esa receta.
- La fuente solicita 10 s, sonido generado en el prompt, una toma continua, Lipsync HD y Narration apagados. Revisa qué control de duración aparece en tu versión. Si el panel básico no permite seleccionar 10 s, consulta la ruta manual de Advanced Mode del resto de fichas.
- Elige el resultado de Create Image que reproduzca identidad, vestuario, manos, recuento y encuadre. Guarda la composición y genera el clip con ella. Mira el clip antes de admitirlo en montaje.

## Prompts originales para adaptar

Entrega un párrafo de imagen y otro de movimiento. La imagen fija describe la posición inicial, no las acciones futuras. El movimiento identifica a ambos por rasgos físicos, ordena los pasos y termina en un estado visible; la voz y los sonidos se integran naturalmente.

**Image Prompt — ejemplo animado:**

    A handcrafted 3D animated film still, eye-level medium two-shot in a small workshop. On the left, a woman with a copper braid and blue denim jacket holds one old brass key above the wooden workbench, her gaze fixed on the key. On the right, a tall man with short black curls and an ochre sweater leans forward with both hands resting separately on the bench, eyebrows raised. The workshop door stands on the right, a square window on the left and a shelf behind them. Soft afternoon light comes from the window. Both faces and the key are clearly visible, with room for the man to turn toward the door.

**Video and Audio Prompt — continuación:**

    The woman with the copper braid and denim jacket places the brass key in the open palm of the man in the ochre sweater. He closes his fingers around it, looks at her and then turns his shoulders toward the workshop door on the right. The camera gently pushes in until the key and both faces remain visible. He says quietly in Spanish, "Creía que la habíamos perdido." She smiles and keeps her lips closed as he turns toward the door. A faint metallic click and the soft creak of the wooden floor accompany the movement; the room ambience remains steady. He ends facing the door with the key in his right hand.

La fuente usa como orientación unos 90–170 términos para movimiento de 10 s y unas 20 palabras habladas como máximo, con espacio antes y después. Mide el diálogo en el idioma real y reduce complejidad si la generación omite acciones. S10 recomienda una cámara deliberada por toma y pausas descritas explícitamente.

## Control de calidad y montaje

Comprueba identidad, manos, miradas, lado del eje, objetos y último fotograma en cada clip. Si ambas bocas se mueven, acorta los parlamentos, atribuye cada frase a los rasgos del hablante, da una reacción muda al otro o separa turnos. Si el enlace no coincide, corrige el inicio de la segunda imagen antes de gastar más generaciones. Si solo hay deriva en los extremos, S10 sugiere un recorte pequeño, hasta aproximadamente 0,5 s, respetando palabras y acción. En la línea de tiempo mantén escala y posición coherentes, encadenando y alineando tras recortar.

Fuente: [S10, README y SYSTEM_PROMPT](https://github.com/ai-playbooks/videoexpress-two-character-agent/tree/1585ce019349840eb75c8d940eb53c33456860e7). Técnicas descritas por la fuente; las imágenes, prompts y estructura propuestos aquí aún requieren prueba manual. Su ejemplo y su método de automatización permanecen en origen.
