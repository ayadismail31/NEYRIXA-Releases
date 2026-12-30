# NEYRIXA — AI Desktop Companion

**Version 1.0.0 · Public release · Windows 11 x64 (Intel/AMD)**

NEYRIXA is a proprietary, customizable desktop AI assistant for everyday questions, gaming, study, work and coding. One application, separate workspaces, your choice of supported AI provider. AI can make mistakes; check important information.

## Download

- **[Download NEYRIXA-Setup.exe](https://github.com/ayadismail31/NEYRIXA-Releases/releases/latest/download/NEYRIXA-Setup.exe)**
- [Latest release and release notes](https://github.com/ayadismail31/NEYRIXA-Releases/releases/latest)
- [SHA-256 checksum](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v1.0.0/SHA256SUMS.txt)
- [End user license agreement (English)](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v1.0.0/LICENSE-NEYRIXA.txt)

No GitHub account or token is needed. There is no NEYRIXA license fee; AI providers may charge for their APIs. Internet access is required for initial setup, cloud AI and updates. Only Windows 11 x64 is supported for now.

## Getting started

1. Download Setup, verify the SHA-256 checksum, close any running NEYRIXA instance, and run setup. Read and accept the license and fair-play rules. Setup prepares Python 3.12 and dependencies and builds the branded launcher locally.
2. Start NEYRIXA, open **Settings → API Setup Guide**, choose a supported provider, paste your own API key, select an approved model, and save settings. Optional saved keys are encrypted for your Windows account. Never share credentials.
3. For web search, enable **Internet Research** in Privacy Center. Choose **Web search** in chat or ask for current information and approve the proposed search.

## Features

- **AI workspaces:** Assistant, Gaming (including permitted Singleplayer mode), Student, Work and Coding, with separate conversation contexts, local threads, selectable and copyable chat text, document excerpts, optional voice and export to TXT/PDF. PDF export has font and script limits.
- **Built-in internet search:** use the saved Google Gemini or OpenAI key on supported models and plans without a separate search key. Optional Tavily provides source excerpts if you use another provider or if native search is unavailable. Wikipedia remains available. Results and citations appear inside NEYRIXA; no automatic browser launch. Copy a source or deliberately open a citation. Provider search and token charges may apply, even when reusing an existing key. Each web search requires approval; no automatic paid fallback, retries, model switching or payment upgrades. Free Tavily credits are limited; avoid enabling pay-as-you-go. Search filters are heuristic, not a system-wide or guaranteed web filter.
- **Desktop experience:** Luminous dark interface, light and system themes, accessible reading settings, custom in-app shortcuts, optional Windows tray/autostart, and a compact mini-chat. Installation, upgrade and removal keep progress and controls visible.
- **Personalization:** assistant name, local user-approved memories and opt-in per-profile learning preferences; manage individual Crew members, including removal with confirmation. Local history, optional memory and documents, privacy settings, separately controlled audio/image permissions, settings backups, manual diagnostics and optional Windows-encrypted keys. No shared API key or automatic diagnostic uploads.
- **Supported AI connections:** approved providers and exact model IDs only. Ollama and arbitrary custom servers are not supported. Model capabilities depend on the provider, account and chosen model. Separate image, microphone, and game-audio controls; the account scanner reads provider metadata without sending an AI prompt. Billing status is only shown if reported, and local request counters are not spending caps. Windows read-aloud is local.
- **Gaming Fair Play:** acknowledge the rules before gaming. Safe Mode starts each session with live capture, mini-chat, markings and game audio disabled. Session opt-in does not override game or platform rules. No game input automation or anti-cheat bypass; player-location assistance, prohibited advantages and cheating are against the rules. Manual public geography maps and approximate singleplayer practice maps are subject to permission. No mode guarantees ban protection.
- **Responsible AI and lawful use:** the license prohibits unlawful activity and adult website searches, and requires fair play. AI safeguards are imperfect; NEYRIXA does not execute AI-generated actions. Read the license and third-party notices inside the app.
- **13 interface languages:** English, Danish, Swedish, Norwegian, German, French, Spanish, Portuguese, Polish, Turkish, Arabic (RTL), Ukrainian and Simplified Chinese. Core controls are localized; some setup, provider and technical text remains in English. AI replies follow the conversation language.

## Software updates

Select **Check for updates → Public releases** inside NEYRIXA. The selected channel checks for newer versions at startup and prompts you before downloading or installing. The updater verifies the official GitHub asset SHA-256 and size. Compatible settings and encrypted keys are retained. Earlier public release candidates can upgrade to 1.0.0; the separate private tester channel remains optional. GitHub immutable releases lock published tags and assets against replacement.

## Requirements and verification

- Windows 11 x64 (Intel/AMD); no macOS, Linux, mobile or web version yet.
- A supported AI provider account, compatible model and API key for AI responses. Plan restrictions and charges vary.
- Version 1.0.0 passed 195 of 198 automated offline Python tests (3 skipped) and five simulated JavaScript UI suites. The installer payload and published SHA-256 were verified. Actual Windows installation, rendering, capture, microphone and live provider searches still need real-device/account testing. Visual browser testing could not run. Setup is unsigned and has not been Microsoft Store certified. Keep Windows security protections enabled.

## Proprietary software

The development source repository and private previews remain private. This public repository contains download information and distribution packages only; no open-source license is granted. GitHub's automatically generated source archives contain the public download repository's files, not private development code. Compiled application code and runtime assets may be inspectable. Third-party dependencies and applicable legal rights remain unaffected.
