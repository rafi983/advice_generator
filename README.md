# Frontend Mentor - Advice generator app solution

This is a solution to the [Advice generator app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Project structure](#project-structure)
  - [How to run locally](#how-to-run-locally)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size.
- See hover states for all interactive elements on the page.
- Generate a new piece of advice by clicking the dice icon.

### Screenshot

![Project preview](./preview.jpg)

### Links

- Solution URL: Add your Frontend Mentor solution URL here
- Live Site URL: Add your deployed URL here

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox and CSS Grid
- Mobile-first workflow
- [Vue 3](https://vuejs.org/)
- [Vue CLI 5](https://cli.vuejs.org/)
- [Advice Slip API](https://api.adviceslip.com/)

### Project structure

```text
advice-generator-app/
├── design/                 # Desktop/mobile reference JPGs
├── images/                 # Challenge assets (divider, dice icon, favicon)
├── public/
├── src/
│   ├── App.vue             # Main UI + advice fetch logic
│   └── main.js             # Vue entry point
├── style-guide.md          # Official colors/typography guidance
└── README-template.md      # Provided README template
```

### How to run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start development server:

   ```bash
   npm run serve
   ```

3. Build for production:

   ```bash
   npm run build
   ```

4. Lint files:

   ```bash
   npm run lint
   ```

### What I learned

- How to recreate a polished design from static reference images with pixel-level spacing and typography adjustments.
- How to handle external API calls in Vue using async methods and manage loading + error states cleanly.
- How to avoid stale/cached advice responses by appending a timestamp query value to the API request.
- How to correctly bind local SVG assets in Vue templates to avoid missing icon/divider issues.

### Continued development

- Add smooth advice transition animations between fetches.
- Add keyboard and focus-state refinements for better accessibility.
- Add optional local fallback advice data if the API is unavailable.

### Useful resources

- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db) - Project requirements and constraints.
- [Vue 3 docs](https://vuejs.org/guide/introduction.html) - Core reference for component structure and reactivity.
- [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) - Reference for network request/error handling.

### AI Collaboration

AI assistance was not used.


## Author

- Name - Rafi Zaman
- Frontend Mentor - @rafi983

## Acknowledgments

Thanks to Frontend Mentor for the challenge and assets, and to everyone providing public solution discussions that help compare accessibility and UI approaches.
