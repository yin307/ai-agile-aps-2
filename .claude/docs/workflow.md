# Workflow — Chia (Bill Buddy)

> Tài liệu này mô tả quy trình phát triển và kiểm thử của project Chia.  
> Mục tiêu: mọi thành viên team đều hiểu rõ luồng làm việc, artifact nào tồn tại, và cách đảm bảo chất lượng.

---

## 1. Triết lý — Documentation-Driven Development

**Nguyên tắc cốt lõi:** Viết tài liệu trước, code sau.

Mọi thay đổi đều đi qua 3 câu hỏi:
1. **Requirement** — Tính năng này phục vụ nhu cầu gì của user?
2. **Design** — Chúng ta sẽ implement như thế nào?
3. **Task** — Công việc cụ thể là gì, và khi nào gọi là xong?

Lợi ích:
- Không code những thứ không cần thiết
- Mọi người hiểu cùng một bức tranh
- Dễ onboard thành viên mới
- Audit trail đầy đủ (tại sao quyết định X, không phải Y)

---

## 2. Artifacts — Tài liệu cốt lõi

```
.claude/docs/
├── requirements.md          ← WHAT: Yêu cầu nghiệp vụ, Acceptance Criteria
├── design.md                ← HOW: Kiến trúc, component, data flow
├── workflow.md              ← (file này)
└── tasks/
    ├── _index.md            ← Danh sách tất cả tasks
    ├── TASK-001.md          ← Chi tiết từng task
    └── ...

testing/artifacts/
└── REQ-Coverage-Matrix.md  ← Trạng thái QA + go-live readiness
```

### 2.1 `requirements.md`

Mỗi REQ có cấu trúc:

```
### REQ-N: [Tên tính năng]

User Story: Là một [role], tôi muốn [hành động] để [mục đích].

Acceptance Criteria:
- WHEN [điều kiện] THEN [kết quả mong đợi]   ← AC1
- WHEN [điều kiện] THEN [kết quả mong đợi]   ← AC2
...
```

Mỗi AC là 1 điều kiện kiểm chứng được — cơ sở để viết test case.

### 2.2 `design.md`

Mô tả implementation decisions: component nào xử lý logic gì, data flow, state management, edge cases. Cập nhật khi behavior thay đổi.

### 2.3 Tasks

Mỗi task có:
- **Approach**: Tại sao chọn cách này, alternatives đã loại
- **Plan**: Các bước cụ thể
- **Acceptance Criteria**: Checklist kiểm tra khi xong
- **Implementation Summary**: Điền sau khi implement
- **Lessons Learned**: Bất ngờ, cạm bẫy (bắt buộc với bugfix)

### 2.4 `REQ-Coverage-Matrix.md`

| Cột | Ý nghĩa |
|---|---|
| Covered | Số AC có ít nhất 1 automated test |
| ⬜ Gap | AC chưa có test |
| ✅ Pass | AC có test và test đang pass |
| ❌ Fail | AC có test nhưng đang fail |
| 🔵 Not run | AC có test nhưng chưa chạy trong lần run gần nhất |
| GoLive | 🟢/🟡/🔴/⬛ — trạng thái sẵn sàng ra mắt |

---

## 3. Development Workflow

### Vòng lặp tổng quát

```
┌─────────────────────────────────────────────────────────┐
│                   DEVELOPMENT LOOP                       │
│                                                          │
│  Yêu cầu mới                                            │
│      │                                                   │
│      ▼                                                   │
│  [1] Tạo Task (plan)  ──── Chờ approve ────►  Từ chối  │
│      │                                                   │
│      │ Approved                                          │
│      ▼                                                   │
│  [2] Implement                                           │
│      │                                                   │
│      ▼                                                   │
│  [3] Đóng Task                                          │
│      ├── Cập nhật requirements.md (nếu cần)             │
│      ├── Cập nhật design.md (nếu cần)                   │
│      ├── [4b] REGRESSION GATE ◄─────────────────────┐  │
│      │         │                                     │  │
│      │    Simple task          Complex task          │  │
│      │    (no spec change)     (spec changed)        │  │
│      │         │                    │                │  │
│      │    Chạy spec           /qa drift REQs         │  │
│      │    liên quan           liên quan → fix TCs    │  │
│      │         │                    │                │  │
│      │         └─────────┬──────────┘                │  │
│      │                   ▼                           │  │
│      │             All pass? ──── Fail ──► A/B/C ───┘  │
│      │                   │                              │
│      └── Commit git ◄────┘                             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Bước 1 — Tạo Task

Mỗi yêu cầu → 1 file `TASK-NNN.md` với:

```markdown
## TASK-021

Status: Pending Approval
Type: feature | bugfix | refactor | quick

Business Goal: [Tại sao cần làm]
Impacted Files: [Danh sách files]

Approach: [Lý do chọn cách này]
Plan: [Các bước cụ thể]
Acceptance Criteria: [ ] ...
```

**Task types:**

| Type | Khi nào dùng | Plan detail |
|---|---|---|
| `feature` | Tính năng mới | Full — bao gồm impact analysis |
| `bugfix` | Fix lỗi | Full — bắt buộc Lessons Learned |
| `refactor` | Cải thiện code, không đổi behavior | Full |
| `quick` | ≤30 lines, 1 file | Tóm tắt ngắn, implement luôn |

**Quy tắc:** Không implement khi chưa có task được approve.

### Bước 2 — Implement

- Đọc lại task file trước khi code (không dựa vào memory)
- Implement đúng plan, không improvise
- Nếu phát hiện plan sai → thông báo trước, không tự sửa im lặng

### Bước 3 — Đóng Task

Checklist khi đóng:
- [ ] Điền Implementation Summary
- [ ] Điền Changed Files + System Impact
- [ ] Cập nhật `requirements.md` nếu behavior thay đổi
- [ ] Cập nhật `design.md` nếu architecture thay đổi
- [ ] **[4b] Regression Gate** — chạy tests trước khi commit
- [ ] Commit git với message đúng format
- [ ] Update `_index.md` status → Done

### Bước 3b — Regression Gate (chi tiết)

**Xác định nhánh:**

| Nhánh | Điều kiện | Hành động |
|---|---|---|
| **Simple** | `Requirement Impact: none` VÀ `Design Impact: none` | Chạy spec files liên quan đến impacted files |
| **Complex** | Có bất kỳ impact nào | `/qa drift` REQs liên quan → đánh giá TCs → chạy tests |

**File mapping (Simple task):**

| Files thay đổi | Spec cần chạy |
|---|---|
| `src/lib/bills*`, `src/routes/*bills*` | `bills.spec.ts`, `bill-detail.spec.ts` |
| `src/routes/*share*` | `share.spec.ts` |
| `src/routes/*contacts*` | `contacts.spec.ts` |
| `src/routes/*groups*` | `groups.spec.ts` |
| `src/routes/*settings*` | `settings.spec.ts` |
| `src/lib/split*` | `bills.spec.ts`, `bill-detail.spec.ts` |
| Chỉ docs / workflow | _(skip)_ |

**Nếu có test fail — 3 phương án:**

- **(A) Fix source code** — code mới gây regression thực sự
- **(B) Fix test case** — TC assert sai sau spec change
- **(C) Skip có lý do** — test fragile / ngoài scope / môi trường

> Không tự quyết. Trình bày đủ 3 options → chờ user chọn.

---

## 4. QA Workflow

### Vòng lặp QA

```
┌──────────────────────────────────────────────────────────┐
│                     QA LOOP                              │
│                                                          │
│  Chọn REQ cần review                                    │
│      │                                                   │
│      ▼                                                   │
│  [1] Drift Scan        ← So sánh req ↔ code ↔ tests     │
│      │                                                   │
│      ├── Phát hiện issue?                               │
│      │       │ Có                                        │
│      │       ▼                                           │
│      │   Tạo Task → Fix                                 │
│      │                                                   │
│      ▼                                                   │
│  [2] Run Tests         ← Chạy Playwright tests          │
│      │                                                   │
│      ▼                                                   │
│  [3] Sync Matrix       ← Cập nhật Coverage Matrix       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Spec Drift — 4 loại

| Loại | Mô tả | Ví dụ thực tế |
|---|---|---|
| **Req → Code** | Code làm khác requirement | TASK-012: req nói `floor`, code dùng `ceil` |
| **Req → TC** | Test assert sai behavior | Test check floor nhưng code đã đổi sang ceil |
| **Coverage Gap** | AC có trong req nhưng không có test | AC3 sort, AC7 focus refresh |
| **Orphan TC** | Test tồn tại nhưng AC tương ứng đã bị xóa | Tag `REQ-1.AC9` khi REQ-1 chỉ có AC1–AC6 |

### Go-Live Criteria

| Symbol | Nghĩa | Điều kiện |
|---|---|---|
| 🟢 Ready | Sẵn sàng ship | 100% *testable* ACs có test + tất cả pass + không có drift |
| 🟡 Partial | Đang tiến hành | Không có ❌, nhưng còn gap hoặc test chưa chạy |
| 🔴 Blocked | Chưa thể ship | Có ❌ fail hoặc spec drift nghiêm trọng |
| ⬛ Skip | Ngoài scope | REQ không thể automate (AI, responsive, RLS) |

> **Lưu ý:** AC được đánh ⏭ (intentional skip) không tính vào go-live blocker.

### Severity của drift/issue

| Severity | Định nghĩa | Hành động |
|---|---|---|
| **High** | Core behavior sai, user bị ảnh hưởng | Task ngay |
| **Med** | Behavior khác nhưng workaround tồn tại | Plan trong sprint |
| **Low** | Text/wording không khớp, không ảnh hưởng behavior | Batch fix |

---

## 5. Automated Testing

### Stack

- **Framework:** Playwright (end-to-end, headless Chromium)
- **Pattern:** Page Object Model (POM) — tách selector logic ra khỏi test logic
- **Auth:** `supabaseAuth` fixture — authenticated Supabase client cho data setup
- **Cleanup:** `cleanupBills`, `cleanupContacts` fixtures — xóa test data sau mỗi test

### Cấu trúc

```
testing/
├── specs/               ← Test files, 1 file per feature area
│   ├── bills.spec.ts    ← REQ-1, REQ-2, REQ-4
│   ├── bill-detail.spec.ts  ← REQ-3, REQ-5, REQ-6, CP-1/2/7
│   ├── share.spec.ts    ← REQ-7, REQ-8
│   ├── contacts.spec.ts ← REQ-9
│   ├── groups.spec.ts   ← REQ-10, CP-9
│   └── settings.spec.ts ← REQ-11
├── pages/               ← Page Object Model
│   ├── bills-page.ts
│   ├── bill-form.ts
│   └── ...
├── fixtures/
│   └── test.ts          ← Custom fixtures (supabaseAuth, cleanupBills, ...)
└── artifacts/
    ├── report.json      ← Latest test results (Playwright JSON reporter)
    └── REQ-Coverage-Matrix.md
```

### Tag convention

Mỗi test **bắt buộc** có tag comment trên dòng `test(`:

```typescript
// REQ-2.AC3 — sort by column name asc → desc
test("sort theo tên bill asc rồi desc", async ({ page }) => { ... });
```

Tag format: `// REQ-N.ACx` — dùng để track coverage trong matrix.

### Chạy tests

```bash
cd testing

# Chạy 1 REQ
npx playwright test bills.spec.ts --grep "REQ-2"

# Chạy 1 spec file
npx playwright test bills.spec.ts

# Chạy full suite (trước khi đánh 🟢 cho bất kỳ REQ nào)
npx playwright test

# Xem trace khi fail
npx playwright show-trace test-results/.../trace.zip
```

---

## 6. Metrics

### 3 chỉ số coverage

| Metric | Công thức | Ý nghĩa |
|---|---|---|
| **RC** — Requirement Coverage | AC có ≥1 TC / Total AC | Bao nhiêu % yêu cầu đã được test |
| **AC** — Automation Coverage | AC có automated TC / Total AC | = RC vì 100% tests đều là Playwright |
| **PC** — Pass Coverage | AC có TC pass gần nhất / Total AC | Bao nhiêu % yêu cầu đang xanh |

> PC thấp không có nghĩa là nhiều lỗi — có thể chỉ là chưa chạy test gần đây (🔵).

### Trạng thái hiện tại _(2026-06-06)_

| Metric | Covered / Total | % |
|---|---|---|
| Requirement Coverage | 43 / 70 AC | 61% |
| Automation Coverage | 43 / 70 AC | 61% |
| Pass Coverage | 16 / 70 AC | 23% ⚠️ chưa chạy full suite |

---

## 7. Commit Convention

### Format

```
<type>(<scope>): <mô tả ngắn> (TASK-NNN)

[Body — optional cho feature/bugfix]

Co-Authored-By: ...
```

**Types:** `feat` | `fix` | `refactor` | `docs` | `test`

**Scopes:** `bills` | `contacts` | `groups` | `auth` | `ai` | `layout` | `workflow` | `qa`

### Ví dụ

```
feat(bills): equal split làm tròn lên hàng nghìn VND (TASK-012)

fix(qa): REQ-2 — fix 3 drift + thêm 3 TC còn thiếu (TASK-020)

refactor(workflow): testing SKILL — thêm Test Gotchas section (TASK-021)
```

---

## 8. Known Gaps & Roadmap

### Gaps hiện tại

| Gap | Risk | Ghi chú |
|---|---|---|
| Không có CI/CD | 🔴 High | Tests chỉ chạy thủ công — production có thể broken giữa 2 session |
| ~~Không có regression gate~~ | ✅ Done | Simple: chạy spec liên quan. Complex: /qa drift → fix → chạy |
| Coverage matrix update thủ công | 🟡 Med | Dễ quên sync sau khi chạy tests |
| QA reactive, không proactive | 🟡 Med | Drift phát hiện sau khi code xong |
| Không có release checklist | 🟡 Med | Không rõ khi nào đủ điều kiện ship |
| REQ-12/13/14 ngoài scope automation | 🟢 Low | Intentional skip — không block ship |

### Quick wins nếu muốn cải thiện

1. **Regression gate** — Thêm vào task close: chạy spec file liên quan trước khi commit
2. **`/qa run all` định kỳ** — Chạy full suite sau mỗi feature lớn, sync matrix
3. **Release checklist** — Tất cả testable REQs đều 🟢 + full suite pass → ship

---

## 9. Common Pitfalls (Test Gotchas)

Các lỗi hay gặp khi viết tests cho codebase này:

### Bill auto-complete khi chỉ có owner member

Owner member luôn có `paid=true`. Nếu bill chỉ có owner → tất cả members đã paid → bill tự chuyển sang `"done"`. Khi cần bill ở `"waiting"`, phải add ít nhất 1 non-owner member.

### `supabaseAuth.insert` không hiện trên page

RLS không auto-set `owner_id` khi insert trực tiếp. Luôn truyền `owner_id: authData.user!.id` explicit.

### `getByRole("button")` không tìm thấy

AI chat panel dùng `aria-modal` → main content bị `aria-hidden`. Dùng `page.locator("button", { hasText: /.../ })` thay thế.

### Unicode mismatch trong POM labels

`"Đã hủy"` (ủ, U+1EE7) ≠ `"Đã huỷ"` (ỷ, U+1EF7) — nhìn giống nhau nhưng Playwright không match. Luôn grep source code để lấy đúng string trước khi viết vào POM.

---

## 10. Onboarding Checklist cho thành viên mới

- [ ] Đọc `CLAUDE.md` — tổng quan project và rules
- [ ] Đọc `CLAUDE.reference.md` — stack, DB schema, CLI commands
- [ ] Đọc `CLAUDE.conventions.md` — code conventions
- [ ] Đọc `.claude/docs/requirements.md` — hiểu toàn bộ tính năng
- [ ] Đọc `testing/artifacts/REQ-Coverage-Matrix.md` — trạng thái QA hiện tại
- [ ] Chạy `cd testing && npx playwright test` để verify môi trường
- [ ] Đọc `.claude/docs/tasks/_index.md` — nắm bắt công việc đang làm

---

_Tài liệu này được cập nhật khi workflow thay đổi. Last updated: 2026-06-06_
