# Installer Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · [Español](INSTALL.es.md) · **Français** · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · [Русский](INSTALL.ru.md) · [Srpski](INSTALL.sr.md) · [Українська](INSTALL.uk.md)

[Site web](https://looks-right.github.io/fr/) · [Présentation](README.fr.md) · [Guide complet en anglais](../../INSTALL.md) · [Aide & Issues](../../SUPPORT.md)

## 1. Choisir une archive

| Application | Version 1.0.1 | Lien stable permanent | Contenu |
|---|---|---|---|
| Gemini (web/mobile) & chats classiques (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 fichiers Markdown plats sans CSV (`SKILL.md` + `01`–`09`, livraisons UE/UK incluses) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Dossier `looks-right/` avec les 84 fichiers (guides, 9 CSV, règles navigateur) |

N’utilisez pas **Code → Download ZIP** pour Gemini : téléchargez directement l’une des archives ci-dessus. [Sommes SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Canaux de publication :** les versions stables (`1.0.1`, **Latest**) alimentent toujours les liens permanents ci-dessus. Les versions **Bêta** numérotées (`major.minor.patch-beta.N`, **Pre-release**) se trouvent sur la [page Releases](https://github.com/almightypumpkin/looks-right/releases) et ne remplacent jamais Stable.

## 2. Installation par plateforme

### Gemini (navigateur et mobile)
1. Téléchargez [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) sans le décompresser.
2. Ouvrez [gemini.google.com](https://gemini.google.com/) dans un navigateur avec le même compte que sur mobile.
3. Allez dans **Menu → Personnaliser (Customize) → Skills**. Si une ancienne version de `looks-right` existe, supprimez-la d’abord et rechargez la page.
4. Cliquez sur **Créer → Importer (Upload)**, sélectionnez le ZIP, vérifiez le nom `looks-right` et enregistrez.
5. Dans une nouvelle conversation, tapez **`@`** et sélectionnez l’option **`looks-right`** dans le menu *(Gemini a remplacé `/` par `@` pour les skills et connecteurs)*.

> **Bug connu de Gemini (`Share skill` → `No files found`) :** ne cliquez pas sur *Share skill* — cela déplace l’archive vers Google Drive et prive le chat de l’accès aux fichiers de référence. Partagez plutôt le lien vers [cette page](https://looks-right.github.io/fr/) ou le lien GitHub direct vers le ZIP. Pour réparer un skill bloqué : supprimez-le, rechargez la page et importez-le à nouveau sans le partager.

> **Vérifier les fiches produits dans Gemini :** quand Looks Right renvoie 1 à 3 liens à renvoyer en fin de recherche, collez-les directement dans le même chat afin que le lecteur d’URL de Gemini vérifie référence, couleur, matière et grille de tailles (vérifiez le prix actuel et les tailles actives dans votre navigateur ou via une capture d’écran).

### Chats classiques (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Décompressez [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Copiez le texte de `SKILL.md` (sous `---`) dans **Instructions / System Prompt**.
3. Importez `01-fit-and-materials.md` à `09-forwarding-east-caucasus.md` dans **Connaissances / Fichiers**.

### CLI et agents (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Installation en une commande (`skills.sh`) :** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace :** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web :** importez le ZIP standard via **Skills / Plugins → Upload**.

## 3. Connecteurs optionnels (Drive, recherche web, mémoire)
- **Gemini :** activez **Google Workspace** dans **Paramètres → Applications connectées** (nécessite **Activité dans les applications Gemini** activée). Citez votre fichier via `@Google Drive <nom exact>` ou utilisez `+ → Ajouter depuis Drive`.
- **Claude :** activez `+ → Web search`, **Google Drive** dans **Connectors** et **Code execution** dans les paramètres.
- **ChatGPT :** connectez **Google Drive** dans **Paramètres → Apps & Connectors** et activez **Memory** si souhaité.

## 4. Premier message et vérification

> Utilisez Looks Right pour m’aider à choisir vêtements et chaussures — montrez-moi par où commencer.

Pour vérifier que les fichiers de référence sont bien lus, sélectionnez le skill dans un nouveau chat sans recherche web et demandez la version dans `SKILL.md` ainsi que le premier identifiant de `online-leads`. Résultat attendu : **`1.0.1`** et **`US-006`**.
