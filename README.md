# Intro Section with Dropdown Navigation

[![Live site](https://img.shields.io/badge/Live%20site-2ea44f?style=for-the-badge&logo=vercel&logoColor=white)](https://intro-deploy-ten.vercel.app)
[![Code](https://img.shields.io/badge/Code-github-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dimetuuna/intro-section-dropdown-navigation)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

An intro section with a dropdown navigation that collapses into a mobile menu, built for the [Intro section with dropdown navigation challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/intro-section-with-dropdown-navigation-ryaPetHE5).

![Screenshot of the intro section on desktop](screenshots/intro.webp)

## What it does

- Two dropdown menus in the desktop navigation, each opening with its own chevron animation.
- A mobile menu that slides in over a dimmed backdrop and locks the page scroll while it is open.
- A hero with a responsive image, a call to action and a row of client logos.

## Details

- **Accessible disclosure pattern** — each dropdown is a `<button>` with `aria-expanded` and `aria-controls`, and the menu itself is hidden with the `hidden` attribute, so it stays out of the accessibility tree while closed.
- **One dropdown at a time** — opening a menu closes the other one and resets its chevron.
- **Escape and outside clicks** — both close the open dropdowns, and Escape also closes the mobile menu.
- **Mobile menu** — the toggle flips `aria-expanded` and its label between "Open menu" and "Close menu", the backdrop closes the menu, and selecting a link closes it too.
- **Visible focus** — a `:focus-visible` ring on every interactive element.
- **Responsive** — one layout below 900px and another above it, with a `<picture>` element swapping the hero artwork.

## Run it locally

There is no build step. Open the file in your browser:

```bash
git clone https://github.com/dimetuuna/intro-section-dropdown-navigation.git
cd intro-section-dropdown-navigation
```

Then open `index.html`.

## Project structure

```
index.html       header, navigation and hero markup
style.css        layout, responsive breakpoints, hover and focus states
script.js        dropdown and mobile menu behaviour
images/          logo, icons, client logos and hero artwork
design/          the original challenge design files
style-guide.md   the challenge style guide
```

## Links

- Live site — https://intro-deploy-ten.vercel.app
- Challenge — https://www.frontendmentor.io/challenges/intro-section-with-dropdown-navigation-ryaPetHE5
- Portfolio — https://dimetuuna.github.io/portfolio


## Related projects

More front-end work by [Pablo Bermejo](https://github.com/dimetuuna):

- [Portfolio](https://github.com/dimetuuna/portfolio) — the bilingual Next.js site that presents this and every other project.
- [Blog Preview Card](https://github.com/dimetuuna/blog-preview-card) — a blog card with hover and focus states in plain HTML and CSS.
- [Weather App](https://github.com/dimetuuna/weather-app) — live forecasts with unit switching and geolocation.


## Author

Built by [Pablo Bermejo](https://github.com/dimetuuna).
