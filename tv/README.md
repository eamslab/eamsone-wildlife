# BebezukiTV

Interfaz para ver en el navegador de un TV antiguo los canales gratuitos del repositorio
[iptv-org/iptv](https://github.com/iptv-org/iptv).

- Diseño moderno y minimalista inspirado en la interfaz de Apple TV: menú lateral flotante, mosaicos 16:9 que se elevan al enfocarlos y panel de información translúcido.
- Portadas (logos) y nombres de cada canal, organizados por categorías en español.
- Se maneja con el control remoto: flechas, OK, ATRÁS, CH+/CH- y botón ROJO (favoritos).
- Favoritos y canales recientes se guardan en el TV.
- Código ES5 puro, sin dependencias externas: funciona en navegadores viejos.
- Reproduce HLS (.m3u8) de forma nativa y, si el TV no puede, usa `hls.min.js` (incluido).

## Uso
Abre `tv/index.html` desde cualquier servidor web (por ejemplo GitHub Pages:
`https://<usuario>.github.io/<repo>/tv/`).

Con el botón **Lista** se cambia entre: todos los canales (predeterminada, `index.m3u`), español, Colombia, México, Argentina, España, EE. UU. o inglés.
Para usar otra lista M3U: `tv/index.html?m3u=https://ejemplo.com/mi-lista.m3u`

## Notas
- Algunos canales caen o no emiten 24/7; usa ▲ ▼ para pasar al siguiente.
- Algunos canales usan enlaces `http://`. En una página `https://`, ciertos navegadores los bloquean.
