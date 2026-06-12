---
description: Sinh và cập nhật design.md cho project Chia — phân tích architecture hiện tại hoặc ripple effect từ task vừa xong
---

# /design Skill

Bạn đang thực thi skill `/design` cho project **Chia (bill-buddy)**.

## Bước 1: Xác định chế độ

Kiểm tra `.claude/docs/design.md` có tồn tại chưa:
- **Chưa có** → chạy chế độ **KHỞI TẠO**
- **Đã có** → chạy chế độ **CẬP NHẬT**

---

## Chế độ KHỞI TẠO

### Đọc để hiểu hệ thống:
1. `CLAUDE.md` — stack, architecture overview, conventions
2. `src/routes/_authenticated.tsx` — layout, navigation, AI panel
3. `src/routes/_authenticated/bills.index.tsx`, `bills.$id.tsx`
4. `src/routes/share.$token.tsx`
5. `src/routes/api/ai-chat.ts`
6. `src/lib/*.functions.ts`
7. `src/lib/split.ts`, `format.ts`
8. `src/components/bill-form.tsx`, `ai-chat.tsx`
9. `src/integrations/supabase/`
10. `supabase/migrations/`
11. `.claude/docs/requirements.md` nếu đã có

### Sinh `design.md`:
Dùng `.claude/template/design.template.md` làm format. Thêm annotation khởi tạo vào mỗi section chính:
```markdown
### BillsPage (...)
<!-- Last updated: khởi tạo (YYYY-MM-DD) -->
```

Ghi vào `.claude/docs/design.md`.

---

## Chế độ CẬP NHẬT

### Đọc context:
1. `.claude/docs/design.md` — dùng targeted read: grep headers trước, đọc section liên quan qua offset+limit
   ```bash
   grep -n "^##\|^###" .claude/docs/design.md
   ```
2. `.claude/docs/tasks/_index.md` — task gần nhất Status: Done, đọc file `tasks/TASK-NNN.md`:
   - `Changed Files`
   - `System Impact Analysis`
   - `Design Impact`
3. **Đọc toàn bộ từng file đã thay đổi** — không chỉ đọc diff
4. **Đọc các file phụ thuộc**: file nào import/gọi đến file đã sửa?
5. Trace data flow qua toàn hệ thống liên quan đến thay đổi

### Phân tích ripple effect:
- Component nào **thay đổi interface/behavior**?
- Architecture flow nào **không còn chính xác**?
- Correctness Property nào **bị vi phạm hoặc cần cập nhật**?
- Data Model nào **thay đổi**?
- Business Logic nào **thay đổi**?

### Cập nhật file trực tiếp (không cần user confirm):
- Sửa nội dung section
- Thêm/cập nhật annotation: `<!-- Last updated: TASK-XXX (YYYY-MM-DD) -->`
  vào ngay dưới heading của section được sửa
- Ghi vào `.claude/docs/design.md`
- Thông báo ngắn: *"Đã cập nhật design.md: [liệt kê section nào sửa/thêm]"*
