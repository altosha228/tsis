# Project memory

## Product intent & audience

- Personal portfolio for "Alturir": Computer Hardware & Software student at KBTU, electronics/systems enthusiast.
- Static site (HTML5/CSS3/Vanilla ES6, no frameworks, no CDNs) deployable directly to Apache htdocs.
- Trilingual audience: English, Russian, Kazakh — full translation of every visible string via `data-i18n` keys in `i18n.js`.
- Privacy-first: contact via Telegram only; no phone, address, personal IDs, or tracking cookies.

## Brand personality & voice

- Restrained, technical, factual — inspired by karpathy.ai, mihaileric.com, lexfridman.com.
- Truthful/accurate content only; clearly labels the transformer project as an educational hardware study.
- Kazakh translations must use proper characters (Ә, Ғ, Қ, Ң, Ө, Ұ, Ү, Һ, І); natural Russian, not placeholders.

## Visual design & UX direction

- Centered single-column layout, max-width 860px; high-contrast readable typography, subtle borders.
- Light/dark theme toggle persisting across visits, respects device preference.
- Sticky header with monogram "A" SVG avatar and language switcher [ҚАЗ | РУС | ENG] (aria-pressed states).
- Vertical chronological education timeline; two-column coursework grid; project cards with technical tags.
- Responsive 360px–1280px with zero horizontal overflow.

## Decisions, constraints & rationale

- File structure: `index.html`, `styles.css`, `i18n.js`, `app.js` — no build step, no external requests.
- Language + theme persisted in localStorage; switcher updates `<html lang>` immediately.
- Telegram handle `@alturir_dev` is a placeholder; copy button with confirmation, external link uses `rel="noopener noreferrer"`.
- Footer carries Privacy Statement (zero identifiers/cookies) and MIT License note.
- Verified: JS syntax checks pass; all 64 i18n keys resolve in all three languages.

## Open questions & assumptions

- Real Telegram handle pending — replace `@alturir_dev` when provided.
- Not yet visually rendered/previewed in a browser by the assistant; user should do a visual pass.