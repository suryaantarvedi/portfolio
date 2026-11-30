# My Portfolio (retro terminal style)

A Next.js portfolio. **You only edit two things:**

1. `data/content.ts` – all your text, links, projects, experience, skills
2. `public/` – your photo, project images and resume PDF

You never need to touch `app/page.tsx` or `styles/globals.css` (the design).

---

## 1. Run it on your computer

1. Install **Node.js** (LTS version) from https://nodejs.org
2. Open a terminal in this folder and run:

```bash
npm install
npm run dev
```

3. Open http://localhost:3000 – every time you save a file the page updates.

## 2. Make it yours (checklist)

Open `data/content.ts`. Every line you should change is marked with `✏️`.

- [ ] Name, headline, intro text, email, location
- [ ] About paragraphs and the 3 focus cards
- [ ] Social links (leave `""` to hide one)
- [ ] Stats bar (3 numbers)
- [ ] Projects (add / remove blocks)
- [ ] Experience & education timeline
- [ ] Skills + terminal commands
- [ ] Contact text + Formspree ID (see below)
- [ ] Footer banner (make yours at https://patorjk.com/software/taag/ → font **ANSI Shadow**)
- [ ] Browser tab title / link preview info (`meta` at the top)

### Images (put files in `public/images/`)

| Replace this file | With |
|---|---|
| `public/images/hero-portrait.jpg` | your photo (square works best) |
| `public/images/project-1.png` … `project-5.png` | screenshots of your projects (landscape works best) |
| `public/Your-Resume.pdf` | your resume (then update `resume.file` in content.ts) |
| `public/icon.svg`, `icon-light-32x32.png`, `icon-dark-32x32.png`, `apple-icon.png` | your favicon |

If you rename an image, update its path in `data/content.ts` (e.g. `"/images/my-photo.jpg"`).

### Contact form (optional)
1. Create a free form at https://formspree.io
2. Copy the form ID (the part after `/f/`) into `contact.formspreeId`.
Until you do, the form will show "TRANSMISSION FAILED" when submitted.

### Page-view counter
The homepage shows a shared visit count using the stable identifier in `pageViewCounter.host`. Keep it unchanged across deployments to preserve the same total; changing it starts a new counter.

## 3. Publish it

**Easiest – Vercel (free):** push this folder to a GitHub repo → https://vercel.com → *Add New Project* → pick the repo → Deploy.

**GitHub Pages / any static host:** run `npm run build`. The finished site is created in the `out/` folder; upload that folder's contents. For a custom domain on GitHub Pages, add a file `public/CNAME` containing only your domain name.

---

## What is in this project

```
data/content.ts      <- YOUR CONTENT (edit this)
public/              <- images, resume, favicon (replace these)
app/page.tsx         <- page layout (don't need to edit)
app/layout.tsx       <- fonts + tab title (reads from content.ts)
components/          <- social icons
styles/globals.css   <- all the design/colours/animations (don't need to edit)
```

## Tips
- Colours: open `styles/globals.css` and look near the top for `--accent-retro` (the orange). Change it there to re-colour the whole site.
- Keep commas and quotes exactly as they are in `content.ts`. If the page shows an error, you most likely deleted a `,` `"` or `}`.
