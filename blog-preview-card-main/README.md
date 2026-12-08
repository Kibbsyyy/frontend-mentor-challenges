# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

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

![](./blog-preview-screenshot.PNG)

### Links

- Solution URL: [https://www.frontendmentor.io/solutions/blog-review-card-solution-using-css-and-react-9LmVz472QM](https://www.frontendmentor.io/solutions/blog-review-card-solution-using-css-and-react-9LmVz472QM)
- Live Site URL: `https://<your-username>.github.io/<repo-name>/blog-preview-card/`

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Flexbox
- Native CSS nesting
- `rem` units for scalable typography and layout spacing

### What I learned

I used Flexbox for the whole layout, not just centering. The card and its body are both column flex containers, and `gap` handles the spacing between elements instead of margins on each child.

I also used native CSS nesting and custom properties to keep the styles for the card body together. The title is a link that inherits the surrounding text colour, so it looks like a heading until you hover or focus it, when it turns yellow:

```css
.card-body {
  a {
    text-decoration: none;
    color: inherit;
  }

  a:hover,
  a:focus-visible {
    color: var(--primary-colour);
  }
}
```

## Continued development

Improve the hover and focus contrast. Yellow text on a white background has low contrast, so I'd keep the colour change but add an underline or another cue so the state doesn't rely on colour alone.

## Running it locally

Since this project uses plain HTML and CSS with no build step:

Clone or download the repository.

Navigate to the project folder (blog-preview-card).

Open index.html directly in your browser, or serve the folder with a local static server such as VS Code's Live Server extension.

## Author

- GitHub - [@Kibbsyyy](https://github.com/Kibbsyyy)
- Frontend Mentor - [@Kibbsyyy](https://www.frontendmentor.io/profile/Kibbsyyy)
