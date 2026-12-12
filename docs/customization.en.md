# Hitsuji-JP & Hitsuji-EN Customization & Field Reference

> [简体中文](customization.md) | **English**

Applies to: **`Hitsuji-JP` (Japanese)** & **`Hitsuji-EN` (English)**  
Covers font setup, sentence blur & NSFW mode, desktop/mobile sizing, highlight colors, legacy migration, and full field reference.

---

## Where to Edit Settings

1. Open Anki on desktop → click **Browse** (shortcut `B`).
2. Select any `Hitsuji-JP` or `Hitsuji-EN` card → click **Cards...**.
3. Switch to the **Styling** tab. All common switches live inside the `:root { ... }` block at the top of the file. Click **Save** when done (changes sync automatically to mobile).

---

## 1. Font Setup

Find `--font-main` right below the first `:root { ... }` block in **Styling**:

```css
:root {
  /* Hitsuji-JP default: clean modern Japanese sans-serif */
  --font-main: "Hiragino Kaku Gothic ProN", "Yu Gothic UI", "Meiryo",
    "BIZ UDPGothic", "Noto Sans JP", "PingFang SC", "Microsoft YaHei", sans-serif;
}
```

The browser walks the font list from left to right and picks the first installed font. Wrap multi-word font names in double quotes `""`, separate with commas, and keep the trailing semicolon `;`.

- **Japanese Mincho / Serif**:
  ```css
  --font-main: "Yu Mincho", "Hiragino Mincho ProN", "Noto Serif JP", serif;
  ```
- **Japanese Gothic / Windows Clean Sans**:
  ```css
  --font-main: "BIZ UDPGothic", "Meiryo", "Microsoft YaHei", sans-serif;
  ```
- **English Modern Sans (Inter / Segoe UI)**:
  ```css
  --font-main: "Inter", "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
  ```
- **English Serif (Book / Dictionary feel)**:
  ```css
  --font-main: "Georgia", "Times New Roman", "Songti SC", serif;
  ```

> **Cross-device custom font tip**:
> 1. Rename your font file with a leading underscore (e.g. `_MyFont.woff2` so Anki won't delete it when checking unused media) and place it in Anki's `collection.media` folder.
> 2. Append `@font-face { font-family: "MyCustomFont"; src: url("_MyFont.woff2"); }` to the bottom of **Styling**, then prepend `"MyCustomFont"` to `--font-main`.

---

## 2. Sentence Blur & NSFW Mode

Located near the top of **Styling**:

```css
/* Sentence blur: "on" (blur all) | "nsfw" (NSFW tag only) | "off" (disabled) */
--sentence-blur: "on";
--sentence-blur-radius: 7px;
```

| Value | Behavior | Best For |
| :--- | :--- | :--- |
| `"on"` | Blurs sentences on both front and back by default | Preventing awkward public views & forcing word-only recall first |
| `"nsfw"` | Blurs only cards tagged with `NSFW` | Hiding sensitive cards while keeping regular sentences clear |
| `"off"` | Never blurs sentences | Private review environments |

- **Blur strength (`--sentence-blur-radius`)**: Recommended `4px` – `12px` (`5px` light, `7px` default, `11px` heavy).
- **Reveal controls**: Hover on desktop to peek, click to toggle lock; tap on mobile to toggle.
- **`NSFW` tag**: Add `NSFW` (case-insensitive) to a card's tags to also apply heavy blur to its images (hover/tap to reveal).

---

## 3. Font Sizes (Independent Desktop & Mobile)

Desktop variables start with `--pc-` and mobile variables start with `--mobile-`:

| Desktop / Mobile Variable | Element | Default | Recommended Range |
| :--- | :--- | :--- | :--- |
| `--pc-front-vocab-size` / `--mobile-front-vocab-size` | Front headword | `54px` / `40px` | `44–72px` / `34–48px` |
| `--pc-back-vocab-size` / `--mobile-back-vocab-size` | Back headword | `46px` / `34px` | `38–60px` / `28–42px` |
| `--pc-front-sentence-size` / `--mobile-front-sentence-size` | Front sentence | `23px` / `19px` | `19–28px` / `16–22px` |
| `--pc-back-sentence-size` / `--mobile-back-sentence-size` | Back sentence | `21px` / `18px` | `18–26px` / `16–21px` |
| `--pc-info-font-size` / `--mobile-info-font-size` | Furigana / IPA above word | `18px` / `16px` | `15–22px` / `14–18px` |
| `--pc-main-def-size` / `--mobile-main-def-size` | Dictionary body text | `17px` / `16px` | `15–21px` / `14–18px` |

---

## 4. Width, Highlight Colors, Furigana & Image Position

### Card Width
```css
--max-width: 1200px;    /* Upper pixel limit; use 100% or 1600px for ultrawide */
--viewport-width: 96%;  /* Percentage of window width */
```

### Recommended Dark Mode Highlight Presets

| Style | Background `--dark-mode-highlight-bg` | Foreground `--dark-mode-highlight-fg` |
| :--- | :--- | :--- |
| Soft Ice Blue (default) | `rgba(56, 189, 248, 0.18)` | `#7dd3fc` |
| Warm Amber Gold | `rgba(251, 191, 36, 0.18)` | `#fcd34d` |
| Mint Green | `rgba(52, 211, 153, 0.18)` | `#6ee7b7` |
| Soft Lavender | `rgba(192, 132, 252, 0.20)` | `#d8b4fe` |

### Japanese-Specific Options

| Variable | Values & Behavior |
| :--- | :--- |
| `--sentence-furigana` | `"hover"` (default, show on hover) \| `"always"` \| `"off"` |
| `--main-picture-position` | `"right"` (default) \| `"left"` |
| Pitch colors (dark mode) | `--dark-mode-heiban`, `--dark-mode-atamadaka`, `--dark-mode-nakadaka`, `--dark-mode-odaka`, `--dark-mode-kifuku` |

---

## 5. Multi-Page Custom Notes & Legacy Migration

- **Multi-page custom notes**: Appending notes at the bottom of `Glossary` automatically creates a separate "Custom Notes" page (switchable with `< >` or `←` / `→`). Put `---` (or `<hr>`) on its own line to split into additional pages.
- **Migrating from legacy Yomichan templates** (e.g. `日本語::Yomichan-単語` → `Hitsuji-JP`):
  - `expression` → `Expression`
  - `furigana` → `ExpressionFurigana`
  - `audio` → `ExpressionAudio`
  - `glossary-brief` → `Glossary`
  - `pitch-accents` → `PitchPosition`
  - `cloze-prefix / body / suffix` → `ClozePrefix / ClozeBody / ClozeSuffix`

---

## 6. Complete Field Reference

### Word, Reading / IPA & Audio

| Field | Role | Description |
| :--- | :--- | :--- |
| `Expression` | Core (required) | Headword shown large on front and back (e.g. `羊`, `sheep`). |
| `ExpressionFurigana` | JP common | Furigana-annotated word (`<ruby>` HTML or `音声[おんせい]`). Plain kana is extracted automatically. |
| `ExpressionReading` | JP optional | Plain kana reading. Overrides extracted furigana when filled. |
| `IPA` | EN only | English IPA (e.g. `/ʃiːp/`). Leave empty to auto-extract from OALD 10 / LDOCE5++. |
| `ExpressionAudio` | Common | Word audio (`[sound:...]`), renders play button beside reading/IPA. |

### Sentence & Legacy Cloze Fields

| Field | Role | Description |
| :--- | :--- | :--- |
| `Sentence` | Preferred | Full example sentence (blurred by default). Wrap target word in `<b>...</b>` to highlight. |
| `SentenceFurigana` | JP optional | Furigana-annotated sentence; shown on back with hover furigana by default. |
| `SentenceAudio` | Optional | Sentence audio clip; adds a second play button next to word audio. |
| `ClozePrefix` / `ClozeBody` / `ClozeSuffix` | Legacy | Three-part sentence fallback used automatically when `Sentence` is empty. |

### Definitions, Notes & Images

| Field | Role | Description |
| :--- | :--- | :--- |
| `Glossary` | Core | Main dictionary area with auto pagination `(1/N)` and custom note splitting (`---`). |
| `MainDefinition` | Optional | Pinned first-page definition; duplicate dictionary names are automatically deduplicated from `Glossary`. |
| `SelectionText` | Optional | Highlighted selection mined from Yomitan popup; shown first when populated. |
| `Picture` | Recommended | Header image beside the headword; click for lightbox zoom; blurred on `NSFW` tag. |
| `DefinitionPicture` | Optional | Inline floated image inside the definition area; click to zoom. |

### Pitch, Hints, Source & Card-Type Switches

| Field | Role | Description |
| :--- | :--- | :--- |
| `PitchPosition` | JP common | Pitch accent number (`0`/`1`/`2`) or Yomitan pitch HTML for pitch graph & headword/target coloring. |
| `PitchCategories` | JP optional | Pitch category (e.g. `heiban` / `kifuku`); inferred automatically if left blank. |
| `Hint` | Optional | Small cue displayed under the sentence on the front side. |
| `MiscInfo` | Optional | Source / extra notes collapsed under `▶ Source` at the bottom of the back side. |
| `IsSentenceCard` / `IsAudioCard` | Card mode | Put any text in `IsSentenceCard` for sentence-only front; in `IsAudioCard` for listening card (`[...]`). |
| `IsWordAndSentenceCard` / `IsClickCard` / `Frequency` / `FreqSort` | Leave empty | Kept for compatibility with original Lapis fields; unused by default. |
