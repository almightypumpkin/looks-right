# Looks Right · Data Refresh Log

Tracks store, delivery and forwarding data updates published without changing the skill logic version (`metadata.version`).

- **Agent tools** (`npx skills update`, Claude Code Marketplace, Codex, Antigravity, Gemini CLI) receive data refreshes directly from `main`.
- **Gemini Apps and manual ZIP users** receive the latest data snapshot via the rolling aliases `/releases/latest/download/looks-right-gemini.zip` and `looks-right.zip` (while versioned `*-v<VER>.zip` archives remain frozen snapshots of each logic release).

## Updates

- **2026-12-19** (`v1.0.0`): Initial baseline snapshot across 48 European markets, UK, Ukraine (`UA` domestic retail + 5 US/UK/EU forwarders), Serbia/Adriatic, and US/JP/CA/CN international leads.
