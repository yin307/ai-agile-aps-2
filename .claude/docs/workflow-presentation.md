# Documentation-Driven SDLC
## Workflow kết nối PM · BA · DEV · QC trong một hệ thống thống nhất

> Tài liệu này mô tả một cách tiếp cận để giải quyết vấn đề phối hợp giữa các vai trò trong phát triển phần mềm, với trọng tâm là tính truy nguyên (traceability) và tích lũy tri thức (knowledge accumulation).

---

## 1. Vấn đề: Khi các vai trò làm việc riêng lẻ

Trong nhiều team phát triển phần mềm, PM, BA, DEV và QC đều làm việc chăm chỉ — nhưng theo những luồng riêng biệt, không được kết nối với nhau.

**PM** viết requirement, giao cho BA rồi chuyển sang sprint tiếp theo. Requirement sau đó thay đổi trong quá trình thảo luận, nhưng không được cập nhật về file gốc. Khi PM hỏi "tính năng X đã xong chưa?", không ai có câu trả lời chắc chắn vì không có cột mốc rõ ràng nào để đo.

**BA** viết spec rồi để đó. DEV tự interpret khi cần, QC test theo hiểu biết riêng. Không có vòng phản hồi: BA không biết spec có được follow đúng không, và khi có sự khác biệt, không ai phát hiện ra cho đến khi QC reject ở cuối sprint.

**DEV** nhận task, implement, rồi close. Nhưng task nào map với AC nào? Commit nào giải quyết bug nào? Nếu hỏi lại sau 2 tháng, không ai còn nhớ. Hơn nữa, khi bắt đầu code mà chưa align với BA/PM, hướng đi có thể sai từ đầu — nhưng chỉ phát hiện khi đã làm xong.

**QC** tìm được bug. Bug này liên quan đến requirement nào? AC nào đang bị vi phạm? Sau sprint này đã cover được bao nhiêu % của spec? Không có công cụ nào trả lời được những câu hỏi này một cách tự động.

**Kết quả chung:** requirement drift (code và spec lệch nhau mà không ai biết), scope creep ngầm (DEV thêm thứ "tưởng cần" mà không ai approve), và không ai biết "done" thực sự trông như thế nào.

---

## 2. Sáu nguyên tắc cốt lõi

| # | Nguyên tắc | Giải thích | Phục vụ mục đích gì |
|:---:|---|---|---|
| **1** | **Mọi thay đổi phải có task được approve trước** | Không ai bắt đầu làm khi chưa có task rõ ràng được tất cả các bên đồng thuận. Task nhỏ nhất cũng phải qua bước này. | PM biết gì đang chạy. DEV không tự thêm scope. QC có reference để test theo. |
| **2** | **Plan là hợp đồng giữa các bên** | Task file chứa plan, điều kiện hoàn thành (acceptance criteria), và kết quả thực tế — tất cả trong cùng một artifact. Không phải 3 file riêng biệt. | BA–DEV align trước khi code. Khi context thay đổi (người mới, session mới), team vẫn pick up đúng điểm dừng mà không cần re-explain. |
| **3** | **Mọi artifact đều có thể trace ngược** | Code → commit → task → requirement AC. Test case → requirement AC. Không có thay đổi ẩn danh, không có commit "misc fix". | QC trace bug về requirement trong 3 bước. PM audit tiến độ theo AC thực sự, không theo cảm giác. Khi team thay đổi, không mất gốc. |
| **4** | **Bài học được tích lũy thành hệ thống** | Lesson từ debug, từ sai lầm, từ gotcha được ghi vào tài liệu có cấu trúc — không chỉ sống trong đầu người. | Team mới tránh được lỗi cũ ngay từ ngày đầu. Sai lầm không tái diễn. Kiến thức không bị mất theo người nghỉ việc. |
| **5** | **QA tham gia từ đầu, không phải cuối** | Coverage được định nghĩa và theo dõi per-requirement ngay khi viết code. Drift (code lệch requirement) được phát hiện chủ động — không đợi production mới biết. | QC không bị dồn việc cuối sprint. DEV nhận feedback sớm, sửa ít tốn kém hơn. Requirement → test → code thành một vòng liên tục, không phải 3 phase nối tiếp nhau. |
| **6** | **Workflow được review định kỳ như code** | SDLC tự nó cũng cần được kiểm tra và tối ưu. Sau mỗi 20–30 task, nhìn lại: cái gì tốn nhiều vòng lặp nhất, cái gì đang là bottleneck, cái gì có thể tối ưu. | Bottleneck được phát hiện trước khi tích lũy thành vấn đề lớn. Team không bị mắc kẹt trong quy trình đã lỗi thời. |

---

## 3. Workflow đảm bảo 6 nguyên tắc

### 3.1 Level 1 — Sơ đồ phối hợp

| Phase | # | Bước | Người thực hiện | Skill / Tool | Output |
|:---:|:---:|---|:---:|---|---|
| 🔵 **Planning** | 1 | Tiếp nhận yêu cầu | PM / BA | — | Ý tưởng thô |
| 🔵 **Planning** | 2 | Làm rõ behavior — Q&A edge case, scope | BA ↔ AI | `/refine` | Requirement Draft (AC format) |
| 🔵 **Planning** | 3 | Cập nhật requirements.md + design.md | AI | `/refine` (tự động sau Q&A) | Spec Docs cập nhật |
| 🔵 **Planning** | 4 | Tạo TASK-NNN: plan + AC + impact analysis | AI | `task/SKILL` — create phase | TASK-NNN.md |
| 🔵 **Planning** | 5 | Review plan, approve hoặc yêu cầu chỉnh | PM / BA / DEV | — | Tín hiệu "làm" |
| 🟢 **Execute** | 6 | Đọc TASK-NNN → implement theo plan | AI / DEV | `task/SKILL` — execute phase | Code changes |
| 🟢 **Execute** | 7 | Đóng task: ghi impl summary + changed files | AI | `task/SKILL` — close phase | TASK-NNN.md hoàn chỉnh |
| 🟢 **Execute** | 8 | Sync Spec Docs ngay sau implement | AI | `task/SKILL` (bắt buộc) | requirements.md + design.md synced |
| 🟢 **Execute** | 9 | Commit — TASK-NNN trong message, hash lưu vào task | DEV / AI | git | Commit traceable |
| 🟠 **Verify** | 10 | Drift Scan: so sánh req ↔ code ↔ test | AI / QC | `/qa drift REQ-N` | Danh sách drift + gap |
| 🟠 **Verify** | 11 | Chạy full test suite | AI / QC | `/qa run all` | report.json |
| 🟠 **Verify** | 12 | Cập nhật Coverage Matrix + GoLive status | AI | `/qa matrix` | Matrix với 🟢/🟡/🔴 per REQ |
| 🟣 **Learn** | 13 | Ghi lessons, patch SKILL files, update memory | AI | `/retrospective` | SKILL files + memory entries |
| 🟣 **Learn** | 14 | Meta-analysis: bottleneck, token cost, cải tiến | AI | `/workflow-review` | Report + top 5 recommendations |

> Bước 2 chỉ cần thiết khi yêu cầu còn mơ hồ. Bước 14 chạy định kỳ mỗi 20–30 tasks, không phải sau mỗi task.

### 3.2 Level 2 — Luồng chi tiết trong 1 Task

```mermaid
sequenceDiagram
    participant PM as PM/BA
    participant T as TASK-NNN.md
    participant DEV as DEV
    participant Code as Codebase
    participant QC as QC

    PM->>T: Viết plan + AC + điều kiện hoàn thành
    PM->>DEV: "Task sẵn sàng, review đi"
    DEV->>T: Đọc TASK file (không dùng memory riêng)
    DEV->>PM: Approve hoặc yêu cầu chỉnh plan
    Note over T,DEV: Plan đã được đồng thuận = hợp đồng

    DEV->>Code: Implement theo plan
    DEV->>T: Ghi Implementation Summary + Changed Files
    DEV->>Code: Cập nhật docs (requirements + design) ngay
    DEV->>Code: Commit với TASK-NNN trong message
    DEV->>T: Lưu commit hash vào task

    QC->>T: Đọc AC để biết test gì
    QC->>Code: Chạy test suite
    QC->>T: Cập nhật Coverage Matrix
    Note over QC,T: Trace: test fail → AC → task → commit
```

### 3.3 Signals nhận biết 6 nguyên tắc đang được tuân thủ

Khi workflow hoạt động đúng, các dấu hiệu sau đây quan sát được mà không cần hỏi:

| Nguyên tắc | Dấu hiệu trong thực tế |
|---|---|
| **1.** Mọi thay đổi có task | Không có commit nào thiếu TASK-NNN trong message |
| **2.** Plan là hợp đồng | Task file có plan TRƯỚC khi có commit đầu tiên |
| **3.** Traceability | Từ bất kỳ bug nào, trace được về requirement AC trong ≤3 bước |
| **4.** Tích lũy learning | SKILL files được cập nhật sau mỗi lesson; sự cố mới ≠ sự cố cũ |
| **5.** QA từ đầu | Coverage matrix tồn tại từ sprint 1, không phải sprint cuối |
| **6.** Workflow được review | Có retrospective log; có workflow review report định kỳ |

---

### 3.4 Hệ thống Skill

Mỗi phase trong workflow được hỗ trợ bởi một hoặc nhiều skill — quy trình chuẩn hóa giúp AI thực hiện đúng, nhất quán, không phụ thuộc vào "nhớ cách làm":

| Phase | Skill | Khi nào dùng | Làm gì |
|:---:|---|---|---|
| 🔵 Planning | `/refine` | Yêu cầu mới còn mơ hồ về UX/behavior/scope | Q&A làm rõ behavior → cập nhật requirements.md + design.md → sẵn sàng tạo task |
| 🔵 Planning | `task create` | Mọi thay đổi cần thực hiện | Tạo TASK-NNN.md: plan + AC + impact analysis. Chờ approve trước khi code |
| 🟢 Execute | `task execute` | Sau khi user approve ("làm") | Đọc TASK file → implement đúng theo plan → đóng task với implementation summary |
| 🟠 Verify | `/qa drift REQ-N` | Nghi ngờ code lệch requirement, hoặc sau thay đổi lớn | So sánh requirement ↔ code ↔ test, báo cáo gap/drift theo AC |
| 🟠 Verify | `/qa run all` | Trước khi đánh 🟢 GoLive cho bất kỳ REQ nào | Chạy full test suite, parse kết quả pass/fail per REQ |
| 🟠 Verify | `/qa matrix` | Sau khi chạy test, không muốn chạy lại | Sync Coverage Matrix từ report.json có sẵn |
| 🟠 Verify | `/qa full REQ-N` | Sweep đầy đủ 1 REQ từ đầu đến cuối | Tự động: drift scan → fix loop → test suite → update matrix → close task |
| 🟣 Learn | `/retrospective` | Cuối session hoặc sau loạt task | Phân loại lessons từ conversation → patch SKILL files + ghi memory entries |
| 🟣 Learn | `/workflow-review` | Mỗi 20–30 tasks | Meta-analysis: bottleneck, token cost, effort → báo cáo Top 5 recommendations |

> `/qa full` là skill phức tạp nhất — kết hợp drift scan + fix loop + test suite + matrix update trong 1 lệnh. Các subcommand (`drift`, `run`, `matrix`) là building blocks dùng khi cần kiểm soát từng bước.

---

## 4. Vòng lặp học hỏi — 3 tầng

Nguyên tắc 4 và 6 không tự nhiên xảy ra — chúng cần cơ chế cụ thể để tri thức đi từ cá nhân vào hệ thống. Workflow dùng 3 tầng lồng nhau, mỗi tầng có tần suất và phạm vi khác nhau.

| Tầng | Khi nào | Ai thực hiện | Output |
|---|---|:---:|---|
| **Lessons Learned** | Sau mỗi task — khi đóng task | DEV / AI | Field trong TASK-NNN.md: điều bất ngờ, cạm bẫy cần tránh lần sau |
| **Retrospective** | Cuối session — sau nhóm task | AI | Patch SKILL files + ghi memory entries |
| **Workflow Review** | Định kỳ mỗi 20–30 tasks | AI | Báo cáo Top 5 recommendations với số liệu cụ thể |

Luồng tích lũy:

TASK-NNN.md *(Lessons Learned)* → `/retrospective` *(cuối session)* → SKILL files + memory → `/workflow-review` *(mỗi 20–30 tasks)* → cải tiến SKILL + quy trình → lại áp dụng cho task tiếp theo

---

### 4.1 Lessons Learned — per task

Ghi điều *bất ngờ*, không ghi điều hiển nhiên. Field này trả lời câu hỏi: "Nếu làm lại task này, tôi sẽ biết điều gì ngay từ đầu?"

**Ví dụ từ TASK-XXX** *(Transfer form — nhập thông tin chuyển tiền)*

> OTP countdown cần dùng `useRef` cho interval — dùng `useState` gây re-render mỗi giây, dẫn đến lag toàn bộ form trên device thấp. Phát hiện khi QA test trên thiết bị Android cũ.

**Ví dụ từ TASK-YYY** *(QA — REQ-5 Chuyển tiền)*

> Test case cho giao dịch pending (0–3s delay từ core banking) không thể dùng real API call — timing không thể đoán trong test environment. Phải mock delay với `vi.advanceTimersByTime()` thay vì `waitFor`.

---

### 4.2 Retrospective — per session

Chạy `/retrospective` cuối session. AI đọc lại conversation, phân loại:
- Correction từ user → ghi memory entry
- Rule bị vi phạm → patch SKILL file nếu SKILL thiếu/mơ hồ
- Approach được confirm → ghi để không drift về sau

Không ghi ephemeral detail — chỉ ghi những gì áp dụng được cho session sau.

**Ví dụ từ sprint Transfer feature**

Phát hiện 3 edge cases chưa được document trong SKILL:
- Chuyển tiền lúc 23:59 → daily limit reset lúc 00:00 → test cần mock `Date.now()` hoặc chạy trong UTC
- OTP hết hạn nhưng giao dịch vẫn đang pending trong core banking → trạng thái "limbo" chưa có handler
- Copy-paste số tiền có dấu chấm ("1.000.000") vào input → parse thất bại âm thầm, không có error message

→ Patch `transfer/SKILL.md` với 3 gotchas → sprint tiếp theo không mắc lại khi implement tính năng chuyển ngoại tệ.

---

### 4.3 Workflow Review — periodic

Chạy `/workflow-review` sau mỗi 20–30 tasks. Phân tích 4 chiều: activity distribution, token cost, effort/vòng lặp, memory patterns. Output: báo cáo với số liệu cụ thể — không "cải thiện chung chung".

**Ví dụ từ review sau 25 tasks banking feature**

Hai phát hiện có ROI cao:

- Test OTP flow tốn ~80K tokens/task vì mock SMS service phải setup lại 3 lần trong mỗi spec → Tạo shared `mockOTPService` fixture dùng chung → tiết kiệm ~15K tokens/QA task
- Daily limit validation implement 2 lần độc lập (transfer module + card module) với logic khác nhau → Tạo task refactor shared `validateDailyLimit(userId, amount)` util → loại bỏ divergence risk

---

## 5. Hệ thống file trong thực tế — artifact map

### 5.1 Sơ đồ liên kết artifact

```mermaid
graph LR
    SPEC_DOCS["📄 requirements.md\n📐 design.md\nAC · UX · data flow"]
    TASK["📋 TASK-NNN.md\nplan · AC · impl summary"]
    INDEX["📑 _index.md\ntask registry"]
    SPEC["🧪 specs/*.spec.ts\n// REQ-N.ACx tags"]
    REPORT["📊 report.json\nraw test results"]
    MATRIX["📈 Coverage Matrix\nGoLive 🟢/🟡/🔴"]
    COMMIT["🔒 git commit\nTASK-NNN in message"]
    SKILL["📚 SKILL files\ngotchas · rules"]
    MEM["🧠 memory/\npreferences · context"]

    SPEC_DOCS -->|referenced by| TASK
    SPEC_DOCS -->|AC tagged in| SPEC
    TASK -->|tracked in| INDEX
    TASK -->|linked to| COMMIT
    TASK -->|updates| SPEC_DOCS
    COMMIT -->|hash stored in| TASK
    SPEC -->|results in| REPORT
    REPORT -->|aggregated in| MATRIX
    MATRIX -->|GoLive per REQ| SPEC_DOCS
    SKILL -->|lessons from| TASK
    MEM -->|context for| TASK

    style SPEC_DOCS fill:#dbeafe,stroke:#3B82F6
    style TASK fill:#dcfce7,stroke:#22C55E
    style SPEC fill:#fed7aa,stroke:#F97316
    style MATRIX fill:#fed7aa,stroke:#F97316
    style SKILL fill:#f3e8ff,stroke:#A855F7
    style MEM fill:#f3e8ff,stroke:#A855F7
    style COMMIT fill:#e5e7eb,stroke:#6B7280
    style REPORT fill:#fef9c3,stroke:#EAB308
    style INDEX fill:#fef3c7,stroke:#D97706
```

### 5.2 Các file trung tâm

---

#### 📄 requirements.md

**Mục đích:** Nguồn sự thật cho behavior — mỗi tính năng được mô tả dưới dạng Acceptance Criteria (AC) có thể test được.

---

##### Requirements Document — [Banking App]

**Glossary**

| Thuật ngữ | Định nghĩa |
|---|---|
| **Người dùng** | Khách hàng đã đăng nhập Internet Banking. |
| **Tài khoản đích** | Tài khoản ngân hàng nhận tiền chuyển. |
| **Daily limit** | Hạn mức chuyển tiền tối đa trong ngày, theo cấu hình khách hàng và policy ngân hàng. |
| **OTP** | One-Time Password gửi về SĐT đã đăng ký, có hiệu lực 5 phút. |
| **Core banking** | Hệ thống xử lý giao dịch nội bộ ngân hàng, latency 0–3s. |

---

###### REQ-5: Chuyển tiền nội bộ

**User Story:**
Là một khách hàng, tôi muốn chuyển tiền đến tài khoản khác trong cùng ngân hàng, để thực hiện giao dịch nhanh chóng mà không cần ra quầy.

**Design References:** design.md → REQ-5 Transfer Flow

**Acceptance Criteria:**
- WHEN user nhập số tài khoản đích AND tài khoản tồn tại THEN hiển thị tên chủ tài khoản để user xác nhận trước khi tiếp tục.
- WHEN user nhập số tiền AND số tiền > số dư hiện tại THEN block nút "Tiếp tục", hiển thị lỗi inline "Số dư không đủ".
- WHEN user nhập số tiền AND số tiền > daily limit còn lại hôm nay THEN block nút "Tiếp tục", hiển thị lỗi "Vượt hạn mức ngày, còn lại: X ₫".
- WHEN user xác nhận thông tin giao dịch ở bước 2 THEN hệ thống gửi OTP về SĐT đã đăng ký, chuyển sang bước nhập OTP.
- WHEN user nhập OTP hợp lệ trong vòng 5 phút THEN giao dịch được thực hiện, số dư cập nhật realtime, hiển thị màn hình thành công với mã giao dịch.
- WHEN OTP sai THEN hiển thị lỗi "OTP không đúng", không trừ tiền; cho phép nhập lại tối đa 3 lần trước khi khóa phiên.
- WHEN OTP hết hạn (quá 5 phút) THEN hiển thị "OTP đã hết hạn", hiển thị nút "Gửi lại OTP" (resend available sau 60s).

---

#### 📐 design.md

**Mục đích:** Quyết định UX, data flow, constraint kỹ thuật — giải thích *tại sao* code hoạt động theo cách đó.

---

##### Design Document — [Banking App]

###### REQ-5 — Transfer Flow

**Luồng 3 bước**

Bước 1 — Nhập thông tin:
→ Số tài khoản đích (auto-lookup tên chủ TK sau khi user blur khỏi input)
→ Số tiền (format tự động khi blur: `1000000` → `1.000.000 ₫`, parse lại khi focus)
→ Nội dung chuyển khoản (optional, max 50 ký tự)

Bước 2 — Xác nhận:
→ Tóm tắt chỉ đọc: từ TK, đến TK, tên người nhận, số tiền, phí giao dịch (nếu có)
→ Nút "Xác nhận & gửi OTP"

Bước 3 — Nhập OTP:
→ Countdown 5 phút hiển thị realtime; nút "Gửi lại OTP" available sau 60s
→ 3 lần nhập sai → khóa phiên, yêu cầu đăng nhập lại
→ Thành công: màn hình confirm với mã giao dịch + nút "Về trang chủ"

**Quyết định UX**

- **Format số tiền**: format khi `onBlur`, parse lại khi `onFocus` — không dùng `toLocaleString()` trực tiếp trong `value` vì trình duyệt mobile không parse được.
- **OTP countdown**: dùng `useRef` cho `setInterval`, không dùng `useState` — tránh re-render 1s/lần gây lag trên thiết bị thấp.
- **Loading state**: sau khi user submit OTP, show skeleton cho balance — optimistic update, không block UI trong khi chờ core banking xác nhận (0–3s).
- **Error mapping**: lỗi từ core banking trả về error code → map sang message tiếng Việt trong `transfer.functions.ts`, không hiển thị raw error code ra UI.

**Data Flow**

User → TransferForm → validate client-side (balance, daily limit)
→ `initiateTransfer(accountId, amount, note)` RPC
→ core banking: `{ transaction_id, otp_sent: true }`
→ OTPDialog → `verifyOTP(transaction_id, otp_code)` RPC
→ core banking commits → balance updated → success screen

**Components**

- `TransferPage` — stepper container, quản lý `step: 1 | 2 | 3`
- `TransferForm` — bước 1: inputs + realtime validation
- `TransferConfirm` — bước 2: summary (read-only) + gọi `initiateTransfer` RPC
- `OTPDialog` — bước 3: countdown timer, verify, resend logic

*Ref requirement: requirements.md → REQ-5*

---

#### 📋 TASK-023.md

**Mục đích:** Hợp đồng giữa BA và DEV — chứa plan trước khi code, kết quả thực tế sau khi xong.

---

**Status:** Done · **Type:** feature

**Title:** Chuyển tiền nội bộ — 3-step flow + OTP confirmation

**Business Goal:** Cho phép user chuyển tiền giữa tài khoản trong cùng ngân hàng với xác thực OTP.

**Requirement References:** REQ-5

**Design References:** Components > TransferPage — TransferForm, OTPDialog

**Impacted Files** *(dự kiến trước khi implement)*

- `src/routes/transfer.tsx` — 3-step form flow
- `src/lib/transfer.functions.ts` — server functions + RPC calls
- `src/components/OTPDialog.tsx` — OTP input + countdown UI

---

##### Impact Analysis

| Hạng mục | Đánh giá |
|---|---|
| Requirements | REQ-5 (trực tiếp) · REQ-7 transaction history (gián tiếp) |
| Design | TransferPage flow + OTPDialog component mới |
| Files thay đổi | 3 files |
| Regression risk | Cao — động đến balance update và transaction log |
| Rollback | Cần DB rollback nếu transfer đã committed |

##### Plan

1. Build TransferForm: validate số TK → fetch tên chủ TK; validate amount realtime
2. Build step Xác nhận: hiển thị summary, gọi `initiate_transfer` RPC
3. Build OTPDialog: countdown 5 phút (`useRef`), resend sau 60s
4. Build step Thành công: updated balance + transaction reference number

##### Acceptance Criteria

- [x] Validate số TK → fetch và hiển thị tên chủ tài khoản
- [x] Block submit khi amount > balance hoặc > daily limit (server-side validate)
- [x] OTP timeout 5 phút với countdown realtime, resend available sau 60s
- [x] Giao dịch thành công → balance cập nhật, không cần reload trang
- [x] Giao dịch fail → không trừ tiền, lỗi rõ ràng theo error code từ core banking

---

##### Implementation Summary

Build 3-step transfer flow. Format số tiền tự động khi blur. Daily limit validate server-side qua `validateDailyLimit()`. OTPDialog dùng `useRef` cho countdown interval.

##### Changed Files

- `src/routes/transfer.tsx` — 3-step stepper UI, state machine (input → confirm → otp → success)
- `src/lib/transfer.functions.ts` — `initiateTransfer()`, `verifyOTP()`, `getAccountInfo()`
- `src/components/OTPDialog.tsx` — countdown timer, resend logic, OTP input masking

##### System Impact Analysis

Gọi 3 core banking APIs mới (account lookup, transfer initiate, OTP verify). Balance realtime update. Transaction log ghi sau khi OTP verify thành công.

##### Requirement Impact

REQ-5 — hoàn thiện toàn bộ 6 ACs.

##### Design Impact

Components: thêm `TransferPage` + `OTPDialog`. Cập nhật design.md phần Components.

##### Lessons Learned

OTP countdown cần `useRef` cho interval — `useState` gây re-render mỗi giây, lag trên device thấp. Phát hiện khi QA test trên Android mid-range.

**Git Commit:** `a3f2b1c` — *"feat(transfer): 3-step internal transfer with OTP confirmation (TASK-023)"*

**Completed At:** 2024-03-15

---

#### 📈 REQ-Coverage-Matrix.md

**Mục đích:** GoLive tracker per requirement — PM và QC nhìn vào biết ngay tổng trạng thái, không cần đọc từng task.

| REQ | Covered ACs | Total TCs | Pass | Fail | GoLive | Drift Status |
|---|---|:---:|:---:|:---:|:---:|---|
| REQ-5 | AC1–AC6 | 6 | 6 | 0 | 🟢 | ✅ 2024-03-15 @ a3f2b1c (TASK-023) |

*Mỗi dòng Drift Status link về TASK-NNN → từ đây trace ngược về plan, commit, AC.*

---

*Tài liệu này là living document — được cập nhật sau mỗi workflow review định kỳ.*
