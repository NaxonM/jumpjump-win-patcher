**English** · [فارسی](README.fa.md)

# JumpJump VPN Windows Patcher (BYOI)

Standalone **BYOI (Bring Your Own Installer)** patcher for **JumpJump VPN Windows 3.5.2**. No proprietary JumpJump binaries, modified installers, or external unpackers (`innounp.exe` / `7z.exe`) are distributed here — you supply the official `jumpsetup-3.5.2.exe` locally, and the patcher builds a clean portable copy on your own PC.

[Telegram `@naxworks`](https://t.me/naxworks) · [Latest Release](https://github.com/NaxonM/jumpjump-win-patcher/releases/latest) · [Android Edition (Morphe)](https://github.com/NaxonM/morphe-jumpjump-patches)

> **Source & integrity note:** To prevent rapid upstream breakage and automated cloning, this public repository hosts **binary-only releases** (`jj-win-patcher.exe` + `SHA256SUMS.txt`). Always verify the SHA-256 checksum below before running. Obfuscated Go binaries may trigger occasional heuristic false positives on some AV engines; you can inspect the file hash against the release checksum and `VirusTotal`.

## Supported & Tested Official Installer
- Official Windows download page: **[JumpJump VPN for Windows (`jumpjump.io`)](https://jumpjump.io/#/home/index)**
- **Tested ONLY on JumpJump VPN Windows `3.5.2` (`jumpsetup-3.5.2.exe`, `75,297,782` bytes)** with these exact hashes:
  - `MD5`: `eda77074fe062be62b8bfb59d9d7f730`
  - `SHA-1`: `841d1a11c4460f7d6b7d69c6add5cfdbb02f06cb`
  - `SHA-256`: `f02e82f61a2afcb5b8807dee323afca6463801d746fdcc6acc8463549bfc0ac2`
- **Important notice:** The official website currently displays a different installer hash (`MD5: 483f7fa7ea8227ab7c2a11a063e5dc64`, `SHA-1: 33fc5cfd3900ed7a872d947425780499846aaddc`, `SHA-256: 91d81f713fb485e7ac671a83128901410d0a7b3102682fcc1b73ef778e6089e5`). **This release has only been tested against the `jumpsetup-3.5.2.exe` hashes above**; if your downloaded installer differs, `data\app.so` UI offsets may not match (try `-no-ui-clean` or wait for an updated patcher).

## Quick Start
1. Download `jj-win-patcher.exe` and `SHA256SUMS.txt` from [Releases](https://github.com/NaxonM/jumpjump-win-patcher/releases/latest).
2. Verify checksum in PowerShell:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\jj-win-patcher.exe
   Get-Content .\SHA256SUMS.txt
   ```
3. Run one of:
   - **Double-click** `jj-win-patcher.exe` to launch the interactive wizard (auto-detects `jumpsetup*.exe` next to the patcher or in `Downloads`, outputs `JumpJumpVPN-Mod` right next to it, and keeps the window open when done).
   - **Drag and drop** `jumpsetup-3.5.2.exe` directly onto `jj-win-patcher.exe` for a one-step portable build.
   - Or run with CLI flags:
     ```powershell
     .\jj-win-patcher.exe -setup "C:\path\to\jumpsetup-3.5.2.exe" -out "C:\Apps\JumpJumpVPN-Mod" -geo-pack iran -routing auto
     .\jj-win-patcher.exe -install-dir "C:\Program Files\JumpJumpVPN" -geo-pack stock
     .\jj-win-patcher.exe -install-dir "C:\Program Files\JumpJumpVPN" -restore
     ```

## Features
- Built-in Inno Setup `6.4.3` extractor (never executes the installer; verifies SHA-256 of all 377 files).
- Removes the 90-minute disconnect timer, ads, telemetry, announcements, and disk logs.
- **42 multi-OEM Android device profiles** (random sticky, rotate, or pinned).
- Dynamic multi-country routing (`auto`, `bypass_countries`, `global`) with optional regional geo-packs (`stock`, `iran`, `russia`, `china`).
- Custom DNS override (default `94.140.14.14` / `1.1.1.1`) and LAN bypass.
- Clean Settings UI (`Valid Term`, `Current Subscription`, `Hide Home Banner Ads`, and non-essential `APP` items hidden).
- Home-only floating **`MOD`** pill, branded titlebar, one-time welcome modal, and local CSRF-protected `/mod` configurator.
- Full `-restore` rollback to original binaries, `data\app.so`, and stock geo assets.

## Flags
| Flag | Default | Description |
| --- | --- | --- |
| `-setup` | `""` | Path to official `jumpsetup-3.5.2.exe` |
| `-out` | `JumpJumpVPN-Mod` (next to patcher) | Output folder for portable build |
| `-install-dir` | auto-detect | Existing JumpJumpVPN directory |
| `-restore` | `false` | Restore backed-up original files |
| `-geo-pack` | `stock` | `stock`, `iran`, `russia`, or `china` |
| `-routing` | config default | `auto`, `bypass_countries`, or `global` |
| `-bypass-countries` | `""` | Comma-separated ISO codes (e.g. `ir,ru,cn`) |
| `-dns` | `""` | Primary,secondary IPv4 DNS (e.g. `94.140.14.14,1.1.1.1`) |
| `-profile` | config default | Device profile ID or `random` |
| `-no-ui-clean` | `false` | Skip `data\app.so` Settings UI cleanup |
| `-hide-account` | `false` | Hide the entire `ACCOUNT` section in Settings |
| `-no-badge` | `false` | Disable the floating `MOD` pill on Home |
| `-no-extras` | `false` | Skip writing `MOD_INFO.txt` and `Telegram @naxworks.url` |
| `-no-pause` | `false` | Exit immediately without waiting for Enter |
| `-version` | `false` | Print version and exit |

---

Independent community project by **NaxonM**.
[Telegram `@naxworks`](https://t.me/naxworks) · [Android Edition (Morphe)](https://github.com/NaxonM/morphe-jumpjump-patches) · [Releases](https://github.com/NaxonM/jumpjump-win-patcher/releases)
