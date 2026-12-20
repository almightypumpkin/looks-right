# Встановлення Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · [Srpski](INSTALL.sr.md) · [Русский](INSTALL.ru.md) · **Українська**

[Сайт](https://looks-right.github.io/uk/) · [Огляд](README.uk.md) · [Повна інструкція англійською](../../INSTALL.md) · [Допомога та Issues](../../SUPPORT.md)

## 1. Оберіть один архів

| Застосунок | Версія 1.0.1 | Постійне Stable-посилання | Склад |
|---|---|---|---|
| Gemini (браузер/телефон) і звичайні чати (Gems, Custom GPT, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 плоских `.md`-файлів без CSV (`SKILL.md` + `01`–`09`, включно з умовами доставки ЄС/UK) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Тека `looks-right/` з усіма 84 файлами (гайди, 9 CSV, рецепти браузера) |

Не використовуйте **Code → Download ZIP** для Gemini — завантажуйте архів із таблиці вище. [Контрольні суми SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Канали оновлень:** стабільні версії (`1.0.1`, **Latest**) завжди завантажуються за постійними посиланнями. Пронумеровані **бета-збірки** (`major.minor.patch-beta.N`, **Pre-release**) розміщуються на [сторінці Releases](https://github.com/almightypumpkin/looks-right/releases) і не перезаписують Stable.

## 2. Встановлення за застосунками

### Gemini (браузер і телефон)
1. Збережіть [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) без розпакування.
2. Відкрийте [gemini.google.com](https://gemini.google.com/) у браузері під тим самим акаунтом, що й у мобільному застосунку.
3. Перейдіть у **Меню → Налаштувати (Customize) → Навички (Skills)**. Якщо вже є старий `looks-right`, спочатку видаліть його й оновіть сторінку.
4. Натисніть **Створити → Завантажити (Upload)**, оберіть ZIP, перевірте ім’я `looks-right` і збережіть.
5. У новому чаті введіть **`@`** та виберіть пункт **`looks-right`** із підказки *(Gemini переніс навички й конектори з `/` на `@` — вибирайте його з випадаючого меню, а не вставляйте звичайним текстом)*.

> **Відомий баг Gemini (`Share skill` → `No files found`):** не діліться навичкою через вбудовану кнопку *Share skill* — вона переносить пакет на Google Диск, після чого навичка втрачає доступ до своїх довідкових файлів. Натомість надішліть посилання на [сторінку проєкту](https://looks-right.github.io/uk/) або пряме посилання на ZIP із GitHub. Якщо це вже сталося: видаліть навичку, оновіть сторінку й завантажте ZIP заново, не натискаючи «Поділитися».

> **Перевірка карток магазинів у Gemini:** коли Looks Right наприкінці пошуку видає короткий блок із 1–3 посилань для пересилання назад, просто вставте його в той самий чат — вбудований переглядач посилань Gemini напряму перевірить артикул (SKU), колір, склад і розмірну сітку (актуальну ціну зі знижкою та доступність потрібного розміру все одно перевірте у браузері або надішліть скриншот).

### Звичайні чати (Gems, Custom GPT, Claude/ChatGPT Projects, Open WebUI)
1. Розпакуйте [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Скопіюйте текст `SKILL.md` (нижче блоку `---`) у поле **Інструкції / System Prompt**.
3. Завантажте 9 файлів `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` у **Знання / Файли**.

### CLI та агентні середовища (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Встановлення однією командою (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web:** завантажте основний ZIP у **Skills / Plugins → Upload**.

## 3. Конектори (Диск, пошук, пам’ять — за бажанням)
- **Gemini:** підключіть **Google Workspace** у **Налаштування → Підключені застосунки (Connected Apps)** *(обов’язково увімкніть **Історію дій у застосунках Gemini**)* і вказуйте файл через `@Google Drive <точна назва>`, або скористайтеся `+ → Додати з Google Диска`.
- **Claude:** увімкніть `+ → Web search`, **Google Drive** у **Connectors** і **Code execution** у налаштуваннях.
- **ChatGPT:** підключіть **Google Drive** у **Settings → Apps & Connectors** і за бажанням увімкніть **Memory**.

## 4. Перше повідомлення і перевірка

> Використай навичку Looks Right для підбору одягу та взуття — покажи, з чого почнемо.

Щоб переконатися, що читаються й довідкові файли (а не лише `SKILL.md`), виберіть навичку в новому чаті без вебпошуку та запитайте версію з `SKILL.md` і перший ідентифікатор даних з `online-leads`. Очікуються **`1.0.1`** і **`US-006`**.
