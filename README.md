# Premium Advanced Calculator

A sleek, modern, single-file calculator built with pure HTML, CSS, and JavaScript. Features a premium glassmorphism design, safe expression evaluation, and full keyboard support.

---

## ✨ Features

- **Premium UI** – Dark glassmorphism design with soft glows, rounded buttons, and smooth press animations.
- **Safe Evaluation** – Uses `Function()` instead of `eval()` with strict input sanitization for security.
- **Smart Input Handling**
  - Prevents consecutive operators (auto-replaces them)
  - Blocks multiple decimal points in a single number
  - Handles leading zeros correctly (`00` → `0`)
  - Supports negative numbers
  - Graceful error handling (division by zero, invalid expressions)
- **Percentage Support** – `%` is treated as `/100` (e.g., `200+10%` → `200.1`)
- **Keyboard Support** – Type numbers, operators, `Enter` (equals), `Backspace` (delete), `Escape` (clear).
- **Fully Responsive** – Adapts beautifully to mobile, tablet, and desktop screens.
- **Single File** – Everything (HTML + CSS + JS) lives in one `index.html` — no build step, no dependencies.

---

## 📁 Project Structure

```
📦 premium-calculator
 └── index.html    (complete app — HTML, CSS, JS in one file)
 └── README.md     (this file)
```

---

## 🚀 Getting Started

1. **Clone or download** this project.
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari).
3. That's it — no server, no installation, no dependencies needed.

Or simply copy the code from `index.html` into a file and run it locally.

---

## ⌨️ Keyboard Shortcuts

| Key              | Action               |
| ---------------- | -------------------- |
| `0` – `9`        | Enter digits         |
| `+ - * /`        | Arithmetic operators |
| `%`              | Percentage           |
| `.`              | Decimal point        |
| `Enter` / `=`    | Calculate result     |
| `Backspace`      | Delete last character|
| `Escape`         | Clear all (AC)       |

---

## 🧠 How It Works

### Expression Handling
- The calculator maintains two strings: `currentInput` (for display) and `rawExpression` (for evaluation).
- Operators are replaced when pressed consecutively (e.g., `5++` → `5+`).
- Trailing operators are trimmed before evaluation.
- On `=`, the expression is sanitized and evaluated, and the result becomes the new starting value.

### Safe Evaluation
```js
const result = Function('"use strict"; return (' + processed + ')')();
```
- Only digits, decimal points, `+ - * / %`, parentheses, and spaces are allowed.
- `%` is converted to `/100` before evaluation.
- `Infinity` and `NaN` results are caught and shown as `Error`.
- Results are rounded to 10 decimal places to avoid floating-point noise (e.g., `0.1 + 0.2` → `0.3`).

### Error Handling
- Invalid expressions display `Error`.
- Division by zero is caught and displayed as `Error`.
- Pressing `AC` or `DEL` after an error resets the calculator.

---

## 🎨 Design Highlights

- **Glassmorphism panel** with `backdrop-filter: blur(12px)`
- **Radial gradient background** for depth
- **Neon accent colors** — green operators (`#6dee0a`) and orange equals (`#fb7c14`)
- **Inset + drop shadows** on buttons for a tactile, pressable feel
- **Fluid typography** and rounded corners throughout

---

## 📱 Responsive Breakpoints

| Width         | Adjustments                          |
| ------------- | ------------------------------------ |
| `> 420px`     | Full-size layout                     |
| `≤ 420px`     | Smaller padding, fonts, button sizes |
| `≤ 340px`     | Compact mode for very small screens  |

---

## 🛠 Customization Tips

- **Change accent colors** – Look for `#6dee0a` (operators) and `#fb7c14` (equals button).
- **Adjust button size** – Modify the `height` and `border-radius` of the `button` selector.
- **Add more operations** – Extend the `safeEvaluate` function and add new buttons with `data-action` attributes.
- **Theme switch** – Tweak the `body` background gradient and `.calculator` background for a light theme.

---

## ⚠️ Known Limitations

- `%` behaves as "divide by 100" rather than modulo — this is intentional for a standard calculator feel.
- No memory functions (`M+`, `M-`, `MR`, `MC`).
- No scientific functions (sin, cos, log, etc.) — this is a basic four-function calculator.
- No parenthesis input (though the evaluation engine can handle them if added).

---

## 📄 License

This project is free to use, modify, and distribute for personal or commercial use. No attribution required, but appreciated.

---

## 🙌 Credits

Built as a single-file upgrade of a classic beginner calculator project — reimagined with a premium UI, safer math engine, and thoughtful UX details.

Enjoy calculating in style! 🧮✨