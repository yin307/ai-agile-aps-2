---
description: Sinh và cập nhật requirements.md cho project Chia — phân tích hệ thống hiện tại hoặc impact từ task vừa xong
---

# /requirements Skill

Bạn đang thực thi skill `/requirements` cho project **Chia (bill-buddy)**.

## Bước 1: Xác định chế độ

Kiểm tra `.claude/docs/requirements.md` có tồn tại chưa:
- **Chưa có** → chạy chế độ **KHỞI TẠO**
- **Đã có** → chạy chế độ **CẬP NHẬT**

---

## Chế độ KHỞI TẠO

### Đọc để hiểu hệ thống:
1. `CLAUDE.md` — tổng quan project, stack, conventions
2. `src/routes/` — tất cả routes (authenticated + public)
3. `src/lib/*.functions.ts` — server functions và business logic
4. `src/components/bill-form.tsx`, `src/components/ai-chat.tsx`
5. `supabase/migrations/` — schema DB
6. `.claude/docs/design.md` nếu đã có (để lấy Design References)

### Sinh `requirements.md`:
- Dùng `.claude/template/requirements.template.md` làm format mẫu
- **Introduction**: mô tả project Chia, phạm vi toàn bộ app
- **Glossary**: định nghĩa các thuật ngữ domain
- **Requirements**: mỗi requirement bao gồm:
  - User Story (As a [Owner/Visitor/AI], I want..., so that...)
  - **Design References** trỏ tới section trong design.md (nếu đã có)
  - Acceptance Criteria dạng WHEN/IF/THEN
  - `<!-- Last updated: khởi tạo (YYYY-MM-DD) -->`
- **Correctness Properties**: các invariant quan trọng
- Ghi vào `.claude/docs/requirements.md`

---

## Chế độ CẬP NHẬT

### Đọc context:
1. `.claude/docs/requirements.md` — dùng targeted read: grep headers trước, đọc section liên quan qua offset+limit
   ```bash
   grep -n "^### REQ-" .claude/docs/requirements.md
   ```
2. `.claude/docs/tasks/_index.md` — tìm task gần nhất Done, đọc file `tasks/TASK-NNN.md`:
   - `Changed Files`
   - `System Impact Analysis`
   - `Requirement Impact`
3. **Đọc toàn bộ các file đã thay đổi** (không chỉ diff) — hiểu behavior mới trong context hệ thống
4. Đọc các file **phụ thuộc** vào file đã thay đổi để đánh giá ripple effect

### Phân tích:
So sánh behavior hiện tại (từ code) với requirements.md hiện tại:
- Requirement nào **phản ánh sai** behavior sau thay đổi?
- Feature/behavior mới nào **chưa có requirement**?
- Acceptance Criteria nào cần **sửa lại**?
- Correctness Property nào bị ảnh hưởng?

### Cập nhật file trực tiếp (không cần user confirm):
- Sửa nội dung requirement
- Thêm annotation: `<!-- Last updated: TASK-XXX (YYYY-MM-DD) -->`
  vào ngay dưới dòng `### REQ-X:` của requirement được sửa
- Ghi vào `.claude/docs/requirements.md`
- Thông báo ngắn: *"Đã cập nhật requirements.md: [liệt kê REQ nào sửa/thêm]"*
