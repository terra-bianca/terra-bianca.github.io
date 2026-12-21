# Terra Bianca

Concept landing page for a fictional pottery school in Paphos. Static site, no build step.

## Deploy on GitHub Pages
1. Create a repository and upload the contents of this folder to the root.
2. Settings > Pages > Deploy from a branch > main / root.
3. After the first deploy, replace the `og:image` value in `index.html` with the full address, for example `https://USERNAME.github.io/REPO/img/og.jpg`.

## Notes
- The booking form is front-end only. For real requests connect a form service (Formspree, Basin) and set it as the form action. The hidden field `website` is a spam trap: reject the message if it is filled.
- GitHub Pages cannot set HTTP headers. A Content-Security-Policy is set through a meta tag. On Netlify or Cloudflare Pages use the `_headers` file from the `_headers.example` file.
- Photos are AI generated. People, prices and addresses are fictional.
