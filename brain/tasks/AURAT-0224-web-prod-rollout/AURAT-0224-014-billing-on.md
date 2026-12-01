# AURAT-0224-014 — Биллинг активирован владельцем

Date: 2026-11-30

- `gcloud billing accounts list` → `01E3AB-…` «My Billing Account» `OPEN: True`.
- `aura-2781b` → `billingEnabled: True` (и `project-a8cf180d-…` тоже) → Firebase снова Blaze,
  лимит 10 SMS/сутки снят.
- Дальше: повторный вход по SMS владельцем на `web.aura-app.cc` и браузерная проверка `012`.
