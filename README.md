# MEDO · PWA

Réplica del instrumento portátil MEDO como app web instalable. Funciona **100 % sin conexión** (audio sintetizado con Web Audio). Pensada para móvil en **horizontal y pantalla completa**.

## Publicar en GitHub Pages
1. Crea un repositorio y sube todo el contenido de esta carpeta a la raíz (incluido `.nojekyll`).
2. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Abre `https://TU_USUARIO.github.io/TU_REPO/` en el móvil (Chrome/Edge) → menú → **Instalar aplicación / Añadir a pantalla de inicio**.

Todas las rutas son relativas, así que funciona en subcarpetas.

## Uso
- **Pad 16 (menú):** toque suelto = siguiente modo. Mantenido + pads:
  1-5 modo · 9 play/pausa loop · 10 + deslizar = progreso · 11 + deslizar = octava · 12 escala (pads 1-4) · 13 rec/overdub (2 s borra modo, 4 s borra todo) · 14 tap tempo ≥3 (2 s metrónomo) · 15 tonalidad (pads 1-12)
- **Chord:** 16 + pads 6/7/8 = duración del arpegio. **Sample:** 16 + 5 mantenido graba con el micro (máx. 5 s).
- Volumen: el del móvil.

## Archivos
`index.html` (app completa) · `manifest.webmanifest` · `sw.js` (caché offline) · `icons/` · `.nojekyll`

Sin implementar: Bluetooth/MIDI/USB, gestos del sensor de movimiento, batería y reinicio de fábrica.
