# Manos que hablan · demo

Traductor Lengua de Señas Mexicana ⇄ español que corre completo en el navegador. Proyecto final
de Introducción a la IA (ITAM). Código, experimentos y documentación: https://github.com/alexiscuevasheras/ia_o26_proyecto_final
(carpeta `estudiantes/lsm_manos`). Este repo solo hospeda la demo publicada; se regenera con
`python -m lsm.publicar_demo` y cada publicación reemplaza su historia.

- Señas → texto: `web/index.html` (pide la cámara; los cuadros no salen del navegador).
- Voz → señas: `web/voz.html` (el reconocimiento de voz de Chrome manda el audio a Google;
  escribir no).

## Créditos y licencias

- Código de la página: licencia MIT, ver `LICENSE`.
- `modelos/palabras.json` y `modelos/animaciones.json` los entrenamos y extrajimos nosotros a
  partir de estos datasets, con licencia CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/):
  - Espejel, J.; Domínguez, L. Y.; Cervantes, J.; Cervantes, J. (2023). *Mexican sign language
    dataset*. Mendeley Data, V1. doi:10.17632/6rj76z6y3n.1. Universidad Autónoma del Estado de
    México (UAEMex).
  - Martínez Sánchez, V. H. (2026). *ITESO-MX-100*. Mendeley Data, V1.
    doi:10.17632/g45jkzys4f.1. ITESO. Artículo: «Exploring a Novel Mexican Sign Language Lexicon
    Video Dataset», *Multimodal Technologies and Interaction* 7(8):83 (2023),
    doi:10.3390/mti7080083.
  - Navarrete López, J. A.; Sainos-Vizuett, M.; Lopez-Nava, I. H. (2026). *Mexican Sign Language
    Glosses (Dynamic Signs)*. Zenodo. doi:10.5281/zenodo.18330565. Centro de Investigación
    Científica y de Educación Superior de Ensenada (CICESE). Solo en `modelos/palabras.json`.
- `modelos/pesos.json` (red de letras) y las 21 formas de letras de `modelos/animaciones.json`
  salen de «Mexican Sign Language Alphabet (static signs only)», Ricardo Morfín, Zenodo,
  doi:10.5281/zenodo.10067508, CC BY 4.0.
- En todos los casos solo se usaron los puntos del cuerpo y las manos que extrae MediaPipe;
  aquí no hay videos ni imágenes de los datasets. Las glosas en español las tradujimos nosotros y pueden tener errores.
- `modelos/hand_landmarker.task` y `modelos/pose_landmarker_full.task`: modelos de MediaPipe de
  Google. La etiqueta del de manos en Hugging Face (litert-community/MediaPipe-HandLandmarker-Full)
  dice Apache 2.0; la licencia del de cuerpo está sin verificar. `@mediapipe/tasks-vision`
  (Apache 2.0) y three.js (MIT) se cargan desde jsDelivr.
