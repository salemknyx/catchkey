# CatchKey

**Speak your answers. Review your form.**

The marketing site for [CatchKey](https://catch-key.com). CatchKey is a private voice-to-form app for Android. You pick your questions and talk through the answers in English or Spanish. CatchKey fills them in on your phone, and you review the result and export it to Word.

## Features

- **Bilingual:** English and Spanish, switched from the header. The choice is kept in the URL (`?lang=es`), so it survives a reload and you can share it.
- **Responsive:** has a mobile navigation menu that you can use with a keyboard and a screen reader.
- **Sections:** Hero with a live form demo, How it works, Privacy, Teams, FAQ and a final call to action.
- **No client framework:** the page is one static HTML file with inline CSS and JavaScript.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router) is used for hosting and routing
- The landing page is at `public/index.html`, and `/` serves it through a rewrite in `next.config.mjs`
- Deployed on [Vercel](https://vercel.com)

## Project structure

```
public/
  index.html      # The landing page (markup, styles, EN/ES copy, scripts)
  icon.svg        # Favicon and app icons
app/
  layout.tsx      # Root layout and metadata
  globals.css
next.config.mjs   # Rewrites "/" to "/index.html"
```

## Getting started

Requires Node.js 20+ and [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). To see the Spanish version, go to [http://localhost:3000/?lang=es](http://localhost:3000/?lang=es).

## Editing content

The page text for both languages is in `public/index.html`. When you change English copy, update the Spanish version too so the two stay the same.

## Deployment

Pushing to `main` deploys to production on Vercel. Other branches get preview deployments.

## License

Released under the [MIT License](./LICENSE).
