# Cómo añadir una receta

## Antes de editar

1. Trabaja sobre `main` actualizado y comprueba el siguiente ID libre de dos cifras.
2. Revisa las recetas parecidas y conserva las convenciones del repositorio para nombres, categorías, etiquetas y equipo.
3. Inspecciona la fuente (vídeo, foto o texto) completa. Anota por separado lo que se ve o se dice y lo que no se puede confirmar.

## Contenido y procedencia

- Añade al JSON canónico `data/recipes.json` los ingredientes y pasos respaldados por la fuente.
- No completes cantidades, temperatura ni duración que la fuente no muestre.
- Si hace falta una recomendación práctica externa, identifícala en el paso como orientación añadida y cita una fuente fiable. No la atribuyas al vídeo.
- Refleja esos límites en `confidence`, `origin.note` y los consejos pertinentes.
- Mantén `review.status` parcial si faltan datos importantes de la fuente.

## Archivos y generación

- Añade la ficha Markdown bajo `recetas_md/` y la miniatura bajo `assets/thumbs/`.
- Guarda el vídeo original bajo `assets/videos/` cuando esté disponible y sea apropiado para el repositorio.
- Edita `data/recipes.json` como fuente canónica. No edites a mano `index.html`, `service-worker.js`, `data/recetas_video_lab_v3.json`, las fichas generadas ni `MANIFEST_SHA256.md`.
- Regenera las salidas con `node scripts/build.cjs`; el script rellena los metadatos de vídeo y actualiza índice, caché PWA, formato compatible, fichas y manifiesto.

## Verificación y publicación

1. Ejecuta `node scripts/build.cjs --check` después de generar para confirmar que no quedan salidas desincronizadas.
2. Ejecuta `node --test tests/*.test.cjs`.
3. Revisa el diff: la incorporación debe limitarse a la receta y sus archivos derivados.
4. Confirma que el flujo **Validar recetario** y el despliegue de GitHub Pages terminan correctamente para el commit publicado.
