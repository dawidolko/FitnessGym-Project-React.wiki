# Architecture

## Folder structure

```text
FitnessGym-Project-React/
├── public/               # index.html, CNAME, manifest, sw.js, pwa.js, fonts, a11y/, support/
├── scripts/
│   ├── routes.mjs        # builds the prerender route list from src/routes-meta.json
│   ├── prerender.mjs     # renders each route in headless Chrome and writes static HTML
│   └── optimize-images.js
└── src/
    ├── index.js          # BrowserRouter around App
    ├── App.js            # routes, skip link, document titles, ShopContext provider
    ├── routes-meta.json  # path, title and description for every route
    ├── global.scss  index.css
    ├── assets/           # images (JPG, PNG and WebP)
    ├── pages/            # Home, About, Shop, Cart, Blog, Faq, Contact
    └── components/       # Hero, Pricing, Team, Testimonials, Counter, Accordion, Map,
                          # ShopContent, CartContent, BlogContent, ContactContent, Modal,
                          # ShopContext, AnimatedPage, Navbar, Footer, NotFound, ...
```

Source on GitHub: [src/](https://github.com/dawidolko/FitnessGym-Project-React/tree/main/src), [scripts/](https://github.com/dawidolko/FitnessGym-Project-React/tree/main/scripts).

## Main modules

- **App.js** declares the routes and sets `document.title` from `routes-meta.json` on every navigation.
- **ShopContext** keeps the cart as an object of product id to quantity, initialised for ids 1 to N from `ShopData.js`, and writes it to `localStorage` (`cart`) on every change. It provides `addToCart`, `removeFromCart` and `totalAmount`.
- **ShopContent** renders the product grid with category filters; **CartContent** renders the cart, total and checkout modal.
- **BlogContent** lists the six articles from `BlogData.js`; `/blog/:id` renders one article.
- **AnimatedPage** wraps the Home, About, Blog, FAQ and Contact pages in a Framer Motion transition.

## Build and prerender

```mermaid
flowchart LR
  M[src/routes-meta.json] --> A[App.js<br/>document titles]
  M --> R[scripts/routes.mjs<br/>routes + JSON-LD]
  B[react-scripts build] --> P[prerender.mjs<br/>headless Chrome]
  R --> P
  P --> H[build/ROUTE/index.html<br/>for 13 paths]
  P --> N[build/404.html]
  P --> S[build/sitemap.xml]
```

`routes-meta.json` lists 13 paths: the seven pages (including `/blog/`) and `/blog/1/` to `/blog/6/`. The prerender step fails the build if any route does not render exactly one `<h1>`.
