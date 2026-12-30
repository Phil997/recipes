# AGENTS.md

Tandoor Recipes: recipe manager. Django backend (project `recipes`, single app `cookbook`) plus Vue 3/Vite SPA (`vue3/`). Multi-tenant per `Space`; `django-scopes` restricts ORM access to the active space.

## Personal fork

This is a fork of `https://github.com/vabene1111/recipes` for personal use. No pull requests are opened back to the upstream project. The upstream project is merged into this fork occasionally to stay up to date. Keep changes in this repository minimal and limited to as few files as possible to avoid merge conflicts. All changes made together are recorded here.

### Versioning

The versioning scheme follows the pattern `<upstream>-<personal>` (e.g. `2.7.12-1.0`):

- The first number (`2.7.12`) is the upstream version the fork is based on.
- The last number (`1.0`) is your own personal patch/build number that can be incremented with each release.
- The Git tag is `personal-<version>`

## Rules

- After updating markdown files check them with the `check-markdown` skill
- All custom prod changes should be listed in a small listing in the README.
  - dev only changes are should there not be mentioned
- When answering questions or describing changes, always include where in the UI the affected element appears so the user can locate it
