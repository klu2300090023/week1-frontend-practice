# Day 1 Frontend Notes

- Installed VS Code, Node.js LTS, and Git.
- Configured PowerShell execution policy for npm.
- Set Git identity and started `week1-frontend-practice`.

## Day 2 — Product Card (HTML & CSS)
- Built a minimal product card in `index.html` (`<div class="card">`, `<img>`, `<h2>`, `<p>`, `<button>`).
- Styled it in `style.css` using Flexbox on `body` to center the card, `padding` for spacing, and `width: 100%` on the image so it fits inside.
- Previewed in the browser and verified layout, colors, and button styling.

## Day 3 — Vanilla JS Button Interactivity
- Created `script.js` and linked it at the bottom of `index.html` (`<script src="script.js"></script>`) so the DOM loads before JS runs.
- Used `document.querySelector("button")` to select the **Buy Now** button.
- Attached `addEventListener("click", ...)` and updated `button.textContent = "Added!"` on click.
- Verified the change in Live Server.