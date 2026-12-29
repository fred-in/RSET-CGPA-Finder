# RSET CGPA Finder

A CGPA calculator and target planner for Rajagiri School of Engineering & Technology (Autonomous), built around the 2023 curriculum.

**Live site:** https://fred-in.github.io/RSET-CGPA-Finder/

> This is a planning tool. Check important results against official RSET records.

## Features

- **Calculate CGPA:** enter sessional and end-semester marks to get your SGPA, include previous semesters for an overall CGPA, and save a PDF.
- **CGPA Aimer:** set a target, adjust or lock subject marks with sliders, and print the plan.
- **Formula guide:** see mark weightage, credits, the grade scale and a worked example.
- **Grade preview:** try a percentage on the home screen to see its grade and grade points.

The module outlines shown for each subject are generic placeholders, not the official RSET syllabus.

## Branches

AD, CS, CU, EC, EE, IT, AE, ME and CE.

## How marks are counted

| Course type | Sessional | End-semester | Total |
| --- | --- | --- | --- |
| Theory / lab | 50 | 100 | 150 |
| Lab-integrated | 150 | 100 | 250 |

SGPA = sum of (credits × grade points) ÷ total credits

| Grade | S | A+ | A | B+ | B | C+ | C | D | P | F |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Minimum % | 90 | 85 | 80 | 75 | 70 | 65 | 60 | 55 | 50 | 0 |
| Points | 10 | 9 | 8.5 | 8 | 7.5 | 7 | 6.5 | 6 | 5.5 | 0 |

## Built with

HTML and JavaScript, Tailwind CSS, Lucide icons, Anime.js and Google Fonts. There is no build step and no server.

## Run locally

```bash
git clone https://github.com/fred-in/RSET-CGPA-Finder.git
cd RSET-CGPA-Finder
```

Open `index.html` in a browser. You need an internet connection, because the libraries and fonts load online.

## Deployment

Pushing to `main` deploys the site to GitHub Pages through `.github/workflows/static.yml`.

## Editing

Everything is in `index.html`. Branches are listed in `BRANCHES`, subjects and credits in `RSET_2023_CURRICULUM`, and grade boundaries in `GRADING_SCALE`.
