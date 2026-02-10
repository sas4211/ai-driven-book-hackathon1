---
id: "005"
title: Fix Urdu translation page not found error
stage: general
date: "2026-02-10"
surface: agent
model: kimi-k2.5-free
feature: none
branch: main
user: Amena
command: "urdu translation is not working in ai native book"
labels: [i18n, docusaurus, build, urdu, localization]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
tests:
---

## Prompt

urdu translation is not working in ai native book

page not found error comes

## Response snapshot

The issue was that the user was building with `--locale ur` flag which only builds a single locale into the root build directory. For multi-language support on GitHub Pages, both locales need to be built together.

**Root cause**: When running `npm run build -- --locale ur`, Docusaurus builds only the Urdu version into `build/` (root), without creating the `/ur/` subdirectory that the language switcher links expect.

**Solution**: Run `npm run build` without the `--locale` flag to build all locales:
- `build/` - English version (default locale)
- `build/ur/` - Urdu version

This creates the proper directory structure where:
- English site at `/physical-ai-textbook/` links to `/physical-ai-textbook/ur/`
- Urdu site at `/physical-ai-textbook/ur/` links back to `/physical-ai-textbook/`

Verified that Urdu content displays correctly with proper RTL direction (`<html lang="ur" dir="rtl">`) and Urdu text like "جسمانی مصنوعی ذہانت" is rendered properly.

## Outcome

- ✅ Impact: Fixed 404 errors when switching to Urdu translation
- 🧪 Tests: Verified build output structure and language switcher links
- 📁 Files: No code changes required - build process fix only
- 🔁 Next prompts: User should use `npm run build` (without --locale flag) for deployment
- 🧠 Reflection: Common Docusaurus i18n pitfall - single locale vs multi-locale builds behave differently

## Evaluation notes (flywheel)

- Failure modes observed: Build command with --locale flag creates single-locale build without subdirectory structure
- Graders run and results (PASS/FAIL): N/A - configuration issue
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Document this in deployment instructions
