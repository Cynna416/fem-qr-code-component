# Frontend Mentor - QR Code Component Solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of Contents

- [Frontend Mentor - QR Code Component Solution](#frontend-mentor---qr-code-component-solution)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
    - [Screenshots](#screenshots)
      - [Mobile Preview](#mobile-preview)
      - [Desktop Preview](#desktop-preview)
    - [Links](#links)
  - [My Process](#my-process)
    - [Built With](#built-with)
    - [What I Learned](#what-i-learned)
    - [Continued Development](#continued-development)
    - [Useful Resources](#useful-resources)
    - [AI Collaboration](#ai-collaboration)
  - [Author](#author)
  - [Acknowledgments](#acknowledgments)

<!--? IN-PROGRESS -->
<!-- !
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)
!-->
<!--! **Note: Delete this note and update the table of contents based on what sections you keep.** -->

## Overview

### Screenshots

#### Mobile Preview

![QR code component mobile preview](./images/preview-mobile.png)

#### Desktop Preview

![QR code component desktop preview](./images/preview-desktop.png)

### Links

<!-- TODO -->
<!--! 
- Solution URL: [GitHub Repository](https://your-solution-url.com)
  - URL to GitHub repo
- Live Site URL: [Live Demo](https://your-live-site-url.com)
  - For this one, add the live github page for this project
!-->

## My Process

### Built With

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Layout responsiveness

### What I Learned

*There are a few topics of focus that I want to cover for this area:*

- **Semantic HTML & Design Systems:**
  - I focused on using HTML semantic tags (`<main>`, `<article>`, `<footer>`), rather than using generic markup (`<div>`).

    ```HTML
    <main>
      <article>
        ...
      </article>
    </main>
    ```

  - I also organized the contents of the style guide with CSS custom properties (`:root`, `var()`).

    ```CSS
    :root {
      --color-white: hsl(0, 0%, 100%);
      /* More color variables */

      --font-family-base: "Outfit", sans-serif;
      /* More styles from style guide */
    }
    ```

  - Using `rem` units instead of hardcoded `px` also helped make this component more accessible as `rem` units are more flexible when adjusting the page size (it also made spacing and typography much easier to keep consistent)

    ```CSS
    .card p {
      font-size: 1.35rem;
      color: var(--color-slate-500);
      font-weight: var(--font-weight-regular);
      line-height: 1.5;
      padding-bottom: 1rem;
    }
    ```

- **CSS Vertical Centering:**
  - This project helped reinforce how vertical centering works in CSS. In the past, I struggled to center elements vertically because the parent container didn't have an explicit height. Using `min-height: 100vh;` alongside CSS Grid's `place-items: center;` solved this without the need for a fixed height (and helped with automatic/instinctive responsiveness).

    ```CSS
    main {
      min-height: 100vh;
      display: grid;
      place-items: center;
    }
    ```

- **Professional Git & GitHub Workflow:** *(I used this challenge to practice a structured GitHub workflow)*
  1. *Breaking the build into Issues*
  2. *Placing the issues into a Milestone to track and see the progress of the project build in stages*
  3. *Working on separate branches that correlated to the current issue type, number, and task/s (Example syntax:* `feat/1-issue-task`, `style/2-issue-task`, `docs/3-issue-task`, *etc)*
  4. *Merging changes through Pull Requests, rather than just pushing directly into the* `main`
  5. *Updating local* `main` *before moving on to the next branch and issue task/build*

### Continued Development

In future projects, I plan to continue building on CSS and GitHub Workflow by:

- Refining multi-column responsive layouts using CSS Grid *and* Flexbox *together*
- Expanding my use of CSS custom properties to manage colors *as well as* other styling components, which may be useful in larger projects
- Continuing to practice structured GitHub workflows (issue tracking and branching, pull requests, etc) to stay sharp for collaborative team environments

### Useful Resources

- [CSS-TRICKS](https://css-tricks.com/) - This website has **a ton** of useful information on CSS *(as well as HTML & JavaScript)*, especially for [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and [Grid](https://css-tricks.com/complete-guide-css-grid-layout/) - which include not only guides, but walkthroughs, tutorials, [poster](https://css-tricks.com/wp-content/uploads/2022/02/css-grid-poster.png) cheat-sheets for quick referencing, scenarios/situations you may find yourself in, related articles, and other awesome resources.
- [Learn X in Y minutes](https://learnxinyminutes.com/) - This website is great - in general - if you are stuck with any language *(literally)*. They break every language down with a downloadable file (usually `.txt`) for users to test if they want. There is even a [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=mujudev.learnxinyminutes) that will open the site and cheat-sheets right inside VS Code so you don't even have to leave your IDE. This website is awesome because it will continue to be a useful resource in whatever language you are learning/coding in the future.

### AI Collaboration

<!-- TODO -->
<!--!
Describe how you used AI tools (if any) during this project. This helps demonstrate your ability to work effectively with AI assistants.

- What tools did you use (e.g., ChatGPT, Claude, GitHub Copilot)?
- How did you use them (e.g., debugging, generating boilerplate, brainstorming solutions)?
- What worked well? What didn't?
-->
<!--! **Note: Delete this note and the content above if you didn't use AI, or replace with your own experience.** -->

## Author

<!-- TODO -->
<!--!
- Website - [Add your name here](https://www.your-site.com)
  - Add GitHub Profile
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@yourusername](https://www.twitter.com/yourusername)
- LinkedIn
- Other Code accounts with profiles
-->
<!--! **Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.** -->

## Acknowledgments

<!-- TODO -->
<!--!
This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.
-->
<!--! **Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.** -->