<div align="center">

# Hitsuji

**Anki 日英双语学习卡片模板（`Hitsuji-JP` & `Hitsuji-EN`）**

![Anki](https://img.shields.io/badge/Anki-23.10%2B-2ea44f?style=flat)
[![License](https://img.shields.io/badge/license-GPLv3-blue?style=flat)](LICENSE)
[![Based on Lapis](https://img.shields.io/badge/based%20on-donkuri%2Flapis-6f42c1?style=flat)](https://github.com/donkuri/lapis)

<p>
  <a href="README.md">English</a> |
  <strong>简体中文</strong>
</p>

<p>
  <a href="https://github.com/UenoSheep/hitsuji/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20LATEST-Hitsuji--JP--EN.apkg-2ea44f?style=for-the-badge" alt="Download Latest" />
  </a>
</p>

</div>

---

一个基于 [donkuri/lapis](https://github.com/donkuri/lapis) 深度定制的 [Anki](https://apps.ankiweb.net/) 日语 / 英语学习卡片模板，包含 **`Hitsuji-JP`（日语版）** 与 **`Hitsuji-EN`（英语版）** 两套独立笔记类型。

> **声明**：本项目是基于 [donkuri/lapis](https://github.com/donkuri/lapis) 的第三方衍生模板。使用中遇到任何问题或有改进建议，请直接在本仓库提交 [Issue](https://github.com/UenoSheep/hitsuji/issues)，请勿向原版 Lapis 仓库反馈。

---

## 预览

| Hitsuji-JP（日语版） | Hitsuji-EN（英语版） |
| :---: | :---: |
| **正面**<br><img src="assets/jp-front.png" alt="Hitsuji-JP Front" /> | **正面**<br><img src="assets/en-front.png" alt="Hitsuji-EN Front" /> |
| **背面**<br><img src="assets/jp-back.jpg" alt="Hitsuji-JP Back" /> | **背面**<br><img src="assets/en-back.jpg" alt="Hitsuji-EN Back" /> |

---

## 核心特性 & 相对原版 Lapis 的主要改动

- **日英双套独立模板**：提供 `Hitsuji-JP`（日语，25 字段）与 `Hitsuji-EN`（英语，15 字段），与原版 `Lapis` 命名及内部 ID/变量完全隔离，可共存不冲突。
- **例句模糊遮罩 & NSFW 防社死**：支持 `"on"`（默认全部模糊）/ `"nsfw"`（仅带 `NSFW` 标签模糊）/ `"off"` 三种模式；电脑端悬停看清、单击锁定，手机端轻点切换；打 `NSFW` 标签时配图同步重度模糊。
- **自定义笔记自动分页**：在 `Glossary` 末尾追加个人笔记时自动拆分为独立页「自定义笔记」，支持 `< >` 按钮与键盘 `←` / `→` 方向键翻页，单独一行输入 `---`（或 `<hr>`）即可快速分多页。
- **英语 IPA 自动提取（`Hitsuji-EN`）**：`IPA` 字段可留空，模板会自动从 OALD 10 / LDOCE5++ 等词典释义中提取国际音标并显示在词头上方。
- **日语读音、声调与假名优化（`Hitsuji-JP`）**：自动从 `ExpressionFurigana`（支持 `<ruby>` 或 `音声[おんせい]` 格式）提取纯假名；支持 5 色声调绘制及例句假名悬停/常驻/关闭切换。
- **旧卡无损迁移兼容**：内置 `ClozePrefix` / `ClozeBody` / `ClozeSuffix` 三段式例句兜底拼接，方便从 `日本語::Yomichan-単語` 等旧模板迁移。
- **电脑端 & 手机端独立微调**：字体、字号、最大宽度、高亮配色、配图位置等所有常用开关集中在「样式（Styling）」顶部 `:root { ... }` 区域，修改即生效。

---

## 安装与使用

### 1. 下载并导入模板
1. 前往本仓库的 [Releases](https://github.com/UenoSheep/hitsuji/releases) 页面，下载最新版的 `Hitsuji-JP-EN.apkg`。
2. 在电脑版 Anki（建议 **23.10+** 版本）中双击或点击 `文件 -> 导入` 该文件。
3. 导入后会生成一个演示牌组 `Hitsuji 模板演示`，并自动添加 `Hitsuji-JP` 与 `Hitsuji-EN` 两个笔记类型（演示卡片可直接删除，笔记类型会保留）。

### 2. Yomitan 字段映射速查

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

> 完整的 25 个字段说明、旧模板迁移对照、字体/模糊遮罩/字号/高亮配色微调指南，请查看 [**微调与字段说明书**](docs/customization.md)。

---

## 更新模板

导入新版本 `Hitsuji-JP-EN.apkg` 时，在 Anki 导入界面勾选 **「更新笔记类型」** 即可原地升级且不产生重复模板。  
> **提示**：更新前请先备份你在 `样式 (Styling)` 顶部 `:root` 中自定义过的参数（如字体、字号、配色等），更新会将其恢复为默认值。

---

## 仓库目录结构

```text
hitsuji/
├── README.md                  # 英文说明（默认首页）
├── README.zh-CN.md            # 简体中文说明
├── LICENSE                    # GNU GPL-3.0 开源协议
├── .gitignore                 # Git 忽略规则
├── assets/                    # 预览截图目录
├── docs/
│   ├── customization.en.md    # 英文微调指南与全字段速查表
│   └── customization.md       # 中文微调指南与全字段速查表
└── src/
    ├── hitsuji-jp/            # 日语版 Hitsuji-JP 模板源码
    │   ├── front.html         # 正面模板 (Front Template)
    │   ├── back.html          # 背面模板 (Back Template)
    │   └── styling.css        # 样式表 (Styling)
    └── hitsuji-en/            # 英语版 Hitsuji-EN 模板源码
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
