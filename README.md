# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  <!--? - [Links](#links) -->
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

<!--? IN-PROGRESS -->
<!-- !
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)
!-->
<!--! **Note: Delete this note and update the table of contents based on what sections you keep.** -->

## Overview

### Screenshot

**Desktop Preview**
![QR code component desktop preview](./images/preview-desktop.png)

**Mobile Preview**
![QR code component mobile preview](./images/preview-mobile.png)

### Links

<!-- TODO -->
<!--! 
- Solution URL: [GitHub Repository](https://your-solution-url.com)
  - URL to GitHub repo
- Live Site URL: [Live Demo](https://your-live-site-url.com)
  - For this one, add the live github page for this project
!-->

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Layout responsiveness

### What I learned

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
  - This project helped reinforce how vertical centering works in CSS. In the past, I struggled to center elements vertically because the parent container didn't have an explicit height. Using `min-height: 100vh;` alongside CSS Grid's `place-items: center;` solved this without the need for a fixed height.

    ```CSS
    main {
      min-height: 100vh;
      display: grid;
      place-items: center;
    }
    ```

- **Professional Git & GitHub Workflow:**
  - I used this challenge to practice a structured GitHub workflow, which include:
    1. *Breaking the build into Issues*
    2. *Placing the issues into a Milestone to track and see the progress of the project build in stages*
    3. *Working on separate branches that correlated to the current issue type, number, and task/s* (`feat/1-issue-task`, `style/2-issue-task`, `docs/3-issue-task`, *etc*)
    4. *Merging changes through Pull Requests, rather than just pushing directly into the* `main`
    5. *Updating local* `main` *before moving on to the next branch and issue task/build*

### Continued development

<!-- TODO -->
<!--!
Use this section to outline areas that you want to continue focusing on in future projects. These could be concepts you're still not completely comfortable with or techniques you found useful that you want to refine and perfect.
-->
<!--! **Note: Delete this note and the content within this section and replace with your own plans for continued development.** -->

### Useful resources

<!-- TODO -->
<!--!
- [Example resource 1](https://www.example.com) - This helped me for XYZ reason. I really liked this pattern and will use it going forward.
- [Example resource 2](https://www.example.com) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.
-->
<!--! **Note: Delete this note and replace the list above with resources that helped you during the challenge. These could come in handy for anyone viewing your solution or for yourself when you look back on this project in the future.** -->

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