<div align="center">

# Hitsuji

**Anki 日英双语学习卡片模板套件（`Hitsuji-JP` · `Hitsuji-EN` · `Hitsuji-JP-Sentence`）**

![Anki](https://img.shields.io/badge/Anki-23.10%2B-2ea44f?style=flat)
[![License](https://img.shields.io/badge/license-GPLv3-blue?style=flat)](LICENSE)
[![Based on Lapis](https://img.shields.io/badge/based%20on-donkuri%2Flapis-6f42c1?style=flat)](https://github.com/donkuri/lapis)

<p>
  <a href="README.md">English</a> |
  <strong>简体中文</strong>
</p>

<p>
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="下载 Hitsuji-JP-EN v2.0.0" />
  </a>
  &nbsp;
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--Sentence.apkg-0969da?style=for-the-badge" alt="下载 Hitsuji-JP-Sentence" />
  </a>
</p>

</div>

---

一个基于 [donkuri/lapis](https://github.com/donkuri/lapis) 深度定制的 [Anki](https://apps.ankiweb.net/) 日语 / 英语学习卡片模板套件，包含 **3 套独立笔记类型**：

| 笔记类型 | 安装包（点击直下） | 适用场景 | 文档 |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | 日语单词挖卡（20 字段，适配 Yomitan 单字段 `Sentence`） | [微调与字段说明书](docs/customization.md) |
| **`Hitsuji-EN`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | 英语单词挖卡（12 字段，自动提取 IPA 音标） | [微调与字段说明书](docs/customization.md) |
| **`Hitsuji-JP-Sentence`** | [`Hitsuji-JP-Sentence.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg) | 日语句子 / 固定搭配 / 口语表达（10 字段，适配 AI 制卡） | [句子模板指南 & AI Prompt](docs/sentence-guide.md) |

> **声明**：本项目是基于 [donkuri/lapis](https://github.com/donkuri/lapis) 的第三方衍生模板。使用中遇到任何问题或有改进建议，请直接在本仓库提交 [Issue](https://github.com/UenoSheep/hitsuji/issues)，请勿向原版 Lapis 仓库反馈。

---

## 预览

### 单词挖卡套件（`Hitsuji-JP` & `Hitsuji-EN`）

| Hitsuji-JP（日语版） | Hitsuji-EN（英语版） |
| :---: | :---: |
| **正面**<br><img src="assets/jp-front.png" alt="Hitsuji-JP Front" /> | **正面**<br><img src="assets/en-front.png" alt="Hitsuji-EN Front" /> |
| **背面**<br><img src="assets/jp-back.jpg" alt="Hitsuji-JP Back" /> | **背面**<br><img src="assets/en-back.jpg" alt="Hitsuji-EN Back" /> |

### 日语句子 / 口语表达模板（`Hitsuji-JP-Sentence`）

| Hitsuji-JP-Sentence（日语句子 / 口语版） |
| :---: |
| **正面**<br><img src="assets/sentence-front.png" alt="Hitsuji-JP-Sentence Front" /> |
| **背面**<br><img src="assets/sentence-back.png" alt="Hitsuji-JP-Sentence Back" /> |

---

## 核心特性 & 相对原版 Lapis 的主要改动

### 单词挖卡套件（`Hitsuji-JP` & `Hitsuji-EN`）
- **日英双套独立模板**：与原版 `Lapis` 命名、内部 ID、CSS 选择器（`#hitsuji`）及全局变量完全隔离，可共存不冲突。
- **例句模糊遮罩 & NSFW 防社死**：支持 `"on"`（默认全部模糊）/ `"nsfw"`（仅带 `NSFW` 标签模糊）/ `"off"` 三种模式；电脑端悬停看清、单击锁定，手机端轻点切换；打 `NSFW` 标签时配图同步重度模糊。
- **自定义笔记自动分页**：在 `Glossary` 末尾追加个人笔记时自动拆分为独立页「自定义笔记」，支持 `< >` 按钮与键盘 `←` / `→` 方向键翻页，单独一行输入 `---`（或 `<hr>`）即可快速分多页。
- **英语 IPA 自动提取（`Hitsuji-EN`）**：`IPA` 字段可留空，模板会自动从 OALD 10 / LDOCE5++ 等词典释义中提取国际音标并显示在词头上方。
- **日语读音、声调与假名优化（`Hitsuji-JP`）**：自动从 `ExpressionFurigana`（支持 `<ruby>` 或 `音声[おんせい]` 格式）提取纯假名；支持 5 色声调绘制及例句假名悬停/常驻/关闭切换。
- **双音频小胶囊区分（`词` / `句` · `Word` / `Sent`）**：`ExpressionAudio` 与 `SentenceAudio` 同时存在时，以不同配色的小胶囊按键并排显示，一眼分清单词发音与例句朗读；无音频字段自动隐藏。
- **精简单字段 `Sentence` 架构（v2.0.0）**：移除早期 Yomichan 三段式兼容字段（`ClozePrefix` / `ClozeBody` / `ClozeSuffix`）及废弃的正面开关（`IsWordAndSentenceCard` / `IsClickCard`），全面适配现代 Yomitan；同时保留隐藏的 `Frequency` 与 `FreqSort` 便于词频留档与排序。

### 日语句子 / 口语表达模板（`Hitsuji-JP-Sentence`）
- **10 字段极简录入**：`Meaning` / `Context` / `Hint` / `Expression` / `Note` / `Example` / `Audio` / `Picture` / `Mode` / `Source`，轻松手录或配合 AI 批量制卡。
- **单卡双模式**：默认中→日（正面中文练说得出）；在 `Mode` 填 `jp` 或 `1` 即可切换为日→中（正面日语练看懂）。
- **懒人直贴紧凑布局**：`Expression` 留空并把整段 AI 回答贴进 `Note`，背面自动切换为紧凑标题布局。
- **AI 粘贴样式净化 & 自动分页**：自动清理从 ChatGPT / Gemini 复制带来的背景色与灰白文字色，自动转换 `Note` 区 `漢字[かな]` 振假名，并支持按 AI 编号小标题（`### 1. ...`）或 `---` 自动分页。
- **提示折叠与配图灯箱**：正面 `Hint` 默认折叠为点击按钮防剧透；`Picture` 正反面均展示，支持点击放大灯箱与 `NSFW` 模糊。

---

## 安装与使用

### 1. 下载并导入模板
1. 前往本仓库的 [Releases](https://github.com/UenoSheep/hitsuji/releases) 页面，按需下载安装包：
   - **`Hitsuji-JP-EN.apkg`** — 安装 `Hitsuji-JP` 与 `Hitsuji-EN`
   - **`Hitsuji-JP-Sentence.apkg`** — 安装 `Hitsuji-JP-Sentence`（含 3 张典型演示卡）
2. 在电脑版 Anki（建议 **23.10+** 版本）中双击或点击 `文件 -> 导入` 即可。
3. 导入后的演示牌组可直接删除，笔记类型会自动保留。

### 2. Yomitan 字段映射速查（`Hitsuji-JP` & `Hitsuji-EN`）

#### 日语挖卡（`Hitsuji-JP`）

| 字段名 (Field) | Yomitan 映射值 | 说明 |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | 单词本体（核心必填） |
| `ExpressionFurigana` | `{furigana}` 或 `{furigana-plain}` | 带假名单词，自动提取纯假名 |
| `ExpressionReading` | `{reading}` | 纯假名读音（留空则自动提取） |
| `ExpressionAudio` | `{audio}` | 单词发音 |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | 完整例句，加粗词自动高亮 |
| `PitchPosition` | `{pitch-accent-positions}` | 声调位置（支持数字或画线 HTML） |
| `Glossary` | `{glossary}` | 词典释义与自定义笔记 |

#### 英语挖卡（`Hitsuji-EN`）

| 字段名 (Field) | Yomitan 映射值 | 说明 |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | 英文单词/词组（核心必填） |
| `IPA` | 留空（自动提取）或 `{pitch-accents}` | 国际音标，留空自动从 OALD/LDOCE 提取 |
| `ExpressionAudio` | `{audio}` | 单词发音 |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | 完整例句，加粗词自动高亮 |
| `Glossary` | `{glossary}` | 词典释义与自定义笔记 |

> - `Hitsuji-JP` / `Hitsuji-EN` 完整字段说明（20 / 12 字段）、音频胶囊与 CSS 参数微调：[**微调与字段说明书**](docs/customization.md)
> - `Hitsuji-JP-Sentence` 10 字段用法、CSS 开关与专属 AI 制卡 Prompt：[**句子模板指南 & AI Prompt**](docs/sentence-guide.md)

---

## 配套插件：Hitsuji Auto Audio（自动语音朗读）

可搭配独立的 Anki 插件 **Hitsuji Auto Audio**（支持 Edge TTS / 本地 VOICEVOX / Google TTS / 自定义 HTTP 与 GPT-SoVITS）为漏掉发音的卡片或例句自动补全朗读音频。

### 推荐规则配置

| 笔记类型 | 来源字段 | 目标音频字段 | 用途说明 |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | `Expression` | `ExpressionAudio` | 为漏掉单词发音的卡片兜底补音 |
| **`Hitsuji-JP`** | `Sentence` | `SentenceAudio` | 为例句生成整句朗读音频 |
| **`Hitsuji-EN`** | `Expression` | `ExpressionAudio` | 为漏掉单词发音的卡片兜底补音 |
| **`Hitsuji-EN`** | `Sentence` | `SentenceAudio` | 为例句生成整句朗读音频 |

- **默认保守模式（不覆盖已有发音）**：插件会自动跳过目标字段已包含 `[sound:...]` 的卡片，保护你原有的 Yomitan 词典发音。
- **双键清晰区分**：当卡片同时拥有 `ExpressionAudio` 与 `SentenceAudio` 时，顶部会并排显示 **`词` / `句`**（英文版 **`Word` / `Sent`**）两种配色的紧凑小胶囊播放键。

---

## 更新模板 & v2.0.0 升级说明（Breaking Change）

> **重要说明（v2.0.0）**：`Hitsuji-JP` / `Hitsuji-EN` 自 `v2.0.0` 起移除了三段式旧字段（`ClozePrefix` / `ClozeBody` / `ClozeSuffix`）以及废弃的 `IsWordAndSentenceCard` / `IsClickCard`，并启用了**全新的独立笔记类型 ID**。
> - **正在使用 v1 旧模板的老用户**：可先在 Anki 中将原有模板改名封存（例如改为 `Hitsuji-JP-Legacy` / `Hitsuji-EN-Legacy`），再导入 `v2.0.0` 的 `Hitsuji-JP-EN.apkg` 与旧模板安全共存、互不冲突且不丢失老卡数据。
> - **仍需三段式旧字段的用户**：请前往 Releases 下载最终归档版 **`Hitsuji-JP-EN-v1.0.1-legacy.apkg`**（已同步修复自定义笔记分页问题，该分支冻结归档不再继续更新）。

导入同世代的后续 `.apkg` 更新包时，在 Anki 导入界面勾选 **「更新笔记类型」** 即可原地升级且不产生重复模板。  
> **提示**：原地更新前请先备份你在 `样式 (Styling)` 顶部 `:root` 中自定义过的参数（如字体、字号、配色等），更新会将其恢复为默认值。

---

## 仓库目录结构

```text
hitsuji/
├── README.md                    # 英文说明（默认首页）
├── README.zh-CN.md              # 简体中文说明
├── LICENSE                      # GNU GPL-3.0 开源协议
├── .gitignore                   # Git 忽略规则
├── assets/                      # 预览截图目录
├── docs/
│   ├── customization.en.md      # 英文微调指南与全字段速查表（单词模板）
│   ├── customization.md         # 中文微调指南与全字段速查表（单词模板）
│   ├── sentence-guide.en.md     # 英文使用指南与 AI Prompt（句子模板）
│   └── sentence-guide.md        # 中文使用指南与 AI Prompt（句子模板）
└── src/
    ├── hitsuji-jp/              # 日语版 Hitsuji-JP 模板源码
    │   ├── front.html
    │   ├── back.html
    │   └── styling.css
    ├── hitsuji-en/              # 英语版 Hitsuji-EN 模板源码
    │   ├── front.html
    │   ├── back.html
    │   └── styling.css
    └── hitsuji-jp-sentence/     # 日语句子版 Hitsuji-JP-Sentence 模板源码
        ├── front.html
        ├── back.html
        └── styling.css
```

---

## 致谢

- 原版模板：[donkuri/lapis](https://github.com/donkuri/lapis) — 感谢 Ruri、kuri、itokatsu 及所有原项目贡献者打造的优秀 Anki 模板基础。

---

## 开源协议

本项目沿用原项目的 **GNU General Public License v3.0 (GPL-3.0)** 开源协议，详见 [LICENSE](LICENSE)。
