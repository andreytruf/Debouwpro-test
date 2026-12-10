# DE BOUW PRO Test — Codex instructions

## Scope and guardrails
- Work only in `andreytruf/Debouwpro-test`. Use the current Test staging branch or a dedicated Test branch. Do not access or modify the separate Main repository, production Worker, domains, DNS, Google email, payments or billing. Do not promote changes or publish to the production site.
- Do not deploy even to Test unless separately asked. `npm run check` is a dry run, not a deployment. Keep Test `noindex, nofollow` and preserve its crawler policy.
- Never put credentials or sensitive customer data in files, commits, tickets, logs or previews.

## Site and content
- DE BOUW PRO is a premium renovation and building contractor in Utrecht / De Meern, separate from AllroundKlusjesman. Write public copy in Dutch (NL-NL). For contact details, source references and legal status, use [README.md](README.md).
- Preserve the existing visual direction: warm ivory, charcoal, restrained copper, editorial building photography and uncluttered mobile layouts. Prefer accessible, lightweight, original work over added dependencies or brand imitation.
- Never invent project photos, reviews, guarantees, credentials, awards or statistics. Label reference imagery; only present verified portfolio images as company projects. Preserve CONCEPT status in legal pages.

## Design references for Codex
When working on an approved design task in Test, use these selectively to emphasize useful information and bring in fresh ideas; do not make them dependencies by default.
- [Astryx от Meta](https://astryx.atmeta.com/): Референс для доступных кнопок, карточек и форм. Брать принципы; не переводить Test на React/StyleX ради одного элемента.
- [Hallmark](https://github.com/Nutlope/hallmark): Основной чек-лист дизайна: типографика, композиция, отступы, видимая кнопка заявки. Сохранять фирменные цвета, не заменять их готовой темой.
- [21st.dev / MCP](https://docs.21st.dev/mcp): Каталог референсов для фото работ, карточек услуг и блоков сравнения. Использовать каталог без подключения по умолчанию; отдельно согласовать MCP, если реально нужен. Проверять лицензию перед копированием кода.
- [Hairline](https://github.com/lucasmarkes/hairline): Схемы и лёгкая анимация только там, где они объясняют процесс: например, энергия от панелей к батарее и дому. Схема должна быть понятна без движения.
- [Unslop](https://github.com/heydamir/unslop): Второй взгляд: убрать шаблонные градиенты, лишние значки, плашки и однообразие, если после Hallmark страница всё ещё выглядит типовой.
- Prefer verified project imagery and concrete customer benefits, keep brand styling, and check layouts on mobile first. Do not install globally, run third-party installers or connect external services without separate approval. This guidance is not an instruction to deploy.

## Checks and status
- Use Node.js 22+ and read [README.md](README.md) for the current runbook.
- For code or public-site changes: `npm ci`, `npx playwright install chromium`, `npm run check`, then `npm test`. Use `npm run dev` for local preview; spot-check changed pages on mobile and desktop. Keep `dist/` generated, not manually edited.
- [Validate Test](https://github.com/andreytruf/Debouwpro-test/actions/workflows/check.yml) records build, dry run and browser tests. [Test PR #1](https://github.com/andreytruf/Debouwpro-test/pull/1) tracks staging. The [live Test URL](https://debouwpro-test.andrey-57c.workers.dev/) may be on an older commit: distinguish committed, CI-verified and deployed versions in every handoff.
- Keep this file short. Add nested instructions, automated hooks or a skill only when a specific recurring need justifies it.
