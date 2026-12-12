<p align="center">
  <img src="img/kct-logo-400w.png" alt="Blue swirl logo with the letters K, C and T" width="150">
</p>

# About Me Website

A personal website created by me, **Kevin Cox**.

## Live Website

**View my site:** [About Me website](https://rvcc-grid.github.io/fa26-about-me-KevinCT1337/)

## Project Description

### Purpose of the About Me Project

So, my About Me project is, as the name suggests, a website that explores and explains a bit about me that I created during my time with the IDMX-255 Web Page Development I course at Raritan Valley Community College. 

This project I undertook ran throughout an entire semester, learning different concepts and applying them to slowly build up my website bit by bit with guided instruction videos, allowing me to toss in other details that I felt like adding.

### Skills I Practiced

- **Logo and favicon:** I designed my own logo with my initials and added it to the navigation bar and the thank you page, using CSS to keep it the same size on every screen. I also turned it into a favicon, so my logo shows up as the little icon in the browser tab.
- **Navigation bar:** I rebuilt my navigation bar using a tutorial video with an open source CodePen as a starting point, then changed it to fit my webpage. On mobile, the links are hidden behind a menu button that turns into an X when you tap it, which works with just CSS and a hidden checkbox. On bigger screens, the button goes away and all the links show in a row next to my logo. Each link jumps down to a part of the page and lights up when you hover over it.
- **Header and footer:** I learned how to split my page into clear parts like a header, main content, and footer. I also learned how to style two different parts of the page with the same CSS rule so they match.
- **Hobbies section:** I practiced making a bulleted list and centering it on the page with Flexbox.
- **Photo gallery:** I learned how to add photos with captions and descriptions for people who can't see the images. I also made the gallery change layout for phones, tablets, and bigger screens.
- **Blog article:** I wrote my own blog article about CSS animation, researching it with three sources. I gave the article title its own font and kept the big fancy first letter for the start of the article, and split the text into columns on bigger screens.
- **CSS animation:** I made a floating ball demo using `@keyframes`, where the ball bobs up and down while its shadow shrinks and fades. I used `transform` and `opacity` so it runs smoothly, and added a `prefers-reduced-motion` rule so the ball stops moving for people who are sensitive to motion.
- **Video section:** I learned how to embed a YouTube video on my page and make it resize to fit different screen sizes.
- **Contact form and thank you page:** I learned how to build a contact form that actually sends me messages, using different kinds of fields like text boxes, a dropdown, and radio buttons. After someone hits submit, they're sent to a thank you page that has a button to get back to my main page.


## Color Scheme

My site uses a blue color scheme, with dark navy blue for the navigation bar, hero section, and footer. These are the major colors used across `index.html` and `thanks.html`, as set in `css/style.css` and `css/nav.css`.

| Color role | Visual swatch | Hex | RGB | Where it is used |
|---|:---:|---|---|---|
| Primary | ![Dark slate blue color swatch](https://placehold.co/80x28/334368/334368.png) | `#334368` | `rgb(51, 67, 104)` | Main text color; background of the navigation bar, hero section, and footer; text color of nav links on hover; thick borders around the Gallery, Blog, Contact, and Thank You sections; Submit and "Back to About Me" button backgrounds; contact form legend, field borders, and field text |
| Secondary | ![Light periwinkle blue color swatch](https://placehold.co/80x28/B4CBF9/B4CBF9.png) | `#B4CBF9` | `rgb(180, 203, 249)` | Page background on both pages; footer link text; text on the Submit and "Back to About Me" buttons |
| Background panel | ![Pale blue color swatch](https://placehold.co/80x28/CADCFD/CADCFD.png) | `#CADCFD` | `rgb(202, 220, 253)` | Background of the Gallery and Blog sections, the contact form fieldset, and the Thank You message box |
| Light text | ![White smoke color swatch](https://placehold.co/80x28/F5F5F5/F5F5F5.png) | `#F5F5F5` | `rgb(245, 245, 245)` | Text in the navigation bar, hero section, and footer; menu button icon; nav link background on hover |
| Hover | ![Dark indigo blue color swatch](https://placehold.co/80x28/2E335F/2E335F.png) | `#2E335F` | `rgb(46, 51, 95)` | Hover background for the Submit and "Back to About Me" buttons |
| Form fields | ![White color swatch](https://placehold.co/80x28/FFFFFF/FFFFFF.png) | `#FFFFFF` | `rgb(255, 255, 255)` | Background of the contact form input boxes, dropdown, and text area; button and footer link text on hover |

## Citations and Third-Party Resources

All written content, images, code, and design work in this project were created by me, except for the following content listed below:

- **Avatar image:** Created with the [Avataaars Generator](https://getavataaars.com/), developed by Fang-Pen Lin using original avatar artwork designed by Pablo Stanley.
- [Huninn](https://fonts.google.com/specimen/Huninn) - Google Fonts
- [MonteCarlo](https://fonts.google.com/specimen/MonteCarlo) - Google Fonts
- [Varela](https://fonts.google.com/specimen/Varela) - Google Fonts

Each font remains the property of its respective designer and is used under the license provided on its Google Fonts page.

### Nav Menu Source

My navigation menu is mostly based on a tutorial video and the open source CodePen that came with it. I used their mobile-first menu as a starting point, then changed it to fit my site: I added my own logo, page title, and section links, switched the colors to match my navy blue color scheme, and adjusted the layout so it works on both phones and desktop screens.

- **Video tutorial:** [Responsive Navigation Bar Only CSS | Mobile First Design](https://www.youtube.com/watch?v=SIzi9z8mrTk) by Angela Design on YouTube
- **CodePen:** [Responsive navigation bar source code](https://codepen.io/angeladelise/pen/poErPMY) by @angeladelise on CodePen

### CSS Animation Blog Sources

These are the three sources I used to research my blog article and build the floating ball animation.

#### 1. MDN Web Docs: Using CSS Animations

**Source:** [Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Animations/Using)

I used this page to learn how CSS animations actually work. It showed me how the `@keyframes` rule lets you set what something looks like at different points in an animation, and how properties like `animation-duration` and `animation-iteration-count` control how long it lasts and how many times it repeats.

#### 2. web.dev: How to Create High-Performance CSS Animations

**Source:** [How to create high-performance CSS animations](https://web.dev/articles/animations-guide)

I used this guide to figure out how to make my animation run smoothly. It recommends sticking to `transform` and `opacity` when you can, so that's what I used in my demo to move the ball up and down and to shrink and fade its shadow.

#### 3. World Wide Web Consortium: Animation from Interactions

**Source:** [Animation from Interactions (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions)

I used this page for the accessibility part of my article. It explains that extra movement on a page can be distracting or even make some people feel sick, and that users should be able to turn off motion that isn't needed. Because of that, I added a `prefers-reduced-motion` rule so the ball stops moving for anyone who has reduced motion turned on.


## Copyright and License

Copyright © 2026 Kevin Cox-Torrelio. All rights reserved.

This project is not offered under an open-source license. Unless required by law or permitted in writing by the copyright holder, no part of this project—including its original code, design, text, or images—may be copied, reproduced, modified, published, distributed, or used to create derivative works.

The third-party fonts identified in the [Citations and Third-Party Resources](#citations-and-third-party-resources) section are excluded from this copyright notice and remain subject to their own licenses.