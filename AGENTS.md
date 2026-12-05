# AGENTS.md — Repository Instructions

## Scope
Trilingual (`kk`, `ru`, `en`) static personal portfolio for **Alturir** (KBTU, Computer Hardware & Software) built for Software Engineering TSIS #01 and hosted via HTTPS on InfinityFree (`htdocs/`).

## Commands
- **Local preview:** `npx -y serve .` (serves static files without a build step)
- **Build / Install:** None required (pure static HTML5, CSS3, and Vanilla ES6+ JS)

## Conventions
- Keep all UI strings decoupled in `i18n.js` and bind elements via `data-i18n` attributes.
- Maintain UTF-8 encoding for Kazakh (`Ә, Ғ, Қ, Ң, Ө, Ұ, Ү, Һ, І`) and Russian Cyrillic text.
- Use zero external CSS/JS frameworks, CDNs, or tracking scripts.
- **Privacy rule:** Never add real full name, home address, phone number, student ID, GPA, or credentials to code or commits.
- Add `target="_blank" rel="noopener noreferrer"` to all external links.

## Acceptance Criteria
1. All visible text, page title, and `<html lang>` update immediately when switching `ҚАЗ | РУС | ENG` and persist in `localStorage`.
2. Layout renders cleanly from `360px` mobile to `1280px` desktop with zero horizontal scroll.
3. No unused dependencies (`package.json`, `node_modules`) or placeholder text remain in the release.