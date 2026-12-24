# Hitsuji-JP-Sentence User Guide & AI Card Prompt

> [简体中文](sentence-guide.md) | **English**

Applies to: **`Hitsuji-JP-Sentence`** (Japanese sentences, collocations & spoken expressions)  
Download: [`Hitsuji-JP-Sentence.apkg` (Releases)](https://github.com/UenoSheep/hitsuji/releases/latest) | Source: [src/hitsuji-jp-sentence](../src/hitsuji-jp-sentence/)

---

## 1. Installation & Quick Start

1. Download **`Hitsuji-JP-Sentence.apkg`** from [Releases](https://github.com/UenoSheep/hitsuji/releases/latest) and double-click (or `File -> Import`) in Anki (**23.10+** recommended).
2. Importing creates a demo deck (`Hitsuji-JP-Sentence 模板演示`, containing 3 example cards) and adds the **`Hitsuji-JP-Sentence`** note type. You can delete the demo cards afterwards; the note type remains.
3. Select `Hitsuji-JP-Sentence` as the note type when adding new sentence / expression cards.

---

## 2. The 10 Fields (in Anki "Add" Dialog Order)

| # | Field | Purpose | Required |
| :---: | :--- | :--- | :---: |
| 1 | `Meaning` | Meaning / what you want to say (e.g. Chinese or English prompt) | Core |
| 2 | `Context` | Situation / tone tags (separate multiple with `、` `/` `,`, e.g. `Casual / Apology`) | Optional |
| 3 | `Hint` | Front-side cue (collapsed into a `💡` button by default; click to reveal when stuck) | Optional |
| 4 | `Expression` | Main Japanese sentence or phrase (supports `<b>` highlights & `漢字[かんじ]` furigana; **leave empty for compact direct-paste layout**) | Optional |
| 5 | `Note` | Detailed notes or AI explanations (auto-cleans pasted AI styles + auto-paginates by headings or `---`; navigate with `< >` or `←` `→`) | Optional |
| 6 | `Example` | Extra example sentence (useful when `Expression` holds only a short phrase/collocation) | Optional |
| 7 | `Audio` | Audio clip (shown only on the back to avoid front spoilers) | Optional |
| 8 | `Picture` | Image / screenshot (**shown on both front & back**; lightbox zoom + `NSFW` blur) | Optional |
| 9 | `Mode` | Card direction: **empty** = Meaning → JP (output practice); **`jp`** or **`1`** = JP → Meaning (recognition) | Optional |
| 10 | `Source` | Source / reference (collapsed at the bottom by default) | Optional |

### Three Recommended Workflows
- **Focused Card (Recommended)**: Fill `Meaning` + `Context` + (optional `Hint`) + `Expression` (1 key sentence you want to master) + `Note` (AI breakdown by register/nuance).
- **Quick Direct-Paste Card**: Fill `Meaning` (+ optional `Context`) and paste the full AI response straight into `Note`, leaving `Expression` blank — the back automatically switches to a compact header layout.
- **Recognition Card (JP → Meaning)**: Fill `Expression` (bold key collocations with `Ctrl+B`), `Meaning`, and `Note`, then put `jp` (or `1`) in `Mode`.

> **Furigana Tip**: When typing bracket furigana manually in `Expression` or `Example`, put a space before the kanji following Anki's convention (Anki strips the space on render), e.g., `ちょっと、そんなところで 何[なに]をするつもり？`. Plain Japanese without brackets works fine too.

---

## 3. Common CSS Customization Switches (Top `:root` in Styling)

Open `Browse -> Cards... -> Styling` and edit the quoted values at the top of `:root`:

| Variable | Default | Options & Description |
| :--- | :---: | :--- |
| `--default-mode` | `"cn"` | `"cn"` (Meaning on front) \| `"jp"` (Japanese on front) |
| `--back-furigana` | `"always"` | `"always"` (always show on back) \| `"hover"` \| `"off"` |
| `--front-furigana` | `"off"` | `"off"` (hide on front to avoid spoilers) \| `"hover"` \| `"always"` |
| `--auto-page-headings` | `"on"` | `"on"` (auto-split by AI headings / numbered sections and show title in bar) \| `"off"` (`---` / `<hr>` only) |
| `--clean-paste-styles` | `"on"` | `"on"` (strips pasted ChatGPT/Gemini background & muted text colors while keeping accent colors) \| `"off"` |
| `--note-furigana` | `"on"` | `"on"` (converts `漢字[かな]` inside `Note` into ruby furigana without breaking CN/EN brackets) \| `"off"` |
| `--note-entry-gap` | `"1.35em"` | Spacing between adjacent sentence + explanation entries inside `Note` |
| `--hint-collapsed` | `"on"` | `"on"` (collapsed button on front) \| `"off"` (expanded) |
| `--example-blur` | `"on"` | Front example blur in `jp` mode: `"on"` \| `"nsfw"` \| `"off"` |
| `--back-example-blur` | `"off"` | Back example blur: `"off"` \| `"on"` \| `"nsfw"` |
| `--main-picture-position` | `"right"` | Image position: `"right"` \| `"left"` |
| `--open-source` | `"off"` | Expand bottom `Source` by default: `"off"` \| `"on"` |

---

## 4. Recommended AI Prompt for Creating Cards

Set this prompt as your system instruction (or first message) in ChatGPT / Gemini / Claude. The generated `### 1.` / `### 2.` sections can be **pasted directly into `Note` for automatic pagination**, while section 1 summarizes `Context` / `Hint` / `Expression` for quick entry:

```text
You are a native Japanese teacher helping me turn everyday ideas into natural, idiomatic spoken and written Japanese for Anki flashcards.

Whenever I send a sentence or situation, reply strictly in this structure:

1. A compact card header with the single best core expression:
- Context: (2–4 words summarizing the situation/register, e.g., Casual / Workplace)
- Hint: (1 core keyword or grammar frame, e.g., ボーッとする)
- Expression: (the most natural high-frequency Japanese sentence; add Anki bracket furigana only for harder kanji, e.g., 意識[いしき]飛[と]んでた)

2. 2 to 4 register-based variations (max 4, e.g., Casual, Polite, Soft/Workplace, Situational):
- Start each variation with a numbered H3 heading like `### 1. Variation Name (Register / Situation)` so my Anki template auto-paginates them.
- Under each heading, provide 2–3 natural expressions native speakers actually say (in bold), including lively colloquial phrasing and practical follow-up lines where helpful. No stiff literal translations, no romaji.
- Right below each expression, add a concise `👉 Label:` explanation (1–2 sentences covering nuance, usage, grammar, or pitfalls).

Keep it natural, scannable, concise, and easy to memorize.
```

> **Tip**: Paste section 2 (from `### 1.` onward) directly into `Note` — `Hitsuji-JP-Sentence` automatically splits each numbered heading into its own page! To force a manual page break anywhere in `Note`, put `---` on its own line.
