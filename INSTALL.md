# Installation & Quickstart Guide — دليل التثبيت والبدء السريع

## 1. Desktop App (Windows x64)

1. Download `fimawcode-3.18.57-win-x64.exe` from [GitHub Releases](https://github.com/FimawLLC/fimaw-code-releases/releases/tag/v3.18.57) or [https://code.fimaw.com/download](https://code.fimaw.com/download).
2. Verify the SHA-256 checksum in PowerShell before running:
   ```powershell
   Get-FileHash .\fimawcode-3.18.57-win-x64.exe -Algorithm SHA256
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
