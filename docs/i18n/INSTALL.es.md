# Instalar Looks Right

[Deutsch](INSTALL.de.md) · [English](../../INSTALL.md) · **Español** · [Français](INSTALL.fr.md) · [Italiano](INSTALL.it.md) · [Polski](INSTALL.pl.md) · [Русский](INSTALL.ru.md) · [Srpski](INSTALL.sr.md) · [Українська](INSTALL.uk.md)

[Sitio web](https://looks-right.github.io/es/) · [Descripción general](README.es.md) · [Guía completa en inglés](../../INSTALL.md) · [Ayuda e Issues](../../SUPPORT.md)

## 1. Elige un archivo

| Aplicación | Versión 1.0.1 | Enlace estable permanente | Contenido |
|---|---|---|---|
| Gemini (web/móvil) y chats estándar (Gems, Custom GPTs, Claude/ChatGPT Projects) | [looks-right-gemini-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-gemini-v1.0.1.zip) | [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) | 10 archivos Markdown planos sin CSV (`SKILL.md` + `01`–`09`, con envíos UE/UK) |
| ChatGPT Skills, Claude, Codex, Antigravity, Gemini CLI | [looks-right-v1.0.1.zip](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/looks-right-v1.0.1.zip) | [looks-right.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right.zip) | Carpeta `looks-right/` con los 84 archivos (guías, 9 CSV y recetas de navegador) |

No uses **Code → Download ZIP** para Gemini; descarga directamente uno de los archivos de arriba. [Sumas SHA-256](https://github.com/almightypumpkin/looks-right/releases/download/v1.0.1/SHA256SUMS.txt)

**Canales de actualización:** las versiones estables (`1.0.1`, **Latest**) siempre alimentan los enlaces permanentes de arriba. Las versiones **Beta** numeradas (`major.minor.patch-beta.N`, **Pre-release**) están en la [página de Releases](https://github.com/almightypumpkin/looks-right/releases) y nunca sobrescriben Stable.

## 2. Instalación por plataforma

### Gemini (navegador y móvil)
1. Guarda [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip) sin descomprimirlo.
2. Abre [gemini.google.com](https://gemini.google.com/) en el navegador con la misma cuenta que usas en el móvil.
3. Ve a **Menú → Personalizar (Customize) → Skills**. Si existe una versión anterior de `looks-right`, bórrala primero y recarga la página.
4. Pulsa **Crear → Subir**, selecciona el ZIP, comprueba que el nombre sea `looks-right` y guarda.
5. En un chat nuevo, escribe **`@`** y selecciona la opción **`looks-right`** del menú *(Gemini sustituyó `/` por `@` para skills y conectores)*.

> **Error conocido de Gemini (`Share skill` → `No files found`):** no pulses *Share skill*, ya que mueve el paquete a Google Drive y deja al chat sin acceso a los archivos de referencia. Comparte en su lugar el enlace a [esta página](https://looks-right.github.io/es/) o el enlace directo al ZIP en GitHub. Si ya ocurrió: borra el skill, recarga la página y súbelo de nuevo sin compartirlo.

> **Comprobar fichas de tienda en Gemini:** cuando Looks Right devuelva un bloque corto de 1–3 enlaces al final de una búsqueda, pégalo de vuelta en el mismo chat para que el lector de URL de Gemini verifique SKU, color, composición y tallas (revisa el precio actual y tallas activas en el navegador o con captura de pantalla).

### Chats estándar (Gems, Custom GPTs, Claude/ChatGPT Projects, Open WebUI)
1. Descomprime [looks-right-gemini.zip](https://github.com/almightypumpkin/looks-right/releases/latest/download/looks-right-gemini.zip).
2. Copia el texto de `SKILL.md` (debajo de `---`) en **Instrucciones / System Prompt**.
3. Sube los 9 archivos `01-fit-and-materials.md` … `09-forwarding-east-caucasus.md` en **Conocimiento / Archivos**.

### CLI y agentes (Codex, Cursor, Claude Code, Antigravity, Gemini CLI)
- **Instalación en un comando (`skills.sh`):** `npx skills add almightypumpkin/looks-right`
- **Claude Code Marketplace:** `/plugin marketplace add almightypumpkin/looks-right` → `/plugin install looks-right@looks-right`
- **ChatGPT Skills / Claude web:** sube el ZIP estándar desde **Skills / Plugins → Upload**.

## 3. Conectores opcionales (Drive, búsqueda web, memoria)
- **Gemini:** conecta **Google Workspace** en **Ajustes → Apps conectadas** (requiere **Actividad en las aplicaciones de Gemini** activada). Cita tus archivos con `@Google Drive <nombre exacto>` o usa `+ → Añadir desde Drive`.
- **Claude:** activa `+ → Web search`, **Google Drive** en **Connectors** y **Code execution** en ajustes.
- **ChatGPT:** conecta **Google Drive** en **Ajustes → Apps & Connectors** y activa **Memory** si lo deseas.

## 4. Primer mensaje y comprobación rápida

> Usa Looks Right para ayudarme a elegir ropa y calzado — muéstrame por dónde empezar.

Para comprobar que los archivos de referencia se leen correctamente, abre un chat nuevo sin búsqueda web, selecciona el skill y pide la versión de `SKILL.md` y el primer ID de `online-leads`. Debe responder **`1.0.1`** y **`US-006`**.
