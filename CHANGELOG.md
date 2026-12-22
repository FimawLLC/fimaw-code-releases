# Changelog

## Desktop `v3.18.58` (2026-12-22)
- WhatsApp paired-device instant welcome message listing available workspaces & quick commands.
- Added 1-click **Send Test Message**, **Create & Enable WhatsApp Group**, and live participating group list with Enable/Disable switches inside Bots Settings.
- Fixed Baileys 7.x `@lid` owner JID resolution and allowed owner slash commands (`/enable`, `/help`, `/status`, `/workspace`) in groups without requiring `@mention`.
- Silenced destructive error toast/banner in Web Remote Control dialog when disabled in build, and fixed RTL dropdown overflow in WhatsApp Settings.
- **SHA-256:** `7ae91e35bff396b3d2b7c375fdaba55368a7123f68882df7ea26aad8491c3ef1`

## Desktop `v3.18.57` (2026-12-22)
- Added Hybrid WhatsApp integration: Multi-Account QR pairing (`@whiskeysockets/baileys`) + Official Meta WhatsApp Business Cloud API relay (`https://code.fimaw.com`).
- Added WhatsApp Group collaboration (`/enable`, `@mention`/quoted reply routing, Manager role enforcement, Team Allowlist, anti-loop sibling protection, and live group switching UI).
- Updated Mobile Remote Control dialog with WhatsApp quick entry and clean QR unavailability guidance when Web Remote Control relay is disabled.
- **SHA-256:** `c37d8452da84234a094e483a512372bfda6c13770e700cc0c0b6ef10f1418652`

## Desktop `v3.18.56` (2026-12-22)
- Initial Windows x64 NSIS desktop installer & commercial Fimaw provider configuration.

## Standalone CLI `cli-v0.17.1` (2026-12-22)
- Windows x64 (`fimawcode-windows-x64.exe`) and Linux x64 (`fimawcode-linux-x64`) standalone Single Executable Applications.
