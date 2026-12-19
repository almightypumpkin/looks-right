# Установка Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · [Srpski](INSTALL.sr.md) · **Русский** · [Українська](INSTALL.uk.md)

[Обзор](README.ru.md) · [Полная версия на английском](../../INSTALL.md) · [Помощь и Issues](../../SUPPORT.md)

## 1. Выберите один архив

| Приложение | Версия 1.0.0 | Вечная ссылка Stable | Состав |
|---|---|---|---|
| Gemini (браузер/телефон) и обычные чаты (Gems, Custom GPT, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.0.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.0/looks-right-gemini-v1.0.0.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 плоских `.md`-файлов без CSV (`SKILL.md` + `01`–`09`, включая полные условия доставки по ЕС и UK) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.0.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.0/looks-right-v1.0.0.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Папка `looks-right/` со всеми 84 файлами (гайды, 9 CSV, рецепты браузера) |

Не используйте **Code → Download ZIP** для Gemini — скачивайте архив из таблицы выше. [Контрольные суммы SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.0/SHA256SUMS.txt)

**Каналы обновлений:** стабильные версии (`1.0.0`, **Latest**) всегда доступны по вечным ссылкам. Пронумерованные **бета-сборки** (`major.minor.patch-beta.N`, **Pre-release**) лежат на [странице релизов](https://github.com/almightypumpkin/looks-right/releases) и не подменяют Stable.

## 2. Установка по приложениям

### Gemini (браузер и телефон)
1. Сохраните [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) без распаковки.
2. Откройте [gemini.google.com](https://gemini.google.com/) в браузере под тем же аккаунтом, что в приложении.
3. Откройте **Меню → Настроить (Customize) → Навыки (Skills)**. Если в списке есть старый `looks-right`, сначала удалите его и обновите страницу.
4. Нажмите **Создать → Загрузить**, выберите архив, проверьте имя `looks-right` и сохраните.
5. В новом чате введите **`@`** и выберите чип **`looks-right`** *(Gemini перенёс навыки и коннекторы с `/` на `@` — выбирайте чип из меню, а не вставляйте текстом)*.

> **Известный баг Gemini (`Share skill` → `No files found`):** не делитесь навыком через кнопку *Share skill* — она переносит пакет на Google Диск и ломает чтение всех справочников. Отправляйте прямую ссылку на ZIP с GitHub. Если ошибка уже возникла: удалите навык, обновите страницу и загрузите ZIP заново без шаринга.

> **Проверка карточек магазинов в Gemini:** когда Looks Right в конце поиска выдаёт короткий блок из 1–3 ссылок для пересылки обратно, просто вставьте его в этот же чат — читалка Gemini откроет карточки напрямую и проверит SKU, цвет, состав и сетку (живую скидку и активность кнопки размера всё равно сверьте глазами или пришлите скриншот).

### Обычные чаты (Gems, Custom GPT, Claude/ChatGPT Projects, Open WebUI)
1. Распакуйте [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Скопируйте тело `SKILL.md` (ниже `---`) в **Инструкции / System Prompt**.
3. Загрузите 9 файлов `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` в **Знания / Файлы**.

### CLI и агентские среды (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Установка одной командой (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web:** загрузите основной ZIP в **Skills / Plugins → Upload**.

## 3. Коннекторы (Диск, поиск, память — по желанию)
- **Gemini:** подключите **Google Workspace** в **Настройки → Connected Apps** *(обязательно включите **Историю действий в приложениях Gemini**)* и указывайте файл через `@Google Drive <точное имя>`, либо используйте `+ → Добавить с Google Диска`.
- **Claude:** включите `+ → Web search`, **Google Drive** в **Connectors** и **Code execution** в настройках.
- **ChatGPT:** подключите **Google Drive** в **Settings → Apps & Connectors** и при желании включите **Memory**.

## 4. Первая проверка
Выберите навык в новом чате и спросите без интернета версию из `SKILL.md` и первый идентификатор данных из `online-leads`. Ожидаются **`1.0.0`** и **`US-006`**.
