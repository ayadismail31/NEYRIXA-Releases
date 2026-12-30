# NEYRIXA — AI Desktop Companion

**Proprietary AI assistant for Windows 11 x64 only, for now.** No macOS, Linux, mobile or web app is currently available.

NEYRIXA brings customizable AI assistance for everyday questions, gaming, studying, work and coding into one desktop experience. It supports multiple compatible AI providers, local conversation threads, personalization, document excerpts, optional voice and visual game assistance.

**AI can make mistakes. Check important information.** This notice is visible in both main chat and mini-chat in the selected language.

## Public downloads

**Current public version: 1.0.0 RC 11 — Public Beta** — pre-release, not final 1.0.0.

- [Download NEYRIXA-Setup.exe (Public Beta)](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v1.0.0-rc.11/NEYRIXA-Setup.exe)
- [SHA-256 checksum](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v1.0.0-rc.11/SHA256SUMS.txt)
- [End user license agreement (English)](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v1.0.0-rc.11/LICENSE-NEYRIXA.txt)
- [Release notes and all downloads](https://github.com/ayadismail31/NEYRIXA-Releases/releases/tag/v1.0.0-rc.11)

1. Download the installer and verify its SHA-256 checksum.
2. Close NEYRIXA, open Setup, review the license in the scrollable terms panel, select the always-visible acceptance checkbox and choose Accept and install or Accept and update. Setup prepares Python 3.12 and necessary dependencies and builds the branded launcher locally.
3. Launch NEYRIXA and open **Settings → API Setup Guide**. Choose your provider, follow its official key-creation instructions, paste your own API key, choose an approved model in the dropdown, review **Model capabilities**, and save settings. Optionally select **Scan saved API** to check account metadata without sending an AI prompt. Optional saved keys are encrypted for your Windows account. Never share credentials.

## Features

- **New in RC 11:** Luminous dark interface for the main window and mini-chat, with cyan/violet lighting, a luminous AI core in new conversations, focused navigation and subtle activity motion. Light mode and accessibility settings are preserved. Remove individual Crew members with confirmation; your profile and NEYRIXA remain protected. Improved Wikipedia Action API search with a same-language fallback, and local blocking of common adult-website searches in research and AI chat. Browser search requests SafeSearch; these controls are heuristic, not infallible or system-wide.

- **Included since RC 5:** integrated Third-party notices viewer in Settings → About NEYRIXA; no File Explorer window. Optional selected-window Live Mode in all six workspaces, manual world map, broad-area visualization for permitted singleplayer practice only, startup update popup, and read-only API scanner for nine providers. Billing status is shown only when reported by the provider. No exact live map marker or automatic game actions.

- **Desktop personalization:** dark, light and system themes; larger text, accessible reading font, configurable in-app shortcuts, optional Windows autostart and tray, and a first-run guide.
- **Recovery and privacy:** local preferences backup and restore, settings recovery and crash detection. Optional diagnostics record action categories locally and can be exported manually. No automatic uploads or API keys in preference backups.
- **API usage:** daily cloud inference attempt counter and configurable limit (100 by default, not a financial cap). Explicit connection tests can consume provider quota; no paid fallback.
- **Approved AI connections:** only approved providers and supported model IDs are available. Ollama and arbitrary Custom API endpoints have been removed. Unsupported old connections require explicit reconfiguration; no automatic provider switching.
- **Conversation export:** TXT and PDF export, local read-aloud. PDF has font and script limitations; new controls are currently English.

- **Installer usability:** installation, update and removal status, progress and action controls stay visible. The optional details log fills the available space and follows new output without scrolling the whole setup page.
- **Settings and chat usability:** compact settings categories with a persistent Save settings button. Select chat text with the mouse and press Ctrl+C in main chat and interactive mini-chat. Copy works for user and assistant messages, including selected text inside a message. The AI answers directly without a scripted personal introduction or birthday.

- **Gaming Fair Play:** a warning must be accepted before Gaming can be used. Safe Mode is the default for every session and disables automated capture, Smart Live, mini-chat, game-image markings and game audio. Gaming and Singleplayer mode require explicit session permission. Follow each game, platform, server and tournament rule even when using manual screenshots or AI guidance. No mode guarantees protection from bans.
- **Player-location safeguards:** every generative AI provider receives instructions not to reveal, infer, track or mark other players’ positions, even if visible. Local checks reject common location requests, filter player references in gaming replies and restrict game marker labels; these safeguards are not foolproof. NEYRIXA must not be used for cheating or anti-cheat circumvention.

- **Lawful use:** the revised license requires fair play and explicitly prohibits using NEYRIXA to commit or facilitate illegal activity. Installation and updates require affirmative acceptance; uninstallation is unaffected. Users can read the full terms in Settings or download them before installing.
- **Desktop usability:** API Setup Guide opens in a centered modal, with fixed Close and Continue to Settings controls. Only the guide contents scroll. The installed version is reported locally and correctly even offline.
- **Model capabilities:** the available features depend on both provider and exact model. NEYRIXA displays separate indicators for image analysis and Smart Live, microphone, game audio and local Windows voice. Documented model hints do not verify account access or quota. Unsupported model IDs and unsupported or unconfirmed functionality are blocked before capture or AI requests. OpenAI microphone input requires an explicitly selected transcription model, which may incur separate charges. Game audio uses the selected audio-capable chat model. Privacy permissions still apply. No automatic alternate model or paid compatibility checks. Not all provider features are implemented in NEYRIXA.
- **Interface languages:** English (default), Danish, Swedish, Norwegian, German, French, Spanish, Portuguese, Polish, Turkish, Arabic (RTL), Ukrainian and Simplified Chinese. Open Settings → Your profile → Interface language → Save language. Core UI labels and warnings across main, mini-chat and image viewer are translated offline. Some technical and status messages, provider-specific API guide details, installer and setup documents remain in English. AI replies follow the conversation language; no AI request or paid translation service is needed to change the interface language.
- **Assistant, Gaming, Singleplayer, Student, Work and Coding:** tailored workspaces with separate chat contexts.
- **Internet Research:** dedicated sidebar workspace for Wikipedia searches in the 13 supported languages, selectable source excerpts and browser search. It is not unrestricted live web browsing. Enable it in Privacy Center first.
- **API Setup Guide:** official instructions for approved AI providers. The guide makes no AI calls. Provider access, quotas and possible usage charges depend on your account. No free unlimited API is guaranteed.
- **Responsible AI:** instructions across generative provider requests to refuse real-world illegal or harmful assistance while allowing safe education and fictional gameplay. Model safeguards are not infallible. NEYRIXA does not execute generated actions or automate game input.
- **Privacy:** local conversation management, optional memory and documents, separately controlled audio and image permissions, encrypted optional keys and no automatic paid provider fallback.

## Software updates

The selected update channel checks on startup and shows a popup for a verified newer installer. You can also choose **Check for updates** in the sidebar. No GitHub account or token is needed. The app verifies the installer against GitHub's SHA-256 digest and size before you explicitly open Setup. Existing compatible settings and encrypted keys are retained. The private tester channel is optional and separate. Published releases from Beta 1 onward are locked against tag and asset replacement using GitHub release immutability. Subsequent updates use new version tags. This is not a Microsoft publisher signature.

## Requirements and beta status

Windows 11 x64 (Intel/AMD); Internet access for dependencies, updates and AI. RC 11 passed 179 of 182 offline automated Python tests (3 skipped) and five simulated JavaScript UI suites in private testing. The installer payload and published SHA-256 digest were verified; the public installer is byte-identical to the private RC 11 package. The project owner reports trying RC 2 on Windows with their own Google AI Studio API. The RC 11 visual browser check could not run, and actual Windows installation, visual layout, screen capture, live Wikipedia connectivity, network maps and provider-account validation remain pending. The embedded README may retain older private-testing wording; use the current public release notes. Setup is unsigned and has not passed Microsoft Store certification. Keep Windows security protections enabled.

## Proprietary software

The development source repository and private previews remain private. This public repository contains download information and distribution packages only; no open-source license is granted. GitHub's automatically generated source archives contain the public download repository's files, not private development code. Compiled application code and runtime assets may be inspectable. Third-party dependencies and applicable legal rights remain unaffected.
