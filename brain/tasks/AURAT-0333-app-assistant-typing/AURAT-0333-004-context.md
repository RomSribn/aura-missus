# AURAT-0333-004 — контекст (код `develop` @ `fd5fb78`)

- `features/chat/model/ChatProvider.tsx`: `typingAdvisorId` — один id, гаснет от `typing: false` и любого `message.new`;
  закрытие сокета его не гасит. `advisorAway` — карта по адвайзерам, меняется событием `advisor.away` и страницей синка
  (устаревшую страницу отсекает `awayIsNewer`).
- `shared/api/bff/ws-client.ts`: `BffSocket` сообщает об открытии (`onOpen`), о закрытии — нет.
- `ChatThreadScreen`: точки и карточка «не в сети» — в шапке перевёрнутого списка, точки выше карточки. Ответ
  встаёт строкой прямо над шапкой. Место уже нужное.
- `TypingIndicator`: свой ряд и свой пузырь, копия размеров `MessageRow` и `MessageBubble`; подписи для чтения с
  экрана нет. `MessageRow assistant` и `AssistantSigned` рисуют знак и имя ассистента.
- Строка `chat-settings:assistant.offer.replying` («Aura's AI assistant will reply in a moment.») есть на 24 языках.
- Контракт: v0.55.0 → v0.56.0 — новые `PayQuestion`, `TrialLeaveRequest` и необязательные `context`, `askedOn` в
  карточной оплате веба. Приложение их не использует, переход ничего не меняет.
- Старая сборка и старый бандл отбрасывают неизвестное событие (`safeParse`) — порядок выкатки не важен.
