# AURAT-0225-001 — initial

Date: 2026-11-30
Context: aura-web-manor, slave-3, branch `feature/AURAT-0225-web-advisor-card-long-name`
(master + missus). ID выдан в aura-app-manor (счётчик → 0226) по слову владельца из slave-2 (`AURAT-0224`).

## Слова владельца

«фикс стилей карточки адвайзора при длинном имени, карточка ломает верстку и лейаут»

## Что передано из AURAT-0224

- Скриншот: https://web.aura-app.cc/advisors, DevTools iPhone SE 375×667, датский.
- Во второй колонке сетки «Alisher Muladhari» + бейдж «-50 %» не помещаются: карточка
  вылезает за правый край экрана вместе с фото, рейтингом «3,5», ценой.
- У «Gifted Veronica» строка «Clairvoyant · Medium · Tarot» упирается в край, кнопка
  «Gratis chat» шире карточки; таб-бар внизу обрезан («Session»).
- Проверить десктоп и длинные слова в других языках (de, fi, hu) — карточка не должна
  расти шире своей колонки.
