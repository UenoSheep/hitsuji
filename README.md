<div align="center">

# Hitsuji

**A Customized Japanese & English Anki Note Type Suite (`Hitsuji-JP` · `Hitsuji-EN` · `Hitsuji-JP-Sentence`)**

![Anki](https://img.shields.io/badge/Anki-23.10%2B-2ea44f?style=flat)
[![License](https://img.shields.io/badge/license-GPLv3-blue?style=flat)](LICENSE)
[![Based on Lapis](https://img.shields.io/badge/based%20on-donkuri%2Flapis-6f42c1?style=flat)](https://github.com/donkuri/lapis)

<p>
  <strong>English</strong> |
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="Download Hitsuji-JP-EN v2.0.0" />
  </a>
  &nbsp;
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--Sentence.apkg-0969da?style=for-the-badge" alt="Download Hitsuji-JP-Sentence" />
  </a>
</p>

</div>

---

**Hitsuji** (Japanese for *sheep*) is a customized [Anki](https://apps.ankiweb.net/) note type suite modified from [donkuri/lapis](https://github.com/donkuri/lapis), providing three standalone note types:

| Note Type | Package (Direct Download) | Best For | Guide |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | Japanese vocabulary mining (20 fields, Yomitan single-field `Sentence`) | [Customization & Fields](docs/customization.en.md) |
| **`Hitsuji-EN`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | English vocabulary mining (12 fields, auto IPA extraction) | [Customization & Fields](docs/customization.en.md) |
| **`Hitsuji-JP-Sentence`** | [`Hitsuji-JP-Sentence.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg) | Japanese sentences, collocations & spoken expressions (10 fields, AI-note friendly) | [Sentence Guide & AI Prompt](docs/sentence-guide.en.md) |

> **Notice**: This is a third-party derivative of [donkuri/lapis](https://github.com/donkuri/lapis). If you encounter any issues or have suggestions, please open an [Issue](https://github.com/UenoSheep/hitsuji/issues) in this repository rather than reporting them to the original Lapis repository.

---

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

---

## Key Features & Changes from Original Lapis

### Vocabulary Suite (`Hitsuji-JP` & `Hitsuji-EN`)
- **Standalone JP & EN Note Types**: Isolated note type IDs, CSS selectors (`#hitsuji`), and JS globals so it coexists cleanly with original `Lapis`.
- **Sentence Blur & NSFW Protection**: Three blur modes (`"on"` / `"nsfw"` / `"off"`). Hover to peek or click to toggle on desktop; tap to toggle on mobile. Images on `NSFW`-tagged cards are heavily blurred as well.
- **Auto-Paginated Custom Notes**: Notes appended at the end of `Glossary` automatically split into a dedicated custom note page, navigable via `< >` or `←` / `→`. Put `---` (or `<hr>`) on its own line to split into multiple pages.
- **Auto IPA Extraction (`Hitsuji-EN`)**: Leave `IPA` empty and the template automatically extracts phonetic transcriptions from OALD 10 / LDOCE5++ entries.
- **Enhanced Furigana & Pitch Accent (`Hitsuji-JP`)**: Extracts clean kana from `ExpressionFurigana` (`<ruby>` or `音声[おんせい]`); supports 5-color pitch accent rendering and `hover` / `always` / `off` sentence furigana modes.
- **Dual Audio Pill Distinction (`词` / `句` · `Word` / `Sent`)**: When both `ExpressionAudio` and `SentenceAudio` are populated, they render side by side as color-differentiated compact pill buttons; empty audio slots hide automatically.
- **Streamlined Single-Field `Sentence` Architecture (v2.0.0)**: Drops legacy 3-part Yomichan cloze fields (`ClozePrefix` / `ClozeBody` / `ClozeSuffix`) and obsolete Lapis front switches (`IsWordAndSentenceCard` / `IsClickCard`) in favor of modern Yomitan single-field `Sentence`, while retaining hidden `Frequency` and `FreqSort` fields for frequency storage and browser sorting.

### Sentence & Expression Template (`Hitsuji-JP-Sentence`)
- **Minimal 10-Field Design**: `Meaning`, `Context`, `Hint`, `Expression`, `Note`, `Example`, `Audio`, `Picture`, `Mode`, `Source` — fast manual or AI-assisted card creation.
- **Dual-Mode Single Card**: Default Meaning → JP (output practice); set `Mode` to `jp` or `1` to flip to JP → Meaning (recognition).
- **Direct-Paste Compact Mode**: Leave `Expression` blank and paste an entire AI breakdown into `Note` for a clean compact header layout.
- **AI Paste Cleanup & Auto Pagination**: Automatically cleans background/muted text styles copied from ChatGPT/Gemini, converts `漢字[かな]` inside `Note` to ruby furigana, and auto-paginates by AI numbered headings (`### 1. ...`) or `---`.
- **Hint Collapse, Lightbox & NSFW Blur**: Front `Hint` collapses into a toggle button by default; `Picture` displays on both sides with click-to-zoom lightbox and `NSFW` blur support.

---

## Installation & Usage

### 1. Download & Import
1. Download the package(s) you need from the [Releases](https://github.com/UenoSheep/hitsuji/releases) page:
   - **`Hitsuji-JP-EN.apkg`** — installs `Hitsuji-JP` & `Hitsuji-EN`
   - **`Hitsuji-JP-Sentence.apkg`** — installs `Hitsuji-JP-Sentence` (with 3 demo cards)
2. Double-click the `.apkg` file or open `File -> Import` in Anki (**23.10+** recommended).
3. You may delete the imported demo deck(s) afterwards; the note types will remain installed.

### 2. Yomitan Field Mapping (`Hitsuji-JP` & `Hitsuji-EN`)

#### Japanese Mining (`Hitsuji-JP`)

| Field | Yomitan Value | Notes |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | Target word (required) |
| `ExpressionFurigana` | `{furigana}` or `{furigana-plain}` | Furigana-annotated word; clean reading is auto-extracted |
| `ExpressionReading` | `{reading}` | Plain kana reading (optional; falls back to `ExpressionFurigana`) |
| `ExpressionAudio` | `{audio}` | Word audio |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | Example sentence; `<b>` words are highlighted automatically |
| `PitchPosition` | `{pitch-accent-positions}` | Pitch accent number or Yomitan pitch HTML |
| `Glossary` | `{glossary}` | Dictionary definitions & custom notes |

#### English Mining (`Hitsuji-EN`)

| Field | Yomitan Value | Notes |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | Target English word / phrase (required) |
| `IPA` | *(leave empty)* or `{pitch-accents}` | Auto-extracted from OALD/LDOCE if empty |
| `ExpressionAudio` | `{audio}` | Word audio |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | Example sentence; `<b>` words are highlighted automatically |
| `Glossary` | `{glossary}` | Dictionary definitions & custom notes |

> - Full field reference (20 / 12 fields), audio pill styling & CSS customization for `Hitsuji-JP` / `Hitsuji-EN`: [**Customization & Field Reference Guide**](docs/customization.en.md)
> - Complete guide, 10-field reference & AI card prompt for `Hitsuji-JP-Sentence`: [**Hitsuji-JP-Sentence Guide**](docs/sentence-guide.en.md)

---

## Companion Plugin: Hitsuji Auto Audio

Pair these templates with the standalone **Hitsuji Auto Audio** add-on (supports Edge TTS, local VOICEVOX, Google TTS, and custom HTTP / GPT-SoVITS endpoints) to automatically generate missing word or sentence audio.

### Recommended Rules

| Note Type | Source Field | Target Audio Field | Purpose |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | `Expression` | `ExpressionAudio` | Fallback TTS for cards missing word audio |
| **`Hitsuji-JP`** | `Sentence` | `SentenceAudio` | Full-sentence TTS playback |
| **`Hitsuji-EN`** | `Expression` | `ExpressionAudio` | Fallback TTS for cards missing word audio |
| **`Hitsuji-EN`** | `Sentence` | `SentenceAudio` | Full-sentence TTS playback |

- **Conservative Mode (default)**: Automatically skips target fields that already contain `[sound:...]`, so existing Yomitan dictionary audio is never overwritten.
- **Clear Pill Separation**: When both word and sentence audio exist, the header displays color-coded **`Word` / `Sent`** pills (**`词` / `句`** in `Hitsuji-JP`).

---

## Updating & v2.0.0 Upgrade Notice (Breaking Change)

> **Important (`v2.0.0`)**: Starting with `v2.0.0`, `Hitsuji-JP` and `Hitsuji-EN` remove the legacy 3-part cloze fields (`ClozePrefix` / `ClozeBody` / `ClozeSuffix`) and obsolete flags (`IsWordAndSentenceCard` / `IsClickCard`), and use **new isolated Note Type IDs**.
> - **Existing v1 users**: Rename your existing note types (e.g. `Hitsuji-JP-Legacy` / `Hitsuji-EN-Legacy`) before importing `v2.0.0` `Hitsuji-JP-EN.apkg`. Both versions will coexist cleanly without touching old cards.
> - **Legacy 3-part cloze users**: Download the frozen final archive **`Hitsuji-JP-EN-v1.0.1-legacy.apkg`** from Releases (includes the custom-note pagination fix; no further feature updates planned).

For future updates within the same major version, enable **"Update note types"** in Anki's import dialog to upgrade in place without creating duplicates.  
> **Tip**: Back up any custom CSS variables you edited at the top of `Styling` before updating, as importing resets default styles.

---

## Repository Structure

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
    │   ├── front.html
    │   ├── back.html
    │   └── styling.css
    ├── hitsuji-en/              # English Hitsuji-EN source files
    │   ├── front.html
    │   ├── back.html
    │   └── styling.css
    └── hitsuji-jp-sentence/     # Japanese Sentence Hitsuji-JP-Sentence source files
        ├── front.html
        ├── back.html
        └── styling.css
```

---

## Credits

- Original note type: [donkuri/lapis](https://github.com/donkuri/lapis) — Huge thanks to Ruri, kuri, itokatsu, and all contributors of Lapis for building such a solid foundation.

---

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**, inherited from `donkuri/lapis`. See [LICENSE](LICENSE) for details.
