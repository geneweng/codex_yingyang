# Codex Ying-Yang

A minimal, single-page experience that renders an animated yin-yang symbol using pure HTML, CSS, and a hint of JavaScript. The page showcases layered gradients, accessible motion controls, and a customizable rotation speed slider.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/geneweng/codex_yingyang.git
   cd codex_yingyang
   ```
2. Serve the page with any static HTTP server. Examples:
   ```bash
   python3 -m http.server
   # or
   npx serve
   ```
3. Visit http://localhost:8000/ (or the port your server reports) to view the animation.

## Project Structure

- `index.html` – Landing page containing markup, styles, and the speed-control script.
- `AGENTS.md` – Repository guidelines for future contributors and agent personas.

## Development Notes

- The rotation speed is driven by the CSS variable `--spin-duration`, updated via a slider input.
- Motion respects the `prefers-reduced-motion` media query and disables animations for users who opt out.
- Customize the color palette by editing the root radial gradient and control accents inside `index.html`.

## Contributing

Follow the practices outlined in `AGENTS.md`: format code before committing, prefer Conventional Commits (e.g., `feat: add slider control`), and include screenshots or GIFs when UI changes are made.
