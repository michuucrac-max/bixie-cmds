# Esquema del catálogo Bixie Commands

## Responsabilidad

Este repositorio mantiene las definiciones de comandos Slash de Bixie Discord, el manifiesto de secciones y las rutas de dashboard. No ejecuta el bot, no se conecta al Gateway de Discord y no contiene los controladores funcionales.

El proceso principal del repositorio Bixie mantiene la conexión Discord, los eventos y las operaciones reales. El worker independiente de este catálogo valida y sirve las definiciones mediante IPC local.

El registro de comandos de Bixie Matator vive en el repositorio Bixie Matator y no debe combinarse con este proyecto.

## Estructura

| Archivo | Responsabilidad |
| --- | --- |
| catalog/manifest.json | Versión del esquema, idioma y orden de secciones. |
| catalog/base-commands.json | Definiciones Slash de base. |
| catalog/sections/community.json | Sección Comunidad y sus controladores. |
| catalog/sections/security.json | Seguridad y moderación. |
| catalog/sections/roles.json | Roles y programación. |
| catalog/sections/xp.json | Experiencia, niveles y rangos. |
| catalog/sections/tickets.json | Tickets y soporte. |
| catalog/sections/server.json | Servidor, perfil de Bixie y voz temporal. |
| catalog/sections/tools.json | Herramientas y utilidades. |
| catalog/sections/economy.json | Economía. |
| catalog/sections/social.json | Comandos sociales independientes. |
| catalog/sections/personal.json | TTS e interacciones personales. |

## Ámbitos del manifiesto

Cada entrada del manifiesto define un identificador de sección, el JSON asociado y el ámbito:

- dashboard: define comandos que abren páginas o grupos dentro del dashboard.
- standalone: define comandos Slash independientes que el router entrega a sus controladores.
- personal: define módulos personales que se registran y gestionan con las reglas de cuenta correspondientes.

Cada JSON de sección incluye schemaVersion, id, title, description, controllers y el objeto commands. Las listas de rutas y comandos describen el catálogo; los controladores deben existir en el proyecto Bixie y validar las entradas.

## Flujo de publicación

1. Edita solo el manifiesto o el JSON de sección afectado.
2. Comprueba que todos los comandos estén en el ámbito correcto.
3. Ejecuta npm test.
4. Publica el cambio directamente en main.
5. En Bixie Discord, un desarrollador verificado solicita b;reload commands.
6. El worker descarga main, valida el catálogo completo y aplica la nueva versión.
7. Si la nueva versión no valida, Bixie conserva el último catálogo válido.

El proceso principal no se reinicia y el Gateway no se vuelve a conectar. El worker no debe manipular las credenciales ni los datos del bot.

## Pruebas

Desde la raíz del repositorio:

- npm test: ejecuta el conjunto completo de pruebas del catálogo.
- npm start: inicia el proceso worker para desarrollo local; requiere el transporte IPC del runtime correspondiente para integrarse con Bixie.

La validación debe impedir archivos ausentes, IDs repetidos, comandos duplicados, referencias de controlador inválidas o secciones no declaradas.

## Límites y reglas de separación

- No añadas comandos Matator a este catálogo.
- No cambies el código de un controlador funcional solo para modificar el título o el orden de una sección.
- No registres un comando si el controlador no está disponible.
- No presentes una función como disponible si el módulo aún no tiene implementación y pruebas.
- No añadas secretos, tokens, claves OAuth ni IDs privados al catálogo.
- Los nombres de los comandos son identificadores públicos; las descripciones deben seguir siendo comprensibles en español.

## Referencias

- [Bixie Discord](https://github.com/michuucrac-max/bixie)
- [Guía del catálogo en Bixie](https://github.com/michuucrac-max/bixie/blob/main/commands/README.md)
- [Bixie Hub](https://bixiehub.go.altare.global/)
