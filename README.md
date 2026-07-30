# Voice2Action

**AI превращает голосовые встречи в готовые документы и задачи.**

> Закончил созвон — получил протокол, задачи и аналитику в Google Docs. Без ручного ввода.

Pet-проект (делался в связке с университетским курсом), доведённый до реального деплоя: рабочий backend, статический сайт, Telegram-бот.

---

## Суть

1. **Слушает** созвоны (запись, голосовое сообщение в Telegram)
2. **Расшифровывает** речь → текст (Yandex SpeechKit)
3. **Анализирует** содержание → задачи, решения, ключевые точки (YandexGPT, 5 сценариев: авто/встреча/продажи/интервью/лекция)
4. **Создаёт** документы в Google Docs/Sheets

## Как это устроено

```mermaid
flowchart TD
    bot["Telegram Bot<br/>@voice2action_bot"]
    site["Сайт<br/>voice2action-site.netlify.app"]
    voice["Голосовая запись"]
    backend["FastAPI Backend"]
    stt["Yandex SpeechKit<br/>Транскрипция ru-RU"]
    text["Текст"]
    gpt["YandexGPT<br/>Анализ + Summary<br/>(5 сценариев)"]
    api["Команды к API"]
    docs["Google Docs/Sheets<br/>Протоколы + Таблицы"]

    bot --> voice
    site --> voice
    voice --> backend
    backend --> stt
    stt --> text
    text --> gpt
    gpt --> api
    api --> docs
```

## Проблема

| Проблема | Последствия |
|---|---|
| Ручное ведение протоколов после встреч | 2–4 часа на команду в неделю |
| Нет анализа голосовых записей | Информация теряется в аудио |
| Разрозненные инструменты | Данные не синхронизируются |

## Ключевые функции

| Функция | Пример |
|---|---|
| Авто-протоколы | Протокол встречи → Google Docs |
| Задачи и summary | 5 сценариев анализа: авто/встреча/продажи/интервью/лекция |
| Telegram-бот | Отправил голосовое → получил summary |
| Сайт drag&drop | Загрузил файл → получил документ |
| Интеграции | Jira, Google Docs/Sheets |

## Статус

| Компонент | Статус |
|---|---|
| 🌐 Сайт (Netlify) | ✅ Живой — [voice2action-site.netlify.app](https://voice2action-site.netlify.app/) |
| 🔌 FastAPI Backend (Render) | ⚠️ Free-тир Render сейчас не поднят — код рабочий, деплой требует повторного запуска |
| 🤖 Telegram-бот | Код готов (`telegram-bot/bot.py`), актуальность деплоя не подтверждена |
| 🧠 Yandex SpeechKit + YandexGPT | ✅ Рабочая интеграция в коде |
| 📝 Google Docs/Sheets API | ✅ Автоэкспорт реализован |

## Технический стек

- **Backend:** Python 3.13, FastAPI, Yandex SpeechKit (REST), YandexGPT (`yandexgpt-lite`), Google Docs/Sheets API, SQLite
- **Frontend:** HTML/CSS/JS, деплой на Netlify
- **Бот:** python-telegram-bot
- **Хостинг:** Render (backend, free tier) + Netlify (frontend) — бюджет $0/мес

## Как запустить backend локально

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # заполнить YANDEX_API_KEY, YANDEX_FOLDER_ID и т.д.
uvicorn main:app --reload
```

## Структура репозитория

```
├── index.html, features.html, pricing.html, contact.html   — сайт
├── css/, js/                                                — стили и логика сайта
├── backend/                                                 — FastAPI backend (Yandex STT + GPT)
│   ├── main.py
│   ├── services/                                            — yandex_stt, yandex_gpt, gdocs_service, jira_service
│   └── requirements.txt
└── telegram-bot/                                            — Telegram-бот
    └── bot.py
```

## Roadmap

| Этап | Статус |
|---|---|
| MVP: сайт + backend + бот | ✅ Готово |
| Реальная обработка через Yandex SpeechKit + YandexGPT | ✅ Готово |
| Личный кабинет | 📋 Не начато |
