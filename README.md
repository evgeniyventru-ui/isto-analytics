# ISTO SMM Analytics Dashboard

Instagram KPI Dashboard для ISTO — luxury architecture & interior design studio.

## Стек
- Vanilla HTML/CSS/JS
- Chart.js 4.4
- Google Fonts (Cormorant Garamond + DM Mono)
- Hosted via GitHub Pages

## Підключення Google Sheets (live дані)

1. Відкрий [KPI SMM 2026](https://docs.google.com/spreadsheets/d/1RrxT1qMFQ3IIvKowdgmaExVzJN8EkUCwCMgswlsG8Vc)
2. `Файл → Поділитися → Опублікувати в інтернеті`
3. Вибери потрібний аркуш → формат **CSV** → натисни **Опублікувати**
4. Скопіюй URL
5. В `index.html` знайди рядок:
   ```js
   const SHEETS_CSV_URL = null;
   ```
6. Заміни `null` на твій URL у лапках:
   ```js
   const SHEETS_CSV_URL = 'https://docs.google.com/spreadsheets/d/.../export?format=csv&gid=0';
   ```
7. Commit + push → GitHub Pages автоматично оновиться

## Структура CSV (очікувана)

| Місяць | Підписники | Охоплення | Імпресії | Взаємодії | Пости | Сторіз | Ліди | Директ |
|--------|------------|-----------|----------|-----------|-------|--------|------|--------|
| Січень | 1820 | 12400 | 18600 | 320 | 8 | 22 | 2 | 18 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Перший рядок — заголовки (пропускаються автоматично).

## Оновлення даних

При режимі **live (Google Sheets)**: дані оновлюються автоматично щоразу як хтось відкриває дашборд.

При режимі **fallback**: редагуй масив `DATA_2025` в `index.html` і роби commit раз на місяць.

## Embed у Notion

Після публікації на GitHub Pages отримаєш URL вигляду:
```
https://YOUR_USERNAME.github.io/isto-analytics/
```

В Notion: додай блок `/embed` і встав цей URL.
