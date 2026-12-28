# NEYRIXA — AI Desktop Companion

**Proprietary AI assistant for Windows 11 x64.**

NEYRIXA brings customizable AI assistance for everyday questions, gaming, studying, work and coding into one desktop experience. It supports compatible AI providers, local conversation threads, personalization, document excerpts, optional research, voice and game-aware assistance.

## Public downloads

**Current public version: 0.8.0 Beta 2** — an experimental release for testing the updater.

- [Download NEYRIXA-Setup.exe (Beta 2)](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v0.8.0-beta.2/NEYRIXA-Setup.exe)
- [SHA-256 checksum](https://github.com/ayadismail31/NEYRIXA-Releases/releases/download/v0.8.0-beta.2/SHA256SUMS.txt)
- [Release notes and all downloads](https://github.com/ayadismail31/NEYRIXA-Releases/releases/tag/v0.8.0-beta.2)
- [Beta 1 — install this first if you want to test the upgrade](https://github.com/ayadismail31/NEYRIXA-Releases/releases/tag/v0.8.0-beta.1)

1. Download the installer and verify its SHA-256 checksum.
2. Close NEYRIXA, open Setup and choose Install or Update. Setup prepares Python 3.12 and necessary dependencies and builds the branded launcher locally.
3. Launch NEYRIXA and connect your own supported AI provider and API key in Settings. Provider access, quotas and possible usage charges depend on your account.

## Software updates

The public channel checks on startup. You can also choose **Check for updates** in the sidebar. No GitHub account or token is needed. The app verifies the installer against GitHub’s SHA-256 digest and size before you explicitly open Setup. Existing compatible settings and encrypted keys are retained. The private tester channel is optional and separate.

Published releases from Beta 1 onward are locked against tag and asset replacement using GitHub release immutability. Subsequent updates will use new version tags. This is not a Microsoft publisher signature.

## Requirements and beta status

Windows 11 x64; Internet access for dependencies, updates and AI. The installer remains unsigned, has not passed Microsoft Store certification and still needs real Windows installation/update testing. Keep Windows security protections enabled. Automated and simulated UI tests passed, with two Windows-specific tests skipped.

## Proprietary software

The development source repository and private previews remain private. This public repository contains download information and distribution packages only; no open-source license is granted. GitHub’s automatically generated source archives contain the public download repository’s files, not private development code. Compiled application code and runtime assets may be inspectable. Third-party dependencies and applicable legal rights remain unaffected.
