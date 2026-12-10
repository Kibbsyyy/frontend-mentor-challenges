# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See a responsive transition from an edge-to-edge mobile view to a centered card layout on wider screens

### Screenshot

![mobile view](./preview.jpg)

### Links

- Solution URL: [Click here](https://www.frontendmentor.io/solutions/responsive-recipe-page-sLu77OLBtH)
- Live Site URL: [Click here](https://recipe-page-main-nine-gamma.vercel.app)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<section>`, `<table>`)
- CSS custom properties (`:root` design tokens)
- Native CSS nesting
- Flexbox & fluid spacing with `clamp()`
- Local custom fonts via `@font-face` (`Young Serif` and `Outfit`)
- Mobile-first workflow

### What I learned

Building this layout reinforced several practical CSS patterns:

- **Styling semantic nutrition tables:** Combining `border-collapse: collapse` with `table-layout: fixed` and `tr:not(:last-child)` creates clean, full-width row dividers without extra wrapper elements or a trailing bottom border.

```css
table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;

  tr:not(:last-child) {
    border-bottom: 1px solid var(--stone-150);
  }
}
```

- **Local typography with `@font-face`:** Loading self-hosted fonts (`Young Serif` for headings and `Outfit` as a variable font for body copy) with `font-display: swap` keeps text readable while custom fonts load.
- **Custom list markers & spacing:** Using the `::marker` pseudo-element alongside `padding-left` on `<li>` items gives clean control over bullet/number color, weight, and spacing between markers and text.
- **Mobile-first card framing:** Starting with a full-bleed mobile layout and introducing outer viewport padding (`clamp()`), card `border-radius`, and image corner rounding on wider screens creates a smooth responsive transition.

### Continued development

Moving forward, I want to continue refining:

- Pairing raw palette tokens with semantic CSS custom properties (such as `--surface-card` and `--text-primary`) for easier theming
- Relying more on component-scoped classes rather than bare element selectors to prevent style collisions in larger projects
- Using fluid CSS functions like `clamp()` consistently for spacing and typography across breakpoints

## Author

- Frontend Mentor - [@dza](https://www.frontendmentor.io/profile/Kibbsyyy)
- GitHub - [@Kibbsyyy](https://github.com/Kibbsyyy)
