# AURAT-0326-002 — Скрипт таблицы

Дата: 2026-12-27. Скрипт готов и проверен на заглушках Google. В таблицу ещё не вставлен: ждёт `GET /v1/stats/revenue` на проде
(`AURAT-0325`).

## Что делает

- Раз в 30 минут берёт регистрации с открытого `/v1/stats/widget` и Net с `/v1/stats/revenue` по ключу и пишет их на лист `data`.
- Регистрации и Net независимы: что ответило, то записано. Прежнее число остаётся, запуск помечается ошибкой.
- Net не пришёл, а прежнему больше двух часов — ставит `stale = 1`.
- `null` от сервера — пустая ячейка, не ноль. Первый удачный Net ставит `sample = 0`.
- `@OnlyCurrentDoc`: скрипт просит доступ только к этой таблице.

## Как подключить (делает владелец, один раз)

1. Таблица → Расширения → Apps Script. Заменить содержимое файла кодом ниже, сохранить.
2. Настройки проекта → Свойства скрипта → добавить `STATS_REVENUE_KEY` со значением ключа прода. В код и в ячейки ключ не вписывать.
3. Редактор → функция `setup` → «Выполнить», разрешить доступ. `setup` включает расписание и сразу обновляет таблицу.

Смена ключа: новое значение в свойстве, `setup` повторять не нужно.

## Проверено на заглушках

Обычный ответ (регистрации — живые, с прода), `null` вместо чисел, отказ по ключу, недоступный сервер надолго и ненадолго, нет
свойства с ключом, повторный `setup` не плодит расписаний. Ключ не попадает ни в адрес, ни в ячейки.

**Не проверено:** в самом Apps Script скрипт ещё не запускался.

## Код

```js
/** @OnlyCurrentDoc */

// Таблица «Aura: данные для виджета» (AURAT-0326). Раз в 30 минут берёт Net по ключу и регистрации
// с открытого адреса и пишет их на лист data. Ключ лежит в свойствах скрипта под именем
// STATS_REVENUE_KEY: в код и в ячейки его не вписывать.

const BASE = 'https://bff.aura-app.cc/v1/stats';
const KEY_NAME = 'STATS_REVENUE_KEY';
const STALE_AFTER_MS = 2 * 60 * 60 * 1000;
const DAY_MS = 24 * 60 * 60 * 1000;

// Запустить один раз вручную: включает расписание и сразу обновляет таблицу.
function setup() {
  ScriptApp.getProjectTriggers()
    .filter((trigger) => trigger.getHandlerFunction() === 'refresh')
    .forEach((trigger) => ScriptApp.deleteTrigger(trigger));
  ScriptApp.newTrigger('refresh').timeBased().everyMinutes(30).create();
  refresh();
}

// Регистрации и Net не ждут друг друга: что ответило, то и записано. Прежнее число остаётся,
// а ошибка видна в списке запусков.
function refresh() {
  const sheet = SpreadsheetApp.getActive().getSheetByName('data');
  const problems = [];
  const attempt = (name, step) => {
    try {
      step();
    } catch (error) {
      problems.push(name + ': ' + error.message);
    }
  };
  attempt('регистрации', () => writeSignups(sheet, getJson('/widget')));
  attempt('Net', () => writeNet(sheet, getJson('/revenue', { Authorization: 'Bearer ' + readKey() })));
  if (problems.length > 0) {
    markIfOld(sheet);
    throw new Error(problems.join('; '));
  }
}

function readKey() {
  const key = PropertiesService.getScriptProperties().getProperty(KEY_NAME);
  if (!key) {
    throw new Error('нет свойства ' + KEY_NAME + ' (Настройки проекта → Свойства скрипта)');
  }
  return key.trim();
}

function getJson(path, headers) {
  const response = UrlFetchApp.fetch(BASE + path, { headers: headers || {}, muteHttpExceptions: true });
  const status = response.getResponseCode();
  if (status === 401) {
    throw new Error('сервер не принял ключ (401)');
  }
  if (status !== 200) {
    throw new Error('сервер ответил ' + status);
  }
  return JSON.parse(response.getContentText());
}

function writeSignups(sheet, signups) {
  setValues(sheet, {
    signups_android_total: signups.play.total,
    signups_web_total: signups.web.total,
  });
  const days = signups.web.days.length;
  const rows = signups.web.days.map((web, index) => [
    new Date(Date.now() - (days - 1 - index) * DAY_MS).toISOString().slice(0, 10),
    signups.play.days[index],
    web,
  ]);
  sheet.getRange(2, 5, rows.length, 3).setValues(rows);
}

function writeNet(sheet, net) {
  setValues(sheet, {
    sample: 0,
    month: net.month,
    updated_at: net.updatedAt,
    stale: net.stale ? 1 : 0,
    net_total_eur: net.eur.total,
    net_app_eur: net.eur.app,
    net_web_eur: net.eur.web,
    net_total_usd: net.usd.total,
    net_app_usd: net.usd.app,
    net_web_usd: net.usd.web,
    app_not_counted: net.appNotCounted,
  });
}

// Net не пришёл, а прежнему больше двух часов: виджет должен это показать.
function markIfOld(sheet) {
  const updatedAt = Date.parse(readValues(sheet).updated_at);
  if (!(Date.now() - updatedAt <= STALE_AFTER_MS)) {
    setValues(sheet, { stale: 1 });
  }
}

// Строки ищутся по ключу в столбце A, поэтому порядок строк можно менять. Пустая ячейка — нет данных.
function setValues(sheet, values) {
  const keys = columnA(sheet);
  Object.keys(values).forEach((key) => {
    const row = keys.indexOf(key);
    if (row === -1) {
      throw new Error('на листе нет строки ' + key);
    }
    const value = values[key];
    sheet.getRange(row + 1, 2).setValue(value === null || value === undefined ? '' : value);
  });
}

function readValues(sheet) {
  const values = sheet.getRange(1, 2, sheet.getLastRow(), 1).getValues();
  return Object.fromEntries(columnA(sheet).map((key, row) => [key, values[row][0]]));
}

function columnA(sheet) {
  return sheet.getRange(1, 1, sheet.getLastRow(), 1).getValues().map((row) => row[0]);
}
```
