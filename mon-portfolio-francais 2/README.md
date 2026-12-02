# Mon portfolio de français — Linda Cui

A responsive, one-page French ePortfolio starter built with HTML, CSS, and vanilla JavaScript.

## Open in VS Code

1. Download and unzip this project.
2. Open VS Code and choose **File → Open Folder…**.
3. Select the `mon-portfolio-francais` folder.
4. Install the **Live Server** extension by Ritwick Dey (optional but recommended).
5. Right-click `index.html` and choose **Open with Live Server**.

## Add your own landing-page photo

1. In VS Code's Explorer (the file panel on the left), find the project folder.
2. Create a folder named exactly `images` (all lowercase) if it is not already there.
3. Copy your photo into that `images` folder.
4. Rename the photo exactly `landing-page.jpg`.
5. Save it, then refresh the browser preview. Live Server usually refreshes automatically.

The project is already set up to look for `images/landing-page.jpg`. If that file is not there yet, the original online Eiffel Tower photo remains as a fallback.

**If your photo is a PNG or WebP:** either convert it to JPG and name it `landing-page.jpg`, or change `url("images/landing-page.jpg")` in the `.hero-image` rule in `styles.css` to the correct filename, for example `url("images/my-photo.png")`.

For best results, use a landscape photo with a reasonably high resolution (around 1800–2400 pixels wide). The text sits on the right on desktop, so choose a photo with some visual breathing room on that side. On mobile, the image is cropped differently.

## Edit your content

- Edit the introduction in the `À propos` section in `index.html`.
- Replace bracketed text such as `[Titre du premier vlog]` with your own titles and descriptions.
- Replace each `href="#"` on a video/article link with its real URL.
- The **Réflexion finale** section is near the bottom of `index.html`, immediately before the contact/footer area. Replace its prompts with your concluding reflection.

## Embed a YouTube video

Replace a `.media-placeholder` block with:

```html
<div class="video-frame">
  <iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Titre de la vidéo"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
</div>
```

Then add this CSS to `styles.css`:

```css
.video-frame { aspect-ratio: 16 / 9; overflow: hidden; }
.video-frame iframe { width: 100%; height: 100%; border: 0; }
```

For a YouTube URL like `https://www.youtube.com/watch?v=abc123`, use `https://www.youtube.com/embed/abc123` as the iframe `src`.

## Contact email

Replace `YOUR_EMAIL@example.com` in `index.html` with the email address you want visitors to use.

## Navigation buttons

The top navigation now uses three matching pill-shaped buttons: **À propos**, **Portfolio**, and **Contact**. The separate contact button has been removed to avoid duplication.

## Publish

This is a static website. You can publish it with GitHub Pages, Netlify, or another static hosting provider. Before publishing, replace all bracketed placeholders, add your real links/videos and photo, and test the mobile layout.
