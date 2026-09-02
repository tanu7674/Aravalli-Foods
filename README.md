# Roots Natural Food — Website Concept ("Kitchen Table")

A single-file, static HTML design concept for Roots Natural Food (rootsnaturalfood.com), built as a warm, GI-tag-forward brand site inspired by the live Shopify store's content and structure.

## What's in here

- `index.html` — the entire site (HTML, CSS, and JS in one file, no build step required)

## Running it locally

No install needed. Just open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose the `main` branch and `/ (root)` folder, then **Save**.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Known gaps before this can replace the live store

- No real e-commerce (cart, checkout, accounts) — it's a design concept, not a functioning storefront
- Several product images are free-license stock photos standing in for real product photography — swap these out first
- Some "Popular Products" cards use placeholder icons where no accurately-matching stock photo was available
- The "Partners" section uses generic placeholder categories, not real partner names/logos

## Color reference

| Token | Hex |
|---|---|
| Primary green | `#009B77` |
| Background | `#FFFFFF` |
| Light green tint | `#E6F5F0` |
| Clay rose (accent) | `#C97B5D` |
| Turmeric (accent) | `#D6A339` |
| Text | `#1F2E29` |

Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) (headings) + [Karla](https://fonts.google.com/specimen/Karla) (body), both loaded from Google Fonts.
