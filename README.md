# muse-daily-briefing

[English](README.md) · [简体中文](README.zh-CN.md)

An open-source release of a briefing system the author **actually runs every day**: Muse collects, deduplicates, typesets, and narrates on a schedule, delivering each edition into a dated side chat you can open and read — or listen to while walking.

> Honest positioning: this is the author's own system, cleaned up and open-sourced. No invented user or star counts. It runs six editions a day in the author's own Muse; the code and templates come from that live configuration (personal data removed).

## Problems it solves

- Too many sources, too much duplication: the same story retold in flash news and in the daily digest.
- AI summaries pasted into chat are long and hard to read; links open as file downloads.
- You can't stare at a screen while walking or driving — you want audio.
- Daily output gets buried in chat history and can't be found later.

## Four briefings (add or remove columns freely)

| Column | Cadence | Editorial split |
| --- | --- | --- |
| Chinese flash news | Morning / midday / evening | International finance & tech only; impact highlighted in red; glossary of key terms at the bottom |
| Daily digest | Once a day, numbered | Domestic policy, livelihood, and domestic finance first; five colour-coded card categories: facts / analysis / term notes / sources |
| GitHub hot list | Once a day | Overall chart + locally-relevant chart (ranked by direct usefulness to your own projects); every entry covers "what it is" and "why it matters" |
| Investing basics | Three lessons a day | Lecture-style HTML (intro / mechanism / numbers / pitfalls / self-test); original text linked at the end only, never copied or translated |

Columns have explicit division-of-labour and dedup rules: midday/evening flash reads that day's digest before writing; the digest reads that morning's flash; an already-covered event is only re-selected with a genuinely new angle.

## Delivery

1. **HTML widget**: one self-contained HTML file per edition (inline CSS), opened in-chat as a widget — no download, no redirect.
2. **Voice edition**: a 4–8 minute spoken-Chinese narration per edition (highlights, not the full text), plus one combined morning voice briefing merging that day's four columns, 7–10 minutes.
3. **Dated side chats**: a new dated chat per day (e.g. "中文快讯 · 12月14日") holding the digest, widget, and voice note; fixed hub chats keep only a one-line pointer.
4. **Local archive**: HTML and MP3 saved to a directory you choose, one folder per column.

## Install

Send this repository link to your Muse and say:

> Install this repo as a skill and set up the daily briefing schedules per the README.

Muse reads `SKILL.md`, installs the skill into `~/workspace/custom-skills/`, and creates the scheduled jobs after your confirmation. Manual install: copy `SKILL.md` and `templates/` into `~/workspace/custom-skills/muse-daily-briefing/`.

## Configuration

Muse confirms each item with you at install time; all can be changed later:

- **Times**: send time per edition (defaults: flash 08:07 / 13:18 / 19:44, digest 08:32, hot list 09:31, investing 10:16, combined voice 10:45).
- **Columns**: which briefings to enable, and each one's editorial split and sources.
- **Voice**: narration voice (audition first), and per-edition length.
- **Archive directory**: where HTML / MP3 are saved; if unavailable, the run reports it honestly instead of silently writing elsewhere.

## Preview

See the layout before installing: [templates/flash-news.html](templates/flash-news.html) (flash edition: today's highlights, red impact notes, glossary) and [templates/daily-news.html](templates/daily-news.html) (digest edition: five colour-coded card categories) contain fictional entries marked "示例" (example) — download and open in a browser. In real runs, Muse fills the same layout with collected, verified content.

## Layout

```
├── README.md                 # English README (default)
├── README.zh-CN.md           # 简体中文 README
├── SKILL.md                  # Muse skill spec (triggers / workflow / pitfalls)
├── skill.yaml                # skill metadata (name / version / license / entry)
├── templates/
│   ├── flash-news.html       # flash-news HTML template (example entries, open to preview)
│   └── daily-news.html       # daily-digest HTML template (example entries, open to preview)
├── examples/
│   └── sample-digest.md      # side-chat digest example (sanitized)
├── CHANGELOG.md              # release history
└── LICENSE                   # MIT
```

## License

MIT. See [LICENSE](LICENSE).
