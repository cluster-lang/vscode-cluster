# Cluster Language Support for Visual Studio Code

Official syntax highlighting, grammar tokenization, auto-closing brackets, and language configuration for the **Cluster Programming Language** (`.cl`, `.zk`, `.cld`).

---

## ✨ Features

- **Blazing-Fast Syntax Highlighting:** Full TextMate grammar tokenization for pure Cluster language features, models, functions, qualifiers, ownership, and concurrency.
- **Universal Multi-Extension Support:**
  - `.cl` — Standard Cluster systems and application files
  - `.zk` — Core compiler & cryptographic source files
  - `.cld` — Cluster Document format (used by Cluster SSG & documentation engines)
  - `.clc` — Cluster Container specifications
  - `.cls` — Cluster Style definitions
  - `.clb` — Cluster Binary Wire schema definitions
  - `.clw` — Cluster Web components
- **Language Configuration:** Automatic bracket pairing, indentation rules, quote pairing, and comment toggling (`//` and `#`).
- **Official Icons:** Built-in branded Cluster file icons for light and dark VS Code themes.

---

## 📦 Installation

### Option 1: Install from VSIX Package
1. Download the latest `vscode-cluster-1.0.0.vsix` from [GitHub Releases](https://github.com/cluster-lang/vscode-cluster/releases).
2. Open VS Code.
3. Press `Ctrl + Shift + P` (or `Cmd + Shift + P` on macOS) and type:
   ```
   Extensions: Install from VSIX...
   ```
4. Select the downloaded `.vsix` file.

### Option 2: Manual Installation (Developer Mode)
Copy this directory directly to your VS Code extensions folder:
```bash
# Linux / macOS
cp -r vscode-cluster ~/.vscode/extensions/cluster-lang.vscode-cluster-1.0.0

# Windows (PowerShell)
Copy-Item -Recurse vscode-cluster "$HOME\.vscode\extensions\cluster-lang.vscode-cluster-1.0.0"
```
Restart or reload VS Code (`Developer: Reload Window`).

---

## 🤝 Contribution Guidelines

All contributions must adhere to the pure Cluster language specification. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our contributor agreement and file header requirements.

---

## 📜 License

Cluster Community & Fair-Source License (CCFL v2.0 / Strict-Distribution).  
Copyright (c) 2026 Mohammad Zaid (zk-mohammad) / Cluster Organization. See [LICENSE](LICENSE) for details.

