# Frontend Mentor - Stats preview card component

This is a solution to the [Stats preview card component][stats-preview-card] challenge on [Frontend Mentor][frontendmentor]. Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Stats preview card component](#frontend-mentor---stats-preview-card-component)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### The challenge

Your users should be able to:

- View the optimal layout depending on their device's screen size

### Screenshot

![Frontend-Mentor/stats-preview-card-component](./preview.jpg)

### Links

- Solution URL: [Github/stats-preview-card-Component](https://github.com/Genrex7/stats-preview-card-component)
- Live Site URL: [Frontend-Mentor/stats-preview-card-Component](https://genrex7.github.io/stats-preview-card-component/)

## My process

### Built with

- ![HTML][html]
- ![CSS][css]
- ![Google fonts][google-fonts]
- ![Flexbox][flexbox]

### What I learned

1. I learned how to apply filter on a image by using `::after` pseudo element and applyint `absolute` and `relative` positioning, and then setting some `background-color` to the pseudo elemetn and providing it some opacity

   ```css
   .img-section {
   	position: relative;
   	flex: 1;
   }
   .img-section::after {
   	content: '';
   	position: absolute;
   	top: 0;
   	left: 0;
   	width: 100%;
   	height: 100%;

   	background-color: var(--purple-500);
   	opacity: 0.9;
   	mix-blend-mode: multiply;
   	pointer-events: none;
   	border-radius: inherit;
   }
   ```

### Useful resources

- [Google Fonts](https://fonts.google.com/) - A great resource for importing fonts easily and making text look unique.

## Author

- Frontend Mentor - [@Genrex7](https://www.frontendmentor.io/profile/Genrex7)
- Twitter - [@DeepakKMeena07](https://x.com/DeepakKMeena07)

<!-- LINKS -->

[frontendmentor]: https://img.shields.io/badge/Frontend%20Mentor-3F54A3?style=for-the-badge&logo=frontendmentor&logoColor=white
[stats-preview-card]: (https://www.frontendmentor.io/challenges/stats-preview-card-component-8JqbgoU62)
[vite]: https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white
[npm]: https://img.shields.io/badge/NPM-green?style=for-the-badge&logo=npm&logoColor=white
[html]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[css]: https://img.shields.io/badge/CSS-639?style=for-the-badge&logo=css&logoColor=fff
[tailwind-css]: https://img.shields.io/badge/Tailwind_CSS-000?style=for-the-badge&logo=tailwind-css&logoColor=00ADFF
[google-fonts]: https://img.shields.io/badge/Google%20Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white
[flexbox]: https://img.shields.io/badge/Flexbox-violet?style=for-the-badge&logo=flexbox&logoColor=white
[grid]: https://img.shields.io/badge/Grid-000?style=for-the-badge&logo=grid&logoColor=white
[mobile-first-workflow]: https://img.shields.io/badge/Mobile%20First%20Workflow-000?style=for-the-badge&logo=mobile&logoColor=**white**
