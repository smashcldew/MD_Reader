# MD_Reader

[繁體中文](README.md) | English

> Handy when your AI agent writes a lot of .md documents.

A desktop Markdown reader that is **read-only by default**. When AI agents, notes or projects leave you with piles of `.md` files, open the whole folder and browse it from the file tree without worrying about changing something by accident.

Built with Electron. Windows only for now, with a Traditional Chinese interface.

Current version: **v1.0.0**

![Edit mode: source on the left, live preview on the right](docs/screenshot.png)

## Features

- **Open files or folders**: pick one or more `.md` files, or open a whole folder and see its structure as a file tree
- **Read-only by default**: every document opens locked, and editing requires unlocking and confirming
- **Live preview while editing**: source on the left, preview on the right, and `Ctrl+S` saves straight to the original file
- **Unsaved changes**: edited files get a yellow dot in the tree, and closing the window warns you
- **File name search**: quickly filter the file tree
- **On-page contents**: on wide screens, headings are listed on the right and jump when clicked
- **Links and images**:
  - Relative links to other `.md` files open inside the reader
  - Local images with relative paths are displayed
  - External addresses open in your default browser
- **Drag and drop**: drop files or folders onto the window
- **Remembers the last folder**: loads it on the next start and opens `README.md` first
- **Skips clutter**: ignores folders such as `node_modules`, `.git` and `dist`

## Download

Get the latest `MD-Reader-Portable-x.x.x.exe` from [Releases](https://github.com/smashcldew/MD_Reader/releases) and double-click it. No installation needed.

> The program is not code-signed, so Windows may show a SmartScreen warning the first time. Choose "More info → Run anyway".

## Shortcuts

| Action | Keys |
| --- | --- |
| Open files | `Ctrl+O` |
| Open a folder | `Ctrl+Shift+O` |
| Unlock / lock editing | `Ctrl+E` |
| Save | `Ctrl+S` |
| Search file names | `Ctrl+P` |
| Show / hide the sidebar | `Ctrl+B` |
| Reload from disk | `F5` |
| Zoom in / out / reset | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

## Run from source

Requires [Node.js](https://nodejs.org/) (LTS recommended) and [Git](https://git-scm.com/).

```bash
git clone https://github.com/smashcldew/MD_Reader.git
cd MD_Reader
npm install
npm start
```

Without Git, use **Code → Download ZIP** on the repository page, unzip it, then run `npm install` and `npm start` in that folder.

## Build it yourself

```bash
npm run dist
```

This creates two files in `dist/`:

- `MD-Reader-Setup-x.x.x.exe`: the installer, which also registers `.md` files so double-clicking opens them in this program
- `MD-Reader-Portable-x.x.x.exe`: the portable version

> The installer has to be built on Windows.

## Project structure

```
MD_Reader
├─ main.js            # Main process: window, menu, file access, file association
├─ preload.js         # Safe bridge between the main process and the interface
├─ package.json       # Dependencies and build settings
└─ renderer/
   ├─ index.html      # Interface
   ├─ renderer.js     # Interface logic: file tree, rendering, editing
   └─ style.css       # Styles
```

## Packages used

- [Electron](https://www.electronjs.org/): desktop application framework
- [marked](https://marked.js.org/): Markdown parsing
- [DOMPurify](https://github.com/cure53/DOMPurify): filters HTML so malicious code in documents cannot run
- [electron-builder](https://www.electron.build/): packages the program as an exe

## License

[MIT License](LICENSE) © 2026 cldew
