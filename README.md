<h2 align="center">
  Log Analyzer<br/>
  <a href="https://github.com/NaderEmad9/log-analyzer" target="_blank">GitHub Repository</a>
</h2>

There is also a [Flutter version](https://github.com/NaderEmad9/log_app) of this tool, which I wrote for its owner.


## Overview

**Log Analyzer** opens log files on your own device and lets you search and filter them, on the web or as a desktop app. The files are never uploaded.  
Built with React, TypeScript, Tailwind CSS, shadcn/ui, and packaged for desktop with [Tauri](https://tauri.app/).

---

## Features

- Open `.log` and `.txt` files by drag and drop or with the file picker
- Search the text of all open logs
- Lines sorted into error, warning and success/info
- Filter by a range of dates and times
- An overview with the numbers
- Light and dark mode
- Runs in the browser, or on the desktop with Tauri
- Built for macOS and Windows

---

## Screenshots

### Dark mode

<div align="center">
  <img alt="Dark Mode Screenshot 1" src="./screenshots/dark2.png" width="600"/>
  <br/><br/>
  <img alt="Dark Mode Screenshot 2" src="./screenshots/dark1.png" width="600"/>
  <br/><br/>
  <img alt="Dark Mode Screenshot 3" src="./screenshots/dark3.png" width="600"/>
  <br/><br/>
  <img alt="Dark Mode Screenshot 4" src="./screenshots/dark4.png" width="600"/>
</div>

### Light mode

<div align="center">
  <img alt="Light Mode Screenshot 1" src="./screenshots/light2.png" width="600"/>
  <br/><br/>
  <img alt="Light Mode Screenshot 2" src="./screenshots/light1.png" width="600"/>
  <br/><br/>
  <img alt="Light Mode Screenshot 3" src="./screenshots/light3.png" width="600"/>
  <br/><br/>
  <img alt="Light Mode Screenshot 4" src="./screenshots/light4.png" width="600"/>
</div>

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- **Tauri prerequisites (for desktop build):**
  - **Windows:**
    - [Rust & Cargo](https://www.rust-lang.org/tools/install)
    - [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
    - [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
  - **macOS:**
    - [Rust & Cargo](https://www.rust-lang.org/tools/install)
    - Xcode Command Line Tools (`xcode-select --install`)
  - See [Tauri's official guide](https://v2.tauri.app/start/prerequisites/) for more details.

### Installation (Web)

```sh
git clone https://github.com/NaderEmad9/log-analyzer.git
cd log-analyzer
npm install
npm run dev
```
Open [http://localhost:8080](http://localhost:8080) in your browser.

### Installation (Desktop via Tauri)

1. **Install Tauri prerequisites**  
   See [Tauri's official guide](https://v2.tauri.app/start/prerequisites/).

2. **Install dependencies**
   ```sh
   npm install
   npm install --save-dev @tauri-apps/cli@2
   ```

3. **Run in development mode**
   ```sh
   npx tauri dev
   ```

4. **Build desktop app**
   ```sh
   npx tauri build
   ```
   The installer/binary will be in the `src-tauri/target/release` directory.

---

## Usage

- Open one or more log files by drag and drop or with the file picker.
- Use the dashboard to filter by error/warning/success.
- Search logs instantly.
- Filter by date/time range.
- Expand files to view and search individual log entries.
- Toggle dark mode for a comfortable viewing experience.

---

## Built With

- [React.js](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Tauri](https://tauri.app/) (for desktop)
- [React Router](https://reactrouter.com/)

---

## Folder Structure

```
log-analyzer/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── utils/
│   └── ...
├── src-tauri/           
├── screenshots/         
├── package.json
└── README.md
```

---

## Deployment

- **Web:** Deploy the `dist` folder to any static host (Vercel, Netlify, GitHub Pages, etc.)
  ```sh
  npm run build
  ```
- **Desktop:** Build with Tauri as above.

---

## License

This project is licensed under the MIT License.  
See the [LICENSE](./LICENSE) file for details.
