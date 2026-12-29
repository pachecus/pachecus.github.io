# pachecus.github.io

Mi portfolio: https://pachecus.github.io

## Cambiar el contenido

Todo sale de `proyectos.json`.

- Los textos van en los dos idiomas: `{ "es": "...", "en": "..." }`. Si es igual en ambos, alcanza con `"..."`.
- Para ocultar un proyecto, un área o un contacto: `"visible": false`.
- Lo oculto no se muestra, pero sigue siendo legible en el archivo.
- La captura del proyecto destacado aparece sola al guardar `capturas/bitwise.png`.

Para probarlo en local (abrir el archivo con doble clic no funciona):

    python -m http.server 8000
