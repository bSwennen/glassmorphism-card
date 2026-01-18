# Glassmorphism Credit Card

A visually stunning, glass-effect credit card UI built with pure CSS. Showcasing modern design principles with backdrop filters, gradients, and sophisticated styling techniques.

![Glass Credit Card](https://img.shields.io/badge/CSS3-Glassmorphism-blue?style=for-the-badge&logo=css3)
![HTML5](https://img.shields.io/badge/HTML5-vanilla-orange?style=for-the-badge&logo=html5)

## ✨ Features

- **Pure CSS Glassmorphism** - Realistic glass effect using `backdrop-filter`
- **Responsive Design** - Clean, centered layout on any screen
- **Custom Typography** - OCR-style font for credit card numbers
- **High-Quality Assets** - Optimized PNG images for chip, NFC, and Visa logo
- **Zero Dependencies** - No build tools, frameworks, or JavaScript required
- **Instant Preview** - Open `index.html` directly in any modern browser

## 🎨 Design Details

This project demonstrates advanced CSS techniques:

- `backdrop-filter: blur(5px)` for realistic glass distortion
- `radial-gradient()` for natural light reflection
- `clip-path: circle()` for organic background shapes
- Layered transparency with `border` highlights
- Precise positioning with absolute layout
- TrueType font integration for authentic card typography

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/bSwennen/glass-credit-card.git

# Navigate to the project
cd glass-credit-card

# Open index.html in your browser
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## 📁 Project Structure

```
glass-credit-card/
├── index.html          # Main HTML structure
├── styles.css          # All CSS styling and effects
├── AGENTS.md           # Agent guidelines for contributors
├── .gitignore          # Git ignore rules
├── images/             # Card assets (chip, NFC, Visa)
└── fonts/              # Custom OCR font
```

## 🌐 Browser Support

Works in all modern browsers that support:
- CSS `backdrop-filter` property
- CSS gradients and `clip-path`
- TrueType fonts (.ttf)

Tested on Chrome, Firefox, Safari, and Edge.

## 💡 Implementation Notes

- Card dimensions: 506px × 319px (standard credit card ratio)
- Font: OCR A Extended for authentic card number styling
- All assets are optimized for performance
- No JavaScript needed - pure CSS magic

## 📝 License

Feel free to use this project for learning or inspiration.

## 👨‍💻 About

Built to showcase modern CSS capabilities and design aesthetics. Perfect for portfolio projects or learning glassmorphism techniques.
