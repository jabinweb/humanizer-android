# Changelog

All notable changes to Adhvo (called Pathik in 2.x and Humanizer before that). Format: [Keep a Changelog](https://keepachangelog.com), versioning: [Semantic Versioning](https://semver.org).
The web app, server and Android app share one product version. Android `versionCode` increases by one every release.

## [3.3.2] — 2027-01-01 · Android versionCode 41
### Fixed
- A question was lost when you started a new chat or closed the app before its answer was complete. It is saved the moment you send it.
- Stop deleted the answer; now what was written stays. "Try again" works in older chats too, and a failed retry keeps the old answer.

## [3.3.1] — 2027-01-01 · Android versionCode 40
### Changed
- While you wait for an answer, the app says what it is doing instead of showing three dots, and answers flow onto the screen evenly.
### Fixed
- Scrolling back while an answer is being written no longer jumps to the end.

## [3.3.0] — 2026-12-31 · Android versionCode 39
### Fixed
- Only 50 chats were kept and the oldest silently deleted; there is no limit now. An interrupted save can't empty chats, goals or the vault.
- Turning the phone cleared what you were typing. A model's memory is given back in the background.
### Added
- One backup file for phone and website. Change your password and sign out other devices.

## [3.2.0] — 2026-12-30 · Android versionCode 38
### Added
- Chats with a model on your phone go much further, and you can ask more about a photo. Speech becomes text on the phone itself. Adhvo can time a model on the graphics chip and use it when it is faster.
### Fixed
- Small models rambled on for minutes. "Remind me, what is …?" was saved as a task.

## [3.1.0] — 2026-12-30 · Android versionCode 37
### Added
- Current AI models that run on your phone, in a list that refreshes itself every day. Try again after a failed answer. A backup of everything in one file.
### Fixed
- Gemma 4 downloads failed at the end. The app closed when storage ran out while a model got ready.

## [3.0.2] — 2026-12-30 · Android versionCode 36
### Changed
- Smaller buttons, rows and switches, so more fits on a screen.

## [3.0.0] — 2026-12-30 · Android versionCode 35
### Changed
- Pathik is now **Adhvo**. Only the name and the lettering changed: the traveller stays, and so do your chats, files, packs and settings. Phones update as usual.

## [2.0.0] — 2026-12-29 · Android versionCode 29
### Changed
- Humanizer is now **Pathik**, with a new icon and a new start screen. Chats, files, packs and settings stay as they are, and phones update as usual.

What changed in the versions between 1.7.2 and 2.0.0 is on the [releases page](https://github.com/jabinweb/humanizer-android/releases).

## [1.7.2] — 2026-11-11 · Android versionCode 11
### Changed
- Settings is now a hub of cards (AI models, Privacy, Devices, Shortcuts & notifications, Your writing voice, Account, Advanced), each with its own screen and a live summary.
- "Share this phone" shows its pairing QR code on the Devices screen, and the cluster card says which phone does what.

## [1.7.1] — 2026-11-11 · Android versionCode 10
### Fixed
- Dark mode: the welcome tour's text was unreadable (black on dark); controls, outlines and text buttons are now clearly visible; disabled buttons are readable.
### Changed
- The engine pill shows a phone / computer / cloud icon; the chat welcome has proper spacing.

## [1.7.0] — 2026-11-11 · Android versionCode 9
Includes everything from 1.6.0.
### Added
- **Use this phone from a computer**: scan a QR code on a laptop on the same Wi-Fi and the full web app opens with the AI running on the phone (Full build).
- **Phone cluster**: pair other phones; long documents are shared across all of them, and a phone that drops out loses nothing.
- **In-app updates** from GitHub Releases, with SHA-256 verification.
- **Quick Settings tile** and optional **floating button** to rewrite copied text from any app.
- **API keys validate themselves** and pick a default model.
- **Welcome tour, splash animation, optional notifications.**
- Forgot password / email verification, source check, reader personas, read aloud, tool results in History, writing-voice fingerprint (from 1.6.0).
### Changed
- Redesigned UI, standard bottom navigation, more compact buttons and toggles; privacy controls moved into Settings.

## [1.5.0] — 2026-11-11 · Android versionCode 7
### Added
- Tools tab: 18 one-tap jobs (cover letter, meeting → actions, summarize, flashcards, quiz, reply in context, tone check…) and offline Redact & restore / Text checks.
- Fix by sentence: AI-sounding sentences flagged with the reason, rewritten one at a time.
- Privacy router and Privacy tab: sensitive text stays on your phone / computer instead of a cloud engine.
- Standard Material 3 bottom navigation; Settings moved to a header gear.
### Changed
- Back goes up one level instead of closing the app; open tool kept across tabs.
- Account/server errors no longer say "invalid key".

## [1.4.0] — 2026-11-10 · Android versionCode 6
### Fixed
- The AI no longer just echoes your message back: follow-ups were sent to the model as the *previous answer* instead of the new message.
- Thinking models on Ollama (qwen3, DeepSeek-R1) no longer look frozen — their reasoning field is now handled. Reasoning is off by default so replies are immediate.
### Added
- Real conversation mode: chat with memory of earlier turns. Write and Humanize still trigger automatically (or pick Chat / Write / Humanize).

## [1.3.0] — 2026-11-10 · versionCode 5
### Added
- "Show model reasoning" toggle for thinking models (web + Android).
- Android downloads resume automatically after a connection loss; web model downloads (browser and Ollama) resume too.
- Web: download and remove models inside your own Ollama, with progress and a hardware-fit check.
### Fixed
- Web: recovery from WebGPU device loss, serialized GPU operations, smaller GPU memory footprint, optional Compatibility mode, and the app shell is no longer cached.

## [1.2.0] — 2026-11-10 · versionCode 4
### Added
- File and image attachments in chat (text, Word, PDF, photos), model-aware image support, share-into-app, voice input, ChatGPT-style input box.
- "Get started" card; **Full** (~28 MB, on-phone AI) and **Lite** (~1.5 MB) Android builds.

## [1.1.0] — 2026-11-10 · versionCode 3
### Added
- Chat-first layout; AI models that run on the phone (Qwen, DeepSeek-R1, Phi-4 mini, TinyLlama) with hardware-fit guidance and verified downloads.
- Privacy Shield, reading level, "needs a source" flags, writing receipts, quick tools.

## [1.0.1] — 2026-11-10 · versionCode 2
### Fixed
- Clear message instead of a raw 400 when the built-in engine is not switched on.

## [1.0.0] — 2026-11-10 · versionCode 1
- First release: Studio, Chat, History, engines (built-in, Ollama on Wi-Fi, bring-your-own API key), accounts and sync.
