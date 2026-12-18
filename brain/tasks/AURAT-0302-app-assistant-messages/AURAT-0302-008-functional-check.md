# AURAT-0302-008 — Функциональная проверка манора

Дата: 2026-12-18. Эмулятор 5570, debug-сборка с develop `184d1db` (0302 + контракты v0.52.0), затем `bddf29a`;
bff-dev в режиме `night` (0300). Тестовый номер №10. Полная проверка §11 — `AURAT-0300-008`; здесь — что видно в
приложении.

## Результаты

1. **Карточка «не в сети»** в треде: «… · not online right now» и «Your message is saved and will be answered first
   thing.»; кнопка «Ask Aura's AI assistant» с текстом согласия — пока ассистент не включён ✓. После нажатия —
   «Aura's AI assistant will reply in a moment.», затем ответ ✓. Включённому человеку карточка показывается без
   кнопки ✓.
2. **Пузырь ассистента**: подпись «Aura's AI assistant» над пузырём, свой фон и значок ✓; превью в списке чатов —
   «Aura's AI assistant: …» ✓.
3. **Карточка брони от ассистента** (PRIVATE READING, −50 %, «Book private session») — одна, с подписью ассистента ✓.
4. **Пуш**: заголовок «Aura's AI assistant», текст «New message» ✓.
5. **Профиль**: переключатель «Aura's AI assistant when advisors are away.» с текстом согласия; выключение →
   WITHDRAWN, на карточке снова кнопка ✓.
6. **Испанский**: интерфейс, кнопка «Preguntar al asistente de IA de Aura», подпись «Asistente de IA de Aura»,
   перевод ответа с «Traducción automática · Ver original» ✓.

Гейтинг для прод-бандла не менялся: без `profile.chat.assistant` и `advisorAway.assistant` (прод-BFF без 0300 их не
шлёт) ни переключателя, ни кнопки нет; записей в хранилище 0302 не делает.
