# Changelog

All notable changes are written here. This project follows [semantic versioning](https://semver.org). Before 1.0, a minor version can change how
things are drawn.

## Unreleased

- The README in Turkish.

## 0.1.0 (2026-12-26)

The first public version.

- Stories in JSON become SVG pages, with balloons, camera and layout chosen for you. The same JSON always gives the same page.
- 12 art styles, 5 page formats, 30 scenes, 28 species, 82 expressions, 91 poses and 36 presets.
- `classic` and `manga` have profiles, jointed hands, light that follows the time of day, and animal faces of their own.
- `render`, `renderPortrait` and `renderScene` give SVG. `compose`, `portrait`, `scene` and `layer` give steps that any platform can draw.
- `validate` explains mistakes with a suggestion. `review` gives advice like an editor.
- `defineStyle` and `definePose` add your own.
- `<tirinha-comic>` for web pages, a command line, TypeScript types, a JSON Schema and a guide for language models.
