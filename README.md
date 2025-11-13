# University of Layyah — Demo Website

A simple, professional front-end demo for a university website. This project is built with plain HTML, CSS, and JavaScript and uses local images stored in the `images/` folder.

![Hero sample image](images/13_vc-image.png)

## Key features

- Responsive layout for phone, tablet, and desktop
- Local hero image slider (no external image services)
- Blog grid with image, excerpt, and metadata
- Accessible: respects `prefers-reduced-motion` and uses semantic HTML

## Tech / design notes (HTML, CSS, JS)

- HTML: Single-page structure in `index.html` using semantic sections (`nav`, `section#home`, `section#about`, `section#research`, `section#blog`, `section#contact`). Blog items are `.blog-card` elements.
- CSS: All styles in `styles.css`. Uses CSS Grid and Flexbox, responsive breakpoints, `clamp()` for fluid typography, and GPU-friendly transforms for smooth visuals.
- JavaScript: `script.js` contains the hero slider, navigation helpers, form handling, and small UI helpers. The hero slider uses `showSlide()` and rotates automatically.

## Files and where to edit

- `index.html` — page content and blog entries
- `styles.css` — visual styles and responsive rules
- `script.js` — interactive behavior (slider, nav, form)
- `images/` — local image assets

## How to open the site (simple)

- Option A — Double-click: Open the project folder in your file manager and double-click `index.html`. The page will open in your browser.
- Option B — VS Code Live Server: If you use Visual Studio Code with Live Server, open `index.html` and choose **Open with Live Server**.

## How to add or edit a blog post

1. Open `index.html` and find the blog grid (`class="blog-grid"`).
2. Add or copy a `.blog-card` block. Example structure:

```html
<article class="blog-card">
	<div class="blog-image">
		<img src="images/your-image.jpg" alt="Short descriptive text">
	</div>
	<div class="blog-card-content">
		<h3>Post title</h3>
		<p class="blog-excerpt">One-sentence summary of the post.</p>
		<div class="blog-meta">
			<span class="blog-date">12 Oct</span>
			<span class="blog-category-badge">Category</span>
		</div>
	</div>
</article>
```

3. Put the image file in the `images/` folder and update the `src`. Always include `alt` text.
4. Save and refresh the browser to preview.

## How to change hero slides

- Open `index.html` and edit the `background-image` URLs in the `.hero-slide` divs inside `.hero-bg`.

## Styling & small customizations

- Colors and variables are at the top of `styles.css` (search for `:root`). Change `--primary-color` etc. to update the theme.
- Change hero timing by editing the slider interval in `script.js` (look for `startSlider()` interval value).
