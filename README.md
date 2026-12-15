# Asif Rahman Raj · Portfolio website

A personal portfolio website for Asif Rahman Raj, Product Designer (Dhaka, Bangladesh).

## What is in this folder

| File | What it is |
|------|------------|
| `index.html` | The whole website: text, design, animations and photos, all in one file. |
| `README.md` | This guide. |

There is nothing to install or build. Open `index.html` in a browser to see the site.

## Pages

The site is one file with several pages, switched by the address ending:

- `#home`: hero, about intro, services, featured projects
- `#about`: bio, skills, work experience, education
- `#works`: all projects with filters
- `#work-<project-id>`: one project's case study page
- `#playground`: draggable photo board
- `#contact`: contact note form, email, LinkedIn, Behance

## How to change the content

Almost all text lives in one block near the top of the `<script>` part of `index.html`.
Search for `EDIT YOUR CONTENT HERE`. It holds:

- name, email, phone, LinkedIn and Behance links
- services (the coloured tags on the homepage)
- projects (`projects: [...]`): each has an `id`, name `n`, short description `d`,
  label `date`, `tags`, card colour `c`, text colour `fg`, `featured`, and case-study fields
- skills, jobs, education, playground labels, menu items

A few texts are written directly in the HTML (for example the homepage tagline and the
About page paragraphs). Search for the exact words to find them.

Photos are stored inside the file as base64 data in the `IMG` object.

## Notes for an AI assistant working on this

- Keep it a single static file with no build step; it is hosted as-is.
- Fonts come from Google Fonts (Inter, DM Mono, Just Me Again Down Here).
- The big headings (name, FEATURED WORKS, LET'S TALK, CONTACT) are not a font: they are drawn
  as SVG strokes by the `GL` glyph table and the `fx()` function. Add a glyph to `GL` if a
  heading needs a new character.
- Elements with `data-fx` are drawn that way; `data-split` gives a letter-by-letter animation.
- Check both desktop (1440px wide) and mobile (390px wide) after changes, with no sideways scrolling.
- The contact form does not send anything yet; it lets the visitor copy the note or open their
  email app.

## Hosting

The site works on any free static host, for example GitHub Pages or Netlify:
upload `index.html` and the site is live.
