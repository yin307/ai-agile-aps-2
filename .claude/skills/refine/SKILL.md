---
description: Brainstorm + làm rõ yêu cầu mới trước khi tạo task implement
---

# /refine Skill

Chạy khi user đưa ra ý tưởng/yêu cầu mới còn mơ hồ — trước khi tạo bất kỳ task nào.

**Mục tiêu:** Đi từ rough idea → requirement rõ ràng (ACs) → update req/design → sẵn sàng tạo task.

---

## Khi nào dùng `/refine`

| Situation | Action |
|---|---|
| Tính năng mới chưa rõ UX/behavior/scope | ✅ dùng `/refine` |
| Sửa nhỏ ≤30 lines đã rõ ràng | ❌ tạo quick task thẳng |
| Bugfix đã rõ root cause | ❌ tạo bugfix task thẳng |
| Refactor nội bộ, không thay đổi behavior | ❌ tạo refactor task thẳng |

---

## Bước 1: Thu thập context

Đọc song song trước khi hỏi:
```
Read(.claude/docs/requirements.md)   — ACs hiện có, scope đã định nghĩa
Read(.claude/docs/design.md)         — quyết định design đã có
```

Mục đích: tránh hỏi những gì đã được định nghĩa, và hiểu yêu cầu mới fit vào đâu.

---

## Bước 2: Hỏi làm rõ (2–4 câu)

Câu hỏi phải **behavior-focused**, không phải implementation-focused:

**Câu hỏi tốt:**
- "Khi nào tính năng này trigger? User làm gì để bắt đầu?"
- "Kết quả user thấy sau khi thực hiện là gì?"
- "Edge case: nếu [điều kiện X] xảy ra, app làm gì?"
- "Scope: làm trong task này hay để sau?"

**Câu hỏi tránh:**
- "Dùng REST hay GraphQL?" (implementation detail)
- "Lưu vào table nào?" (implementation detail)
- "Component nào hiển thị?" (implementation detail — tôi tự quyết sau)

Giữ ≤4 câu mỗi lượt. Nếu cần hỏi thêm → hỏi vòng tiếp theo.

---

## Bước 3: Iterate cho đến khi rõ

Vòng lặp:
1. User trả lời
2. Tôi đề xuất approach bằng ngôn ngữ behavior: "Như vậy flow sẽ là: WHEN user làm X → THEN app làm Y. Đúng không?"
3. User confirm hoặc chỉnh
4. Lặp lại cho đến khi **cả hai đồng ý**

Khi đủ rõ → xuất **Requirement Draft**:

```
## Requirement Draft — [tên tính năng]

### Behavior
- WHEN [trigger] THEN [outcome]
- WHEN [edge case] THEN [fallback behavior]
...

### Out of scope (lần này)
- [điều không làm]
```

Hỏi user: *"Draft này đúng chưa? Có gì cần chỉnh không?"*

---

## Bước 4: Update requirements.md + design.md

Sau khi user confirm draft:

**requirements.md:**
- Xác định REQ section phù hợp (hoặc tạo REQ mới nếu là domain mới)
- Thêm ACs mới vào đúng section
- Dùng format AC hiện tại trong file

**design.md:**
- Xác định section liên quan
- Thêm design decision nếu có quyết định quan trọng (UX pattern, data flow, constraint)
- Không thêm implementation detail

Cập nhật **ngay**, không cần confirm riêng (như rule 4 trong CLAUDE.md).

---

## Bước 5: Hỏi tạo task implement

Sau khi update docs:

> "Yêu cầu đã rõ và đã update vào requirements/design. Tạo task implement không?"

- **Yes** → tạo TASK-NNN theo flow chuẩn:
  - Đọc impacted files TRƯỚC khi viết Impact Analysis
  - Plan đầy đủ (slim style mặc định)
  - Docs to Update phải có nội dung cụ thể
- **No** → dừng. Req/design đã được update — task có thể tạo sau bất kỳ lúc nào.

---

## Nguyên tắc

- **Behavior over implementation** — làm rõ WHAT và WHY, không phải HOW
- **Iterate, không assume** — đừng viết draft dựa trên 1 câu mô tả mơ hồ
- **Docs trước task** — requirements.md và design.md phải update TRƯỚC khi tạo TASK-NNN
- **Không expand scope ngầm** — nếu user không đề cập edge case, hỏi rõ thay vì tự quyết
