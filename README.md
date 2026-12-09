# HTML Learning Hub

A practical, beginner-friendly HTML curriculum with focused lessons, practice prompts, working examples, and six mini projects. This repository is designed to be explored locally and published as a static website.

![HTML Learning Hub](assets/images/preview.svg)

## What is included

- **12 focused lessons** — from document structure to accessibility and best practices.
- **24 practice prompts** — independent tasks with clear acceptance checklists.
- **6 mini projects** — complete starter pages you can inspect, edit, and extend.
- **Responsive learning dashboard** — mobile navigation, accessible structure, and a saved light/dark theme.
- **No build tools required** — plain HTML, CSS, and JavaScript.

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Open any lesson in `lessons/`.
4. Create your solutions in `practice/solutions/` (one file per task).
5. Customize a mini project in `projects/`.

```bash
git clone https://github.com/maryam-rz/html-learning-hub.git
cd html-learning-hub
```

## Repository map

```text
html-learning-hub/
├── index.html
├── lessons/                 # 12 guided HTML lessons
├── practice/
│   ├── README.md            # 24 practice prompts
│   └── solutions/           # your own attempts
├── examples/                # small, focused code examples
├── projects/                # 6 runnable mini projects
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   └── images/preview.svg
├── .github/workflows/       # GitHub Pages deployment
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE
```

## Learning workflow

1. Read a lesson and type the example yourself.
2. Change one thing at a time and observe the result.
3. Complete the related practice prompt without copying.
4. Build the matching project.
5. Review semantic structure, keyboard access, and responsive behavior.
6. Commit your work with a clear message.

## Publishing with GitHub Pages

This repository includes `.github/workflows/pages.yml`. In GitHub, open **Settings → Pages** and confirm that the source is **GitHub Actions**. Pushes to `main` will trigger deployment. The first deployment may take a few minutes.

## Quality checks

Before submitting changes:

- Open the home page and all changed lesson/project pages in a browser.
- Check narrow and wide screen layouts.
- Navigate with the keyboard.
- Confirm every internal link points to an existing file.
- Use meaningful `alt` text for informative images.
- Keep headings in a logical order and associate every form control with a label.

## Roadmap

- [x] Core HTML learning structure
- [x] 12 guided lesson pages
- [x] 24 practice prompts
- [x] 6 mini project examples
- [x] Responsive home page and theme toggle
- [x] GitHub Pages workflow
- [ ] Add your own completed solutions and screenshots
- [ ] Expand each project with your own CSS and JavaScript

## License

Released under the MIT License. See [LICENSE](LICENSE).

---

**Learn with intention. Practice with patience. Build with care.**
