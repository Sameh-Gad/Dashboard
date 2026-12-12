# Admin Dashboard Template

A responsive multi-page admin dashboard built with semantic HTML5 and pure CSS3. No framework, no build step.

**Live demo:** [dashboard-five-henna-41.vercel.app](https://dashboard-five-henna-41.vercel.app/)

## Project Background

This project is based on an HTML/CSS project provided as part of an HTML and CSS course. I used the course project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 across a multi-page layout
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
- **No build step:** open `index.html` to view the demo. Google Fonts is loaded from the web.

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
