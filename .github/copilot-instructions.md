# Copilot instructions

## Project shape

- `index.html` is the complete app: semantic markup, CSS, quiz data, and JavaScript are all in one self-contained file.
- It runs directly in a browser from disk. There is no package manifest, framework, server, build step, or external runtime dependency; keep it that way unless the project scope changes.

## Architecture and conventions

- The `questions` array is the source of quiz content. Each entry has a prompt, four answer strings, a zero-based `correct` index, and an explanatory `fact`.
- Quiz state (`current`, `score`, and `locked`) is managed in the page script. `renderQuestion`, `chooseAnswer`, `showResults`, and `restart` handle the UI transitions; when replacing `questionArea` markup, refresh references to its child elements.
- The initial progress markup is in the HTML, while later progress and score updates come from JavaScript. If the question count changes, keep the initial progress labels and `aria-valuemax` in sync with `questions.length`.
- Theme colors and the hex background are CSS custom properties in `:root` and `:root[data-theme="dark"]`. Preserve both themes when changing visual styles; honor the existing reduced-motion and focus-visible rules.
- Use native buttons for quiz actions and keep progress and feedback accessible through the existing ARIA labels and live regions.

## Build, test, and lint

- There are no build, test, or lint commands configured in this project.
- To run the app, open `index.html` directly in a browser.
- For a focused manual smoke test, answer one question incorrectly and another correctly; verify feedback, score and progress updates, then complete the quiz and use Play Again to confirm the reset.
