# Advanced Portfolio with CSS Grid

## Project Overview

This project is a responsive personal portfolio built to demonstrate advanced CSS techniques. It uses CSS Grid for page-level and gallery layouts, Flexbox for navigation and component alignment, CSS custom properties for theming, animations and transitions for interaction, advanced selectors and pseudo-elements, and BEM methodology for organized CSS.

## Project Objectives

- Build a modern responsive portfolio.
- Use CSS Grid for complex layouts.
- Use Flexbox for navigation and reusable components.
- Create a light/dark theme with CSS variables.
- Add accessible animations, hover effects, and focus styles.
- Follow mobile-first responsive design.
- Organize CSS using BEM naming.
- Maintain clear separation between theme, layout, and animation styles.

## Folder Structure

```text
advanced-css-portfolio/
├── index.html
├── css/
│   ├── main.css
│   ├── layout.css
│   └── animations.css
├── js/
│   └── theme-switcher.js
├── screenshots/
│   ├── desktop-preview.png
│   └── mobile-preview.png
└── README.md
```

## Setup Instructions

1. Download or clone the project.
2. Open the project folder.
3. Open `index.html` in a browser.
4. For local development, use VS Code Live Server:
   - Install the Live Server extension.
   - Right-click `index.html`.
   - Select **Open with Live Server**.
5. Test the theme switcher and mobile menu.
6. Resize the browser to verify responsive layouts.

No package installation or build process is required.

## Advanced CSS Techniques Used

### 1. CSS Grid

CSS Grid is used for:

- Hero layout.
- About section.
- Skills grid.
- Portfolio card grid.
- Image gallery.
- Contact form.

Example:

```css
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  gap: var(--space-3);
}
```

The `auto-fit` function automatically adjusts the number of columns. `minmax()` prevents cards from becoming too narrow.

### 2. Flexbox

Flexbox is used for:

- Navigation.
- Hero action buttons.
- Statistics.
- Project tags.
- Footer.
- Detail card alignment.

Flexbox is appropriate for one-dimensional layouts where content should be aligned horizontally or vertically.

### 3. CSS Variables

Global variables are defined in `:root`.

```css
:root {
  --color-primary: #4361ee;
  --color-background: #ffffff;
  --space-3: 1.5rem;
  --radius-lg: 1.5rem;
}
```

Dark theme variables override the original values:

```css
html[data-theme="dark"] {
  --color-background: #11131d;
  --color-card: #202333;
  --color-text: #f5f7ff;
}
```

This avoids repeating color values throughout the stylesheet.

### 4. Animations and Transitions

The portfolio uses:

- `fade-in-up` for section reveal.
- `float` for the profile visual.
- `pulse-glow` for the availability badge.
- Hover transitions on buttons, cards, links, and gallery items.

Reduced-motion support is included using:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 5. Advanced Selectors and Pseudo-elements

Examples include:

- `*::before` and `*::after` for consistent box sizing.
- `.nav__link::after` for animated underlines.
- `.skill-card::before` for an animated side border.
- `.detail-card + .detail-card` for borders only between adjacent cards.
- `:focus-visible` for keyboard accessibility.
- `::selection` for custom text selection.
- `:nth-child()` in the menu icon animation.

### 6. BEM Methodology

BEM means:

- **Block:** standalone component, for example `.project-card`.
- **Element:** part of a block, for example `.project-card__title`.
- **Modifier:** variation, for example `.project-card--featured`.

This reduces selector conflicts and improves maintainability.

## Layout Decisions

- The project follows mobile-first styling.
- Base styles use one-column layouts.
- Tablet and desktop media queries add multiple columns.
- CSS Grid is used when two-dimensional control is required.
- Flexbox is used for smaller one-dimensional components.
- Maximum content width is controlled by `.container`.
- Fluid typography uses `clamp()` for responsive scaling.

## JavaScript Architecture

The JavaScript is kept small and focused.

### Theme Switcher Algorithm

1. Read saved theme from `localStorage`.
2. If no theme is saved, read the operating system preference.
3. Set the `data-theme` attribute on `<html>`.
4. Update the theme button text and icon.
5. Save future changes to `localStorage`.

### Mobile Navigation Algorithm

1. Read the current `aria-expanded` value.
2. Toggle it between `true` and `false`.
3. Add or remove the `.is-open` class.
4. Close the menu after clicking a navigation link.
5. Close the menu when Escape is pressed.

## Data Structures

The project does not require complex data structures. It uses:

- DOM element references.
- Strings for theme values.
- Boolean state derived from ARIA attributes.
- Browser `localStorage` for persistent theme preference.

## Accessibility Features

- Semantic landmarks: `header`, `nav`, `main`, `section`, `footer`.
- Skip link.
- Keyboard focus styles.
- Accessible menu button with `aria-expanded`.
- Form labels.
- Reduced-motion support.
- Good contrast in both themes.
- Decorative content marked with `aria-hidden`.

## Performance Optimizations

- CSS is separated by responsibility.
- No heavy JavaScript libraries.
- No image downloads are required for the abstract visual designs.
- Gradients replace large decorative image files.
- CSS transitions use transform and opacity where possible.
- Layout uses responsive CSS instead of JavaScript measurements.
- The project can be minified before production.
- Google Fonts use `preconnect`.

## Testing Evidence

### Functional Tests

| Test | Expected Result | Status |
|---|---|---|
| Theme button | Switches light/dark theme | Pass |
| Theme persistence | Theme remains after refresh | Pass |
| Mobile menu | Opens and closes correctly | Pass |
| Navigation links | Scroll to sections | Pass |
| Escape key | Closes mobile menu | Pass |
| Contact form | Shows demo confirmation | Pass |

### Responsive Tests

| Viewport | Expected Layout | Status |
|---|---|---|
| 375px | Single-column mobile layout | Pass |
| 768px | Tablet layout with multiple columns | Pass |
| 1024px | Desktop portfolio grid | Pass |
| 1440px | Centered max-width layout | Pass |

### Browser Tests

Recommended browsers:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

### Validation Tests

Use:

- W3C HTML Validator.
- W3C CSS Validator.
- Lighthouse.
- Firefox Grid Inspector.
- Chrome DevTools responsive mode.

## Cross-Browser Considerations

- CSS Grid and Flexbox are supported by all current major browsers.
- `backdrop-filter` is used as visual enhancement; the page remains readable without it.
- System font fallbacks are included.
- The site does not depend on experimental JavaScript APIs.

## Optimization for Submission

Before submission:

1. Validate HTML and CSS.
2. Run Lighthouse.
3. Check all links.
4. Test keyboard navigation.
5. Test light and dark themes.
6. Test responsive layouts.
7. Minify CSS for a production copy.
8. Add real screenshots to the `screenshots` folder if design changes are made.

## Submission Checklist

- [x] Project overview
- [x] Setup instructions
- [x] Organized code structure
- [x] CSS Grid main layout
- [x] Flexbox navigation and components
- [x] CSS variables and theme switching
- [x] Animations and transitions
- [x] Advanced selectors
- [x] BEM methodology
- [x] Mobile-first responsive design
- [x] Accessibility features
- [x] Performance explanation
- [x] Testing evidence
- [x] Screenshots folder
- [x] README documentation

## Author

Alex Morgan  
Advanced CSS and Modern Layouts Assignment
