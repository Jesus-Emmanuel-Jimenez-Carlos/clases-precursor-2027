# Clases de precursor — 22 de enero de 2027

Invitación web a la Reunión de los ancianos con los precursores y misioneros
2026-2027. Tema: "Ser precursores nos da estabilidad en tiempos inciertos"
(Col 1:23). Congregación Iturbide-Mapachapa.

## Contenido

- `index.html` — página de la invitación: encabezado, temporizador en vivo
  hasta el viernes 22 de enero de 2027, carrusel con las 10 fotos de la
  Escuela del Servicio de Precursor (diciembre 2026) y de la Reunión
  especial con precursores regulares 2027, temario completo con los dos
  videos de jw.org y botón de descarga del temario en PDF.
- Las 10 fotos y el PDF del temario están incrustados en `index.html` como
  data URI (base64, sin pérdida de calidad), porque el conector de GitHub
  no puede subir archivos binarios. Las fotos originales y el PDF están
  guardados aparte; si se suben al repo como `fotos/*.jpg` y
  `temario-clases-precursor-2027.pdf`, basta con publicar la versión
  canónica de `index.html` (con referencias a esos archivos) para usarlos.

## Publicación

GitHub Pages, desde la rama principal (`main`), carpeta raíz.
La hora exacta de inicio de las clases aún no está confirmada: en
`index.html`, constante `FECHA_INICIO` (hoy: 22 de enero de 2027, 00:00,
hora de Ciudad de México).
