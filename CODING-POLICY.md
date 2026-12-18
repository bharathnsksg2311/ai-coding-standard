# Repository Coding Policy

Apply this policy to code creation, modification, and review in this repository.
Use the detailed language and workflow guidance in the adjacent `SKILL.md`.

- Before editing, inspect the target module, nearby files, and relevant project
  configuration. Follow existing architecture, naming, formatting, dependencies,
  and test placement.
- Follow standard Java conventions, PEP 8 and Python community conventions,
  and idiomatic React/JavaScript/TypeScript conventions.
- Use conventional file names and paths for each language. Keep new files in
  the module's existing source, test, and resource locations. Do not reorganize
  or rename existing files just to satisfy generic guidance.
- Make focused changes. Avoid unrelated formatting, speculative abstractions,
  and dependencies added solely for style.
- Preserve behavior and public interfaces unless the request requires a change.
  Add or update focused tests for behavior changes.
- Run the narrowest relevant checks already supported by the project and report
  what ran and any checks that could not be run.

Existing project configuration and adjacent code take precedence over generic
examples when they conflict.
