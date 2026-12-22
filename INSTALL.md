# Installation & Quickstart Guide — دليل التثبيت والبدء السريع

## 1. Desktop App (Windows x64)

1. Download `fimawcode-3.18.56-win-x64.exe` from [GitHub Releases](https://github.com/FimawLLC/fimaw-code-releases/releases/tag/v3.18.56) or [https://code.fimaw.com/download](https://code.fimaw.com/download).
2. Verify the SHA-256 checksum in PowerShell before running:
   ```powershell
   Get-FileHash .\fimawcode-3.18.56-win-x64.exe -Algorithm SHA256
   ```
3. Compare the output against [CHECKSUMS.txt](./CHECKSUMS.txt).
4. Run the installer (`Fimaw Code` connects natively to `https://code.fimaw.com`).

## 2. Standalone CLI (`fimawcode`)

### Windows x64
```powershell
irm https://code.fimaw.com/cli/install.ps1 | iex
```

### Linux x64
```sh
curl -fsSL https://code.fimaw.com/cli/install.sh | sh
```

## 3. Authenticate & Start Coding — تسجيل الدخول والبدء

```sh
fimawcode --version
fimawcode login
fimawcode
```

Your account, plan tier (`Free`, `Solo`, `Pro`, `Max`, or `Team`), and curated commercial models (`Fimaw-1.5-Lite`, `Fimaw-1.5-Flash`, `Fimaw-Pro`) stay synchronized between the desktop app, CLI, and `https://code.fimaw.com`.

## 4. Reporting Issues — الإبلاغ عن المشكلات والدعم

- Support form & ticket tracking: https://code.fimaw.com/support
- Vulnerability disclosure: https://code.fimaw.com/legal/security-policy
