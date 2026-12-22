# Oshodin Godyes portfolio

A static website: one HTML page and its images, in `public/`. No build step.

## Look at it on your computer

Open `public/index.html` in a browser.

## Host it on Cloudflare

1. Cloudflare dashboard, then Workers & Pages, Create, Import a repository.
2. Pick this repository and the `main` branch.
3. Leave the build command empty. Deploy command: `npx wrangler deploy`.

Every push to `main` then updates the live site.
