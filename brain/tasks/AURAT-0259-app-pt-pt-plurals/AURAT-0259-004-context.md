# AURAT-0259-004 — Контекст

Код (ветка от develop `7cd4793`):

- `src/shared/lib/i18n/plural-rules.ts` — `AuraPluralRules`: язык из тега (`pt-PT` → `pt`), правило из
  `PLURAL_RULES[language]`. Ставится вместо `Intl.PluralRules` (`init.ts`), i18next спрашивает его.
- `src/shared/lib/i18n/plural-rules.generated.ts` — пишет `scripts/i18n/generate-plural-rules.mjs` из
  make-plural 8.1.0: `plurals[language]` → для pt берётся `pt` (бразильское):
  `(i == 0 || i == 1) ? 'one' : … many … : 'other'`.
- make-plural 8.1.0 имеет `pt_PT`: `n == 1 && v0 ? 'one' : !c && i != 0 && i1000000 == 0 && v0 || c > 5 ? 'many' : 'other'`.
  Категории `pt_PT` = `pt`: cardinal [one, many, other], ordinal [other] → `pluralCategoriesOf('pt')` прежний,
  тест переводов (формы, нужные языку) не меняется.
- ICU Node `pt-PT`: 0 → other, 1 → one, 2 → other, 1.5 → other, 0.5 → other, 1 000 000 → many. Совпадает с make-plural `pt_PT`.
- `src/shared/lib/i18n/__tests__/plural-rules.test.ts` сверяет наше правило с ICU Node по коду языка
  (`new NodePluralRules('pt')` — бразильское), на целых 0..2100, дробных и миллионах.
- Европейский тег уже есть в трёх местах: `generate-formats.mjs` (`ICU_LOCALE`, в `formats.generated.ts`:
  `pt: 'pt-PT'`), `native-locales.ts` `appLanguageTag`, тест `native-locales`.

Строки pt, где `_one` и `_other` различаются (11 namespace'ов с плюралами, остальные формы одинаковые «N min»):
`tabs.chatsUnread`, `duration.label` / `offerLabel`, `banner.booked`, `sheet.blockLabel`, `day.inDays`, `stars`,
`extend.added`, `row.unread`, `row.sessionLive`, `state.live`, `openLive`. Все `_other` — «{{count}} minutos /
dias / estrelas / conversas / mensagens novas / faltam {{count}} min»: с 0 и с дробным читаются правильно.
Где 0 или дробное на деле: нигде — минуты остатка `Math.ceil` (`minsLeft`, «никогда не ноль, пока платишь»),
бейджи и непрочитанные показываются только при > 0, `inDays` — от 2 дней, звёзды — целые 1–5, блоки и длительности
— целые минуты из конфига. Т. е. правка — про правило; видимых строк «0 minuto» сейчас нет.
