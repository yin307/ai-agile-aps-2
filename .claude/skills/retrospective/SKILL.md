---
description: Tổng kết session — tìm bài học, ghi memory, patch SKILL nếu cần
---

# /retrospective Skill

Chạy khi user gọi `/retrospective` — thường vào cuối session hoặc sau một loạt task.

---

## Bước 1: Thu thập context session

Đọc song song:
```
Read(.claude/docs/tasks/_index.md)          — tasks đã làm trong session
Read(~/.claude/projects/.../memory/MEMORY.md) — memory hiện có
```

Nhìn lại conversation hiện tại để nhận diện:
- Lỗi nào bị user catch ("tại sao bạn không...", "bạn miss...", "sao lại...")
- Rule nào bị vi phạm (tạo task, plan trước, docs update...)
- Pattern nào lặp lại nhiều lần

---

## Bước 2: Phân loại lessons

Với mỗi điều quan sát được, hỏi:

**Đáng ghi memory không?**
- Là correction từ user → **yes**
- Là confirmation user approve approach lạ → **yes**
- Là implementation detail / task cụ thể → **no**
- Đã có memory tương tự → **update** thay vì tạo mới

**Cần patch SKILL không?**
- Rule bị vi phạm do SKILL chưa đủ rõ → patch SKILL
- Rule đã có nhưng tôi không follow → ghi memory, không patch SKILL

---

## Bước 3: Ghi memory (nếu có)

Với mỗi lesson mới:
1. Tạo hoặc update file trong `~/.claude/projects/.../memory/`
2. Update `MEMORY.md` index
3. Format: rule → **Why:** → **How to apply:**

---

## Bước 4: Patch SKILL (nếu cần)

Chỉ patch khi SKILL thực sự thiếu/mơ hồ — không phải khi tôi đơn giản là không đọc kỹ.

---

## Bước 5: Output

Format ngắn gọn:

```
## Retrospective — YYYY-MM-DD

### Làm tốt
- [điều cụ thể]

### Đã miss / được sửa
- [lỗi gì]: [bài học] → ghi vào [file]

### SKILL updates
- [file]: [thay đổi gì] | none

### Không cần action
- [điều OK]
```

Nếu không có gì đáng ghi: **"Không có lesson mới trong session này."**

---

## Nguyên tắc

- **Honest over polite** — nếu làm nhiều lỗi, nói thẳng
- **Specific over vague** — "miss tạo task trước implement" tốt hơn "cần cẩn thận hơn"
- **Action over observation** — mỗi lesson phải kèm hành động cụ thể
- **Không ghi ephemeral** — task details, code snippets không thuộc memory
