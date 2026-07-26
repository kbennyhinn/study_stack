# Study Stack — deploy to GitHub Pages

## What's in this folder
- `index.html` — home page
- `blog.html` — post index
- `post-ai-tools-that-save-time.html`, `post-study-smarter-with-ai.html` — sample posts (already have affiliate-box placeholders — swap the `#` hrefs for your real Amazon Associates / Hostinger links)
- `about.html`, `disclosure.html`
- `style.css` — shared styles

## Deploy in 5 steps
1. Create a new repo on GitHub, e.g. `study-stack`.
2. Upload every file in this folder to the repo root (drag-and-drop on github.com works, or use GitHub Desktop since you've used it before).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment," set **Source: Deploy from a branch**, branch: `main`, folder: `/ (root)`. Save.
5. GitHub gives you a live URL like `https://yourusername.github.io/study-stack/` within a minute or two.

## Before you go live
- Replace the `href="#"` affiliate links in both post files with your real Amazon Associates and Hostinger links.
- Update the `<meta name="description">` tags if you change the niche angle.
- Add more posts by copying one of the `post-*.html` files as a template, then link it from `blog.html` and `index.html`.
- Pinterest pins should link to individual post URLs (not just the homepage) — that's what tells Pinterest's algorithm what each pin is about.

## Later, when you outgrow static HTML
This is deliberately framework-free so it deploys with zero build step. Once you're posting often, you may want a static site generator (Jekyll works natively with GitHub Pages) — but there's no need until you feel the friction.
