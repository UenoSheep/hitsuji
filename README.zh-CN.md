# Hitsuji

<p align="center">
  <img src="https://img.shields.io/badge/Anki-23.10%2B-4a90e2?style=for-the-badge" alt="Anki 23.10+" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-2e6ce6?style=for-the-badge" alt="GPLv3 License" /></a>
  <a href="https://github.com/donkuri/lapis"><img src="https://img.shields.io/badge/Based%20on-donkuri%2Flapis-6f42c1?style=for-the-badge" alt="Based on Lapis" /></a>
  <a href="https://ankiweb.net/shared/info/712284107"><img src="https://img.shields.io/badge/Auto%20Audio-712284107-2ea44f?style=for-the-badge&logo=anki&logoColor=white" alt="Hitsuji Auto Audio 712284107" /></a>
</p>

<p align="center">
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg"><img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="下载 Hitsuji-JP-EN v2.0.0" /></a>
  &nbsp;
  <a href="https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg"><img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-Hitsuji--JP--Sentence.apkg-0969da?style=for-the-badge" alt="下载 Hitsuji-JP-Sentence" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> ｜ <strong>简体中文</strong>
</p>

## 前言

一套基于 [donkuri/lapis](https://github.com/donkuri/lapis) 定制的 Anki 日语 / 英语卡片模板，把单词挖卡和日常句子表达拆成 **3 套独立笔记类型**，装上就能直接用，也方便按自己的习惯微调：

| 笔记类型 | 安装包 | 适合场景 | 详细文档 |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | 日语单词挖卡（20 字段，单字段 `Sentence`） | [微调与字段说明书](docs/customization.md) |
| **`Hitsuji-EN`** | [`Hitsuji-JP-EN.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v2.0.0/Hitsuji-JP-EN.apkg) | 英语单词挖卡（12 字段，自动提取 IPA 音标） | [微调与字段说明书](docs/customization.md) |
| **`Hitsuji-JP-Sentence`** | [`Hitsuji-JP-Sentence.apkg`](https://github.com/UenoSheep/hitsuji/releases/download/v1.1.0/Hitsuji-JP-Sentence.apkg) | 日语句子 / 固定搭配 / 口语表达（10 字段，AI 制卡友好） | [句子模板指南 & AI Prompt](docs/sentence-guide.md) |

> [!NOTE]
> 本项目是基于 [donkuri/lapis](https://github.com/donkuri/lapis) 的第三方衍生模板。使用中遇到问题或有改进建议，请直接在本仓库提交 [Issue](https://github.com/UenoSheep/hitsuji/issues)，不要去打扰原版 Lapis 仓库。

## 目录

- [前言](#前言)
- [效果预览](#效果预览)
- [功能亮点](#功能亮点)
- [安装与配置](#安装与配置)
- [配套插件 Hitsuji Auto Audio](#配套插件-hitsuji-auto-audio)
- [更新与版本迁移](#更新与版本迁移)
- [常见问题](#常见问题)
- [仓库结构与致谢](#仓库结构与致谢)
- [开源协议](#开源协议)

## 效果预览

### 单词挖卡套件（`Hitsuji-JP` & `Hitsuji-EN`）

| Hitsuji-JP（日语版） | Hitsuji-EN（英语版） |
| :---: | :---: |
| **正面**<br><img src="assets/jp-front.png" alt="Hitsuji-JP Front" /> | **正面**<br><img src="assets/en-front.png" alt="Hitsuji-EN Front" /> |
| **背面**<br><img src="assets/jp-back.jpg" alt="Hitsuji-JP Back" /> | **背面**<br><img src="assets/en-back.jpg" alt="Hitsuji-EN Back" /> |

### 日语句子 / 口语表达（`Hitsuji-JP-Sentence`）

| Hitsuji-JP-Sentence |
| :---: |
| **正面**<br><img src="assets/sentence-front.png" alt="Hitsuji-JP-Sentence Front" /> |
| **背面**<br><img src="assets/sentence-back.png" alt="Hitsuji-JP-Sentence Back" /> |

## 功能亮点

### 单词挖卡（`Hitsuji-JP` & `Hitsuji-EN`）

- **日英完全独立**：拥有独立笔记类型 ID、CSS 选择器（`#hitsuji`）和 JS 变量，可以和原版 `Lapis` 同时安装不冲突。
- **例句模糊与防社死遮罩**：支持 `"on"`（默认全模糊）/ `"nsfw"`（仅打 `NSFW` 标签时模糊）/ `"off"`。电脑悬停看清、单击锁定，手机轻点切换；`NSFW` 配图同步重度模糊。
- **词典与个人笔记自动分页**：在 `Glossary` 末尾追加笔记会自动拆成独立页，用 `< >` 或键盘 `←` / `→` 翻页；单独一行写 `---` 还能继续分页。
- **读音、声调与音标省心处理**：`Hitsuji-EN` 在 `IPA` 留空时自动从 OALD 10 / LDOCE5++ 提取音标；`Hitsuji-JP` 自动从 `ExpressionFurigana` 提取纯假名，支持 5 色声调绘制和例句假名悬停/常驻/隐藏。
- **双音频小胶囊区分（`词` / `句` · `Word` / `Sent`）**：`ExpressionAudio` 与 `SentenceAudio` 并排时用不同配色的小胶囊展示，一眼分清单词和例句；空位自动隐藏。
- **精简到现代单字段 `Sentence`（v2.0.0）**：移除了旧版 Yomichan 三段式字段（`ClozePrefix` / `ClozeBody` / `ClozeSuffix`）和废弃正面开关，保留隐藏的 `Frequency` / `FreqSort` 方便浏览器按词频排序。

### 日语句子 / 口语表达（`Hitsuji-JP-Sentence`）

- **10 字段极简录入**：`Meaning` / `Context` / `Hint` / `Expression` / `Note` / `Example` / `Audio` / `Picture` / `Mode` / `Source`，手打或配合 AI 制卡都很顺手。
- **单卡双模式**：默认中→日（正面中文练说得出）；`Mode` 填 `jp` 或 `1` 切成日→中（正面日语练看懂）。
- **AI 粘贴样式净化 & 自动分页**：`Expression` 留空、整段 AI 回答贴进 `Note` 自动切为紧凑布局；自动清理 ChatGPT / Gemini 复制带来的背景色与灰白字色，转换 `漢字[かな]` 振假名，并按 `### 1. ...` 或 `---` 自动分页。
- **提示折叠与灯箱放大**：正面 `Hint` 默认折叠防剧透；`Picture` 正反面都显示，点击放大灯箱并支持 `NSFW` 模糊。

## 安装与配置

> [!IMPORTANT]
> 建议使用电脑版 **Anki 23.10+**。导入后附带的演示牌组可以直接删除，笔记类型会保留下来。

1. 从上方按钮或 [Releases](https://github.com/UenoSheep/hitsuji/releases) 下载需要的安装包：`Hitsuji-JP-EN.apkg` 或 `Hitsuji-JP-Sentence.apkg`。
2. 双击 `.apkg` 文件（或在 Anki 点 `文件 → 导入`）完成安装。
3. 在 Yomitan 中按下方表格配置字段映射即可开始挖卡。

### Yomitan 字段映射速查

#### 日语挖卡（`Hitsuji-JP`）

| 字段名 | Yomitan 映射值 | 说明 |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | 单词本体（必填） |
| `ExpressionFurigana` | `{furigana}` 或 `{furigana-plain}` | 带假名单词，自动提取纯假名 |
| `ExpressionReading` | `{reading}` | 纯假名读音（留空则自动提取） |
| `ExpressionAudio` | `{audio}` | 单词发音 |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | 完整例句，加粗词自动高亮 |
| `PitchPosition` | `{pitch-accent-positions}` | 声调位置（支持数字或画线 HTML） |
| `Glossary` | `{glossary}` | 词典释义与自定义笔记 |

#### 英语挖卡（`Hitsuji-EN`）

| 字段名 | Yomitan 映射值 | 说明 |
| :--- | :--- | :--- |
| `Expression` | `{expression}` | 英文单词/词组（必填） |
| `IPA` | *留空（自动提取）* 或 `{pitch-accents}` | 留空自动从 OALD / LDOCE 提取音标 |
| `ExpressionAudio` | `{audio}` | 单词发音 |
| `Sentence` | `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` | 完整例句，加粗词自动高亮 |
| `Glossary` | `{glossary}` | 词典释义与自定义笔记 |

> [!TIP]
> 完整字段与 CSS 参数微调见 [微调与字段说明书](docs/customization.md)；句子模板用法与配套 AI 制卡 Prompt 见 [句子模板指南 & AI Prompt](docs/sentence-guide.md)。

## 配套插件 Hitsuji Auto Audio

如果例句或手打卡片没有声音，可以搭配我的独立插件 **Hitsuji Auto Audio**（免费免 Key 的 **Edge TTS**、本地离线日语 **VOICEVOX**、Google TTS 备用、以及自定义 HTTP / GPT-SoVITS 接口）：

- **AnkiWeb 在线安装**：`工具 → 插件 → 获取插件...`，输入代码 **`712284107`**（[插件主页](https://ankiweb.net/shared/info/712284107)）
- **GitHub 源码与说明**：[UenoSheep/hitsuji-auto-audio](https://github.com/UenoSheep/hitsuji-auto-audio)

装好插件后打开 **`工具 → Hitsuji Auto Audio 设置... → 模板规则`**，点击右下角 **「一键添加预设」** 即可自动导入下方全部规则：

| 笔记类型 | 来源字段 | 目标音频字段 | 引擎 / 声线 |
| :--- | :--- | :--- | :--- |
| **`Hitsuji-JP-Sentence`** | `Expression` | `Audio` | *（继承默认）* |
| **`Hitsuji-JP`** | `Expression` | `ExpressionAudio` | *（继承默认）* |
| **`Hitsuji-JP`** | `SentenceFurigana \| Sentence` | `SentenceAudio` | *（继承默认）* |
| **`Hitsuji-EN`** | `Expression` | `ExpressionAudio` | `edge` / `en-US-AriaNeural` |
| **`Hitsuji-EN`** | `Sentence` | `SentenceAudio` | `edge` / `en-US-AriaNeural` |

默认开启**保守模式**，不会覆盖 Yomitan 已抓到的 `[sound:...]` 词典原声；`Hitsuji-EN` 会自动锁定 Edge 美音，哪怕全局用着日语 VOICEVOX 也不会读偏。

## 更新与版本迁移

> [!IMPORTANT]
> **v2.0.0 破坏性变更（Breaking Change）**：`Hitsuji-JP` / `Hitsuji-EN` 移除了早期 Yomichan 三段式字段（`ClozePrefix` / `ClozeBody` / `ClozeSuffix`）和废弃开关（`IsWordAndSentenceCard` / `IsClickCard`），并启用了**全新的独立笔记类型 ID**。
> - **正在用 v1 旧模板的老用户**：可先在 Anki 中将旧模板改名封存（如 `Hitsuji-JP-Legacy` / `Hitsuji-EN-Legacy`），再导入 `v2.0.0` 安装包实现新旧共存、零数据风险。
> - **仍需三段式旧字段的用户**：可参考 [Releases 中的 `v1.0.1-legacy`](https://github.com/UenoSheep/hitsuji/releases/tag/v1.0.1-legacy)（该分支已冻结归档，不再继续更新）。

> [!TIP]
> 同世代后续 `.apkg` 更新时，在 Anki 导入界面勾选「更新笔记类型」即可原地升级。更新前记得先备份你在 `样式 (Styling)` 顶部 `:root` 自定义过的参数。

## 常见问题

<details>
<summary>导入后生成的演示牌组可以删吗？</summary>

可以。演示牌组只是方便你看效果，删掉里面的卡片不会影响已经安装好的笔记类型。

</details>

<details>
<summary>会和原版 Lapis 模板冲突吗？</summary>

不会。`Hitsuji` 系列使用独立的笔记类型 ID、CSS 选择器（`#hitsuji`）和 JS 全局变量，可以与原版 `Lapis` 和平共存。

</details>

<details>
<summary>我以前用 Yomichan 做的三段式旧卡怎么办？</summary>

最稳妥的做法是把旧模板改名封存（如 `Hitsuji-JP-Legacy`），老卡留在旧模板里继续复习，新挖的卡用新版 `Hitsuji-JP`（v2.0.0 单字段 `Sentence`）。如果你想把老卡彻底迁入新版，也可以先用脚本把 `ClozePrefix + <b>ClozeBody</b> + ClozeSuffix` 合并写进 `Sentence` 再切换笔记类型。

</details>

<details>
<summary>为什么原地更新后我调过的字体或配色变回默认了？</summary>

Anki 原地更新笔记类型时会用安装包里的 `Styling` 覆盖本地样式。更新前把 `样式 (Styling)` 顶部 `:root { ... }` 里的自定义数值复制留个底，更新完贴回去即可。

</details>

## 仓库结构与致谢

<details>
<summary>展开查看仓库目录结构</summary>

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
    ├── hitsuji-en/              # 英语版 Hitsuji-EN 模板源码
    └── hitsuji-jp-sentence/     # 日语句子版 Hitsuji-JP-Sentence 模板源码
```

</details>

- 原版模板：[donkuri/lapis](https://github.com/donkuri/lapis) — 感谢 Ruri、kuri、itokatsu 及所有原项目贡献者打造的优秀基础。
- 配套自动配音插件：[UenoSheep/hitsuji-auto-audio](https://github.com/UenoSheep/hitsuji-auto-audio)（AnkiWeb：`712284107`）。

## 开源协议

本项目沿用原项目的 **GNU General Public License v3.0 (GPL-3.0)** 开源协议，详见 [LICENSE](LICENSE)。
