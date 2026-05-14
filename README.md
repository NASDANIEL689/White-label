# White Label Fragrances - University Web & Multimedia Development Project

A modern, elegant, responsive e-commerce website prototype for a luxury fragrance and skincare brand.

## Project Goals

- Build a stylish, premium brand presence for White Label Fragrances.
- Provide a clean user experience for browsing and shopping products.
- Demonstrate academic competencies in planning, design, development, testing, and publishing.

## Technologies Used

- HTML5 (semantic page structure)
- CSS3 (custom luxury theme)
- Bootstrap 5 (responsive layout and components)
- JavaScript (interactivity, cart/wishlist logic, validation)

## Pages Included

1. `index.html` - Home page
2. `products.html` - Product listing with category filtering and search
3. `about.html` - Company story, mission, vision, and values
4. `contact.html` - Contact/feedback form with HTML5 validation
5. `cart.html` - Shopping cart and wishlist interface
6. `faq.html` - Optional FAQ page

## Folder Structure

```text
white-label-fragrances/
│
├── index.html
├── products.html
├── about.html
├── contact.html
├── cart.html
├── faq.html
├── README.md
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── main.js
└── docs/
    ├── website-planning.md
    ├── technical-brief.md
    ├── quality-assurance-testing.md
    ├── publishing-and-promotion.md
    └── future-developments.md
```

## Features Delivered

- Luxury responsive UI (mobile-first)
- Hero section with branding and call to action
- Featured products and category sections
- Product cards with image, scent description, stock, ratings, discount, and availability
- Cart and wishlist functions using `localStorage`
- Promo code logic (`GLOW20`, `LUXE10`)
- Checkout summary concept and automated receipt simulation
- Contact form validation and newsletter subscription validation
- Testimonials, promotional banner, and social/footer sections

## Placeholder Image Suggestions

Use high-quality royalty-free sources:

- [Unsplash](https://unsplash.com)
- [Pexels](https://www.pexels.com)
- [Pixabay](https://pixabay.com)

Suggested image themes:

- Perfume bottles on soft pastel backgrounds
- Skincare cream jars and wellness products
- Essential oils and diffusers in spa settings
- Lifestyle beauty flat-lay scenes

## Testing Checklist (Quick)

- [ ] Navigation links work on all pages
- [ ] Product filter/search works on `products.html`
- [ ] Add/remove cart and wishlist interactions work
- [ ] Promo code updates totals correctly
- [ ] Contact form validates required fields
- [ ] Newsletter email validation works
- [ ] Layout renders correctly on mobile/tablet/desktop
- [ ] No broken links or missing assets

## GitHub Upload Commands

```bash
git init
git add .
git commit -m "Create White Label Fragrances responsive ecommerce project"
git branch -M main
git remote add origin https://github.com/<your-username>/white-label-fragrances.git
git push -u origin main
```

## GitHub Pages Deployment

1. Push project to GitHub repository.
2. Open repository `Settings` > `Pages`.
3. Under "Build and deployment", select:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
4. Save and wait for deployment.
5. Live URL placeholder: `https://<your-username>.github.io/white-label-fragrances/`

## Academic Submission Tip

For your final report, use the files in `/docs` to explain planning, architecture, technical choices, testing evidence, and future enhancement strategy.
