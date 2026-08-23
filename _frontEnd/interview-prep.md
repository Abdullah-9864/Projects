

Practice by covering the answer key at the bottom. Try to answer everything first, then check.

---

## Section 1: HTML & CSS Fundamentals (MCQ)

**1. Which CSS property changes text color?**
A) font-color  B) text-color  C) color  D) foreground-color

**2. What does the CSS box model include, from inside out?**
A) Margin, Border, Padding, Content
B) Content, Padding, Border, Margin
C) Padding, Content, Margin, Border
D) Border, Content, Padding, Margin

**3. Which HTML tag is used for the largest heading?**
A) `<heading>`  B) `<h6>`  C) `<h1>`  D) `<head>`

**4. What does "semantic HTML" mean?**
A) HTML that uses inline styles
B) HTML tags that describe their meaning/content (like `<nav>`, `<article>`)
C) HTML written in uppercase
D) HTML that only works with JavaScript

**5. Which unit is relative to the root element's font size?**
A) px  B) em  C) rem  D) vh

---

## Section 2: Responsive Design (MCQ)

**6. What does "mobile-first" mean in CSS?**
A) Writing styles for desktop, then overriding for mobile
B) Writing base styles for mobile, then adding complexity with `min-width` media queries
C) Only supporting mobile devices
D) Using a mobile app instead of a website

**7. Which media query targets screens 768px and wider?**
A) `@media (max-width: 768px)`
B) `@media (min-width: 768px)`
C) `@media (width: 768px)`
D) `@media (screen: 768px)`

**8. In CSS Grid, what does `repeat(auto-fit, minmax(220px, 1fr))` do?**
A) Creates exactly 3 fixed columns
B) Fits as many columns as possible (min 220px each), stretching to fill space
C) Forces all columns to be 220px wide always
D) Disables responsiveness

**9. What does `object-fit: cover` do to an image?**
A) Stretches the image to fill the box, distorting it
B) Crops the image to fill the box while keeping its aspect ratio
C) Shrinks the image to fit inside the box with empty space
D) Hides the image

**10. Why is Flexbox useful for a navbar that becomes a hamburger menu on mobile?**
A) It automatically creates the hamburger icon
B) It lets you easily change alignment/direction with media queries and JS toggling
C) It only works on mobile
D) It replaces the need for JavaScript entirely

---

## Section 3: JavaScript Basics (MCQ)

**11. Which keyword declares a variable that can be reassigned but not redeclared in the same scope?**
A) var  B) let  C) const  D) function

**12. What does `document.getElementById()` do?**
A) Creates a new HTML element
B) Selects a single element by its ID attribute
C) Deletes an element
D) Selects all elements with a class

**13. What does `addEventListener('click', function)` do?**
A) Runs the function immediately
B) Runs the function every time the element is clicked
C) Removes click functionality
D) Only works on buttons

**14. What is the DOM?**
A) A database for storing website data
B) A programming language
C) A tree-like representation of the HTML page that JS can manipulate
D) A CSS framework

**15. What does `classList.toggle('open')` do?**
A) Always adds the class 'open'
B) Always removes the class 'open'
C) Adds the class if it's missing, removes it if it's present
D) Renames the class to 'open'

---

## Section 4: Git & Tools (MCQ)

**16. What does `git commit` do?**
A) Uploads code to GitHub
B) Saves a snapshot of staged changes to your local repo history
C) Deletes old code
D) Creates a new repository

**17. What is the difference between `git add` and `git commit`?**
A) They're the same thing
B) `git add` stages changes; `git commit` saves them to history
C) `git add` uploads to remote; `git commit` downloads
D) `git add` deletes files; `git commit` restores them

---

## Section 5: React / Express / Tailwind Basics (MCQ — since you're learning these)

**18. In React, what is a "component"?**
A) A CSS file
B) A reusable, self-contained piece of UI (function or class returning JSX)
C) A database table
D) A type of HTML tag

**19. What is "state" in React used for?**
A) Storing data that, when changed, causes the component to re-render
B) Styling components
C) Connecting to a database
D) Routing between pages

**20. What is Express.js primarily used for?**
A) Styling web pages
B) Building the frontend UI
C) Building backend servers and REST APIs with Node.js
D) Managing databases directly

**21. In Tailwind CSS, what does a class like `md:flex-row` mean?**
A) It applies `flex-row` only below 768px
B) It applies `flex-row` at the `md` breakpoint and up
C) It's a typo and does nothing
D) It applies to markdown files only

---

## Section 6: Behavioral / Situational (short-answer — think through your own answers)

22. Tell me about yourself.
23. Why do you want to intern here specifically?
24. Describe a project you're proud of and one challenge you faced building it.
25. How do you approach learning something you don't know yet (e.g., a new framework)?
26. How do you handle receiving critical feedback on your code?
27. Where do you see yourself in your development career in 1–2 years?
28. Do you have any questions for us?

*(Tip for #28: always have 1–2 ready — e.g. "What does the intern's day-to-day typically look like?" or "What tech stack does the team currently use?")*

---
---

## ANSWER KEY

1. C — color
2. B — Content, Padding, Border, Margin
3. C — `<h1>`
4. B — tags that describe their meaning
5. C — rem
6. B — mobile-first = base styles for mobile, then `min-width` queries add complexity
7. B — `min-width: 768px`
8. B — fits as many columns as possible, min 220px, stretches to fill
9. B — crops to fill while keeping aspect ratio
10. B — flexible alignment/direction control, combined with JS toggle
11. B — let
12. B — selects a single element by ID
13. B — runs the function every time the element is clicked
14. C — tree-like representation of the page
15. C — adds if missing, removes if present
16. B — saves a snapshot of staged changes locally
17. B — `add` stages, `commit` saves to history
18. B — reusable piece of UI
19. A — data that triggers re-render when changed
20. C — backend servers and REST APIs
21. B — applies at the `md` breakpoint and up

*(22–28 have no single right answer — practice saying them out loud once before the interview.)*
