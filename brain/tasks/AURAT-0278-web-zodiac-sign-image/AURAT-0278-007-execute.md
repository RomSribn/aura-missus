# AURAT-0278-007 — execute

2026-12-15. Коммит `1fb807b` на `feature/AURAT-0278-web-zodiac-sign-image` (aura-web), поверх develop `94e03b6`.

## Файлы

| Файл | Что |
|---|---|
| `shared/config/assets.ts`, `index.ts` | `ASSETS_ORIGIN = 'https://assets.aura-app.cc'` из `@/shared`, без env (обоснование в 005) |
| `shared/config/tokens.css` | `--sign-disc: 144px` |
| `pages/start/config/signs.ts` | `SIGN_ART { dir: 'zodiac', ext: 'webp' }`, `SIGN_GLYPHS` (♈…♓ + `U+FE0E`) |
| `pages/start/lib/sign-art.ts` | `signArtUrl(sign)` → `…/zodiac/gemini.webp` |
| `pages/start/model/use-sign-art.ts` | `useSignArt(sign)`: в эффекте `new Image()` по `src`, `onerror` → адрес сломан; очистка снимает `onerror` при смене знака и размонтировании (`onload` не ставится — не нужен) |
| `pages/start/model/use-profile-steps.ts`, `types.ts` | знак из поля даты → `useSignArt` (загрузка ещё на шаге даты); `SignStepView.art: SignArt \| null` |
| `pages/start/ui/intro-steps.tsx` | `SignDisc`: ранний `return` — глиф при `failed`, иначе `<img alt="" decoding="async" onError={art.fail}>`; круг `aria-hidden` |
| `pages/start/ui/start-page.module.css` | `.disc` (144px, `align-self: center`, radial-gradient `--plum-hi → --plum → --plum-2`, `--shadow-moon-orb`), `.discArt` (86%, `object-fit: contain`), `.glyph` (`--gold`, 0.42 круга) |

Текст под кругом — по левому краю (владелец, 006). Новых строк нет, локали не тронуты.

## Края картинки

Круг **без** `overflow: hidden`: квадрат 86% выходит за окружность только углами (до 0.61 диаметра от
центра по диагонали), а углы у файлов прозрачные — резать нечего. По серединам сторон картинка
внутри круга (0.43 < 0.5). `object-fit: contain` — квадрат в квадрате, без обрезки.

## Проверки

- `npm run typecheck` — чисто; `npm run lint` (eslint + steiger) — чисто; prettier — чисто.
- vitest: `src/pages/start`, `src/app/__tests__/quiz-funnel.test.tsx` — 58/58; `src/shared` + `headers.test.ts` — 502/502.
- Новые тесты: `lib/__tests__/sign-art.test.ts` (12 адресов, 12 разных глифов текстом);
  `quiz-funnel` — картинка Gemini с `alt=""`, после `error` её нет, есть глиф ♊.

## Заметки

- В слоте стоял `@aura/contracts` 0.41.0 при `#v0.45.0` в package.json (preflight пустой) — `npm ci`,
  тест квиза падал на импорте до этого. В коде ничего не менялось.
- Вид — у манора на web-dev после влития; пока файлов в бакете нет, там будет глиф.

Дальше: ревью манора → слово владельца на develop.
