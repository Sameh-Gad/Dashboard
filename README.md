# Admin Dashboard Template

A responsive multi-page admin dashboard built with semantic HTML5 and SCSS compiled to CSS3. No CSS framework.

**Live demo:** [dashboard-five-henna-41.vercel.app](https://dashboard-five-henna-41.vercel.app/)

## Project Background

This project is based on an HTML/CSS project provided as part of an HTML and CSS course. I used the course project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 across a multi-page layout, with `nav`, `main` and `header` landmarks on every page
- A sidebar layout built with Flexbox and CSS Grid
- Reusable CSS components such as cards, progress bars, tables and forms
- A small set of hand-written utility classes
- Responsive design with media queries

## Sample data

Every person, client, project, file and course on these pages is fictional demo content. Qamar is an invented studio, the names are invented, and nothing here describes a real company, person or brand.

## Pages

| Page | File |
| --- | --- |
| Dashboard overview | `index.html` |
| Settings | `settings.html` |
| Profile | `profile.html` |
| Projects | `projects.html` |
| Courses | `courses.html` |
| Friends | `friends.html` |
| Files | `files.html` |
| Plans | `plans.html` |

## Highlights

- **Responsive layout:** a sidebar layout with Flexbox and CSS Grid widgets, and media queries for smaller screens.
- **Reusable widgets:** statistic cards, progress bars, tables, ticket statistics, news and task lists, and settings forms.
- **Utility classes:** a small hand-written helper stylesheet (`framework.css`) for spacing, colours and layout.
- **No build step to view:** open `index.html` to view the demo. Google Fonts is loaded from the web.

## Accessibility

- **Landmarks:** every page has `nav` for the sidebar, `main` for the content and `header` for the top bar, plus a skip link.
- **Keyboard:** a `:focus-visible` ring everywhere, the settings and profile switches stay in the tab order (visually hidden, not `display:none`), and the wide projects table is a focusable scroll region.
- **Forms:** the search field, the quick-draft fields, the close-message box and the social username fields all have accessible names.
- **Structure:** one `h1` per page, then `h2`/`h3` with no skipped levels; the sidebar brand is a link, not a heading above the `h1`.
- **Links:** project-team avatars are plain initials, not dead links, so there are no empty tab stops.

Known limitations, left alone on purpose: white text on the blue, orange and green chips is below AA, which is a palette decision rather than a bug.

## Tech stack

HTML5 · SCSS (variables, mixins, partials) compiled to CSS3 ( Flexbox, Grid, media queries) · Font Awesome · Google Fonts (Open Sans)

## Run locally

```bash
git clone https://github.com/Sameh-Gad/Dashboard.git
cd Dashboard
python3 -m http.server 5500
```

Then open http://localhost:5500.

## Project structure

```text
Dashboard/
├── *.html              # one file per page
├── css/
│   ├── all.min.css     # Font Awesome icons
│   ├── framework.css   # utility classes
│   └── master.css      # page and component styles
├── img/                # images
└── webfonts/           # Font Awesome font files
```

## Styles (SCSS)

Styles are authored in SCSS under `scss/` and compiled to `css/framework.css and css/master.css`, which is
committed so the page works as-is (including on GitHub Pages):

- `scss/_variables.scss` — design tokens (`$variables`, converted from the
  original CSS custom properties)
- `scss/_mixins.scss` — `below()` / `above()` breakpoint mixins and a
  `flex-center` mixin
- `scss/_framework.scss and _master.scss` — the styles, loaded with `@use`
- `scss/framework.scss and master.scss` — entry point

To rebuild after editing the SCSS:

```bash
npm install
npm run build
```
