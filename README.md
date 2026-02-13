# ⚡ AlgoSense AI — Algorithm Analyzer & Bug Fixer

![AlgoSense Banner](https://img.shields.io/badge/AlgoSense-AI%20Algorithm%20Analyzer-00e5ff?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMyAxMy4xNXYtLjN/Ii8+PC9zdmc+)
![Language](https://img.shields.io/badge/Language-Vanilla%20JS-f7df1e?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-00ff87?style=for-the-badge)

> **A browser-based AI engine that analyzes algorithms, detects bugs, and auto-generates fixed code — with zero backend required.**

---

## 🚀 Live Demo

Open `algorithm-analyzer.html` directly in your browser — no server, no install, no dependencies.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🔍 **Bug Detection** | Identifies logic bugs, off-by-one errors, null dereferences, and infinite loops |
| ⚡ **Auto-Fix Engine** | Automatically patches fixable issues and renders corrected code |
| 📊 **Complexity Analysis** | Detects time (O(n), O(n²), O(log n)…) and space complexity |
| 🏆 **Quality Score** | 0–100 code health gauge based on detected issues |
| 🎨 **Syntax Highlighting** | Color-coded output for JavaScript, Python, Java, C++, Go |
| 📋 **One-Click Copy** | Copy fixed code to clipboard instantly |
| 🧪 **Sample Templates** | 5 built-in buggy algorithm examples to test the engine |

---

## 🛠️ Detection Rules

### 🔴 Bugs (Critical)

| Rule ID | Name | Description |
|---------|------|-------------|
| `R001` | Off-by-One in Loop Bounds | Loop runs to `arr.length` but accesses `index + 1` |
| `R002` | Inner Bubble Sort Bound | Inner loop missing `n - i - 1` optimization |
| `R003` | Binary Search Right Boundary | `right = arr.length` should be `arr.length - 1` |
| `R004` | Binary Search Infinite Loop | `left = mid` instead of `mid + 1` can loop forever |
| `R005` | Missing Negative Input Guard | No validation for negative inputs in factorial/fibonacci |
| `R006` | Null Pointer Dereference | Accessing `.val` or `.next` without a null check |
| `R007` | Infinite Loop (Counter Not Decremented) | Loop condition on `n` but `n` never changes |

### 🟡 Warnings

| Rule ID | Name | Description |
|---------|------|-------------|
| `W001` | Loose Equality `==` | Use `===` to avoid type coercion bugs |
| `W002` | Missing JSDoc | Functions lack `@param` / `@returns` annotations |
| `W003` | `var` Usage | Use `let` / `const` instead of `var` |
| `W004` | `console.log` in Production | Debug logs left in code |

### 🟢 Optimizations

| Rule ID | Name | Description |
|---------|------|-------------|
| `O001` | Missing Memoization | Recursive functions without caching have exponential complexity |
| `O002` | Early Termination Flag | Bubble Sort without `swapped` flag is always O(n²) |
| `O003` | Prefer `const` | Immutable values should use `const` |

### 🔵 Info

| Rule ID | Name | Description |
|---------|------|-------------|
| `I001` | Time Complexity | Nested loops detected → O(n²) |
| `I002` | In-Place Mutation | Array is modified in-place; document this behavior |

---

## 📁 Project Structure

```
algosense-ai/
├── algorithm-analyzer.html   # Single-file application (HTML + CSS + JS)
└── README.md                 # This file
```

---

## 🚦 Getting Started

### Option 1 — Open Directly
```bash
# Clone the repository
git clone https://github.com/your-username/algosense-ai.git

# Open in browser (no server needed)
open algorithm-analyzer.html
```

### Option 2 — Serve Locally
```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve .
```

Then navigate to `http://localhost:8080/algorithm-analyzer.html`

---

## 🧪 Sample Algorithms Included

The app ships with 5 pre-loaded buggy algorithms to demonstrate the engine:

1. **Bubble Sort** — Two nested loop bound bugs
2. **Binary Search** — Off-by-one + infinite loop risk
3. **Fibonacci** — Infinite loop (counter not decremented)
4. **Factorial** — Missing edge case for negative inputs
5. **Linked List Reversal** — Null pointer dereference

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              AlgoSense AI Engine             │
│                                             │
│  ┌──────────┐    ┌──────────┐    ┌────────┐ │
│  │  Rules   │───▶│ Detector │───▶│ Fixer  │ │
│  │  Engine  │    │ (regex + │    │ (auto- │ │
│  │  (RULES[])│    │  AST-like│    │ patch) │ │
│  └──────────┘    └──────────┘    └────────┘ │
│                        │                    │
│                  ┌─────▼──────┐             │
│                  │  Analyzer  │             │
│                  │ Complexity │             │
│                  │   Score    │             │
│                  └────────────┘             │
└─────────────────────────────────────────────┘
```

### Key Design Decisions

- **Rule-based Engine**: Each rule is a self-contained object with `detect`, `fix`, `label`, and `desc` fields — easy to extend
- **Zero Dependencies**: Pure HTML/CSS/JS — no frameworks, no build step
- **Extensible Rules**: Add new rules to the `RULES` array without touching UI logic
- **Pattern Matching**: Uses RegEx-based detection for portability across browsers

---

## ➕ Adding New Rules

To add a custom bug detection rule, append an object to the `RULES` array in the `<script>` section:

```javascript
{
  type: 'bug',          // 'bug' | 'warn' | 'opt' | 'info'
  id: 'R008',           // Unique rule identifier
  label: 'My Rule',     // Short display name
  detect: (code) => /yourRegex/.test(code),   // Returns true if bug found
  desc: 'Explanation of what this bug causes and why it matters.',
  fix: (code) => code.replace(/bad pattern/, 'fixed pattern'), // null if no auto-fix
  line: (code) => findLine(code, /yourRegex/) // Returns line number or null
}
```

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--accent-cyan` | `#00e5ff` | Primary accent, borders, active states |
| `--accent-green` | `#00ff87` | Success, fixes, optimizations |
| `--accent-amber` | `#ffb300` | Warnings, complexity indicators |
| `--accent-red` | `#ff4560` | Bugs, critical errors |
| `--accent-purple` | `#c77dff` | Secondary accent, gradient ends |
| `--bg-primary` | `#090c14` | Page background |
| `--font-mono` | `JetBrains Mono` | Code and UI text |
| `--font-display` | `Syne` | Headings and scores |

---

## 📈 Scoring System

The quality score starts at **100** and deducts points per issue:

| Issue Type | Deduction |
|-----------|-----------|
| Bug (critical) | −18 points |
| Warning | −7 points |
| Optimization | −4 points |
| Info | 0 points |

Minimum score is **0**. A clean algorithm scores **100**.

---

## 🔮 Roadmap

- [ ] Real AST parsing (Acorn / Babel) for deeper analysis
- [ ] Support for Python syntax analysis
- [ ] AI-powered fix suggestions via LLM API
- [ ] Export report as PDF or JSON
- [ ] VS Code extension integration
- [ ] Dark/light theme toggle

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-rule`
3. Add your rule to the `RULES` array with full documentation
4. Open a Pull Request with a description of what your rule detects

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- Fonts: [JetBrains Mono](https://www.jetbrains.com/lp/mono/) + [Syne](https://fonts.google.com/specimen/Syne) via Google Fonts
- Design inspired by modern developer tooling (VS Code, Vercel, Linear)
- Built as a demonstration of client-side AI pattern recognition

---

<p align="center">
  Made with ⚡ by <strong>AlgoSense</strong>
</p>
