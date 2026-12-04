# craveit..mealit - Food Delivery Website

**Theme:** Food Delivery App
**Course:** Web Dev I - Lab Assignment 5 (Capstone: Responsive Website Project)
**Built with:** HTML5 and CSS3 only (no JavaScript, no frameworks)

## Description

craveit..mealit is a one-page, responsive food delivery website. Users can browse categories, see featured dishes, filter restaurants, view offers and reviews, and send a message through a contact form.

## Sections Implemented

| Section | What it shows |
|---------|---------------|
| Header / Nav | Logo, navigation links, Login / Sign Up buttons, "Skip to main content" link |
| Hero | Banner with heading, tagline, "Order Now" button and a location search form |
| Browse by Category | Six category cards (Pizza, Burgers, Sushi, Indian, Chinese, Desserts) |
| Featured Items | Four dish cards with price and "Add to Cart" button |
| Restaurants | Filter sidebar (cuisine, rating, delivery time) and six restaurant cards |
| Promo Offers | Three offer cards |
| Customer Reviews | Three testimonial cards with star ratings |
| Contact Form | Form with labels, placeholders and required fields |
| Footer | Quick links, social icons (inline SVG) and copyright |

## Layout Techniques

- **CSS Flexbox:** header, hero, search bar, footer, card footers, contact section
- **CSS Grid:** category list, dish cards, restaurant cards, offers, reviews
- **CSS variables** in `:root` for colours, fonts, spacing and shadows
- **Relative units:** `rem`, `%` and `em` (root font size is 16px)
- **Semantic HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- **Visual effects:** hover effects, `transition: all 0.25s ease`, and one keyframe animation (hero text slides up and fades in)

## Breakpoints

| Screen | Width | Layout |
|--------|-------|--------|
| Large desktop | 1400px and above | Wider container |
| Desktop | 1024px and above | 4-column dish grid, 3-column restaurant grid |
| Tablet | up to 1024px | 2-column grids |
| Tablet / small | up to 768px | Single column, header items stacked |
| Small phone | up to 480px | Smaller text, 2-column categories |

## Accessibility

- Every image has a meaningful `alt` text
- Every form field has an associated `<label>`
- Navigation regions use `aria-label`
- Skip link for keyboard users

## How to Open

1. Download or clone this repository.
2. Open `index.html` in any web browser (double-click it).
3. An internet connection is needed only for the Google Font (Poppins). The site still works without it.

GitHub Pages link (optional): _add your link here_

## Folder Structure

```
capstone-yourname-lab5/
├── index.html
├── style.css
├── README.md
├── screenshot-desktop.png
├── screenshot-mobile.png
└── images/
```
