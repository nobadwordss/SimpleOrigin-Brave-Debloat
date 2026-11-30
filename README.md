# Simple Origin — Brave Debloat

**Make regular Brave clean and quiet in one click — no binary patching, just official policies.**

[English](./README.md) | [한국어](./README.ko.md)

![License](https://img.shields.io/badge/license-MIT-97CA00?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?style=flat-square)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square)
![Latest Release](https://img.shields.io/github/v/release/nobadwordss/SimpleOrigin-Brave-Debloat?display_name=tag&style=flat-square)
![Repo Stars](https://img.shields.io/github/stars/nobadwordss/SimpleOrigin-Brave-Debloat?style=flat-square)
![Verify build](https://img.shields.io/github/actions/workflow/status/nobadwordss/SimpleOrigin-Brave-Debloat/verify-build.yml?branch=main&label=build&style=flat-square)

![Simple Origin screenshot](./simpleorigin.png)

- **Pick a preset, click Apply, restart Brave.** Wallet, Rewards, VPN, Leo AI, News and other extras can be turned off in seconds.
- **Uses only official Brave / Chromium managed policies.** Nothing in Brave itself is patched or replaced, so browser updates keep working.
- **Fully reversible.** One button removes every policy this tool wrote.

## Quick start

Open **PowerShell as Administrator** and run:

```powershell
irm https://raw.githubusercontent.com/nobadwordss/SimpleOrigin-Brave-Debloat/main/SimpleOrigin.ps1 | iex
```

Then pick a preset, click **Apply**, and restart Brave.

### Prefer to read the script first? (recommended for the cautious)

Running remote code as Administrator deserves a second look. You can download, read and then run it:

```powershell
# 1. Download
irm https://raw.githubusercontent.com/nobadwordss/SimpleOrigin-Brave-Debloat/main/SimpleOrigin.ps1 -OutFile SimpleOrigin.ps1

# 2. Read it
notepad .\SimpleOrigin.ps1

# 3. Run it (from an Administrator PowerShell in the same folder)
powershell -ExecutionPolicy Bypass -File .\SimpleOrigin.ps1
```

To run a **specific version**, replace `main` in step 1 with a release tag such as `0.6.0`. See [Releases](https://github.com/nobadwordss/SimpleOrigin-Brave-Debloat/releases) and the [Changelog](./CHANGELOG.md).

> The one-line launcher always runs the latest `main` build. When launched from memory, it saves a copy to `%TEMP%\SimpleOrigin-Brave-Debloat\` and relaunches from that file to avoid encoding problems on some Windows setups.

## Presets

| Preset | Who it's for |
|---|---|
| **Origin — Recommended** | Most people. The closest Brave Origin-like debloat that managed policies allow. |
| **Origin + Hardening** | Debloat plus practical privacy hardening. |
| **Hardening** | Stronger telemetry and network privacy, without the extras removal. |
| **Custom** | Choose every toggle yourself. |

Also included: DNS-over-HTTPS presets (Cloudflare, Cloudflare Security/Family, Quad9, Google, NextDNS public or your own profile), import/export of your setup, and a **Clear Checks** button that unchecks everything without writing anything.

## Undo everything

Click **Reset Managed Policies**. It removes every Brave policy value this tool touched, from both HKCU and HKLM. Restart Brave afterward.

To see what is currently applied, open `brave://policy`.

## How it works

The tool writes Brave policy values to the Windows registry:

- `HKCU\SOFTWARE\Policies\BraveSoftware\Brave` — **User scope, recommended** for personal PCs
- `HKLM\SOFTWARE\Policies\BraveSoftware\Brave` — Machine scope, for every user on the device

When you click **Apply**, the selected scope becomes authoritative. The tool writes your choices there and clears the same keys from the other scope, so a stale HKCU/HKLM mix can't silently override what the UI shows.

It does **not** modify Brave's files and is **not** the separate official Brave Origin build. It aims to get regular Brave as close to that experience as the documented policy surface allows.

## FAQ

**Why does it need Administrator rights?**
Brave policy keys can inherit restrictive registry permissions, even under HKCU. Running elevated is the only reliable way to write them. If you decline the UAC prompt, the app exits without changing anything.

**Brave now says "Managed by your organization". Is that normal?**
Yes. Brave shows this whenever any policy is set. It disappears after **Reset Managed Policies**.

**Why is there no "Disable Shields" switch?**
Brave's Shields policy only works with per-site lists. There is no true global on/off policy, and this project doesn't add toggles that don't really work. A per-site Shields list editor is on the roadmap.

**Why aren't some toggles in the recommended presets?**
Some policies can break normal browsing: disabling Safe Browsing, the password manager, autofill, sign-in/sync, Incognito, printing or developer tools. They are available in **Custom** but left out of the presets.

**Does it work on macOS or Linux?**
Not yet. It is Windows 10/11 only.

## Troubleshooting

- **A setting didn't take effect.** Fully restart Brave, then check `brave://policy`. Policy support depends on the Brave version; unsupported keys are ignored, and some Brave-specific policies need newer builds.
- **"Running scripts is disabled on this system".** Use the one-liner above, or the `-ExecutionPolicy Bypass -File` command from the read-first steps.
- **Text looks garbled or a parser error appears.** Use the read-first method so the script runs from a file.

## Contributing

Issues and pull requests are welcome.

The source lives in `src/`. `SimpleOrigin.ps1` is generated from it. After editing `src/`, run `.\Compile.ps1` and commit both. CI checks that they match.

## Roadmap

- Clearer reporting when HKCU and HKLM disagree
- Per-site Brave Shields list editor
- Per-policy minimum Brave version notes
- An optional **experimental** layer for Brave settings that have no managed policy

## License

[MIT](./LICENSE)
