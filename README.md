# CIE-10 & CIE-11 Clínico (PWA)

Aplicación web responsiva e instalable (Android, iOS, Windows y macOS) para consulta de códigos CIE-10 y CIE-11 con:
- Persistencia en **IndexedDB** para catálogos grandes (sin el límite de 5 MB de `localStorage`).
- Auto-sincronización por URL guardada.
- Dictado por voz (`es-MX`), búsqueda por código/texto, filtro por capítulo y nota diagnóstica con copiar, imprimir/PDF, WhatsApp y correo.
- Control de caché mediante `version.json` y `sw.js`.

## Despliegue en GitHub Pages
1. Descomprime este ZIP y sube los archivos (`index.html`, `manifest.json`, `sw.js`, `version.json`, `icon.svg`) a la raíz de tu repositorio.
2. Activa **GitHub Pages** en *Settings → Pages*.
3. Al actualizar la app, incrementa `version` en `version.json` y `APP_VERSION` en `sw.js`.
