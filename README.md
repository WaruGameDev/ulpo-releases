# Ulpo Engine: descargas

Versiones compiladas del editor Ulpo Engine. Las descargas están en [Releases](https://github.com/WaruGameDev/ulpo-releases/releases).

## Versión actual

[v2026.12.24](https://github.com/WaruGameDev/ulpo-releases/releases/tag/v2026.12.24) es una **versión de prueba** (pre-release), solo para Windows de 64 bits. La lista de novedades y lo que falta probar están en la página de la versión.

## Cómo instalar

1. Descarga `ulpo-editor-windows.zip` y descomprímelo en una carpeta nueva de ruta corta, como `C:\Ulpo`.
2. Abre `doriax-editor.exe`, que está en la raíz de esa carpeta. En las versiones del 17 y del 18 de diciembre estaba dentro de `bin\`.

Haz una copia de tus proyectos antes de abrirlos con una versión nueva: puede guardar escenas que una versión anterior no lee.

El ejecutable no está firmado, así que Windows puede mostrar un aviso de SmartScreen. El archivo `ulpo-editor-windows.zip.sha256` sirve para comprobar la descarga.

Para exportar juegos hacen falta Visual Studio 2022 o más nuevo, con C++, y CMake.

## Qué trae el paquete

- El editor (`doriax-editor.exe`) y su versión de consola (`doriax-editor-cmd.exe`).
- `engine-sdk`: el código fuente del motor, que el editor usa para compilar y exportar los juegos.
- Plantillas de proyecto y tutoriales en español e inglés.

Este repositorio no guarda código: solo publica los paquetes.

Ulpo Engine está basado en [Doriax Engine](https://github.com/doriaxengine/doriax).
