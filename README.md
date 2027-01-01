# Delice Bakery

Static site and menu files for [Delice Bakery](https://delicebakery.in). GitHub Pages publishes this repository at the custom domain `delicebakery.in`. On-site QR codes and the homepage open a short HTML page, wait 1.5 seconds, then load the matching PDF in the same tab.

## Live site

| URL | What it does |
| --- | --- |
| [https://delicebakery.in](https://delicebakery.in) | Homepage. Redirects to the cake menu PDF. |
| [https://delicebakery.in/cakes.html](https://delicebakery.in/cakes.html) | Cake QR page. Redirects to the cake menu PDF. Kept for existing printed QR codes. |
| [https://delicebakery.in/coffee.html](https://delicebakery.in/coffee.html) | Food and coffee QR page. Redirects to the food menu PDF. |
| [https://delicebakery.in/menu.pdf](https://delicebakery.in/menu.pdf) | Cake, pastry, and dessert menu. |
| [https://delicebakery.in/foodmenu.pdf](https://delicebakery.in/foodmenu.pdf) | Food, coffee, and drinks menu. |
| [https://delicebakery.in/instructions.pdf](https://delicebakery.in/instructions.pdf) | Care and serving instructions for bakery products. |

`https://www.delicebakery.in` redirects to `https://delicebakery.in`.

## How a visit works

1. A guest opens the homepage or scans a QR code that points at `cakes.html` or `coffee.html`.
2. The HTML page loads with the title **Delice Bakery**.
3. After 1500 ms, the page opens the target PDF in the same tab with `window.open(..., "_self")`.

| Page | Opens |
| --- | --- |
| `index.html` | `menu.pdf` |
| `cakes.html` | `menu.pdf` |
| `coffee.html` | `foodmenu.pdf` |

`instructions.pdf` is published on the site and is not linked from those redirect pages.

## Repository contents

```
.
├── CNAME              # Custom domain for GitHub Pages: delicebakery.in
├── README.md
├── index.html         # Homepage redirect to menu.pdf
├── cakes.html         # Cake QR redirect to menu.pdf
├── coffee.html        # Food and coffee QR redirect to foodmenu.pdf
├── menu.pdf           # Cake menu
├── foodmenu.pdf       # Food, coffee, and drinks menu
├── instructions.pdf   # Product care instructions
└── .gitignore         # Ignores .DS_Store
```

There is no build step, package manager, or application server. The files in this repository are the site.

## Menus

### `menu.pdf` — cake menu

Current file: Cake Menu 2027, 30 pages. It covers:

- Premium cakes
- Exotic cakes and exotic signature cakes
- Exotic cheesecakes and signature cheesecakes
- Signature mousse cakes
- Exotic tarts, jars, brownies, and blondies
- Premium and exotic tea cakes
- Cookies
- Chocolates, truffles, macarons, and chocolate bars
- Date and chocolate bite collections

The last page lists bakery contact details.

### `foodmenu.pdf` — food and drinks menu

Current file: 7 pages. It covers:

- Italian pizzas
- Salads and wraps
- Italian pasta and submarine sandwiches
- Waffles, pancakes, gelatos, pastries, jars, brownies, and tarts
- Coffee
- Shakes, iced teas, and mojitos

### `instructions.pdf` — product care

Current file: 2 pages. It gives microwave and storage guidance for jars, pastries, brownies, tarts, tea cakes, and cakes, plus the bakery phone number and website.

## Update a menu

Keep the published filenames the same so existing QR codes and redirects keep working.

1. Replace the PDF in the repository root:
   - Cake menu: `menu.pdf`
   - Food and drinks menu: `foodmenu.pdf`
   - Care instructions: `instructions.pdf`
2. Commit the change to `main`, or open a pull request and merge it.
3. Wait for the GitHub Pages deploy. Pages rebuilds automatically after a push to `main`.
4. Open the live PDF URL and confirm the new file loaded. GitHub Pages caches responses for about 10 minutes, so a hard refresh may be needed.

Do not rename `menu.pdf`, `foodmenu.pdf`, `index.html`, `cakes.html`, or `coffee.html` unless the HTML redirects and printed QR codes are updated at the same time.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open:

- [http://localhost:8000](http://localhost:8000) for the cake-menu redirect
- [http://localhost:8000/coffee.html](http://localhost:8000/coffee.html) for the food-menu redirect
- [http://localhost:8000/menu.pdf](http://localhost:8000/menu.pdf) to open the cake PDF directly

## Deploy

The site is hosted with GitHub Pages from this repository.

- Source branch: `main`
- Custom domain: `delicebakery.in`, set by the `CNAME` file
- Deploy trigger: a successful push or merge to `main`
- Deploy workflow: GitHub Pages build and deployment

After a deploy, check [https://delicebakery.in](https://delicebakery.in) and the PDF that changed.

## Contact

These details are printed on the bakery PDFs:

- Phone: 8899660055
- Website: [https://delicebakery.in](https://delicebakery.in)
- Email: delicebakery.in@gmail.com
