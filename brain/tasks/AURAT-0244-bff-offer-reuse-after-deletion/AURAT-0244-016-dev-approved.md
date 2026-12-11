# AURAT-0244-016 — Dev принят владельцем; предусловия прода выполнены

Date: 2026-12-11.

- Владелец (AskUserQuestion, «Verify»): результат на bff-dev — **«Принято»**.
- Владелец: ключ `ERASED_PHONE_HMAC_KEY` (другой, не dev) в Coolify прода — **положен**.
- Privacy и `/delete-account/` опубликованы 11.12.2026. Манор сверил живые страницы — текст стоит дословно:
  - Privacy, §02 «Account and profile» — абзац про отпечаток;
  - §03 — строка после «Security, fraud prevention…»;
  - §07 — «Phone fingerprint after deletion» седьмой записью, между Reviews и «Purchases, balance and sessions».
    Это решение владельца: Reviews — не последняя запись, промпт `009` здесь ошибался;
  - «Last updated» 11 December 2026, секции s01–s13 на месте;
  - `/delete-account/`, «Kept» — пункт после «a record that the account was deleted and when».

  Публиковали одним промптом вместе с правкой §02 «Technical data» для `AURAT-0241`.
- Прод — релиз PR develop → main (как #15); в нём `49f6975` (0241) и `a6f26f0` (0244). По «да» владельца.
