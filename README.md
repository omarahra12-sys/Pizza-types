# Pizza Atlas Website

A simple, responsive website about pizza history and popular pizza styles.
The project uses plain HTML and CSS, so it is easy to edit and does not need
any frameworks or special software.

## Project files

- `index.html` — page content, sections, headings, descriptions and image links.
- `style.css` — colours, fonts, spacing, layout, cards and responsive design.
- `README.md` — these instructions.

## How to open the website

1. Extract the ZIP file into a folder.
2. Open the `pizza_atlas_project` folder.
3. Double-click `index.html` to open the website in your browser.

You can also open the folder in Visual Studio Code and use the Live Server
extension to preview changes while editing.

## How to edit the website

### Change text or pizza descriptions
Open `index.html` in a text editor or Visual Studio Code. Search for the
heading or paragraph you want to change and edit the text between the HTML tags.

### Change a pizza image
In `index.html`, find the pizza card you want to update. Replace the URL in its
`<img src="...">` attribute with the URL of another image.

Example:

```html
<img src="https://example.com/my-pizza-photo.jpg" alt="My pizza photo">
```

Keep the `alt` description meaningful so the image is accessible.

### Change colours
Open `style.css` and edit the colour variables near the top:

```css
:root {
  --red: #c9362b;
  --red-dark: #a92720;
  --tomato: #e35b3f;
  --cream: #f7f4ee;
  --white: #fffefa;
  --ink: #262625;
  --muted: #77736e;
}
```

You can replace the hex colour values with your preferred colours.

### Change fonts
The main fonts are set in the `--font-body` and `--font-heading` variables
near the top of `style.css`. The current design loads fonts from Google Fonts.

## Important notes

- Keep `index.html` and `style.css` in the same folder.
- The photos are loaded from Unsplash using internet image URLs, so an internet
  connection is needed to display them.
- Google Fonts also requires an internet connection. The website will still
  work offline, but your browser will use fallback fonts and images may not load.
- This project uses only HTML and CSS. No installation or build step is required.

## Customisation tip

Make a copy of the original files before making major changes. Edit a small
section, save the file, and refresh the browser to see your changes.
