# IDE Environment Setup

> A well-configured IDE dramatically boosts productivity. This document covers VS Code settings, essential extensions, workspace vs user scope, and launch.json debugger configs for Next.js and React Native.

---

## Table of Contents
1. [settings.json — Key Settings](#1-settingsjson--key-settings)
2. [keybindings.json](#2-keybindingsjson)
3. [Essential Extensions](#3-essential-extensions)
4. [Workspace vs User Settings](#4-workspace-vs-user-settings)
5. [launch.json — Debugger Config](#5-launchjson--debugger-config)
6. [External References](#external-references)

---

## 1. settings.json — Key Settings

Access via `⌘,` (Mac) or `Ctrl+,` (Windows/Linux), then click the `{}` icon top-right to edit JSON.

```jsonc
// .vscode/settings.json  (workspace-level, checked into git)
{
  // Editor
  "editor.fontSize": 14,
  "editor.fontFamily": "JetBrains Mono, Fira Code, Menlo, monospace",
  "editor.fontLigatures": true,
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.wordWrap": "on",
  "editor.lineHeight": 1.6,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": true,
  "editor.inlayHints.enabled": "on",
  "editor.linkedEditing": true,       // auto-rename matching HTML tags

  // Formatting
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter"
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "explicit"
  },

  // Files
  "files.autoSave": "onFocusChange",
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.exclude": {
    "**/.git": true,
    "**/node_modules": true,
    "**/__pycache__": true
  },

  // Explorer
  "explorer.confirmDelete": false,
  "explorer.sortOrder": "type",
  "explorer.fileNesting.enabled": true,
  "explorer.fileNesting.patterns": {
    "*.ts": "${capture}.js, ${capture}.test.ts, ${capture}.spec.ts",
    "*.tsx": "${capture}.test.tsx, ${capture}.stories.tsx",
    "tailwind.config.*": "postcss.config.*",
    "package.json": "package-lock.json, yarn.lock, pnpm-lock.yaml, .npmrc"
  },

  // Terminal
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.fontFamily": "JetBrains Mono",

  // Git
  "git.autofetch": true,
  "git.confirmSync": false,
  "gitlens.codeLens.enabled": true,

  // TypeScript / JavaScript
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always",

  // Tailwind CSS
  "tailwindCSS.experimental.classRegex": [
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["cn\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"]
  ],

  // Prettier
  "prettier.singleQuote": true,
  "prettier.semi": true,
  "prettier.trailingComma": "es5",
  "prettier.printWidth": 100,
  "prettier.tabWidth": 2,

  // ESLint
  "eslint.validate": ["javascript", "javascriptreact", "typescript", "typescriptreact"],

  // Workbench
  "workbench.colorTheme": "One Dark Pro",
  "workbench.iconTheme": "material-icon-theme",
  "workbench.startupEditor": "none",
  "breadcrumbs.enabled": true
}
```

---

## 2. keybindings.json

Access via `⌘K ⌘S` → click the `{}` icon.

```jsonc
// keybindings.json
[
  // Move lines up/down
  { "key": "alt+up",   "command": "editor.action.moveLinesUpAction",   "when": "editorTextFocus" },
  { "key": "alt+down", "command": "editor.action.moveLinesDownAction",  "when": "editorTextFocus" },

  // Duplicate line below
  { "key": "shift+alt+down", "command": "editor.action.copyLinesDownAction", "when": "editorTextFocus" },

  // Toggle terminal
  { "key": "ctrl+`", "command": "workbench.action.terminal.toggleTerminal" },

  // Format document
  { "key": "shift+alt+f", "command": "editor.action.formatDocument", "when": "editorHasDocumentFormattingProvider" },

  // Rename symbol
  { "key": "f2", "command": "editor.action.rename", "when": "editorHasRenameProvider && editorTextFocus" },

  // Go to definition / back
  { "key": "f12",       "command": "editor.action.revealDefinition",  "when": "editorHasDefinitionProvider" },
  { "key": "alt+left",  "command": "workbench.action.navigateBack" },
  { "key": "alt+right", "command": "workbench.action.navigateForward" },

  // Close all editors
  { "key": "ctrl+shift+w", "command": "workbench.action.closeAllEditors" },

  // Multi-cursor
  { "key": "ctrl+d", "command": "editor.action.addSelectionToNextFindMatch", "when": "editorFocus" }
]
```

---

## 3. Essential Extensions

### Extension List

| Extension | ID | Purpose |
|---|---|---|
| **Prettier** | `esbenp.prettier-vscode` | Opinionated code formatter (JS/TS/CSS/JSON) |
| **ESLint** | `dbaeumer.vscode-eslint` | JavaScript/TypeScript linting with auto-fix |
| **GitLens** | `eamodio.gitlens` | Inline git blame, commit history, diff views |
| **Thunder Client** | `rangav.vscode-thunder-client` | Lightweight REST/GraphQL client (like Postman) |
| **Tailwind CSS IntelliSense** | `bradlc.vscode-tailwindcss` | Autocomplete, hover preview, syntax highlight for Tailwind |
| **ES7+ React Snippets** | `dsznajder.es7-react-js-snippets` | Fast React/RN/Redux boilerplate snippets |
| **Dart** | `dart-code.dart-code` | Dart language support |
| **Flutter** | `dart-code.flutter` | Flutter dev tools, hot reload, widget inspector |
| **One Dark Pro** | `zhuangtongfa.material-theme` | Popular dark theme |
| **Material Icon Theme** | `pkief.material-icon-theme` | File/folder icons in explorer |
| **Path IntelliSense** | `christian-kohler.path-intellisense` | Autocomplete file paths in import statements |
| **Error Lens** | `usernamehw.errorlens` | Inline error/warning messages |
| **Auto Rename Tag** | `formulahendry.auto-rename-tag` | Auto-rename paired HTML/JSX tags |
| **Better Comments** | `aaron-bond.better-comments` | Color-coded comment categories (`//!`, `//?`, `//TODO`) |
| **DotENV** | `mikestead.dotenv` | Syntax highlighting for `.env` files |

### Installing via CLI

```bash
# Install all at once
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension eamodio.gitlens
code --install-extension rangav.vscode-thunder-client
code --install-extension bradlc.vscode-tailwindcss
code --install-extension dsznajder.es7-react-js-snippets
code --install-extension dart-code.dart-code
code --install-extension dart-code.flutter
code --install-extension usernamehw.errorlens
```

### ES7 React Snippets Cheat Sheet

| Snippet | Expands To |
|---|---|
| `rafce` | Arrow function component with named export |
| `rafc` | Arrow function component (no export) |
| `rfc` | Functional component |
| `rnf` | React Native functional component |
| `usf` | `useState` hook |
| `uef` | `useEffect` hook |
| `imp` | `import X from 'Y'` |
| `imn` | `import 'Y'` |

---

## 4. Workspace vs User Settings

```
Settings Hierarchy (highest priority wins):
  1. Workspace Folder Settings  (.vscode/settings.json in subfolder)
  2. Workspace Settings         (.vscode/settings.json at root)
  3. User Settings              (~/.config/Code/User/settings.json)
  4. Default Settings           (VS Code built-in)
```

| Scope | File Location | Use For |
|---|---|---|
| **User** | `~/Library/Application Support/Code/User/settings.json` | Global preferences (theme, font, keybindings) |
| **Workspace** | `<project>/.vscode/settings.json` | Project-specific (formatter, linter rules) |
| **Folder** | `<subfolder>/.vscode/settings.json` | Monorepo per-package overrides |

> **Best Practice:** Commit `.vscode/settings.json` (project-specific settings) and `.vscode/extensions.json` (recommended extensions) to git. Never commit `launch.json` with sensitive environment variables.

### `.vscode/extensions.json` — Recommended Extensions

```jsonc
// .vscode/extensions.json
{
  "recommendations": [
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "eamodio.gitlens",
    "bradlc.vscode-tailwindcss",
    "dsznajder.es7-react-js-snippets"
  ]
}
```

---

## 5. launch.json — Debugger Config

Access via Run & Debug (`⌘⇧D`) → "create a launch.json file".

```jsonc
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [

    // ─── Next.js: Full-Stack Debug ──────────────────────────────────
    {
      "name": "Next.js: Debug Full Stack",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/.bin/next",
      "args": ["dev"],
      "cwd": "${workspaceFolder}",
      "env": {
        "NODE_OPTIONS": "--inspect"
      },
      "console": "integratedTerminal",
      "serverReadyAction": {
        "pattern": "- Local:.+(https?://.+)",
        "uriFormat": "%s",
        "action": "openExternally"
      }
    },

    // ─── Next.js: Attach to Running Dev Server ───────────────────────
    {
      "name": "Next.js: Attach to Dev Server",
      "type": "node",
      "request": "attach",
      "port": 9229,
      "skipFiles": ["<node_internals>/**"]
    },

    // ─── Next.js: Debug Client-Side (Chrome) ────────────────────────
    {
      "name": "Next.js: Debug Client (Chrome)",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}",
      "sourceMapPathOverrides": {
        "webpack://_N_E/./*": "${workspaceFolder}/*"
      }
    },

    // ─── React Native: Debug Android ────────────────────────────────
    {
      "name": "React Native: Android",
      "type": "reactnative",
      "request": "launch",
      "platform": "android",
      "target": "simulator",
      "cwd": "${workspaceFolder}"
    },

    // ─── React Native: Debug iOS ─────────────────────────────────────
    {
      "name": "React Native: iOS",
      "type": "reactnative",
      "request": "launch",
      "platform": "ios",
      "target": "simulator",
      "cwd": "${workspaceFolder}"
    },

    // ─── React Native: Attach to Expo Go ────────────────────────────
    {
      "name": "React Native: Attach to Expo",
      "type": "reactnativedirect",
      "request": "attach",
      "cwd": "${workspaceFolder}"
    },

    // ─── Python Flask API ────────────────────────────────────────────
    {
      "name": "Python: Flask",
      "type": "python",
      "request": "launch",
      "module": "flask",
      "env": {
        "FLASK_APP": "run.py",
        "FLASK_ENV": "development"
      },
      "args": ["run", "--no-debugger", "--no-reload"],
      "jinja": true,
      "cwd": "${workspaceFolder}"
    }

  ],

  // ─── Compound: Launch Full Stack ────────────────────────────────────
  "compounds": [
    {
      "name": "Full Stack: Next.js + Chrome",
      "configurations": ["Next.js: Debug Full Stack", "Next.js: Debug Client (Chrome)"]
    }
  ]
}
```

---

## External References

1. [VS Code Documentation](https://code.visualstudio.com/docs) — Official docs for settings, debugging, keybindings, and extensions
2. [Debugging Next.js — VS Code Blog](https://code.visualstudio.com/docs/nodejs/nextjs-tutorial) — Official Next.js debugging setup guide
3. [VS Code React Native Extension](https://github.com/microsoft/vscode-react-native) — React Native debugger for VS Code, setup and troubleshooting

---

*← [Back to README](../README.md) · Next: [Real-Time Sharing](./03-real-time-sharing.md) →*
