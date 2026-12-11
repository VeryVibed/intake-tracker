# AI Rules – Pull Request Naming

## Rule: PR titles must be short and directly relevant to the changes they introduce.

### Why?
- A concise, descriptive title lets reviewers, maintainers, and automated tools understand the purpose of the PR at a glance.
- Short titles improve searchability and make changelog generation easier.
- A clear title reduces back‑and‑forth commentary about "what was this again?".

### Requirement
1. **Maximum length:** 50 characters (including spaces).  
2. **Imperative mood:** Use the base form of the verb (e.g., "Add", "Fix", "Refactor", "Update", "Remove").  
3. **Relevance:** The title must explicitly mention the affected area or feature (scope) when it is not obvious from the verb.  
4. **No generic words:** Avoid "Changes", "Updates", "Misc", "WIP" without additional context.  
5. **Issue linkage (optional but encouraged):** Reference the related issue number in the PR body or, if the platform supports it, prefix the title with `Closes #<issue>` or `Fixes #<issue>`.

### Format (recommended)
```
<type>(<scope>): <subject>
```
- **`<type>`**: one of `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- **`<scope>`** (optional): the component, module, or file affected (e.g., `tailwind`, `auth`, `calculator`).
- **`<subject>`**: a short phrase describing the change, written in the imperative mood.

**Examples**
| Good | Why it passes |
|------|----------------|
| `feat(tailwind): enable JIT mode` | 31 chars, imperative, scope and type clear. |
| `fix(nicotine): correct dosage calculation` | 32 chars, fixes a bug, scope included. |
| `refactor(glass): simplify modal styling` | 28 chars, descriptive, no vague terms. |
| `docs(readme): add contribution guidelines` | 30 chars, type and scope explicit. |
| `fix: resolve black‑screen issue` | 24 chars, type only (scope omitted because it's obvious). |

| Bad | Why it fails |
|-----|---------------|
| `Changes to UI` | Too vague, exceeds intent of "short & relevant". |
| `Update Tailwind config for JIT mode` | Lacks type prefix; could be `feat` or `fix`. |
| `WIP: add new dosage form` | "WIP" is not a descriptive verb; use a draft PR or add scope. |
| `Fix crash` | Missing scope; reviewer cannot tell where the fix applies. |
| `Add button` | No type, no scope, and extremely generic. |

### Enforcement (suggested)
- **Pre‑commit hook** or CI check that fails if the PR title exceeds 50 characters or does not match the pattern `<type>(<scope>): <subject>` (when the team adopts Conventional Commits).
- **GitHub template** (`PULL_REQUEST_TEMPLATE.md`) that prompts the author to fill in the title following the rule.
- **Automated labeler** that tags PRs with `needs‑title‑fix` if the title does not comply.

### How to apply to this repo
1. When opening a PR, replace the auto‑generated title with one that follows the format above.  
2. Keep the title under 50 characters.  
3. If the PR fixes an issue, add `Closes #<number>` (or the appropriate keyword) at the end of the title or in the body.  
4. Ensure the body contains a brief explanation of the changes (see the "Change Description" section below).

--- 

## Change Description (AI Agent Guidelines)

When adding or modifying code, follow these guiding principles so that pull requests remain clear, minimal, and safe.

### 1. Minimal changes
- Prefer the smallest edit that fixes the issue or adds the requested feature. Use `edit_file` for single‑line or small‑snippet changes; use `write_file` only when creating new files or replacing large sections.

### 2. Read before you change
- List or search the repository to understand the codebase structure before making modifications. Use `list_files`, `read_file`, or `search` to locate relevant code.

### 3. Test after changes
- Run the project's tests or build (`run_command`) to verify that the change does not break existing functionality. For this repo the app is a static HTML/JS page; open `index.html` in a browser to confirm the UI renders correctly.

### 4. No secrets
- Never print, expose, or modify anything that looks like a secret, token, or password.

### 5. Working With This Repo
- The repo is a **static HTML/JS** application (no build step). All code lives in `index.html`.
- Key areas:
  - **Substance database** (`CATEGORY_COLORS`, `substanceDB`) – located near the top of `index.html`.
  - **LocalStorage migration** (`migrateStorage`, `useEntries`, `useSaveEntries`).
  - **App component** (`App` function) – initial state, entry handling, modal UI.
  - **UI rendering** – React components generate the timeline, add‑entry modal, and substance selector.
- When editing, keep the **CDN‑linked React, Tailwind, Babel** setup intact; do not remove or change the script src URLs unless absolutely necessary.

### 6. Common Patterns
- **State initialization** – Use `React.useState([])` for arrays, `React.useState("")` for strings, etc. Avoid passing a function reference to `useState` unless you intentionally want the function as the initial value.
- **Effect hooks** – `React.useEffect` runs after render. Clean up side‑effects (timers, event listeners) if needed.
- **Inline styles** – Tailwind utilities are used via the `className` attribute. Custom CSS (e.g., `.glass`, `.bg-dark`) is defined in a `<style>` block.
- **Lucide icons** – Icons are created via `lucide.createIcons()` after the DOM is ready (see the `ReactDOM.ready` call).

### 7. When Adding New Features
1. **Search** for existing similar code (e.g., search for "dosage", "modal", "localStorage") to reuse patterns.
2. **Edit the relevant section** with `edit_file`, keeping the change minimal.
3. **Verify** that the UI still renders (open `index.html` in a browser) and that any new functionality does not break existing entries‑list rendering.
4. **Run tests** if available (`npm test` or similar); if not, manually check the page for correctness.

### 8. Troubleshooting “Black Screen” / UI Not Showing
- The most common cause is `React.useState` receiving a non‑value (e.g., a function or `undefined`). Check that the initial state is an appropriate primitive or array.
- Ensure that any mapped iterable (e.g., `entries.map(...)`) receives an array; an empty array `[]` is the safe default.
- After fixing, reload the page (or run the dev server) to see the UI again.

### 9. Commands You May Need
- List files: `list_files`
- Read a file: `read_file`
- Search text: `search`
- Edit a snippet: `edit_file`
- Run tests/build: `run_command` (e.g., `npx serve .` or `npm run build` if a build script exists)

### 10. Versioning
- Every pull request must increment the version number. Update the version comment at the top of `index.html` (e.g., `<!-- Version: 1.0.1 -->`) or any versioned storage key to reflect the change.

--- 

*These rules and guidelines work together to keep the repository history clean, searchable, and easy to maintain.*