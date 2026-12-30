# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Testimonials grid section screenshot](./screenshot.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/Lueslin/testimonials-grid-section)
- Live Site URL: [Live Site](https://lueslin.github.io/testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<section>`, `<article>`, `<header>`, `<blockquote>`)
- CSS custom properties (`:root` variables)
- CSS Grid (4-column asymmetric mosaic on desktop)
- CSS Flexbox (profile headers and mobile stacking)
- [Google Fonts](https://fonts.google.com/) - Barlow Semi Condensed (500, 600)

### What I learned

In this third challenge of the Responsive Design path, I practiced building a more complex multi-card layout using CSS Grid spanning, semantic quote markup, and layered decorative assets. Key takeaways include:

- **Asymmetric CSS Grid Spanning:** Using `grid-template-columns: repeat(4, 1fr)` paired with `grid-column: span 2` on the Daniel and Patrick cards and `grid-row: span 2` on Kira's card created the signature 5-card bento layout cleanly without nested grids.
- **Semantic Testimonial Structure:** Grouping each testimonial inside an `<article>` with a `<header class="profile">` for the author details and a `<blockquote>` for the highlighted headline and full quote improved document readability and accessibility.
- **Mobile Reordering & Decorative Layering:** Switching `.cards` to a vertical Flexbox column below `900px` and applying `order: 1` to Kira's card kept the reading order aligned with the mobile reference design. On desktop, positioning the quotation SVG absolutely with `z-index: -1` inside a `position: relative; z-index: 1` card kept the decorative graphic neatly behind the text.

```html
<article class="card daniel">
  <header class="profile">
    <img class="avatar" src="./images/image-daniel.jpg" alt="" />
    <img class="quotation" src="./images/bg-pattern-quotation.svg" alt="" />
    <div>
      <h2>Daniel Clifford</h2>
      <p>Verified Graduate</p>
    </div>
  </header>
  <blockquote>
    <p class="highlight">I received a job offer mid-course...</p>
    <p class="testimonial">“ I was an EMT for many years... ”</p>
  </blockquote>
</article>

.cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
}

.daniel,
.patrick {
  grid-column: span 2;
}

.kira {
  grid-row: span 2;
}

@media (max-width: 900px) {
  .cards {
    display: flex;
    flex-direction: column;
    gap: 25px;
  }

  .kira {
    order: 1;
  }
}

### AI Collaboration

I collaborated with Gemini as a code reviewer during this challenge. I built the HTML structure, CSS Grid layout, and responsive rules independently, using AI feedback to refactor repeated card styles into a shared .card class, sync class names across HTML and CSS, and organize this README.

## Author

- Behance - [Lueslin](www.behance.net/logicbylueslin)
- Frontend Mentor - [@lueslin](https://www.frontendmentor.io/profile/lueslin)
