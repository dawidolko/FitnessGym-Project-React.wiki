# FitnessGym

![FitnessGym: a picture of the project above a band with its logo, its name and fitnessgym.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/FitnessGym-Project-React/images/banner.jpg)

FitnessGym is a demo gym website with a small shop, built with React 18, React Router 6 and Sass. It has seven pages, a blog with six articles, and a cart that is saved in `localStorage`. There is no backend; forms and checkout only show a confirmation.

The production build is prerendered to static HTML for every route and published to GitHub Pages.

**Live demo:** https://fitnessgym.dawidolko.pl

## Features

- Routes: `/`, `/about`, `/shop`, `/cart`, `/blog`, `/blog/:id`, `/faq`, `/contact`, plus a not-found page
- Shop with category filter buttons over 18 products from `ShopData.js`
- Cart with +/- per product, a total, and a "Checkout" button that opens an "Order Confirmed!" modal
- Cart saved in `localStorage` under `cart`, so it survives a refresh
- Contact form and a call-back modal form validated with Formik and Yup
- Animated counters that start when they scroll into view (react-countup and react-intersection-observer)
- Testimonial and logo sliders (react-slick), FAQ accordion, Google Maps embed on the contact page
- Page and section animations with Framer Motion
- Service worker and "Install app" button (`public/sw.js`, `public/pwa.js`), accessibility panel

![FitnessGym on a desktop screen](https://raw.githubusercontent.com/dawidolko/FitnessGym-Project-React/main/docs/readme/desktop.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/package.json):

- React 18, react-dom 18, react-scripts 5.0.1 (Create React App), react-router-dom 6
- Sass 1.69, Framer Motion 10, Formik 2, Yup 1, react-slick with slick-carousel, react-countup, react-intersection-observer, react-icons 4
- Dev: gh-pages 6, playwright-core (prerender step), sharp (image conversion)

Fonts: Montserrat under the SIL Open Font License, see [CREDITS.md](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/CREDITS.md). Code licence: MIT ([LICENSE](https://github.com/dawidolko/FitnessGym-Project-React/blob/main/LICENSE)).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
