# Floorplan Interior Design Studio: one-page site (draft)

Plain HTML/CSS/JS, no build step. Open `index.html`, or serve the folder (`npx serve .`).
Generated from `../_build` (`node build.mjs ./clients-11-20.mjs`). Edit content in `_build/clients-11-20.mjs` and rebuild, or edit this folder by hand once the generator is retired.

## Confirm with the client
- [ ] PHONE: Google shows 097314 72695, Instagram uses 77600 99824. Which is the main number and which takes WhatsApp?
- [ ] Upgrade lead: Instagram only today. Ask for their Instagram project photos
- [ ] Ar. Apar Aggarwal named on the site: OK?
- [ ] Hours: daily ~10 AM–8:30 PM (per brief)
- [ ] Rating 4.5★: only two plain quotes in the brief. Add a third once picked
- [ ] Areas served (inferred)

## Before going live
- [ ] Replace the placeholder photos in `assets/img/` with 6–10 of the client's own project photos (their Google listing already has some). Keep the file names, or update `_build/clients.mjs`.
- [ ] Delete every element marked `data-remove-before-launch` (the preview strip at the top and the "Draft: sample photos" note in Work).
- [ ] Update `CREDITS.md` once the stock photos are gone.
- [ ] Set the real domain in `<link rel="canonical">`, the `og:` tags and the JSON-LD `url` (currently `https://floorplan-interior-studio.pages.dev/`).
- [ ] Optional: add a Web3Forms key in `assets/js/site-config.js` if the client also wants enquiries by email (the form currently opens WhatsApp with the details filled in).

## After launch
- [ ] Add the site link to the client's Google Business Profile.
