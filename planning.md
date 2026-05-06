# Planning Document

## 1. Website Purpose

The purpose of this website is to document my programming and AI projects in a clear, structured, and visually consistent way. The target audience includes teachers, classmates, and anyone interested in viewing my coursework.

## 2. Target Audience

- Classmates
- Potential employers
- Other students interested in programming projects

## 3. Content Plan

The website includes:

- A homepage introducing the documentation portfolio
- An overview page summarising all projects
- Separate project pages for neuron, language detector, and digit analyzer
- Supporting written documents: testing, maintenance, planning, and README

## 4. Navigation Structure

- Home (`index.html`)
- Overview (`overview.html`)
- Neuron (`neuron.html`)
- Language (`language.html`)
- Digits (`digits.html`)

## 5. Wireframe Sketch

- `HEADER`: Logo | Nav: Home Overview Neuron Language Digits
- `HERO`: Big heading + subtitle + button
- `ABOUT SECTION`: Short description of the website
- `CARD GRID`: Neuron | Language | Digits
- `FEATURES LIST`: Semantic HTML, tables, code blocks
- `FOOTER`: Copyright

## 6. Design Decisions

### Colours

- Primary: `#27385b` (dark navy blue) — used for header, footer, and contact section
- secondary: gradient `linear-gradient(90deg, #DCF180, #F0CD97, #35518A)` — used for hero background
- Accent: gradient `linear-gradient(0deg, #0061FF, #60EFFF)` — used for links, buttons, and highlights
- Background: `#f8f9fa` (light gray) — used for page body

### Typography

- Font family: `"Segoe UI", Tahoma, Geneva, Verdana, sans-serif`
- Base font size: browser default (16px)
- Headings use `font-weight: 700` and scaled sizes
- Line height: `1.6` for readability

### Layout

- Max content width: `1100px` centered with `margin: 0 auto`
- Flexbox used for header layout
- CSS Grid used for card layout on homepage
- Sticky header so navigation stays visible while scrolling

## 7. Tools Used

- VS Code — code editor
- Live Server extension — local preview in browser
- Git and GitHub — version control and repository hosting
- GitHub Pages — free static site hosting
- Browser DevTools — debugging layout and CSS

## 8. HTML Tags Used and Why

| Tag | Reason |
|---|---|
| `<header>` | Wraps the site header and navigation |
| `<nav>` | Marks the navigation links for accessibility |
| `<main>` | Wraps the main content of each page |
| `<article>` | Wraps self-contained project documentation |
| `<section>` | Groups related content within a page |
| `<footer>` | Marks the bottom of the page with copyright info |
| `<table>` | Displays test results and comparisons |
| `<pre><code>` | Shows formatted Python code examples |
| `<figure>` | Wraps images with semantic meaning |

## 9. CSS Properties Used and Why

| Property | Reason |
|---|---|
| `font-family` with fallbacks | Ensures text renders consistently across operating systems |
| `border-radius` | Rounds corners on cards and buttons for a modern look |
| `position: sticky` | Keeps the header visible as the user scrolls |
| `transition` | Adds smooth hover animations on buttons and links |
| `display: grid` | Creates a responsive card layout on the homepage |
| `display: flex` | Aligns header logo and navigation side by side |
| CSS custom properties (`--var`) | Makes colours and spacing easy to update consistently |

## 10. HTML and CSS Evolution

HTML has evolved from a simple document markup language (HTML 1.0, 1993) into a rich semantic standard. HTML5 introduced semantic elements like `<header>`, `<nav>`, `<section>`, `<article>`, and `<footer>`, replacing generic `<div>` tags and making pages more accessible and machine-readable.

Source: MDN Web Docs — HTML

CSS has evolved from basic inline styling to a powerful layout and design system. CSS3 introduced features like custom properties (variables), flexbox, grid, gradients, transitions, and media queries — all of which are used in this project.

Source: MDN Web Docs — CSS