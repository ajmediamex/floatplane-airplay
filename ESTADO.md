---
nombre: floatplane-airplay
version: 2.0.2
estado: pruebas
resumen: Userscript de Tampermonkey que agrega AirPlay y Picture-in-Picture a Floatplane en Safari.
siguiente: Probar la v2 en la página real de Floatplane
actualizado: 2026-12-01
---

# Estado de floatplane-airplay

> Documento vivo: se actualiza en el mismo commit o PR que cada cambio.

## Estado actual

La v2.0.2 está publicada en `main` y Tampermonkey la instala y actualiza desde el raw de ese archivo, pero la v2 (de la 2.0.0 a la 2.0.2) solo se ha comprobado con `node --check`, nunca en la página real de Floatplane.

La v1 (reemplazar el reproductor de Floatplane por un `<video>` nativo) sí la probó Ángel y funciona; hoy vive como el modo «Nativo» del script. El modo por omisión de la v2 («enhance») conserva el reproductor de Floatplane y le agrega botones de AirPlay, PiP y Nativo en su barra de controles.

## Alcance

- Un solo archivo, `floatplane-native-airplay.user.js`, para Tampermonkey en Safari de macOS.
- AirPlay y Picture-in-Picture sobre el reproductor de Floatplane, y un modo opcional con el reproductor nativo de macOS.
- Videos bajo demanda y directos, con la sesión que el usuario ya tiene abierta en el navegador.
- Fuera: otros navegadores (sin HLS nativo ni AirPlay el script no hace nada) y las apps nativas, que viven en Floaty.

## Cambios de alcance

| Fecha | Cambio | Motivo |
|---|---|---|
| 2026-10-20 | La v2 conserva el reproductor de Floatplane y el nativo pasa a ser un modo opcional | Agregar AirPlay y PiP sin perder el reproductor original |

## Roadmap

| Punto | Estado | Qué falta |
|---|---|---|
| v1: reproductor nativo con AirPlay | ✅ | — |
| v2: botones AirPlay, PiP y Nativo sobre el reproductor de Floatplane | 🟡 | Probarla en la página real con la sesión de Ángel |
| Colocación de los botones en la barra de Floatplane | 🟡 | Confirmar en la página real; si falla, captura del Web Inspector con la barra expandida |

## Registro de cambios

### 2026-12-01 — ESTADO.md como documento vivo

El estado, el roadmap y la bitácora pasan a este archivo; el README queda como README normal y explica cómo reinstalar una copia pegada a mano. La v2.0.2 publicada queda marcada con el tag `v2.0.2`.

### 2026-10-21 — v2.0.2: mudanza a ajmediamex

El repo pasó de TheElectroclassics a ajmediamex y `@updateURL`/`@downloadURL` apuntan a la dirección nueva; GitHub redirige la vieja.

### 2026-10-20 — v2.0.1: íconos y colocación en la barra

AirPlay y PiP pasan a ser íconos del mismo alto que los botones de Floatplane, a la izquierda del grupo de la derecha, y se muestran y ocultan con sus controles. Es el primer commit del repo.

### 2026-10-20 — v2.0.0: modo «enhance»

El script conserva el reproductor de Floatplane y le agrega una capa con botones AirPlay, PiP y Nativo. No tiene commit propio: llegó dentro del primer commit (v2.0.1).

### 2026-10-20 — v1: reproductor nativo

Reemplaza el reproductor de Floatplane por un `<video>` nativo con el HLS de la API, con AirPlay y PiP del sistema. Ángel la probó y funciona. Tampoco tiene commit propio; la fecha es la del primer commit.

## Decisiones

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-10-20 | Detectar la barra de controles por los botones del propio reproductor en los 100 px de abajo, con el de pantalla completa (el de más a la derecha) como referencia | Floatplane usa clases con hash (p. ej. `_container_lmrdm_1`) que cambian entre versiones; se descartó detectar por nombre de clase |
| 2026-10-20 | Conservar nuestro botón PiP aunque la barra de Floatplane traiga uno parecido | Ese botón puede venir de una extensión de Safari de Ángel, no de Floatplane; no se quita sin preguntar |
| 2026-10-20 | Si no se encuentra la barra, los botones van abajo a la derecha (10 px) y solo se ven al pasar el mouse | Que el script siga sirviendo aunque Floatplane cambie su reproductor |
| 2026-12-01 | Los cambios van en rama + PR en borrador; nunca push directo a `main` | Llegar a `main` es publicar: Tampermonkey actualiza desde el raw de `main` |
| 2026-12-01 | `@version` solo sube cuando el cambio toca el script y se va a publicar; varios ajustes de una tanda salen con un solo `@version` | Tampermonkey solo actualiza si cambia `@version`; los cambios de documentación no lo necesitan |

## Notas técnicas

- Corre en `document-start` con `@grant none` para enganchar `URL.createObjectURL` (detectar ManagedMediaSource) y un `PerformanceObserver` (capturar las `.m3u8`) antes de que cargue el reproductor.
- Con ManagedMediaSource, AirPlay es directo (un `<source type="application/x-mpegURL">` alterno y `disableRemotePlayback = false`). Con MediaSource clásico, AirPlay cambia un momento a un `<video>` nativo con el HLS en el mismo punto.
- Preferencias en `localStorage`: `fpNative.mode` (`enhance` o `native`) y `fpNative.quality`.
- No se puede probar contra floatplane.com sin la sesión de Ángel: en la nube solo se verifica con `node --check floatplane-native-airplay.user.js`.
- Cambiar `@name` o `@namespace` puede hacer que Tampermonkey lo trate como otro script.
- Repo público: nada de cookies, tokens ni datos de la cuenta de Floatplane.
