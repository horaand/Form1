
# Neon Sign Up (HTML + CSS + JS)

Compact neon‑glass signup form with glow effects and entrance animation.

## Structure
```text
neon-signup/
├─ index.html
├─ style.css

```

## Quick Start
1. Save the provided HTML to `index.html`, CSS to `style.css`.
2. In `index.html` ensure the links are present:
```html
<link rel="stylesheet" href="style.css">
<script src="script.js" defer></script>
```
3. Open `index.html` in your browser.

## Customize
- **Glow color**: edit gradients/hex in `.neon-form`, inputs, and button.
- **Card width**: change `.neon-form { max-width: 350px; }`.
- **Animation**: tweak `@keyframes fadeIn` duration/easing.

## Notes / Fixes
- DOCTYPE has an extra `>`; use:
```html
<!DOCTYPE html>
```
- Remove the space in CSS function:
```css
/* before */  backdrop-filter: blur (15px);
/* after  */  backdrop-filter: blur(15px);
```
- Add a minimal `handleSubmit` in `script.js`:
```js
function handleSubmit(e){
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  alert(`Welcome, ${name || 'friend'}!`);
}
```

## Troubleshooting
- **No blur/glass?** Ensure browser supports `backdrop-filter`; try enabling experimental flags or add a solid fallback.
- **No glow on focus?** Check input `:focus` box‑shadow and color values.

