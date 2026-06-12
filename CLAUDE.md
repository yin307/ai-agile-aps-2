# SDLC Operating Rules

This project follows Documentation Driven Development.

Core documents:

- `.claude/docs/requirements.md`
- `.claude/docs/design.md`
- `.claude/docs/tasks/_index.md` + `tasks/TASK-NNN.md`

## Workflow Skills — Auto-load

**Khi bắt đầu session, ĐỌC NGAY 3 file sau để internalize toàn bộ workflow:**

1. `.claude/skills/task/SKILL.md` — quy trình tạo/đóng task
2. `.claude/skills/requirements/SKILL.md` — cách sinh/cập nhật requirements.md
3. `.claude/skills/design/SKILL.md` — cách sinh/cập nhật design.md

Sau khi đọc, xác nhận: *"Đã load workflow skills."*

## Refine — Làm rõ yêu cầu trước khi implement

Dùng `/refine` khi user đưa ra tính năng mới còn mơ hồ. Skill này chạy Q&A để làm rõ behavior, cập nhật `requirements.md` + `design.md`, rồi mới tạo task implement. Xem `.claude/skills/refine/SKILL.md`.

**Khi nào bắt buộc dùng:** Tính năng mới chưa rõ UX/behavior/scope — đừng nhảy thẳng vào tạo task.

## Session Retrospective

Dùng `/retrospective` vào cuối session hoặc sau một loạt task để tổng kết bài học, ghi memory, patch SKILL nếu cần. Xem `.claude/skills/retrospective/SKILL.md`.

## Workflow Health Review

Dùng `/workflow-review` định kỳ (mỗi 20–30 tasks) để audit chính SDLC workflow: điểm mạnh/yếu, nơi nghẽn, effort và token cost. Output là report với top 5 recommendations. Xem `.claude/skills/workflow-review/SKILL.md`.

**Khác `/retrospective`:** retro là per-session lesson; workflow-review là meta-analysis định kỳ toàn bộ system.

## Rules

1. Không implement feature khi chưa có task được user approve trong `tasks/`.

2. Mỗi yêu cầu làm việc phải:
   - Tạo file `tasks/TASK-NNN.md` với **plan bên trong task** (approach, files cần sửa, logic thay đổi, AC, dự đoán impact)
   - Plan dùng **slim style mặc định**: mô tả intent/logic ngắn gọn, không viết code snippet. User nói "full plan" hoặc "plan chi tiết" để bật style có code.
   - **Không dùng EnterPlanMode/ExitPlanMode** — plan đi thẳng vào task file
   - Thông báo task đã sẵn sàng, chờ user bảo "làm"
   - Khi user bảo "làm" → **Read `tasks/TASK-NNN.md` trước**, implement đúng theo plan đã ghi, không dùng context window thay thế

3. Sau khi implement xong:
   - Đóng task: điền Implementation Summary, Changed Files, System Impact Analysis
   - Cập nhật `requirements.md` + `design.md` **ngay, không cần confirm riêng**
   - Hỏi user commit git (cần confirm). Nếu commit: lưu hash vào task entry
   - Commit message detail tỷ lệ thuận với task type: quick = 1 dòng, feature = full body

4. `tasks/`, `requirements.md`, `design.md` có thể cập nhật tự do trong và ngoài luồng task — không cần approval riêng. **Approval chỉ cần cho task execution** (user bảo "làm").

5. Task types:
   - `feature` — full flow: plan mode + full impact analysis
   - `bugfix` — plan mode optional, Lessons Learned bắt buộc
   - `refactor` — plan mode + không cần update requirements
   - `quick` — ≤30 lines, 1 file, không cần plan mode

6. Tasks dùng format TASK-001, TASK-002...

7. Mỗi task phải tham chiếu: Requirements, Design sections, Impacted files.

8. Archive: xem quy tắc trong `task/SKILL.md` (threshold 20 tasks / 60 days).

---

# CLAUDE.md — Agile AI APS

## Tổng quan dự án

Repository trình bày Documentation-Driven SDLC workflow — cách PM, BA, DEV, QC phối hợp thông qua hệ thống artifact thống nhất.

## Tài liệu chính

- `.claude/docs/workflow-presentation.md` — bài trình bày đầy đủ workflow
- `.claude/docs/workflow.md` — workflow overview cấp cao
- `testing/artifacts/REQ-Coverage-Matrix.md` — ví dụ coverage matrix

## Reference Files

- `.claude/skills/*/SKILL.md` — skill definitions cho từng phase
- `.claude/template/` — templates cho requirements, design, tasks
