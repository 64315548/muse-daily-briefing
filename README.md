# muse-daily-briefing · Muse 每日简报技能包

[中文](#中文) · [English](#english)

---

## 中文

把一套**作者每天真实在用**的简报系统开源出来：让 Muse 在固定时间自动采集、去重、排版、朗读，并把结果送进带日期的旁聊，你点开就能读、走路能听。

> 定位如实说明：这是作者自用系统的开源整理版，不是商业产品。没有编造的用户数和 star 数；它每天在作者自己的 Muse 里跑六期，代码与模板即来自这套真实运行的配置（已脱敏）。

### 解决什么问题

- 信息源太多、重复刷屏：同一条新闻在快讯和要闻里各讲一遍。
- AI 摘要贴在聊天里又长又难读，链接点开还变成下载文件。
- 走路、开车时没法盯屏幕，想听不想看。
- 每天的产出散落在聊天记录里，过几天找不回来。

### 四种简报（栏目可增删）

| 栏目 | 节奏 | 内容分工 |
| --- | --- | --- |
| 中文快讯 | 早 / 午 / 晚三期 | 只做国际财经科技；影响用红色标注；底部附「重点名词解读」 |
| 每日要闻 | 每天一期，带期号 | 以国内政策、民生、国内金融为主；五类颜色卡片：事件事实 / 深度解析 / 术语速查 / 原文来源 |
| GitHub 热门榜 | 每天一期 | 总榜 + 本地相关榜（按对你自己项目的直接帮助排序）；每项写清「重点」和「影响」 |
| 投资通识 | 每天三课 | 讲义式 HTML（导语 / 机制 / 数字 / 坑 / 自测），原文只在文末对照，不抄不翻 |

栏目之间有明确分工与去重规则：午/晚报写之前先读当日要闻，要闻写之前先读当日快讯早报，已报事件没有新角度就不重复选入。

### 交付形式

1. **HTML 小部件**：每期一份自包含 HTML（内联 CSS），在聊天里以小部件形式点开即读，不下载、不跳转。
2. **语音版**：每期附一段 4–8 分钟中文朗读（讲重点，不念全文），另有每天一条合并语音总简报，汇总当天四种简报，7–10 分钟。
3. **带日期旁聊**：每天新建一个带日期的旁聊（如「中文快讯 · 12月14日」），摘要 + 小部件 + 语音都在里面；固定总目录旁聊只留一句话指针。
4. **本地存档**：HTML 与 MP3 同步存到你指定的目录，按项目分文件夹，方便回查。

### 安装

把本仓库链接发给你的 Muse，说一句：

> 把这个仓库装成技能，并按 README 帮我把每日简报定时任务建起来。

Muse 会读取 `SKILL.md`，把技能装进 `~/workspace/custom-skills/`，并按你的确认创建定时任务。手动安装则把 `SKILL.md` 与 `templates/` 复制到 `~/workspace/custom-skills/muse-daily-briefing/`。

### 配置项

安装时 Muse 会逐项和你确认，之后随时可改：

- **时间**：每期简报的发送时刻（默认参考：快讯 08:07 / 13:18 / 19:44，要闻 08:32，热榜 09:31，投资通识 10:16，合并语音 10:45）。
- **栏目**：启用哪几种简报、每种的选题分工与来源。
- **声音**：朗读声音（先试听再选），以及每期语音时长。
- **存档目录**：HTML / MP3 存到哪里；目录不可用时如实汇报，不静默改存别处。

### 效果示例

不用安装就能先看版式：[templates/flash-news.html](templates/flash-news.html)（快讯版：今日要点、红色影响标注、重点名词解读）与 [templates/daily-news.html](templates/daily-news.html)（要闻版：五类颜色卡片）内含标注「示例」的虚构条目，下载后用浏览器打开即可预览。真实运行时，每期内容由 Muse 采集核实后填入同一版式。

### 目录结构

```
├── SKILL.md                  # Muse 技能说明（触发场景/工作流程/关键坑）
├── skill.yaml                # 技能元数据（名称/版本/许可证/入口）
├── templates/
│   ├── flash-news.html       # 快讯版 HTML 模板（含示例条目，打开可预览）
│   └── daily-news.html       # 要闻版 HTML 模板（含示例条目，打开可预览）
├── examples/
│   └── sample-digest.md      # 旁聊摘要示例（脱敏）
├── CHANGELOG.md              # 版本记录
├── CHANGELOG.md              # release history
└── LICENSE                   # MIT
```

### License

MIT，见 [LICENSE](LICENSE)。

---

## English

An open-source release of a briefing system the author **actually runs every day**: Muse collects, deduplicates, typesets, and narrates on a schedule, delivering each edition into a dated side chat you can open and read — or listen to while walking.

> Honest positioning: this is the author's own system, cleaned up and open-sourced. No invented user or star counts. It runs six editions a day in the author's own Muse; the code and templates come from that live configuration (personal data removed).

### Problems it solves

- Too many sources, too much duplication: the same story retold in flash news and in the daily digest.
- AI summaries pasted into chat are long and hard to read; links open as file downloads.
- You can't stare at a screen while walking or driving — you want audio.
- Daily output gets buried in chat history and can't be found later.

### Four briefings (add or remove columns freely)

| Column | Cadence | Editorial split |
| --- | --- | --- |
| Chinese flash news | Morning / midday / evening | International finance & tech only; impact highlighted in red; glossary of key terms at the bottom |
| Daily digest | Once a day, numbered | Domestic policy, livelihood, and domestic finance first; five colour-coded card categories: facts / analysis / term notes / sources |
| GitHub hot list | Once a day | Overall chart + locally-relevant chart (ranked by direct usefulness to your own projects); every entry covers "what it is" and "why it matters" |
| Investing basics | Three lessons a day | Lecture-style HTML (intro / mechanism / numbers / pitfalls / self-test); original text linked at the end only, never copied or translated |

Columns have explicit division-of-labour and dedup rules: midday/evening flash reads that day's digest before writing; the digest reads that morning's flash; an already-covered event is only re-selected with a genuinely new angle.

### Delivery

1. **HTML widget**: one self-contained HTML file per edition (inline CSS), opened in-chat as a widget — no download, no redirect.
2. **Voice edition**: a 4–8 minute spoken-Chinese narration per edition (highlights, not the full text), plus one combined morning voice briefing merging that day's four columns, 7–10 minutes.
3. **Dated side chats**: a new dated chat per day (e.g. "中文快讯 · 12月14日") holding the digest, widget, and voice note; fixed hub chats keep only a one-line pointer.
4. **Local archive**: HTML and MP3 saved to a directory you choose, one folder per column.

### Install

Send this repository link to your Muse and say:

> Install this repo as a skill and set up the daily briefing schedules per the README.

Muse reads `SKILL.md`, installs the skill into `~/workspace/custom-skills/`, and creates the scheduled jobs after your confirmation. Manual install: copy `SKILL.md` and `templates/` into `~/workspace/custom-skills/muse-daily-briefing/`.

### Configuration

Muse confirms each item with you at install time; all can be changed later:

- **Times**: send time per edition (defaults: flash 08:07 / 13:18 / 19:44, digest 08:32, hot list 09:31, investing 10:16, combined voice 10:45).
- **Columns**: which briefings to enable, and each one's editorial split and sources.
- **Voice**: narration voice (audition first), and per-edition length.
- **Archive directory**: where HTML / MP3 are saved; if unavailable, the run reports it honestly instead of silently writing elsewhere.

### Preview

See the layout before installing: [templates/flash-news.html](templates/flash-news.html) (flash edition: today's highlights, red impact notes, glossary) and [templates/daily-news.html](templates/daily-news.html) (digest edition: five colour-coded card categories) contain fictional entries marked "示例" (example) — download and open in a browser. In real runs, Muse fills the same layout with collected, verified content.

### Layout

```
├── SKILL.md                  # Muse skill spec (triggers / workflow / pitfalls)
├── skill.yaml                # skill metadata (name / version / license / entry)
├── templates/
│   ├── flash-news.html       # flash-news HTML template (example entries, open to preview)
│   └── daily-news.html       # daily-digest HTML template (example entries, open to preview)
├── examples/
│   └── sample-digest.md      # side-chat digest example (sanitized)
├── CHANGELOG.md              # 版本记录
├── CHANGELOG.md              # release history
└── LICENSE                   # MIT
```

### License

MIT. See [LICENSE](LICENSE).
