---
name: process-livestream
description: Post-process a livestream transcript into four parallel workstreams: an event recap Google Doc, a Q&A knowledge base diff, course lecture note proposals, and marketing content idea seeds. Use when you have a raw transcript from a livestream and want to turn it into structured outputs across recap, knowledge base, course materials, and content pipeline.
---

# Process Livestream

Orchestrate four parallel agents to transform a livestream transcript into reusable course content, a knowledge base update, a published recap document, and new content ideas for the marketing pipeline.

---

## Step 1 — Collect inputs

Ask the user for:
1. **Transcript file path**: path to the transcript `.md` file (can be anywhere on disk)
2. **Stream title**: short name for this session (e.g., "Claude Code 營運直播 no.1")
3. **Stream date**: YYYY-MM-DD format (default: today's date if not provided)

---

## Step 1a — Transcript intake (always runs)

Display:
```
─────────────────────────────────────────
讀取逐字稿
─────────────────────────────────────────
讀取使用者指定的逐字稿檔案...
─────────────────────────────────────────
```

Launch `agents/admin.md` as a single blocking agent (not parallel — all other agents depend on its output).

Pass:
- `action`: `intake`
- `source_file_path`: the transcript file path provided by the user
- `stream_title`: the stream title
- `stream_date`: the stream date
- `video_recording_dir`: absolute path to the `video-recording/` folder (at the same level as this skill's parent directory)

The admin agent will:
1. Read the file from the user-provided path
2. Rename it to follow the naming convention: `[slug]-[YYYY-MM-DD].cleaned.md`
3. Copy the renamed file into `video-recording/`
4. Return the transcript contents and the new file path

Wait for the agent to complete.

**If STATUS is `blocked`:** Display the full blocked message from the agent and stop. Do not proceed to Step 2.

**If STATUS is `error`:** Display the error and suggestion from the agent and stop.

**If STATUS is `complete`:** Extract the `TRANSCRIPT` field and `FILE_PATH` from the agent's output. Store `FILE_PATH` for use in Step 10. Display:
```
✅ 逐字稿讀取完成
   原始檔案：[ORIGINAL_FILE]
   標準化名稱：[FILE_NAME]
   字數：[WORD_COUNT] 字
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
  [1] Event Recap       → 回顧文章草稿（需審核後上傳 Google Drive）
  [2] Q&A KB            → Diff 報告（需審核後寫入）
  [3] Course Enhancer   → 講義提案（需審核後寫入）
  [4] Content Curator   → 內容點子提案（需審核後寫入 _matrix.md）
─────────────────────────────────────────
所有寫入與上傳均在審核後執行，不會自動發布。
繼續？ [Y/n]
```

Wait for confirmation. If the user types `n` or `no`, stop.

---

## Google Workspace Sync Map

After human approval at each gate, approved local file changes are also pushed to their corresponding Google Workspace documents. Use `peter_tu@zynkr.ai` as `user_google_email` for all MCP calls.

| Local File | Google Doc/Sheet ID | Type |
|---|---|---|
| `knowledge-base/qa-master.md` | `17Z8zo1I0MfWb1jQ-nCKJXGrQHBn1nW_DGzWDEy3rxnA` | Google Doc (QA Master KB) |
| `4.4.1 course.md` | `16QStPyOSEJ42aqcuJkDXiPnT-7r4gzkBZE-9J-5iDpI` | Google Doc (Course Outline) |
| `claude-code-ops-ch1.md` | `1a9-l8MemiGuzO_h_TWKiOh6-AY8etW8E-F3nUlaFXXA` | Google Doc (Ch1) |
| `claude-code-ops-ch2.md` | `1zE9pTJfukHDZGTNKHxNtACi_HP_uHP-Hcxafnim4P3Q` | Google Doc (Ch2) |
| `claude-code-ops-ch3.md` | `1n2SesHv1EkrbJgUZNNf3Jt_V3kA_00LI7-LfK902Who` | Google Doc (Ch3) |
| `claude-code-ops-ch4.md` | `1mhhhVqWiBrZGQ1GOysrvCmndNH4CVltm1pOI0mLVHms` | Google Doc (Ch4) |
| `claude-code-ops-ch5.md` | `1sj32WGWtmuoulZ718QsIEh10hi2fV_RTRB8xtBQ6DVI` | Google Doc (Ch5) |
| `claude-code-ops-ch6.md` | `1p-5qE01DGJf1rdUdILH6mGqNQg6b2YTqDKsm1Ga8waw` | Google Doc (Ch6) |
| `_matrix.md` (content ideas) | `1eUZOQodrO5vH0uz4u9UVbjianJy8ayuBsLslUJD5op8` (gid `381540327`) | Google Sheet (Content Matrix) |

**Sync procedure** (applies to Gates A, B, C, D):
1. Write approved content to the local file first.
2. Read the full updated local file.
3. Use `mcp__google-workspace__get_doc_content` to get the current Google Doc content.
4. Use `mcp__google-workspace__batch_update_doc` to replace the Google Doc body with the full updated local file content (delete existing text from index 1 to end, then insert at index 1).
5. For the Content Matrix Google Sheet (Gate D), use `mcp__google-workspace__modify_sheet_values` to append new rows to the appropriate sheet tab.
6. If any MCP sync call fails, report the error but do not block the workflow — the local file is the source of truth.

---

## Step 3 — Read reference files

Before launching agents, read the following files so their contents are available to pass to agents:

- `knowledge-base/qa-master.md` (KB contents for Agent 2)
- `4.4.1 course.md` (course outline for Agent 3) — path: `../../../4.4.1 course.md` relative to this skill's directory, i.e., `/4.0 training-design/4.4 claude-code-for-operation/4.4.1 course.md`
- `claude-code-ops-ch1.md` through `claude-code-ops-ch6.md` — in the same directory as `4.4.1 course.md`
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
Instruction to agent (pass as prompt):
- Read `agents/event-recap.md` for your full instructions
- Inputs: transcript text, title, date
- Do NOT call any MCP tools — return formatted content only
- Return the structured result block described in your instructions

**Agent 2 — Q&A Knowledge Base**
Instruction to agent (pass as prompt):
- Read `agents/qa-knowledge-base.md` for your full instructions
- Inputs: transcript text, full contents of `knowledge-base/qa-master.md`
- Local file reads only — no MCP writes
- Return the diff report described in your instructions

**Agent 3 — Course Outline Enhancer**
Instruction to agent (pass as prompt):
- Read `agents/course-outline-enhancer.md` for your full instructions
- Inputs: transcript text, course outline, all 6 chapter files
- Local file reads only — no MCP writes
- Return the match report described in your instructions

**Agent 4 — Content Idea Curator**
Instruction to agent (pass as prompt):
- Read `agents/content-idea-curator.md` for your full instructions
- Inputs: transcript text, stream title, stream date, full contents of `_matrix.md` (at `/Users/petertu/Desktop/Claude/writing-agent/articles/claude_posts/_matrix.md`)
- Local file reads only — no MCP writes
- Return the idea report described in your instructions

---

## Step 5 — Collect results and update status board

As each agent completes, update the status board:

```
─────────────────────────────────────────
Agent 狀態板
─────────────────────────────────────────
[1] Event Recap     ✅ 完成 — 草稿已備妥，待審核上傳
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

- **[A]**: Append all NEW entries to `knowledge-base/qa-master.md`. For VARIANT and CONTRADICTS entries, ask separately: "是否更新現有 KB 條目？[Y/n]"
- **[S]**: Show each NEW entry one at a time. User types `y` to include, `n` to skip. After cycling through NEW entries, handle VARIANT/CONTRADICTS the same way.
- **[N]**: Skip all writes for Gate A.

After writing (if any), show: `已寫入 [N] 筆到 knowledge-base/qa-master.md`

**Google Sync:** If any entries were written to `knowledge-base/qa-master.md`, sync the full updated file to Google Doc `17Z8zo1I0MfWb1jQ-nCKJXGrQHBn1nW_DGzWDEy3rxnA` using the sync procedure described in the Google Workspace Sync Map. Show: `☁️ 已同步至 Google Doc（QA Master KB）`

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

- **[A]**: Append all qualifying lecture note blocks to their respective chapter files.
- **[S]**: Show each proposal one at a time. User types `y` to append, `n` to skip.
- **[N]**: Skip all writes for Gate B.

For each approved block, append to the end of the correct chapter file (`claude-code-ops-ch[N].md`).

After writing (if any), show: `已寫入 [N] 段到 [K] 個章節檔案`

**Google Sync:** For each chapter file that was modified, sync the full updated file to its corresponding Google Doc using the sync procedure and IDs from the Google Workspace Sync Map. Show: `☁️ 已同步 [K] 個章節至 Google Docs`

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

Wait for user to type `1`, `2`, or `3`.

- **[1]**: Append a note to `4.4.1 course.md` at the end under a `## 直播內容建議` section (create if not exists).
- **[2]**: Ask which chapter, then append as a brief note at the end of that chapter file.
- **[3]**: Do nothing.

**Google Sync:** After all unmatched segments are processed, sync any modified files to their corresponding Google Docs using the sync procedure and IDs from the Google Workspace Sync Map. This may include `4.4.1 course.md` (Doc ID `16QStPyOSEJ42aqcuJkDXiPnT-7r4gzkBZE-9J-5iDpI`) and/or chapter files. Show: `☁️ 已同步未匹配內容至 Google Docs`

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

重複略過明細：
  - [pain summary] → 與 [existing-id] (global_index [NNN]) 重複
  - ...

低分略過明細：
  - [pain summary] | [X]/8 | 未通過：[failed checks]
  - ...

[A] 全部寫入符合提案
[S] 逐筆選擇
[N] 略過，不寫入
─────────────────────────────────────────
```

Wait for user input.

- **[A]**: Append all qualifying seed rows to `_matrix.md` under the correct category table. Also append a new session entry to `_sourcing-log.md` (at the same directory) documenting this run: date, stream title, method "livestream transcript", count of ideas added.
- **[S]**: Show each proposal one at a time. User types `y` to include, `n` to skip. After all selections, write approved rows and log the session.
- **[N]**: Skip all writes for Gate D.

When appending to `_matrix.md`:
- Add each approved row to the correct category table (prompt / skills / subagents / mcp / cot)
- Assign the `global_index` sequentially, incrementing from the current highest value in the matrix
- Update the Status Summary table at the bottom: increment `seed` count by the number of rows added, update `Last updated` date

When appending to `_sourcing-log.md`:
- Add a new session block under `## Sessions`, newest first:

```markdown
### [YYYY-MM-DD] — [Stream Title]

**Method:** Livestream transcript
**Duration:** —
**Ideas added to matrix:** [N] ([list of IDs added])
**Validation runs:** 0 (all remain `seed`)
**Notes:** Extracted by content-idea-curator agent via /process-livestream.
```

After writing (if any), show: `已寫入 [N] 筆到 _matrix.md，並更新 _sourcing-log.md`

**Google Sync:** If any ideas were written to `_matrix.md`, also sync to the Content Matrix Google Sheet and sourcing-log sheet.

**Matrix sheet** (`1eUZOQodrO5vH0uz4u9UVbjianJy8ayuBsLslUJD5op8`, sheet name `matrix`):
- If the sheet has no header row, first write the header row to `matrix!A1:K1`:

| A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| global_index | id | category | pain_point_raw | pain_resonance_score | solution_type | result_claim | status | file_path | sourced_from | notes |

- Append each approved seed row to the next empty row using `mcp__google-workspace__modify_sheet_values` with range `matrix!A[next_row]:K[next_row]`.

**Sourcing-log sheet** (`1eUZOQodrO5vH0uz4u9UVbjianJy8ayuBsLslUJD5op8`, sheet name `sourcing-log`):
- If the sheet has no header row, first write the header row to `sourcing-log!A1:F1`:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| date | stream_title | method | ideas_added | idea_ids | notes |

- Append a session row with: date, stream title, "livestream transcript", count of ideas, comma-separated list of IDs, "Extracted by content-idea-curator agent via /process-livestream."

Show: `☁️ 已同步 [N] 筆至 Google Sheet（Content Matrix + Sourcing Log）`

---

## Step 9.5 — Gate E: Event Recap upload to Google Drive

If Agent 1 returned an error, skip this gate and note it in Step 10.

Otherwise, display the full formatted recap content from Agent 1 for review.

Then show:

```
─────────────────────────────────────────
Gate E — 活動回顧上傳審核
─────────────────────────────────────────
標題：[DOC_TITLE]
（以上為即將建立的 Google Doc 內容）

[Y] 確認上傳 Google Drive
[E] 編輯後再上傳（請直接修改上方內容並回覆 Y）
[N] 略過，不上傳
─────────────────────────────────────────
```

Wait for user input.

- **[Y]**: Create the Google Doc and move it to the recap folder using MCP:
  1. `mcp__google-workspace__create_doc` — title: `[DOC_TITLE]`
  2. `mcp__google-workspace__batch_update_doc` — insert the approved content into the document body
  3. `mcp__google-workspace__update_drive_file` — move the doc to the recap folder by setting `add_parents: 1cM5pL3FVMD5CPeL02Ti9KQr3uCStRh16`
  4. `mcp__google-workspace__get_drive_shareable_link` — retrieve shareable URL
  Store the URL as `RECAP_DOC_URL` for use in Step 10.
  Show: `✅ Google Doc 已建立並移至回顧資料夾：[RECAP_DOC_URL]`
- **[E]**: Wait for the user to provide edited content, then proceed as [Y] with the revised text.
- **[N]**: Skip upload. Set `RECAP_DOC_URL` to "（略過）".

---

## Step 10 — Final summary and file archival

Display:

```
─────────────────────────────────────────
✅ Process Livestream 完成
─────────────────────────────────────────
Stream : [title] ([date])

📄 活動回顧
   Google Doc：[RECAP_DOC_URL]

🗂 Q&A 知識庫
   寫入：[N] 筆新增  |  更新：[M] 筆 Variant  |  略過：[K] 筆
   ☁️ Google Sync：[成功/略過/失敗]

📚 課程講義
   寫入：[N] 段  →  [list of chapter files modified]
   未匹配處理：[N] 段加入大綱建議  |  [M] 段略過
   ☁️ Google Sync：[K] 個文件已同步 / [失敗清單]

💡 內容點子
   寫入：[N] 個 seed → _matrix.md  |  略過：[M] 個
   ☁️ Google Sync：[成功/略過/失敗]

─────────────────────────────────────────
```

After displaying the summary, call `agents/admin.md` with:
- `action: move`
- `file_path`: the `FILE_PATH` stored from Step 1a
- `processed_transcript_dir`: absolute path to the `processed-transcript/` folder (sibling of `video-recording/`)

Display the result:
- On success: `📁 逐字稿已移至 processed-transcript/[FILE_NAME]`
- On error: surface the error message from the agent

---

## Error Handling

- If the admin agent returns `blocked` or `error` during transcript intake, stop the entire workflow — there is no transcript to process.
- If Agent 1 (Event Recap) returns an error, skip Gate E and note it in the final summary.
- If Agent 2 returns no Q&A pairs, skip Gate A entirely.
- If Agent 3 returns no qualifying segments, skip Gate B. Still run Gate C if unmatched segments exist.
- If a chapter file write fails, report the specific file and continue with others.
- If Agent 4 returns no qualifying ideas, skip Gate D entirely.
- If `_matrix.md` cannot be written, report the error — do not attempt to write `_sourcing-log.md` either.
- If any MCP call in Gate E fails, show the error and offer to retry or skip.
- Never silently swallow errors — always surface them in the status board.
