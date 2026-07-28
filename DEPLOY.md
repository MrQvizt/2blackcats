# Deploying the Two Black Cats Comedy site to Vercel

This is a plain static site — `index.html`, `styles.css`, `scripts.js`. There is no
build step and no framework. All images are currently served from
`raw.githubusercontent.com`, so the three source files above are the only assets
Vercel actually needs to serve.

`vercel.json` pins the static configuration (clean URLs, no trailing slash, and
no-cache headers on the CSS/JS so edits show up immediately).

## Option 1 — Import the Git repo (recommended)

1. Go to <https://vercel.com/new>.
2. Import `MrQvizt/2blackcats`.
3. Leave every build setting empty:
   - Framework Preset: **Other**
   - Build Command: *(blank)*
   - Output Directory: *(blank)*
   - Install Command: *(blank)*
4. Deploy.

Vercel then rebuilds automatically on every push, and each pull request gets its
own preview URL.

## Option 2 — Deploy from a terminal

```sh
npm i -g vercel
vercel login
vercel --prod
```

Run this from the repository root. The first run creates the project and writes
`.vercel/project.json` locally.

## Note on the images

Image URLs point at the `main` branch on GitHub rather than at files served by
Vercel, even though the same images are committed here. That works, but it means
the site depends on GitHub being reachable and it forfeits Vercel's CDN and image
caching. Switching the URLs to root-relative paths (`/Broulesque.png` instead of
`https://raw.githubusercontent.com/.../Broulesque.png`) would serve them from the
deployment itself. That change is not part of this commit.
