# Contributing to Cluster VS Code Extension

Thank you for your interest in contributing to **Cluster Language Support for Visual Studio Code**!

---

## 📜 Legal Stewardship & Contributor Agreement

> **Important License & Stewardship Notice:**  
> **By submitting a Pull Request, you agree that your contribution is 100% pure Cluster code and is licensed under the repository's CCFL v2.0 terms with copyright stewardship managed by Mohammad Zaid / cluster.**

---

## 🛡️ Core Rules for Contributions

Every contribution must strictly adhere to the following principles:

1. **Alignment with Compiler Specification:**  
   All syntax token definitions and keyword groups must reflect the official Cluster compiler (`cl`) syntax.
2. **Deterministic Tokenization:**  
   TextMate scopes must use standard VS Code grammar scopes (`keyword.control.cluster`, `entity.name.function.cluster`, `storage.type.cluster`, etc.) to guarantee seamless compatibility with all popular VS Code themes.
3. **Clean Code & No Cache Artifacts:**  
   Never commit `.vsix` packages, build outputs, or temporary editor logs.

---

## ✍️ Mandatory File Header & Contributor Attribution

To ensure your authorship is permanently recorded in the codebase and git history, **every contributed grammar or configuration file MUST include the following comment header**:

```json
/* ==============================================================================
 * File:           <filename>
 * Description:    <Brief description of grammar rules or changes>
 * Author:         <Your Full Name> (<your_email@domain.com>)
 * GitHub:         @<your_github_username>
 * Stewardship:    Mohammad Zaid / Cluster Organization (https://github.com/cluster-lang)
 * License:        CCFL v2.0 / Strict-Distribution
 * ============================================================================== */
```

---

## 🚀 Contribution Workflow

1. **Fork the Repository:** Fork `https://github.com/cluster-lang/vscode-cluster` to your GitHub account.
2. **Create a Feature Branch:** `git checkout -b feature/grammar-enhancement`
3. **Test in VS Code:** Press `F5` in VS Code to launch the Extension Development Host and verify your syntax highlighting in real-time.
4. **Commit & Open PR:** Submit a Pull Request targeting `cluster-lang/vscode-cluster:main`.
