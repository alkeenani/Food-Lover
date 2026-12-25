# Food Lover

A responsive restaurant landing page — hero, about, special offers, a priced menu, working hours, food gallery, and contact — built with HTML, CSS, and a small scroll-to-top script.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Live demo:** https://foodlover-website.netlify.app/

![Food Lover hero](docs/screenshot.svg)

## Sections

- **Header** — logo and navigation
- **Home** — full-screen hero with headline and call to action
- **About** — restaurant story with image
- **Special Offers** — offer cards with prices
- **Special Menu** — menu items grouped with prices
- **Working Hours** — opening times over a background image (breakfast / lunch / dinner / dessert icons)
- **Food Gallery** — photo gallery grid
- **Contact** — contact information and form area
- **Footer** — links and copyright

## Features

- Fully responsive design (mobile / tablet / desktop)
- Flexbox and CSS Grid layouts with CSS variables for colors and spacing
- Hover effects and transitions on cards, buttons, and gallery images (scale/rotation)
- Scroll-to-top button that appears after scrolling (`js/main.js`)
- Reusable components: containers, global headings, buttons, cards
- Font Awesome icons and the Quicksand typeface

## Tech stack

- **HTML5** — single-page semantic structure (`index.html`)
- **CSS3** — custom stylesheet (`Css/Style.css`) with variables, Flexbox/Grid, and media queries; `normalize.css` reset
- **Vanilla JavaScript** — scroll-to-top button (`js/main.js`)
- **Font Awesome** and **Google Fonts (Quicksand)**

## Getting started

No build step or dependencies:

```bash
git clone https://github.com/alkeenani/Food-Lover.git
cd Food-Lover
```

Open `index.html` in your browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Project structure

```text
Food-Lover/
├── index.html          # All page sections
├── Css/
│   ├── Style.css       # Main styles
│   └── normalize.css   # CSS reset
├── js/
│   └── main.js         # Scroll-to-top button
└── img/                # Food, offer, gallery and background images (WebP)
```

## What I learned

- Designing a warm, image-led restaurant page with consistent spacing and typography
- Building menu/offer card layouts that stay aligned across screen sizes with Grid
- Small CSS interaction details — image zoom, card lift, smooth transitions — that make a static page feel alive

## Author

**Mohamed Ebrahim** — MERN Stack / Front-End Developer

- Portfolio: https://my-portfolio-alkenani.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mohamed-alkenani/
- GitHub: [@alkeenani](https://github.com/alkeenani)
