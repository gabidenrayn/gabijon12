# Архитектура проекта (блок-схема)

Ниже — простая блок-схема и краткое описание потоков данных в проекте.

Browser (client)
  - HTML: `index.html`, `register.html`, `login.html`
  - Static JS/CSS: `assets/js/config.js`, `assets/js/common.js`
  - UI: формы регистрации/входа, localStorage
       |
       | HTTP (POST / GET)
       v
Google Apps Script (web app)
  - `google-apps-script.js`
    - `doPost(e)` handles `action: register | login`
    - `doGet(e)` handles `action=getUserData&email=...`
       |
       | Apps Script API / Sheets service
       v
Google Sheets (storage)
  - Таблица с заголовками: `Имя | Email | Возраст | Дата регистрации`


Потоки (кратко):
- Регистрация: клиент → POST(action=register) → Apps Script → appendRow в Sheets → клиент сохраняет `userData` в `localStorage`
- Вход: клиент → POST(action=login) (no-cors, fire-and-forget) → клиент → GET(action=getUserData&email=...) → Apps Script → отвечает JSON с user → клиент сохраняет `userData` и показывает профиль

Файлы, изменённые в рефакторинге:
- Добавлены: `assets/js/config.js`, `assets/js/common.js`
- Обновлены: `register.html`, `login.html` (перенос конфигурации в `config.js`, вынесены общие UI-хелперы в `common.js`)

Рекомендации:
- Замените `window.SCRIPT_URL` в `assets/js/config.js` на URL вашего развернутого Apps Script (exec URL).
- Для production: замените `no-cors` обмен на полноценный CORS-enabled flow или используйте защищённый backend (с паролями/токенами).
