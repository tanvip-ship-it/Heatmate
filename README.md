# HEATMATE website

A responsive, static multi-page website for HEATMATE. Built with HTML, CSS and vanilla JavaScript so it can be hosted directly on GitHub Pages.

## Pages
- `index.html` — Home
- `about.html` — Our story and brand pillars
- `product.html` — Lunchbox overview
- `faq.html` — Frequently asked questions
- `contact.html` — Contact details and enquiry form

## Run locally
Open `index.html` in a browser, or run a local static server from this folder, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `heatmate-website`).
2. Upload the contents of this folder to the repository root (not the containing ZIP folder).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Before launch
- Replace the illustrative lifestyle image with approved photographs of the actual HEATMATE model when available. The current visual is not a confirmed product photograph or specification.
- Add the approved master logo file. The text/monogram in this starter site is a temporary typographic brand treatment, not a recreated master logo.
- Confirm product capacity, materials, care instructions and heat-retention claims before adding them to the site.
- The contact form opens the visitor's email application using `mailto:`. For direct website submissions, connect a form service or backend.
- The address is displayed exactly as supplied: Pune Nagar 2nd Cross. Add city, state and PIN code if you want the full postal address shown.

## Brand styling
Uses the supplied HEATMATE guideline palette: Heat Orange `#F26A21`, Tomato Red `#D94332`, Warm Cream `#FFF3E2`, Charcoal `#292522`, and Warm Gold `#F2B84B`. Typography uses Poppins for headings and Open Sans for body copy (Google Fonts; system fallbacks included).
