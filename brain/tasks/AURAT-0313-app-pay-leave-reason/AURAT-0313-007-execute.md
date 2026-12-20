# AURAT-0313-007 — Код готов к ревью

Дата: 2026-12-20. Слот `aura-app-manor` slave-1, ветка `feature/AURAT-0313-app-pay-leave-reason` от `develop` `bddf29a`.
Ревью манора чистое, одна мелочь
исправлена: ref `mayShow` пишется в эффекте, а не в рендере. Код — `68c4247d`, пин контрактов `v0.55.0` — `b673c633`.
После `npm ci` по тегу lint, tsc, все тесты и отпечаток проверены заново. Сам по себе, без пина, первый коммит не
собирается.

## Где что

`src/features/store-topup`:

- `model/left-payment.ts` — какую оплату оставили: что ответил стор (`store-rail.ts`), чем кончилось списание
  (`use-checkout.ts`), и `leave()` от закрытия руками. Деньги ушли, в пути или ждут — не считается.
- `model/use-pay-surface.ts` — продающий экран появился: оставленное до него забываем. Не для Top Up поверх брони.
- `model/use-pay-reason-prompt.ts` — условия, отметка, показ и первый запрос. `model/use-pay-reason.ts` — шаги шторки.
- `lib/pay-reason.ts`, `lib/asked-file.ts`, `api/store-leave-api.ts`, `config/pay-reason.ts`, `ui/PayReasonSheet.tsx`.
- Выбор суммы в Top Up переехал из `TopUpSheet` в `useTopUpSheet`: `leave()` должен знать выбранный товар.

Остальное: `app/providers/PayReasonHost.tsx`; `entities/session` → `useHadTrial`; `shared/ui/text-area` (`TextArea`),
`ReviewTextField` теперь обёртка над ним с теми же стилями; закрытия руками в `use-quick-book`, `use-extend-checkout`,
`use-chat-thread`, `use-profile`, уход с Review — в `use-book-review`.

`scripts/i18n`: `scan --web` пропускает папку локалей без `name:`; для приложения такая папка — по-прежнему ошибка.

## Тексты

Слова веба взяты дословно, кроме двух мест: fr «Un seul clic» → «Un seul appui» (на телефоне не кликают) и в fr U+00A0
вместо U+202F, как велят правила. Подпись поля в el — заглавными. Новый текст — `store_payment`, iOS и Android, 24 языка.
Носители языка их не читали (`@sensitive payment`).

## Решения по ходу

- Review: говорит об уходе само исчезновение экрана, а не кнопка «назад» — системный жест и нажатое уведомление тоже
  уход. Вопрос ждёт, пока человек выйдет из всей брони; вернулся на Review — вопрос снят.
- Пополнил в Top Up, вернулся в быструю бронь и закрыл её — не спрашиваем: «Nothing was charged» было бы неправдой.
- Если проба кончилась, пока открыт Top Up из Extend, `context` уйдёт как `extension`, а не `trial_extension`. Только для
  отчёта; строку про пробу человек всё равно увидит.

## Проверки

- `npm run lint` — чисто; `tsc` — чисто; Jest — 346 файлов, 4366 тестов, все прошли.
- Отпечаток Android `62166d4c…` — тот же, что в `fingerprint.json` и в записи сборки 41 (`ota/builds/android-41-prod.json`):
  можно по воздуху.
- **Не проверено:** ничего на устройстве — ни вид шторки, ни клавиатура в «Other», ни настоящий лист Google Play. Вид
  отзыва сверен по стилям, не по снимку. Отмена на iOS — по коду библиотеки не подтверждена. Запрос с живым BFF не ходил.

## Осталось

Мёрж по слову владельца → эмулятор по списку из `005`. Порядок выкладки — в
`005`: Privacy Policy и BFF раньше приложения.
