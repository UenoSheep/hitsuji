# Hitsuji-JP & Hitsuji-EN 模板微调与字段说明书

> **简体中文** | [English](customization.en.md)

适用模板：**`Hitsuji-JP`（日语）** / **`Hitsuji-EN`（英语）**  
涵盖字体设置、例句模糊遮罩、字号配色、旧模板迁移及全字段含义速查。

---

## 第一步：去哪里改参数？

1. 打开电脑版 Anki → 顶部点击 **「浏览」**（快捷键 `B`）。
2. 选中任意一张 `Hitsuji-JP` 或 `Hitsuji-EN` 的卡片 → 点击右侧的 **「卡片...」** 按钮。
3. 切换到左侧 **「样式」（Styling）** 标签页，所有常用开关都集中在顶部的 `:root { ... }` 区域，改完直接点右下角 **「保存」** 即可（手机同步后自动生效）。

---

## 1. 字体设置

在「样式」中往下找到紧跟在第一个 `:root { ... }` 下方的 `--font-main`：

```css
:root {
  /* 日语版（Hitsuji-JP）默认：现代清爽日文无衬线体 */
  --font-main: "Hiragino Kaku Gothic ProN", "Yu Gothic UI", "Meiryo",
    "BIZ UDPGothic", "Noto Sans JP", "PingFang SC", "Microsoft YaHei", sans-serif;
}
```

**修改规则**：浏览器会从左到右依次寻找系统已安装的字体，找到第一个就会使用。含空格的字体名用英文双引号 `""` 包起来，多个字体之间用英文逗号分隔，行尾保留分号 `;`。

- **日语明朝衬线体（书卷质感）**：
  ```css
  --font-main: "Yu Mincho", "Hiragino Mincho ProN", "Noto Serif JP", serif;
  ```
- **日语黑体 / 微软雅黑优先**：
  ```css
  --font-main: "BIZ UDPGothic", "Meiryo", "Microsoft YaHei", sans-serif;
  ```
- **英语现代无衬线（Inter / Segoe UI）**：
  ```css
  --font-main: "Inter", "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
  ```
- **英语衬线体（纸质词典质感）**：
  ```css
  --font-main: "Georgia", "Times New Roman", "Songti SC", serif;
  ```

> **进阶技巧（电脑 + 手机统一自定义字体）**：
> 1. 将下载的字体文件改名为下划线开头，例如 `_MyFont.woff2`（下划线开头可防止 Anki 清理未引用媒体时误删），复制到 Anki 媒体文件夹（Windows 默认路径 `%APPDATA%\Anki2\你的用户名\collection.media\`）。
> 2. 在「样式」最底部粘贴 `@font-face { font-family: "MyCustomFont"; src: url("_MyFont.woff2"); }`，再把 `"MyCustomFont"` 写到 `--font-main` 最前面。

---

## 2. 例句模糊遮罩 & NSFW 防社死

代码位于「样式」顶部：

```css
/* 例句模糊遮罩："on"（全部默认模糊）| "nsfw"（仅带 NSFW 标签模糊）| "off"（关闭） */
--sentence-blur: "on";
--sentence-blur-radius: 7px;
```

### 三种遮罩模式对照（只改引号内的英文）

| 参数写法 | 实际效果 | 适用场景 |
| :--- | :--- | :--- |
| `--sentence-blur: "on";` | 所有卡片正背面的例句默认全部模糊（默认） | 既防 NSFW 社死，又强迫自己正面先纯靠单词回忆 |
| `--sentence-blur: "nsfw";` | 只有打了 `NSFW` 标签的卡片例句才模糊 | 只遮住少数敏感词/例句，普通卡直接显示 |
| `--sentence-blur: "off";` | 完全关闭例句模糊，始终清晰显示 | 纯个人私密环境 |

- **模糊强度（`--sentence-blur-radius`）**：建议范围 `4px` ～ `12px`（`5px` 轻度磨砂、`7px` 推荐默认、`11px` 重度打码）。
- **临时看清**：电脑端鼠标悬停自动清晰、单击锁定清晰/恢复打码；手机端轻点例句即可切换。
- **NSFW 标签**：编辑卡片时在底部标签栏输入 `NSFW`（不区分大小写），配图也会同步触发重度模糊，悬停或点击即可查看。

---

## 3. 字体大小微调（电脑端 & 手机端独立控制）

电脑端变量以 `--pc-` 开头，手机端以 `--mobile-` 开头，互不影响：

| 电脑端变量 / 手机端变量 | 控制区域 | 默认值 | 推荐范围 |
| :--- | :--- | :--- | :--- |
| `--pc-front-vocab-size` / `--mobile-front-vocab-size` | 正面大号单词 | 电脑 `54px` / 手机 `40px` | 电脑 `44~72px` / 手机 `34~48px` |
| `--pc-back-vocab-size` / `--mobile-back-vocab-size` | 背面顶部单词 | 电脑 `46px` / 手机 `34px` | 电脑 `38~60px` / 手机 `28~42px` |
| `--pc-front-sentence-size` / `--mobile-front-sentence-size` | 正面例句 | 电脑 `23px` / 手机 `19px` | 电脑 `19~28px` / 手机 `16~22px` |
| `--pc-back-sentence-size` / `--mobile-back-sentence-size` | 背面例句 | 电脑 `21px` / 手机 `18px` | 电脑 `18~26px` / 手机 `16~21px` |
| `--pc-info-font-size` / `--mobile-info-font-size` | 上方假名/音标 | 电脑 `18px` / 手机 `16px` | 电脑 `15~22px` / 手机 `14~18px` |
| `--pc-main-def-size` / `--mobile-main-def-size` | 下方词典释义正文 | 电脑 `17px` / 手机 `16px` | 电脑 `15~21px` / 手机 `14~18px` |

---

## 4. 宽度、高亮配色、假名显示与配图位置

### 卡片整体宽度
```css
--max-width: 1200px;    /* 最大像素上限；超宽屏可改为 100% 或 1600px */
--viewport-width: 96%;  /* 占窗口宽度的百分比 */
```

### 暗色模式例句目标词高亮配色推荐

| 配色风格 | 高亮底色 `--dark-mode-highlight-bg` | 高亮文字色 `--dark-mode-highlight-fg` |
| :--- | :--- | :--- |
| 柔和冰蓝（默认） | `rgba(56, 189, 248, 0.18)` | `#7dd3fc` |
| 暖琥珀金 | `rgba(251, 191, 36, 0.18)` | `#fcd34d` |
| 护眼薄荷绿 | `rgba(52, 211, 153, 0.18)` | `#6ee7b7` |
| 柔和薰衣草紫 | `rgba(192, 132, 252, 0.20)` | `#d8b4fe` |

### 日语专属开关

| 参数名 | 可选值与效果 |
| :--- | :--- |
| `--sentence-furigana` | `"hover"`（默认，悬停汉字显示假名）｜ `"always"`（始终显示）｜ `"off"`（隐藏） |
| `--main-picture-position` | `"right"`（默认，配图在词头右侧）｜ `"left"`（配图在左侧） |
| 日语音调 5 色（暗色） | `--dark-mode-heiban`（平板）、`--dark-mode-atamadaka`（头高）、`--dark-mode-nakadaka`（中高）、`--dark-mode-odaka`（尾高）、`--dark-mode-kifuku`（起伏） |

---

## 5. 自定义笔记分页、音频胶囊微调 & 配套插件

- **自定义笔记自动分页**：在 `Glossary` 末尾回车添加笔记，会自动拆分为独立页「自定义笔记」（支持 `< >` 和 `←` / `→` 切换）；已内置单遍判定修复，覆盖旧 `JMdict` 项粘贴带子列表的长笔记也不会被错误拆页。需要多页笔记时，在笔记中单独一行输入 `---`（或插入 `<hr>` 分割线）即可一键分页。
- **单字段 `Sentence` 与旧版归档**：`v2.0.0` 起已移除旧 Yomichan 三段式字段（`ClozePrefix` / `ClozeBody` / `ClozeSuffix`）并启用独立新模板 ID。新制卡直接在 Yomitan 将 `Sentence` 映射为 `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` 即可；仍在用三段式旧卡的用户可将旧模板改名封存，或下载最终归档版 **`Hitsuji-JP-EN-v1.0.1-legacy.apkg`**。

### 音频小胶囊配色微调（`词` / `句` · `Word` / `Sent`）

当 `ExpressionAudio` 和 `SentenceAudio` 同时有内容时，顶部会并排显示紧凑小胶囊按键（`Hitsuji-JP` 为 `词` / `句`，`Hitsuji-EN` 为 `Word` / `Sent`）。如需自定义配色，可在「样式」的 `.card.nightMode`（暗色）或 `.card:not(.nightMode)`（浅色）下调整：

```css
/* 单词发音胶囊 */
--audio-word-bg: rgba(255, 255, 255, 0.08);
--audio-word-bg-hover: rgba(255, 255, 255, 0.15);
--audio-word-border: rgba(255, 255, 255, 0.14);
--audio-word-fg: rgba(236, 238, 242, 0.90);

/* 例句朗读胶囊 */
--audio-sentence-bg: rgba(56, 189, 248, 0.14);
--audio-sentence-bg-hover: rgba(56, 189, 248, 0.24);
--audio-sentence-border: rgba(125, 211, 252, 0.32);
--audio-sentence-fg: #7dd3fc;
```

### 搭配 Hitsuji Auto Audio 插件推荐规则

| 笔记类型 | 来源字段 | 目标音频字段 | 说明 |
| :--- | :--- | :--- | :--- |
| `Hitsuji-JP` | `Expression` | `ExpressionAudio` | 漏掉单词发音时自动兜底补音 |
| `Hitsuji-JP` | `Sentence` | `SentenceAudio` | 为例句生成整句朗读音频 |
| `Hitsuji-EN` | `Expression` | `ExpressionAudio` | 漏掉单词发音时自动兜底补音 |
| `Hitsuji-EN` | `Sentence` | `SentenceAudio` | 为例句生成整句朗读音频 |

> 开启插件默认的**保守模式**时，已有 `[sound:...]`（如 Yomitan 词典原声）的字段会被自动跳过，不会覆盖。

---

## 6. 全部字段含义与用法速查表（`Hitsuji-JP` 20 字段 / `Hitsuji-EN` 12 字段）

### 一、单词、读音 / 音标与发音

| 字段名 | 定位 | 含义与用法说明 |
| :--- | :--- | :--- |
| `Expression` | 核心必填 | 单词本体。正/背面居中大号显示，如 `平気`、`repository`。 |
| `ExpressionFurigana` | 日语常用 | 带假名标注的单词（支持 `<ruby>音声<rt>おんせい</rt></ruby>` 或 `音声[おんせい]`），模板自动提取纯假名显示在单词上方。 |
| `ExpressionReading` | 日语可选 | 纯假名读音，如 `おんせい`。填写则优先用于上方读音与声调绘制；留空自动从 `ExpressionFurigana` 提取。 |
| `IPA` | 仅英语版 | 英语国际音标，如 `/rɪˈpɒzətəri/`。可留空，模板自动从 OALD 10 / LDOCE5++ 词典提取并显示在单词上方。 |
| `ExpressionAudio` | 常用音频 | 单词发音（如 `[sound:xxx.ogg]`），背面显示为 `词` / `Word` 小胶囊播放键。 |

### 二、例句与例句音频

| 字段名 | 定位 | 含义与用法说明 |
| :--- | :--- | :--- |
| `Sentence` | 例句首选 | 完整例句（Yomitan 映射 `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}`），正/背面显示在单词下方并默认模糊遮罩，`<b>` 目标词自动高亮。 |
| `SentenceFurigana` | 日语可选 | 带假名注音的例句。背面优先展示此字段，默认鼠标悬停汉字时显示假名。 |
| `SentenceAudio` | 按需填写 | 整句例句发音（如影视切片或 TTS 朗读），背面并排显示为 `句` / `Sent` 高亮小胶囊播放键。 |

### 三、词典释义、笔记与配图

| 字段名 | 定位 | 含义与用法说明 |
| :--- | :--- | :--- |
| `Glossary` | 核心释义 | 主词典区域。放 Yomitan 导出的多本词典，按条自动分页 `(1/N)`；末尾笔记自动拆为独立页，支持 `---` 分多页。 |
| `MainDefinition` | 按需填写 | 置顶主释义（如手写精简释义或首选词典），排在翻页第 1 页；同名单词词典不会在 `Glossary` 重复出现。 |
| `SelectionText` | 按需填写 | 划词摘录释义。Yomitan 查词拖选文字再挖卡时填入这里，有内容时自动排在最前面优先显示。 |
| `Picture` | 配图推荐 | 词头配图（番剧截图、场景图），背面显示在词头右侧，点击可放大灯箱查看；打 `NSFW` 标签自动重度模糊。 |
| `DefinitionPicture` | 按需填写 | 释义区小插图，靠右浮动显示在词典正文内部，同样支持点击放大。 |

### 四、声调、提示、来源、词频留档与特殊卡型开关（仅 `Hitsuji-JP`，除 `Hint` / `MiscInfo` 外）

| 字段名 | 定位 | 含义与用法说明 |
| :--- | :--- | :--- |
| `PitchPosition` | 日语常用 | 声调位置。填数字（`0`/`1`/`2`）或 Yomitan 画线 HTML 均可，自动画音调线并给词头/例句目标词上色。 |
| `PitchCategories` | 日语可选 | 声调类型标记（如 `heiban` / `kifuku`），辅助区分动词/形容词起伏型；留空自动推断。 |
| `Hint` | 按需填写 | 正面记忆提示，以小字显示在正面例句下方。 |
| `MiscInfo` | 按需填写 | 来源 / 补充备忘。背面底部默认折叠为 `▶ Source`，点开查看。 |
| `IsSentenceCard` / `IsAudioCard` | 卡型开关 | 切换正面形态（平时留空）。`IsSentenceCard` 填任意字符 → 正面只看句子；`IsAudioCard` 填任意字符 → 听力卡（目标词遮成 `[...]`）。 |
| `Frequency` | 隐藏保留 | 保留 Yomitan 导出的词频信息，卡片右上角保持隐藏不占位，界面更清爽。 |
| `FreqSort` | 隐藏保留 | 纯数字词频排序辅助字段，不会显示在卡片上，方便在 Anki「浏览」界面按词频从小到大排序并重排新卡顺序（Reposition）。 |
