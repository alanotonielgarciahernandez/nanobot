<div align="center">

# Nanobot (Legacy)

**Discord bot written in JavaScript with discord.js.**  
**Bot de Discord escrito en JavaScript con discord.js.**

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![discord.js](https://img.shields.io/badge/discord.js-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.js.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

</div>

---

## What it does / Qué hace

- Basic Discord commands (ping, 8ball, clear).  
  *Comandos básicos de Discord (ping, 8ball, clear).*

- Phone access system with daily tasks.  
  *Sistema de acceso al teléfono con tareas diarias.*

- Scheduled daily countdown messages with GIFs.  
  *Mensajes diarios programados con cuentas regresivas y GIFs.*

## Commands / Comandos

| Command / Comando | Description / Descripción |
|-------------------|---------------------------|
| `ping` | Check if the bot is online / Verificar si el bot está en línea |
| `8ball` | Magic 8-ball answer / Respuesta de bola mágica 8 |
| `clear [n]` | Delete the last n messages / Eliminar los últimos n mensajes |
| `phone` | Request phone access by completing a task / Solicitar acceso al teléfono completando una tarea |
| `verify` | Manually verify a phone task (admin) / Verificar manualmente una tarea de teléfono (admin) |

## Tech Stack / Tecnologías

- **Language / Lenguaje:** JavaScript
- **Runtime:** Node.js
- **Library:** discord.js
- **Package Manager:** Yarn

## How to run it / Cómo correrlo

### Requirements / Requisitos

- Node.js
- Yarn
- Discord bot token

### Steps / Pasos

```bash
git clone -b legacy https://github.com/alanotonielgarciahernandez/nanobot.git
cd nanobot
yarn install
# Add your bot token to config.json
yarn dev
```

## Status / Estado

Legacy version (JavaScript). No longer actively maintained.  
*Versión legacy (JavaScript). Ya no se mantiene activamente.*

The current version is available on the [master branch](https://github.com/alanotonielgarciahernandez/nanobot).  
*La versión actual está disponible en la [rama master](https://github.com/alanotonielgarciahernandez/nanobot).*

## License / Licencia

MIT
