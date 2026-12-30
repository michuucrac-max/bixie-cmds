# Bixie Commands

Repositorio independiente del catálogo de comandos Discord de Bixie.

Este proyecto **no inicia una segunda sesión Gateway** y no necesita el token de Discord. El proceso principal de Bixie conserva la conexión Discord, la caché de servidores, las interacciones y los controladores funcionales. Este worker valida y sirve el catálogo por IPC local.

## Catálogo
- `catalog/manifest.json`: orden y versión de las secciones.
- `catalog/base-commands.json`: definiciones Slash base.
- `catalog/sections/*.json`: rutas del dashboard, comandos independientes y módulos personales.

Los controladores señalados en las secciones siguen en el núcleo de Bixie mientras se migran a módulos desacoplados. Cambiar el catálogo no reinicia el bot, las conexiones de voz ni Matator.

## Controles
- `b;ejecutar commands`: iniciar.
- `b;reload commands`: actualizar `main`, validar el catálogo y sincronizar Slash.
- `b;apagar commands`: detener el worker; Bixie conserva la última versión válida.
- `b;estado commands`: consultar el estado.

También se acepta `comandos` como alias.

Edita los JSON, ejecuta `npm test`, publica en `main` y usa `b;reload commands`. Si una edición no valida, el worker conserva la última versión válida.

## Desarrollo
```bash
npm test
npm start
```
