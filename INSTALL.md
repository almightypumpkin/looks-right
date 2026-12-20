# Install Looks Right

[Deutsch](docs/i18n/INSTALL.de.md) · **English** · [Español](docs/i18n/INSTALL.es.md) · [Français](docs/i18n/INSTALL.fr.md) · [Italiano](docs/i18n/INSTALL.it.md) · [Polski](docs/i18n/INSTALL.pl.md) · [Srpski](docs/i18n/INSTALL.sr.md) · [Русский](docs/i18n/INSTALL.ru.md) · [Українська](docs/i18n/INSTALL.uk.md)

[Website](https://looks-right.github.io/) · [Overview](README.md) · [Connectors & settings](#connect-files-web-search-and-memory-optional) · [Security](SECURITY.md)

## Choose one download

| App | Version 1.0.1 | Permanent latest link | What’s inside |
|---|---|---|---|
| ChatGPT Skills, Claude, Codex, Antigravity or Gemini CLI | [Standard ZIP](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Full skill (`looks-right/SKILL.md`, Markdown guides, 9 CSV tables, browser recipes) |
| Gemini (web/phone) & regular chats (Gems, Custom GPTs, Claude/ChatGPT Projects) | [Gemini & Chat ZIP](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 flat pure-Markdown files (`SKILL.md` at root + `01`–`09`, including full EU/UK online delivery terms, no CSVs) |

Use one of the two files above (bookmark the permanent latest link for future updates) or find them under **Assets** in the [release](https://github.com/almightypumpkin/looks-right/releases/tag/v1.0.1). GitHub’s **Source code** links and **Code → Download ZIP** contain the full repository rather than the Gemini-ready archive. [SHA-256 checksums](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Release channels:** Stable releases (`major.minor.patch`, currently **1.0.1**) are published as **Latest** and power the permanent links above. Early testers can optionally download numbered **Beta pre-releases** (`major.minor.patch-beta.N`) from the [Releases page](https://github.com/almightypumpkin/looks-right/releases) — pre-releases never overwrite the permanent Stable links.

**Upgrading from an earlier version?** Keep your old ZIP and personal notes separately. Delete or disable the earlier copy before importing 1.0.1 so only one copy is active at a time.

## Gemini on a phone or in a browser

1. Save the [Gemini & Chat ZIP](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) without unpacking it.
2. Open [Gemini](https://gemini.google.com/) in a browser. Sign in with the account you use in the mobile app.
3. Open **Menu → Customize → Skills**. If needed, look under **More** for **Customize**.
4. If an older `looks-right` skill already exists, delete it first and refresh the page.
5. Select **Create → Upload**, choose the ZIP and check that the name is `looks-right`. Select **Create**.
6. In a new chat, type `@` and choose `looks-right` *(Gemini replaced `/` with `@` for skills and connectors — pick the `looks-right` chip from the menu rather than pasting plain text)*.

If your phone does not offer the upload option, use a desktop browser with the same account. Web import, saving and live chat reading of bundled reference files have been verified in Gemini.

> **Known Gemini bug (`Share skill` → `No files found`):** As of 19 December 2026, clicking **Share skill** in Gemini moves the skill package to Google Drive and immediately breaks chat access to all bundled reference files (`No files found` / `missing_files`), even after **Replace skill**. **Do not share this skill with Gemini’s Share button** — send the [website page](https://looks-right.github.io/) or the [permanent GitHub ZIP link](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) instead so each person imports their own copy. If you already clicked Share (or hit `No files found`), delete the skill in **Customize → Skills** *(warning: deleting a shared skill removes it for recipients too)*, refresh the page, and upload the ZIP fresh without sharing it.

> **Tip for checking store cards in Gemini:** Gemini skills cannot silently fetch arbitrary URLs on their own. When Looks Right finishes a search with a short **copy-and-send-back** block of 1–3 product links, copy and paste it right back into the chat so Gemini’s user-URL reader can inspect the SKU, department, colour and size selector directly. Still glance at the live sale price and active size button in your browser (Gemini may read a cached snapshot), or send a screenshot of the selected size to confirm it.

[Google’s upload guide](https://support.google.com/gemini/answer/18977944?hl=en) · [iPhone](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DiOS&hl=en) · [Android](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DAndroid&hl=en)

## Regular chat assistants (Gemini Gems, Custom GPTs, Claude/ChatGPT Projects, Perplexity Spaces, Open WebUI)

1. Unzip the [Gemini & Chat ZIP](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) (10 flat `.md` files, no CSVs).
2. Copy the body of `SKILL.md` (below the `---` metadata header; under 7,500 characters, fitting the 8,000-char limit) into **Instructions / System Prompt**.
3. Upload the 9 knowledge files `01-fit-and-materials.md` through `09-forwarding-east-caucasus.md` to **Knowledge / Files** (fits 10-file limits cleanly).

## ChatGPT Skills and Claude

Keep the [standard ZIP](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) intact. Availability depends on the app and your workspace settings.

- **ChatGPT** — Open **Plugins → Skills → Add → Upload from your computer** and select the ZIP. [ChatGPT guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- **Claude** — Open **Plugins → Add → Upload plugin** and choose the ZIP. If you have **Customize**, open **Skills**, select **+**, then **Create skill → Upload a skill**. [Claude guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Codex, Antigravity, Claude Code and Gemini CLI

Install directly from GitHub (`main` always tracks the latest **Stable** release):

- **One-command Agent Skills CLI (`skills.sh` — Codex, Cursor, Claude Code, Antigravity, Gemini CLI):**
  ```bash
  npx skills add almightypumpkin/looks-right
  ```
- **Claude Code Plugin Marketplace:**
  ```text
  /plugin marketplace add almightypumpkin/looks-right
  /plugin install looks-right@looks-right
  ```
- **Manual ZIP install:** extract the entire `looks-right` folder from the [standard ZIP](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) into your project or user skills folder. Keep the reference files alongside the instructions.

| App | Expected path after extraction | First check |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/looks-right/SKILL.md` | Invoke `$looks-right` in a new session. |
| [Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills/looks-right/SKILL.md` | Run `/skills reload`. |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/looks-right/SKILL.md` | Check the list with `/skills`. |

## Connect files, web search and memory (optional)

Looks Right works out of the box for sizing, fabric checks, wardrobe photos and market guides. To read your personal sizing/wardrobe file from cloud storage or run live price checks, make sure these optional app settings are enabled:

- **Gemini (web & mobile):**
  - **Google Drive / Workspace:** open **Settings → Connected Apps** (or **Settings → Personal Intelligence → Connected Apps**) and connect **Google Workspace**. **Required prerequisite:** **Gemini Apps Activity** must be turned **ON** (Workspace/school accounts also need admin approval). In chat, reference your file explicitly with **`@Google Drive <exact filename>`** so Gemini reads the whole file rather than a brief memory snippet. Direct writing back to Drive is limited to supported Workspace plans; otherwise save the portable `fit-profile.json` or Markdown update manually.
  - **No-connector fallback:** tap **`+ → Add from Drive`** (or upload the file directly in chat) — works even if Workspace extensions or Activity history are turned off.
  - **Memory & Photos (optional):** check **Settings → Personal Intelligence → Memory summary** to remove outdated measurements; connect **Google Photos** under **Connected Apps** if you want Gemini to pull wardrobe photos without re-uploading.
- **Claude (`claude.ai` & mobile):**
  - **Web search:** click **`+ → Web search`** in chat (iOS: **Settings → Capabilities**; Team/Enterprise owners enable it under **Organization settings → Capabilities**).
  - **Google Drive:** open **Customize → Connectors** (or chat **`+ → Connectors → Manage connectors`**), connect **Google Drive**, then use **`+ → Add from Google Drive`** (Team/Enterprise requires Owner approval in **Organization settings → Connectors**).
  - **Exact math & downloadable exports:** enable **Settings → Features / Capabilities → Code execution and file creation**.
  - **Memory (optional):** **Settings → Memory → View and manage memory**.
- **ChatGPT (`chatgpt.com` & mobile):**
  - **Web search:** automatic in consumer chats (workspace admins control access in enterprise plans).
  - **Google Drive:** **Settings → Apps & Connectors** (or **Connectors**) → **Google Drive → Connect** (Workspace/Enterprise: Admin Console).
  - **Memory (optional):** **Settings → Personalization → Memory** (**Reference saved memories**).
- **Codex, Antigravity, Claude Code, Gemini CLI:**
  - Store personal `fit-profile.json` or wardrobe notes locally **outside** the skill folder — no cloud connector needed. Adding browser access (e.g. Claude in Chrome or Antigravity browser) unlocks JS-only catalogs and live mall branch-stock widgets.

## Try it

> Use Looks Right to help me choose clothes and shoes — show me where we can start.

To verify that reference files are actually readable (not just `SKILL.md`), select the skill (`@looks-right` in Gemini, or `/` in other apps) and ask in a fresh chat without using the web for the version in `SKILL.md` and the first data ID in `online-leads` (inside `05-global-online.md` in the Gemini/Chat ZIP, or `online-leads.csv` in the standard ZIP). Expect **1.0.1** and **US-006**.

To roll back, disable this copy and restore the previous one. [Get help](SUPPORT.md)
