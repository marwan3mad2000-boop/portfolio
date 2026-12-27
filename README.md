# Marwan Emad — Portfolio

Personal portfolio site: dark theme with orange accents, animated intro, services, three featured projects and a contact section.

## Run it

It's a static site — no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Live on GitHub Pages: **https://marwan3mad2000-boop.github.io/portfolio/**
Pages serves `main` from the repo root, so a push is a deploy.

## Featured projects

The three cards in `#projects` are full-stack systems, each with its own repo:

| Card | Repo | Stack |
| --- | --- | --- |
| نظام حضور وغياب مدرسة | [school-attendance-system](https://github.com/marwan3mad2000-boop/school-attendance-system) | React + Express + SQLite |
| نظام أوردرات مطعم | [restaurant-ordering](https://github.com/marwan3mad2000-boop/restaurant-ordering) | React + Express + SQLite |
| نظام حجز مواعيد عيادة | [clinic-booking](https://github.com/marwan3mad2000-boop/clinic-booking) | React + Express + SQLite |

Card screenshots live in `assets/projects/<project>/` — cropped to 16:10 from the originals in each project's `screenshots/` folder. To swap one, replace the file with another 1200×750 JPEG and keep the same name.

Card copy is Egyptian Arabic and the blocks are `dir="rtl"`; the rest of the page stays English. The Arabic headings use the Cairo webfont.

## Structure

```
index.html      all content and sections
style.css       theme, layout, animations, project cards
script.js       intro overlay, mouse glow, scroll reveals
assets/         photos, embedded photo fallback, project screenshots
```

## Still to fill in

1. **CV** — the Download CV button was removed because `cv.pdf` isn't in the repo. Add the file and the button back if you want it.
2. **LinkedIn** — there's no LinkedIn link; add one to the contact grid if you make a profile.
3. **Live demos** — the projects link to GitHub only. If any of them gets hosted (Railway, Render, Fly), add a second link on its card.

GitHub and WhatsApp buttons are wired to the real accounts, and the email is `marwan3mad2000@gmail.com`.
