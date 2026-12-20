# Installare Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · **Italiano** · [Polski](INSTALL.pl.md) · [Русский](INSTALL.ru.md) · [Srpski](INSTALL.sr.md) · [Українська](INSTALL.uk.md)

[Sito web](https://looks-right.github.io/it/) · [Panoramica](README.it.md) · [Guida completa in inglese](../../INSTALL.md) · [Supporto & Issues](../../SUPPORT.md)

## 1. Scegli il pacchetto

| App | Versione 1.0.1 | Link stabile permanente | Contenuto |
|---|---|---|---|
| Gemini (web/mobile) e chat standard (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 file Markdown piatti senza CSV (`SKILL.md` + `01`–`09`, incluse spedizioni UE/UK) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Cartella `looks-right/` con tutti gli 84 file (guide, 9 CSV, regole browser) |

Non usare **Code → Download ZIP** per Gemini: scarica direttamente uno dei file qui sopra. [Checksum SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Canali di rilascio:** le versioni stabili (`1.0.1`, **Latest**) alimentano sempre i link permanenti qui sopra. Le versioni **Beta** numerate (`major.minor.patch-beta.N`, **Pre-release**) sono nella [pagina Releases](https://github.com/almightypumpkin/looks-right/releases) e non sovrascrivono mai Stable.

## 2. Installazione per piattaforma

### Gemini (browser e mobile)
1. Scarica [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) senza decomprimerlo.
2. Apri [gemini.google.com](https://gemini.google.com/) nel browser con lo stesso account usato sull’app mobile.
3. Apri **Menu → Personalizza (Customize) → Skills**. Se esiste già una vecchia copia di `looks-right`, eliminala e ricarica la pagina.
4. Scegli **Crea → Carica (Upload)**, seleziona lo ZIP, controlla che il nome sia `looks-right` e salva.
5. In una nuova chat digita **`@`** e seleziona la voce **`looks-right`** dal menu *(Gemini ha sostituito `/` con `@` per skill e connettori)*.

> **Bug noto di Gemini (`Share skill` → `No files found`):** non cliccare su *Share skill*, perché sposta il pacchetto su Google Drive e toglie alla chat l’accesso ai file di riferimento. Condividi invece il link a [questa pagina](https://looks-right.github.io/it/) o il link diretto allo ZIP su GitHub. Se succede: elimina la skill, ricarica la pagina e importala di nuovo senza condividerla.

> **Verifica delle schede prodotto in Gemini:** quando Looks Right propone 1–3 link da rinviare al termine di una ricerca, incollali nella stessa chat così il lettore URL di Gemini controlla SKU, colore, materiali e taglie (controlla sempre il prezzo attuale e le taglie attive nel browser o con uno screenshot).

### Chat standard (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Decomprimi [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Copia il testo di `SKILL.md` (sotto `---`) in **Istruzioni / System Prompt**.
3. Carica i 9 file `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` in **Conoscenza / File**.

### CLI e agenti (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Installazione con un comando (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web:** carica lo ZIP standard da **Skills / Plugins → Upload**.

## 3. Connettori opzionali (Drive, ricerca web, memoria)
- **Gemini:** collega **Google Workspace** in **Impostazioni → App connesse** (richiede **Attività nelle app Gemini** attiva). Indica il file con `@Google Drive <nome esatto>` oppure usa `+ → Aggiungi da Drive`.
- **Claude:** attiva `+ → Web search`, **Google Drive** in **Connectors** e **Code execution** nelle impostazioni.
- **ChatGPT:** collega **Google Drive** in **Impostazioni → Apps & Connectors** e attiva **Memory** se utile.

## 4. Primo messaggio e verifica rapida

> Usa Looks Right per aiutarmi a scegliere abbigliamento e scarpe — mostrami da dove iniziare.

Per verificare che i file di riferimento siano leggibili, seleziona la skill in una nuova chat senza ricerca web e chiedi la versione in `SKILL.md` e il primo ID dati in `online-leads`. Risposta attesa: **`1.0.1`** e **`US-006`**.
