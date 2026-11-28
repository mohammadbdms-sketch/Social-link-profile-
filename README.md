# Frontend Mentor - Social links profile solution

This is a solution to the Social links profile challenge on Frontend Mentor. Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Media queries (375px mobile layout)

### What I learned

This project helped me understand how to control layout and interaction states with plain CSS. The main things I learned:

- How to center everything inside a card using flexbox:

```css
.card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 8px;
}
```

- How to style keyboard focus without hurting accessibility, using `:focus-visible` instead of removing the outline:

```css
a:focus-visible {
  outline: 3px solid dodgerblue;
  outline-offset: 2px;
}

.links a:hover {
  text-decoration: underline;
}
```

- How to make two lines of text the same width with `width: fit-content` and `text-align-last: justify`.
- How to adapt the layout for a 375px screen with a media query and the viewport meta tag.

### Continued development

I want to keep practising responsive design, especially building mobile-first and scaling up with `min-width` media queries. I also want to get more comfortable with accessibility details such as focus states, colour contrast and semantic HTML, and with using CSS custom properties to keep my styles organised.

### AI Collaboration

I used Claude as a coding assistant while building this project.

- **How I used it:** I asked focused CSS questions, such as how to use focus states, centre the card content, match the width of the name and location, remove link underlines and write a 375px mobile layout. I also uploaded screenshots of my page so it could see what I was working with.
- **What worked well:** Getting short explanations with code examples I could test straight away, then adjusting them to my own class names.
- **What didn't:** The code examples used generic class names, so I had to match them to my own HTML and test the results in the browser myself.

## Author

- Badamasi Ibrahim Mohammed
