# FAQ

### `npm run build` fails with a browser launch error.

The build ends with `node scripts/prerender.mjs`, which uses `playwright-core` and launches the installed Google Chrome (`channel: "chrome"`). Install Chrome or set `CHROME_PATH`. `npm start` does not need a browser.

### The build fails with "has 0 h1 elements".

Every route listed in `src/routes-meta.json` must render exactly one `<h1>`, or the prerender step exits with an error.

### I added a page or blog post. What else do I need to change?

Add the route in `src/App.js` and add its path, title and description to `src/routes-meta.json`. Without the JSON entry the page gets the "Page Not Found" title and is not prerendered or listed in the sitemap.

### I added a product and the cart shows NaN.

The cart object is created for ids 1 to N the first time and then read back from `localStorage`. A cart saved before you added a product has no entry for the new id, so adding it gives `undefined + 1`. Clear the `cart` key in `localStorage`, or change `addToCart` to default missing ids to 0.

### Do the forms or checkout send anything?

No. The contact form resets and shows a message for two seconds, and "Checkout" opens an "Order Confirmed!" modal. There is no backend.

### Why are react-scrollama and react-input-mask in `package.json`?

They are left over from earlier versions. Those packages (`react-scrollama`, `react-input-mask`, `react-router-scroll-position`, `react-router-scroll-to-top`, and also `react-modal`, `react-spring`, `react-scroll-up`) are listed in `package.json`, but no file in `src/` imports them.

### `npm run optimize:images` skipped my image.

The script only looks at files directly in `src/assets` (not subfolders), only converts `.jpg`, `.jpeg` and `.png`, and skips any file that already has a `.webp` next to it.

### Which Node version should I use?

There is no `engines` pin. The workflow uses Node 20; the README says 18 or newer.
