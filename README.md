# PASATURNOAPP

Aplicación web progresiva (PWA) para entrega de turno clínico de enfermería en **UCI Adultos** (cálculo automático de PAM, gasto urinario, infusiones activas, balance hídrico, procedimientos y evolución SOAP).

## Archivos incluidos
- `index.html` — Aplicación principal (ya optimizada para Safari/iOS, Android y escritorio).
- `manifest.json` — Configuración PWA (ícono, nombre y modo pantalla completa).
- `sw.js` — Service Worker para funcionamiento sin conexión (offline).
- `icon-192.png` y `icon-512.png` — Íconos de la aplicación.

## Cómo publicar gratis en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo, `pasaturnoapp`).
2. Sube **todos** los archivos de esta carpeta a la raíz del repositorio (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`).
3. Ve a **Settings → Pages**.
4. En **Build and deployment → Source**, selecciona **Deploy from a branch**, elige `main` y `/ (root)`, y haz clic en **Save**.
5. En 1 o 2 minutos tu app quedará publicada en `https://TU-USUARIO.github.io/pasaturnoapp/`.

## Cómo instalar en iPhone y Android
- **iPhone (Safari):** Abre el enlace en Safari → toca el botón **Compartir** → **Agregar a inicio**.
- **Android (Chrome):** Abre el enlace en Chrome → toca el menú **⋮** → **Instalar aplicación** o **Agregar a pantalla principal**.
