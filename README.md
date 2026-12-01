# Admin Dashboard Template

A responsive multi-page admin dashboard built with semantic HTML5 and pure CSS3. No framework, no build step.

**Live demo:** [dashboard-five-henna-41.vercel.app](https://dashboard-five-henna-41.vercel.app/)

## Project Background

This is a course-based learning project built by following HTML and CSS lessons from Elzero Web School.

The project follows the course material and was completed as part of my practical learning journey. It helped me practice HTML structure, CSS styling, responsive layouts, and frontend fundamentals.

The design is based on the course instructor's project, and I modified it myself. The original design is not mine.

This repository is presented as a learning exercise, not as an original design project.

### What I practiced

- Semantic HTML5 across a multi-page layout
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
