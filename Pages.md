# Публикация пользовательской документации (GitHub Pages)

## 1. Ссылки
* **Публичный сайт документации:** [https://kemillus.github.io/project/](https://kemillus.github.io/project/)
* **Пример успешного (зелёного) прогона CI/CD в Actions:** [Deploy docs to GitHub Pages](https://github.com/Kemillus/project/actions/runs/47871297344/job/146824741270)
* **Исходный код workflow:** [`.github/workflows/pages.yml`](https://github.com/Kemillus/project/blob/main/.github/workflows/pages.yml)

## 2. Структура пользовательской документации (`docs/`)
Вся документация для конечных пользователей размещена в каталоге `docs/` и автоматически собирается генератором Jekyll при каждом пуше в ветку `main`:
* `docs/index.md` — главная страница: назначение **HabitTrackerBot**, целевая аудитория и навигация по разделам.
* `docs/quick-start.md` — быстрый старт: запуск бота в Telegram, создание первой привычки и базовая отметка выполнения.
* `docs/user-guide.md` — руководство пользователя: подробное описание команд (`/start`, `/help`, `/add`, `/list`, `/stats`), управление списком и просмотр серий.
* `docs/faq.md` — ответы на частые вопросы и инструкции по решению типичных проблем с уведомлениями.


