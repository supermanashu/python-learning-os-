# Python Learning OS

[![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)](https://vite.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-ISC-green)](LICENSE)

A complete, interactive Python learning platform where lessons, exercises, quizzes, interview questions, projects, and reference material run from a modern web interface.

Python Learning OS uses [Pyodide](https://pyodide.org/) to execute real Python directly in the browser—no server or local Python installation required.

**🌐 Live Project:** [https://github.com/supermanashu/python-learning-os-](https://github.com/supermanashu/python-learning-os-)

## ✨ Features

- **Interactive Python runtime** powered by Pyodide
- **Structured lessons** covering Python fundamentals and advanced topics
- **Coding exercises** with automated test cases
- **Quizzes** for quick knowledge checks
- **Interview preparation** with focused questions and answers
- **Built-in reference** for Python functions, standard library modules, and errors
- **Practical projects** for hands-on learning
- **Cheat sheets and glossary** for fast revision
- **Code editor** with syntax highlighting and autocomplete
- **Dark and light themes**
- **Responsive interface** for desktop and mobile

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | User interface |
| TypeScript | Application logic and content types |
| Vite | Development and production build tool |
| Tailwind CSS | Utility-first styling |
| React Router | Client-side routing |
| CodeMirror | Python code editor |
| Pyodide | Browser-based Python 3.14 runtime |
| tsx | TypeScript scripts and content verification |

## 🚀 Getting Started

### Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- A modern browser with WebAssembly support

### Installation

```bash
git clone https://github.com/supermanashu/python-learning-os-.git
cd python-learning-os-
npm install
```

### Start the development server

```bash
npm run dev
```

Open the local URL displayed by Vite, usually:

```text
http://localhost:5173
```

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build |
| `npm run typecheck` | Run the TypeScript compiler |
| `npm run verify` | Verify all learning content |
| `npm run inventory` | Inventory generated learning content |

## 🏗️ Production Build

```bash
npm run build
npm run preview
```

The compiled application is generated in the `dist` directory.

## 📚 Content Structure

Educational content is authored as TypeScript files and organized into lessons, exercises, quizzes, interview preparation, projects, built-ins, standard library references, error guides, cheat sheets, and glossary entries.

Content is validated with:

```bash
npm run verify
npm run inventory
```

For content conventions and quality requirements, see [CONTENT_GUIDE.md](CONTENT_GUIDE.md).

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes.
4. Run validation:

   ```bash
   npm run typecheck
   npm run verify
   npm run build
   ```

5. Commit and push your changes.
6. Open a pull request.

Please ensure Python examples are accurate and deterministic. Browser-specific examples should follow the rules in `CONTENT_GUIDE.md`.

## 📝 License

This project is currently marked with the ISC license in `package.json`. Verify the `LICENSE` file before redistributing or publishing the project.

## 👤 Author

Created and maintained by [supermanashu](https://github.com/supermanashu).

---

If you find this project useful, consider giving the repository a star ⭐
