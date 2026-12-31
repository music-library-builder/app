# app

Versiones de una app personal para Android. No admite peticiones ni consultas.

- `version.json` dice cuál es la última: su número, su nombre, el archivo, su huella (SHA-256) y lo que ocupa.
- `bajar-musica.apk` es esa última versión.

La app lo mira sola y se pone al día. Android solo acepta una versión nueva si está firmada con la misma clave que la instalada.
