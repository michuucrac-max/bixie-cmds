# Bixie Commands

Repositorio independiente del catálogo de comandos Discord de Bixie.

Este proyecto no inicia una segunda sesión Gateway y no necesita el token de Discord. El proceso principal de Bixie conserva la conexión, la caché de servidores, los eventos y los controladores funcionales. El worker valida y sirve el catálogo mediante IPC local.

## Documentación

- [Esquema del catálogo](docs/CATALOG_SCHEMA.md) — manifiesto, secciones, ámbitos y flujo de publicación.
- [Guía del catálogo en Bixie](https://github.com/michuucrac-max/bixie/blob/main/commands/README.md) — worker y operación desde Discord.
- [Bixie Hub](https://bixiehub.go.altare.global/docs/) — biblioteca central del ecosistema.

## Catálogo

- catalog/manifest.json: orden, esquema, versión y ámbitos de las secciones.
- catalog/base-commands.json: definiciones Slash de base.
- catalog/sections/*.json: rutas del dashboard, comandos independientes y módulos personales.

Las secciones principales son Comunidad, Seguridad, Roles, Experiencia, Tickets, Servidor, Herramientas, Economía, Social y Funciones personales.

Los controladores declarados por las secciones se ejecutan desde el núcleo de Bixie mientras se migran a módulos desacoplados. Cambiar el catálogo no reinicia el bot, las conexiones de voz ni Matator.

## Controles de desarrollador

- b;ejecutar commands: iniciar el proceso del catálogo.
- b;reload commands: actualizar main, validar los JSON y aplicar la nueva versión.
- b;apagar commands: detener solo el worker; Bixie conserva el último catálogo válido.
- b;estado commands: consultar el estado y la versión activos.

También se acepta comandos como alias. Estos controles están restringidos a desarrolladores verificados.

## Edición y validación

1. Edita el JSON de la sección correspondiente o el manifiesto.
2. Comprueba que el ámbito sea dashboard, standalone o personal.
3. Ejecuta npm test.
4. Publica el cambio en main.
5. Solicita b;reload commands en Bixie Discord.

El worker valida el catálogo completo antes de sustituir la versión cargada. Si una edición es inválida, conserva la última versión válida. No cambies los controladores funcionales solo para reorganizar la navegación.

## Relay entre plataformas

En Discord, usa /bridge setup, selecciona el canal de Discord y proporciona el enlace y el ID del servidor Matator.

En Matator, usa /bridge con la acción Setup, selecciona explícitamente el canal Matator y proporciona el enlace y el ID del servidor Discord. La conexión solo se activa cuando ambos extremos coinciden.

## Desarrollo

```bash
npm test
npm start
```

## Licencia y separación

Este repositorio es All Rights Reserved salvo que un archivo indique una licencia distinta. Consulta LICENSE. El worker sirve únicamente definiciones de comandos Discord de Bixie; los comandos Matator y su registro permanecen separados.
