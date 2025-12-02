Tango Allergen Guide (Static Site)
===================================

How to deploy on GitHub Pages (no build tools):

1. Create a new GitHub repository.
2. Upload the contents of this folder (index.html, style.css, script.js, /data, /assets).
3. In repo Settings → Pages → set Source to "Deploy from a branch", select branch "main" and folder "/" (root).
4. Save; your site will appear at https://<username>.github.io/<repo>/ .

Editing data:
- The menu data is in data/menu_allergens.json.
- Replace it with a new export if your spreadsheet changes (the app detects categories and allergen X marks).

Colors:
- Primary: dark purple (#311b4f), accent: dark yellow (#b58b00), warning: dark red (#8b1c1c).

Accessibility:
- Buttons have proper aria-pressed.
- High-contrast focus rings.
