# AURAT-0278-004 — context

- `pages/start/ui/intro-steps.tsx` → `SignStep`: только `StepHead` + Continue, класс `.reflection`
  (колонка, gap `--s24`, текст по левому краю).
- `pages/start/model/use-profile-steps.ts`: `sign = signOf(dobIso)` из **поля** даты — знак известен,
  как только введена полная корректная дата (ещё до Continue). `SignStepView { sign, name, next }`.
- `pages/start/config/signs.ts`: `ZODIAC_SIGNS` (`'GEMINI'` …) — ключ файла = `sign.toLowerCase()`.
- Карта дня: BFF отдаёт готовый `imageUrl` = `TAROT_ASSETS_BASE_URL` + ключ; в `.env.example` BFF
  `TAROT_ASSETS_BASE_URL=https://assets.aura-app.cc` — один бакет. `TarotCardFace` (entities/tarot):
  `onError` → имя карты вместо картинки, сломанный адрес помнится по `src`.
- Токены: `--plum-hi` / `--plum` / `--plum-2`, `--gold`, `--moon-orb-core`, `--shadow-moon-orb`
  (плам-шар уровня луны, `AURAT-0255`) — подходят под круг дизайна без новых цветов.
- CSP `deploy/web/headers.conf`: `img-src 'self' data: blob: https:` — новый хост проходит, правка не нужна.
- В шрифтах (Bricolage / Hanken) глифов ♈…♓ нет — рисует системный шрифт; `U+FE0E` удерживает
  текстовый (не эмодзи) вид.
- Тест квиза `app/__tests__/quiz-funnel.test.tsx` уже доходит до «Ana, your sign is Gemini».
