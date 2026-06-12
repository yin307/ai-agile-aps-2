# /qa Skill

Skill này thực hiện QA review theo từng REQ: phát hiện spec drift, cập nhật REQ-Coverage-Matrix, đánh giá go-live readiness.

## Subcommands

| Subcommand | Action |
|---|---|
| `/qa full` | **Full QA loop**: tạo TASK, drift scan, fix, test, lặp đến khi 🟢, update matrix |
| `/qa full REQ-1 REQ-8` | Như trên nhưng chỉ scope REQ được chỉ định |
| `/qa REQ-N` | Review 1 REQ: drift analysis + coverage + go-live assessment |
| `/qa drift REQ-N` | Chỉ phân tích spec drift, không đánh giá go-live |
| `/qa run REQ-N` | Chạy tests cho REQ-N, đọc kết quả, báo cáo pass/fail |
| `/qa run all` | Chạy full test suite, báo cáo pass/fail per REQ |
| `/qa matrix` | Sync matrix từ `artifacts/report.json` hiện có (không chạy lại tests) |
| `/qa audit-tags` | Kiểm tra tất cả `// REQ-N.ACx` tags trong spec files, báo tag sai/orphan |

Không có subcommand → hiển thị tóm tắt matrix + list REQ cần attention.

## Typical flow

```
# Ad-hoc: review + fix 1 REQ
/qa drift REQ-N          # phân tích drift
  → phát hiện vấn đề
  → tạo task → sửa TCs / req / code
/qa run REQ-N            # chạy tests sau khi sửa
  → đọc kết quả
/qa matrix               # sync matrix từ kết quả mới

# Full QA sweep (recommended): tự động hóa toàn bộ vòng lặp
/qa full                 # tạo TASK, loop drift→fix→test đến khi sạch, update matrix
```

---

## Go-Live Readiness

Mỗi REQ trong matrix có cột **GoLive** với 4 trạng thái:

| Symbol | Nghĩa | Tiêu chí |
|--------|-------|----------|
| 🟢 | Ready | 100% **testable** ACs covered (⏭ skip không tính), tất cả TCs pass, không có drift đã biết |
| 🟡 | Partial | Không có ❌, nhưng còn gap hoặc 🔵 (chưa chạy) |
| 🔴 | Blocked | Có ❌ fail, hoặc có spec drift nghiêm trọng chưa resolve |
| ⬛ | Skip | Ngoài scope automation (REQ-12/13/14) |

> **Lưu ý tiêu chí 🟢:** AC được đánh ⏭ (intentional skip) không ảnh hưởng đến go-live. Ví dụ REQ-1 có AC5 skip → vẫn có thể đạt 🟢 khi AC1/2/3/4/6 đều pass.

> **Trước khi đánh 🟢 cho bất kỳ REQ nào:** chạy `/qa full` để xác nhận không có cross-REQ regression. `/qa run all` chỉ chạy tests, không có drift scan hay fix loop.

---

---

## Quy trình `/qa full [REQ-N ...]`

> **Khi user nói "chạy full QA"** → invoke `/qa full`. Không dùng `/qa run all`.

Scope mặc định (không có args): REQ-1 đến REQ-11, REQ-15. Bỏ REQ-12/13/14 (ngoài scope automation).

### Bước 0 — Tạo TASK-NNN (qa-full type)

Tạo ngay, **không cần user approve**. Format:

```markdown
## TASK-NNN
**Status:** In Progress
**Type:** qa-full
**Title:** Full QA — [scope] — [YYYY-MM-DD]
**Business Goal:** Sweep toàn bộ [scope], đạt 🟢 cho tất cả REQs, update matrix.
**Scope:** REQ-1, REQ-2, ..., REQ-15
```

Update `_index.md`: thêm dòng TASK-NNN với Status `In Progress`.

### Bước 1 — Drift Scan (mỗi REQ trong scope)

Với mỗi REQ, chạy phân tích `/qa REQ-N` (đọc req + TCs + code). Ghi vào task:

```markdown
### Iteration 1 — Drift Scan
| REQ | Drift | Gap (ACs) | Action |
|-----|-------|-----------|--------|
| REQ-1 | none | 0 | — |
| REQ-8 | AC6 tag sai | 1 TC thiếu | Fix tag + gen TC |
| REQ-9 | none | 2 ACs chưa có TC | Gen 2 TCs |
```

### Bước 2 — Fix

Với mỗi gap/drift trong bảng scan:
- **TC gap**: gen TC mới vào spec file, gắn tag `// REQ-N.ACx`
- **Tag sai**: sửa tag
- **Req→Code drift High**: sửa source code hoặc requirement (ghi rõ lý do)
- **Req→Code drift Med/Low**: note vào task, không block QA

Ghi vào task:

```markdown
### Plan — Iteration 1
- `testing/specs/share.spec.ts` — fix AC6 tag (REQ-8)
- `testing/specs/contacts.spec.ts` — gen 2 TCs cho REQ-9.AC3, AC7
```

Thực hiện fix.

### Bước 3 — Chạy full test suite

```bash
# Từ thư mục /testing
node_modules/.bin/playwright test
```

Parse kết quả bằng python script (không Read raw JSON):

```bash
python3 -c "
import json
def walk(suite, parent=''):
    for spec in suite.get('specs', []):
        status = spec['tests'][0]['status']
        ok = status == 'expected'
        skipped = status == 'skipped'
        label = 'SKIP' if skipped else ('PASS' if ok else 'FAIL')
        print(label, spec['title'])
    for s in suite.get('suites', []):
        walk(s, s.get('title',''))
r = json.load(open('testing/artifacts/report.json'))
for suite in r.get('suites', []):
    walk(suite)
" 2>/dev/null | sort | uniq -c | head -5
```

Ghi vào task:

```markdown
### Result — Iteration 1
- Run: YYYY-MM-DD @ HH:MM
- Total: X pass, Y fail, Z skip
- Failures:
  - `share.spec.ts:50` — "share_token hợp lệ" [REQ-7.AC1]
  - `bills.spec.ts:30` — "tạo bill..." [REQ-1.AC2]
- Verdict: ❌ Y failures → Iteration 2
```

hoặc `✅ 0 failures → Kết thúc loop`.

### Bước 4 — Nếu có failures → loop

Với mỗi failure:
1. Đọc `testing/artifacts/error-contexts/<test-name>/error-context.md` → root cause
2. Ghi `### Plan — Iteration N+1` vào task với fix cụ thể
3. Thực hiện fix
4. Quay lại Bước 3

**Điều kiện dừng:**
- ✅ 0 failures (skip ⏭ không tính)
- ⛔ Sau 5 iterations vẫn fail → dừng, ghi `### Blocked`, báo user

### Bước 5 — Kết thúc: Update matrix + close task

Khi 0 failures:

**1. Parse final results** (python script) → count pass/fail per REQ

**2. Update `REQ-Coverage-Matrix.md`:**
- Pass/Fail/Not-run counts per REQ
- GoLive per REQ (theo tiêu chí 🟢/🟡/🔴)
- Drift Status — format theo kết quả scan:

| Kết quả REQ | Drift Status |
|-------------|--------------|
| Clean, test pass | `✅ YYYY-MM-DD @ <hash7> (TASK-NNN)` |
| Drift tìm thấy → đã fix | `✅ YYYY-MM-DD @ <hash7> (TASK-NNN, drift fixed: mô tả ngắn)` |
| Drift tìm thấy → còn open | `⚠️ YYYY-MM-DD @ <hash7> (TASK-NNN, drift open: mô tả ngắn)` |

Hash `<hash7>` = `git rev-parse --short HEAD` tại thời điểm close task.

**3. Ghi Implementation Summary vào task:**

```markdown
### Implementation Summary
- Tổng iterations: N
- Fixes: [list file đã sửa]
- Drift summary: REQ-X (clean), REQ-Y (drift fixed: ...), ...
- Final result: X pass, 0 fail, Z skip
- Matrix updated: [REQ-N GoLive → 🟢, ...]

**Changed Files:**
- testing/specs/...
- testing/artifacts/REQ-Coverage-Matrix.md
```

**4. Close task:**
- Status: Done
- Update `_index.md`: `Status: Done, Completed: YYYY-MM-DD`
- Commit (confirm với user)

---

## Task Format — `qa-full` type

```markdown
## TASK-NNN
**Status:** In Progress
**Type:** qa-full
**Title:** Full QA — REQ-1..REQ-11, REQ-15 — 2026-06-13
**Business Goal:** Sweep toàn bộ scope, đạt 🟢, update matrix với link TASK-NNN.
**Scope:** REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-15

---
### Iteration 1 — Drift Scan
[bảng scan per REQ]

### Plan — Iteration 1
[list fixes]

### Result — Iteration 1
[pass/fail + verdict]

### Plan — Iteration 2   ← (nếu có failure)
...

### Result — Iteration 2
...

### Implementation Summary
[khi done]
```

---

## Quy trình `/qa REQ-N`

> Yêu cầu đã có kết quả test trong `artifacts/report.json`. Nếu chưa → chạy `/qa run REQ-N` trước.

### Bước 1 — Đọc 4 nguồn (targeted reads)

```bash
# 1. Requirement ACs — đọc section headers trước, rồi targeted read
grep -n "^### REQ-N\|^### REQ-" .claude/docs/requirements.md
# → Read(requirements.md, offset=X, limit=20)

# 2. Tests hiện có
grep -rn "// REQ-N" testing/specs/

# 3. Code thực thi — xác định function qua grep TRƯỚC khi Read
grep -n "functionName\|relatedKeyword" src/lib/bills.functions.ts
# → Read(file, offset=X, limit=40)  ← chỉ đọc đúng function, không đọc cả file

# 4. Design (nếu có section liên quan)
grep -n "REQ-N\|related-keyword" .claude/docs/design.md
```

**Rule:** không `Read` cả file khi chỉ cần 1-2 function. Dùng grep để xác định offset trước, rồi Read với limit nhỏ.

### Bước 2 — Phân tích Spec Drift

So sánh từng AC trong requirement với:

| Nguồn | Câu hỏi |
|-------|---------|
| Code | Logic có làm đúng như AC mô tả không? |
| TCs | Test có verify đúng behavior của AC không? |
| Design | Design có consistent với AC không? |

**Drift categories:**
- **Req → Code drift**: Code làm khác requirement (như TASK-012: floor→ceil, sum=→sum≥)
- **Req → TC drift**: Test assert sai behavior (test floor nhưng code ceil)
- **Coverage gap**: AC có trong req nhưng không có TC
- **Orphan TC**: TC tồn tại nhưng AC tương ứng đã bị xóa/thay đổi

### Bước 3 — Output phân tích

```
## REQ-N: [Tên]

### Coverage
- AC1: ✅ covered — TC: "tên test" — Latest: ✅/❌/🔵
- AC2: ⬜ gap
...

### Spec Drift
| AC | Drift type | Mô tả | Severity |
|---|---|---|---|
| AC2 | Req→Code | Req nói X, code làm Y | High/Med/Low |

### Go-Live Assessment
**Status: 🟢/🟡/🔴**
- Blocker: [nếu có]
- Risk: [nếu có]
```

### Bước 4 — Đề xuất action

Nếu phát hiện drift hoặc gap:
- **Không tự sửa** — đề xuất tạo task
- Phân loại rõ: sửa `requirement`, sửa `test code`, sửa `source code`, hoặc combo
- Ưu tiên theo severity: High → cần task ngay; Med → plan trong sprint; Low → nice-to-have

---

## Quy trình `/qa run REQ-N` và `/qa run all`

Chạy tests và báo cáo kết quả. Không phân tích drift, không cập nhật matrix.

```bash
# Chạy 1 REQ
cd testing && npx playwright test <spec>.spec.ts --grep "REQ-N"

# Chạy full suite (dùng trước khi đánh 🟢)
cd testing && npx playwright test
```

Sau khi chạy xong:
- Báo pass/fail count per REQ
- Nếu có fail: đọc `testing/artifacts/error-contexts/*.md` → tóm tắt root cause từng test fail
- Hỏi user có muốn `/qa matrix` để sync không

---

## Quy trình `/qa matrix`

> Không tự chạy lại tests — dùng `artifacts/report.json` từ lần chạy gần nhất.

### Bước 1 — Parse kết quả test (dùng script, không Read raw JSON)

```bash
python3 -c "
import json

def walk(suite):
    for spec in suite.get('specs', []):
        ok = spec['tests'][0]['status'] == 'expected'
        print('PASS' if ok else 'FAIL', spec['title'])
    for s in suite.get('suites', []):
        walk(s)

r = json.load(open('testing/artifacts/report.json'))
for suite in r.get('suites', []):
    walk(suite)
"
```

Dùng script này thay vì `Read(artifacts/report.json)` để tiết kiệm token.

### Bước 2 — Map TC → AC

```bash
grep -rn "// REQ-[0-9]*" testing/specs/
```

Tag format `// REQ-N.ACx` trên dòng ngay trên `test(` → biết TC đó cover AC nào.

### Bước 3–5 — Cập nhật matrix

3. Cập nhật cột ✅ Pass / ❌ Fail / 🔵 Not run cho từng REQ
4. Cập nhật Total row + Overall metrics (RC, AC, PC)
5. Đánh giá lại cột GoLive theo tiêu chí đã định nghĩa

---

## Quy trình `/qa audit-tags`

Kiểm tra tính chính xác của `// REQ-N.ACx` tags — phát hiện tag sai hoặc orphan.

### Bước 1 — Extract tất cả tags

```bash
grep -rn "// REQ-[0-9]*\." testing/specs/ | grep -o "REQ-[0-9]*\.AC[0-9]*" | sort -u
```

### Bước 2 — Lấy AC list từ requirements

```bash
grep -n "^- WHEN" .claude/docs/requirements.md
```

Đếm số ACs theo từng REQ để biết range hợp lệ (VD: REQ-1 có AC1–AC6).

### Bước 3 — So sánh & báo cáo

Báo cáo:
- **Orphan tags**: tag `REQ-N.ACx` nhưng AC đó không tồn tại trong requirements
- **Out-of-range tags**: `REQ-1.AC9` khi REQ-1 chỉ có AC1–AC6
- **Untagged tests**: test không có `// REQ-N` tag → không được track trong matrix

---

## Severity của Spec Drift

| Severity | Định nghĩa | Action |
|----------|-----------|--------|
| **High** | Core behavior sai — user bị ảnh hưởng, data integrity risk | Task ngay |
| **Med** | Behavior khác nhưng workaround tồn tại, hoặc edge case | Plan trong sprint |
| **Low** | Text/wording không khớp, không ảnh hưởng behavior | Batch fix |

---

## Nguồn tham chiếu

| File | Vai trò |
|------|---------|
| `testing/artifacts/REQ-Coverage-Matrix.md` | Source of truth cho go-live status |
| `.claude/docs/requirements.md` | Requirement ACs |
| `.claude/docs/design.md` | Design decisions |
| `testing/specs/*.spec.ts` | Test cases |
| `src/lib/*.ts`, `src/components/*.tsx` | Source code |
| `testing/artifacts/report.json` | Latest test results (parse bằng script, không Read raw) |
