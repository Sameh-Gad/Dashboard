# Admin Dashboard Template

A responsive multi-page admin dashboard built with semantic HTML5 and pure CSS3. No framework, no build step.

**Live demo:** [dashboard-five-henna-41.vercel.app](https://dashboard-five-henna-41.vercel.app/)

## Project Background

This project is based on the original HTML/CSS project provided by Elzero Web School as part of the course. I used the instructor's project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 across a multi-page layout, with `nav`, `main` and `header` landmarks on every page
- A sidebar layout built with Flexbox and CSS Grid
- Reusable CSS components such as cards, progress bars, tables and forms
- A small set of hand-written utility classes
- Responsive design with media queries

## Screenshots

![Dashboard overview](https://github.com/user-attachments/assets/28d35621-bd67-47a0-b9c0-a1cb8a68f644)

![Projects page](https://github.com/user-attachments/assets/ff9466ff-5a17-4fe3-aa75-c1d6c7c66683)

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
- **Small and dependency free:** open `index.html` and it works.

## Accessibility

Checked with axe-core on all eight pages, plus a keyboard-only pass and a screen-size pass at 375 / 768 / 1024 px.

- **Landmarks:** every page has `nav` for the sidebar, `main` for the content and `header` for the top bar.
- **Keyboard:** a `:focus-visible` ring everywhere, the settings and profile switches stay in the tab order (visually hidden, not `display:none`), and the wide projects table is a focusable scroll region.
- **Forms:** the search field, the quick-draft fields, the close-message box and the social username fields all have accessible names.
- **Structure:** one `h1` per page, then `h2`/`h3` with no skipped levels; the sidebar brand is no longer a heading above the `h1`.
- **Links:** the 33 empty project-team links that went nowhere were removed, which also removed 33 dead tab stops.

Known limitations, left alone on purpose: white text on the blue, orange and green chips is below AA, which is a palette decision rather than a bug.

## Tech stack

HTML5 · CSS3 (custom properties, Flexbox, Grid, media queries) · Font Awesome · Google Fonts (Open Sans)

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
