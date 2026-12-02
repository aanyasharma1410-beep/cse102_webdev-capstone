# Foodie — Food Delivery App UI (Lab Assignment 5 Capstone)

## Project Title & Theme
**Foodie** — A responsive **Food Delivery App** landing page built strictly with HTML5 and CSS3 (no JavaScript frameworks).

## Sections Implemented
- **Header & Navigation:** Brand logo, internal anchor links, login/sign-up CTAs, and an accessible "Skip to main content" link.
- **Hero Banner & Search Bar:** Animated headline, tagline, featured food imagery, and a location/category search filter form.
- **Browse by Category:** 6 food categories displayed in a responsive CSS Grid.
- **Featured Restaurants:** 4 restaurant cards with imagery, cuisine labels, ratings, and hover zoom transitions.
- **Promo Offers (`<aside>`):** 3 promotional offer highlights in a subtle tinted banner.
- **Customer Testimonials:** 3 customer review cards with star ratings and initials avatars.
- **Contact / Inquiry Form:** Fully labeled HTML5 form with `required` validation and placeholders.
- **Footer:** Quick links, contact details, inline SVG social media icons, and copyright notice.

## Layout Techniques & Breakpoints
- **Layout:** Flexbox for header, hero alignment, search bar, and footer; CSS Grid for category, restaurant, offer, and testimonial cards; CSS custom properties (`:root`) and relative `rem`/`%` units.
- **Visual Polish:** Google Fonts (`Poppins`), `0.25s ease` hover transitions, and a `fadeSlideUp` `@keyframes` animation.
- **Breakpoints:**
  - **Desktop (`> 1024px`):** Multi-column grids (6-col categories, 4-col restaurants, 3-col promos & reviews).
  - **Small Desktop / Tablet (`<= 1024px`):** 3-column categories, 2-column restaurants.
  - **Tablet (`<= 768px`):** Stacked header and single-column (`1fr`) grids across all sections.
  - **Mobile (`<= 480px`):** Compact typography, adjusted hero image height, and mobile-friendly form spacing.

## How to Run Locally
1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Open `index.html` directly in any web browser, or right-click `index.html` and select **Open with Live Server**.
