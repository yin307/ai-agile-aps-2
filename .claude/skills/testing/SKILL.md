---
description: Gen Playwright e2e tests từ requirements.md — coverage audit, extend page objects, viết spec cases
---

# /testing Skill

Skill này đọc `requirements.md`, map từng AC thành BDD test case, viết vào `testing/specs/`, và extend page objects nếu cần.

## Subcommands

| Subcommand | Action |
|---|---|
| `/testing coverage` | Audit coverage hiện tại — liệt kê AC nào đã có test, thiếu, hoặc skip |
| `/testing gen REQ-N` | Gen test cases cho một REQ cụ thể |
| `/testing gen all` | Gen toàn bộ test cases còn thiếu từ requirements |
| `/testing run` | Hướng dẫn chạy test suite |

Không có subcommand → mặc định chạy `/testing coverage` trước, hỏi user muốn gen REQ nào.

---

## Bước 1 — Đọc requirements đúng cách

```bash
# Lấy danh sách section headers
grep -n "^###\|^##" .claude/docs/requirements.md

# Đọc 1 REQ cụ thể (targeted, không đọc cả file)
# VD: REQ-5 bắt đầu dòng 102, đọc ~35 dòng
Read(.claude/docs/requirements.md, offset=102, limit=35)
```

Mỗi AC trong requirements đã viết theo format `WHEN ... THEN ...` → map 1:1 với 1 test case.

---

## Bước 2 — Audit coverage

```bash
# Xem test nào đang cover REQ nào
grep -rn "REQ-" testing/specs/

# Đếm số test per spec file
grep -c "^  test(" testing/specs/*.spec.ts

# Xem page object methods hiện có
grep -n "async " testing/pages/*.ts
```

**Coverage tracking** — mỗi test case phải có tag `// REQ-N` (hoặc `// CP-N`) ở dòng trên `test(`:

```typescript
// REQ-5.AC1 — equal split rounds up to 1000 VND
test("chia đều làm tròn lên 1000 VND", async ({ page }) => { ... });
```

Khi audit: `grep -rn "// REQ-5" testing/specs/` → biết ngay AC nào đã cover.

---

## Bước 3 — Quy tắc skip

Những AC sau **không automate**, ghi rõ lý do trong coverage report:

| REQ / AC | Lý do skip |
|---|---|
| REQ-12 toàn bộ | AI response non-deterministic, phụ thuộc API key |
| REQ-13 responsive | Viewport tests fragile, ít giá trị ROI |
| REQ-14 RLS | Cần service_role key — không commit vào repo |
| REQ-8 proof image upload | File fixture phức tạp, test happy path không ảnh thay thế |
| CP-3 self-reference filter | Đã cover gián tiếp qua REQ-1 tests |

---

## Bước 4 — Template test case

Luôn follow pattern hiện có trong project:

```typescript
// REQ-N.ACx — [mô tả ngắn AC]
test("[tên test tiếng Việt mô tả behavior]", async ({ page, supabaseAuth }) => {
  // GIVEN: setup state
  // WHEN: user action
  // THEN: assertion
});
```

### Pattern: Test cần tạo bill trước (không qua UI)

Dùng `supabaseAuth` fixture để insert trực tiếp vào DB — nhanh hơn 10x so với UI:

```typescript
test.beforeEach(async ({ supabaseAuth }) => {
  // Insert bill + members trực tiếp — không mở dialog
  const { data: bill } = await supabaseAuth
    .from("bills").insert({ name: `${TEST_PREFIX} ...`, amount: 300000, ... })
    .select().single();
  billId = bill.id;
});
```

> Chỉ dùng UI setup khi cần kiểm tra chính UI flow đó. Setup data nhanh → qua API.

### Pattern: Test unauthenticated (share page)

```typescript
test("...", async ({ browser }) => {
  const ctx = await browser.newContext({ storageState: undefined });
  const page = await ctx.newPage();
  // ...
  await ctx.close();
});
```

### Pattern: Assert DB state (invariants CP-*)

```typescript
test("CP-1: tổng share_amount = bill.amount", async ({ supabaseAuth }) => {
  const { data: members } = await supabaseAuth
    .from("bill_members").select("share_amount").eq("bill_id", billId);
  const total = members!.reduce((s, m) => s + m.share_amount, 0);
  expect(total).toBe(300000);
});
```

---

## Bước 5 — Extend page objects khi thiếu method

Trước khi viết test, kiểm tra page object đã có method chưa:
```bash
grep -n "async " testing/pages/bill-detail-page.ts
```

Nếu thiếu → **edit file page object trước**, rồi mới viết test dùng method đó.

### Methods còn thiếu (cần bổ sung khi gen)

**`testing/pages/bill-detail-page.ts`** — cần thêm:
```typescript
async addMember(name: string)          // REQ-6: thêm member vào bill detail
async removeMember(name: string)       // REQ-6: xóa member
async getShareAmounts()                // REQ-5: đọc share_amount hiển thị UI
async openEditForm()                   // REQ-3: mở edit mode
async isFormReadOnly(): Promise<bool>  // REQ-3: kiểm tra read-only state
```

**`testing/pages/bills-page.ts`** — cần thêm:
```typescript
async switchToListView()               // REQ-2: toggle list view
async sortByColumn(col: string)        // REQ-2: click column header để sort
async getBillCount(): Promise<number>  // REQ-2: đếm số bill hiển thị
async openBill(name: string)           // Navigate vào bill detail
```

**`testing/pages/bill-form.ts`** — cần thêm:
```typescript
async addItemToMember(member: string, item: string, price: number)  // REQ-5: by_items
async getMemberShareAmount(member: string): Promise<number>          // REQ-5: verify UI
```

**`testing/pages/share-page.ts`** — cần thêm:
```typescript
async selectMember(name: string)       // REQ-8: "Đây là tôi"
async confirmPayment()                 // REQ-8: submit payment (no image)
async getMemberPaidStatus(name: string): Promise<bool>
```

**`testing/pages/group-detail-page.ts`** — cần thêm:
```typescript
async createFundIn(data: { name: string; members: {name: string; amount: number}[] })  // REQ-10
async getBalance(): Promise<number>    // REQ-10: đọc số dư hiển thị
```

### Thêm fixture: `cleanupPaymentAccounts`

File `testing/fixtures/test.ts` — thêm fixture cleanup payment accounts:
```typescript
cleanupPaymentAccounts: async ({ supabaseAuth }, use) => {
  await use(async (label: string) => {
    await supabaseAuth.from("payment_accounts").delete().ilike("label", `${label}%`);
  });
},
```

---

## Bước 6 — Coverage plan per REQ

### REQ-1: Tạo bill ✅ Partial

| AC | Status | Test location |
|---|---|---|
| Tạo bill expense → xuất hiện danh sách | ✅ | bills.spec.ts |
| split_mode=equal → ensureOwnerMember + redistributeEqual | ✅ partial | bills.spec.ts |
| split_mode=by_items → share_amount = sum items | ❌ | Cần gen |
| Self-reference filter ("tôi", "mình") | ❌ | Cần gen |
| Tags insert | ❌ | Cần gen |
| Success toast | ❌ | Cần gen |

### REQ-2: Danh sách bill ✅ Partial

| AC | Status |
|---|---|
| Load /bills không redirect | ✅ |
| List view 3 cột | ❌ Cần gen |
| Sort theo column | ❌ Cần gen |
| Filter theo status | ❌ Cần gen |
| Filter theo group/tag | ❌ Cần gen (sau khi có data) |
| Empty state | ❌ Cần gen |

### REQ-3: Chi tiết / sửa bill ✅ Partial

| AC | Status |
|---|---|
| Load bill fields | ✅ |
| Form editable khi waiting | ❌ Cần gen |
| Form read-only khi có member đã trả | ❌ Cần gen |
| Save changes → sync members | ❌ Cần gen |

### REQ-4: Xóa / Hủy bill ✅ Mostly done

| AC | Status |
|---|---|
| Hủy → status=cancelled | ✅ |
| Xóa → biến mất khỏi list | ✅ |
| Đã cancelled/done → không show nút Hủy | ❌ Cần gen |
| Redirect về /bills sau khi xóa từ detail | ✅ |

### REQ-5: Chia tiền ❌ Chưa có

| AC | Status |
|---|---|
| Equal → round up to 1000 VND | ❌ |
| Thêm member → redistributeEqual | ❌ |
| by_items → share = sum items | ❌ |
| Switch from by_items → equal → delete items | ❌ |
| CP-1: sum = bill.amount | ❌ |

### REQ-6: Member management ❌ Chưa có

| AC | Status |
|---|---|
| Add member → insert | ❌ |
| Remove member (non-owner) | ❌ |
| Remove owner → error | ❌ |
| Toggle paid non-owner | ❌ |
| Toggle paid owner → error | ❌ |
| paid_at set/null | ❌ |
| CP-2: 1 owner per bill | ❌ |
| CP-7: owner always paid=true | ❌ |

### REQ-7: Share link ✅ Partial

| AC | Status |
|---|---|
| Share page load với token hợp lệ | ✅ |
| Token không hợp lệ → error | ✅ |
| Members hiển thị | ✅ |
| Bank info hiển thị | ❌ Cần gen |
| No redirect to /login | ✅ gián tiếp |

### REQ-8: Confirm payment ✅ Partial

| AC | Status |
|---|---|
| "Đây là tôi" → store localStorage | ❌ Cần gen |
| Submit payment (không ảnh) | ❌ Cần gen |
| Sau payment → hiển thị "Đã thanh toán" | ❌ Cần gen |
| Reload → restore từ localStorage | ❌ Cần gen |
| Proof image upload | ⏭ SKIP |

### REQ-9: Contacts / Groups ✅ Mostly done

| AC | Status |
|---|---|
| Tạo contact | ✅ |
| Xóa contact | ✅ |
| Search contact | ✅ |
| Tạo nhóm | ✅ |
| Bulk contact (comma-separated) | ❌ Cần gen |
| Chọn nhóm khi tạo contact | ❌ Cần gen |
| Edit contact | ❌ Cần gen |

### REQ-10: Quỹ nhóm ✅ Partial

| AC | Status |
|---|---|
| Group detail page load | ✅ |
| Navigate sang sao kê | ✅ |
| Tạo fund_in | ❌ Cần gen |
| Tạo fund_out | ❌ Cần gen |
| fund_out > balance → error | ❌ Cần gen |
| Balance hiển thị đúng | ❌ Cần gen |
| CP-9: fund_out ≤ balance | ❌ Cần gen |

### REQ-11: Settings ✅ Partial

| AC | Status |
|---|---|
| Update display name | ✅ |
| Thêm payment account | ✅ |
| Xóa payment account | ✅ gián tiếp |
| Set default account | ❌ Cần gen |
| CP-10: amount là integer | ❌ Cần gen |

### REQ-12: AI Assistant ⏭ SKIP toàn bộ

### REQ-13: Desktop layout ⏭ SKIP

### REQ-14: Security ⏭ SKIP (partial trong auth.spec.ts)

---

## Bước 7 — Thứ tự gen ưu tiên

Gen theo thứ tự ROI cao → thấp:

1. **REQ-5 + CP-1** — split logic là core business, dễ break, cần invariant check
2. **REQ-6 + CP-2, CP-7** — member management ảnh hưởng nhiều flow khác
3. **REQ-8** — share/payment flow, user-facing critical path
4. **REQ-2** — sort/filter, UX flow thường dùng
5. **REQ-3** — edit/read-only guards
6. **REQ-10** — fund operations
7. **REQ-9** — bulk contacts, group assignment
8. **REQ-4, REQ-7, REQ-11** — gap-fill nhỏ

---

## Bước 8 — Quy trình gen 1 REQ

```
1. Read requirements AC list cho REQ đó
2. grep -rn "REQ-N" testing/specs/ → xem AC nào đã cover
3. Xác định page object methods còn thiếu → edit page object file
4. Viết test cases mới vào spec file tương ứng
5. Mỗi test có comment // REQ-N.ACx
6. Sau khi viết xong → báo user chạy: cd testing && npm test
```

---

## Test Gotchas

Patterns phát hiện qua debug — cập nhật tự do sau mỗi QA cycle, không cần approval.

Format mỗi gotcha: **Triệu chứng** → **Root cause** → **Fix**

---

### 1. `supabaseAuth.insert` không visible trên page

**Triệu chứng:** Bill được insert qua `supabaseAuth.from("bills").insert(...)` nhưng không xuất hiện trong list trên page sau khi reload.

**Root cause:** RLS policy cho INSERT yêu cầu `owner_id = auth.uid()`. Insert trực tiếp không tự set `owner_id` — row bị reject hoặc filter ra khỏi SELECT.

**Fix:** Luôn truyền `owner_id` explicit:
```typescript
const { data: authData } = await supabaseAuth.auth.getUser();
await supabaseAuth.from("bills").insert({
  ...,
  owner_id: authData.user!.id,
});
```

**Discovered:** TASK-020

---

### 2. Bill chỉ có owner member → tự complete sang `"done"`

**Triệu chứng:** Tạo bill qua UI form không add member nào → bill xuất hiện với status `"done"` thay vì `"waiting"`. Filter `"Chờ thanh toán"` trả về 0 bills.

**Root cause:** Owner member có `is_owner=true`, `paid=true` mặc định. Khi tất cả members đều paid, bill auto-complete.

**Fix:** Khi cần bill ở trạng thái `"waiting"`, add ít nhất 1 non-owner member:
```typescript
await form.addMember("Khách");
```

**Discovered:** TASK-020

---

### 3. `getByRole("button")` không tìm thấy button trong main content

**Triệu chứng:** `page.getByRole("button", { name: /.../ })` báo "element not found" dù button tồn tại trong DOM và `getByText(...)` vẫn thấy text gần đó.

**Root cause:** AI chat panel được render như `<dialog>` có `aria-modal`. Khi dialog mở, toàn bộ content ngoài dialog bị đánh `aria-hidden="true"`. `getByRole` tuân theo ARIA spec → không tìm thấy elements bị hidden.

**Fix:** Dùng CSS locator thay `getByRole`:
```typescript
// Thay vì:
page.getByRole("button", { name: /tạo bill đầu tiên/i })
// Dùng:
page.locator("button", { hasText: /tạo bill đầu tiên/i })
```

**Áp dụng rộng hơn:** Bất kỳ `getByRole` nào tìm element trong main content đều có thể bị ảnh hưởng nếu AI chat đang ở trạng thái modal.

**Discovered:** TASK-020

---

### 4. POM label không khớp UI — Unicode Vietnamese

**Triệu chứng:** `filterByStatus("cancelled")` timeout 30s — Playwright không tìm thấy button dù button hiển thị trên màn hình.

**Root cause:** POM dùng `"Đã huỷ"` (ỷ = U+1EF7) nhưng source code render `"Đã hủy"` (ủ = U+1EE7). Hai ký tự nhìn giống nhau nhưng khác Unicode — Playwright không match.

**Fix:** Trước khi viết label vào POM, grep source code để lấy đúng string:
```bash
grep -n "Đã hủy\|Đã huỷ" src/routes/_authenticated/bills.index.tsx
```
Sau đó copy-paste chính xác vào POM, không gõ tay.

**Áp dụng rộng hơn:** Tất cả Vietnamese text có dấu trong POM — đặc biệt các ký tự `ủ/ỷ`, `ẩ/ắ`, `ổ/ố` dễ bị nhầm.

**Discovered:** TASK-020

---

### 5. `AIChatButton` welcome Sheet chặn pointer events + getByRole

**Triệu chứng:** `page.getByRole("button", { name: /lưu thay đổi/i })` không tìm thấy dù button hiển thị. Click vào button không fire event. `page.evaluate(() => localStorage.setItem(...))` ném `SecurityError: Blocked a frame with origin`.

**Root cause:** `AIChatButton` dùng `useState(() => !localStorage.getItem("chiatien.ai.welcomed"))` — nếu key vắng mặt, Sheet tự mở khi component mount. Sheet có `role="dialog"` + `aria-modal`, chặn cả `getByRole` lẫn pointer events. `page.evaluate` bị block vì page đang ở `about:blank` khi call.

**Fix:** Dùng `page.addInitScript` trước `page.goto` để set localStorage TRƯỚC khi React khởi tạo:
```typescript
test.beforeEach(async ({ page }) => {
  await page.addInitScript(() =>
    localStorage.setItem("chiatien.ai.welcomed", "1")
  );
  await page.goto(billUrl);
});
```
`addInitScript` chạy ở document creation time — React chưa render, `AIChatButton` đọc key thấy `"1"`, Sheet không mở. Kết hợp với `locator("button", { hasText: ... })` (không dùng `getByRole`) cho các test trên cùng page.

**Áp dụng rộng hơn:** Bất kỳ test nào navigate đến bill detail route — Welcome Sheet sẽ block nếu không set key trước.

**Discovered:** TASK-023

---

### 6. `browser.newPage()` trong `beforeAll` không inherit `baseURL`

**Triệu chứng:** `page.goto("/bills?new=1")` trong `beforeAll` báo "Cannot navigate to invalid URL" dù `baseURL` đã set trong `playwright.config.ts`. Chạy `--grep` từng spec vẫn fail.

**Root cause:** `browser.newPage()` tạo page trong default context mà không áp dụng `use.baseURL` từ project config. Config options chỉ được inject vào fixture `page` (per-test), không vào `browser.newPage()` được gọi thủ công.

**Fix:** Thay `browser.newPage()` bằng `browser.newContext()` với explicit options:
```typescript
// Thay vì:
const page = await browser.newPage();

// Dùng:
const ctx = await browser.newContext({
  baseURL: "http://localhost:8080",
  storageState: "storageState.json",
});
const page = await ctx.newPage();
// ... setup ...
await ctx.close();  // không quên close context
```

**Áp dụng rộng hơn:** Mọi `browser.newPage()` trong `beforeAll`/`beforeEach` đều cần pattern này. Fixture `page` (inject tự động vào test function) thì OK — chỉ manual `browser.newPage()` mới bị.

**Discovered:** TASK-042

---

### 7. Locator scoped vào container nhưng target là sibling

**Triệu chứng:** `row.getByRole("button", ...)` timeout dù button tồn thấy trên màn hình ngay bên dưới `row`. Screenshot xác nhận button visible.

**Root cause:** Button là sibling của `row` trong DOM (cùng parent), không phải child — Playwright scoped locator chỉ tìm trong subtree của `row`.

**Fix:** Scope lại bằng parent chung, hoặc dùng page-level locator khi unambiguous:
```typescript
// Thay vì:
const row = page.locator("li").filter({ hasText: name }).first();
await row.getByRole("button", { name: /đây là tôi/i }).click();

// Dùng:
await page.getByText(name).first().waitFor();
await page.getByRole("button", { name: /đây là tôi/i }).first().click();
```

**Khi có nhiều button cùng tên:** Tìm ancestor bọc cả row lẫn button, dùng `.locator("section, .card").filter({ hasText: name }).getByRole("button", ...)`.

**Discovered:** TASK-042

---

### 8. Regex quá rộng cho intermediate wait → query DB sớm hơn payment hoàn tất

**Triệu chứng:** `await expect(page.getByText(/đã xác nhận|đã thanh toán/i)).toBeVisible()` pass nhưng DB vẫn có `paid=false`.

**Root cause:** Regex khớp với text khác trên trang (ví dụ header, subtitle) trước khi payment RPC hoàn tất. Wait resolve ngay lập tức → test query DB trong lúc async operation vẫn đang chạy.

**Fix:** Dùng text của final success state (text chỉ xuất hiện SAU khi operation hoàn tất):
```typescript
// Thay vì text mơ hồ có thể match nhiều nơi:
await expect(page.getByText(/đã xác nhận|đã thanh toán/i)).toBeVisible();

// Dùng text cụ thể của success card/state:
await expect(page.getByText(/đã hoàn tất thanh toán/i)).toBeVisible({ timeout: 15_000 });
// → lúc này RPC chắc chắn đã xong → mới query DB
```

**Áp dụng rộng hơn:** Bất kỳ test nào verify DB state sau UI action — intermediate wait phải match success state duy nhất, không phải regex có thể match partial text trên trang.

**Discovered:** TASK-042

---

## File mapping — REQ → spec file

| REQ | Spec file |
|---|---|
| REQ-1, REQ-4 | `bills.spec.ts` |
| REQ-2 | `bills.spec.ts` |
| REQ-3, REQ-5, REQ-6 | `bill-detail.spec.ts` |
| REQ-7, REQ-8 | `share.spec.ts` |
| REQ-9 | `contacts.spec.ts` |
| REQ-10 | `groups.spec.ts` |
| REQ-11 | `settings.spec.ts` |
| CP-1, CP-2, CP-7 | `bill-detail.spec.ts` (DB assertions) |
| CP-9 | `groups.spec.ts` |
