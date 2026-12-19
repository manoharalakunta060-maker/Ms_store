# ms_store

A responsive e-commerce front end built with plain HTML, CSS and JavaScript (no build step).

## Features
- Product grid with category filters, live search and sorting
- Quick-view product popup
- Slide-out cart with quantity controls, free-shipping progress, tax and totals
- Cart saved in localStorage
- Mobile-first layout and automatic dark mode

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Project structure
```
index.html   page markup
style.css    styles and theme variables
app.js       products data, filters, cart logic
```

## Customize
- Edit the `P` array at the top of `app.js` to change products
- Edit the CSS variables at the top of `style.css` to change colors

## Deploy on GitHub Pages
Repo Settings → Pages → Deploy from branch → `main` / root.

## License
MIT
