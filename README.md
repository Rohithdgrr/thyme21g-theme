<div align="center">

![Thyme21g Theme](https://img.shields.io/badge/Thyme21g-Theme-94E2D5?style=for-the-badge&logo=visualstudiocode&logoColor=white)
[![Version](https://img.shields.io/badge/version-0.0.1-F38BA8?style=for-the-badge)](https://github.com/Rohithdgrr/thyme21g-theme/releases)
[![License](https://img.shields.io/badge/license-MIT-A6E3A1?style=for-the-badge)](LICENSE)
[![VS Code](https://img.shields.io/badge/VS%20Code-Compatible-89B4FA?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)

<h1>
  <img src="https://raw.githubusercontent.com/Rohithdgrr/thyme21g-theme/main/images/icon.png" width="80" alt="Thyme21g Logo" />
  <br/>
  🌿 Thyme21g Theme
</h1>

**A beautiful, muted yet vibrant VS Code theme with carefully selected colors that are easy on the eyes during long coding sessions.**

[Installation](#-installation) • [Features](#-features) • [Color Palette](#-color-palette) • [Recommended Settings](#-recommended-settings)

<img src="https://raw.githubusercontent.com/Rohithdgrr/thyme21g-theme/main/images/preview.png" width="80%" alt="Thyme21g Theme Preview" />

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎨 Design Philosophy
- **Muted yet vibrant** color palette
- **Carefully selected contrast** for better readability
- **Eye-friendly** tones for extended coding sessions
- **Elegant aesthetics** that reduce visual fatigue

</td>
<td width="50%">

### 💻 Technical Features
- Support for **all major programming languages**
- **Semantic highlighting** support
- **Terminal theming** integration
- **Git integration** colors
- **Bracket pair** colorization ready

</td>
</tr>
</table>

---

## 🚀 Installation

### Method 1: VS Code Marketplace (Recommended)

1. Open **Extensions** view in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **"Thyme21g"**
3. Click **Install**
4. Open Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
5. Select **"Preferences: Color Theme"**
6. Choose **"Thyme21g"**

### Method 2: Manual Installation

```bash
# Clone the repository
git clone https://github.com/Rohithdgrr/thyme21g-theme.git

# Copy to VS Code extensions folder
cd thyme21g-theme
cp -r . ~/.vscode/extensions/thyme21g-theme

# Or install the .vsix file
code --install-extension thyme21g-theme-0.0.1.vsix
```

### Method 3: Quick Install via VSIX

1. Download `thyme21g-theme-0.0.1.vsix` from [releases](https://github.com/Rohithdgrr/thyme21g-theme/releases)
2. Open VS Code
3. Go to Extensions → "..." → "Install from VSIX"
4. Select the downloaded file

---

## 🎨 Color Palette

<div align="center">

| Color | Hex Code | Usage |
|-------|----------|-------|
| ![Background](https://via.placeholder.com/20/1E1E2E/1E1E2E?text=+) | `#1E1E2E` | Background |
| ![Foreground](https://via.placeholder.com/20/CDD6F4/CDD6F4?text=+) | `#CDD6F4` | Foreground |
| ![Blue](https://via.placeholder.com/20/89B4FA/89B4FA?text=+) | `#89B4FA` | Keywords, Functions |
| ![Red](https://via.placeholder.com/20/F38BA8/F38BA8?text=+) | `#F38BA8` | Strings, Errors |
| ![Green](https://via.placeholder.com/20/A6E3A1/A6E3A1?text=+) | `#A6E3A1` | Success, Comments |
| ![Yellow](https://via.placeholder.com/20/F9E2AF/F9E2AF?text=+) | `#F9E2AF` | Warnings, Constants |
| ![Purple](https://via.placeholder.com/20/CBA6F7/CBA6F7?text=+) | `#CBA6F7` | Types, Classes |
| ![Teal](https://via.placeholder.com/20/94E2D5/94E2D5?text=+) | `#94E2D5` | Special keywords |
| ![Pink](https://via.placeholder.com/20/F5E0DC/F5E0DC?text=+) | `#F5E0DC` | Cursor, Highlights |
| ![Orange](https://via.placeholder.com/20/FAB387/FAB387?text=+) | `#FAB387` | Numbers |
| ![Gray1](https://via.placeholder.com/20/6C7086/6C7086?text=+) | `#6C7086` | Disabled |
| ![Gray2](https://via.placeholder.com/20/9399B2/9399B2?text=+) | `#9399B2` | Comments |
| ![Surface1](https://via.placeholder.com/20/45475A/45475A?text=+) | `#45475A` | Surface |
| ![Surface2](https://via.placeholder.com/20/585B70/585B70?text=+) | `#585B70` | Surface variant |
| ![Surface0](https://via.placeholder.com/20/313244/313244?text=+) | `#313244` | Surface 0 |
| ![Base](https://via.placeholder.com/20/181825/181825?text=+) | `#181825` | Base color |

</div>

### 🖼️ Theme Preview

```typescript
// TypeScript Example showcasing theme colors
interface User {
  id: number;           // 🟡 Yellow - Numbers
  name: string;         // 🔴 Red - Strings
  isActive: boolean;    // 🔵 Blue - Keywords
}

class UserService {
  private users: User[] = [];  // 🟣 Purple - Types
  
  public async fetchUsers(): Promise<User[]> {
    try {
      const response = await fetch('/api/users');
      return response.json();  // 🟢 Green - Success
    } catch (error) {
      throw new Error('Failed');  // 🔴 Red - Errors
    }
  }
}
```

---

## ⚙️ Recommended Settings

For the **ultimate coding experience**, add these to your `settings.json`:

```json
{
  "editor.fontFamily": "'Fira Code', 'JetBrains Mono', 'Cascadia Code', monospace",
  "editor.fontLigatures": true,
  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.letterSpacing": 0.5,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.smoothScrolling": true,
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "editor.renderWhitespace": "boundary",
  "editor.minimap.enabled": true,
  "editor.minimap.renderCharacters": false,
  "workbench.colorCustomizations": {
    "[Thyme21g]": {
      "editorCursor.foreground": "#F5E0DC",
      "editor.lineHighlightBackground": "#31324480",
      "editor.selectionBackground": "#585B7080",
      "editor.selectionHighlightBackground": "#45475A80"
    }
  },
  "workbench.tree.indent": 16,
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.lineHeight": 1.2
}
```

### 🔤 Recommended Fonts

| Font | Ligatures | Link |
|------|-----------|------|
| **Fira Code** | ✅ | [Download](https://github.com/tonsky/FiraCode) |
| **JetBrains Mono** | ✅ | [Download](https://www.jetbrains.com/lp/mono/) |
| **Cascadia Code** | ✅ | [Download](https://github.com/microsoft/cascadia-code) |
| **SF Mono** | ❌ | macOS only |

---

## 🛠️ Supported Languages

<div align="center">

| Language | Status | Language | Status |
|----------|--------|----------|--------|
| JavaScript/TypeScript | ✅ Full | Python | ✅ Full |
| React/JSX/TSX | ✅ Full | Java | ✅ Full |
| HTML/CSS/SCSS | ✅ Full | C/C++ | ✅ Full |
| JSON/YAML | ✅ Full | Go | ✅ Full |
| Markdown | ✅ Full | Rust | ✅ Full |
| SQL | ✅ Full | PHP | ✅ Full |
| Bash/Shell | ✅ Full | Ruby | ✅ Full |

</div>

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### 🐛 Bug Reports

If you find any issues with syntax highlighting or color contrast, please [open an issue](https://github.com/Rohithdgrr/thyme21g-theme/issues) with:
- Screenshot of the issue
- Code snippet that shows the problem
- Your VS Code version

---

## 📸 Screenshots

<div align="center">

### JavaScript/React
<img src="https://raw.githubusercontent.com/Rohithdgrr/thyme21g-theme/main/images/js-preview.png" width="80%" alt="JavaScript Preview" />

### Python
<img src="https://raw.githubusercontent.com/Rohithdgrr/thyme21g-theme/main/images/python-preview.png" width="80%" alt="Python Preview" />

### Terminal
<img src="https://raw.githubusercontent.com/Rohithdgrr/thyme21g-theme/main/images/terminal-preview.png" width="80%" alt="Terminal Preview" />

</div>

---

## 📦 What's Included

```
thyme21g-theme/
├── 📁 .vscode/              # VS Code configuration
├── 📁 images/               # Theme screenshots & icon
├── 📁 themes/               # Theme JSON files
│   └── Thyme21g-color-theme.json
├── 📄 .vscodeignore         # VS Code extension ignore
├── 📄 CHANGELOG.md          # Version history
├── 📄 LICENSE               # MIT License
├── 📄 README.md             # This file
├── 📄 package.json          # Extension manifest
└── 📦 thyme21g-theme-0.0.1.vsix  # Packaged extension
```

---

## 📝 Changelog

### [0.0.1] - Initial Release
- ✅ Initial theme release
- ✅ Support for all major programming languages
- ✅ Terminal theming
- ✅ Git integration colors

See [CHANGELOG.md](CHANGELOG.md) for full version history.

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Inspired by the need for eye-friendly coding themes
- Color palette carefully crafted for extended coding sessions
- Community feedback and contributions welcome!

---

<div align="center">

### 💚 Enjoy coding with Thyme21g!

**Made with ❤️ by [Rohith](https://github.com/Rohithdgrr)**

[![GitHub](https://img.shields.io/badge/GitHub-Rohithdgrr-181717?style=flat-square&logo=github)](https://github.com/Rohithdgrr)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B6B?style=flat-square&logo=google-chrome&logoColor=white)](https://rohithdgrr.github.io/Protfolio/)

⭐ **Star this repo if you like it!** ⭐

</div>
