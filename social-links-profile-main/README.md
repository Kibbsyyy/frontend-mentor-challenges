# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Running it locally](#running-it-locally)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![](./social-links-screenshot.PNG)

### Links

- Solution URL: [Click here](https://www.frontendmentor.io/solutions/social-links-profile-solution-using-css-and-react-7xtk6sSlgB)
- Live Site URL: [Click here](https://<your-username>.github.io/<repo-name>/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Flexbox
- Native CSS nesting
- `rem` units and `clamp()` for responsive sizing

### What I learned

I stored the colour palette in CSS custom properties, such as `--grey-800` and `--accent-color`, so every colour is defined once and the hover state can reuse the accent colour without repeating a value.

I used `clamp()` with `rem` units for the card's padding, so it scales smoothly across viewports and stays between a minimum and maximum without extra media queries:

```css
section {
  width: 100%;
  max-width: 23.45rem;
  padding: clamp(1.4375rem, 3vw, 2.1875rem);
}
```

The links are styled with native CSS nesting. Each one inherits the text colour, and the hover and focus states swap the background to the accent colour:

```css
.social-links {
  a {
    background-color: var(--grey-700);
    text-decoration: none;
    color: inherit;
  }

  a:hover,
  a:focus {
    background-color: var(--accent-color);
    color: var(--grey-900);
  }
}
```

The profile photo is made circular with `border-radius: 50%` and centred with auto margins.

### Continued development

Test the card on very narrow screens, around `20rem` (`320px`), to check that padding and link labels fit comfortably without awkward wrapping.

### Running it locally

Since this project uses plain HTML and CSS with no build step:

1. Clone or download the repository.
2. Navigate to the project folder (`social-links-profile`).
3. Open `index.html` directly in your browser, or serve the folder with a local static server such as VS Code's **Live Server** extension.

## Author

- GitHub - [@Kibbsyyy](https://github.com/Kibbsyyy)
- Frontend Mentor - [@dza](https://www.frontendmentor.io/profile/Kibbsyyy)
