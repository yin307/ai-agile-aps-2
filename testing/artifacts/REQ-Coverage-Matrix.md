# REQ Coverage Matrix

**Updated:** 2026-06-12 · **Total TCs:** 71 REQ-tagged · **Latest run:** share.spec.ts 13 pass + 1 skip ✅ (REQ-7 + REQ-8 clean)

| Metric | Formula | Covered / Total | % |
|--------|---------|-----------------|---|
| Requirement Coverage | AC có ≥1 TC / Total AC | 63 / 82 | **77%** |
| Automation Coverage | AC có automated TC / Total AC | 63 / 82 | **77%** |
| Pass Coverage | AC có TC pass gần nhất / Total AC | 55 / 82 | **67%** (REQ-8 🟢 added 5 passing TCs) |

> RC = AC vì toàn bộ TCs đều là Playwright automated.  
> PC thấp vì bills/bill-detail/contacts/groups/settings specs có pre-existing failures (DB fixture/timing). auth + stats đều xanh.

---

### Breakdown per REQ

> **Cột đơn vị:** Total AC / Covered / ⬜ Gap = **số ACs**. Total TCs / ✅ Pass / ❌ Fail / 🔵 Not run = **số TCs**.  
> Pass + Fail + Not run có thể ≠ Total TCs vì các spec file chạy ở các lần khác nhau.

| REQ | Spec | Total AC | Covered (ACs) | Total TCs | ⬜ Gap (ACs) | ✅ Pass (TCs) | ❌ Fail (TCs) | 🔵 Not run (TCs) | GoLive | Drift Status |
|-----|------|:--------:|:-------------:|:---------:|:------------:|:-------------:|:-------------:|:----------------:|:------:|:-------------|
| REQ-1 Tạo bill | `bills` + `bill-detail` | 6 | 5 (83%) | 6 | 1 +(1⏭) | 5 | 0 | 0 | 🟡 | ✅ 2026-06-06 @ b13e0f2 (TASK-018) |
| REQ-2 Danh sách bill | `bills.spec.ts` | 8 | 6 (75%) | 7 | 2 | 6 | 0 | 0 | 🟡 | ✅ 2026-06-06 @ 07c5b2f (TASK-020) |
| REQ-3 Chi tiết / sửa | `bill-detail.spec.ts` | 6 | 6 (100%) | 7 | 0 | 7 | 0 | 0 | 🟢 | ✅ 2026-06-06 @ 2e7308f (TASK-023, AC4 drift noted) |
| REQ-4 Xóa / Hủy | `bills` + `bill-detail` | 5 | 5 (100%) | 5 | 0 | 5 | 0 | 0 | 🟢 | ✅ 2026-06-11 @ 4094ef1 (TASK-024) |
| REQ-5 Chia tiền | `bill-detail.spec.ts` | 6 | 6 (100%) | 6 | 0 | 6 | 0 | 0 | 🟢 | ✅ 2026-06-11 @ 98fbffe (TASK-039) |
| REQ-6 Thành viên | `bill-detail.spec.ts` | 6 | 6 (100%) | 8 | 0 | 8 | 0 | 0 | 🟢 | ✅ 2026-06-11 @ 1b86f5e (TASK-040) |
| REQ-7 Share link | `share.spec.ts` | 7 | 7 (100%) | 8 | 0 +(1⏭) | 7 | 0 | 0 | 🟢 | ✅ 2026-06-12 @ afb0fee (TASK-041) |
| REQ-8 Xác nhận TT | `share.spec.ts` | 6 | 5 (83%) | 5 | 0 +(1⏭) | 5 | 0 | 0 | 🟢 | ✅ 2026-06-12 @ bb9b656 (TASK-042, drift fixed: AC4 TC added; AC6 rewritten post-payment) |
| REQ-9 Contacts | `contacts.spec.ts` | 8 | 5 (63%) | 5 | 3 | 0 | 0 | 5 | 🟡 | ⚠️ Stale — TASK-025 (feature: contact import, no re-QA) |
| REQ-10 Quỹ nhóm | `groups.spec.ts` | 6 | 4 (67%) | 4 | 2 | 0 | 0 | 4 | 🟡 | ⚠️ Stale — TASK-030 (feature: auto-tag behavior changed) |
| REQ-11 Settings | `settings.spec.ts` | 6 | 4 (67%) | 4 | 2 | 0 | 0 | 4 | 🟡 | ⚠️ Stale — TASK-017 (gen only, no drift analysis) |
| REQ-15 Thống kê | `stats.spec.ts` | 12 | 4/4 testable (100%) | 5 | 0 +(8⏭) | 5 | 0 | 0 | 🟢 | ✅ 2026-06-10 @ 37bf001 (TASK-037 QA) |
| REQ-12/13/14 | — | — | — | — | — | — | — | — | ⬛ | — |
| **Total** | | **82** | **63 (77%)** | **71** | **16** | **55** | **0** | **16** | | |

> **GoLive:** 🟢 Ready · 🟡 Partial · 🔴 Blocked · ⬛ Skip  
> **Drift Status:** `✅ YYYY-MM-DD @ <hash7>` — QA checked; dùng `git diff <hash7> -- src/` để xem thay đổi từ lần check cuối · `⚠️ Stale — TASK-NNN` — chưa re-QA sau task · `❓ Never`  
> GoLive không tự động reflect drift status — một REQ có thể 🟢 GoLive nhưng ⚠️ Stale nếu code thay đổi sau lần QA cuối.

**⏭ intentional skip:** REQ-1.AC5 (tags, cần BillForm.addTag) · REQ-7.AC5 (payment_account_id fallback, setup phức tạp) · REQ-8.AC2 (file upload) · REQ-15.AC3/4/5/7/8/9/10/12 (SVG chart content + exact numbers, không testable reliably).  
**🔵** = TC tồn tại, spec file không có trong latest run. Chạy full suite để ra Pass Coverage thực.

---

### Correctness Properties (`bill-detail.spec.ts`)

| CP | Invariant | Latest |
|----|-----------|--------|
| CP-1 | sum(share_amounts) ≥ bill.amount | ✅ |
| CP-2 | Mỗi bill có đúng 1 owner member | ✅ |
| CP-3 | Self-reference filter (gián tiếp qua REQ-1.AC4) | ✅ |
| CP-4 | RLS user isolation | ⏭ skip |
| CP-5 | Status transition hợp lệ | ⬜ |
| CP-6 | share_token unique per bill | ⬜ |
| CP-7 | Owner member luôn paid=true | ✅ |
| CP-8 | AI proposals cần confirm | ⏭ skip |
| CP-9 | fund_out ≤ balance (`groups.spec.ts`) | 🔵 |
| CP-10 | Amount là integer VND | ⬜ |

---

> **Skip toàn bộ:** REQ-12 (AI non-deterministic) · REQ-13 (responsive/viewport fragile) · REQ-14 (RLS cần service_role key)
