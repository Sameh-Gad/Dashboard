# Admin Dashboard Template

A responsive multi-page admin dashboard built with semantic HTML5 and pure CSS3. No framework, no build step.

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

## Credits

Built as part of my frontend learning journey, following the dashboard exercise from [Elzero Web School](https://elzero.org/). The markup and styling are my own implementation.
