# CIE-10 & CIE-11 Clínico (PWA v1.2.1)

Aplicación web responsiva e instalable (Android, iOS, Windows y macOS) para consulta de códigos CIE-10 y CIE-11 con:
- **Parche de diagnóstico en auto-carga:** si ningún archivo JSON se carga automáticamente, el badge superior muestra el motivo exacto (`HTTP 404`, `0 filas válidas`, etc.).
- **Limpieza UTF-8 BOM** y soporte de rutas de respaldo (`./cie10.json`, `./codes.json`, `./cie-10.json`, `./cie11.json`).
- Persistencia en **IndexedDB** para catálogos grandes (sin límite de ~5 MB de `localStorage`).
- Service Worker (`sw.js`) con estrategia **network-first** para `index.html`, `version.json`, `codes.json`, `cie10.json`, `cie-10.json` y `cie11.json`.
- Dictado por voz (`es-MX`), filtro por capítulo y nota diagnóstica con copiar, imprimir/PDF, WhatsApp y correo.

## Despliegue en GitHub Pages
1. Descomprime este ZIP y sube los archivos (`index.html`, `manifest.json`, `sw.js`, `version.json`, `icon.svg`) a la raíz de tu repositorio junto con tus archivos `codes.json` (o `cie10.json` / `cie11.json`).
2. Activa **GitHub Pages** en *Settings → Pages*.
3. Abre la app y confirma que el encabezado muestre `v1.2.1`.
