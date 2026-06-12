---
description: Tạo và quản lý task trong tasks/ — mỗi task 1 file, index ở _index.md, execute khi user bảo "làm"
---

# /task Skill

Bạn đang thực thi skill `/task` cho project **Chia (bill-buddy)**.

## Bước 1: Xác định hành động

- User **yêu cầu làm việc mới** → **TẠO TASK MỚI**
- User **bảo "làm"** (hoặc tương đương: "proceed", "thực hiện", "ok làm đi") → **EXECUTE TASK**
- User **báo task xong** hoặc bạn vừa hoàn thành implement → **ĐÓNG TASK**
- User **hỏi về task** → đọc `.claude/docs/tasks/_index.md` và trả lời

---

## PHÂN LOẠI TASK

| Type | Khi nào | Full plan | Impact analysis |
|---|---|---|---|
| `feature` | Tính năng mới, thay đổi UX/behavior | Bắt buộc | Đầy đủ |
| `bugfix` | Fix lỗi, sai behavior | Đầy đủ | Bắt buộc Lessons Learned |
| `refactor` | Cải thiện code không đổi behavior | Đầy đủ | Không cần update requirements |
| `quick` | ≤30 lines, 1 file, không có logic mới | Tóm tắt ngắn | Chỉ khi impact != none |

---

## TẠO TASK MỚI

### 1. Chuẩn bị — đọc theo task type (lazy load)

| Task type | Đọc gì |
|---|---|
| `feature` | `_index.md` + targeted sections của `requirements.md` + `design.md` + code liên quan |
| `bugfix` | `_index.md` + targeted sections của `design.md` + code liên quan |
| `refactor` | `_index.md` + code liên quan |
| `quick` | `_index.md` (chỉ cần TASK-ID tiếp theo) |

**Targeted read — không đọc toàn file requirements.md / design.md:**
```bash
# Bước 1: xem section headers
grep -n "^##" .claude/docs/requirements.md
grep -n "^##\|^###" .claude/docs/design.md

# Bước 2: đọc section liên quan qua offset+limit
# (section bắt đầu dòng X, đọc ~60 dòng)
```
Dùng `Read(file, offset=X, limit=60)` — không Read toàn file trừ khi task ảnh hưởng nhiều sections.

Tìm ID tiếp theo:
```bash
ls .claude/docs/tasks/TASK-*.md | sort -V | tail -1
# → lấy số, +1
```

### 2. Viết task vào file riêng

**KHÔNG dùng EnterPlanMode/ExitPlanMode.** Plan đi thẳng vào task file.

**Plan verbosity** (mặc định: slim):
- **slim** — mô tả intent/logic ngắn gọn, không viết code snippet.
- **full** — có code snippet, dùng khi user nói "full plan" hoặc "plan chi tiết".

Tạo file `.claude/docs/tasks/TASK-NNN.md`:

```markdown
## TASK-XXX

**Status:** Pending Approval

**Type:** feature | bugfix | refactor | quick

**Title:** [Tên ngắn gọn]

**Business Goal:** [Tại sao cần làm, giá trị mang lại]

**Requirement References:** REQ-N.X
**Design References:** Components > X

**Impacted Files:**
- `src/path/to/file.tsx`

---

### Approach
[Tại sao chọn cách này, trade-offs, alternatives đã loại]

### Plan
1. [Bước cụ thể — file nào, thay đổi gì, tại sao]
2.
3.

### Acceptance Criteria
- [ ] [Điều kiện kiểm chứng được]
- [ ]

### Docs to Update *(điền khi tạo task, không để trống)*

**requirements.md:**
- `none` — nếu không thêm/sửa AC nào
- Hoặc liệt kê từng AC mới/sửa sẽ thêm vào section REQ-N, ví dụ:
  - REQ-9: WHEN … THEN … (AC mới)

**design.md:**
- `none` — nếu không thêm/sửa mô tả nào
- Hoặc liệt kê section + nội dung sẽ cập nhật, ví dụ:
  - ContactsPage: thêm mô tả component X, hook Y

---
*(Implementation Summary sẽ điền sau khi xong)*
```

Sau đó thêm dòng vào đầu bảng trong `_index.md`:
```markdown
| [TASK-NNN](TASK-NNN.md) | Title | type | Pending Approval | — |
```

### 3. Thông báo
Sau khi viết xong task: *"TASK-XXX đã sẵn sàng. Bảo tôi 'làm' khi muốn thực hiện."*

**Không tự động implement.** Chờ user bảo "làm".

---

## EXECUTE TASK

Khi user bảo "làm" (hoặc tương đương):

0. **In Progress leak check** — trước khi làm bất cứ điều gì:
   ```bash
   grep -rn "Status.*In Progress" .claude/docs/tasks/
   ```
   - Nếu có task khác đang `In Progress`: thông báo ngay, hỏi user muốn làm gì — tiếp tục task cũ, hủy, hay bỏ qua.
   - Không tự đóng task In Progress cũ mà không hỏi.

1. **Bắt buộc: đọc file task** — không dùng context window thay thế:
   ```
   Read(.claude/docs/tasks/TASK-NNN.md)
   ```
   Đọc thẳng file — không cần grep+offset.

2. Đọc kỹ: Approach, Plan, Acceptance Criteria, Impacted Files.
   **Plan snippet là intent, không phải code** — luôn đọc file code thực tế trước khi implement; snippet trong plan có thể stale.

3. **Implement đúng theo những gì đã ghi** — không improvise. Nếu phát hiện plan có vấn đề → thông báo trước, không tự sửa.

4. Cập nhật `Status: In Progress` trong file task.

5. Sau khi xong → chạy **ĐÓNG TASK** ngay.

---

## ĐÓNG TASK

### 1. Phân tích impact
Đọc toàn bộ file đã sửa + file phụ thuộc. Xác định data flow, dependencies, edge cases.

### 2. Cập nhật file task

Edit `TASK-NNN.md`:
```
**Status:** Done

Implementation Summary: [1-3 câu]

Changed Files:
- `path/file.tsx` lines X–Y: [mô tả]

System Impact Analysis:
[Data flow, dependencies, edge cases, ripple effects]

Requirement Impact: none | [REQ cần thêm/sửa]
Design Impact: none | [Section cần update]
Lessons Learned: [Bất ngờ, cạm bẫy]
Completed At: YYYY-MM-DD
```

Cập nhật từng AC:
- `[x]` — verified bằng code review / TypeScript / logic analysis
- `[~] /verify` — cần chạy /verify để xác nhận
- `[-]` — không áp dụng

### 3. Cập nhật `_index.md`

Đổi status trong bảng:
```markdown
| [TASK-NNN](TASK-NNN.md) | Title | type | Done | YYYY-MM-DD |
```

### 3b. Mark Drift Status trong REQ-Coverage-Matrix

Sau khi cập nhật `_index.md`, đọc field `**Requirements:**` trong task meta:

- **Nếu task type = `feature` hoặc `bugfix`** VÀ `Requirements` != `none`:
  - Với mỗi REQ được liệt kê → update cột `Drift Status` trong `testing/artifacts/REQ-Coverage-Matrix.md`:
    ```
    ⚠️ Stale — TASK-NNN
    ```
  - Không cập nhật nếu type = `refactor`, `quick`, hoặc task bản thân là QA task

- **Nếu task là QA task** (type = `refactor` chạy `/qa REQ-N`):
  - Lấy HEAD hash: `git rev-parse --short HEAD`
  - Update Drift Status của REQ đó thành `✅ YYYY-MM-DD @ <hash7> (TASK-NNN)`
  - Hash này là anchor để re-QA sau: `git diff <hash7> -- src/` chỉ show code thay đổi từ lần QA cuối

**Ví dụ:** TASK-030 (feature, `Requirements: REQ-10, REQ-15.AC12`) → sau close:
```
REQ-10: ⚠️ Stale — TASK-030
REQ-15: ⚠️ Stale — TASK-030  ← dù task này nhỏ, vẫn mark để nhắc re-QA
```

> **Rule:** chỉ mark stale khi code behavior thực sự thay đổi (feature/bugfix). Test-only tasks không làm stale.

---

### 4. Update docs — theo task type

**`feature` / `bugfix` có impact → update ngay (không hỏi y/n):**
- Requirement Impact != none → cập nhật `requirements.md`, thêm `<!-- Last updated: TASK-XXX (YYYY-MM-DD) -->`
- Design Impact != none → cập nhật `design.md`, thêm `<!-- Last updated: TASK-XXX (YYYY-MM-DD) -->`

**`refactor` / `quick` có impact → batch, không update ngay:**
- Ghi vào task: `**Doc Update:** pending — [mô tả ngắn]`

**Nếu cả hai "none" → thông báo "Không cần cập nhật docs."**

### 4b. Regression Gate

Chạy trước khi commit. Xác định nhánh dựa trên impact của task:

**Nhánh A — Simple** (`Requirement Impact: none` VÀ `Design Impact: none`):
> Spec không đổi → chỉ verify code changes không break tests hiện có.

1. Map impacted files → spec files:

| Impacted files | Spec cần chạy |
|---|---|
| `src/lib/bills*`, `src/routes/*bills*` | `bills.spec.ts`, `bill-detail.spec.ts` |
| `src/routes/*share*`, `src/lib/share*` | `share.spec.ts` |
| `src/routes/*contacts*`, `src/lib/contact*` | `contacts.spec.ts` |
| `src/routes/*groups*`, `src/lib/group*` | `groups.spec.ts` |
| `src/routes/*settings*`, `src/lib/setting*` | `settings.spec.ts` |
| `src/lib/split*` | `bills.spec.ts`, `bill-detail.spec.ts` |
| Chỉ docs / skills / workflow | _(skip test)_ |

2. Chạy: `cd testing && npx playwright test <spec>.spec.ts`
3. Báo cáo: **X passed / Y failed**

---

**Nhánh B — Complex** (có `Requirement Impact` hoặc `Design Impact`):
> Spec đã thay đổi → TCs hiện có có thể sai hoặc thiếu.

1. Xác định REQs bị ảnh hưởng từ Impact fields
2. `/qa drift REQ-N` cho từng REQ liên quan
3. Nếu phát hiện drift:
   - Drift nhỏ (1–2 TCs) → fix inline ngay
   - Drift lớn → tạo task riêng, ghi `**Regression Note:** pending TASK-NNN`
4. Chạy: `cd testing && npx playwright test <spec>.spec.ts`
5. Báo cáo: **X passed / Y failed**

---

**Nếu có test fail — đề xuất 3 phương án, hỏi user trước khi làm:**

| Phương án | Khi nào dùng |
|---|---|
| **(A) Fix source code** | Code mới gây regression thực sự — behavior sai |
| **(B) Fix test case** | TC assert sai behavior sau spec change — test cần update |
| **(C) Skip có lý do** | Test fragile / môi trường / ngoài scope task này — ghi rõ lý do vào task |

> Không tự chọn phương án. Trình bày đủ 3 options → chờ user quyết định.

---

### 5. Đề xuất commit git (cần user confirm)

Hỏi user: **"Commit thay đổi này lên git? (y/n)"**

**Nếu confirm:**
1. `git add <files đã thay đổi> && git commit -m "..."`
2. Lưu vào task: `**Git Commit:** <hash7> — "<subject>"`

**Nếu từ chối:** ghi `**Git Commit:** skipped`.

---

**Commit message format:**

*quick / refactor:*
```
fix/refactor(scope): mô tả ngắn (TASK-XXX)
```

*bugfix:*
```
fix(scope): mô tả ngắn (TASK-XXX)

Root cause: [ngắn gọn]
Fix: [thay đổi chính]
```

*feature:*
```
feat(scope): mô tả ngắn (TASK-XXX)

[Business goal — 1-2 câu]

Changes:
- [Component/file chính: thay đổi gì]

Impact: [Requirement/Design impact]

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

Scope = tên module: `bills`, `contacts`, `groups`, `auth`, `ai`, `layout`, `workflow`...

---

## QUICK FIX

Thay đổi ≤30 lines, 1 file, không có logic mới — tạo task gọn và implement luôn không cần chờ approve:

```markdown
## TASK-XXX (Quick Fix)

**Status:** Done
**Type:** quick
**Title:** [Mô tả ngắn]
**Changed:** `path/to/file.tsx` lines X–Y: [mô tả]
**Impact:** none | minor — [lý do]
**Git Commit:** <hash7> — "<subject>" | skipped
**Completed At:** YYYY-MM-DD
```

---

## ARCHIVE

Khi `_index.md` có > 20 task Done:
1. Tạo thư mục `.claude/docs/tasks/archive/` nếu chưa có
2. Move file TASK-NNN.md Done cũ hơn 60 ngày vào `archive/`
3. Cập nhật `_index.md`: đổi link thành `archive/TASK-NNN.md`
