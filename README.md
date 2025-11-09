# Frontend Mentor - Bento grid solution

This is a solution to the [Bento grid challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/bento-grid-RMydElrlOj). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Bento grid solution](#frontend-mentor---bento-grid-solution)
  - [Table of contents](#table-of-contents)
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
- See a responsive bento grid layout that adapts to mobile, tablet, and desktop views

### Screenshot

![](./preview.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- Tailwind CSS
- CSS Grid
- CSS Flexbox
- Mobile-first workflow
- Custom CSS properties
- Responsive design

### What I learned

This project helped me deepen my understanding of CSS Grid and Tailwind CSS for creating complex, responsive layouts. The bento grid pattern required careful planning of grid areas and responsive breakpoints.

Here are some key code snippets I'm proud of:

```html
<!-- Complex responsive grid layout -->
<main
  class="grid grid-cols-1 gap-7.5 px-4 py-8 max-w-[450px] 
            md:grid-cols-2 md:max-w-[768px] md:py-12 
            xl:grid-cols-[240px_1fr_1fr_225px] xl:grid-rows-[324px_65px_166px_auto] 
            xl:max-w-[1120px] xl:my-24"
></main>
```

```html
<!-- Custom color implementation in Tailwind -->
<style type="text/tailwindcss">
  @theme {
    --color-purple-100: hsl(254, 88%, 90%);
    --color-purple-500: hsl(256, 67%, 59%);
    --color-yellow-100: hsl(31, 66%, 93%);
    --color-yellow-500: hsl(39, 100%, 71%);
  }
</style>
```

```html
<!-- Responsive text sizing and spacing -->
<h1 class="text-4xl md:text-5xl xl:text-6xl font-medium mb-4 md:mb-6">
  Social Media <span class="text-yellow-500">10x</span>
  <span class="italic">Faster</span> with AI
</h1>
```

### Continued development

In future projects, I want to focus on:

- Advanced CSS Grid techniques for complex layouts
- Better optimization of Tailwind CSS configurations
- Improving accessibility in grid-based layouts
- Exploring CSS container queries for more flexible responsive designs
- Enhancing performance with optimized images and fonts

## Author

- Frontend Mentor - [@JosephAbdullaahi](https://www.frontendmentor.io/profile/Joseph-**Abdullaah**)
