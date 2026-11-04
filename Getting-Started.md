# Getting Started

## Requirements

- [Node.js](https://nodejs.org) 18+ (for running from source or building the app).
- A modern browser (Chrome or Safari).

Everything runs locally — no account, no API keys, nothing in the cloud.

## Option A — Desktop app

Download the installer from the repo's Releases, then:

- **macOS** — open the `.dmg`, drag to Applications.
- **Windows** — run the `.exe`.

First launch creates an editable projects folder at
`Documents/CodeToUI Playground` (one subfolder per project).

> ⚠️ The builds are **unsigned**, so your OS will warn about an unidentified
> developer. macOS: right-click → **Open** → **Open** (or System Settings →
> Privacy & Security → **Open Anyway**). Windows: **More info → Run anyway**.
> Only do this for downloads you trust.

## Option B — Run from source

```bash
git clone https://github.com/djbohl/CodeToUI-Playground codetoui-playground
cd codetoui-playground
npm install
npm run dev
```

Open the printed URL (usually http://localhost:5173). Projects live in the
repo's `projects/` folder in this mode.

## Build the desktop app

```bash
npm run app:build:mac   # on a Mac
npm run app:build:win   # on Windows
```

Build each platform's installer on that platform. Output lands in `release/`.
