# Fimaw Code — Official Releases & Documentation

Arabic-first desktop coding agent and standalone CLI built by **Fimaw LLC**.

- Platform & account portal: https://code.fimaw.com
- Direct downloads page: https://code.fimaw.com/download
- Documentation & help center: https://code.fimaw.com/docs
- Support & tracking: https://code.fimaw.com/support

---

## Latest Releases

### 1. Desktop Application — `v3.18.56` (Windows x64)
| Artifact | Platform | Size | SHA-256 |
| --- | --- | --- | --- |
| `fimawcode-3.18.56-win-x64.exe` | Windows x64 (NSIS installer) | 191.1 MiB | `7bf49b00afc966fe1b39f3cda556b6cd335c34530b0f7df01ffd9ce29e39b9fc` |

- Direct platform download: https://code.fimaw.com/releases/fimawcode-3.18.56-win-x64.exe
- Auto-updater feed: https://code.fimaw.com/desktop/latest.yml
- **Signing status:** Early unsigned v1 Windows installer (`v3.18.56`). Always verify the `SHA-256` checksum before launching.

### 2. Standalone CLI — `cli-v0.17.1` (Windows x64 & Linux x64)
| Artifact | Platform | Size | SHA-256 |
| --- | --- | --- | --- |
| `fimawcode-windows-x64.exe` | Windows x64 (SEA) | 226.7 MiB | `fd291d18caabbf8d6eaa4c39d6dc1795cf4aca04af1c47b25fa4aab785daa0c6` |
| `fimawcode-linux-x64` | Linux x64 (SEA, GLIBC 2.34+) | 267.9 MiB | `ef2635d6f4105b7dadd15a0cb0ec0bf728bb5182b223ac762f7223eff0c49738` |

**Quick install (with automatic SHA-256 verification):**

- **Windows (PowerShell):**
  ```powershell
  irm https://code.fimaw.com/cli/install.ps1 | iex
  ```
- **Linux (shell):**
  ```sh
  curl -fsSL https://code.fimaw.com/cli/install.sh | sh
  ```

See [INSTALL.md](./INSTALL.md), [CHANGELOG.md](./CHANGELOG.md), and [CHECKSUMS.txt](./CHECKSUMS.txt) for step-by-step instructions and Arabic quickstart guidance.
