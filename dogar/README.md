# Dogar Shireen Farosh | ڈوگر شیریں فروش

> Website and digital menu for **Dogar Shireen Farosh**, a sweets and kulfi (قلفی) shop run by Danish Dogar.

[![CI](https://github.com/YOUR_GITHUB_USERNAME/dogar-shireen-farosh/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_GITHUB_USERNAME/dogar-shireen-farosh/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Shop Details
- **Name:** Dogar Shireen Farosh (ڈوگر شیریں فروش)
- **Owner:** Danish Dogar (دانش ڈوگر)
- **Phone (UAN):** 0321-9015495
- **Speciality:** Kulfi, sweets and shireen items

## Features
- Single-page shop website with an Urdu and English header
- Menu loaded from one easy-to-edit file: `src/menu.json`
- Tap-to-call and WhatsApp order buttons
- Works on phones, free hosting with GitHub Pages
- Ready-made issue and pull request templates

## Getting Started
```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/dogar-shireen-farosh.git
cd dogar-shireen-farosh
python3 -m http.server 8000 --directory src
# open http://localhost:8000
```

## Updating the Menu
Edit `src/menu.json`. Each item has a name (English and Urdu), a category, a price and whether it is available:
```json
{ "name": "Kulfi", "urdu": "قلفی", "category": "Kulfi", "price": 0, "available": true }
```
Set the real prices, then commit. Items with `"available": false` are hidden.

## Publishing for Free (GitHub Pages)
1. Push the repository to GitHub.
2. Go to **Settings > Pages** and set the source to the `main` branch.
3. Use the `/src` folder if offered, or move `src/` contents to the repository root.

## Project Structure
```
.
├── .github/          # Issue/PR templates and CI
├── docs/             # Notes (branding, ideas)
├── src/
│   ├── index.html    # Shop website
│   ├── menu.json     # Menu items and prices
│   └── assets/       # Logo and photos
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).

## License
MIT License. See [LICENSE](LICENSE). The shop name, logo and photos remain the property of Dogar Shireen Farosh.
