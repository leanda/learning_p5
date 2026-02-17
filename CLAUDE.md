# CLAUDE.md

## Project Overview

This is a **p5.js learning repository** containing standalone sketches created while following [The Coding Train](https://www.youtube.com/user/shiffman) tutorials by Daniel Shiffman. Each directory represents a single tutorial/concept with a working browser-based example.

## Repository Structure

```
learning_p5/
├── README.md
├── CLAUDE.md
├── bouncing_ball_p5/        # Animation with position and velocity
├── conditional_statements_p5/ # If statements with mouse input
├── else_if_and_or_p5/       # Logical operators (&&, ||) with conditionals
├── empty_starter_p5/        # Blank template for new sketches
├── JS_objects_p5/           # JavaScript object literals with p5.js
├── map_functions_p5/        # p5.js map() for value remapping
├── random_functions_p5/     # p5.js random() function usage
└── learning_p5/             # Nested folder with additional sketches
    ├── empty_starter_p5/
    └── variables_in_p5/
```

### Sketch Directory Convention

Every sketch directory contains exactly two files:

- `index.html` — HTML boilerplate that loads p5.js from CDN and includes `sketch.js`
- `sketch.js` — The p5.js sketch code

## Technology Stack

- **Language:** JavaScript (ES5)
- **Framework:** [p5.js](https://p5js.org/) v0.5.10 (loaded via CDN)
- **Addons:** p5.dom, p5.sound (loaded via CDN)
- **Build tools:** None — sketches run directly in a browser by opening `index.html`
- **Package manager:** None — no `package.json` or npm dependencies
- **Testing:** None — educational project with no automated tests
- **Linting/Formatting:** None configured

## How to Run

Open any sketch's `index.html` file directly in a web browser. No build step or server is required.

## Code Conventions

- **ES5 syntax** throughout: `var` declarations, `function` keyword (no arrow functions, `let`, or `const`)
- **4-space indentation**
- **camelCase** for variable and function names
- **p5.js global mode**: sketches use top-level `setup()` and `draw()` functions
- **Canvas size:** Typically `createCanvas(600, 400)`
- **Inline comments** for explanations (`//javascript object`, `//background`, etc.)
- Semicolons are used inconsistently (some lines omit them)

## HTML Template

All `index.html` files share this structure:

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.5.10/p5.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.5.10/addons/p5.dom.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.5.10/addons/p5.sound.min.js"></script>
    <script src="sketch.js"></script>
    <style> body {padding: 0; margin: 0;} </style>
  </head>
  <body>
  </body>
</html>
```

## Guidelines for AI Assistants

- **Match existing style:** Use ES5 syntax (`var`, `function`) to stay consistent with the rest of the codebase.
- **Follow the directory pattern:** New sketches should be a new directory at the repository root containing `index.html` (copied from the template above) and `sketch.js`.
- **Keep sketches self-contained:** Each sketch should work independently with no shared dependencies between directories.
- **Use p5.js global mode:** Define `setup()` and `draw()` as top-level functions; do not use instance mode.
- **No build tooling:** Do not introduce npm, webpack, or other build systems unless explicitly requested.
- **Preserve the educational nature:** Code should be simple and readable, prioritizing clarity over optimization.
