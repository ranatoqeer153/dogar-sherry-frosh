# Dogar Sherry Frosh | ڈوگر شیری فروش

> Website and digital menu for **Dogar Sherry Frosh**: fresh milk, pure desi ghee, butter, yogurt and desserts.

[![Deploy website](https://github.com/dogar-sherry-frosh/dogar-sherry-frosh.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/dogar-sherry-frosh/dogar-sherry-frosh.github.io/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Shop Details
- **Name:** Dogar Sherry Frosh (ڈوگر شیری فروش)
- **Phone:** 0321-9515495
- **Products:** Milk, butter, yogurt, desi ghee, kulfi, rass malai, dood jalebi, burfi

## Features
- Single-page shop website with an Urdu and English header
- Menu loaded from one easy-to-edit file: `src/menu.json`
- Tap-to-call and WhatsApp order buttons
- Works on phones and is hosted free on GitHub Pages

## Updating the Menu
Edit `src/menu.json`. Each item has a name (English and Urdu), a category, a price and whether it is available:
```json
{ "name": "Milk", "urdu": "دودھ", "category": "Dairy", "price": 0, "available": true }
```
Set the real price (for example `"price": 250`) and commit. A price of 0 shows no price on the website. Items with `"available": false` are hidden.

## Changing Contact Details
Open `src/index.html` and edit the `SHOP` block near the bottom:
```js
phoneDisplay: "0321-9515495",
phoneIntl: "923219515495"
```

## Publishing
The website publishes automatically from the `src` folder every time you commit to the `main` branch. In **Settings > Pages**, the **Source** must be set to **GitHub Actions**.

## Project Structure
```
.
├── docs/             # Notes
├── src/
│   ├── index.html    # Shop website
│   ├── menu.json     # Menu items and prices
│   └── assets/       # Photos
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## License
MIT License. See [LICENSE](LICENSE). The shop name, logo and photos remain the property of Dogar Sherry Frosh.
