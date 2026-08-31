# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![Design preview for the NFT preview card component coding challenge](./design/desktop-design.jpg)

### Links

- Solution URL: https://github.com/XaviGrandes/nft-preview-card-component-frontend-mentor
- Live Site URL: https://xavigrandes.github.io/nft-preview-card-component-frontend-mentor/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

I learned how to build an interactive image overlay using CSS positioning and hover states. 

By applying `position: relative` to the container and `position: absolute` to the overlay, I was able to layer the icon on top of the main image. Combining `opacity` with CSS transitions allowed me to reveal the cyan overlay smoothly when hovering over the card.

```html
<a class="card-image" href="#" aria-label="View Equilibrium NFT">
    <img src="./images/image-equilibrium.jpg" alt="Equilibrium NFT cube">

    <div class="image-overlay">
        <img src="./images/icon-view.svg" alt="" aria-hidden="true">
    </div>
</a>
```

```css
.card-image {
  position: relative;
  ...
}

.image-overlay {
  position: absolute;
  ...
  opacity: 0; /* hidden by default */
}

.card-image:hover .image-overlay {
  opacity: 1;
}
```
