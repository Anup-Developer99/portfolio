# Beginner Code Guide

This guide explains where the website code lives and how to make common changes safely. You do not need a framework or a build command: this is a static HTML, CSS and JavaScript website.

## 1. Project files

| File | What it controls |
| --- | --- |
| `index.html` | Home page and its page-specific content, styles and interactions |
| `about.html` | About page |
| `work.html` | Projects and work page |
| `lab.html` | Lab and experiments page |
| `contact.html` | Contact page |
| `assets/` | Images, logo and other visual files |
| `robots.txt` | Gives crawler instructions |
| `sitemap.xml` | Lists the public pages for search engines |
| `_headers` | Cloudflare Pages response headers |
| `llms.txt` | A plain-text overview for AI-assisted discovery |

Each HTML page currently contains its own HTML, CSS and JavaScript. This keeps each page self-contained. The CSS is now formatted across multiple lines and contains comments explaining the major areas. JavaScript behaviour has comments near the important sections.

## 2. Change the website colours

Open any page's `<style>` section and find the first `:root` block near the top. The variables in that block are the shared design settings for that page.

Example:

```css
:root {
  --bg: #081710;       /* Main page background */
  --bg2: #10291e;      /* Alternate section background */
  --panel: #173b2b;    /* Cards and panels */
  --text: #f5f0e3;     /* Main text colour */
  --muted: #c9d4c8;    /* Secondary text colour */
  --green: #8ed7ad;    /* Main accent colour */
  --gold: #e6a15b;     /* Secondary accent colour */
}
```

Change the hexadecimal value after a variable to change that colour. For example, `--gold: #e6a15b;` controls the gold accent used by several elements.

**Important:** Some pages have additional theme overrides later in the stylesheet. If a colour does not change, search that page's CSS for the same property or selector and check whether a later rule overrides it.

## 3. Change text, links and images

- Page headings and paragraphs are inside the `<body>` section.
- Navigation links are inside `<nav class="nav">`.
- A link's destination is its `href` value.
- An image's file is set by its `src` value.
- Keep image files inside `assets/` and use paths such as `/assets/my-image.webp`.
- Keep meaningful `alt` text on informative images so screen-reader users can understand them.

Example:

```html
<!-- Change the heading text between the h1 tags. -->
<h1>My new heading</h1>

<!-- Change the destination in href and the visible label between the tags. -->
<a href="https://example.com">Visit my link</a>

<!-- Replace the image path and describe the image in alt text. -->
<img src="/assets/my-image.webp" alt="A description of the image">
```

## 4. Understand the CSS

CSS controls how the page looks.

- `:root` contains theme variables.
- Rules such as `.hero`, `.project-card` or `.nav` style elements by class.
- Rules such as `header` or `body` style HTML elements.
- `:hover` controls the appearance when a pointer is over an element.
- `:focus-visible` controls keyboard focus styling.
- `@keyframes` defines animations.
- `@media` changes the layout at different screen widths.
- `prefers-reduced-motion` lets the site respect a visitor's accessibility setting.

A class selector starts with a dot. For example, `.hero` targets elements with `class="hero"`.

## 5. Understand the JavaScript

JavaScript controls interactive behaviour.

The page scripts include:

1. **Scroll effects:** update the progress bar, sticky header and back-to-top button.
2. **Mobile navigation:** open and close the menu on smaller screens.
3. **Copyright year:** set the current year automatically.
4. **Hero animation:** animate the main title when motion is allowed.
5. **Project filters:** show or hide project cards by category.
6. **Scroll reveals:** animate sections as they enter the visible screen area.
7. **GitHub repository panel:** request public repository information from the GitHub API and render repository cards.

Useful terms:

- `const` creates a variable that cannot be reassigned.
- `let` creates a variable that can be reassigned.
- `function` defines reusable instructions.
- `addEventListener` runs code when an event occurs, such as a click.
- `querySelector` finds the first matching HTML element.
- `querySelectorAll` finds all matching elements.
- `fetch` makes a network request.
- `async/await` makes promise-based asynchronous code easier to read.
- `try/catch` handles errors without silently stopping the whole operation.

The GitHub repository panel uses the public GitHub API. It needs an internet connection and can be affected by GitHub's unauthenticated API rate limits.

## 6. Make changes safely

1. Open the page you want to edit.
2. Search for the visible text, CSS class or JavaScript comment related to the change.
3. Change one small thing at a time.
4. Preview the page on desktop and mobile.
5. Test the navigation, buttons, project filters and repository panel.
6. Check the browser console for JavaScript errors.
7. Commit the change only after checking the result.

Do not remove closing tags, quotation marks, braces or parentheses unless you understand what they pair with. A missing `}` can break a CSS section; a missing `)` or quote can break JavaScript.

## 7. Accessibility and motion

- Keep descriptive `alt` text for meaningful images.
- Keep buttons labelled and links descriptive.
- Do not remove visible keyboard focus styles.
- The site includes reduced-motion handling. Preserve it when changing animations.
- Check text contrast after changing theme colours.

## 8. Search-engine files

- Update `sitemap.xml` when adding or removing public pages.
- Keep the sitemap URL in `robots.txt` correct.
- Keep canonical URLs consistent with the live website domain.
- Do not add a page to the sitemap if it is not publicly accessible.

## 9. No build step required

The site uses HTML5, CSS3 and vanilla JavaScript. There is no npm install, bundler or compilation step required. Cloudflare Pages can serve the files directly from the repository.

---

If you are unsure what a selector or function does, search for its name in the HTML file and read the nearby comments before changing it.
