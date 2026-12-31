# Fimaw Code — Official Releases

Official public distribution repository for **Fimaw Code Desktop** and **Fimaw Code CLI**.

> Policy: Only the **latest stable release** for each product is retained on GitHub and on [code.fimaw.com/download](https://code.fimaw.com/download). Older releases are removed automatically when a new version ships.

---

## Latest Stable Releases

| Product | Platform | Version | Size | Download |
| --- | --- | --- | --- | --- |
| **Fimaw Code Desktop** | Windows (`x64`) | **`v4.0.12`** | 193.2 MiB | [GitHub Release](https://github.com/FimawLLC/fimaw-code-releases/releases/tag/v4.0.12) · [Direct Mirror](https://code.fimaw.com/releases/fimawcode-4.0.12-win-x64.exe) |
| **Fimaw Code CLI (`fimaw`)** | Windows (`x64`) | **`v4.0.1`** | 225.1 MiB | [GitHub Release](https://github.com/FimawLLC/fimaw-code-releases/releases/tag/cli-v4.0.1) · [Direct Mirror](https://code.fimaw.com/cli/fimawcode-windows-x64.exe) |

---

## Desktop `v4.0.12` Highlights

- **Sidebar `Home` button** placed right above **Coding** and **CoWork** to jump straight back to the default welcome screen.
- **Refined dark-blue themes:** deeper Midnight Sapphire for **Coding** and brighter luminous Ocean Slate glass for **CoWork**.
- **Welcome & Composer polish:** floating transparent official logo with soft radial blue glow (no dark square box), balanced vertical centering (zero clipping on 720p/768p displays), and a single frosted-blue glass border around the composer card.
- **Strict per-mode isolation:** **Projects** and **Task list** are filtered separately for **Coding** vs **CoWork**.
- **Live Fimaw Credits (FC):** single authoritative FC balance meter and updated quota-exhausted messaging across all 6 locales.
- **Smooth auto-updater:** SHA-512 verified updates served with full `HTTP 206 Partial Content` range support from `code.fimaw.com`.

### Desktop Checksums (SHA-256)
- `fimawcode-4.0.12-win-x64.exe`: `94a8a23d9e07cbfa4a771142d207fd998c8b753a9a1883748fb884c037807951`
- `fimawcode-4.0.12-win-x64.exe.blockmap`: `1caffa8215f74df2525bd4e4051245c886a6ac8ef384827c462397873ff14f80`

---

## CLI `v4.0.1` Checksum (SHA-256)
- `fimawcode-windows-x64.exe`: `454bbcaa90ffa3bcd6dd8e2a2c4cdcb91cf974a9641909a49d6c5b6a0275090f`

---

## Feedback, Bug Reports & Support

- **In-app:** Open **Help / Submit feedback** inside Fimaw Code Desktop — reports are saved to our console and automatically mirrored (with PII, emails, IPs, and tokens redacted) to [GitHub Issues](https://github.com/FimawLLC/fimaw-code-releases/issues).
- **Direct:** [Open an issue](https://github.com/FimawLLC/fimaw-code-releases/issues) or visit [code.fimaw.com](https://code.fimaw.com).
- **Security vulnerabilities:** Please report privately through the [contact form](https://code.fimaw.com/contact) (never post secrets or vulnerabilities publicly).

---

*Built and published by **Fimaw LLC** — [code.fimaw.com](https://code.fimaw.com).*

---

## Multi-Platform Packaging Matrix

| OS | Formats Configured | Status |
| --- | --- | --- |
| **Windows (`x64`)** | `.exe` (NSIS) + `.blockmap` + `latest.yml` | **Live (`v4.0.12`)** |
| **macOS (`arm64` & `x64`)** | `.dmg`, `.pkg`, `.zip` | Workflow ready (`fimawcode-release.yml`) — runs on `macos-latest` & `macos-15-intel` |
| **Linux (`x64`)** | `.AppImage`, `.deb`, `.rpm`, `.pkg.tar.zst` (pacman), `.tar.gz`, `.tar.xz`, `install-desktop-linux.sh` | Workflow ready (`fimawcode-release.yml`) — runs on `ubuntu-latest` |
| **CLI (`fimaw`) — Windows (`x64`)** | `fimawcode-windows-x64.exe` | **Live (`cli-v4.0.1`)** |
| **CLI (`fimaw`) — Linux (`x64`)** | `fimawcode-linux-x64` (267.9 MiB, SHA-256: `ef2635d6f4105b7d…`) | **Live ([cli-v0.17.1-linux](https://github.com/FimawLLC/fimaw-code-releases/releases/tag/cli-v0.17.1-linux))** |

### Linux Desktop Quick Install (auto-detects APT / DNF / Pacman / AppImage)
```sh
curl -fsSL https://github.com/FimawLLC/fimaw-code-releases/releases/download/v4.0.12/install-desktop-linux.sh | sh
```


## Fimaw Browse Extension (v0.2.1)

- Guide & direct downloads: https://code.fimaw.com/browser-extension
- GitHub Release: https://github.com/FimawLLC/fimaw-code-releases/releases/tag/browser-v0.2.1
