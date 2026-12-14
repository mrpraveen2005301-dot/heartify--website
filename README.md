# Heartify website

A mobile-friendly, static first version of Heartify.

## Run locally
Open `index.html` in a modern browser. No build tools are required.

## Features in this version
- Seven surprise types: birthday, love letter, anniversary, proposal, photo puzzle, photo/video, personalized song lyrics.
- Personalization with recipient/sender names, message, date and theme.
- Local image/video preview.
- Interactive proposal and reveal interactions.
- Download a standalone HTML surprise page and copy its message.

## Important limitations
- This is a front-end prototype. It does not have user accounts, cloud storage, a database, or a live public-link service.
- Uploaded media stays in the browser while creating the preview. The downloaded surprise page embeds selected media in the HTML file.
- Personalized song currently creates custom lyrics and a prompt-style concept; it does not synthesize audio.
- For public shareable URLs, deploy the site and add a backend/database or connect a hosting/storage service.

## Publish
You can deploy this static site to Netlify, Cloudflare Pages, or GitHub Pages by uploading the `index.html` file (or the project folder). The generated surprise HTML can also be uploaded separately to a static host to get its own public URL.
