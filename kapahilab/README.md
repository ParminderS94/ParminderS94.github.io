# Kapahi Lab website

A static site: open `index.html` in a browser, or host the whole folder on GitHub Pages, Netlify or a Stanford web space. No build step.

## Add a lab member or their photo
1. Put the photo in `images/people/` (square crop works best, e.g. `parminder-singh.jpg`).
2. In `data/people.js`, set `photo: "images/people/parminder-singh.jpg"` on that person. Add new people by copying a line. Use `group: "alumni"` to move someone to the Alumni list.

## Add Lab Life photos
1. Put the photo in `images/lab-life/`.
2. Add a line at the top of the list in `data/gallery.js`:
   `{ src: "images/lab-life/2026-12-holiday-party.jpg", caption: "Holiday party", date: "2026-12" },`

Clicking a photo opens it full size; arrow keys move between photos.

## Edit text
Research, PI bio, publications and the join-us section are in `index.html`. Publications are the `pubs` list near the bottom of that file.
