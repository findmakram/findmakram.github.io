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
