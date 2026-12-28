# CIE-10 & CIE-11 Clínico (PWA v1.2.0)

Aplicación web responsiva e instalable (Android, iOS, Windows y macOS) para consulta de códigos CIE-10 y CIE-11 con:
- Persistencia en **IndexedDB** para catálogos grandes (sin límite de ~5 MB de `localStorage`).
- **Auto-carga automática** al iniciar desde `./cie10.json`, `./cie11.json` o `./codes.json` en la misma carpeta de GitHub Pages (o URL guardada).
- Soporte multi-formato JSON (arreglo, `{ codes: [...] }`, `{ cie10: [...], cie11: [...] }` o diccionario clave-valor) y CSV.
- Service Worker (`sw.js`) con estrategia **network-first** para `index.html`, `version.json`, `codes.json`, `cie10.json` y `cie11.json`.
- Dictado por voz (`es-MX`), filtro por capítulo y nota diagnóstica con copiar, imprimir/PDF, WhatsApp y correo.

## Despliegue en GitHub Pages
1. Descomprime este ZIP y sube los archivos (`index.html`, `manifest.json`, `sw.js`, `version.json`, `icon.svg`) a la raíz de tu repositorio junto con tus archivos `codes.json` (o `cie10.json` / `cie11.json`).
2. Activa **GitHub Pages** en *Settings → Pages*.
3. Al actualizar la app, incrementa `version` en `version.json` y `APP_VERSION` en `sw.js`.
