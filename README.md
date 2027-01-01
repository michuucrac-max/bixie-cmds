# Bixie Commands

Repositorio independiente del catálogo de comandos Discord de Bixie.

Este proyecto no inicia una segunda sesión Gateway y no necesita el token de Discord. El proceso principal de Bixie conserva la conexión Discord, la caché de servidores, la recepción de interacciones y los controladores funcionales. Este worker valida y sirve el catálogo mediante IPC local.

## Catálogo

- `catalog/manifest.json`: orden y versión de las secciones.
- `catalog/base-commands.json`: definiciones base de Slash.
- `catalog/sections/*.json`: rutas del dashboard, comandos independientes y módulos personales.

Los controladores señalados por las secciones se ejecutan desde el núcleo de Bixie mientras se migran a módulos desacoplados. Cambiar el catálogo no reinicia el bot, las conexiones de voz ni Matator.

## Perfil de Bixie por servidor

La sección `server` conserva `/botprofile` como comando independiente. Su controlador vive en el runtime Discord de Bixie y ofrece `/botprofile panel`, `/botprofile edit` (apodo, biografía, avatar y banner adjunto) y `/botprofile reset`. Los cambios se aplican al miembro actual de Bixie en el servidor seleccionado; no cambian el perfil global ni la configuración Matator. El dashboard web también incluye **Servidor → Perfil de Bixie**. Consulta la [guía de perfil por servidor](https://github.com/michuucrac-max/bixie-web/blob/main/docs/BOT_PROFILE.md).

## Controles de desarrollador

- `b;ejecutar commands`: iniciar el proceso del catálogo.
- `b;reload commands`: actualizar `main`, validar los JSON y aplicar la nueva versión.
- `b;apagar commands`: detener solo el worker; Bixie conserva el último catálogo válido.
- `b;estado commands`: consultar estado y versión activos.

También se acepta `comandos` como alias.

## Relay entre plataformas

En Discord, usa `/bridge setup`, selecciona el canal de Discord en el selector y proporciona el enlace y el ID del servidor Matator.

En Matator, usa `/bridge` con la acción Setup, selecciona explícitamente el canal Matator en el selector de canales y proporciona el enlace y el ID del servidor Discord. La conexión solo se activa cuando ambos extremos coinciden.

## Edición

Edita el JSON correspondiente, ejecuta `npm test`, publica el cambio en `main` y usa `b;reload commands`. El worker valida el catálogo completo antes de sustituir la versión cargada; si una edición es inválida, conserva la última versión válida.

## Desarrollo

```bash
npm test
npm start
```


## Licence and repository scope

This repository is **All Rights Reserved** unless a file contains a separate licence notice. See [LICENSE](LICENSE). Public visibility does not grant permission to reuse or redistribute the catalogue. The worker serves Bixie's Discord command definitions only; Matator commands and their registry remain separate.
