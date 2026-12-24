# NEXUS Z OS 0.1 — prototipo web

Este proyecto es una demostración interactiva de una interfaz móvil inspirada en Windows 11.

## Archivos
- `index.html`: estructura de la interfaz.
- `styles.css`: escritorio horizontal, fondo NZ, ventanas Glass y barra inferior negra.
- `app.js`: menú Inicio, controles rápidos y aplicaciones de demostración.
- `manifest.webmanifest` y `sw.js`: base para instalarlo como PWA desde un navegador compatible.

## Probarlo desde Android
1. Extrae el ZIP en tu teléfono.
2. Para probarlo de forma local, abre `index.html` con un visor/editor que permita servir páginas web, o súbelo a un alojamiento estático HTTPS.
3. Abre la dirección HTTPS en Chrome.
4. Usa el menú de Chrome > **Añadir a pantalla de inicio** o **Instalar aplicación**, si aparece.
5. Gira el teléfono a horizontal.

## Importante
Es un prototipo web/PWA, no reemplaza Android ni controla Wi-Fi, Bluetooth, brillo o archivos reales. Los controles rápidos son visuales. Para crear un launcher Android real habrá que portar la interfaz a Kotlin/Jetpack Compose y solicitar solo los permisos necesarios.
