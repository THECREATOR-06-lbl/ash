# Olive & Ash — Landing Page

A single self-contained landing page. No build tools, no dependencies.

## Files

- `index.html` — the entire site (HTML, CSS, and JS in one file)
- `images/` — put your photos here

## How to edit content

Open `index.html` in any text editor and find the `CONFIG` object near the
top of the `<script>` tag (search for `const CONFIG`). Everything on the
page — nav links, hero text, the menu, hours, gallery, and the reservation
form's copy — is a field in that object. Change a value, save the file,
and refresh your browser.

Nothing below the line that says `RENDER (do not edit)` needs to change.

## Adding your photos (7 image slots)

There's 1 hero image + 6 gallery slots. To add a photo:

1. Drop the image file into the `images/` folder (e.g. `images/hero.jpg`,
   `images/gallery-1.jpg`).
2. In `CONFIG`, set the matching field to that path:
   - `heroImage: "images/hero.jpg"`
   - `gallery.items[0].image: "images/gallery-1.jpg"`, and so on.
3. Leave a slot's `image` value as `""` and the page shows a labeled
   placeholder box instead of a broken image, so you always know what's
   still missing.

Suggested sizes: hero ~1600×1000px, gallery images ~500×500px (square).

## The reservation form

The form currently only shows a "thank you" message locally — **it does
not send the booking anywhere yet.** To make it functional, pick one:

- **Simplest:** point the form at a service like Formspree or Getform
  (no backend needed — you paste in an endpoint URL).
- **Booking platform:** embed or link to Resy, OpenTable, or Tock instead
  of using this form at all.
- **Custom:** wire the `fetch()` call in the submit handler to your own
  backend or email API.

## Putting it on GitHub

1. Create a new repo and upload this whole folder (`index.html`, `images/`,
   this README).
2. Edit `CONFIG` directly in GitHub's web editor if you don't want to work
   locally — commit the change and you're done.
3. Turn on **GitHub Pages** in the repo's Settings → Pages, pointing at
   the `main` branch, to get a free live URL.
