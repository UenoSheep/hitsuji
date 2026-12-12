<div align="center">

# Hitsuji

**A Customized Japanese & English Anki Note Type Suite (`Hitsuji-JP` & `Hitsuji-EN`)**

![Anki](https://img.shields.io/badge/Anki-23.10%2B-2ea44f?style=flat)
[![License](https://img.shields.io/badge/license-GPLv3-blue?style=flat)](LICENSE)
[![Based on Lapis](https://img.shields.io/badge/based%20on-donkuri%2Flapis-6f42c1?style=flat)](https://github.com/donkuri/lapis)

<p>
  <strong>English</strong> |
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="https://github.com/UenoSheep/hitsuji/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20LATEST-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="Download Latest" />
  </a>
</p>

</div>

---

**Hitsuji** (Japanese for *sheep*) is a customized [Anki](https://apps.ankiweb.net/) note type suite modified from [donkuri/lapis](https://github.com/donkuri/lapis), providing two standalone note types: **`Hitsuji-JP`** (Japanese) and **`Hitsuji-EN`** (English).

> **Notice**: This is a third-party derivative of [donkuri/lapis](https://github.com/donkuri/lapis). If you encounter any issues or have suggestions, please open an [Issue](https://github.com/UenoSheep/hitsuji/issues) in this repository rather than reporting them to the original Lapis repository.

---

## Preview

| Hitsuji-JP (Japanese) | Hitsuji-EN (English) |
| :---: | :---: |
| **Front**<br><img src="assets/jp-front.png" alt="Hitsuji-JP Front" /> | **Front**<br><img src="assets/en-front.png" alt="Hitsuji-EN Front" /> |
| **Back**<br><img src="assets/jp-back.jpg" alt="Hitsuji-JP Back" /> | **Back**<br><img src="assets/en-back.jpg" alt="Hitsuji-EN Back" /> |

---

## Key Features & Changes from Original Lapis

- **Standalone JP & EN Note Types**: Includes `Hitsuji-JP` (25 fields) and `Hitsuji-EN` (15 fields) with isolated note type IDs, CSS selectors (`#hitsuji`), and JS globals so it coexists cleanly with original `Lapis`.
- **Sentence Blur & NSFW Protection**: Three blur modes (`"on"` blur all by default, `"nsfw"` blur only `NSFW`-tagged cards, `"off"` disable). Hover to peek or click to toggle on desktop; tap to toggle on mobile. Images on `NSFW`-tagged cards are heavily blurred as well.
- **Auto-Paginated Custom Notes**: Notes appended at the end of `Glossary` are automatically split into a dedicated custom note page, navigable via `< >` buttons or `←` / `→` arrow keys. Put `---` (or `<hr>`) on its own line to split custom notes into multiple pages.
- **Auto IPA Extraction (`Hitsuji-EN`)**: Leave the `IPA` field empty and the template will automatically extract phonetic transcriptions from OALD 10 / LDOCE5++ dictionary entries and display them above the headword.
- **Enhanced Furigana & Pitch Accent (`Hitsuji-JP`)**: Automatically extracts clean kana from `ExpressionFurigana` (supports both `<ruby>` HTML and `音声[おんせい]` bracket syntax); supports 5-color pitch accent rendering and `hover` / `always` / `off` sentence furigana modes.
- **Lossless Legacy Migration**: Built-in `ClozePrefix` / `ClozeBody` / `ClozeSuffix` fallback fields automatically assemble highlighted sentences when `Sentence` is empty, making migration from older Yomichan templates effortless.
- **Independent Desktop & Mobile Customization**: All common settings (fonts, font sizes, max width, highlight colors, blur radius, image position) are organized at the top of `Styling` inside `:root { ... }`.

---

## Installation & Usage

### 1. Download & Import
1. Download the latest `Hitsuji-JP-EN.apkg` from the [Releases](https://github.com/UenoSheep/hitsuji/releases) page.
2. Double-click the file or open `File -> Import` in Anki (**23.10+** recommended).
3. Importing creates a demo deck (`Hitsuji 模板演示`) and installs both `Hitsuji-JP` and `Hitsuji-EN` note types (you may delete the demo deck afterwards; the note types will remain).

### 2. Yomitan Field Mapping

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

> For the complete 25-field reference, legacy deck migration, and full CSS customization options (fonts, blur mask, font sizes, highlight themes), see the [**Customization & Field Reference Guide**](docs/customization.en.md).

---

## Updating

When importing a newer `Hitsuji-JP-EN.apkg`, enable **"Update note types"** in Anki's import dialog to upgrade in place without creating duplicates.  
> **Tip**: Back up any custom CSS variables you edited at the top of `Styling` before updating, as importing resets default styles.

---

## Repository Structure

```text
hitsuji/
├── README.md                  # English README (default)
├── README.zh-CN.md            # Simplified Chinese README
├── LICENSE                    # GNU GPL-3.0 License
├── .gitignore                 # Git ignore rules
├── assets/                    # Preview screenshots
├── docs/
│   ├── customization.en.md    # English customization & field guide
│   └── customization.md       # Chinese customization & field guide
└── src/
    ├── hitsuji-jp/            # Japanese Hitsuji-JP source files
    │   ├── front.html         # Front Template
    │   ├── back.html          # Back Template
    │   └── styling.css        # Styling
    └── hitsuji-en/            # English Hitsuji-EN source files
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
