# Ghost ShipKit Template

Minimal wrapper for deploying [Ghost CMS](https://ghost.org) via ShipKit.

## What this does

- Installs Ghost v5 via npm
- Configured and managed by ShipKit's deployment engine (PM2)
- MySQL database, SSL, reverse proxy handled automatically

## Manual usage

```bash
npm install
# Create config.production.json with your DB and URL settings
node node_modules/ghost/core/index.js
```
