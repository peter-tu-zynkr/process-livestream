# Process Livestream

Orchestrate four parallel agents to transform a livestream transcript into reusable course content, a knowledge base update, a published recap document, and new content ideas for the marketing pipeline.

<!-- SKILL BASE PATH: /Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream -->

---

## Step 1 — Collect inputs

Ask the user for:
1. **Transcript or audio file**: paste text directly, provide a path to a `.txt` file, or provide a path to an audio file (`.mp3`, `.m4a`, `.wav`, `.mp4`)
2. **Stream title**: short name for this session (e.g., "Claude Code 營運直播 Day 1")
3. **Stream date**: YYYY-MM-DD format (default: today's date if not provided)

**Detect input type from the provided path or content:**

- If the input is **pasted text** → use directly as transcript, skip to Step 2
- If the path ends in `.txt` or `.md` → read the file, use contents as transcript, skip to Step 2
- If the path ends in `.mp3`, `.m4a`, `.wav`, or `.mp4` → run **Step 1a** before continuing

---

## Step 1a — Audio pre-processing (only if audio file provided)

Display:
```
─────────────────────────────────────────
音訊檔案偵測到
─────────────────────────────────────────
檔案：[filename]
將先執行語音轉文字，再進入主流程。
這個步驟可能需要幾分鐘，取決於檔案長度。
─────────────────────────────────────────
```

Launch the audio-transcriber agent using the instructions at:
`/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/agents/audio-transcriber.md`

as a single blocking agent (not parallel — all other agents depend on its output).

Pass:
- `audio_path`: the absolute path to the audio file

Wait for the agent to complete.

**If STATUS is `blocked`:** Display the full blocked message from the agent (install instructions) and stop. Do not proceed to Step 2.

**If STATUS is `error`:** Display the error and suggestion from the agent and stop.

**If STATUS is `complete`:** Extract the `TRANSCRIPT` field from the agent's output. Display:
```
✅ 語音轉文字完成
   工具：[TOOL_USED]
   字數：[WORD_COUNT] 字
   語言：[LANGUAGE_DETECTED]
   逐字稿已儲存至：[TRANSCRIPT_PATH]
```
Use the extracted transcript as the input for all subsequent steps.

---

## Step 2 — Pre-flight check

Before launching agents, display:

```
─────────────────────────────────────────
直播後製 — 準備啟動
─────────────────────────────────────────
Stream : [title]
Date   : [date]
Length : [N] words / approx. [M] minutes of reading
─────────────────────────────────────────
將啟動 4 個平行 Agent：
  [1] Event Recap       → Google Doc（自動建立，無需審核）
  [2] Q&A KB            → Diff 報告（需審核後寫入）
  [3] Course Enhancer   → 講義提案（需審核後寫入）
  [4] Content Curator   → 內容點子提案（需審核後寫入 _matrix.md）
─────────────────────────────────────────
繼續？ [Y/n]
```

Wait for confirmation. If the user types `n` or `no`, stop.

---

## Step 3 — Read reference files

Before launching agents, read the following files so their contents are available to pass to agents:

- `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/knowledge-base/qa-master.md` (KB contents for Agent 2)
- `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/4.4.1 course.md` (course outline for Agent 3)
- `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/claude-code-ops-ch1.md` through `claude-code-ops-ch6.md`
- `/Users/petertu/Desktop/Claude/writing-agent/articles/claude_posts/_matrix.md` (content matrix for Agent 4)

If any chapter file is missing, note it and pass an empty string for that chapter.
If `_matrix.md` cannot be read, note it and Agent 4 will treat all ideas as NEW.

---

## Step 4 — Launch 4 agents in parallel

Launch all four agents simultaneously using the Task tool. Show the status board immediately after launching:

```
─────────────────────────────────────────
Agent 狀態板
─────────────────────────────────────────
[1] Event Recap     ⏳ 執行中...
[2] Q&A KB          ⏳ 執行中...
[3] Course Enhancer ⏳ 執行中...
[4] Content Curator ⏳ 執行中...
─────────────────────────────────────────
```

**Agent 1 — Event Recap**
- Read `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/agents/event-recap.md` for full instructions
- Inputs: transcript text, title, date
- Use `mcp__google-workspace__create_doc`, `mcp__google-workspace__batch_update_doc`, `mcp__google-workspace__get_drive_shareable_link`
- Return the structured result block described in those instructions

**Agent 2 — Q&A Knowledge Base**
- Read `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/agents/qa-knowledge-base.md` for full instructions
- Inputs: transcript text, full contents of `knowledge-base/qa-master.md`
- Local file reads only — no MCP writes
- Return the diff report described in those instructions

**Agent 3 — Course Outline Enhancer**
- Read `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/agents/course-outline-enhancer.md` for full instructions
- Inputs: transcript text, course outline, all 6 chapter files
- Local file reads only — no MCP writes
- Return the match report described in those instructions

**Agent 4 — Content Idea Curator**
- Read `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/agents/content-idea-curator.md` for full instructions
- Inputs: transcript text, stream title, stream date, full contents of `_matrix.md`
- Local file reads only — no MCP writes
- Return the idea report described in those instructions

---

## Step 5 — Collect results and update status board

As each agent completes, update the status board:

```
─────────────────────────────────────────
Agent 狀態板
─────────────────────────────────────────
[1] Event Recap     ✅ 完成 — [Doc title]
[2] Q&A KB          ✅ 完成 — [N] 筆新增，[M] 筆重複
[3] Course Enhancer ✅ 完成 — [K] 段符合，[J] 段未匹配
[4] Content Curator ✅ 完成 — [L] 個點子符合，[P] 個略過
─────────────────────────────────────────
```

If any agent returned an error, show it clearly and continue with the remaining agents.

After all four complete (or fail), display a 1-paragraph plain-text summary for each.

---

## Step 6 — Gate A: Q&A Knowledge Base write

Display the full diff report from Agent 2.

Then show:

```
─────────────────────────────────────────
Gate A — Q&A 知識庫寫入審核
─────────────────────────────────────────
新增：[N] 筆  |  Variant：[M] 筆  |  衝突：[K] 筆
（重複項目已自動略過）

[A] 全部寫入新增項目
[S] 逐筆選擇
[N] 略過，不寫入
─────────────────────────────────────────
```

Wait for user input.

- **[A]**: Append all NEW entries to `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/skills/process-livestream/knowledge-base/qa-master.md`. For VARIANT and CONTRADICTS entries, ask separately.
- **[S]**: Show each NEW entry one at a time. User types `y` to include, `n` to skip.
- **[N]**: Skip all writes for Gate A.

After writing (if any), show: `已寫入 [N] 筆到 knowledge-base/qa-master.md`

---

## Step 7 — Gate B: Lecture notes write

Display the match report from Agent 3, grouped by target chapter file.

Then show:

```
─────────────────────────────────────────
Gate B — 講義提案審核
─────────────────────────────────────────
符合段落：[N] 段，分布於 [K] 個章節檔案

[A] 全部寫入
[S] 逐段選擇
[N] 略過，不寫入
─────────────────────────────────────────
```

Wait for user input.

- **[A]**: Append all qualifying lecture note blocks to their respective chapter files at `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/claude-code-ops-ch[N].md`.
- **[S]**: Show each proposal one at a time. User types `y` to append, `n` to skip.
- **[N]**: Skip all writes for Gate B.

After writing (if any), show: `已寫入 [N] 段到 [K] 個章節檔案`

---

## Step 8 — Gate C: Unmatched content

If Agent 3 returned any unmatched segments, display them now:

```
─────────────────────────────────────────
Gate C — 未匹配內容處理
─────────────────────────────────────────
以下 [N] 段內容未能匹配現有課程章節：
```

For each unmatched segment, show it and prompt:

```
[段落描述]
Agent 建議：[add to outline / skip]

[1] 加入課程大綱（會標記在 4.4.1 course.md 的建議清單）
[2] 加入章節檔末尾（選擇章節）
[3] 略過
```

- **[1]**: Append a note to `/Users/petertu/Desktop/Claude/zynkr/4.0 training-design/4.4 claude-code-for-operation/4.4.1 course.md` under a `## 直播內容建議` section (create if not exists).
- **[2]**: Ask which chapter, then append as a brief note at the end of that chapter file.
- **[3]**: Do nothing.

---

## Step 9 — Gate D: Content idea matrix write

If Agent 4 returned no qualifying ideas, skip this gate.

Otherwise, display the full idea report from Agent 4.

Then show:

```
─────────────────────────────────────────
Gate D — 內容點子寫入審核
─────────────────────────────────────────
符合提案：[N] 個  |  低分略過：[M] 個  |  重複略過：[K] 個
目標檔案：/Users/petertu/Desktop/Claude/writing-agent/articles/claude_posts/_matrix.md

[A] 全部寫入
[S] 逐筆選擇
[N] 略過，不寫入
─────────────────────────────────────────
```

Wait for user input.

- **[A]**: Append all qualifying seed rows to `_matrix.md` under the correct category table. Also append a new session entry to `_sourcing-log.md` (same directory).
- **[S]**: Show each proposal one at a time. User types `y` to include, `n` to skip.
- **[N]**: Skip all writes for Gate D.

When appending to `_matrix.md`:
- Add each approved row to the correct category table (prompt / skills / subagents / mcp / cot)
- Assign `global_index` sequentially from current highest value
- Update the Status Summary table: increment `seed` count, update `Last updated` date

When appending to `_sourcing-log.md`, add a new session block under `## Sessions`, newest first:

```markdown
### [YYYY-MM-DD] — [Stream Title]

**Method:** Livestream transcript
**Duration:** —
**Ideas added to matrix:** [N] ([list of IDs added])
**Validation runs:** 0 (all remain `seed`)
**Notes:** Extracted by content-idea-curator agent via /process-livestream.
```

After writing (if any), show: `已寫入 [N] 筆到 _matrix.md，並更新 _sourcing-log.md`

---

## Step 10 — Final summary

Display:

```
─────────────────────────────────────────
✅ Process Livestream 完成
─────────────────────────────────────────
Stream : [title] ([date])

📄 活動回顧
   Google Doc：[URL]

🗂 Q&A 知識庫
   寫入：[N] 筆新增  |  更新：[M] 筆 Variant  |  略過：[K] 筆

📚 課程講義
   寫入：[N] 段  →  [list of chapter files modified]
   未匹配處理：[N] 段加入大綱建議  |  [M] 段略過

💡 內容點子
   寫入：[N] 個 seed → _matrix.md  |  略過：[M] 個

─────────────────────────────────────────
```

---

## Error Handling

- If the audio-transcriber agent returns `blocked` or `error`, stop the entire workflow.
- If Agent 1 (Event Recap) fails to create the Google Doc, report the error and continue.
- If Agent 2 returns no Q&A pairs, skip Gate A entirely.
- If Agent 3 returns no qualifying segments, skip Gate B. Still run Gate C if unmatched segments exist.
- If a chapter file write fails, report the specific file and continue with others.
- If Agent 4 returns no qualifying ideas, skip Gate D entirely.
- If `_matrix.md` cannot be written, report the error — do not attempt to write `_sourcing-log.md` either.
- Never silently swallow errors — always surface them in the status board.
