# Contexto del proyecto

Userscript de Tampermonkey (`floatplane-native-airplay.user.js`) para Safari/macOS que
añade AirPlay y Picture-in-Picture a floatplane.com. Todo el código vive en ese único archivo.

## Cómo funciona

- Se ejecuta en `document-start` con `@grant none` para enganchar `URL.createObjectURL`
  (detectar ManagedMediaSource) y un `PerformanceObserver` (capturar las `.m3u8` que pide la página)
  antes de que cargue el reproductor de Floatplane.
- **Modo "enhance"** (por defecto): conserva el reproductor de Floatplane y añade una capa
  con botones AirPlay / PiP / Nativo.
  - AirPlay directo si el video usa ManagedMediaSource: se añade un `<source type="application/x-mpegURL">`
    alternativo y se pone `disableRemotePlayback = false`.
  - Si usa MediaSource clásico, AirPlay cambia temporalmente a un `<video>` nativo con el HLS
    en el mismo punto y abre el selector de AirPlay.
- **Modo "native"**: reemplaza el reproductor por un `<video>` nativo (versión 1 del script).
- El modo se guarda en `localStorage` (`fpNative.mode`); la calidad preferida en `fpNative.quality`.

## API de Floatplane usada (con la cookie de sesión del usuario)

- `GET /api/v3/content/post?id=<postId>` → `videoAttachments`, `thumbnail`
- `GET /api/v3/creator/named?creatorURL[0]=<creator>` → `liveStream` (directos)
- `GET /api/v3/delivery/info?scenario=onDemand|live&entityId=<id>` → `groups[].origins[].url` + `groups[].variants[].url`

## Estado

El detalle (roadmap, registro de cambios, decisiones) vive en `ESTADO.md`, que es el documento vivo.

- Versión publicada: **2.0.2** (repo en ajmediamex desde el 21-oct-2026).
- v1 (reemplazo por reproductor nativo) probada por el usuario: funciona.
- v2 (2.0.0 a 2.0.2, modo enhance con AirPlay/PiP sobre el reproductor de Floatplane) **sin probar
  en la página real**: solo se ha comprobado con `node --check`. Probarla requiere la sesión de
  Floatplane del usuario.
- El `<video>` original se detecta de forma genérica (el más grande). La barra de controles se detecta
  por los botones del propio reproductor en los 100 px de abajo; el de pantalla completa (el de más a
  la derecha) es la referencia.

## Decisiones (no revertir sin consultar)

- **Nunca detectar la barra de Floatplane por nombre de clase**: usa clases con hash
  (p. ej. `_container_lmrdm_1`) que cambian entre versiones. Se detecta por sus botones.
- **Conservar nuestro botón PiP** aunque la barra traiga uno parecido: ese puede venir de una
  extensión de Safari del usuario. No quitarlo sin preguntar.

## Al cambiar el script

- Rama nueva desde `main` y PR en borrador. **Nunca merge ni push a `main`** sin OK explícito:
  llegar a `main` es publicar (`@updateURL`/`@downloadURL` apuntan al raw de `main` y Tampermonkey
  actualiza desde ahí).
- Subir `@version` en la cabecera cuando el cambio toca el script (Tampermonkey solo actualiza si
  cambia). Un cambio que solo toca documentación no lo sube.
- Actualizar `ESTADO.md` (registro de cambios, `version`, `actualizado`) en el mismo commit o PR.
  `version` en `ESTADO.md` = `@version` del script.
- Comprobar sintaxis con `node --check floatplane-native-airplay.user.js`.
- Mantener textos de interfaz y comentarios en español.
