# Vishnuvardhan Reddy — Personal Portfolio Website

A clean, responsive personal portfolio built with **vanilla HTML, CSS, and JavaScript** — no frameworks, no build tools, just one file.

---

## Live Preview

🔗 **[vishnuportfolio-steel.vercel.app](https://vishnuportfolio-steel.vercel.app/)**

---

## Features

- **Animated star canvas** — subtle drifting stars in the background via Canvas API
- **Scroll reveal animations** — elements fade in as you scroll using IntersectionObserver
- **Active nav highlighting** — nav links automatically highlight the current section
- **Fully responsive** — mobile-friendly layout that collapses gracefully at 720px
- **Sections:** Hero · About · Skills · Projects · Education · Certifications · Contact
- **No dependencies** — only Google Fonts loaded externally

---

## Project Structure

```
portfolio/
└── index.html        # Entire site — HTML, CSS, and JS in one file
```

---

## Sections Overview

| Section | What's inside |
|---|---|
| **Hero** | Name, role tags, CTA buttons, key stats |
| **About** | Bio, quick-info cards (location, focus, availability) |
| **Skills** | 4-category tag board (Languages, ML/DL, GenAI, Tools) |
| **Projects** | 3 end-to-end project rows with tech stacks and GitHub links |
| **Education** | B.Tech details, CGPA, Quantum Fundamentals certification |
| **Contact** | Email, phone, LinkedIn, GitHub + contact form |

---

## Customisation Guide

### Update your details

All personal content is in `index.html`. Search for these placeholders and swap them out:

| What to change | Where to find it |
|---|---|
| Name & role | `<section id="hero">` — `.hero-name`, `.hero-role` |
| Bio paragraphs | `<section id="about">` — `.about-prose` |
| Skill tags | `<section id="skills">` — `.tags` divs |
| Projects | `<section id="projects">` — `.proj-row` blocks |
| GitHub links | `href` attributes on `.pl` anchor tags |
| Email / Phone | `<section id="contact">` — `.social-list` |
| LinkedIn / GitHub | `.social-item` anchor tags |

### Change the colour scheme

All colours are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --accent:   #CC5C2A;   /* primary orange — headings, highlights */
  --sage:     #5C7A5A;   /* green — ML/DL tags, second project */
  --indigo:   #4A5FA8;   /* blue — GenAI tags, third project */
  --rose:     #A84A5A;   /* rose — Tools tags */
  --bg:       #F5F0E8;   /* page background */
  --surface:  #FDFAF5;   /* card / section background */
  ...
}
```

Just update those hex values — everything else updates automatically.

### Add or remove projects

Copy one `.proj-row` block and update the number, title, description, tech tags, and GitHub link. Use `pr-o`, `pr-g`, or `pr-b` class on the row to set the left-border accent colour (orange / green / blue).

---

## Deployment

### GitHub Pages (free)

1. Push `index.html` to a repo named `vishnureddy1210.github.io`
2. Go to **Settings → Pages → Source → Deploy from branch → main**
3. Your site is live at `https://vishnureddy1210.github.io`

### Netlify (free, custom domain support)

1. Drag and drop the folder onto [netlify.com/drop](https://netlify.com/drop)
2. Done — live in seconds

### Vercel (free) ✅ Currently deployed

```bash
npm i -g vercel
vercel
```

Deployed at: **https://vishnuportfolio-steel.vercel.app/**

---

## Contact

**Raavipaati Vishnuvardhan Reddy**
- Email: visnuu2000@gmail.com
- LinkedIn: [linkedin.com/in/vishnureddy3343](https://linkedin.com/in/vishnureddy3343)
- GitHub: [github.com/vishnureddy1210](https://github.com/vishnureddy1210)
