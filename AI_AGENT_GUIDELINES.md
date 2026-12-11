# AI Agent Guidelines for the `intake-tracker` Repository

## 1. General Principles
- **Minimal changes** – Prefer the smallest edit that fixes the issue or adds the requested feature. Use `edit_file` for single‑line or small‑snippet changes; use `write_file` only when creating new files or replacing large sections.
- **Read before you change** – List or search the repository to understand the codebase structure before making modifications.
- **Test after changes** – Run the project's tests or build (`run_command`) to verify that the change does not break existing functionality.
- **No secrets** – Never print, expose, or modify anything that looks like a secret, token, or password.

## 2. Working With This Repo
- The repo is a **static HTML/JS** application (no build step). All code lives in `index.html`.
- Key areas:
  - **Substance database** (`CATEGORY_COLORS`, `substanceDB`) – located near the top of `index.html`.
  - **LocalStorage migration** (`migrateStorage`, `useEntries`, `useSaveEntries`).
  - **App component** (`App` function) – initial state, entry handling, modal UI.
  - **UI rendering** – React components generate the timeline, add‑entry modal, and substance selector.
- When editing, keep the **CDN‑linked React, Tailwind, Babel** setup intact; do not remove or change the script src URLs unless absolutely necessary.

## 3. Common Patterns
- **State initialization** – Use `React.useState([])` for arrays, `React.useState("")` for strings, etc. Avoid passing a function reference to `useState` unless you intentionally want the function as the initial value.
- **Effect hooks** – `React.useEffect` runs after render. Clean up side‑effects (timers, event listeners) if needed.
- **Inline styles** – Tailwind utilities are used via the `className` attribute. Custom CSS (e.g., `.glass`, `.bg-dark`) is defined in a `<style>` block.
- **Lucide icons** – Icons are created via `lucide.createIcons()` after the DOM is ready (see the `ReactDOM.ready` call).

## 4. When Adding New Features
1. **Search** for existing similar code (e.g., search for "dosage", "modal", "localStorage") to reuse patterns.
2. **Edit the relevant section** with `edit_file`, keeping the change minimal.
3. **Verify** that the UI still renders (open `index.html` in a browser) and that any new functionality does not break existing entries list rendering.
4. **Run tests** if available (`npm test` or similar); if not, manually check the page for correctness.

## 5. Troubleshooting “Black Screen” / UI Not Showing
- The most common cause is `React.useState` receiving a non‑value (e.g., a function or `undefined`). Check that the initial state is an appropriate primitive or array.
- Ensure that any mapped iterable (e.g., `entries.map(...)`) receives an array; an empty array `[]` is the safe default.
- After fixing, reload the page (or run the dev server) to see the UI again.

## 6. Commands You May Need
- List files: `list_files`
- Read a file: `read_file`
- Search text: `search`
- Edit a snippet: `edit_file`
- Run tests/build: `run_command` (e.g., `npx serve .` or `npm run build` if a build script exists)

---

*Follow these guidelines to keep changes predictable, maintainable, and less likely to introduce regressions.*

## 7. Versioning
- Every pull request must increment the version number. Update the version comment at the top of `index.html` (e.g., `<!-- Version: 1.0.1 -->`) or any versioned storage key to reflect the change.