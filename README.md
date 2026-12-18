<div align="center">

# ⌨️ RMS Switcher

**A Swiss-army knife for macOS: one menu-bar icon instead of a pile of small utilities.**

Fixes text typed in the wrong keyboard layout as you type (short words, prepositions and punctuation
included), keeps ⌘C and ⌘V working on any layout, and puts a command bar, a clipboard manager,
screenshots with OCR, a multilingual input field, a file tray, an equalizer with per-app volume and an
optional local password manager one keystroke away. The interface speaks 17 languages.

[![Release](https://img.shields.io/github/v/release/max-ramas/rms-switcher-public?color=blue)](https://github.com/max-ramas/rms-switcher-public/releases/latest)
![Downloads](https://img.shields.io/github/downloads/max-ramas/rms-switcher-public/total)
[![Platform](https://img.shields.io/badge/macOS-14%2B-lightgrey?logo=apple)](#requirements)
[![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-native-lightgrey)](#requirements)
[![Trial](https://img.shields.io/badge/free%20trial-14%20days-brightgreen)](#licensing)
[![License](https://img.shields.io/badge/license-commercial-lightgrey)](LICENSE)

[Why](#why-rms-switcher) • [Download](#download) • [Features](#features) • [Hotkeys](#default-hotkeys) • [Privacy](#privacy-and-security) • [Install](#install) • [Licensing](#licensing) • [FAQ](#faq)

</div>

---

> ### 🔒 Privacy promise
> RMS does **not** collect your data or usage statistics. The only things we receive are the fact of
> an installation (an anonymous device ID and the app version) and whether it has a license. There
> is no analytics of any kind. Your text, files, clipboard, screenshots and keystrokes stay on your
> Mac; the only exception is a feature you turn on yourself, such as asking an AI or translation
> provider with your own key, which sends just what you ask it. Want full privacy? Point the AI
> features at a local **Ollama** and nothing leaves your Mac at all. This is how all RMS products work.
> If we ever introduce an online service, we will tell you clearly beforehand.

> This repository hosts **downloads, release notes and the license** for RMS Switcher.
> The source code is not published.

## Download

<div align="center">

[![Download for macOS](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20for%20macOS-RMSSwitcher.dmg-2ea44f?style=for-the-badge&logo=apple&logoColor=white)](https://update.rms-ds.com/get/rms-switcher?src=readme)

Apple Silicon · macOS 14+ · 14-day free trial · also as [.zip](https://update.rms-ds.com/get/rms-switcher/zip?src=readme) · [all releases](https://github.com/max-ramas/rms-switcher-public/releases)

</div>

---

## Why I built it

For years I used excellent apps: Maccy, Shottr, Raycast, Thaw, MOS, Punto Switcher, caffeinate and
others. Some had all the features I needed, some had too few, and some were clearly overkill. Each
one was fairly large, took memory, and added yet another icon to the menu bar. With the notch on a
MacBook that became a real problem.

So I built a "Swiss-army knife" for macOS that solves all of this in one place: **a single icon and
solid functionality** that makes many familiar tools more convenient. I tried not to break habits
you already have and only to extend them, for example by adding editing to screenshots and to text
in the clipboard history.

I hope you will like it and find it as handy as I do.

## Why RMS Switcher

If you type in more than one language, you know the moment: a whole sentence in `ghbdtn` instead of
`привет`. If you work on a Mac all day, you also keep a clipboard manager, a launcher, a screenshot
tool and a few other helpers running just to get through the day. RMS Switcher is one small app that
does all of it, and does it quietly.

- **One icon instead of a dozen.** Layout switching, launcher, clipboard history, screenshots with an
  editor and OCR, a floating input field and a file tray share one menu-bar item, one settings
  window and one set of hotkeys.
- **Native and light.** Written in Swift for Apple Silicon, with no third-party packages and no
  embedded browser. It starts instantly and stays out of the way.
- **Private by design.** Your clipboard history and settings live on your Mac. Clipboard text is
  encrypted at rest, API keys are kept in the macOS Keychain, and nothing you type is sent anywhere
  unless you explicitly turn on an AI feature.
- **Careful with your text.** The layout fixer skips passwords, URLs, e-mail addresses, code
  identifiers, ALL-CAPS and names; it works only when you finish a word and can be undone with one
  shortcut.
- **Fully usable from the first minute.** Every Mac gets a free 14-day trial with all features and
  no credit card.

## Screenshots

<p align="center">
  <img src="docs/images/multilingual-input.webp" width="49%" alt="Floating multilingual input: the Turkish line tesekkur ederim typed on a plain Latin keyboard becomes teşekkür ederim">
  <img src="docs/images/calculator.webp" width="49%" alt="Command bar in calculator mode: 126*6540 gives 824040 with a Copy button">
</p>
<p align="center">
  <img src="docs/images/currency.webp" width="49%" alt="Currency conversion in the command bar: 123 USD in euro, pound, ruble, lari, lira and dram">
  <img src="docs/images/dictionary.webp" width="49%" alt="Exceptions dictionary: words the layout switcher must never convert, per language">
</p>
<p align="center">
  <img src="docs/images/autocorrect.webp" width="49%" alt="Control over macOS autocorrect: system, forced on or forced off, with per-app exceptions">
  <img src="docs/images/settings.webp" width="49%" alt="Settings: clipboard history retention, database size and screenshot options">
</p>
<p align="center">
  <img src="docs/images/audiolab.webp" width="60%" alt="AudioLab window: a ten-band equalizer and a separate volume for every app">
</p>

## Features

### Everything at a glance

| Area | What it does |
| --- | --- |
| **Layout switcher** | Fixes text typed on the wrong layout, automatically or with Double Shift; short words, abbreviations and punctuation included |
| **Exceptions dictionary** | Words that must never be converted, per layout; learns by itself from your undos |
| **Layout keys** | Instant Fn / 🌐 tap that follows macOS logic, optional Caps Lock switching |
| **Shortcuts on any layout** | ⌘C, ⌘V, ⌘Z keep working on Russian, Georgian, Hebrew and other layouts, also in Adobe apps |
| **Screenshots** | Area, screen, window, delayed and scrolling capture; editor; OCR |
| **Clipboard manager** | Searchable history, pinned items, snippets, plain-text paste, text and image editing |
| **Snippets** | Short triggers that expand into your text, with variables |
| **Password manager** | Optional. Logins stay in your Mac's Keychain; a browser extension saves and fills them |
| **File Tray** | A drop shelf for files at the top edge of the screen |
| **AudioLab equalizer** | Ten-band system equalizer with a profile for every output device (macOS 14.2+) |
| **App volume** | A separate volume and mute for every app that is playing, Safari included (macOS 14.2+) |
| **Mouse wheel inversion** | Reverse a classic mouse wheel without touching the trackpad |
| **17 interface languages** | English, Russian, Spanish, French, Italian, German and ten more |
| **Multilingual input** | Floating field with transliteration for 16 languages |
| **Translate and polish** | Selected text, via AI providers or a local model |
| **AI assistant** | Ask AI from the command bar (cloud, local model or Siri) |
| **Launcher** | Apps, files and recents from one command bar |
| **Calculator and currency converter** | Expressions, units and live exchange rates |
| **Cmd+X moves files in Finder** | Optional. ⌘X marks files as cut, ⌘V in another folder moves them, like on Windows and Linux |
| **Process manager** | See CPU usage and quit stuck apps |
| **Caffeinate** | Keep-awake toggle in the tray |
| **Tray organizer** | Hides menu-bar clutter behind a divider (made for notch Macs) |
| **Autocorrect control** | System autocorrect and prediction on or off, per app |
| **Quiet mode** | No sounds, pills or notifications when you need silence |

### Smart layout switcher
- **Automatic fix at the end of a word** for English, Russian and Ukrainian: it recognizes text
  typed on the wrong layout from letter patterns (phonotactics and n-grams) confirmed by the macOS
  dictionaries, erases it and types the right word, then switches the system layout so the next
  word starts correctly. It runs only when you finish a word, never in the middle of one.
- **Short words and prepositions.** The words people mistype most are handled too:
  one-letter words (`в`, `с`, `к`, `о`, `у`, `и`, `а`, `я`) are converted together with the word
  after them (`f ghbrbym` → `а прикинь`), also with a capital at the start of a paragraph and in
  Chromium and Electron apps. Two-letter words are ambiguous, so they switch only in context, right
  after a word of the target language; a chain of short words before a mistyped word is converted
  together, also across commas.
- **Punctuation on the wrong layout.** The full-stop key and the comma key of the Russian layout are
  understood while you write Russian on the English layout: `ghbdtn/` → `привет.`, `yf?` → `на,`.
- **Abbreviations.** About a hundred frequent Russian abbreviations typed on the English layout
  convert as a whole (`UJCN` → `ГОСТ`, `JJJ` → `ООО`, `AYC` → `ФНС`).
- **Right script wins.** A word already written in the target script is never "converted" into
  itself, even when macOS reports a stale layout.
- **Manual fix with Double Shift** — converts the selection or the word at the caret in any app,
  including Chromium and Electron apps, and always acts as the emergency exit from the automatic
  rules. Undo with `⌃⌥Z` or by pressing Double Shift on an empty field.
- **Learns from your undos.** Undo an automatic fix and the word is remembered as an exception (see
  [Exceptions dictionary](#exceptions-dictionary)).
- **More languages by key map and dictionaries:** Georgian, Armenian, Turkish, Hebrew and Arabic.
- **Knows when to stay out:** password and secure fields, ALL-CAPS, camelCase, names, a built-in
  list of 300+ developer terms, e-mail addresses, short English words with punctuation (`cab.`,
  `web.`), and apps you add to a blacklist: pick the `.app` itself or type its Bundle ID (remote
  desktop and virtual-machine apps are excluded by default).
- **Steps aside under load.** When the Mac is busy (the processor above 90% for two seconds, or the
  system answering late), automatic correction pauses instead of editing text late and corrupting
  it, tells you so, and resumes by itself when the load drops. Double Shift keeps working.
- **Caret indicator** — a small `[RU]` / `[EN]` pill shows the layout you just switched to.
- Choose which of your enabled macOS layouts take part in automatic switching.

### Change case of the selected text
For anyone who works with text: **camelCase, snake_case, kebab-case, UPPERCASE, lowercase and Title Case** for the
selection in any app, from the tray menu (**Text → Case**) or from your own hotkeys. No shortcut is set by
default; record one per case in **Settings → Hotkeys** (it needs `⌘`, `⌃` or `⌥`) and clear it with the cross.

### Layout keys: Fn / 🌐 and Caps Lock
- **Instant Fn / 🌐 switch** (optional): a short tap switches the layout without the delay macOS adds.
  It follows the macOS logic rather than cycling through every layout: one tap returns to the
  previous language, so the two languages you use alternate, and quick repeated taps go further down
  the list of recent ones. Fn with another key and long holds work as usual. Switcher turns the
  system action of the 🌐 key off while this is on and restores it when you turn it off or quit.
- **Caps Lock as a layout key** (optional, off by default): a tap switches the layout, holding the
  key still toggles Caps.

### Shortcuts on any layout
Many apps (Adobe's among them) match a shortcut by the character, not by the physical key, so on a
Russian, Georgian or Hebrew layout `⌘C` turns into `⌘С` and does nothing. With **Settings → Shortcuts
work on any layout** (off by default), while `⌘` or `⌃` is held the key's character is switched to the
Latin one, so `⌘C`, `⌘V`, `⌘Z` and the rest work whatever layout is active. Ordinary typing is not
touched. For anyone who works in non-English layouts this removes a daily annoyance.

Layout-independent shortcuts also work in excluded apps. Switcher yields standard editing commands
and matching menu shortcuts while keeping unrelated shortcuts available. Hidden commands may go undetected.

### Exceptions dictionary
The **Dictionary** tab keeps the words the switcher must never convert.

- **Per layout.** A word belongs to the layout it was typed on (the Russian lookalike of `qwen`
  on the Russian layout is a different entry from `qwen` on English), or to **all languages**.
- **Edit it freely:** add one or many words at once, rename a word or move it to another layout,
  delete, search. Words you typed yourself and words the app learned are marked differently.
- **Fills itself.** Undo the same automatic fix again and the word joins the dictionary. You choose
  after how many undos (1 to 10, two by default) or switch learning off. Words still collecting undos
  are listed with their counter; redoing a fix takes the undo back.
- **Costs nothing while typing.** A lookup is one in-memory probe and counting happens only when you
  undo, so even a dictionary of thousands of words does not slow typing.

### Command bar — `⌥ Space`
A fast launcher in the Spotlight/Raycast style, without a heavy index of its own:
- apps with recents and frequency ranking, and files found through macOS search;
- **process killer** with live CPU usage (`⌘⇧P`);
- **calculator and converter** (`⌃⌥=`): expressions, units and currencies with automatically
  refreshed exchange rates;
- **Ask AI** (`⌘⇧A`) with a local model, a cloud provider or Siri.

### Clipboard manager — `⌃⌘C`
- Searchable history of text, images and copied files (files are stored as paths), with thumbnails
  and `⌘1`–`⌘9` quick paste.
- **Text is encrypted** (AES-GCM) with a key kept in your Keychain; images stay on your Mac.
- Pinned items, **snippets**, plain-text paste (`⌃⌘V`), Quick Look, and an **editor** for text
  entries (`⌘E`).
- Imports history from other clipboard managers.
- The clipboard pair uses physical C and V on any layout. **Reset to defaults** in Settings restores
  just these two shortcuts. Updating preserves custom bindings.
- **Remove tracking from URLs** is enabled by default for plain-text paste. For a single HTTP or HTTPS
  link it removes tags such as `utm_*`, `fbclid`, `gclid`, `si` and highlights like `#:~:text=…`. Video IDs,
  page numbers and ordinary anchors stay intact. Mixed text, the clipboard and history stay unchanged.
- Enable **Search text in new screenshots** in screenshot settings to find images alongside text.
  Local OCR encrypts recognized text and shares work with manual requests. After redaction, replace
  the original to remove its search result or save a copy to keep the original searchable.

### Screenshots with an editor and OCR
- Area (`⌘⇧2`), full screen (`⌘⇧1`), window (`⌘⇧0`), delayed (`⌘⇧9`) and **scrolling** (`⌘⇧8`)
  capture, with a floating thumbnail you can copy, save, pin to the screen or open in the editor.
- **Editor:** arrows, shapes, text, rulers and **irreversible redaction** (pixelation plus blur,
  not a see-through black box); every element stays selectable and editable. `Enter` applies a crop
  frame, `⌘Z` / `⌘⇧Z` undo and redo every step, crops included.
- **Select text** right on the screenshot, as in Preview, and copy it with `⌘C`.
- **OCR** of any screenshot, with QR-code and barcode detection.

### Floating multilingual input — `⌘⇧Space`
A small field that types into any app: transliteration for 16 languages (Turkish, Spanish,
Serbian, Montenegrin, Lithuanian, Latvian, Estonian, Romanian, Moldovan, Russian, Ukrainian,
Georgian, Armenian, Hebrew, Arabic, English) with diacritics restored — handy when an app has no
proper input method.

- **Georgian** follows the macOS Georgian-QWERTY layout letter by letter (`q` ქ, `y` ყ), with `sh`,
  `ch`, `ts` and the other digraphs; `k`, `t`, `p` typed for ქ, თ, ფ are corrected by a word list
  (`qobuletshi var` → ქობულეთში ვარ).
- **Hebrew and Arabic** type what the macOS QWERTY layouts type, Shift included; Hebrew final forms
  are set automatically, Arabic gets its own comma, semicolon and question mark.

### AI helpers — optional
Polish a selection (`⌘⇧E`) or translate it (`⌘⌥T`) with OpenAI, Claude, Gemini, Qwen, DeepSeek,
xAI, Mistral, Groq, OpenRouter, OpenCode Console, any OpenAI-compatible server, DeepL (translation)
or a local Ollama / LM Studio model. Model lists come from the provider; you can also type a model ID.
Nothing is sent until you add your own key or point the app at a local model.

### File Tray
A temporary shelf for files: collect them in one place, then sort them into folders and apps.

- File Tray ignores internal object drags and stays closed during drags in excluded apps.
- **Press Shift while dragging files** to open File Tray under the pointer. Release the mouse button to drop the files into the tray.
- **Open it** by dragging a file to the top edge of the screen (under the notch by default; left or
  right if you prefer), by resting the pointer there (when the tray holds files), with `⌃⌥F`, or from
  the tray menu. A tray opened by a drag closes by itself when the pointer leaves it.
- **Files and folders** are kept as **references, not copies**: the original stays where it is, the
  tray follows renames and moves, remembers the list between restarts, and shows files that were
  deleted as dimmed entries.
- **Select several:** click selects, `⌘`-click adds or removes one, `⇧`-click selects a range, and
  dragging over empty space draws a selection rectangle. A drag carries **every selected file**.
- **Dragging out works like Finder:** the file is **moved** on the same disk and **copied** to another
  disk; hold `⌥` to always **copy**, `⌘⌥` to make an **alias**. A moved file leaves the tray; copies
  and aliases stay so you can place them in the next folder too.
- Right-click for **Open, Show in Finder, Copy paths, Select all, Remove from tray**; double-click
  opens the item. The tray never takes keyboard focus, so selection is by mouse.

### AudioLab: equalizer and app volume
Open **AudioLab** from the tray menu (macOS 14.2 or newer). Both parts are off until you turn them on.

- **Equalizer:** ten bands from 31 Hz to 16 kHz (±12 dB), preamp, peak limiting and smooth curve
  changes. Profiles Flat, Music, Bass, Voice, Warm or your own; every output device remembers its
  own. You can also switch the system output from the same window. Mono and low-rate outputs
  (24 kHz and below) are bypassed unless you allow processing.
- **App volume:** turn on the **Mixer** to get a volume slider and mute for every app that is playing,
  Safari included; paused apps stay in the list. Click the percentage to return to 100%. Up to 32
  apps; needs a stereo output above 24 kHz.
- **Stays on:** moving a slider does not restart the audio, and your settings survive sleep and a
  change of output device.
- **Local:** macOS asks for permission to capture system audio. Sound is processed on your Mac, never
  recorded or sent anywhere, and no audio driver is installed.

Apps that route sound to an output on their own may bypass the equalizer.

### Snippets and text expansion
Type a short trigger in any app and it is replaced on the fly: `@@` becomes your e-mail address,
`;;phone` your phone number, `;;date` today's date. Snippets can contain variables (`{DATE}`,
`{TIME}`, `{YEAR}`), live next to the clipboard history, and can be created, edited and deleted
there. Expansion never touches password fields and can be switched off in Settings.

### Password manager — optional

A small, local password manager for the browser. It is **off by default**; turn it on in
**Settings → Passwords**.

- **Local only.** Logins are stored in your login **Keychain** on this Mac: no account, no sync, no
  cloud, no network. Nothing is collected or sent anywhere.
- **Save and fill in the browser.** The extension offers to save a login after you submit a sign-in
  form, and fills it in from the toolbar popup or with `Ctrl+Shift+P`.
- **For apps without an extension**, an optional on-screen picker (default `⌃⌥P`, enable it in the
  same settings) types the login into the focused field, or copies the password for 10 seconds.
- **Import** from a CSV or Bitwarden JSON export (Apple Passwords, Bitwarden, 1Password, Chrome).
  **Export** of the whole vault as CSV always asks for Touch ID or your Mac password. **Delete all**
  clears the vault.
- **Browsers:** Chrome, Vivaldi, Brave and Firefox talk to the app through the browser's native
  messaging; Safari uses a loopback-only connection to the app on the same Mac.

**Setting up the extension.** The extensions ship inside the app. Open **Settings → Passwords**,
press **Connect browsers…**, then **Show extension folder** (it opens the `chrome`, `firefox` and
`safari` folders):

- **Chrome, Vivaldi, Brave:** `chrome://extensions` → Developer mode → **Load unpacked** → the
  `chrome` folder.
- **Safari:** unzip the archive in the `safari` folder, move the app to Applications, open it and
  turn the extension on in Safari's settings. The Safari app is signed with a Developer ID
  certificate and notarized by Apple.
- **Firefox:** install **RMS Switcher Passwords** from
  [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/rms-switcher-passwords/), then
  press **Connect browsers…** in the app. (Developers can still load the `firefox` folder through
  `about:debugging` → **Load Temporary Add-on**.)

### Mouse wheel direction
Reverse the **vertical and/or horizontal scrolling of a classic mouse wheel** (Settings → Mouse
wheel) without installing a separate utility. The trackpad and Magic Mouse keep the system
direction.

### Control over macOS autocorrect
Switch the system's gray inline prediction and autocorrect on or off **globally or per app**
(for example off in Terminal and your editor, on in Messages), with *system default / force on /
force off* modes.

### Languages and dictionaries
- Besides the macOS system dictionaries (English, Russian, Ukrainian, Turkish, Hebrew, Arabic), the
  app downloads **dictionary packs** by itself from the RMS update server: Russian (15,000 words), Ukrainian
  (12,000), Georgian (10,000), Turkish (10,000), Hebrew (8,000), Arabic (8,000) and Armenian (1,236).
  A pack word never switches text on its own; it only confirms what the letter patterns already suggest.
- The **context analyzer** looks at the neighbouring words: an English word in the middle of a Russian
  phrase does not drag the rest of the sentence along.
- Your own [exceptions dictionary](#exceptions-dictionary) sits on top of all of this.

### Cmd+X moves files in Finder
Finder has no Cut for files: moving takes ⌘C and then ⌥⌘V. Turn on **Cmd+X moves files in Finder** (tray menu or Settings, off by default) and it works like Windows and Linux: ⌘X marks the selected files as cut, and ⌘V in another folder moves them. Any other copy, a changed clipboard or `Esc` cancels the cut and ⌘V copies again. Text fields in Finder (rename, search) and other apps are not touched.

### Menu bar, power and quiet
A **tray organizer** that hides menu-bar clutter behind a divider, a **quiet mode** (no sounds, no
caret pill, no notifications, screenshots go straight to the clipboard), a **keep-awake** toggle,
launch at login, and a choice of **17 interface languages**: English, Russian, Spanish, French, Italian, German, Ukrainian, Georgian, Armenian, Serbian (Cyrillic and Latin), Turkish, Hebrew, Arabic, Lithuanian, Latvian, Estonian and Romanian. The system permission prompts follow the same language.

### Your data
- Retention and size limits for the clipboard history, a custom folder for screenshots,
  JSON **export** of history and snippets, and **import** from other clipboard managers.
- Statistics show characters typed, corrections and AI usage. USD spending is an estimate for models with known prices. Requests without pricing are excluded from the cost estimate.

## Default hotkeys

All of them can be changed in **Settings** and are tied to physical keys, so they keep working on any
keyboard layout. For other apps' shortcuts on a non-Latin layout, see
[Shortcuts on any layout](#shortcuts-on-any-layout).

| Action | Hotkey |
| --- | --- |
| Command bar | `⌥ Space` |
| Clipboard history | `⌃⌘C` |
| Plain-text paste | `⌃⌘V` |
| Floating multilingual input | `⌘⇧Space` |
| Polish selection / translate selection | `⌘⇧E` / `⌘⌥T` |
| Ask AI / Process killer / Calculator | `⌘⇧A` / `⌘⇧P` / `⌃⌥=` |
| Fix word on the wrong layout | Double `Shift` |
| Undo layout fix | `⌃⌥Z` |
| Switch layout instantly (optional) | tap `Fn` / `🌐` |
| Change case of the selection: camelCase, snake_case, kebab-case, UPPERCASE, lowercase, Title Case (optional) | not set by default; record your own in **Settings → Hotkeys** |
| Screenshot: area / screen / window / delay / scrolling | `⌘⇧2` / `⌘⇧1` / `⌘⇧0` / `⌘⇧9` / `⌘⇧8` |
| File Tray | `⌃⌥F` |
| Fill a login in the browser (extension) | `Ctrl+Shift+P` |
| Password picker window (optional) | `⌃⌥P` |

## Privacy and security

- Settings, clipboard history and the file-tray list are stored in
  `~/Library/Application Support/RMSSwitcher/`. Clipboard **text** is encrypted; the key and your
  API keys are stored in the macOS Keychain.
- Password and secure input fields are never read or changed by the layout fixer or snippets.
- If you turn on the password manager, your logins are kept in the login Keychain of this Mac only.
  They are never synced or sent anywhere, and exporting them requires Touch ID or your Mac password.
- The app talks to two RMS services only: the **license server** (issues the trial, checks the
  license) and the **update server** (looks for new versions). Updates are verified with a
  cryptographic signature before they are installed, and the installer refuses a package signed by a
  different certificate.
- Once a day (and after an update) the app tells the license server that an install exists: an
  anonymous device hash, the app version and the update channel. Nothing about your text, files or
  clipboard is sent, and the license key itself never leaves your Mac.
- The currency converter fetches USD exchange rates from [open.er-api.com](https://open.er-api.com/v6/latest/USD) every 12 hours by default. You can change the interval or switch to manual updates.
- AI features contact the provider you choose, with your own key, and only when you use them.
- AudioLab processes sound on your Mac only; audio is never saved or sent.
- Dictionary packs come from the update server; the text you type is not sent with the request.
- The diagnostic log in macOS Console (subsystem `com.rms.switcher`) holds numbers and app names only,
  never the text you type.

## Requirements

- A Mac with **Apple Silicon** (M1 or newer).
- **macOS 14 Sonoma** or newer.
- Permissions, requested when needed: **Accessibility** (layout switching and text replacement),
  **Screen Recording** (screenshots and OCR); optional: system audio recording (AudioLab only, macOS
  14.2+), Full Disk Access (importing another clipboard
  manager), Contacts and Notes (only when you press the matching button).

## Install

1. Download **[RMSSwitcher.dmg](https://update.rms-ds.com/get/rms-switcher?src=readme)**
   (the same app is also available as [`RMSSwitcher.zip`](https://update.rms-ds.com/get/rms-switcher/zip?src=readme)).
2. Open the DMG and drag **RMSSwitcher** onto the **Applications** folder (or unzip the zip and move
   the app there yourself).
3. Open it. The first launch starts your 14-day trial and shows the permissions guide.

The app is signed with an Apple Developer ID and notarized, so macOS opens it without a warning.

**Updates:** the app looks for new versions by itself and shows a notice in the tray menu and in
*About*; you decide when to install. **Check for updates…** in the tray menu checks right away. The
update is downloaded, verified, replaces the app and relaunches it, with automatic rollback if the
new version does not start.

**Uninstall:** quit the app, delete `RMSSwitcher.app`, and optionally remove
`~/Library/Application Support/RMSSwitcher/`.

## Licensing

Every Mac gets a **free 14-day trial** with full functionality, automatically and without a credit
card. After the trial, a license is required.

| Plan | Price | Per month |
| --- | --- | --- |
| 1 month | €1.99 | €1.99 |
| **12 months** | **€14.99** | **≈ €1.25** |

The annual plan is billed as €14.99 once per year; the monthly equivalent is rounded.

**How to buy:** sign in (or register) at the
[RMS license shop](https://license.rms-ds.com/dashboard/shop), choose **RMS Switcher** and pay. Your
license key appears in your dashboard. In the app open **Tray → Activate license…** (or
*About → License…*) and paste it. The same buttons are in the app: **Buy a license…** opens the shop.

The license terms are in [LICENSE](LICENSE). Licensing questions:
[support@rms-ds.com](mailto:support@rms-ds.com).

## FAQ

**Does it work offline?** Yes. The license is verified online from time to time and stays valid
offline for the period shown in the license; everything except AI features and updates works without
a connection.

**A word was switched when it should not have been. What do I do?** Undo it with `⌃⌥Z` (or Double
Shift on an empty field): the word is remembered, and after the number of undos you set (two by
default) it is never converted again. You can also add or edit words by hand in the **Dictionary** tab.

**Does it slow down typing?** No. Letters pass through at once; only the key that ends a word waits
a moment for the decision, and when the Mac is overloaded the automatic part steps aside instead of
making you wait.

**⌘C and ⌘V do nothing in Photoshop or Illustrator on a Russian layout.** Turn on **Shortcuts work on
any layout** in Settings.

**Does it work with Intel Macs?** No — Apple Silicon only.

**Does the password manager sync or upload my passwords?** No. Logins live in the local Keychain of
this Mac only; the extension talks to the app on the same computer. There is no account and no cloud.

**Do I have to use the password manager?** No, it is off by default and independent of the other
features.

**Will it change text in my password manager or terminal?** Secure fields are skipped, and you can
add any app to the blacklist in Settings. Automatic switching happens only when you finish a word.

**What happens when the trial ends?** The features are switched off until you buy a license or enter
a key; the tray menu, settings, updates and the purchase buttons stay available. Your data and
settings are never deleted, and nothing is recorded in the meantime.

## Support

Questions, bug reports and feature requests: open an [issue](../../issues) or write to
[support@rms-ds.com](mailto:support@rms-ds.com) · [rms-ds.com](https://rms-ds.com)

<div align="center">

© RMS Digital Services

</div>
