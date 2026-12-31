# Changelog

Each version has an English and a Spanish section. / Cada versión tiene una sección en inglés y otra en español.

## [1.0.2] - 2026-12-31

### English

#### Changes
- The chosen emoji uses the soft accent tone, like selections in the rest of OKARU.

#### Fixes
- Closing the picker no longer ends in a crash (it left a core dump behind).

### Español

#### Cambios
- El emoji elegido usa el tono suave del acento, como las selecciones del resto de OKARU.

#### Correcciones
- Cerrar el selector ya no termina en un fallo (dejaba un volcado de memoria).

## [1.0.1] - 2026-11-25

### English

#### Changes
- The picker frame gets a 2 px accent border, like OKARU panels.
- Released with OKARU 1.4.0, which brings square controls and 2 px borders to every app.
- CI: an optional `.okaru-core-ref` file builds the app against an unpublished okaru-core (branch, tag or commit).

### Español

#### Cambios
- El marco del selector lleva un borde de acento de 2 px, como los paneles de OKARU.
- Sale con OKARU 1.4.0, que trae controles cuadrados y bordes de 2 px a todas las apps.
- CI: un archivo `.okaru-core-ref` opcional compila la app contra un okaru-core sin publicar (rama, etiqueta o
  commit).

## [1.0.0] - 2026-11-21

### English

#### Features
- First release. Replaces the launcher's `/emo` provider (removed in OKARU 1.3.8): emojis with recents and skin
  tones, GIFs from KLIPY (pastes the link), kaomojis and symbols, with search and categories.
- Centered layer-shell surface: clicking an item pastes it into the previous window and keeps the picker open; Enter
  pastes and closes; Ctrl+Enter copies and closes. Running it again closes the open one.

### Español

#### Novedades
- Primera versión. Reemplaza al proveedor `/emo` del lanzador (quitado en OKARU 1.3.8): emojis con recientes y tonos
  de piel, GIF de KLIPY (pega el enlace), kaomojis y símbolos, con búsqueda y categorías.
- Superficie layer-shell centrada: el clic pega en la ventana anterior y deja el selector abierto; Enter pega y
  cierra; Ctrl+Enter copia y cierra. Ejecutarlo otra vez cierra el que está abierto.
