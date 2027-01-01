# Changelog

All notable changes to Adhvo (called Pathik in 2.x and Humanizer before that). Format: [Keep a Changelog](https://keepachangelog.com), versioning: [Semantic Versioning](https://semver.org).
The web app, server and Android app share one product version. Android `versionCode` increases by one every release.

## [3.3.3] — 2027-01-01 · Android versionCode 42 · web & server · desktop
### Security
- **Two people who use one browser or phone no longer get each other's texts.** Signing in with another account used to copy the rewrites of the person before into it, and on the website their memory and writing voice too. Signing out now puts these away until the same person signs in again. Chats were never synced and stay on the device.
- **"Share this phone" is encrypted.** Phones and computers on the same Wi-Fi sent each other readable text, and the code from the QR picture with it. Now the code never crosses the network and everything is locked with it. Phones that help each other both need this version, and have to scan the code once more.
### Fixed
- Android: reminders understand dates ("on 5 January", "on the 5th", "in 3 days at 5pm"), "in half an hour" and "at midnight tonight". A time that has passed is said, not silently accepted.
- Android: "Remind me every day at 8" repeats. It becomes a habit in Tools → Goals & habits; so do weekdays and days of the week.
- Android: an alarm for "6 in the evening" rings in the evening, "every weekday" repeats, and for a later date the app says that the phone's clock can't do that, instead of setting it for the next morning.
- Android: questions and writing requests that mention a timer, an alarm or a meeting are answered, instead of starting a timer or opening the calendar.
- Android: "Done" tapped after midnight counts for the day the reminder was about.
- Rewrites: the newest 500 are kept, not 30, and the list says whether it is synced.
### Added
- A computer without a camera can connect to a shared phone by typing a 16-letter code.

## [3.3.2] — 2027-01-01 · Android versionCode 41 · web & server · desktop
### Fixed
- **Android could lose a question.** A chat was saved only when its answer was complete; starting a new chat, closing the app or a failed answer lost the question. It is saved the moment it is sent, and so is the part of an answer that is there when you leave.
- **Android: Stop deleted the answer.** What was written stays. Stopped before the first word, the question shows "No answer yet" with "Try again".
- Android: "Try again" works in chats opened from the history. When the new answer fails, the old one stays. Trying a quick typed edit again works on the text it was asked for, not on its own result.
- Website and desktop: with Adhvo open in two tabs, a waiting answer said "Stopped." until its first words came. The other tab now says that it is being answered there, and can no longer write an older copy over a finished answer.

## [3.3.1] — 2027-01-01 · Android versionCode 40 · web & server · desktop
### Changed
- **Waiting for an answer says what is happening** instead of showing three dots, on the website, desktop and Android: "Thinking…", "Starting qwen3:8b…", "Searching your files…", "Looking at your picture…". After 4 seconds it shows how long it has been, after 15 what to expect.
- **Answers flow onto the screen** instead of arriving in a few large lumps. With "reduce motion" or "remove animations" on, nothing moves.
- A question to your files or offline knowledge appears in the chat at once, also while they are being searched.
- The free AI asks a second model after 4 seconds of silence, not 7.
### Fixed
- Android: scrolling back while an answer is being written no longer jumps to the end.

## [3.3.0] — 2026-12-31 · Android versionCode 39 · web & server · desktop
### Security
- A hosted server refuses to follow a redirect from an AI address a visitor typed in, and checks every such address at the moment of connecting. Before, a redirect could lead it into its own network.
- The free AI counts what is really read and written. Attached sources used to be free, and a one-word message cost as much as a long one, so ordinary chats now go several times further on the same daily allowance.
### Fixed
- **Android kept only 50 chats** and silently deleted the oldest. There is no limit now.
- **The website dropped the oldest half of the chats when the browser's small storage was full.** All chats are now in the browser's database, and you are told if there is no room anywhere.
- **An interrupted save could empty the chats, goals or vault on Android.** Every file is now replaced only when the new one is complete, and the one before is kept.
- Turning the phone no longer clears what you were typing.
- Closing the app during an answer no longer counts as a crash of the graphics chip.
- A model's memory (1 to 4 GB) is given back when the app is in the background.
- The Android app can now really import the website's chat export.
- "Forgot password?" is offered only where the server can send email. Someone else's wrong guesses no longer lock you out of your account.
- Unknown addresses answer "not found" instead of showing the app; `robots.txt` and a sitemap exist.
- Models and buttons in Settings fit with very large text.
### Added
- **Back up everything on the website** (account menu), in the same file the phone app uses, so it also moves chats, notes, courses, flashcards and map pins between phone and computer.
- Change your password, and sign out your other devices, on the website and on Android.

## [3.2.0] — 2026-12-30 · Android versionCode 38 · web & server · desktop
### Added
- **Chats with a model on your phone go much further.** The model keeps the whole conversation in mind instead of the last few lines, up to 8,000 tokens with Gemma 4 on phones with 8 GB of memory and 16,000 with 12 GB. It reads only your new message, so the second answer starts sooner than the first.
- **Follow-up questions about a photo** with Gemma 4: the picture stays in the conversation.
- **Your voice stays on your phone.** On Android 12 and later, speech becomes text on the phone itself, also with no internet. Where a phone can't, Adhvo asks before using its speech service. Tune → Keep my voice on this phone.
- **Try the graphics chip** under Settings → AI models: Adhvo times a model on both chips of your phone and keeps the faster one. If the graphics chip ever fails, the model goes back to the processor by itself.
### Changed
- The small models inside the browser remember longer chats too, twice as much on a computer as before.
- An answer from a model on the phone stops after about 1,500 words and says so, instead of running on for minutes. "Go on" continues it.
### Fixed
- "Remind me, what is my dog called?" was saved as a task instead of being answered.
- Reading aloud never uses a voice that is made online.

## [3.1.0] — 2026-12-30 · Android versionCode 37 · web & server · desktop
### Added
- **The lists of models that run on your own phone or computer keep themselves current.** The server reads Google's phone model library and the Ollama library once a day; the apps fetch that list. New on phones: Qwen 3.5, Granite 4.2, MiniCPM V 4.7, Ministral 3, SmolLM 3, InternVL 3.5 and Qwen 3 8B. We ran all of them except the last, and the app says so for any it has not tried. In the browser: Qwen 3.5, Gemma 4, LFM 2.5, SmolLM 3 and Ministral 3. Models of earlier generations are shown only to people who have them.
- **Try again** after an answer that failed on Android, with "Answer on this phone" when a model is downloaded, or a way to get one.
- **Backup of everything on Android**, under Settings → Chats & Vault: chats, notes, goals, tasks, courses, flashcards, map pins, drawings, recipes, memory and the locked vault in one file. Restoring adds what is missing and replaces nothing.
### Changed
- On phones the models that suit yours come first, and the storage a model needs is stated in full: the download and the copy the engine prepares from it.
- Google's on-phone engine is now version 0.21.
### Fixed
- **Downloading Gemma 4 on a phone failed at the end.** Google replaced the files on 14 December, so they no longer matched the fingerprint in the app. Every model is now tied to an exact version of its file. A Gemma 4 you already have keeps working.
- **The Android app closed by itself when the phone's storage filled up while a model was being prepared.** It now checks first and says how much room is needed.
- A phone with the Google Play app can be linked to one with the app from the website, and the other way round.
- Newer cloud models that refuse a "temperature" setting now answer.
- A small model in the browser never became ready if the browser blocks service workers.
- Small models now also know what Adhvo is.
### Security
- The website sends headers that stop other sites from framing it, and that keep browsers on the encrypted connection.

## [3.0.2] — 2026-12-30 · Android versionCode 36 · web, server and desktop unchanged
### Changed
- Buttons, choices and list rows on Android are smaller, so more fits on a screen. They are as easy to tap as before.
### Fixed
- Two switches under Settings → Devices were bigger than all the others.

## [3.0.1] — 2026-12-30 · web & server · Android and desktop unchanged
### Changed
- The privacy policy says what Google's QR code scanner sends on Android, as the Google Play data safety form does.

## [3.0.0] — 2026-12-30 · Android versionCode 35 · web & server · desktop
### Changed
- **Pathik is now Adhvo**, from the Sanskrit for a road. Only the name and the lettering changed: the traveller stays, and so do your chats, files, packs and settings.
- On Google Play the app is `com.adhvo.app`. An app installed from the website or GitHub is a separate one there and keeps updating from GitHub.
### Kept on purpose
- The data folder `~/.pathik`, the `PATHIK_…` settings, the `x-pathik` header and the pairing links, so nothing has to move again. Release files also carry the Pathik and Humanizer names, which is where older apps look for updates.

## [2.2.0] — 2026-12-29 · Android versionCode 34 · web & server · desktop with its next release
### Fixed
- **The chat knows what Pathik is.** It could take the name for a travel app and ask about your trip, or make up what the app does.
- Exported chats are called `pathik-chats-…`, and connected tools see the name Pathik.
### Changed
- **The old name is gone from the inside too.** What was saved under it is carried over the first time you open the new version: chats, files, notes, settings and downloaded languages in the browser, and the folder `~/.humanizer`, which is now `~/.pathik` (a link stays at the old place). Reload Pathik if it is still open in another tab.
- Server settings are called `PATHIK_…`. The `HUMANIZER_…` ones keep working.
### Kept on purpose
- The Android app ID, the desktop app ID and the old download names, without which installed apps would never update; the encryption labels, without which locked chats could not be opened; and what older apps need to pair, join and open shared files.

## [2.1.2] — 2026-12-29 · Android versionCode 33 · web, server and desktop unchanged
### Changed
- The Google Play build no longer asks to display over other apps: nothing in it used that.
- The Android tour described a floating button that most downloads don't have. It now names only the Quick Settings tile.

## [2.1.1] — 2026-12-29 · Android versionCode 32 · web, server and desktop unchanged
### Fixed
- Short messages such as "Copied" and "Your report was sent" appeared behind the keyboard when it was open. They now show above it.
- This is the first Android release with the changes of 2.1.0.

## [2.1.0] — 2026-12-29 · Android versionCode 31 · web & server · desktop unchanged
### Added
- **Report this reply** (Android): the flag under an answer sends that answer, a reason and a note to us. Nothing else from the chat is included.
- **A privacy policy** at [ai.jabin.org/privacy](https://ai.jabin.org/privacy), linked from the app and the website, and a page to **delete an account without the app** at /delete-account.
- **A build for Google Play** (`bundleFullPlay`): the standard app, but Play delivers its updates, so it cannot install apps.
### Changed
- New Android installs use ai.jabin.org as their server. It is the same server as before, under its proper name.
### Fixed
- When a server answers with an error page, the Android app says so in words instead of showing the page's HTML.
### Tests
- Android tests that start a server no longer fail now and then because another program on the computer already had the port.
### For whoever runs the server
- Reports are kept for 180 days: read them with `node server/reports.js`. Set `HUMANIZER_REPORT_TO` to get each one by email too.

## [2.0.3] — 2026-12-29 · Android versionCode 30 · web, server and desktop unchanged
### Changed
- The Android welcome tour opens with **Your world, wherever you go**, like the website, and its "Use it everywhere" page now says "Pathik goes where you go."

## [2.0.2] — 2026-12-29 · web & server · desktop and Android unchanged
### Changed
- Pathik has a line of its own: **Your world, wherever you go.** It opens the welcome tour and describes the site in search results and when you install it. The Android tour gets it with the next Android release.

## [2.0.1] — 2026-12-29 · web & server · desktop · Android unchanged
### Fixed
- The website offered no Mac or Windows download, and the desktop app could miss updates, once the project had more than 20 Android releases. Both now look through 100.

## [2.0.0] — 2026-12-29 · web & server · desktop · Android versionCode 29
### Changed: Humanizer is now Pathik
- **A new name.** *Pathik* (पथिक) is Hindi and Sanskrit for a traveller. The app long ago became more than a rewriter: private AI, tools, and knowledge without internet. **Humanize** is still here, as one of its features.
- **A new mark:** a traveller with a backpack, on every icon: website, installed web app, desktop, menu bar, Android home screen, notifications and Quick Settings.
- **A new start screen:** a dot walks up a winding road and becomes the traveller. It plays once per browser session, and on Android 12 and newer. With animations switched off you see the finished picture.
- The welcome tour starts with what Pathik is. People who used Humanizer are told about the new name once.
### Unchanged, on purpose
- **Your data and updates.** Chats, files, packs and settings stay where they are, and Android phones update as usual. The Android package id, the `~/.humanizer` folder, `HUMANIZER_…` settings, pairing, QR codes, and chat and course files keep the old name inside, so old and new versions work together.
- Releases carry the old Android file names next to the new ones, because apps from before 2.0 look for them.
- On a Mac, Pathik installs beside Humanizer: delete the old app. Both use the same data.
### Fixed
- The notification shown while a phone serves a computer had a plain square for an icon.
### Tests
- Every copy of the mark is compared with one source, the names that old installs depend on are pinned, and the rename note, tour and start screen run in a real browser.

## [1.34.0] — 2026-12-29 · Android versionCode 28 · web, server and desktop unchanged
### Added: offline knowledge on Android
- **Knowledge**, a new app: keep Wikipedia, NHS medicines, travel guides and thousands more references from the Kiwix library on the phone. Look something up and read it without any AI.
- **Ask it in a chat.** Tap the folder in the message box and choose what answers come from: the AI alone, your files, or offline knowledge. Answers name the article, every sentence is checked, and a tap opens the article.
- **Learn** can make courses from offline knowledge, with sources.
- Downloads go on when you leave the app, wait for Wi-Fi unless you say otherwise, and are checked against Kiwix's published fingerprint. Several mirrors are tried and the fastest is used.
- **Open a .zim file** you already have, for example copied from a computer.
- A question in another language is tried in English if that language is downloaded in Translate.
- The phone makes the same file as the desktop app: 1,347 NHS articles compared one by one, and the whole word index, with no difference.
### Changed
- Reading text on Android is about ten times faster and no longer uses memory for every search. Files and notes benefit too.
### Fixed
- An answer could cite a source number that was missing from the list below it. The list now shows the sources the answer uses, with all their numbers.
### Tests
- 6 more Android tests: articles, packs and the catalogue against the desktop's own results, damaged packs, and 60,000 random texts through the old and the new reader.

## [1.33.0] — 2026-12-29 · web & server · desktop · Android versionCode 27
### Added: the Toolkit apps on Android
- **Learn, Notes, Offline maps, Translate, Medicines, PDF tools, Whiteboard and Data tools**, as native screens. All of them work with no internet once their data is on the phone, and what you make stays on the phone.
- **Maps:** the whole world as an overview, then any area down to its streets, with search ("hospital", nearest first), pins, measuring and GPX. Pune, 18,302 places, takes 7 MB.
- **Translate:** the same engine as Firefox's private translation, about 35 MB for each language.
- **Medicines:** a ready-made 19 MB download, checked against its fingerprint. The computer version still reads the FDA's own 1.9 GB of labels.
- **Notes the assistant can answer from**, if you allow it; answers name the note.
- Courses, flashcard timing, data steps, PDFs and translations run the web app's own code inside the app, so both give the same result.
- Not on Android yet: offline knowledge packs (Wikipedia and others). They need the desktop app.
### Changed: how it looks and works
- **Android** has a new look: the Manrope typeface, soft cards, grouped lists, pill choices, one large main button at the bottom, light haptics. Each screen has one title and one back button. Everything stops moving if the phone is set to remove animations.
- **Every web screen was checked at six widths, light and dark.** Fixed on phones: the Send button was cut off, the Library's search card collapsed into a one-word column, notes and data tools were stacked instead of one thing at a time, and hints spoke of a mouse. The whiteboard now moves and zooms with two fingers.
- One way back inside an app instead of two, the same arrow on every dropdown, no capitals for labels, nothing smaller than 12 px, flat buttons, larger checkboxes.
- Less used actions on a reply sit behind "More" on phones. The tiny number in a ring is now "AI score 12".
### Fixed
- Data tools showed your input as if it were a result before any step was chosen.
- A note's preview said "Empty" until it was reopened.
- Medicine labels are readable: no repeated headings, bullets on their own lines, nothing cut in the middle of a word. The warning about them is no longer in the colour used for success.
- The map was empty at street level where no area was downloaded. The world overview now always lies underneath.
- A lesson no longer repeats its title, and a new quiz scrolls into view.
- White text on a hovered blue button was too faint in the dark theme.
- **Android:** a long model name pushed the privacy lock off the screen; a cloud engine had the green icon that means private; the clock was unreadable after a theme change. Library search now matches the same word forms as the web app.
### Tests
- 7 Android tests hold the phone to the web app's own answers (words, map tiles, translation models). 8 browser tests more: a 360 px touch screen, and the shared code as the Android app runs it.
- The browser tests no longer hang now and then: two files could pick the same port, and the error went unheard.

## [1.32.0] — 2026-12-29 · web & server · desktop · Android unchanged
### Added: apps, in the Toolkit
- **Offline maps** (desktop and local app). Start with the whole world, then download any area down to its streets, shops and paths. Search towns, streets or "hospital" with no internet and see the nearest first; pins in layers; measuring; GeoJSON and GPX in and out. Local names, Hindi included.
- **Medicines** (desktop and local app). Over 13,000 medicines from US drug labels: by name, by brand or by what they are for, and what the labels themselves say about taking several together. Homeopathic products are marked and come last. It is reference text, not advice.
- **Learn.** A course from any topic, your own files or an offline pack: lessons (with sources), quizzes, and flashcards that come back just before you forget them (FSRS). Share a course as a file; cards open in Anki.
- **Notes.** Markdown, `[[links]]` and backlinks, #tags, tasks. If you allow it, the assistant answers from them.
- **PDF tools.** Merge, split, reorder, rotate, number, watermark in any language, pictures to PDF and back, text (scans too), shrink, remove hidden details.
- **Data tools.** 76 operations you can chain: decode, hash, encrypt, convert, sort, extract. It recognises packed text and offers to unpack it.
- **Whiteboard.** Pen, shapes, arrows, text; saves itself; PNG and SVG.
- Every app opens from the search box (⌘K). Everything you make in them stays on your device.
### Added: offline knowledge
- **Look something up and read it** without any AI, **starter sets** in one click, and packs that **keep themselves up to date** if you switch it on.
### Changed: a fraction of the disk space
Downloads are squeezed as they arrive, and the original is not kept:

| | Download | On your disk, ready to search |
|---|---|---|
| Wikipedia, 50,000 articles | 297 MB | 62 MB |
| NHS Medicines | 15 MB | 0.8 MB |
| Medicines (US labels) | 1.9 GB | about 20 MB |
| Map of Pune, every street | 14.6 MB | 5.9 MB |

- Packs from 1.31 are squeezed by themselves the first time the app starts. A `.zim` file you added yourself is left alone; the app tells you when it is no longer needed.
- Articles keep their words, not their pictures (they were never shown). Maps leave out building outlines unless you ask for them. Library search vectors take a quarter of the space, with the same results.
- The Library shows how much room everything takes and how much was saved.
### Fixed
- **Downloads, web search and AI providers on slower or distant connections.** Each connection attempt had only a quarter of a second, so far-away servers (for example the FDA's, from India) could fail every single time. Now three seconds.
- A failed download always says why, and brief drops are retried.
- Search matches more word forms: allergy and allergies, athlete's and athletes. The right Wikipedia article comes first for 22 of 25 test questions (21 before).
### Tests
- 14 server, 35 client and 7 browser tests more, with every new screen in the accessibility audit; damaged map files, dropped connections, and all hashes against reference values.

## [1.31.0] — 2026-12-29 · web & server · desktop · Android versionCode 26
### Added
- **Offline knowledge** (desktop and local app). Wikipedia, NHS medicines, travel, cooking, Python and thousands more references from the Kiwix library, kept on your computer. Ask in a chat with **Files → Offline knowledge**: the answer cites the article, every sentence is checked, and you can open the article at that passage. Works with no internet.
  - 50,000 Wikipedia articles are ready to search about 16 seconds after the download, and a search takes about 20 ms. No Docker, no database server, no AI model needed to index.
  - Downloads resume, move to a faster mirror by themselves, and are checked against the published checksum. Updates replace a pack only when the new one is complete. Your own `.zim` files work too.
  - Ask in Hindi (or another language) and an English pack still answers, once that language is downloaded in the translator.
- **Offline translator** (Toolkit → Translate offline). More than 50 languages, including Hindi, Marathi, Bengali, Gujarati, Tamil, Telugu, Kannada, Malayalam and Urdu, with the engine and models behind Firefox's private translation. About 20 to 35 MB per direction, once. The text never leaves your device.
- **Ask in one language, find it in another.** Library search by meaning now has a multilingual model (50+ languages, 130 MB) next to the English one (25 MB).
- **E-books, scans and photos of pages** in the Library. EPUB chapters are cited by name. Scanned PDFs and pictures are read on your device in English, Hindi, Marathi, Spanish, French, German, Russian and Arabic. Check numbers from a scan against the original.
- **Test speed** next to each installed Ollama model: words a minute on your computer, and what that feels like.
- **Android:** e-books, every language in the Library and in answer checking, long chats and long messages that are no longer cut, and the same address protection as the web app.
### Search quality, measured
- Every change to search is now tested on 41 questions in seven languages and 16 the files cannot answer. The right passage comes first for 27 of 27 direct questions with nothing downloaded. With the multilingual model, 6 of 7 questions asked in one language about a file in another are answered; before, none were. `npm run eval:search` prints the table.
### Fixed
- **Your Library reads every language.** Hindi, Russian, Arabic, Japanese and other non-English files were refused with "Couldn't find any text", because words were recognised by English letters only. Passages, search, word counts, long-text splitting and the free allowance now work in any script. Word forms meet in Hindi and Russian too (कर्मचारियों finds कर्मचारी), and accents are optional ("premiere" finds "première").
- **Answers in other languages are really checked.** A Hindi answer used to be marked as backed by your files no matter what it said. Made-up sentences and wrong numbers are now flagged (२० and 20 count as the same number), and an answer in a different language from the file is marked "check it" instead of being guessed at.
- **Long chats keep what you said.** Only the last 10 messages reached the model, each cut to 1,500 characters. Now as many whole messages go in as the model can take. If some do not fit, the model is told so, and so are you, under the reply.
- **Long messages and documents are never cut silently.** The end of a pasted message (after 4,000 characters) and of a document being edited (after 40,000) used to disappear. A document too long for the model is now refused with a clear message.
- **Ollama gets the room it needs.** The window was fixed at 8K, and Ollama silently drops what does not fit. It now grows (up to 64K) when a prompt needs it, within the model's own limit and this computer's memory. `HUMANIZER_NUM_CTX` sets it by hand.
### Security
- **Private addresses hidden inside IPv6** (NAT64, 6to4, Teredo, IPv4-compatible and more link-local ranges) are blocked wherever the server fetches an address it was given.
- **No known vulnerabilities in any dependency**, down from 11. Spreadsheets are now written without SheetJS, which has unfixed issues; each table gets its own sheet with a frozen bold heading row.
### Changed
- Suggested Ollama models are current ones (Qwen 3.5, Gemma 4, gpt-oss, Qwen 3.8).
- The offline copy of the app forgets files from old releases after a week, instead of keeping every release forever.
- Every push is checked automatically: types, unit tests, browser tests, Android tests and dependency advisories.
- **Short last lines are not lost.** The last sentence of a section could be left out of the Library's index if it was short. A heading now also starts a new passage, so a citation points at the right topic. Files added before this update keep their old index: remove and add them again to benefit.
- **Decimals no longer break the answer check.** "1.5 kg" was read as two sentences, and a correct answer was marked as unsupported.
- Background work (noting facts, planning a research search) uses a smaller installed model when there is one, so the chat's own model stays ready.
### Also new
- **Social publishing (hosted servers, opt-in).** Connect YouTube, TikTok, Instagram, Facebook Pages, LinkedIn, X, Threads and Pinterest accounts and publish to them from the new **Social** page or through a MuAPI-compatible API (API keys, connect links for your app's users, publish, results, webhooks, media upload). Off unless `HUMANIZER_SOCIAL=1` and `SOCIAL_ENCRYPTION_KEY` are set; each platform needs its own developer app. See [docs/SOCIAL.md](docs/SOCIAL.md).

## [1.30.0] — 2026-11-20 · web & server · desktop · Android unchanged
### Added
- **The chat picks the options from what you write.** When a message plainly asks for one of the composer options, it is switched on for you and the message is marked (for example **WEB (AUTO) ·**) so you can see what happened:
  - **Actions** for a bare order to open an app: "open terminal", "launch Safari", "can you open the calculator?". Actions then stays on for that chat. It still asks before it does anything.
  - **Research** for "do some research on…", "deep research…", "write a report on…", "in-depth analysis of…".
  - **Web** for "search the web…", "latest news on…", "weather in…", "bitcoin price", "who won…", "google it".
  - **Files** when you point at your own material and the Library has files: "according to my documents…", "in my files…", "summarise my notes". Messages about your computer's files ("list my files", "delete my files") don't count.
  - **Web, Research and Files apply to that one message only** and leave your switches as they were. Questions about how to do something ("how do I search the web in Chrome?"), messages with a switch already on, Vault chats and slash commands are left alone.
  - **Turn it off** with **Pick options automatically** in the Tune menu (on by default; remembered). Web and Research send your question to a search service, as when you switch them on yourself.
- **"open terminal" now tells you what is missing.** If Actions has no way to open apps, the reply says exactly what to switch on for where you are: **Plugins → Computer** in the app, or, on the website, connect it to your computer and tick **Use my computer for me** (and whether the app there has computer tools on), instead of the model answering "I can't".
### Fixed
- **Searching your files with a message that says where to look.** "According to my documents, how many days of leave do I get?" found nothing, because the words "according to my documents" were part of the search. The search now uses only what you asked; the model still sees your whole message.
### Tests
- 14 unit tests for the picker (each option's wording and its negatives, already-on and unavailable options, how-to questions, Vault, slash commands, the Files wording, the cleaned search text) and 4 for the open-an-app order; 6 browser tests (Web for one message with sources and the switch untouched, Research with its three searches and report, Files with proof, Actions with computer tools off and then on with the approval card denied so nothing opens, nothing marked for how-to or ordinary messages, switching it off survives a reload).

## [1.29.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Thumbs up / down on replies.** Two buttons in a reply's toolbar. Click again to take a rating back; only one rating at a time. A rating belongs to the **version** it was given on, so a thumbs-down reply you regenerate keeps its mark and the new version starts unrated. After a **thumbs down** a small line under the latest reply offers **Try again** (the old reply stays as a version). Ratings are saved with the chat, are in its export, and **stay on this device**: nothing is sent anywhere.
- **Your own writing styles.** In the composer's **Tune** menu, a new **Writing style** group right after **Tone**: **None**, your styles, and **New**. A style is a name and a few lines on how replies should sound ("Short sentences. Friendly. No jargon. End with one next step."). While one is chosen, **every reply in the chat follows it** (normal, file, web and research answers and agent tasks), and its name shows in the Tune button. Styles can be edited and deleted, are kept on this device (up to 20), and the choice is remembered after a reload. A new style is chosen as soon as you save it. A project's instructions and a recipe still apply alongside the style.
### Fixed (found by the accessibility audit while building this)
- The **Creativity** slider in the Tune menu had no label for screen readers; it is now connected to its heading.
### Tests
- 4 unit tests for styles (a name and a description are needed, trimming and caps, damaged stored data, the text added to a request) and 1 for ratings belonging to a version; 6 browser tests (rating, changing your mind and taking it back, Try again after a thumbs down makes an unrated new version while the old one keeps its mark, a rating survives a reload, a new style is chosen, shown in the Tune button and reaches the model, None switches it off, validation messages, a style survives a reload, editing applies to the next message and deleting falls back to none). The accessibility audit now covers the Tune menu with the style form.

## [1.28.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Slash commands.** Type **/** at the start of the message box for a menu of commands (arrow keys, **Enter** or **Tab** to choose, **Esc** to close, or click):
  - **/web, /research, /files, /actions** switch those composer options on or off (only the ones available on this site and in this chat are listed; **/files** appears once your Library has files);
  - **/study** starts **Study mode** for the chat you are in;
  - **/summarize, /explain, /proofread, /translate, /brainstorm** drop a ready-made prompt in the box for you to finish (nothing is sent);
  - **each of your installed recipes**, under its own name, starts that recipe in this chat.
  - Names that start with what you typed come first; text that matches nothing, a slash in the middle of a sentence, or a path like `/usr/bin` is sent as a normal message.
- **Study mode.** A built-in tutor: it asks what you already know, explains one small step at a time with an example, checks your understanding with a question before moving on, gives a hint instead of the answer when you are wrong, won't do graded homework for you, offers a short quiz at the end, and keeps replies under 150 words. It shows in the recipe bar like any recipe, and you can stop it there.
- **Keyboard shortcuts sheet.** Press **?** (when you are not typing in a box) or choose **Keyboard shortcuts** in the menu at the bottom of the sidebar. **Esc** closes it.
### Tests
- 9 unit tests (what counts as a slash query, what is listed and in what order, unavailable commands left out, recipes added without hiding a built-in, the study recipe is valid) and 10 browser tests (the list and its filtering, Enter toggles Research and Web and clears the box, arrow keys and clicking, Esc, a slash mid-sentence, a prompt command fills the box and sends nothing, an unmatched slash text is sent, /study shows the recipe bar and the tutor instructions reach the model, study can start mid-chat and be stopped, ? opens the list and typing ? in the box doesn't, the sidebar entry). The accessibility audit now covers the slash menu and the shortcuts dialog in both themes.

## [1.27.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Side panel for pages, documents and long code.** When a reply contains something worth a closer look, its toolbar gets an **Open in side panel** button. The panel opens **next to the chat** (full screen on a narrow window, like the Canvas) and shows:
  - a **web page or SVG** the model wrote, on its **Preview** (a sandboxed frame with no access to the app and no network, as before) with a **Code** tab for the source, **Save** and **Copy**;
  - **long code** (15+ lines) with highlighting and **Copy**;
  - **the reply as a document** (a long reply with headings, or any reply you asked to be a Word, PowerPoint, PDF or Excel file): rendered, with **Download** (Word, PowerPoint, PDF, web page, Markdown, CSV/Excel when it has a table) and **Copy**. The panel is titled by the document's first heading.
  - When a reply holds several parts there are tabs (Page, Code, Document). The panel reads the reply as it is now, so it follows **Regenerate** and the `‹ 1/2 ›` version switcher. **Esc** or the × closes it. It belongs to its conversation, so a new chat doesn't show the old chat's panel, and it shares its place with the Canvas (opening one closes the other).
### Fixed (found by the accessibility audit while building this)
- The code block's **Save** button was announced as "Download as a file", which didn't contain its visible text "Save"; it is now "Save page as a file".
- A code block that scrolls sideways or down **couldn't be reached with the keyboard**; it is now a focusable region, labelled with its language.
### Tests
- 7 unit tests (what counts as a page, a long snippet, a document and when asking for a file makes the reply one, ordering and unique ids) and 7 browser tests (a generated page previews beside the chat in a sandboxed frame and its source is one tab away; closes with the button and with Esc and reopens; a long document opens as a document titled by its heading with Download and Copy; an ordinary answer has no panel button; opening the Canvas closes the panel and the reverse; full screen on a narrow window; hidden in another chat). The accessibility audit now covers the panel in both themes.

## [1.26.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Projects.** A project groups related chats under one name, with instructions that apply to all of them. In the sidebar, **New project** (or the **+** beside **Projects**) opens a dialog for a **name**, optional **instructions** (up to 4,000 characters, for example "Write for a first-year student. Keep answers under 150 words.") and an optional **Library collection**. A new project opens a first chat inside it.
  - **The instructions go with every request** in the project's chats (normal answers, file and web answers, research reports and agent tasks), and a small "Project: <name>" bar shows which project you are in. Edit them any time; the next message uses the new text.
  - **A collection makes the project answer from those files:** chats created in it start with **Files** on, scoped to that collection, with the same citations and the same plain "I couldn't find that in your files" when the files don't say.
  - **In the sidebar** a project is a folder you can fold, listing its chats (newest first) and a **New chat in <project>** entry; its chats are not repeated in the dated lists. **Move to <project>** and **Remove from project** are in each chat's menu, so existing chats can be filed.
  - **Deleting a project keeps its chats**, which go back to the normal list. Vault chats are never put in a project.
- Projects are kept in this browser, like chats (up to 50). They are not synced to your account yet.
### Tests
- 7 unit tests (cleaning and capping, damaged or oversized stored data, the text added to a request), 6 browser tests (a new project opens a chat inside it and its instructions reach the model; a chat outside gets none; projects survive a reload and a chat moves in and out; editing applies to the next message; an empty name can't be saved and deleting keeps the chats; a project tied to a collection answers from those files with citations and refuses what they don't say), and the accessibility audit now covers the project dialog and the sidebar with a project, in both themes.

## [1.25.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Versions of a reply (`‹ 1/2 ›`).** Regenerate no longer throws the old reply away. The new reply replaces it on screen, and a small `‹ 2/3 ›` switcher in the reply's toolbar takes you back to any earlier one, with everything that belonged to it (text, engine, AI score, sources and their checks, the "where did this run" ledger). Copy, Canvas, Studio and Download act on the version you are looking at. Versions are saved with the chat (the newest 8 are kept) and survive a reload.
- **Regenerate with another engine.** In the reply's compare menu, "Regenerate with <engine>" answers the same request with that engine's first model and keeps the previous reply as a version. (The menu still has "ask one more engine", which shows a second answer side by side.)
- **"Use this answer" keeps what it replaces.** Taking a side-by-side or consensus answer used to overwrite your reply for good; now the reply it replaces stays as a version.
### Behaviour to know
- A failed regenerate (an error) is not kept as a version, and stopping a regenerate before it has written anything puts the previous reply back instead of leaving a gap.
- Regenerating still starts the conversation again from that reply, so messages after it are dropped, as before; the versions are of that one reply.
- A side-by-side answer or consensus panel belongs to the version it was asked on, so it closes when you switch versions.
### Tests
- 11 unit tests (keeping, switching, the cap of 8, errors and empty replies not kept, fields not leaking between versions, cancelling), 3 browser tests (regenerate keeps the old reply and shows 2/2, going back and forth restores the exact earlier reply and disables the arrows at the ends, three versions survive a reload at the same position, Copy copies the version showing and not the toolbar). The "Regenerate with another engine" and "Use this answer" paths are covered by the same version logic but not by a browser test, because that would need a second engine configured.

## [1.24.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Deep research.** A new **Research** switch next to **Web** in the composer. Instead of one search, the app asks the model for a couple of different searches on your question, runs them all (your question plus two planned ones), reads the pages from every search, picks the best passages across them, and the model writes **one structured report**: a title, a summary, a few sections, and a "Gaps and disagreements" section when the sources conflict or leave part of the question open. Every factual sentence carries a numbered citation, and the same check as for Web answers marks which sentences a source really backs. Progress shows as it goes ("Planning the searches…", "Searching 2 of 3: …", "Reading 9 pages…"). The report can be downloaded as Word, PDF, Markdown or Excel like any reply, and Regenerate rewrites it from the same sources without searching again.
- Research turns **Web** on, and turning Web off turns Research off. It is not offered in a Vault chat.
### How it stays honest
- A report is written only from the numbered passages; if the pages say nothing about the question, you get "I couldn't find that on the pages I read" instead of a report built from nothing. A search that fails is skipped (and if every search fails, you see the error). The planning step needs no special model: if its reply is useless, the app just searches your question.
### Cost to know about
- Research makes **3 searches** per question, so it uses a search plan's quota about three times faster than a Web answer. The hosted site allows 60 web lookups per visitor per hour (about 20 research questions), and its free search plans (Tavily, Google grounding) are shared by all visitors.
### Tests
- 11 unit tests (planning, parsing a messy reply, merging pages, repeated addresses, a failed search, all searches failing, nothing relevant, cancelling), 5 prompt tests (report format, grounding and injection rules kept, bounded source size, normal Web answers unchanged), 4 browser tests (3 searches and the planning request happen, the report is written from numbered sources with citations, normal Web stays at 1 search, Web off turns Research off, an unanswerable question gets the plain "couldn't find").

## [1.23.1] — 2026-11-20 · web, server & desktop · Android unchanged
### Fixed
- **Choose a folder with a real folder window.** Plugins → Computer had only a text box for the workspace folder, because a web page can't open a folder picker that returns a real path. There is now a **Choose folder…** button that opens your system's own folder window (macOS, Windows, and zenity/kdialog on Linux) and saves what you pick. It works in the desktop app and in a browser tab on `localhost`. Cancelling changes nothing, and your whole disk or home folder is still refused, whether picked or typed.
- **The Filesystem connection preset** asked for its folder with `window.prompt`, which the desktop app (Electron) doesn't have, so the button did nothing there. It now opens the same folder window (typing is the fallback).
- A paired website can't open the folder window, and the endpoint needs the same `x-humanizer` header as the rest of the agent API.
### Tests
- 6 server tests (the picked path is returned and saved, cancelling changes nothing, the home folder is refused, the header is required, a website with every permission is refused) and 3 browser tests that click **Choose folder…** (the folder is filled in and saved, then tools switch on; cancelling and the home folder change nothing). The real macOS window was opened once by hand to check its script.
- Found by the existing browser tests while building this: the new button's state was declared after the panel's early returns, which crashed Plugins → Computer once it loaded (and took the accessibility and web-mode tests down with it). Fixed before release.

## [1.23.0] — 2026-11-20 · web, server & desktop · Android unchanged
### Added
- **Use your computer from the website, not only from the app.** When you connect ai.jabin.org to Humanizer on your computer, the pop-up has a new, off-by-default choice: **Use my computer for me**. With it, Actions can run commands, open apps and addresses ("open Terminal"), write files in your workspace folder, use the clipboard, and on macOS take screenshots and use the mouse and keyboard. The desktop app and the local app already had these tools; now the hosted site can use them too.
- **Every action asks you first, on your computer.** Before any of those actions runs, a window drawn by your operating system (macOS dialog, Windows message box, zenity/kdialog on Linux) shows the real command or target and asks Allow or Deny. The website can't see or click it, so a compromised page can't approve for itself. No answer within 60 seconds, a closed window, an error or a computer with no dialog tool means **no**. At most 3 requests wait at once. Declined and approved actions are in the audit log with the website that asked.
- Read-only things (reading files in the workspace, web search and fetch) work as before and need no window.
### Fixed
- **Open an app on Windows and Linux.** `app.open` only worked on macOS even though it was offered everywhere; it now opens addresses and apps on Windows (PowerShell `Start-Process`, the target passed as data, never as command text) and Linux (`xdg-open`, or the program by name).
- **Commands on Windows.** `shell.run` always used `/bin/sh`, which Windows doesn't have; it now uses `cmd.exe` there, and the blocked-command list covers `format`, `diskpart`, `del`/`rd` on a drive root and `net user`. (Untested on a real Windows machine.)
- A website that was only allowed to read could, on the client side, be offered `files.write` if the app listed it; the app never did and the server refused it anyway, but the client now offers only `files.list` and `files.read` in that case.
### Tests
- 15 server tests for the new permission: Deny and Allow answers, nothing runs on Deny, the workspace boundary and blocked commands still hold after Allow, a read-only website is refused every control tool, unknown tools and switched-off computer tools are refused, a website can't grant itself the permission, long commands are shortened in the window. 2 client tests for which tools the model is offered. The real macOS dialog script was run once by hand (quotes, `&`, `$` and backticks pass through as plain text; a timeout counts as Deny).

## [1.22.0] — 2026-11-20 · web & server · Android unchanged
### Added
- **Excel (.xlsx) files.** "Download as…" now offers **Excel spreadsheet**, and a file request that names `xlsx` ("make an xlsx budget for a small shop") gets a table-shaped reply that the app turns into a real workbook in your browser, like the Word, PowerPoint and PDF files. Nothing is uploaded. A reply with several tables puts them in one sheet, with an empty row between them (it used to keep only the first table).
### Fixed
- **Type errors.** `FileIntent` was used but never declared, and `'xlsx'` was missing from the saved-message file types, so the TypeScript check failed even though the build passed. Both are declared now, and a branch in the file instructions that could never run was removed.
### Known limit
- A request that only says "spreadsheet" (no "xlsx") is still treated as a normal chat reply; use the Download menu for Excel in that case.

## [1.21.0] — 2026-11-19 · web & server · Android unchanged
### Added
- **Change a file by asking.** After "make a presentation about solar", say "add a slide about maintenance", "make it shorter", "change the title to …", "translate it to Hindi" or "now make it a PDF". The model gets the **whole current document** and returns the **whole updated one**, and a new card appears as **Version 2** (Version 1 stays above it, still downloadable). Under the newest file there are one-click suggestions (shorter, executive summary, more formal, speaker notes, translate). Questions about the file ("what is the total cost?") and brand-new requests ("make a presentation about wind") are told apart from edits. The document goes through the Privacy Shield and the privacy router like any other text, so a confidential deck never reaches a cloud engine unmasked.
- **A colour style for every file** (Blue, Slate, Green, Terracotta, Violet), chosen on the file card and remembered. It styles the PowerPoint, Word and PDF alike.
- **Sources.** When an answer cites web pages or your files ([1], [2]), the file ends with a "Sources" list (linked to the real pages).
### Changed (file quality)
- **PowerPoint:** built on real slide layouts (Title, Section, Content, Split, Media) with proper title placeholders, so the Outline view, Reset layout and accessibility tools work and the whole deck can be restyled in Slide Master. Slide numbers are real fields and the deck title runs in the footer. A text-fit engine picks the font size (26 → 16 pt) from how much text there is, spreads a crowded slide evenly over several instead of overflowing, and gives a sparse slide more breathing room. Section divider slides, a side-by-side layout when a slide has both bullets and a table, tables with a coloured header row, zebra rows, right-aligned numbers and sized columns, nested bullets on a real second level, speaker notes in the notes pane, document properties.
- **Word:** Title and Subtitle styles, theme-coloured headings that keep with the next paragraph, running header and "Page X of Y" footer (no header on page 1), tables whose header row repeats on every page and whose rows never split, numbered lists that each restart at 1, quote and code styles, A4 or US Letter by region, 1-inch margins.
- **PDF:** running title, "Page X of Y", a heading is never left alone at the bottom of a page, short lists stay together, styled tables, quotes and code, A4 or US Letter by region.
- **The model is told what a good deck or document is:** slide titles that state the point, one idea per slide, short bullets, an agenda for long decks, a closing slide, speaker notes; a summary up front, logical sections, specific content, next steps.
- Lists nested by two spaces ("  - child") are now treated as nested everywhere (they used to become siblings), and the chat shows them as real sub-lists.
### Tests
- Edit detection (questions and new files are not edits), the fit engine, slide splitting, layout, theme, source and nesting tests; Word and PowerPoint files opened as XML and checked for layouts, title placeholders, slide-number fields, levels, header/footer fields, table header rows and numbering; 3 browser tests that edit a deck three times, switch it to PDF and tell a question from an edit.

## [1.20.0] — 2026-11-19 · web & server · Android unchanged
### Added
- **Make real files: Word, PowerPoint, PDF.** Ask "make a presentation about solar power", "create a PDF safety checklist" or "write a Word document about onboarding" and the reply comes with a file card under it: **Download .pptx** (or .pdf / .docx), plus the other two formats one click away. Every reply also has a **Download as…** button in its toolbar (Word, PowerPoint, PDF, web page, Markdown, and CSV when the answer has a table).
- **How it works, and why it works with any model:** a model can't write a .pptx, but every model can write text. For a file request the app tells the model to write a deck as Markdown (`# title`, one `## slide` per slide with short bullets, optional `Notes:`) or a document (`# title`, `##` sections, lists, tables), then builds the real file **in your browser**: nothing is uploaded, it works offline and with on-device models. Slides: title slide, one slide per heading, long slides split ("(cont.)"), tables and code on their slides, speaker notes kept in the notes pane, slide numbers. Documents: headings, bullet and numbered lists (with nesting), tables, quotes, code, links.
- PDF is drawn directly (a real download, selectable text). Text in scripts the built-in PDF font can't draw (Hindi and other Indic scripts, Arabic, Hebrew, Thai, Chinese/Japanese/Korean, emoji) opens the browser's own "Save as PDF" instead, which handles any language.
- The libraries (`docx`, `pptxgenjs`, `pdfmake`) load only when you download a file, so the app itself starts as fast as before.
### Fixed
- **Chat answers were cut off at the first "Note:" or "Notes:" line.** The clean-up meant for rewrites (drop the model's own "Note: I shortened it") also ran on chat, web and file answers, so any reply with a "Note:" paragraph lost everything after it. Chat, sourced and agent answers now keep them.
### Tests
- 15 unit tests (asking for files, inline formatting, slide building and splitting, Word and PowerPoint files opened back up and read, CSV, HTML escaping, which PDFs need the system fonts), 3 server/client tests for the clean-up, and 3 browser tests that ask for a presentation, a PDF and a Word file, download them and open them (4 slides with the right text, `%PDF-`, tables in `document.xml`).

## [1.19.0] — 2026-11-18 · web & server · Android unchanged
### Added
- **A free path to real web search for the hosted site.** `deploy/searxng/` is a ready-to-run, private SearXNG (free, no account, no limit) and the server already used it when `HUMANIZER_SEARX_URL` is set. Tested here against questions that failed before: it returns 40–50 relevant results with live prices (CoinMarketCap, CoinGecko), football results (ESPN, LiveScore, BBC Sport) and fresh news (Reuters, BBC). See "Free real web search" in `docs/PLUGINS.md` for deploying it on Coolify.
- **Tavily** as a second free option (`HUMANIZER_TAVILY_KEY`, about 1,000 searches a month on the free plan, kept under the plan by `HUMANIZER_TAVILY_MONTHLY`). Its snippets are used directly, so no page has to be fetched.
### Changed
- Search results now keep the search engine's own snippet in front of the page text (that is where "the live price is $64,136" lives), and a page that cannot be loaded still counts through its snippet. SearXNG's relative and duplicate links are dropped.
### Tests
- 5 more server tests: Tavily (request, parsing, rest and monthly cap, no page fetch) and SearXNG row clean-up and snippets.

## [1.18.1] — 2026-11-18 · web & server · Android unchanged
### Fixed
- "What is the latest news about …?" answered with a single headline although eight were found. Web answers are now told to cover the 3 to 5 most relevant items for news questions, each with its source and how recent it is.

## [1.18.0] — 2026-11-18 · web & server · Android unchanged
### Added
- **Weather and news from the Web switch, with no API key.** On the live site every Web question still ended at Wikipedia, because DuckDuckGo blocks servers and the site's Gemini key has no Google Search grounding quota (Google answers `429 quota exceeded` for every model). Now a weather question ("weather in Pune today") is answered directly from Open-Meteo (current conditions and a 4-day forecast), and questions about *now* (news, latest, today, scores, prices…) get the newest headlines from Google News' RSS feed (source, headline, how long ago) next to the Wikipedia results. Wikipedia alone is used only for timeless questions.
### Changed
- Live Google Search (1.17.0) tries `gemini-2.5-flash`, then `gemini-2.5-flash-lite`, then the chat model, and rests for 10 minutes (2 minutes for other failures) when none works, instead of failing three calls on every question. It needs a Google project with grounding quota; `/api/shared/usage` → `liveSearch.last` says what Google answered.
### Tests
- 6 tests for the free live sources (place detection, "is this about now", RSS parsing, weather page, routing, no search engine or page fetch needed) and 2 more for the live-search rest rules.

## [1.17.2] — 2026-11-18 · web & server · Android unchanged
### Fixed
- **Live search was skipped on the real site.** Google answered the grounded search on `gemini-3.5-flash` with "quota exceeded" (grounding is metered per model, and some newer models have none on a free key), and 1.17.0 gave up after that one try. It now tries `gemini-2.5-flash`, then `gemini-2.5-flash-lite`, then the chat model, and only rests (10 minutes) when every one is out.

## [1.17.1] — 2026-11-18 · web & server · Android unchanged
### Added
- `/api/shared/usage` now includes `liveSearch` (enabled, calls used today, resting, and what happened on the last attempt, never the key), so it is easy to see why live search is not being used.

## [1.17.0] — 2026-11-18 · web & server · Android unchanged
### Added
- **The Web switch now gets live information.** On the hosted site every Web question used to end up at Wikipedia (DuckDuckGo blocks servers), which can't know today's news, weather, scores, prices or anything recent: the answer was either "not in the sources" or an old encyclopedia page. With the site's Gemini key it now searches Google live: one call returns an answer built from current results and which source backs which sentence, and those become the numbered, linkable sources under the reply (named by site, e.g. "weather.com"). It falls back to the earlier search paths if the key is missing, a daily cap is reached (`HUMANIZER_SEARCH_DAILY`, default 400 a day across visitors) or Google's quota is used up (10-minute rest). `HUMANIZER_LIVE_SEARCH=off` disables it. An operator's own SearXNG or Brave key still takes priority. The `web.search` tool in Actions uses it too.
### Tests
- 10 server tests with a fake Gemini in Google's grounded-response shape (sources tied to the sentences they back, model fallback, quota rest, daily cap, no key/off, SearXNG priority, no pages fetched).

## [1.16.4] — 2026-11-18 · web & server · Android unchanged
### Fixed
- **"What day is it?" got a lecture about Veterans Day.** The assistant had no clock, so it said it couldn't tell the date, and with the Web switch on it searched Wikipedia for the question and attached ten unrelated pages. Chats and cited answers now start with today's date and time (from your device's clock and time zone), and plain clock questions ("what day is it", "what time is it", "today's date") are answered directly without a web search.
- **Web answers show what they lean on.** The source chips now name the page ("Veterans Day") instead of repeating "en.wikipedia.org" ten times, show only the sources the answer actually cites, and keep the rest behind "+N more read". The summary line says "backed by the web pages" instead of "backed by your files" for web answers.
### Tests
- 4 server tests (the date line in chat and source prompts, what counts as a clock question) and a browser test that "what day is it?" with Web on makes no search and tells the model the date.

## [1.16.3] — 2026-11-18 · web & server · desktop app · Android unchanged
### Fixed
- **The Mac app said "Humanizer is damaged and can't be opened".** The 1.16.1 builds kept Electron's original code signature, which stops matching once the app is renamed and modified, and macOS on Apple silicon treats that as a damaged download (right-click → Open does not help). The app is now properly ad-hoc signed and the signature is checked after the build. If you already downloaded the old one, run `xattr -cr /Applications/Humanizer.app` once, or download the fixed build.
- The download banner now gives the right first-launch steps for current macOS: System Settings → Privacy & Security → Open Anyway (macOS 15 removed right-click → Open for unnotarized apps).

## [1.16.2] — 2026-11-18 · web & server · desktop app · Android unchanged
### Added
- **Windows installer** (64-bit) for the desktop app, alongside the Mac builds, and a coloured tray icon on Windows (the Mac-style black one vanishes on a dark taskbar). Unsigned for now: the site's download banner tells Windows visitors to choose More info → Run anyway if SmartScreen warns. Built and packaged, not yet run on a real Windows machine.
### Tests
- A browser test for the Windows download banner (installer link and SmartScreen hint).

## [1.16.1] — 2026-11-18 · web & server · Android unchanged
### Fixed
- **The site no longer pokes at your computer on every page load.** It used to look for Ollama and LM Studio (and, on the Connections tab, the Humanizer app) as soon as a page opened. That made Chrome ask "connect to devices on your network?" out of the blue and filled the console with red `ERR_CONNECTION_REFUSED` errors for anyone who doesn't run them. Now it only looks by itself once your browser has already said yes; otherwise it waits for your click (**Connect now**, **Look for the app**, the Plugins and Settings screens).
- **A stopped Ollama no longer looks like a "connection hiccup".** If Ollama quits or crashes during a model download, the download now says so ("Ollama isn't running any more. Open the Ollama app and press Download again — it carries on from where it stopped") instead of retrying silently up to 40 times.
- The **Add connection** button no longer sits flush against the paragraph above it.
### Tests
- 7 unit tests (when the page may look by itself; telling a stopped Ollama from a restarting or refusing one) and 2 browser tests (a plain visit and opening Connections make no request to ports 11434, 1234 or 8787; once access is already granted it finds Ollama without a click).

## [1.16.0] — 2026-11-18 · web & server · desktop app (new) · Android unchanged
### Added
- **A prompt to install the app that fits your device.** Open the site on a phone or computer and, a few seconds in, a small banner offers the right thing: Android → the APK; iPhone/iPad → the exact Add to Home Screen steps (Safari has no install button); Mac → the desktop app (Apple-silicon and Intel builds, the right one first); Windows/Linux and other browsers → the browser's own "Install" button. It only offers what really exists (it asks `/api/desktop/latest`), never shows inside an installed app, the desktop app or a local copy, and stays away for 30 days once dismissed. It replaces the old Android-only banner, which was hidden in chat.
- **Humanizer Desktop (macOS).** A small menu-bar app that runs Humanizer on your computer and lets ai.jabin.org use it: it pairs with the site (you approve which tools), finds Ollama, and has a one-click "Let ai.jabin.org use Ollama" that sets the permission Ollama needs. Closing the window keeps it in the menu bar; it can start at login and tells you when an update is out. Builds for Apple silicon and Intel, **not yet signed or notarized by Apple** (first launch: right-click → Open). Source in `desktop/`, release steps in `desktop/README.md`.
- `/api/desktop/latest` and `/api/desktop/download/<mac-arm64|mac-x64|windows|linux>`: stable links that always land on the newest desktop build (cached, no raw GitHub URLs exposed).
### Changed
- The web app is now installable on its own: PNG icons (192, 512, maskable), a proper Home Screen icon for iOS and a manifest `id`, so Chrome and Edge offer "Install".
### Tests
- 11 platform/offer unit tests (system detection incl. iPad-as-Mac, what is offered per system, when not to ask, dismissal), 7 release-lookup server tests (newest wins, drafts and block maps ignored, cache + outage, redirects, no path tricks), 6 browser tests that visit as a Mac, Windows PC, Android phone, iPhone and a local copy.

## [1.15.3] — 2026-11-18 · web & server · Android unchanged
### Fixed
- **The free built-in engine was still taking up to 87 seconds** (1.15.2's "think less" setting did not help: the production logs showed every request going to the one primary model, which was simply slow). The engine now **races**: if a model has said nothing after 7 seconds (`HUMANIZER_SHARED_HEDGE_MS`), the next one is asked at the same time, and whichever speaks first wins; the other is cancelled before it can send anything. A model that loses a race, or is slow to speak, is remembered and tried last for an hour (`HUMANIZER_SHARED_SLOW_MS`, default 12 s), so one slow model no longer slows every visitor. `/api/shared/usage` shows each model's first-text time and whether it is marked slow.
### Tests
- 8 new unit tests (the slow one is raced; no wasted second request when the first is quick; a loser can never say anything; slow models go last; cancelling; quota while a racer is running; everything failing gives one plain sentence) and an end-to-end test of the real server against a pretend Gemini whose primary takes six seconds: answered in under three, the slow request cancelled, and the next answer instant.

## [1.15.2] — 2026-11-18 · web & server · Android unchanged
### Fixed
- **The free built-in engine took 17–63 seconds to answer a two-sentence question.** Found by timing the live site in a real browser: every model was "ready", but the answer arrived in just three stream events, the signature of a Gemini 3.x model reasoning silently before it speaks. The built-in engine now asks Gemini for minimal thinking (`thinkingLevel: minimal` for 3.x, `thinkingBudget: 0` for 2.5), which a quick reply or rewrite doesn't need. Models that can't be told to think less (Pro, Gemma, Omni) are left alone, and if a model answers 400 to the setting the request is repeated the ordinary way instead of failing the visitor. Your own API keys are untouched.
### Tests
- The real server against a pretend Gemini: the setting is sent, and a model that rejects it is retried without it.

## [1.15.1] — 2026-11-17 · web & server · Android unchanged
### Fixed
- Messages about a bad address, header or argument on the hosted site's remote connections are shown as written, instead of being prefixed with "Couldn't talk to that server:".

## [1.15.0] — 2026-11-17 · web & server · Android unchanged
### Added
- **Tools for everyone on the hosted site — nothing to install, nothing to run on your computer.** 1.14.0 only worked if you ran the app locally; that is now the optional extra, not the way in.
  - **Remote connections.** Plugins → Connections → *Add connection*: paste an MCP server's public web address (and a token header if it needs one) and the site connects for you, the way Claude's custom connectors work. Tools show up in **Actions**, each one asks before it runs unless you set it to *Always allow*, and *Never* is honoured. The address and token stay in your browser and travel with each request; the server uses them once and keeps nothing.
  - **Web for everyone.** The chat's **Web** switch (cited answers from pages it just read) and the web.search / web.fetch tools in **Actions** now work on the hosted site; the server does the lookup, on a per-visitor budget.
  - **Actions is available to everyone** on the hosted site: web lookups plus any remote connections. Reading your files, running commands and controlling the screen still need the app on your own computer — a website can't, and shouldn't, reach into your machine — and the pairing from 1.14.0 is now an optional "Also use tools on my own computer" section.
- **A fetch that can't be talked into your network.** Everything the hosted server fetches for a visitor now goes through a connection-time check: the address that is vetted is the address that is connected to, so a hostile DNS record can't point a public-looking name at the server's private network (DNS rebinding). Private, loopback, link-local, metadata and mapped-IPv6 addresses are refused in every spelling; MCP servers must be https; redirects are never followed blindly; responses are size-capped and calls time out; header names are restricted. The existing web tool uses the same check.
### Changed
- The Plugins screen on the hosted site leads with remote connections; "Computer" explains what works for everyone and what needs the local app.
### Tests
- 25 new server tests (a real MCP server over HTTP with and without a token; header and address validation; every private-address spelling refused with the listener never contacted; per-visitor limits; DNS-rebinding guard, redirects, size cap, timeouts), 16 browser-module tests, and a real end-to-end run on the hosted site: add a connection through the UI, see its tools, approval before any call and nothing sent after Deny, a web answer with sources — with no local app anywhere.

## [1.14.0] — 2026-11-17 · web & server · Android unchanged
### Added
- **The hosted site can now use the tools on your own computer.** Plugins → Connections shows **Connect this site to my computer**: it finds the Humanizer app running on your computer (`npm start`), opens that app's own pop-up showing which website is asking, and — once you choose what to allow and press Allow — your browser talks straight to the app (no detour through the hosted server). Once paired, your **MCP connections** appear on the hosted site, the chat's **Actions** switch works there, and (if you allowed it) the **Web** switch and reading files in your workspace folder do too.
- It is built so the website is not trusted: the app on your computer enforces everything. A token is tied to one exact website and stored hashed; requests need that token, that origin and a loopback `Host` (so DNS rebinding fails); a paired website reaches the agent API only — never settings or API keys — and cannot add or edit connections, approve itself, run commands, write files or drive the mouse and keyboard. Read-only MCP tools run; tools that change things run from a website only if you set them to **Always allow** locally; **Never** is honoured. Every call is in the audit log with the website that made it, the local app lists paired websites and can disconnect them, and a website can disconnect itself. `HUMANIZER_BRIDGE_ORIGINS` adds more allowed (https) websites.
- It uses Chrome's documented way for a public page to reach your computer (`targetAddressSpace: 'loopback'` and the browser's local-network permission). The screen says what is wrong when the app isn't running or the browser is blocking it, and that Safari can't do this.
### Tests
- 22 server tests that behave like a hostile website (forged `Host`, self-approval, adding a program as a connection, reading settings, guessing tokens), 14 browser-module tests (the handshake ignores the wrong origin or state), and browser tests of every screen state plus a **real** end-to-end run: a hosted page served over https, a real local server, a real pop-up, a real MCP tool call and a revoke.

## [1.13.2] — 2026-11-17 · web & server · Android unchanged
### Fixed
- **The "Ask another engine" menu was a cramped mess**: "Consensus" and its description wrapped into staggered lines. It is now a tidy two-line item (title and description), with a divider and a label above the single-engine choices, and it sizes to its content.
- **That menu now closes** when you click or tap anywhere else, or press Escape (the button still toggles it). Other floating menus already did.
- **On a phone the menu ran off the edge of the screen**; it is now anchored so it stays on screen. The engine label under a reply no longer breaks onto two lines.
### Tests
- Browser tests for the menu's shape and position at desktop and phone sizes, for closing on an outside click, on a click on the message text and on Escape, and for the one-line engine label. They fail on the old code.

## [1.13.1] — 2026-11-17 · web & server · Android unchanged
### Added
- **The free built-in engine now has fallbacks.** A free Gemini key gives each model only a small daily allowance (Gemini 2.5 Flash: 20 requests a day), so one model ran dry within minutes. The engine now tries a chain: the primary model, then any models listed in `HUMANIZER_SHARED_FALLBACKS`, then (with `auto`, the default for Gemini) models found on the key itself — newest Flash-Lite first (the most free requests of the Gemini family), then Flash, then Gemma (the most requests, lowest quality). A model that is out of quota rests for the time the API asks, backing off up to the daily reset (midnight Pacific); one that doesn't exist for the key is skipped for an hour; overload rests it for 30 seconds. It only switches before any text has been sent, a bad key stops at once, and when everything is resting the visitor reads one plain sentence instead of an error. Pro, image, audio, live and embedding models are never used as fallbacks.
- `/api/shared/usage` lists the models in play and which are resting (no secrets).
### Fixed
- Gemma models reject a separate system instruction on the Gemini API; their instructions are now sent as part of the message.
### Tests
- 19 new server tests, including an end-to-end run of the real server against a pretend Gemini API that runs out of quota.

## [1.13.0] — 2026-11-17 · Android · web & server unchanged
### Added
- **A ChatGPT / Claude-style app.** A slide-out menu replaces the bottom bar: New chat, **your saved chats** (grouped Today / Yesterday / Previous 7 days, delete one or all), Studio, Tools, Rewrite history and Settings. The header is the web app's: a model pill with a chevron, share, new chat, and a lock that is green when your text stays on your phone or computer and amber for a cloud engine. Replies are plain text on the page with **formatted code blocks** (language label, Copy, sideways scroll), **bold**, `inline code`, headings and bullets; your message is a soft rounded bubble. One composer card holds the tools (attach, mode, Files, Web, Improve my prompt, mic, send) with an honest line under it about where your text goes. Same neutral palette as the web app, light and dark, still passing the contrast tests.
- **Memory** that builds as you chat ("I'm a nurse", "remember that…", "forget…", edits you ask for three times), kept encrypted on the phone, never saving emails, numbers or passwords, with a Settings page to review, add and forget.
- **Files with sources.** Add text, Markdown, CSV, JSON or Word files; ask with the Files switch on and get answers citing numbered passages, a check of whether each sentence is backed by them, and "I couldn't find that in your files." instead of a guess. Searched on the phone.
- **Web switch** (Wikipedia only for now): public pages are read, never private addresses (the same SSRF rules as the web app, tested), answers cite linked sources, and a message with private details is never searched.
- **Recipes** (the web app's shareable role files, now also installable from a web address, and able to point at one project), **Improve my prompt**, a **privacy line** under each reply (what ran where, how many private details were hidden), and **Share chat** as Markdown.
- **Actions.** Switch on ⚡ and the assistant works on a task step by step with tools: search Wikipedia, read a public page, search your files, set a timer or reminder, copy text, and any tool from an **MCP server** you connect (over the web; a token is kept encrypted). Every step asks first and says exactly what it will do; only read-only steps can be set to go ahead without asking, and phone controls always ask. Tool results are treated as data, never instructions, and are Privacy-Shielded before a cloud engine sees them. A plain record of what it did (or you refused) is in Settings.
- **Vault.** Chats encrypted on the phone with your passphrase (PBKDF2 310,000 rounds → AES-GCM, the web app's format), answered only by an engine on your phone or computer; no memory, web or Actions inside it. Create, lock, unlock, change passphrase, destroy. No recovery, by design.
- **Smart routing** (Ollama): a quick question goes to your smallest installed model, code to a coding model, pictures to one that can see, and the reply says so.
- **Ask another engine** and **Try again** under each reply; **Read replies aloud** (the phone's own voice); **voice messages send themselves** when you stop speaking; a **Tune** sheet (tone, edit strength, creativity, reasoning, voice, routing).
- **PDF search with real page numbers** (a PDF with a text layer is also attached to a chat as text), **projects** (Library collections), live **HTML/SVG preview** of code replies in an isolated view, chat **search**, and **export / import** of chats (the web app's export imports too).
### Not on the phone
- Controlling a computer (shell, files, screen, mouse, keyboard) and programs run as MCP servers: a phone has no such computer to drive. Offline Whisper voice (the phone's own speech recognizer is used instead), Canvas (Studio is the phone's editor), side-by-side Ask-both, semantic (embedding) file search, and web search beyond Wikipedia.
### Tests
- 96 new unit tests (memory, Library and projects, web safety, prompts, recipes, Markdown, saved chats, smart routing, the agent protocol and approval rules, MCP wire format, Vault cryptography); 197 in total. Verified on the emulator with stand-in servers: an MCP server (initialize → session → tools/call), memory in the prompt, a cited answer from a handbook and a two-page PDF, routing to the smaller model, regenerate, ask-another, the Vault round trip (nothing readable on disk, wrong passphrase refused), HTML preview, and the Tune sheet; and the minified release build reads a PDF. Not verifiable on an emulator: spoken audio and the microphone.

## [1.12.3] — 2026-11-17 · web & server · Android unchanged
### Fixed
- **The macOS "allow this site" command could leave Ollama un-restarted.** Its polite AppleScript quit is sometimes refused ("User cancelled (-128)"), so Ollama kept running with the old allow-list and the site kept getting 403. The command now falls back to stopping Ollama directly, and it no longer adds a site that is already on the list. The "still refuses" message in the setup screen gives the manual fallback (`pkill -f "Ollama.app/Contents"`).

## [1.12.2] — 2026-11-17 · web & server · Android unchanged
### Added
- **A "Connect now" button wherever connecting can stall**: on the chat screen's connect card, in the engine menu, and in each Ollama setup state (not running / blocked / browser permission). It checks immediately and says in plain words what is still in the way — e.g. "Ollama is running but still refuses this site… if it asks 'Quit?', choose Quit, not Cancel" — and connects and closes the dialog as soon as it can. From the chat screen it opens the guide if nothing connects.
### Changed
- The setup text now warns that choosing **Cancel** on Ollama's "Quit?" prompt leaves the old setting in place.

## [1.12.1] — 2026-11-17 · web & server · Android unchanged
### Fixed
- **"Connect an engine" button rendered as a tall box** with its label and arrow stacked. Its `empty` modifier collided with the old Studio `.empty` empty-state rule. Renamed; a unit test now fails if the old and new stylesheets ever share a class name that isn't a deliberate override.
- **The Tune menu (and other composer pop-ups) were cut off** on the empty-state screen, and drawn offset by the sidebar's width. A lingering entrance animation made the chat area the containing block for fixed-position children. The animation no longer fills forward, and pop-ups are positioned from their button and sized to the room available (above or below), scrolling inside themselves.
- The "Ask another engine" panel inherited layout from the old setup screen's `.alt` rule.
### Changed
- **Connecting to Ollama from the hosted site is as automatic as browsers allow.** The one-time "allow this site" command now **adds** the site to Ollama's allow-list instead of replacing it (macOS and Windows; the old one dropped previously allowed sites), the page re-checks the moment you return to the tab, and the engines dialog **closes itself** once an engine connects. The explanation says why browsers require the approval.
### Tests
- Browser tests for the picker's shape, pop-up placement at desktop, short and phone sizes, and the blocked → allowed → auto-connect flow.

## [1.12.0] — 2026-11-17 · web & server · Android unchanged
### Added
- **Web switch in chat.** Search the web for each question, read the top pages, and answer with numbered citations that link to the pages (same cited-answer machinery as Library). Off by default (Plugins → Computer → *Let chats use the web*), local app only, never in Vault chats, shown in the Privacy ledger. Search uses your SearXNG (`HUMANIZER_SEARX_URL`), the Brave Search API (`HUMANIZER_BRAVE_KEY`), DuckDuckGo, then Wikipedia's official API — and says which one answered. Pages are public-only: addresses that point at your machine or network (including IPv4-mapped IPv6, decimal and hex forms and redirects) are blocked.
- **Agent tools `web.search` and `web.fetch`** (each asks first) and a **Research a topic on the web** recipe that plans, searches, reads and writes a cited report.
- **Semantic search in the Library** (opt-in, ~25 MB model once, runs on-device and offline): finds "laptop stolen" when the file says "lost laptop", fused with keyword search.
- **Library collections (projects)**, a scope picker on the Files switch, and **recipes that name their own model and collection** (Experts).
- **Auto mode by task:** a coding model for code, a vision model for images (when yours can't see), the smallest model for quick questions.
- **Chat export and import** (Markdown, JSON, print/save as PDF; export all; import), and **Vault management**: change passphrase (atomic), export (unencrypted, warned), delete forever.
- **Deeper memory learning** (opt-in): your on-device model reads what you said and notes lasting facts the quick rules miss. Skipped for cloud engines, Vault chats and anything sensitive.
- **Browser tests in the repo:** `npm run test:e2e` drives the built app in Chrome against a fake local Ollama (chat, memory, Library citations, Vault encryption, export/import, recipes, approval-gated agent, web mode, hosted first-run) plus an axe-core WCAG 2 A/AA audit of every main screen in both themes and keyboard checks. See `docs/PLUGINS.md` for publishing recipes.
### Changed
- A hosted visitor with no engine now lands in the chat with a **connect card** instead of a full-page setup wall.
- Dialogs close with Escape; the page has a proper `<main>` landmark.
### Fixed
- **Small libraries refused every question:** the relevance gate used an absolute BM25 score, which collapses in a one-file library. It now requires keyword coverage.
- A switch in Plugins read its checkbox after an `await` and reported the wrong state.

## [1.11.1] — 2026-11-17 · web & server · Android unchanged
### Changed
- **Much smaller server image:** browser-only libraries (speech, in-browser LLM, PDF, Word, fonts) moved to dev dependencies — Vite bundles them at build time, the running server never loads them. Production `node_modules` dropped from ~600 MB to ~28 MB, so deploys build and start faster.

## [1.11.0] — 2026-11-17 · web app redesign · Android unchanged (still versionCode 24)
This release is the web app and server only; no new APKs.
### Changed
- **New chat-first web app**, modelled on ChatGPT / Claude / Grok: a sidebar of saved conversations (grouped by day, pin / rename / delete with undo, **⌘K** search across every message), a centred reading column, replies without bubbles, a rounded composer with Auto / Chat / Write / Humanize and a **Tune** menu (tone, strength, deep mode, voice), a model switcher that groups engines by where they run, and a greeting screen. Studio and Toolkit are pages in the sidebar. Works as a drawer on phones.
- **Replies render Markdown** — headings, lists, tables, quotes, links and **syntax-highlighted code blocks** with a copy button. Regenerate, edit-and-resend, scroll-to-latest, Stop (Esc), and a stopped reply keeps what was written.
- Neutral colour palette (light and dark).
### Added
- **Memory.** Chats are saved on this device and sent back as context. Humanizer also learns across chats: facts you state ("I'm a nurse", "never use emojis", "remember that…", "forget…"), edits you keep asking for ("More casual" three times → remembered) and your **writing style** (refined every ~150 words you type). See, edit or clear it in Memory; it syncs with your account. Private details are never saved. New `memory` field on the prompt API.
- **Works offline.** The AI-ism scan, prompts and scoring now run in the browser, the app is a **service worker + installable PWA**, and the last server config is cached — a hosted site with a downloaded in-browser model keeps working with no connection (tested with the server stopped and the network blocked).
- **Automatic connections.** Looks for Ollama / LM Studio on its own, re-checks every 4 s while nothing works, tells you when an engine appears or disappears, and switches to a private on-device engine if the chosen one goes away (never to a cloud one).
### Fixed
- **"Claude (signed-in)" answered as your other Claude Code setup** (for example offering to help with an unrelated MCP server). It now runs with no MCP servers, skills or user settings.
- Claude (signed-in) is labelled as a cloud engine, since it sends text to Anthropic.

- **Library — chat with your files, offline, with proof.** Add PDFs, Word and text files; they're split into page-aware passages and kept in this browser (IndexedDB), searched with BM25 (no model, no network). Switch **Files** on in a chat and answers come only from your files, each sentence cited `[1]` with the exact passage one click away, and the Source check marks sentences the files don't support ("All 2 sentences backed by your files" / "1 of 3 to check"). A question your files can't answer is refused instantly without asking any model. New `docs` mode and `sources` field on the prompt API.
- **Privacy ledger.** Every reply records where it ran, how much left the device, what Privacy Shield masked, what the router kept local and how many passages from your files were used (shield button on each reply), plus an overview (account menu → Privacy ledger).
- **Vault chats.** Encrypted on this device (PBKDF2 → AES-GCM, passphrase never stored, no recovery), only ever answered by on-device models (a cloud engine is swapped for a local one, or sending is refused), excluded from memory and from plain storage, auto-lock after 15 minutes.
- **Canvas.** Open any reply beside the chat: sentences that read as AI are marked, each can be rewritten as an inline diff you accept, retry or reject (or rewrite all flagged / accept all), with undo, a live AI score, a "sounds like you" meter, and **Update reply**.
- **Ask another engine** on any reply: the same question answered side by side by a second engine; click sentences from either to build your own version.
- **Smart routing** (Tune): short chat questions go to the smallest installed on-device model on the same engine.
- **Offline voice.** The mic records in the browser and is transcribed by Whisper running on your device (WASM, served from the app); it sends by itself 2 seconds after you stop talking. "Read replies aloud" and a per-reply speaker button use on-device system voices. First use downloads the ~75 MB speech model once.
- **Plugins, connections and computer use.** New **Plugins** page:
  - **Recipes** — shareable plugins that are just a JSON file (a role/workflow, optional starter text, the tools it expects). They can't contain code. Install from a file, pasted JSON, a web address or a registry (a hosted list of recipes; a few starters are bundled); every install shows exactly what it will tell the assistant and what it can ask for. Export any recipe to share it.
  - **Connections (MCP)** — add local (stdio) or remote (HTTP) MCP servers; their tools are listed with per-tool *Ask / Always allow / Never*. Secrets stay in `~/.humanizer/mcp.json` (0600) and are never sent back to the browser.
  - **Computer** — off by default. Pick a workspace folder, then the assistant can read/write files there and run commands, and on macOS take screenshots and use the mouse and keyboard. Workspace-only file access (symlink-safe), destructive shell commands blocked, an `x-humanizer` header required (so other web pages can't drive it), and every action in an audit log (`~/.humanizer/actions.log`).
  - **Actions** switch in the composer runs an agent loop: the model asks for one tool at a time, each risky step appears as a card showing the exact command and waits for **Allow / Always allow here / Deny**; only workspace reads can be auto-allowed. A red bar with **Stop** shows while it works. Tool output is treated as untrusted data (planted instructions in a file are ignored and flagged). Local app only; Vault chats never get tools. The Privacy ledger lists tools used, and warns when a cloud engine will receive tool output.
- **Consensus.** On any chat reply: ask two other models (on-device ones first) the same question, then the selected engine merges what they agree on into one answer and lists "Where they differ", naming which model said what. All individual answers stay one click away; "Use this answer" replaces the reply. Vault chats only use on-device models.
- **Prompt Enhancer.** A sparkle button in the composer rewrites a rough message into a clear, specific prompt (unknown details become `[placeholders]`, never inventions), with Undo.
- **Live preview for generated pages.** HTML/SVG code blocks get a Preview tab and a Save button. The preview runs in a sandboxed frame with no access to the app, storage or cookies, and a policy that blocks every network request.
### Fixed (continued)
- Claude (signed-in) is now treated as a cloud engine by Privacy Shield and the privacy router (it previously sent emails and numbers unmasked).
- Image attachments work with Claude (signed-in).
- Sentence rewrites no longer sometimes answer the instruction instead of rewriting.

## [1.10.0] — 2026-11-11 · Android versionCode 24
### Added
- **Model capabilities in Settings → AI models.** Every on-device model, and the engine you are using, now shows what it can do: **Text, Vision, Thinking, Many languages** and **Audio**. Audio is shown outlined as "not used yet": Gemma 4 can take sound as input, but Humanizer doesn't send it any yet, so the screen doesn't claim it. Cloud and Ollama models show capabilities worked out from the model name (a model we don't recognise shows just Text).
- **Five new on-device models** (public, checksum-verified downloads, no login):
  - **Qwen 3 · 0.6B / 1.7B / 4B** — modern small models that follow instructions better, speak many languages (a big step up for Hindi) and can think before answering.
  - **Gemma 4 · E2B / E4B** — Google's phone models. They **look at photos and screenshots** (so "Ask about this picture" now works fully on the phone) and understand 140+ languages. E4B is the most capable model offered; it wants a flagship phone (about 12 GB RAM).
- A new on-device engine (**LiteRT-LM**) runs these. The full APK is about 20 MB larger because of it.
### Changed
- "Best fit for your phone" now picks the most capable model that runs well (Gemma 4 before Phi-4 mini), not the biggest file.
- The footer no longer says Gemma isn't available (Llama still needs a login and isn't listed).
- Build: Kotlin 2.4.
### Not yet verified
- The five new models were not run on a physical phone or the emulator before this release: the code, catalog (sizes, URLs, SHA-256) and tests pass, and the files were downloaded and their checksums matched, but on-device answers (including pictures with Gemma 4) are untested. Please report problems.

## [1.9.3] — 2026-11-11 · Android versionCode 23
### Fixed
- **"App blocked to protect your device" (Google Play Protect) when installing from WhatsApp, a browser or a file manager.** Play Protect's fraud protection refuses first-time installs of any app that declares an Accessibility service — and the screen assistant (1.9.0+) needs one. Humanizer now ships **two versions of each APK**:
  - **Standard** — `Humanizer.apk` / `Humanizer-Lite.apk` (and the versioned `Humanizer-X.Y.Z.apk` / `-lite.apk`): everything except the screen assistant, with no Accessibility declaration, so it installs normally everywhere.
  - **With the screen assistant** — `Humanizer-Assistant.apk` / `Humanizer-Lite-Assistant.apk` (versioned `…-assistant.apk`): the floating button that reads your screen, drafts replies and fills forms. Android may warn about it on a first install; install it over USB (`adb install -r`) or switch off Play Protect's app scanning just for the install. Installing it over an existing Humanizer keeps all your data.
- **In-app updates keep you on the build you have.** An assistant build is updated to the assistant build, so an update never quietly removes the assistant.
- In the standard build, Settings → Screen assistant explains why it isn't included and links to the download.

## [1.9.2] — 2026-11-11 · Android versionCode 22
### Fixed
- **The voice assistant stopped listening mid-sentence.** Android ends a recognition session at the first short pause, and the assistant acted on that first fragment. It now keeps listening across pauses and waits for a real pause (a 2.2-second debounce that restarts with every new word) before it acts. A live "What I heard" box lets you fix the words, **Done** goes ahead immediately, and **Pause** or editing cancels the countdown. It stops after 45 seconds at most.
- **Hindi speech was misheard and Hindi requests were answered in English.** There is now a language choice for listening (**Auto / English / हिन्दी**); Auto uses Hindi when the chat is Hindi or Hinglish. Spoken Hindi in Devanagari ("उसे बोलो कि…", "लिखो…", "क्या लिखा है") is understood as an instruction.
- **Small models answering in the wrong language.** The language instruction now comes first and last in the prompt, the reply's language is checked, and if the model ignored it the assistant retries once with a blunt instruction ("only in Hindi, Devanagari letters"). If that still fails it says so and suggests "Another one" or a larger model.
- **Long chats could push your request and the language reminder out of what a tiny on-device model sees.** The whole prompt now stays within about 1,400 characters for small models: the newest messages are kept, the oldest dropped.

## [1.9.1] — 2026-11-11 · Android versionCode 21
### Fixed
- **Screen assistant: "write a prayer for her" was answered as a question about the screen.** Any request to write something in a chat — write, wish, thank, invite, apologise, ask, send, and Hinglish forms like "usko bol…" / "likho" — now writes a message draft. Questions ("what is she asking?", "isme kya likha hai") are still answered from the screen.
- **Small on-device models (like Qwen 2.5 1.5B) never saw what you asked.** The on-device prompt path cuts instructions at 800 characters and your request came last. The request now comes first in a short prompt, and messages are written with the app's writing prompt instead of the "use only facts in the material" one (which forbids writing anything new).
- **Hinglish.** Hindi typed in English letters is now recognised in the chat and in your request, and replies are written in Hinglish (Roman letters), not Devanagari. "Reply in Hindi" follows how the chat is typed. Any other language you name is used as asked.
- **Chat not recognised in WhatsApp-style apps.** The message box is now found by its id or as a lone box in the lower half of the screen, "Edited 15:59" / "Forwarded" labels are no longer glued to messages, and short tappable messages are kept. "Show what I read" now says whether the message box was found and how many messages were read.
- **Engines on your local network ("Ollama on your Wi-Fi") timed out on Android 17** unless Humanizer had the "Local network" permission, which was only requested when pairing helper phones. It is now requested when a network engine is selected, and if it is still blocked the error names the exact setting to change.
### Changed
- The reply panel now shows one editable draft with **Another one** (instead of three JSON-style suggestions), and says when a small model on the phone wrote it.

## [1.9.0] — 2026-11-11 · Android versionCode 20
### Added
- **Screen assistant — a floating button that reads the screen when you tap it** (Settings → Screen assistant). It replaces the old clipboard button. Tap it in any app and Humanizer looks at what's on screen and offers what makes sense there:
  - **Reply** — in a chat (WhatsApp, Messages, Telegram…) it reads the conversation, works out who said what, and drafts replies in your voice based on the previous messages. **Type it in** puts the reply in the message box; you press Send.
  - **Improve my draft** — fixes or rewrites what you've typed, in place.
  - **Fill this form** — fills empty boxes from details you saved ("My details": name, email, phone, address, company…). You see every value with a checkbox first; it never submits.
  - **Summarise**, and **“Or tell me what to do”**: ask a question about the screen, or say things like “remind me to reply to this tonight” or “add this to my calendar” (it knows what *this* is).
- **Long-press the button and just say what you want.** “Reply that I'll be there at 7”, “reply in Hindi”, “tell her I'm running late in Spanish”, “suggest a reply”, “what is she asking?”, “fill this form”. If you name a language it writes in that language; otherwise it uses the language of the conversation.
- **Safety by design.** It reads only when you tap, never in the background. The button hides itself in banking, payment, money and password-manager apps, authenticators, Android settings and Humanizer itself (and in any app you choose with “Never in this app”). Password boxes are never read, and it never fills or stores passwords, card numbers, one-time codes or ID numbers — even if you try to save one. Text from a message is treated as material, never as instructions. It can only type into a box: it has no way to press Send or Submit. Screen text is masked by the Privacy Shield before it goes to a cloud engine, and “Keep it on this phone when possible” uses the on-device model when you have one. An activity log in Settings shows what it did, and Pause switches it off.
- **Set it up:** Android asks you to switch the service on in Accessibility settings. If the switch is greyed out (Android 13+ for apps installed outside the Play Store), open App info → ⋮ → Allow restricted settings. The page walks you through it.
### Fixed
- **Claims check** missed “73 percent” and “According to studies” — both are now flagged.
- **Engine errors** showed raw text like “Failed to connect to /10.0.2.2:8902”. They now say who couldn't be reached and what to check.
- **"Remind me to reply to this tonight"** (and similar) lost the word "this". 
- **Tools:** the “Goals & habits” card is no longer taller than its neighbour.
### Permissions
- New: the Accessibility service (you turn it on yourself), and the microphone — used only while you long-press the button and speak.

## [1.8.0] — 2026-11-11 · Android versionCode 19
### Added
- **Goals & habits — a personal coach** (Tools → Goals & habits). Tell it a goal; it builds a few small daily habits that fit **your** day and reminds you at the right time. It is personal in two ways: what you tell it (name, wake and sleep times, busy days, coaching style — Gentle, Firm or Playful — and notes like "night shifts on Tuesdays") and what it notices (when you really do things, which weekday you keep missing, a habit you rarely finish). It offers to move a reminder to the time you really do it, suggests a smaller version of a habit you struggle with, and writes a weekly review with one-tap changes. You can also tell your coach how it's going and get a reply that uses your own numbers. Reminders have **Done / Skip / Snooze** buttons in the notification and keep streaks. Without an AI (or if the AI's answer isn't usable) you still get a simple starter plan, and reminders never depend on an AI.
- **Tasks with deadlines.** One-off things to do, with an optional date and time, one reminder at the due time (Done / Snooze), overdue tracking, and a place in the Today card.
- **Counted habits.** "8 glasses of water", "20 pages": log amounts with +1 (or Done), see `3/8 glasses`, and the habit completes at the target. A part-way day does not break a streak until the day is over. The AI can plan counted habits too, and "Quick habit" creates one with no AI.
- **Morning brief and evening wrap-up.** Written from your own data and style, and sent only when there is something to say: what's due today and what's overdue; what's left, and a streak that ends tonight unless you act. Each can be switched off in "About you".
- **Phone actions from Chat.** Type "set a timer for 10 minutes", "wake me at 6:30", "remind me to call Mum tomorrow at 6pm", or "add dentist to my calendar tomorrow at 3pm". Timers and alarms use the phone's Clock app; a reminder becomes a task with an alarm; a calendar event or a message ("text <number> saying …", "email <address> about …") only opens the calendar or messages screen pre-filled, so nothing is saved or sent until you tap Save or Send. These work instantly and offline with plain rules; a sentence that starts like a command but isn't understood is read by the AI, whose answer is checked before anything happens. Normal questions are never taken for commands.
- **On-time reminders.** Reminders use exact alarms when you allow "Alarms & reminders" for Humanizer (the screen asks); without it Android may delay them by up to an hour. Reminders are re-armed after a restart and an app update.
### Permissions
- New: exact alarms (`SCHEDULE_EXACT_ALARM`), start-up re-arming (`RECEIVE_BOOT_COMPLETED`) and the Clock app (`SET_ALARM`). Everything about goals, tasks and check-ins stays on the phone.

## [1.7.9] — 2026-11-11 · Android versionCode 18
### Added
- **See what helper phones are giving.** Each helper in Settings → Devices → "Phones in your cluster" now shows its **battery** (and how much it has dropped since it started helping, or "charging"), its **temperature**, and the **work it has done** for this phone: chunks, words and time spent. A helper below 15% battery and not charging is flagged in red. A total line shows everything taken from helpers so far.
- **The helper phone shows the same thing about itself**, on its "Share this phone" card: battery drop since sharing started, temperature, and "Lent to other devices: N jobs · W words · time of work" (with "working now" while busy).
- Helpers publish these numbers in their normal connection check, so nothing extra is sent. Android doesn't give an app a per-app power reading, so this is battery points and temperature, not watts.

## [1.7.8] — 2026-11-11 · Android versionCode 17
### Fixed
- **"Site can't be reached / ERR_TOO_MANY_RETRIES" on phones running Android 17.** Android 17 blocks apps from talking to other devices on your Wi-Fi until they have the new "Local network" permission, so a browser without it couldn't open the helper QR link (it couldn't even open the router). Humanizer now declares that permission and asks for it right before it pairs with another phone (never at launch), and the help text under the QR code and in connection errors says to allow "Local network" (or "Nearby devices") for the browser or app on Android 17.
### Added
- **Choose each phone's role.** Settings → Devices has two switches: **Use helper phones** (this is the main phone; it shows the QR code and shares long documents) and **Let another phone use this phone** (it can join a main phone as a helper). With two phones that both have Humanizer, keep the first on for the main phone and the second on for the helper. Turning "Use helper phones" off also makes the main phone refuse every join request, and turning the other off makes this phone refuse to join a main phone. Both are on by default, so existing setups work as before.

## [1.7.7] — 2026-11-11 · Android versionCode 16
### Fixed
- **The QR code could point to the wrong network address** (for example a mobile-data address, or the wrong one when the phone is acting as a hotspot), so another phone got "site can't be reached" or `ERR_TOO_MANY_RETRIES`. The phone now prefers its Wi-Fi address, then its own hotspot, and ignores mobile data, VPN and other links another phone can never reach.
### Added
- Under the QR codes: which address they point to ("QR codes point to 192.168.1.5 · Wi-Fi"), a check that this phone can open that address itself, buttons to switch to another address when the phone has more than one, and what to try if the other phone still can't connect (same Wi-Fi; guest / hotel / office networks and "AP isolation" block phone-to-phone traffic; or use one phone's hotspot).

## [1.7.6] — 2026-11-11 · Android versionCode 15
### Fixed
- **The helper QR code did nothing on a phone without Humanizer.** It is now a normal web address, so any phone camera opens it. The page it opens (served by the main phone, showing no data) has **Open in the Humanizer app** for phones that have it, which then asks "Join this phone as a helper?", and **Download Humanizer (Full)** for phones that don't. Helper phones still need the Full app, because the AI runs on their own chip.
- Scan QR and Enter link in the app accept the new web address as well as the older `humanizer://join…` form.

## [1.7.5] — 2026-11-11 · Android versionCode 14
### Changed
- **The helper QR code is now inside "Phones in your cluster".** Tap **Show QR code** there: it switches sharing on if needed and shows the join QR right in the card, with its link, **New code** and **Hide QR**. Helper phones scan it (or paste the link) — no need to find it in another card first. The card now has two clear parts: "Add a helper phone" (on the main phone) and "Is THIS phone the helper?" (Scan QR / Enter link).

## [1.7.4] — 2026-11-11 · Android versionCode 13
### Added
- **Two kinds of QR code** under Settings → Devices → Share this phone, as two tabs:
  - **Laptop or browser** — opens Humanizer on a computer with this phone's AI. Each code works once and a fresh one appears straight away, so several devices can connect one after another.
  - **Helper phone** — a separate join code for other phones. Any number of phones can scan it; each switches its own sharing on, lends its own chip, and the main phone connects back to it. "New join code" replaces it; repeated wrong guesses lock joining until a new code is made.
- The **Scan QR** / **Enter link** buttons accept either kind of code, and opening a join link (for example from the camera app) asks before this phone becomes a helper.
### Fixed
- Scanning a helper's QR with the normal camera app opened the browser and used up its one-time code before Humanizer saw it; the join code has its own link type, so a browser can't use it up.
- Connection errors now say why: another phone didn't answer (same Wi-Fi? guest or "AP isolation" networks block phone-to-phone traffic) versus connection refused (is "Share this phone" on?).

## [1.7.3] — 2026-11-11 · Android versionCode 12
### Changed
- **A helper phone now uses its own chip.** When another device (a laptop, or the main phone of a cluster) borrows this phone, it answers with the model downloaded on this phone — even if a cloud key or computer is selected here — so the hardware being shared is really this phone's. New **Use this phone's own chip** switch (on by default); turn it off to answer with the engine selected in AI models instead.
- If this phone has no on-device model, it says so (with a **Get a model** button) and refuses requests rather than quietly falling back to the cloud.
- The main phone shows what each helper is running ("running on its own chip" / "using its selected engine"), and skips helpers that report a problem when splitting long documents.

## [1.7.2] — 2026-11-11 · Android versionCode 11
### Changed
- **Android Settings is now a hub of cards** — AI models, Privacy, Devices, Shortcuts & notifications, Your writing voice, Account, Advanced — each opening its own screen with a live summary, instead of one long scroll. Back goes screen → hub → Chat.
- **AI models** has its own screen: a "Using now" card, then models on this phone, on your computer, and in the cloud.
- **Devices** has its own screen. "Share this phone" shows the pairing QR code right there (for a laptop or for another phone joining as a helper), and the cluster card explains which phone does what.
- The "Set up" prompts and the header engine pill open the AI models screen directly.

## [1.7.1] — 2026-11-11 · Android versionCode 10
### Fixed
- **Dark mode contrast** (web + Android): the welcome tour's text was black on the dark background; input outlines, toggles and outlined buttons were nearly invisible (about 1.2–1.9:1, now 3:1 or better); text buttons were too dim; disabled buttons are readable; card edges are clearer. The light theme's outlines were strengthened to match. New automated contrast tests guard both themes.
### Changed
- The header engine pill shows an icon for where the engine runs — phone, your computer, or cloud — instead of wording.
- The Android chat welcome has proper spacing under the header.
- The web welcome tour also opens over the first-run setup screen.

## [1.7.0] — 2026-11-11 · Android versionCode 9
Includes everything from 1.6.0 (tagged in source, shipped publicly as part of this release).
### Added
- **Use this phone from a computer** (Android full build): switch it on, scan the QR code on a laptop on the same Wi-Fi, and the whole web app opens in its browser with the AI running on the phone. One-time pairing code → session cookie; shows a notification while on; auto-switches off after 30 min / 2 h / when stopped.
- **Phone cluster:** pair other phones by QR (Google code scanner, or the normal camera app, or a pasted link). Long documents (150+ words) are split into chunks and rewritten on every phone at once — a shared queue gives faster phones more work, a phone that drops out has its chunks redone by the others. Measured 1.99× faster with one helper in an end-to-end test.
- **App updates:** the Android app checks GitHub Releases, shows an "Update available" banner with release notes, downloads the right build (full or lite), verifies its SHA-256, and opens the installer. The web app offers a one-click reload when the server has a newer version.
- **Quick Settings tile** ("Humanize clipboard") and an optional **floating button**: copy text anywhere, then rewrite it from a sheet with one-tap actions — no need to open the app.
- **API keys set themselves up:** paste a key and Humanizer validates it, fetches the models, picks a sensible default and starts using it. No model typing, no "Save & test" (web and Android).
- **Welcome tour** (web + Android) explaining what the app can do, and an animated **splash** screen.
- **Notifications** (opt-in): a heads-up when a long rewrite finishes while you're in another app or tab.
### Changed
- Redesigned UI on web and Android: Inter typography, calmer cards, a Tools grid with icon tiles, a chat welcome with suggestion cards, standard Material 3 bottom navigation (Chat · Studio · Tools · History · Settings), and noticeably more compact buttons and toggles.
- Privacy controls (Shield, router, host mode, cluster, offline tools) now live in Settings.
- The web header now stays pinned while you scroll, and the page no longer jumps on load.
### Fixed
- Web: the welcome tour now also opens over the first-run setup screen, where new visitors land (shipped to the site shortly after the 1.7.0 tag; no app change).
- The phone's host server no longer lets an unread request body corrupt the next request on the same connection.
- Account and server errors in the Android app no longer say "invalid key".

## [1.6.0] — 2026-11-11 · Android versionCode 8
### Added
- **Password reset and email verification** (web + Android): "Forgot password?" emails a one-hour link; resetting signs out every other session. A "Verify email" step confirms the address. Emails need a mail provider — set `RESEND_API_KEY` and `HUMANIZER_MAIL_FROM` (and optionally `HUMANIZER_PUBLIC_URL`) on the server; without them the app says reset by email isn't set up yet.
- **Source check** (web + Android): marks each sentence of an AI output as supported by your source, partly new, or new — catching invented numbers and names. Offline.
- **Reader personas**: a draft read as a skeptical boss, busy customer, hiring manager and non-native speaker.
- **Read aloud** on tool results (web + Android).
- **Authorship passport** (web): the writing receipt now records the whole timeline — original, every AI step, and your own hand edits — with a summary. Still evidence of process, not proof of authorship.
- **Tool results are saved to History** and synced (web + Android).
- **Android voice fingerprint** with a "Sounds like you" match score; the profile syncs with the web app and both compute identical values.
- **Automated tests:** 60 tests (server API and accounts, web logic, Android core). Run `npm test` and `./gradlew :app:testFullDebugUnitTest`.
### Fixed
- Android: account/server errors no longer say "invalid key".

## [1.5.0] — 2026-11-11 · Android versionCode 7
### Added
- **Tools tab** (web + Android): 18 jobs beyond rewriting — cover letter, meeting → actions, summarize, key facts, flashcards, quiz, reply in context, "how will this land", soften / make firmer, subject lines, dictation cleanup and more. Offline tools that need no model: Redact & restore, Text checks.
- **Fix by sentence**: sentences that read as AI are flagged with the reason; rewrite just that sentence and accept or reject it.
- **Privacy router**: text with private details or confidential wording is handled by a model on your device (or your own Ollama) instead of a cloud engine, when one is available.
- **Voice fingerprint** (web): signature words, openers and rhythm from your own writing, plus a "Sounds like you" match score on results.
- **Compare engines** (web): run one text through two engines and build the final version sentence by sentence.
- **Android Privacy tab** and a new floating bottom bar; Settings moved to a header gear.
### Changed
- Android Back now goes up one level (tool → tool list → Chat) instead of leaving the app; an open tool survives tab switches.
- Motion polish on web and Android (screen transitions, press feedback, staggered lists); respects reduced-motion.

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
