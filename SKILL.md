---
name: coding-standards
description: >-
  Apply the repository's shared coding policy to Java, Python, React,
  JavaScript, or TypeScript tasks. Use for implementation, refactoring, review,
  file naming, folder structure, source and test paths, formatting, and code
  organization. Follow language conventions and existing project standards.
---

# Coding Standards

Use this skill for code creation, modification, and review. Apply the rules
without requiring the user to repeat them. Keep one consistent engineering
policy across languages while preserving each language's established idioms.
The repository policy is in [CODING-POLICY.md](./CODING-POLICY.md); follow it
alongside the detailed guidance below.

## Workflow

1. Read [CODING-POLICY.md](./CODING-POLICY.md), the target module's
   build/configuration files, and nearby source and test files before choosing
   names or locations.
2. Identify existing formatters, linters, test commands, package boundaries,
   import conventions, and test placement. Existing project conventions win
   over generic recommendations here.
3. Make the smallest complete change. Keep each file focused on one
   responsibility and avoid unrelated moves, renames, formatting, or
   dependencies.
4. Add or update focused tests for behavior changes. Put tests where the
   module's existing pattern expects them.
5. Run the narrowest relevant configured checks. Report commands and results;
   never claim a check passed if it was not run.

## Shared design and organization

- Prefer readable, explicit code, small cohesive functions/components, clear
  names, and simple control flow. Avoid speculative abstractions and
  duplication.
- Keep a feature's implementation, tests, and directly related assets near the
  existing feature boundary. Reuse the repository's module structure instead of
  creating a competing `src`, `lib`, or `app` tree.
- Use language-appropriate directory names: lowercase Java package segments,
  `snake_case` Python package directories, and lowercase `kebab-case` React
  feature directories when consistent with the project. Existing names are not
  a reason to perform broad renames.
- Use established source, test, and resource roots. Examples for new modules
  (not instructions to restructure existing ones): Maven
  `src/main/java/<package>` and `src/test/java/<package>`; Python's configured
  package root and matching test tree; a React application's existing `src`
  folders such as `components`, `hooks`, and `api`.
- Choose concise, descriptive file names that state the file's role. Avoid
  vague names (`misc`, `stuff`, `new`, `temp`) and redundant nesting. Keep
  import/package paths consistent with the repository's conventions.
- Follow existing casing for acronyms and domain terms. Do not introduce
  language-specific style into another language's names just to make casing
  identical.
- Keep public APIs, dependency boundaries, and behavior unchanged unless the
  task calls for a change. Do not rename existing files or move folders merely
  to satisfy these recommendations.

## Java

Follow standard Java conventions and the project's configured formatter.

- Package names and their directory segments are lowercase; directories mirror
  the package declaration.
- Public top-level types use `UpperCamelCase` and live in a matching
  `TypeName.java` file. Keep top-level types focused.
- Methods, fields, parameters, and local variables use `lowerCamelCase`;
  compile-time constants use `UPPER_SNAKE_CASE`.
- Put production and test sources in the module's existing Maven/Gradle source
  roots. Tests follow the repository's established suffix, commonly
  `TypeNameTest.java`.
- Use explicit, meaningful types and the repository's existing exception,
  logging, nullability, and dependency-injection patterns.

## Python

Follow PEP 8, Python community conventions, and the project's configured
Ruff/formatter settings.

- Modules use concise `snake_case.py` names; package directories use
  `snake_case`. Classes use `CapWords`; functions, methods, variables, and
  parameters use `snake_case`; constants use `UPPER_SNAKE_CASE`.
- Keep imports, package boundaries, typing, docstrings, and exception handling
  consistent with the existing codebase. Add or improve type annotations where
  they clarify interfaces and follow local practice.
- Follow the configured source root. For new tests, use the existing test tree
  and the project's naming pattern, commonly `test_<module>.py`.
- Let configured tooling determine formatting and line-length details; do not
  impose a second formatter or add configuration without need.

## React, JavaScript, and TypeScript

Use idiomatic React/JavaScript/TypeScript conventions and the repository's
configured formatter and linter.

- React components use `UpperCamelCase` identifiers and descriptive
  `ComponentName.tsx` files when that matches neighboring components.
- Hooks use the `use` prefix and `useThing` naming; keep them in the existing
  hooks location and use the repository's established extension.
- Utilities, API clients, and ordinary modules follow the existing
  `camelCase` or `kebab-case` file convention; do not mix conventions within a
  module. Types and React components use `UpperCamelCase`; values and functions
  use `camelCase`; constants follow the project's established casing.
- Keep UI components, hooks, API access, and assets in the appropriate existing
  feature/module folders. Prefer the project’s existing test naming and
  placement, commonly `ComponentName.test.tsx` or `ComponentName.spec.tsx`.
- Prefer typed props and state in TypeScript projects, semantic accessible
  markup, and focused components. Do not add a new state, styling, or testing
  library when existing project patterns are sufficient.

## Paths, formatting, and validation

- Use the module's actual path conventions; do not assume one repository-wide
  layout for this multi-language codebase.
- Preserve existing line endings and encoding. Use repository-relative paths in
  documentation and import/module paths supported by the language.
- Do not add formatter or linter configuration just to enforce this skill.
  Existing formatter, linter, compiler, and test settings are authoritative.
- Select checks from the target module's configuration (for example Maven or
  Gradle tests for Java, configured Ruff/mypy/pytest checks for Python, and the
  package scripts for React). Do not run broad or expensive suites when a
  focused check covers the change.
- Before finishing, review the diff for accidental changes, misplaced files,
  inconsistent naming, and tests that do not exercise the requested behavior.
