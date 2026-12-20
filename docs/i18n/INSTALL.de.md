# Looks Right installieren

**Deutsch** · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · [Srpski](INSTALL.sr.md) · [Русский](INSTALL.ru.md) · [Українська](INSTALL.uk.md)

[Website](https://looks-right.github.io/de/) · [Übersicht](README.de.md) · [Englische Vollversion](../../INSTALL.md) · [Hilfe & Issues](../../SUPPORT.md)

## 1. Das richtige Paket wählen

| App | Version 1.0.1 | Dauerhafter Stable-Link | Inhalt |
|---|---|---|---|
| Gemini (Web/Mobil) & Standard-Chats (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 flache Markdown-Dateien ohne CSV (`SKILL.md` + `01`–`09`, inkl. EU/UK-Versandbedingungen) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Ordner `looks-right/` mit allen 84 Dateien (Guides, 9 CSV-Tabellen, Browser-Regeln) |

Nutze nicht **Code → Download ZIP** für Gemini — lade direkt eine der Release-Dateien oben. [SHA-256-Prüfsummen](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Kanäle:** Stable-Releases (`1.0.1`, **Latest**) speisen die dauerhaften Links. Vorabversionen (`major.minor.patch-beta.N`, **Pre-release**) liegen auf der [Releases-Seite](https://github.com/almightypumpkin/looks-right/releases) und überschreiben Stable nie.

## 2. Installation nach App

### Gemini (Browser & Mobil)
1. Lade [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) herunter (nicht entpacken).
2. Öffne [gemini.google.com](https://gemini.google.com/) im Browser mit demselben Konto wie in der App.
3. Öffne **Menü → Anpassen (Customize) → Skills** und lösche eine ältere `looks-right`-Kopie (danach Seite neu laden).
4. Wähle **Erstellen → Hochladen**, lade das ZIP hoch, prüfe den Namen `looks-right` und speichere.
5. Tippe in einem neuen Chat **`@`** und wähle den Eintrag **`looks-right`** aus dem Menü *(Gemini nutzt jetzt `@` statt `/` für Skills und Konnektoren)*.

> **Bekannter Gemini-Bug (`Share skill` → `No files found`):** Klicke nicht auf *Share skill* — das verschiebt das Paket auf Google Drive, wodurch der Chat den Zugriff auf die Referenzdateien verliert. Teile stattdessen den Link zu [dieser Seite](https://looks-right.github.io/de/) oder den direkten GitHub-ZIP-Link. Zum Beheben: Skill löschen, Seite neu laden und das ZIP neu hochladen, ohne es zu teilen.

> **Produktkarten in Gemini prüfen:** Wenn Looks Right am Ende einer Suche 1–3 Produktlinks zum Zurücksenden ausgibt, füge sie direkt wieder in denselben Chat ein — der URL-Reader von Gemini liest Artikelnummer, Farbe, Material und Größentabelle direkt aus (prüfe den aktuellen Preis und verfügbare Größen trotzdem kurz im Browser oder per Screenshot).

### Standard-Chats (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Entpacke [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Kopiere den Text von `SKILL.md` (unterhalb von `---`) in **Anweisungen / System Prompt**.
3. Lade `01-fit-and-materials.md` bis `09-forwarding-east-caucasus.md` in **Wissen / Dateien** hoch.

### CLI & Agent-Apps (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Ein-Befehl-Installation (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude Web:** Standard-ZIP über **Skills / Plugins → Upload** hochladen.

## 3. Optionale Konnektoren (Drive, Websuche, Speicher)
- **Gemini:** Aktiviere **Google Workspace** unter **Einstellungen → Verbundene Apps** (erfordert eingeschaltete **Gemini-Apps-Aktivitäten**). Verweise im Chat direkt mit `@Google Drive <Dateiname>` auf deine Größendatei oder nutze `+ → Aus Drive hinzufügen`.
- **Claude:** Aktiviere `+ → Web search`, optional **Google Drive** unter **Connectors** und **Code execution** in den Einstellungen.
- **ChatGPT:** Optional **Google Drive** unter **Einstellungen → Apps & Connectors** und **Memory** aktivieren.

## 4. Erste Nachricht & Funktionstest

> Nutze Looks Right, um mir bei Kleidung und Schuhen zu helfen — zeig mir, wo wir anfangen können.

Um zu prüfen, ob auch die Referenzdateien lesbar sind, wähle den Skill in einem neuen Chat ohne Websuche und frage nach der Version in `SKILL.md` sowie der ersten Daten-ID in `online-leads`. Erwartetes Ergebnis: **`1.0.1`** und **`US-006`**.
