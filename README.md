# Media Player (Electron + React) — OCR Code Extraction

## Prerequisites
- Node.js (LTS recommended) + npm

## Install
In the project root, run:

```bash
npm install
```

This downloads and installs all packages listed in `package.json` (and their transitive dependencies) into `node_modules/`.

### Main packages installed
**Runtime dependencies** (used by the app):
- `react`
- `react-dom`
- `tesseract.js`
- `electron-squirrel-startup`
- `@vitejs/plugin-react`
- `optical`

**Dev/build dependencies** (used for running/building the Electron app):
- `electron`
- `vite`
- `@electron-forge/cli`
- `@electron-forge/plugin-vite`
- `@electron-forge/plugin-auto-unpack-natives`
- `@electron-forge/plugin-fuses`
- `@electron-forge/maker-squirrel`
- `@electron-forge/maker-zip`
- `@electron-forge/maker-deb`
- `@electron-forge/maker-rpm`
- `@electron/fuses`

## Run (development)

```bash
npm start
```

## Package/build (optional)

```bash
npm run make
```

