# Sabbir Theme 🌙

**A beautiful dark theme for Visual Studio Code.**

---

## ✅ Features

- Clean, low-contrast dark UI for comfortable long sessions
- Carefully tuned editor colors for syntax, UI and terminals
- Theme-provided editor font defaults (Fira Code + ligatures) when the theme is active
- Includes token colors for common languages (JS/TS, HTML, CSS, JSON)

---

## 💿 Install

- From the VS Code Marketplace: Search **Sabbir Theme** and install.
- Locally (from source):

```bash
# clone
git clone <repo-url>
cd sabbir-vscode-theme
npm install

# run in the Extension Development Host (press F5 in VS Code)
# or build the extension
npm run package
# then install the produced VSIX using:
# code --install-extension sabbir-vscode-theme-<version>.vsix
```

---

## ⚙️ Configuration & Customization

This theme provides a default font and ligatures when it's active via the extension configuration defaults:

```json
"[Sabbir Theme]": {
  "editor.fontFamily": "Fira Code, Consolas, 'Courier New', monospace",
  "editor.fontLigatures": true
}
```

You can override these in your user or workspace settings:

```json
"editor.fontFamily": "JetBrains Mono, Menlo, monospace",
"editor.fontLigatures": false
```

---

## 🛠 Development

- Use `npm run watch` to build in watch mode while editing.
- Press **F5** in VS Code to open an Extension Development Host for live testing.
- Run tests:

```bash
npm run test
```

---

## 🤝 Contributing

Contributions are welcome! Please open issues or PRs with fixes, improvements or design tweaks. Please:

1. Fork the repo
2. Create a branch for your work
3. Open a pull request describing the change

See `CONTRIBUTING.md` (if present) for more details.

---

## 📄 License

This project currently does not include a LICENSE file in the repository — add one (MIT recommended) before publishing if you want to set the terms of reuse.

---

## 📌 Notes

- See `CHANGELOG.md` for release notes and version history.
- If you want specific screenshots added to the README, add images to `/images` and I can update the README to include them.

---

Made with ❤️ by Sabbir
