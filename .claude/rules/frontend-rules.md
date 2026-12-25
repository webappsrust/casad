# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never make JavaScript necessary for basic workflows; use server-rendered HTML and progressive enhancement.
- Never add inline CSS, inline scripts, inline event handlers, or page-specific lookalikes of shared components.
- Never authorize through hidden controls or render untrusted HTML/Markdown without the specified sanitization.
- Never force `/server/*` card layouts onto the homepage/tool or other page classes.

## CRITICAL - ALWAYS DO

- Model undefined UI details on the closest named AI.md pattern and existing project page; ask only unresolved product questions.
- Use mobile-first responsive layouts, accessible semantic HTML, keyboard support, WCAG AA contrast, themes, and project translation keys.
- Pair user-facing API functionality with an authorized server-rendered page; use native GET/POST forms that work without JavaScript.
- Apply the single in-flight form guard: identical submissions during processing receive the same response; no hidden `submit_id` is used.

## Key rules summary

- The homepage may be the tool itself and render its form/results directly. `/server/*` pages use the public page shell.
- Reuse shared search/results/pagination/stats/tags/progress components and the common CSS/component system.
- POST/GET forms submit once; `app.js` supplies the current accessible busy state until browser-native submission styling exists.
- The AI.md page registry and IDEA.md page inventory must agree with real mounted HTML routes and their methods; every declared page must be tested.
- Admin setup uses the shared auth pages, single-use CSRF handling, and the specified durable setup-token lifecycle.

For complete details, see AI.md PART 16, 17.
