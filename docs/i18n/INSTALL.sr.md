# Instalacija Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · **Srpski** · [Русский](INSTALL.ru.md) · [Українська](INSTALL.uk.md)

[Sajt projekta](https://looks-right.github.io/sr/) · [Pregled](README.sr.md) · [Puno uputstvo na engleskom](../../INSTALL.md) · [Pomoć i Issues](../../SUPPORT.md)

## 1. Izaberi jednu arhivu

| Aplikacija | Verzija 1.0.1 | Stalni Stable link | Sadržaj |
|---|---|---|---|
| Gemini (veb/telefon) i obični četovi (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 ravnih Markdown fajlova bez CSV-a (`SKILL.md` + `01`–`09`, uključujući EU/UK dostave) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Folder `looks-right/` sa svih 84 fajla (vodiči, 9 CSV tabela, pravila za pregledač) |

Za Gemini ne koristi **Code → Download ZIP** — preuzmi direktno fajl iz tabele iznad. [SHA-256 sume](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Kanali izdanja:** stabilna izdanja (`1.0.1`, **Latest**) uvek stoje iza stalnih linkova iznad. Numerisane **Beta** verzije (`major.minor.patch-beta.N`, **Pre-release**) nalaze se na [stranici Releases](https://github.com/almightypumpkin/looks-right/releases) i nikada ne menjaju Stable linkove.

## 2. Instalacija po aplikaciji

### Gemini (pregledač i telefon)
1. Preuzmi [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) i ne raspakuj ga.
2. Otvori [gemini.google.com](https://gemini.google.com/) u pregledaču na istom nalogu koji koristiš na telefonu.
3. Otvori **Meni → Customize → Skills**. Ako već postoji stari `looks-right`, prvo ga obriši i osveži stranicu.
4. Klikni **Create → Upload**, izaberi ZIP, proveri da je ime `looks-right` i sačuvaj.
5. U novom četu ukucaj **`@`** i izaberi stavku **`looks-right`** iz menija *(Gemini je prebacio skill-ove i konektore sa `/` na `@` — izaberi iz padajućeg menija umesto da nalepiš običan tekst)*.

> **Poznat Gemini bag (`Share skill` → `No files found`):** nemoj kliknuti *Share skill*, jer to prebacuje paket na Google Drive i ukida pristup pratećim fajlovima skilla. Umesto toga podeli link ka [ovoj stranici](https://looks-right.github.io/sr/) ili direktan GitHub link na ZIP. Rešenje ako se desi: obriši skill, osveži stranicu i otpremi ZIP ponovo bez deljenja.

> **Provera stranica proizvoda u Gemini-ju:** kada Looks Right na kraju pretrage ponudi 1–3 linka da ih vratiš u čet, nalepi ih nazad u isti razgovor kako bi Gemini čitač direktno očitao šifru artikla (SKU), boju, deklaraciju i veličine (aktuelnu cenu na sniženju i dostupnost broja ipak proveri u pregledaču ili pošalji snimak ekrana).

### Obični četovi (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Raspakuj [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Kopiraj tekst `SKILL.md` (ispod `---`) u **Instructions / System Prompt**.
3. Otpremi 9 fajlova `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` u **Knowledge / Files**.

### CLI i agent alati (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Instalacija jednom komandom (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude veb:** otpremi standardni ZIP u **Skills / Plugins → Upload**.

## 3. Opcioni konektori (Drive, veb pretraga, memorija)
- **Gemini:** poveži **Google Workspace** u **Settings → Connected Apps** (zahteva uključenu **Gemini Apps Activity**). U četu navedi `@Google Drive <tačno ime fajla>` ili koristi `+ → Add from Drive`.
- **Claude:** uključi `+ → Web search`, **Google Drive** u **Connectors** i **Code execution** u podešavanjima.
- **ChatGPT:** poveži **Google Drive** u **Settings → Apps & Connectors** i po želji uključi **Memory**.

## 4. Prva poruka i brza provera

> Koristi Looks Right da mi pomogneš oko izbora odeće i obuće — pokaži mi odakle da počnemo.

Da proveriš da li su i prateći fajlovi čitljivi, u novom četu bez veb pretrage izaberi skill i zatraži verziju iz `SKILL.md` i prvi ID iz `online-leads`. Očekivano: **`1.0.1`** i **`US-006`**.
