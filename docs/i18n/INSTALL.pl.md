# Instalacja Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · **Polski** · [Srpski](INSTALL.sr.md) · [Русский](INSTALL.ru.md) · [Українська](INSTALL.uk.md)

[Strona projektu](https://looks-right.github.io/pl/) · [Przegląd](README.pl.md) · [Pełna instrukcja po angielsku](../../INSTALL.md) · [Pomoc i Issues](../../SUPPORT.md)

## 1. Wybierz jeden plik

| Aplikacja | Wersja 1.0.1 | Stały link Stable | Zawartość |
|---|---|---|---|
| Gemini (przeglądarka/telefon) i zwykłe czaty (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 płaskich plików Markdown bez CSV (`SKILL.md` + `01`–`09`, w tym dostawy UE/UK) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Folder `looks-right/` ze wszystkimi 84 plikami (poradniki, 9 CSV, reguły przeglądarki) |

Dla Gemini nie używaj **Code → Download ZIP** — pobierz bezpośrednio plik powyżej. [Sumy SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Kanały wydań:** stabilne wydania (`1.0.1`, **Latest**) zawsze zasilają stałe linki powyżej. Numerowane wersje **Beta** (`major.minor.patch-beta.N`, **Pre-release**) znajdują się na [stronie Releases](https://github.com/almightypumpkin/looks-right/releases) i nigdy nie nadpisują wersji Stable.

## 2. Instalacja według aplikacji

### Gemini (przeglądarka i telefon)
1. Pobierz [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) bez rozpakowywania.
2. Otwórz [gemini.google.com](https://gemini.google.com/) w przeglądarce na tym samym koncie co w aplikacji mobilnej.
3. Wejdź w **Menu → Dostosuj (Customize) → Skills**. Jeśli masz starszą kopię `looks-right`, najpierw ją usuń i odśwież stronę.
4. Wybierz **Utwórz → Prześlij (Upload)**, wskaż plik ZIP, upewnij się, że nazwa to `looks-right`, i zapisz.
5. W nowym czacie wpisz **`@`** i wybierz pozycję **`looks-right`** z menu *(w Gemini skille i konektory przeniesiono z `/` na `@` — wybierz pozycję z listy zamiast wklejać zwykły tekst)*.

> **Znany błąd Gemini (`Share skill` → `No files found`):** nie klikaj *Share skill* — przenosi to pakiet na Dysk Google i pozbawia czat dostępu do plików źródłowych skilla. Udostępniaj zamiast tego link do [tej strony](https://looks-right.github.io/pl/) albo bezpośredni link do ZIP-a na GitHubie. Naprawa: usuń skill, odśwież stronę i wgraj ZIP ponownie bez udostępniania.

> **Sprawdzanie kart produktów w Gemini:** gdy Looks Right poda na końcu 1–3 linki do odesłania, wklej je z powrotem do tego samego czatu, aby czytnik URL Gemini sprawdził kod SKU, kolor, skład i tabelę rozmiarów (bieżącą cenę promocyjną i aktywne rozmiary sprawdź w przeglądarce albo prześlij zrzut ekranu).

### Zwykłe czaty (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Rozpakuj [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Wklej treść `SKILL.md` (poniżej `---`) w pole **Instrukcje / System Prompt**.
3. Wgraj 9 plików `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` do sekcji **Wiedza / Pliki**.

### CLI i narzędzia agentowe (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Instalacja jednym poleceniem (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web:** prześlij standardowy ZIP w **Skills / Plugins → Upload**.

## 3. Opcjonalne konektory (Dysk, wyszukiwarka, pamięć)
- **Gemini:** włącz **Google Workspace** w **Ustawienia → Połączone aplikacje** (wymaga włączonej **Aktywności w aplikacjach Gemini**). W czacie podaj `@Google Drive <dokładna nazwa pliku>` albo użyj `+ → Dodaj z Dysku`.
- **Claude:** włącz `+ → Web search`, **Google Drive** w **Connectors** oraz **Code execution** w ustawieniach.
- **ChatGPT:** połącz **Google Drive** w **Ustawienia → Apps & Connectors** i opcjonalnie włącz **Memory**.

## 4. Pierwsza wiadomość i szybki test

> Użyj skilla Looks Right, aby pomóc mi dobrać ubrania i buty — pokaż, od czego zaczniemy.

Aby upewnić się, że czytane są także pliki referencyjne, w nowym czacie bez wyszukiwania w sieci wybierz skill i poproś o wersję z `SKILL.md` oraz pierwsze ID z `online-leads`. Oczekiwany wynik: **`1.0.1`** oraz **`US-006`**.
