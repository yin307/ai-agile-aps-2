# /workflow-review Skill

Phân tích meta về SDLC workflow hiện tại: điểm mạnh, điểm yếu, nghẽn cổ chai, chi phí effort và token. Dùng để tìm cơ hội tối ưu — không phải review code hay requirements.

**Khác `/retrospective`:** retro là per-session lesson capture (WHAT happened); workflow-review là meta-analysis định kỳ toàn bộ system (WHY it's slow/expensive và HOW to fix).

## Subcommands

| Command | Action |
|---|---|
| `/workflow-review` | Full analysis: distribution, strengths, weaknesses, cost map, top 5 recs |
| `/workflow-review --focus tokens` | Chỉ token cost analysis |
| `/workflow-review --focus effort` | Chỉ human effort bottlenecks |
| `/workflow-review --since TASK-NNN` | Phân tích từ task chỉ định trở đi |

## Khi nào dùng

- **Sau mỗi 20–30 tasks** — workflow drift detection (SDLC chính nó cũng drift)
- **Khi session tốn nhiều vòng lặp** — tasks liên tục cần Plan N+1, locator debug nhiều lần
- **Trước khi thêm SKILL mới** — xem gap thực sự ở đâu, tránh thêm skill nhưng bottleneck nằm chỗ khác
- **Khi token/session tăng đột biến** — tìm nguyên nhân

---

## Bước 1 — Thu thập dữ liệu (đọc song song)

```bash
# Task distribution và types
Read(.claude/docs/tasks/_index.md)

# Feedback patterns từ sessions trước
Read(memory/MEMORY.md)

# QA health: coverage, GoLive, drift status
Read(testing/artifacts/REQ-Coverage-Matrix.md)

# Đếm tasks theo type từ task files
grep -rh "^\*\*Type:\*\*" .claude/docs/tasks/TASK-*.md 2>/dev/null | sort | uniq -c

# Tasks có nhiều iterations → bottleneck signal
grep -rl "### Plan — Iteration [2-9]" .claude/docs/tasks/ 2>/dev/null
```

Optional (khi cần depth hơn):
```bash
# Xem SKILL file sizes (proxy cho complexity)
wc -l .claude/skills/*/SKILL.md | sort -rn

# Tasks done gần đây nhất (để baseline "since")
head -20 .claude/docs/tasks/_index.md
```

---

## Bước 2 — Phân tích 4 chiều

### 2a. Activity Distribution

Đếm tasks theo type từ `_index.md`, tính %:

```
feature: N  (X%)
bugfix:  N  (X%)
refactor:N  (X%)
quick:   N  (X%)
qa-full: N  (X%)
TOTAL:   N
```

Nếu `--since TASK-NNN`: chỉ đếm tasks từ đó trở đi.

### 2b. Token Cost Estimation

Bảng tham chiếu cost per activity type:

| Activity | Est. tokens | Breakdown chi phí |
|----------|-------------|-------------------|
| quick task | 5–15K | 1 grep, 1 edit, 1 commit |
| bugfix task | 20–60K | grep + 3–5 reads + fix + test run |
| refactor task | 30–80K | explore + plan + multi-file edit |
| feature task | 60–150K | Explore agent + Plan agent + implement + docs update |
| `/qa full` per REQ | 80–200K | drift scan (4 reads × N ACs) + fix loop + suite run |
| Full test suite run (83 TCs) | 30–60K | chạy xong + parse output + error-context reads |
| Plan mode round-trip rejected | 15–30K | extra context accumulation per ExitPlanMode rejection |
| Screenshot debug loop | 20–40K per iter | read image + diagnose + fix + rerun |
| beforeAll/locator debug | 30–80K per iter | multiple run-fail-read-fix cycles |

Tính **tổng ước tính**:
```
Tổng = Σ (count(type) × avg_tokens(type))
```

### 2c. Effort / Vòng lặp Analysis — Human bottlenecks

Nhìn vào signals:

| Signal | Cách detect | Meaning |
|--------|-------------|---------|
| `### Plan — Iteration 2+` trong task | `grep -rl "Iteration [2-9]"` | Fix loop nhiều vòng → wasted effort |
| Pre-existing failures không được fix | Matrix: REQ-9/10/11 🟡 nhiều sessions | Noise che regression, tốn debug |
| Test suite chạy 16+ phút | wall time full suite | Slow feedback loop |
| Steps cần screenshot | `testing/SKILL.md` Gotchas | Visual dependency, không thể automate |
| Matrix update thủ công | Không có script | Error-prone, tốn ~5K tokens mỗi lần |

### 2d. MEMORY Pattern Analysis

Từ `memory/MEMORY.md`:
- Mỗi `feedback` entry = SDLC gap đã được catch
- Nếu cùng loại feedback xuất hiện nhiều lần → SKILL vẫn chưa đủ
- Feedback về "làm trước khi có task" hay "không đọc task file" = workflow compliance issue

---

## Bước 3 — Output Report

Xuất ra conversation VÀ lưu file `testing/artifacts/workflow-review-YYYY-MM-DD.md`:

```markdown
## Workflow Review — YYYY-MM-DD
(TASK-001 → TASK-NNN | N tasks phân tích)

---

### 📊 Activity Distribution

| Type     | Count | %  | Est. avg tokens | Total est.  |
|----------|-------|----|-----------------|-------------|
| feature  |       |    | 100K            |             |
| bugfix   |       |    | 40K             |             |
| refactor |       |    | 50K             |             |
| quick    |       |    | 10K             |             |
| qa-full  |       |    | 150K            |             |
| **Total**|       |100%| —               | **~X.XM**   |

---

### 💪 Điểm mạnh

- [Cụ thể + evidence: "Task tracking via TASK-NNN.md → zero lost context across sessions — mọi Plan/AC/impl đều được lưu persistent"]
- [...]

---

### ⚠️ Điểm yếu / Nghẽn cổ chai

| Area | Vấn đề cụ thể | Impact | Est. tokens wasted |
|------|---------------|--------|--------------------|
|      |               |        |                    |

---

### 💰 Token Cost Map (top 5 expensive activities)

| Activity | Cost/occurrence | Occurrences | Total est. | Reducible? |
|----------|----------------|-------------|------------|------------|
|          |                |             |            |            |

---

### 🔧 Top 5 Recommendations
*(Ranked: Impact ÷ Effort × Feasibility)*

1. **[Tên ngắn gọn]**  
   Vấn đề: [cụ thể]  
   Fix: [action cụ thể]  
   Saves: ~XK tokens/occurrence | Effort: Low/Med/High

2. ...

---

### Action Items

| Priority | Action | Loại | Effort |
|----------|--------|------|--------|
| 🔴 High | Patch SKILL: [file] — [thay đổi] | SKILL patch | Low |
| 🟡 Med | Tạo task: [description] | Task | Med |
| 🟢 Low | Accept as-is: [rationale] | — | — |
```

---

## Nguyên tắc

- **Numbers over adjectives** — "tiết kiệm ~40K tokens/session" tốt hơn "cải thiện đáng kể"
- **Traceability** — mỗi finding phải link về TASK-NNN cụ thể, MEMORY entry, hoặc SKILL section
- **Max 5 recommendations** — ưu tiên nghiêm, không liệt kê exhaustive; nếu có >5 → rank và cắt
- **Cost/benefit honest** — nếu fix tốn 50K tokens nhưng chỉ tiết kiệm 5K/lần → nói rõ ROI âm, không recommend
- **Không tự sửa** — report chỉ đề xuất; SKILL patches và tasks được tạo riêng sau khi user confirm
