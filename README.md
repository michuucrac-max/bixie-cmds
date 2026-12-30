# Bixie Commands

Repositorio independiente del catálogo de comandos Discord de Bixie.

Este repositorio no inicia otra sesión Gateway ni contiene el token de Discord. El proceso que vive aquí valida y sirve el catálogo por IPC local; el proceso principal de Bixie conserva la conexión Discord, la caché de servidores, las interacciones y los controladores funcionales.

## Qué se actualiza aquí

- Definiciones base de comandos Slash: `catalog/base-commands.json`.
- Secciones del dashboard, comandos independientes y módulos personales: `catalog/sections/*.json`.
- Orden y composición: `catalog/manifest.json`.

Los controladores indicados en cada sección siguen siendo parte del núcleo Bixie mientras se migran a módulos desacoplados. Este repositorio controla el catálogo y su ciclo de actualización sin reiniciar el bot principal, las conexiones de voz ni Matator.

## Ciclo de vida

El gestor de Bixie clona este repositorio en un directorio externo (`BIXIE_CMDS_HOME`) y ejecuta `src/worker.js`. El proceso usa IPC de Node, no HTTP público ni un segundo Gateway.

Comandos de desarrollador desde Discord:

- `b;ejecutar commands` — iniciar el proceso.
- `b;reload commands` — descargar cambios de `main`, validar el catálogo y sincronizar los comandos Slash.
- `b;apagar commands` — detener el proceso del catálogo; Bixie conserva la última versión válida cargada.
- `b;estado commands` — consultar estado y versión activa.

También se aceptan `comandos` como alias del objetivo.

## Edición segura

1. Edita el JSON correspondiente.
2. Ejecuta `npm test` antes de publicar.
3. Fusiona o envía el cambio a `main`.
4. Ejecuta `b;reload commands` en Discord.

El worker reemplaza su catálogo únicamente después de validar el manifiesto, las secciones, los nombres únicos y las descripciones. Si la nueva versión es inválida, conserva la última versión válida y devuelve el error.

## Desarrollo local

```bash
npm test
npm start
```
