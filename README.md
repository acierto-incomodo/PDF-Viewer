# PDF Viewer

Visor de PDF para Windows y Linux basado en Electron.

## Estructura

- `src/main/`: proceso principal de Electron, ventanas, IPC y actualizaciones.
- `src/renderer/`: interfaz HTML, estilos y JavaScript del renderer.
- `assets/`: recursos compartidos de la aplicación.
- `scripts/`: scripts de instalación y utilidades.
- `.github/workflows/`: compilación y publicación automatizada.

## Desarrollo

```bash
npm install
npm start
```

## Compilación

```bash
npm run build:win
npm run build:linux
```

## Actualizaciones

Las actualizaciones automáticas de Linux con `electron-updater` están disponibles para las versiones **AppImage** y **.deb**. Las publicaciones de GitHub deben incluir `latest-linux.yml` y ambos instaladores; el flujo de publicación verifica que se hayan generado.

Al actualizar una instalación `.deb`, el sistema puede solicitar autorización para instalar el paquete. En Windows, las actualizaciones automáticas están disponibles para la versión NSIS (`.exe`).
