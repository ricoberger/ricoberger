---
Title: CmdBar
Description: >-
  A lightweight, native macOS Spotlight / Raycast / Alfred replacement built
  with Swift, SwiftUI, and AppKit — with zero third-party dependencies.
Tags:
  - app
  - apple
  - macos
  - swift
Image: /projects/cmdbar/assets/screenshot.png
---

# CmdBar

CmdBar is a lightweight, native macOS Spotlight / Raycast / Alfred replacement
built with Swift, SwiftUI, and AppKit — with zero third-party dependencies.

<div class="flex flex-wrap justify-center gap-4 my-6">
  <a
    href="https://github.com/ricoberger/CmdBar/releases/latest"
    target="_blank"
    rel="noreferrer"
    class="inline-flex items-center rounded-lg bg-primary px-4 py-2 font-semibold text-crust hover:opacity-90"
  >
    Download Latest Release
  </a>
  <a
    href="https://github.com/ricoberger/CmdBar"
    target="_blank"
    rel="noreferrer"
    class="inline-flex items-center rounded-lg border border-surface bg-mantle px-4 py-2 font-semibold text-text hover:border-primary"
  >
    View on GitHub
  </a>
</div>

![CmdBar](./assets/screenshot.png)

##### Search & Launch Everything

- **Apps**: Fuzzy search and launch installed applications across configurable
  directories, with AppCleaner-style `⌘⌫` uninstall
- **Files**: fzf-style full-path fuzzy finder for files and folders with
  configurable directories and exclusion patterns
- **Menu Bar**: Fuzzy search and trigger menu bar items of the frontmost app
  with native keyboard shortcut badges
- **Safari**: Search and open Safari tabs, bookmarks, and Reading List items
- **Quicklinks**: Static and parameterized URLs, app deep links, and local
  folders with inline `<alias> <arg>` triggers and root-search fallbacks

##### AI & MCP

- Native AI Chat, Quick Actions (**Fix Grammar**, **Rewrite**, **Summarize**),
  and local SQLite chat history
- Supports on-device **Apple Intelligence** (`FoundationModels`) alongside
  **OpenAI**, **Anthropic**, **Google Gemini**, **OpenRouter**, and custom
  OpenAI-compatible endpoints
- Zero-dependency **Model Context Protocol (MCP)** client for connecting local
  `stdio` and remote Streamable HTTP MCP servers directly to AI Chat, with API
  keys and secrets stored in the macOS Keychain

##### Productivity & Apple Apps

- **Clipboard**: SQLite-backed clipboard history for text and copied files with
  privacy filtering and auto-paste
- **Calendar, Notes & Reminders**: View upcoming Apple Calendar events and join
  meetings, search Apple Notes by folder, manage Apple Reminders, and create new
  items directly from the panel (`⌘N`)
- **Windows**: Snap windows into halves, quarters, thirds, center, or maximize,
  move windows across displays, and switch between open windows
- **System & Timer**: Native macOS power, display, media, and Finder actions,
  CoreAudio input/output switchers, and countdown timers with a dedicated menu
  bar item and notifications

##### On-Device Intelligence & Inline Tools

- **Calculator & Converter**: Inline math expressions, physical and digital
  units, ECB currency rates, world clock and timezone conversions, date
  durations, and Unix timestamps
- **Dictation**: On-device speech-to-text powered by Apple's `SpeechAnalyzer`
  with a live waveform, quick language switching, and clipboard-safe auto-paste
- **Translator**: On-device dual-pane translator powered by Apple Translation
  with automatic language detection and smart bilingual flipping
- **Generator, Emoji & Stocks**: Cryptographically secure strings, PINs, UUIDs,
  hex, and Lorem Ipsum; a Unicode 16.0 emoji grid with frecency ranking; and
  stock watchlists with interactive charts

##### Extensible with Custom Scripts

Drop executable scripts into `~/.config/cmdbar/scripts/` to add your own
commands returning JSON items, filters, forms (`⌘N`), and optional native menu
bar items — each with its own configurable global shortcut.

##### Native, Modular & Private

- Pure Swift, SwiftUI, and AppKit menu-bar app with zero third-party
  dependencies
- Toggle anywhere with `⌘Space` (configurable), navigate every view from the
  keyboard, and auto-paste results directly into your previous app
- Local-first by design: clipboard history and AI chats stay on your Mac in
  SQLite, credentials live in the macOS Keychain, and no accounts or tracking
  are required

##### Installation

Download the latest signed and notarized **`CmdBar.zip`** from
[GitHub Releases](https://github.com/ricoberger/CmdBar/releases/latest), unzip
it, and move **`CmdBar.app`** to `/Applications`.

CmdBar requires macOS 26.0 or later. Full command references, keyboard
shortcuts, and permission details are available in the
[CmdBar documentation](https://github.com/ricoberger/CmdBar/blob/main/docs/README.md).
