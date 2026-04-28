---
name: travel-slides
description: Create HTML travel itinerary presentations. Generates polished single-file slide decks for trip planning — daily itineraries, food highlights, packing lists, and (for international trips) destination overviews, visa/currency info, and local tips. Ask domestic vs international first, as it fundamentally changes the slide structure.
---

# Travel Slides

Generate qteqpid-themed, zero-dependency HTML travel itinerary presentations. Same design system as qteqpid Slides — Plus Jakarta Sans, Rausch red (#ff375c), zero-dependency single HTML files — with travel-specific content structure.

**Supporting files** (in the same directory as this SKILL.md):
| File | Purpose | When to Read |
|------|---------|--------------|
| [html-template.md](html-template.md) | HTML boilerplate, all slide CSS, JS, navigation, editing, and HTML patterns | Phase 3 (generation) |
| [qteqpid-viewport-base.css](qteqpid-viewport-base.css) | Mandatory responsive CSS to inline verbatim | Phase 3 (generation) |
| [animation-patterns.md](animation-patterns.md) | `.reveal` / `.reveal-scale` CSS and stagger patterns | Phase 3 (generation) |
| [scripts/export-pdf.sh](scripts/export-pdf.sh) | Export slides to PDF via Playwright | Phase 4 (if requested) |

---

## Phase 1: Content Intake

Ask questions **one at a time** using the `AskUserQuestion` tool for every question that has fixed options. Wait for the user's answer before asking the next question.

**Question 1 — 旅行类型** *(KEY QUESTION — determines the entire structure)*
Use `AskUserQuestion` with options:
- 国内游
- 出国游

**Question 2 — 目的地**
Ask as plain text (free-form input, no fixed options): "目的地是哪里？（城市 / 地区 / 国家）"

**Question 3 — 行程天数**
Ask as plain text (free-form input): "行程几天？"

**Question 4 — 内容来源**
Use `AskUserQuestion` with options:
- 只有目的地，帮我生成（Recommended）
- 一次性提供：我把内容直接发给你
- 引导式收集：逐天逐项填写

Then branch based on the answer:

### Branch A — 只有目的地，帮我生成
Skip to Question 5. Generate all content automatically in Phase 3.

### Branch B — 一次性提供
Ask: "请把行程内容发给我吧，任意格式都行（流水账、备忘录等）"
Wait for the user to paste. Then proceed to Question 5.

### Branch C — 引导式收集
Collect content day by day, in order. For each day X (from Day 1 to the last day):

1. Announce: "**第 X 天（M月D日）**"
2. Ask each of the following fields as **plain-text messages**, one at a time:
   - "景点 / 活动安排？（输入内容，或回复「跳过」/「帮我推荐」）"
   - "餐饮安排？（输入内容，或回复「跳过」/「帮我推荐」）"
   - "住宿？（输入内容，或回复「跳过」/「帮我推荐」）"
   - "其他备注？（输入内容，或回复「跳过」/「帮我推荐」）\n帮我推荐时，可补充：门票预约提示、交通出行建议、景点开放时间等实用信息。"

   Treat reply of "跳过"（or "skip", "无", blank-equivalent short words）as skip.
   Treat reply of "帮我推荐" as auto-generate for that field. For 其他备注, auto-generate should include: ticket booking tips, transport suggestions, opening hours for the day's attractions.

3. After all 4 fields for Day X are collected (or skipped), move on to Day X+1.
4. After all days are collected, proceed to Question 5.

**Question 5 — 主题**
Use `AskUserQuestion` with options:
- Light — 白色背景，红色点缀（Recommended）
- Dark — 暖色深色背景

**Question 6 — 浏览器内编辑**
Use `AskUserQuestion` with options:
- 开启编辑模式（Recommended）
- 不需要

> After collecting all answers (including content), proceed to Phase 2 without asking further questions.

---

## Phase 2: Slide Architecture

The slide structure depends on the answer to Question 1.

### 国内游 Structure

| # | Slide | Class | Content |
|---|-------|-------|---------|
| 1 | 封面 | `cover` | 目的地名称 + 旅行日期/天数 |
| 2 | 行程总览 | `timeline-slide` | 3–5 天行程时间轴，每天1句话概括 |
| 3–N | 每日行程 | `chapter` + `content` (×天数) | Chapter: Day X 标题；Content: 当天景点/活动清单（4–6 项） |
| N+1 | 美食专题 | `sub-chapter` + `list-slide` / `content` | Sub-chapter 分隔；list: 推荐餐厅/特色菜（3–5 项） |
| N+2 | 行李清单 | `table-slide` | 2列表格：物品分类 + 具体清单（max 6 rows visible） |
| N+3 | 结束页 | `cover` | 一句话收尾祝语 |

> Days with many stops: split into two `content` slides rather than exceeding 6 items.

### 出国游 Structure

| # | Slide | Class | Content |
|---|-------|-------|---------|
| 1 | 封面 | `cover` | 目的地名称 + 旅行日期/天数 |
| 2 | 行程总览 | `timeline-slide` | 3–5 天行程时间轴，每天1句话概括 |
| 3 | 目的地概况 | `sub-chapter` + `content` | Sub-chapter 分隔；Content: 时区、货币/汇率、语言、签证/入境要求 |
| 4–N | 每日行程 | `chapter` + `content` (×天数) | Chapter: Day X 标题；Content: 当天景点/活动清单（4–6 项） |
| N+1 | 美食专题 | `sub-chapter` + `list-slide` / `content` | 推荐餐厅、当地特色美食（3–5 项） |
| N+2 | 实用 Tips | `sub-chapter-light` + `content` | 当地习俗、推荐 App、紧急联系方式（4–6 项） |
| N+3 | 行李清单 | `table-slide` | 2列表格：物品分类 + 具体清单（max 6 rows visible） |
| N+4 | 结束页 | `cover` | 一句话收尾祝语 |

**Density limits** — same as `qteqpid-slides`:
- `cover` / `chapter` / `sub-chapter*`: 1 heading + 1 subtitle
- `content`: 1 heading + 4–6 items (no sub-bullets)
- `timeline-slide`: 3–5 milestones, 3 lines per milestone
- `table-slide`: 1 heading + max 6 rows visible
- `list-slide`: 1 heading + 3 items

**Content exceeds limits → split into multiple slides.**

---

## Phase 3: Generate HTML

Before generating, read ALL of these supporting files (same directory as this SKILL.md):
- [html-template.md](html-template.md)
- [qteqpid-viewport-base.css](qteqpid-viewport-base.css)
- [animation-patterns.md](animation-patterns.md)

Follow Phase 3 of the `qteqpid-slides` SKILL.md exactly:
- Include qteqpid Design Tokens (Light or Dark variant per Phase 1 answer)
- Inline `qteqpid-viewport-base.css` verbatim
- Include entrance animation CSS (`.reveal`, `.reveal-scale`, stagger delays)
- Include all slide type CSS
- Include navigation CSS (progress bar, counter, prev/next)
- Include edit mode CSS if user opted in

Use the `SlidePresentation` JS class for navigation.

Add `.reveal` to day-by-day list items (staggered entrance makes itineraries feel organized). Add `.reveal-scale` to any key numbers (e.g., "7 Days", "¥3,000/night").

---

## Phase 4: Delivery

1. Save to `/tmp/<destination>-travel.html` (kebab-case, e.g., `tokyo-travel.html`)
2. Open with `open /tmp/<destination>-travel.html`
3. Tell the user:
   - File path and slide count
   - Navigation: arrow keys, space bar, touch/swipe, mouse wheel
   - Customize: edit `:root` CSS variables for colors
   - If editing enabled: hover top-left corner or press `E` to edit; `Ctrl+S` to save

4. Ask: "需要导出为 PDF 吗？"

### Export to PDF (if requested)

Read [scripts/export-pdf.sh](scripts/export-pdf.sh) for the full workflow, then run:

```bash
bash <skill-dir>/scripts/export-pdf.sh /tmp/<filename>.html
# For smaller file size:
bash <skill-dir>/scripts/export-pdf.sh /tmp/<filename>.html --compact
```

Where `<skill-dir>` is the directory containing this skill file.

---

## Content Generation Guidelines (when user provides topic only)

When the user hasn't supplied detailed notes, generate plausible, well-researched content:

**每日行程**: Choose iconic attractions + local favorites. Mix famous spots with off-the-beaten-path gems. Keep each day geographically logical (minimize backtracking).

**美食专题**: Prioritize local specialties over international chains. Include 1–2 specific dish names per restaurant.

**目的地概况** (出国游 only):
- 时区: `UTC+X (比北京时间 ±X 小时)`
- 货币: `XXX，1 CNY ≈ X.XX XXX`
- 语言: primary language + English availability note
- 签证: Chinese passport requirements (visa-free / e-visa / visa on arrival / embassy visa)

**实用 Tips** (出国游 only):
- 推荐 App: maps, translation, transport
- 当地习俗: tipping culture, greeting norms, dress codes for temples
- 紧急联系: local emergency number, Chinese embassy hotline

---

## Design Notes (travel-specific)

- **Cover**: Use destination name as H1, travel dates or "X 日游" as subtitle. Rausch red bg — no photos needed.
- **Timeline overview**: Use `timeline-slide` with 3–5 day nodes. Keep labels short ("Day 1 — 到达 + 新宿"). 
- **Chapter slides for each day**: Simple `chapter` — "Day 1 · 东京" or "第三天 · 京都". Let the red do the visual work.
- **Food section**: `sub-chapter` (#ee6f80) as a warm divider — salmon feels appropriate for food content.
- **Tips section** (出国游): `sub-chapter-light` (#f4a5ae) — lighter weight, information-focused.
- **Packing table**: Two columns work well — left: category (证件类、衣物类、电子类), right: items.
