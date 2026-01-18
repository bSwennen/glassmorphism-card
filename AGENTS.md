# AGENTS.md - Glass Credit Card Project

## Project Overview
This is a static HTML/CSS project demonstrating a glassmorphism credit card UI design. No build system, package manager, or test framework is configured.

## Commands

### Running the Project
```bash
# Open index.html directly in browser
open index.html

# Or use a local server (optional)
python3 -m http.server 8000
```

### Linting/Testing
No linting or testing is currently configured for this project.

## Code Style Guidelines

### HTML
- Use lowercase tag names (`<div>`, `<h3>`, not `<DIV>`, `<H3>`)
- Use double quotes for attribute values
- Use semantic HTML tags where appropriate
- Maintain proper nesting and indentation (tabs)
- Include `alt` attributes on images for accessibility

### CSS
- Use lowercase selectors and property names
- Use tabs for indentation
- Use double quotes for `url()` paths and `@font-face` font paths
- Use shorthand properties where possible (e.g., `margin`, `padding`)
- Use spaces after colons in property declarations
- Include trailing semicolons for consistency

### Naming Conventions
- **Classes**: Use lowercase with hyphens for multi-word names (e.g., `.card-holder`, `.valid-thru`)
- **Files**: Use lowercase with hyphens for new files
- **Images**: Use lowercase with hyphens (e.g., `chip.png`, `contactless.png`)

### File Structure
```
/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── images/             # Static image assets
│   ├── chip.png
│   ├── contactless.png
│   └── visa.png
├── fonts/              # Custom fonts
│   └── OCR_A_Extended_Regular.ttf
└── logs/               # Runtime logs (generated)
```

## Adding JavaScript
If adding JavaScript functionality:
- Place scripts in a `script.js` file
- Link it at the end of `<body>` in `index.html`
- Use `const` and `let` instead of `var`
- Use template literals for string interpolation
- Use arrow functions for callbacks
- Add proper error handling with try/catch blocks

## Glassmorphism Design Pattern
The card uses these key CSS properties:
- `backdrop-filter: blur(5px)` for glass effect
- `background: radial-gradient()` for gradient overlay
- `border-top/left` with transparent colors for edge highlights
- `box-shadow` for depth
- Maintain the fixed card dimensions: `506px` width × `319px` height

## Browser Compatibility
Target modern browsers supporting:
- `backdrop-filter` CSS property
- CSS gradients
- TrueType fonts (.ttf)
