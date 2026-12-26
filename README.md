# findmakram.github.io

Source for my personal portfolio site, served by GitHub Pages.

**Live site:** https://findmakram.github.io/

![Screenshot of the portfolio home page](./screenshot.png)

## Features

- Hero, about, portfolio and contact sections on a single page
- Portfolio cards and skills rendered from data files (`assets/js/data/portfolio.js`, `assets/js/data/skills.js`)
- Project detail page (`portfolio-details.html`)
- Contact form sent through [EmailJS](https://www.emailjs.com/) (`forms/contact.js`)
- Résumé and certificates in `assets/certifications/`

## Tech stack

HTML, CSS, vanilla JavaScript, Bootstrap 5 and Bootstrap Icons (vendored in `assets/vendor/`), EmailJS.

## Running locally

```bash
git clone https://github.com/findmakram/findmakram.github.io.git
cd findmakram.github.io
open index.html   # or: python3 -m http.server 8000
```

## Updating content

- Add or edit projects in `assets/js/data/portfolio.js`.
- Add or edit skills in `assets/js/data/skills.js`.
- The EmailJS public key in `forms/contact.js` is public by design. Restrict it to this site's domain in the EmailJS dashboard.

## Deployment

Pushing to `main` publishes the site through GitHub Pages.

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
Personal site for Makram Ibrahim, a software engineer in Salt Lake City. Live at
[findmakram.github.io](https://findmakram.github.io/).

The site is plain HTML, CSS, and JavaScript with no build step or dependencies, so it
publishes straight from the `main` branch through GitHub Pages. It shares the visual
language of [Findmak](https://www.findmak.com), the studio where I do client work.

## Structure

```
index.html                 all page content
assets/css/site.css        styles
assets/js/site.js          mobile nav, sticky header, scroll reveal
assets/img/                portrait and favicon
assets/certifications/     résumé PDF and certificates
```

## Local preview

```
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Featured work

Every project listed on the site links to a real repository of mine, and every stack
listed was checked against that project's `package.json`:

- Skinstric AI — Next.js, TypeScript, Tailwind, GSAP
- Summarist — Next.js, Redux Toolkit, Stripe, Firebase
- Patient Pass — React, React Router, EmailJS
- Ship Handling Calculator — React Native, Expo, offline-first
- My Library — React, React Router
- Ticket Finder — React, React Router
- Real-Time Emotion Recognition Engine — JavaScript, face-api.js
- JavaScript Tetris Game — JavaScript, Canvas

## Contact

me@findmak.com · [LinkedIn](https://linkedin.com/in/mak-ibrahim) · [GitHub](https://github.com/findmakram)
