# Android Reverse Engineering & API Extraction — Cursor skill

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) [![GitHub stars](https://img.shields.io/github/stars/SimoneAvogadro/android-reverse-engineering-skill?style=social)](https://github.com/SimoneAvogadro/android-reverse-engineering-skill/stargazers) [![GitHub last commit](https://img.shields.io/github/last-commit/SimoneAvogadro/android-reverse-engineering-skill)](https://github.com/SimoneAvogadro/android-reverse-engineering-skill/commits/master)

A [Cursor](https://cursor.com) Agent skill that decompiles Android APK/XAPK/JAR/AAR files and **extracts the HTTP APIs** used by the app — Retrofit endpoints, OkHttp calls, hardcoded URLs, authentication patterns — so you can document and reproduce them without the original source code.

Install it once under `~/.cursor/skills/` (user scope). After that it is available in **every** Cursor project; it is not committed into the app you are analyzing.

> **First-class Kotlin support**: modern Android apps are Kotlin/KMP, heavily obfuscated with R8. This skill recovers the **original Kotlin class names** from metadata R8 cannot strip, and extracts APIs from **Ktor**, **Apollo (GraphQL)** and **Koin** — not just the classic Retrofit/OkHttp stack. See [Kotlin name recovery](#kotlin-name-recovery-r8-deobfuscation) below.

> **Windows / PowerShell support (experimental)**: The `*.ps1` scripts alongside the bash ones are a recent community contribution, still being stabilised. For any issues please open an issue on **this** repository (not on the contributors' upstream forks): the PowerShell scripts are maintained here by [@SimoneAvogadro](https://github.com/SimoneAvogadro).

This repository is a Cursor-first layout of the original Claude Code plugin ([SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill)). The analysis scripts are the same; Claude Code marketplace files and the `/decompile` slash command are gone.

## Table of Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Installation (Cursor)](#installation-cursor)
- [Usage](#usage)
- [Repository Structure](#repository-structure)
- [References](#references)
- [Acknowledgments](#acknowledgments)
- [Disclaimer](#disclaimer)
- [License](#license)

## What it does

| Capability | Description |
|------------|-------------|
| **Fingerprint first (Phase 0)** | Triage an APK/XAPK in seconds — detect the framework (Flutter / React Native / Cordova / Xamarin / native-Kotlin), HTTP stack, obfuscation level and native libs *before* spending time on a full decompile |
| **Decompile** | APK, XAPK, JAR, and AAR files using jadx and Fernflower/Vineflower (single engine or side-by-side comparison) |
| **Recover Kotlin names** | Rebuild original `*Repository` / `*ViewModel` / `*UseCase` class names from R8-obfuscated binaries using Kotlin metadata that R8 cannot strip |
| **Extract APIs** | Retrofit, OkHttp, Volley **and modern Kotlin/KMP stacks: Ktor, Apollo (GraphQL), Koin DI** — endpoints, hardcoded URLs, auth headers, tokens and HMAC request-signing schemes |
| **Trace call flows** | From Activities/Fragments through ViewModels and repositories down to HTTP calls |
| **Analyze structure** | Manifest, packages, architecture patterns |
| **Handle obfuscation** | R8-resistant path/URL extraction plus strategies for navigating ProGuard/R8 output |

## Requirements

**Required:**

- [Cursor](https://cursor.com) (Agent chat)
- Java JDK 17+
- [jadx](https://github.com/skylot/jadx) (CLI)

**Optional (recommended):**

- [Vineflower](https://github.com/Vineflower/vineflower) or [Fernflower](https://github.com/JetBrains/fernflower) — better output on complex Java code
- [dex2jar](https://github.com/ThexXTURBOXx/dex2jar) — needed to use Fernflower on APK/DEX files

See [references/setup-guide.md](references/setup-guide.md) for detailed installation instructions.

## Installation (Cursor)

This skill is meant to live at **user scope**, not inside a project repo.

**macOS / Linux:**

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/kav1982/android-reverse-engineering-skill.git \
  ~/.cursor/skills/android-reverse-engineering
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.cursor\skills" | Out-Null
git clone https://github.com/kav1982/android-reverse-engineering-skill.git `
  "$HOME\.cursor\skills\android-reverse-engineering"
```

Alternatively, if you already have a clone of this repo:

```bash
mkdir -p ~/.cursor/skills
ln -sfn /path/to/android-reverse-engineering-skill \
  ~/.cursor/skills/android-reverse-engineering
```

Confirm the layout. Cursor only picks up a skill when `SKILL.md` is the immediate child of the skill folder:

```text
~/.cursor/skills/android-reverse-engineering/SKILL.md
~/.cursor/skills/android-reverse-engineering/scripts/
~/.cursor/skills/android-reverse-engineering/references/
```

Then **start a new Agent chat** (Cursor reads user skills when the agent session starts). You do not need to add anything under the project’s `.cursor/` directory.

To update later:

```bash
git -C ~/.cursor/skills/android-reverse-engineering pull
```

## Usage

### In Cursor Agent

After the skill is installed, ask in Agent chat — for example:

- "Decompile this APK"
- "Reverse engineer this Android app"
- "Extract API endpoints from this app"
- "Follow the call flow from LoginActivity"
- "Analyze this AAR library"
- 「反编译这个 APK」「提取这个应用的 API」

Attach or give the path to an APK/XAPK/JAR/AAR you are allowed to analyze. The agent should load this skill and run fingerprint → deps → decompile → structure / API extraction.

There is no `/decompile` slash command in Cursor. Natural language is the entry point.

### Manual scripts

The scripts can also be used standalone. Set `SKILL_DIR` to the user-level install path:

```bash
SKILL_DIR="${HOME}/.cursor/skills/android-reverse-engineering"

# Check dependencies
bash "${SKILL_DIR}/scripts/check-deps.sh"

# Install a missing dependency (auto-detects OS and package manager)
bash "${SKILL_DIR}/scripts/install-dep.sh" jadx
bash "${SKILL_DIR}/scripts/install-dep.sh" vineflower

# Fingerprint an APK/XAPK BEFORE decompiling (Phase 0 triage):
# framework, HTTP stack, obfuscation level, native libs, notable SDKs
bash "${SKILL_DIR}/scripts/fingerprint.sh" app.apk

# Decompile APK with jadx (default)
bash "${SKILL_DIR}/scripts/decompile.sh" app.apk

# Decompile XAPK (auto-extracts and decompiles each APK inside)
bash "${SKILL_DIR}/scripts/decompile.sh" app-bundle.xapk

# Decompile with Fernflower
bash "${SKILL_DIR}/scripts/decompile.sh" --engine fernflower library.jar

# Run both engines and compare
bash "${SKILL_DIR}/scripts/decompile.sh" --engine both --deobf app.apk

# Find API calls — defaults to a full scan across every supported stack
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/ --retrofit
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/ --urls

# Modern Kotlin/KMP stacks and obfuscation-resistant extraction
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/ --ktor    # Ktor client
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/ --apollo  # Apollo / GraphQL
bash "${SKILL_DIR}/scripts/find-api-calls.sh" output/sources/ --paths   # quoted path literals that survive R8 inlining
```

If you are working from a git checkout instead of the user-level copy, replace `SKILL_DIR` with that checkout path. `scripts/` and `references/` must stay siblings.

### Kotlin name recovery (R8 deobfuscation)

Most real-world Kotlin/KMP apps ship through R8, so the decompiled classes come
out as `a.b.c`. R8 renames the JVM symbols but **cannot strip the Kotlin
metadata strings** — the Kotlin runtime (reflection, coroutines) needs the
original fully-qualified names at runtime. This skill mines those
`@DebugMetadata` / `@Metadata` annotations to rebuild an `obfuscated → real`
class-name map. On a typical app it recovers ~100 % of the
`*Repository` / `*ViewModel` / `*UseCase` / `*Impl` classes you actually want to
read.

```bash
SKILL_DIR="${HOME}/.cursor/skills/android-reverse-engineering"

# 1. Build the mapping from the decompiled sources
bash "${SKILL_DIR}/scripts/recover-kotlin-names.sh" output/sources/ output/names/
#    → output/names/mapping.tsv, mapping.json, by_package/

# 2. Query it: resolve an obfuscated name, search by real name, or grep
#    the sources with each hit annotated with its recovered class name
bash "${SKILL_DIR}/scripts/lookup-name.sh" output/names/ LoginRepository
bash "${SKILL_DIR}/scripts/lookup-name.sh" output/names/ -o a.b.c
bash "${SKILL_DIR}/scripts/lookup-name.sh" output/names/ --grep 'login' output/sources/
```

## Repository Structure

The repository **is** the skill. Clone it to `~/.cursor/skills/android-reverse-engineering` as shown above. Do not copy it into a project’s `.cursor/skills/` unless you deliberately want a project-only install.

```text
android-reverse-engineering-skill/          # = ~/.cursor/skills/android-reverse-engineering
├── SKILL.md                                # Cursor Agent workflow (Phase 0–5)
├── references/
│   ├── setup-guide.md
│   ├── jadx-usage.md
│   ├── fernflower-usage.md
│   ├── api-extraction-patterns.md
│   ├── kotlin-name-recovery.md
│   ├── third_party_hosts.txt               # denylist for first/third-party bucketing
│   └── call-flow-analysis.md
├── scripts/
│   ├── check-deps.sh                       # Bash
│   ├── check-deps.ps1                      # PowerShell
│   ├── install-dep.sh
│   ├── install-dep.ps1
│   ├── decompile.sh
│   ├── decompile.ps1
│   ├── fingerprint.sh                      # Phase 0 — pre-decompile triage
│   ├── recover-kotlin-names.sh             # R8 → real Kotlin class names
│   ├── lookup-name.sh                      # query the recovered name map
│   ├── find-api-calls.sh
│   └── find-api-calls.ps1
├── LICENSE
└── README.md
```

## References

- [jadx — Dex to Java decompiler](https://github.com/skylot/jadx)
- [Fernflower — JetBrains analytical decompiler](https://github.com/JetBrains/fernflower)
- [Vineflower — Fernflower community fork](https://github.com/Vineflower/vineflower)
- [dex2jar — DEX to JAR converter](https://github.com/ThexXTURBOXx/dex2jar)
- [apktool — Android resource decoder](https://apktool.org/)

## Acknowledgments

Thanks to the contributors who have shaped this skill:

- [@tajchert](https://github.com/tajchert) — Phase 0 fingerprinting, R8-resistant Kotlin name recovery (`recover-kotlin-names.sh`, `lookup-name.sh`), and Ktor / Apollo / Koin / HMAC extraction patterns (#16)
- [@philjn](https://github.com/philjn) — Native Windows / PowerShell support (`check-deps.ps1`, `install-dep.ps1`, `decompile.ps1`, `find-api-calls.ps1`) and split/bundled APK detection in `decompile.sh` (#8)
- [@txhno](https://github.com/txhno) — Migration to the maintained [`ThexXTURBOXx/dex2jar`](https://github.com/ThexXTURBOXx/dex2jar) fork (#12)
- [@muqiao215](https://github.com/muqiao215) — Decompile partial-success handling, Fernflower timeout safeguard, intermediate-artifact directory (#10)
- [@kevinaimonster](https://github.com/kevinaimonster) — Chinese localization (`SKILL.md` discovery keywords) (#4)

## Disclaimer

This skill is provided strictly for **lawful purposes**, including but not limited to:

- Security research and authorized penetration testing
- Interoperability analysis permitted under applicable law (e.g., EU Directive 2009/24/EC, US DMCA §1201(f))
- Malware analysis and incident response
- Educational use and CTF competitions

**You are solely responsible** for ensuring that your use of this tool complies with all applicable laws, regulations, and terms of service. Unauthorized reverse engineering of software you do not own or do not have permission to analyze may violate intellectual property laws and computer fraud statutes in your jurisdiction.

The authors disclaim any liability for misuse of this tool.

## License

Apache 2.0 — see [LICENSE](LICENSE)
