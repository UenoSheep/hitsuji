# <h1 align="center">Hitsuji</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Anki-23.10%2B-4a90e2?style=for-the-badge" alt="Anki 23.10+" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-2e6ce6?style=for-the-badge" alt="GPLv3 License" /></a>
  <a href="https://github.com/donkuri/lapis"><img src="https://img.shields.io/badge/Based%20on-donkuri%2Flapis-6f42c1?style=for-the-badge" alt="Based on Lapis" /></a>
  <a href="https://ankiweb.net/shared/info/712284107"><img src="https://img.shields.io/badge/Auto%20Audio-712284107-2ea44f?style=for-the-badge&logo=anki&logoColor=white" alt="Hitsuji Auto Audio 712284107" /></a>
</p>

<p align="center">
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg"><img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="Download Hitsuji-JP-EN v2.0.0" /></a>
  &nbsp;
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg"><img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--Sentence.apkg-0969da?style=for-the-badge" alt="Download Hitsuji-JP-Sentence" /></a>
</p>

<p align="center">
  <strong>English</strong> ｜ <a href="README.zh-CN.md">简体中文</a>
</p>

## Overview

**Hitsuji** (Japanese for *sheep*) is a customized [Anki](https://apps.ankiweb.net/) note type suite built on [donkuri/lapis](https://github.com/donkuri/lapis), organized into **3 standalone note types** for vocabulary mining and everyday sentence practice:

| Note Type | Package | Best For | Guide |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | Japanese vocabulary mining (20 fields, single-field `Sentence`) | [Customization & Fields](docs/customization.en.md) |
| **`Hitsuji-EN`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | English vocabulary mining (12 fields, auto IPA extraction) | [Customization & Fields](docs/customization.en.md) |
| **`Hitsuji-JP-Sentence`** | [`Hitsuji-JP-Sentence.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg) | Japanese sentences, collocations & spoken expressions (10 fields, AI-note friendly) | [Sentence Guide & AI Prompt](docs/sentence-guide.en.md) |

> [!NOTE]
> This is a third-party derivative of [donkuri/lapis](https://github.com/donkuri/lapis). Please open any bugs or feature requests in [this repository's Issues](https://github.com/UenoSheep/hitsuji/issues) rather than reporting them to the original Lapis repo.

## Table of Contents

- [Overview](#overview)
- [Preview](#preview)
- [Features](#features)
- [Installation and Setup](#installation-and-setup)
- [Companion Add-on Hitsuji Auto Audio](#companion-add-on-hitsuji-auto-audio)
- [Updating and Migration](#updating-and-migration)
- [FAQ](#faq)
- [Repository Structure and Credits](#repository-structure-and-credits)
- [License](#license)

## Preview

### Vocabulary Suite (`Hitsuji-JP` & `Hitsuji-EN`)

| Hitsuji-JP (Japanese) | Hitsuji-EN (English) |
| :---: | :---: |
| **Front**<br><img src="assets/jp-front.png" alt="Hitsuji-JP Front" /> | **Front**<br><img src="assets/en-front.png" alt="Hitsuji-EN Front" /> |
| **Back**<br><img src="assets/jp-back.jpg" alt="Hitsuji-JP Back" /> | **Back**<br><img src="assets/en-back.jpg" alt="Hitsuji-EN Back" /> |

### Sentence & Expression Template (`Hitsuji-JP-Sentence`)

| Hitsuji-JP-Sentence |
| :---: |
| **Front**<br><img src="assets/sentence-front.png" alt="Hitsuji-JP-Sentence Front" /> |
| **Back**<br><img src="assets/sentence-back.png" alt="Hitsuji-JP-Sentence Back" /> |

## Features

### Vocabulary Suite (`Hitsuji-JP` & `Hitsuji-EN`)

- **Isolated JP & EN note types**: Separate note type IDs, CSS selectors (`#hitsuji`), and JS globals let them coexist peacefully with original `Lapis`.
- **Sentence blur & NSFW protection**: Choose `"on"` (default), `"nsfw"`, or `"off"`. Hover to peek or click to lock on desktop; tap to toggle on mobile. Images on `NSFW`-tagged cards are heavily blurred too.
- **Auto-paginated custom notes**: Personal notes added at the end of `Glossary` automatically split into their own page, navigable with `< >` or `←` / `→`. Put `---` on its own line to split further.
- **Reading, pitch accent & auto IPA**: `Hitsuji-EN` automatically extracts IPA from OALD 10 / LDOCE5++ when the `IPA` field is empty. `Hitsuji-JP` pulls clean kana from `ExpressionFurigana`, renders 5-color pitch accents, and toggles sentence furigana (`hover` / `always` / `off`).
- **Dual audio pill buttons (`词` / `句` · `Word` / `Sent`)**: `ExpressionAudio` and `SentenceAudio` render side by side as color-coded compact pills when both exist; empty slots hide cleanly.
- **Streamlined single-field `Sentence` (v2.0.0)**: Drops legacy 3-part Yomichan cloze fields (`ClozePrefix` / `ClozeBody` / `ClozeSuffix`) and obsolete switches, while keeping hidden `Frequency` / `FreqSort` fields for browser sorting.

### Sentence & Expression Template (`Hitsuji-JP-Sentence`)

- **Minimal 10-field design**: `Meaning`, `Context`, `Hint`, `Expression`, `Note`, `Example`, `Audio`, `Picture`, `Mode`, `Source`—fast for manual or AI-assisted cards.
- **Dual-mode single card**: Default Meaning → JP (output practice); set `Mode` to `jp` or `1` to flip to JP → Meaning (recognition).
- **AI paste cleanup & auto pagination**: Leave `Expression` blank to get a compact layout when pasting straight into `Note`; strips ChatGPT/Gemini background and muted text styles, renders `漢字[かな]` as ruby furigana, and auto-paginates on `### 1. ...` headings or `---`.
- **Collapsible hint & lightbox**: Front `Hint` collapses into a toggle button by default; `Picture` appears on both sides with click-to-zoom lightbox and `NSFW` blur.

## Installation and Setup

> [!IMPORTANT]
> Recommended for **Anki 23.10+** on desktop. You can safely delete the imported demo decks afterwards—the note types stay installed.

1. Download the `.apkg` package(s) from the buttons above or [Releases](https://github.com/UenoSheep/hitsuji/releases).
2. Double-click the file (or open `File → Import` in Anki).
3. Configure Yomitan with the field mappings below and start mining.

### Yomitan Field Mapping

#### Japanese Mining (`Hitsuji-JP`)

| Field | Yomitan Value | Notes |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | Target word (required) |
| `ExpressionFurigana` | `{furigana}` or `{furigana-plain}` | Furigana-annotated word; clean reading is auto-extracted |
| `ExpressionReading` | `{reading}` | Plain kana reading (optional; falls back to `ExpressionFurigana`) |
| `ExpressionAudio` | `{audio}` | Word audio |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | Full sentence; `<b>` words are highlighted automatically |
| `PitchPosition` | `{pitch-accent-positions}` | Pitch accent number or Yomitan pitch HTML |
| `Glossary` | `{glossary}` | Dictionary definitions & custom notes |

#### English Mining (`Hitsuji-EN`)

| Field | Yomitan Value | Notes |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | Target English word / phrase (required) |
| `IPA` | *(leave empty)* or `{pitch-accents}` | Auto-extracted from OALD / LDOCE if empty |
| `ExpressionAudio` | `{audio}` | Word audio |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | Full sentence; `<b>` words are highlighted automatically |
| `Glossary` | `{glossary}` | Dictionary definitions & custom notes |

> [!TIP]
> See [Customization & Field Reference Guide](docs/customization.en.md) for all fields and CSS tweaks, or [Sentence Guide & AI Prompt](docs/sentence-guide.en.md) for `Hitsuji-JP-Sentence`.

## Companion Add-on Hitsuji Auto Audio

Whenever sentences or manually added cards are missing audio, pair these templates with **Hitsuji Auto Audio** (free **Edge TTS**, offline Japanese **VOICEVOX**, Google TTS fallback, and custom HTTP / GPT-SoVITS):

- **Install from AnkiWeb**: `Tools → Add-ons → Get Add-ons...`, enter code **`712284107`** ([AnkiWeb page](https://ankiweb.net/shared/info/712284107))
- **Source & docs on GitHub**: [UenoSheep/hitsuji-auto-audio](https://github.com/UenoSheep/hitsuji-auto-audio)

Open **`Tools → Hitsuji Auto Audio Settings... → Rules`** and click **Quick Presets** to add all 5 recommended rules in one click:

| Note Type | Source Field | Target Audio Field | Engine / Voice |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP-Sentence`** | `Expression` | `Audio` | *(default)* |
| **`Hitsuji-JP`** | `Expression` | `ExpressionAudio` | *(default)* |
| **`Hitsuji-JP`** | `SentenceFurigana \| Sentence` | `SentenceAudio` | *(default)* |
| **`Hitsuji-EN`** | `Expression` | `ExpressionAudio` | `edge` / `en-US-AriaNeural` |
| **`Hitsuji-EN`** | `Sentence` | `SentenceAudio` | `edge` / `en-US-AriaNeural` |

Conservative mode is on by default so existing Yomitan `[sound:...]` audio is never overwritten, and `Hitsuji-EN` is pinned to Edge English so a Japanese VOICEVOX default never reads English cards.

## Updating and Migration

> [!IMPORTANT]
> **v2.0.0 Breaking Change**: `Hitsuji-JP` and `Hitsuji-EN` remove the legacy 3-part Yomichan cloze fields (`ClozePrefix` / `ClozeBody` / `ClozeSuffix`) and obsolete switches (`IsWordAndSentenceCard` / `IsClickCard`), and use **new isolated Note Type IDs**.
> - **Existing v1 users**: Rename your old note types (e.g. `Hitsuji-JP-Legacy` / `Hitsuji-EN-Legacy`) before importing `v2.0.0` so both versions coexist safely without affecting old cards.
> - **Legacy 3-part cloze users**: See [`v1.0.1-legacy`](https://github.com/UenoSheep/hitsuji/releases/tag/v1.0.1-legacy) on Releases (frozen archive, no further feature updates).

> [!TIP]
> For future updates within the same major version, enable **"Update note types"** in Anki's import dialog. Back up any custom CSS variables at the top of `Styling` (`:root { ... }`) first, as updating resets them to defaults.

## FAQ

<details>
<summary>Can I delete the demo deck after importing?</summary>

Yes. The demo cards are only there to preview the layout; deleting them leaves the note types intact.

</details>

<details>
<summary>Does this conflict with the original Lapis template?</summary>

No. `Hitsuji` uses separate note type IDs, CSS selectors (`#hitsuji`), and JS globals, so both coexist cleanly.

</details>

<details>
<summary>What should I do with older 3-part Yomichan cards?</summary>

The safest approach is to rename your old note type (e.g. `Hitsuji-JP-Legacy`) so existing cards stay untouched, and mine new cards into `Hitsuji-JP` v2.0.0. If you prefer migrating everything into v2.0.0, merge `ClozePrefix + <b>ClozeBody</b> + ClozeSuffix` into `Sentence` via a script before changing the note type.

</details>

<details>
<summary>Why did my custom fonts or colors reset after an in-place update?</summary>

Anki replaces the `Styling` sheet when updating a note type in place. Save a copy of your `:root { ... }` block before importing updates, then paste it back.

</details>

## Repository Structure and Credits

<details>
<summary>Show repository structure</summary>

```text
hitsuji/
├── README.md                    # English README (default)
├── README.zh-CN.md              # Simplified Chinese README
├── LICENSE                      # GNU GPL-3.0 License
├── .gitignore                   # Git ignore rules
├── assets/                      # Preview screenshots
├── docs/
│   ├── customization.en.md      # English customization & field guide (JP / EN)
│   ├── customization.md         # Chinese customization & field guide (JP / EN)
│   ├── sentence-guide.en.md     # English guide & AI prompt (JP-Sentence)
│   └── sentence-guide.md        # Chinese guide & AI prompt (JP-Sentence)
└── src/
    ├── hitsuji-jp/              # Japanese Hitsuji-JP source files
    ├── hitsuji-en/              # English Hitsuji-EN source files
    └── hitsuji-jp-sentence/     # Japanese Sentence Hitsuji-JP-Sentence source files
```

</details>

- Original note type: [donkuri/lapis](https://github.com/donkuri/lapis) — Thanks to Ruri, kuri, itokatsu, and all Lapis contributors for the foundation.
- Companion TTS add-on: [UenoSheep/hitsuji-auto-audio](https://github.com/UenoSheep/hitsuji-auto-audio) (AnkiWeb: `712284107`).

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**, inherited from `donkuri/lapis`. See [LICENSE](LICENSE) for details.
