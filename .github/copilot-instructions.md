# Project Guidelines

## Architecture

- This repository is a static GitHub Pages portfolio site with no framework or build system.
- Main files:
  - `index.html`: source of truth for rendered website content
  - `styles.css`: global styling and color system
  - `images/`: static assets
  - `app-ads.txt`: AdSense declaration file
- Keep the project lightweight; do not introduce bundlers, frameworks, or JavaScript tooling unless explicitly requested.

## Code Style

- Use semantic HTML structure (`header`, `nav`, `main`, `section`, `footer`) and maintain clear heading hierarchy.
- Keep navigation anchors aligned with section IDs (for example, `href="#skills"` maps to `<section id="skills">`).
- Keep CSS centralized in `styles.css`; avoid inline styles unless there is a task-specific reason.
- Preserve the established dark palette in `styles.css` unless redesign is requested.

## Build And Test

- There is no build or test pipeline in this repository.
- Validate changes by loading `index.html` in a browser and checking desktop and mobile layouts.
- For content or styling edits, verify links, section navigation, and visual contrast.

## Conventions

- Keep CV/profile facts synchronized between `index.html` and `README.md` when either is edited.
- Use relative paths for local assets and links.
- Do not remove or alter personal contact details or `app-ads.txt` content unless the task explicitly requests it.

## References

- See `README.md` for profile content details; link to it rather than duplicating long-form text in instructions.
