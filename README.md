# Tracker Brazos y Hombros · 21 días

App web (HTML único + PWA) para registrar pesos, repeticiones y descansos de la rutina híbrida de brazos y hombros: 3 semanas, Días A/B/C, temporizador por ejercicio y gráficas de progreso. Los datos se guardan en el `localStorage` del navegador.

## Publicar en GitHub Pages
1. Sube todos los archivos a la raíz del repositorio.
2. Settings → Pages → Source: `Deploy from a branch` → rama `main`, carpeta `/ (root)`.
3. Abre `https://TU_USUARIO.github.io/NOMBRE_REPO/` y en el teléfono usa "Añadir a pantalla de inicio".

## Archivos
- `index.html` – la app
- `manifest.webmanifest` e íconos – instalación como PWA
- `sw.js` – caché para uso sin conexión (sube la versión `brazos21-v1` al cambiar archivos)

Nota: los datos viven en el navegador y el dominio donde abras la app; no se sincronizan entre dispositivos.
