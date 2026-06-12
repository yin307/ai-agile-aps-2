# Requirements Document — Banking Transfer Feature

## Introduction

Tính năng **Chuyển tiền** trong ứng dụng Internet Banking cho phép khách hàng thực hiện giao dịch chuyển tiền nội bộ (cùng ngân hàng) và liên ngân hàng, với xác thực OTP, kiểm soát hạn mức, lưu danh sách thụ hưởng, và tra cứu lịch sử. Mọi giao dịch đều có audit trail đầy đủ.

---

## Glossary

| Thuật ngữ | Định nghĩa |
|---|---|
| **Người dùng** | Khách hàng đã đăng nhập Internet Banking. |
| **Tài khoản nguồn** | Tài khoản ngân hàng của người dùng bị trừ tiền khi chuyển. |
| **Tài khoản đích** | Tài khoản ngân hàng nhận tiền chuyển. |
| **Chuyển tiền nội bộ** | Chuyển tiền giữa các tài khoản trong cùng ngân hàng. Xử lý tức thì, miễn phí. |
| **Chuyển tiền liên ngân hàng** | Chuyển tiền sang tài khoản tại ngân hàng khác qua NAPAS. Có phí, xử lý 0–30 phút. |
| **Daily limit** | Hạn mức tổng số tiền chuyển tối đa trong một ngày (reset lúc 00:00 UTC+7). |
| **Số dư khả dụng** | Số dư thực tế trừ đi các khoản đang phong tỏa (pending transactions). |
| **OTP** | One-Time Password 6 chữ số gửi về SĐT đã đăng ký, hiệu lực 5 phút, tối đa 3 lần nhập sai. |
| **Phí giao dịch** | Phí áp dụng cho chuyển tiền liên ngân hàng theo biểu phí hiện hành. Nội bộ miễn phí. |
| **Giao dịch pending** | Giao dịch đã tiếp nhận nhưng chưa hoàn tất (thường do inter-bank delay). |
| **Core banking** | Hệ thống lõi xử lý giao dịch tài chính. Latency: 0–3s (nội bộ), 10–30 phút (liên ngân hàng). |
| **NAPAS** | Trung tâm thanh toán quốc gia, cổng kết nối liên ngân hàng tại Việt Nam. |
| **Beneficiary** | Người thụ hưởng được lưu vào danh sách để tái sử dụng khi chuyển tiền. |
| **Idempotency key** | UUID do client tạo, đảm bảo không tạo giao dịch trùng khi retry request. |

---

## Requirements

---

### REQ-1: Chuyển tiền nội bộ

**User Story:**
Là một khách hàng, tôi muốn chuyển tiền đến tài khoản khác trong cùng ngân hàng để thực hiện giao dịch ngay lập tức mà không mất phí.

**Design References:** design.md → Internal Transfer Flow · API: `POST /api/v1/transfers/initiate`

**Acceptance Criteria:**
- WHEN người dùng nhập số tài khoản đích hợp lệ (12 chữ số) AND tài khoản tồn tại trong hệ thống THEN hiển thị tên chủ tài khoản để xác nhận trước khi tiếp tục.
- WHEN tài khoản đích không tồn tại THEN hiển thị lỗi inline "Số tài khoản không tồn tại".
- WHEN người dùng nhập số tiền ≤ 0 THEN hiển thị lỗi "Số tiền phải lớn hơn 0 ₫".
- WHEN số tiền > số dư khả dụng THEN block nút "Tiếp tục", hiển thị lỗi "Số dư không đủ (Khả dụng: X ₫)".
- WHEN số tiền > daily limit còn lại trong ngày THEN block nút "Tiếp tục", hiển thị lỗi "Vượt hạn mức ngày, còn lại: X ₫".
- WHEN tài khoản nguồn = tài khoản đích THEN block submit với lỗi "Không thể chuyển tiền cho chính tài khoản của bạn".
- WHEN người dùng xác nhận thông tin ở bước 2 THEN hệ thống gửi OTP 6 chữ số về SĐT đã đăng ký, hiển thị bước nhập OTP với countdown 5 phút.
- WHEN người dùng nhập OTP hợp lệ trong 5 phút THEN giao dịch thực hiện tức thì: trừ tiền tài khoản nguồn, cộng tiền tài khoản đích, lưu transaction record, hiển thị màn hình thành công với mã giao dịch và số dư mới.
- WHEN giao dịch thành công THEN gửi push notification đến người gửi và người nhận (nếu người nhận có tài khoản app).
- WHEN người dùng nhập OTP sai THEN hiển thị "OTP không đúng, còn N lần thử"; không trừ tiền.
- WHEN nhập sai OTP 3 lần liên tiếp THEN khóa giao dịch này, hiển thị "Giao dịch bị hủy do nhập OTP sai quá số lần cho phép".
- WHEN OTP hết hạn (>5 phút) THEN hiển thị "OTP đã hết hạn", nút "Gửi lại OTP" available sau 60 giây kể từ lần gửi trước.

---

### REQ-2: Chuyển tiền liên ngân hàng

**User Story:**
Là một khách hàng, tôi muốn chuyển tiền sang tài khoản tại ngân hàng khác để thanh toán cho người dùng ngân hàng khác.

**Design References:** design.md → Inter-bank Transfer Flow · API: `POST /api/v1/transfers/initiate` (với `dest_bank_code`)

**Acceptance Criteria:**
- WHEN người dùng chọn "Chuyển liên ngân hàng" THEN hiển thị thêm dropdown chọn ngân hàng đích (danh sách từ NAPAS directory, khoảng 50+ ngân hàng).
- WHEN người dùng nhập số tài khoản và chọn ngân hàng đích THEN hệ thống tra cứu tên chủ tài khoản qua NAPAS Name Inquiry API; nếu tra cứu thất bại (NAPAS không phản hồi) THEN cho phép người dùng tự nhập tên người nhận.
- WHEN người dùng xem bước xác nhận THEN hiển thị phí giao dịch liên ngân hàng theo biểu phí: 0 ₫ cho ≤500K, 1.100 ₫ cho 500K–2M, 2.200 ₫ cho >2M; tổng khấu trừ = số tiền + phí.
- WHEN tổng (số tiền + phí) > số dư khả dụng THEN block submit với lỗi "Số dư không đủ để thanh toán cả gốc và phí (Cần: X ₫, Khả dụng: Y ₫)".
- WHEN giao dịch liên ngân hàng được xác nhận OTP thành công THEN trừ tiền + phí ngay lập tức từ tài khoản nguồn; transaction status = `pending`; hiển thị "Giao dịch đang xử lý, kết quả trong 0–30 phút".
- WHEN NAPAS xác nhận thành công THEN cập nhật transaction status → `completed`; gửi push notification đến người gửi với kết quả.
- WHEN NAPAS từ chối (số TK sai, TK bị khóa, v.v.) THEN hoàn tiền + phí về tài khoản nguồn trong vòng 24 giờ; cập nhật status → `failed`; gửi thông báo kèm lý do cụ thể.

---

### REQ-3: Kiểm soát hạn mức và bảo mật

**User Story:**
Là ngân hàng, tôi muốn kiểm soát hạn mức giao dịch và phát hiện hành vi bất thường để giảm thiểu rủi ro gian lận.

**Design References:** design.md → Limit Engine · Security Layer

**Acceptance Criteria:**
- WHEN người dùng chưa đăng ký hạn mức tùy chỉnh THEN áp dụng hạn mức mặc định: 50.000.000 ₫/ngày nội bộ, 20.000.000 ₫/ngày liên ngân hàng.
- WHEN người dùng thực hiện giao dịch THEN hệ thống kiểm tra real-time: `used_today + amount ≤ daily_limit`; nếu vượt THEN reject với thông báo rõ số dư limit còn lại.
- WHEN ngày mới bắt đầu (00:00 UTC+7) THEN `used_today` reset về 0 cho tất cả người dùng.
- WHEN có ≥ 3 giao dịch thất bại (OTP sai, NAPAS reject) trong vòng 10 phút THEN tạm khóa chức năng chuyển tiền 30 phút; ghi security event log.
- WHEN người dùng sử dụng thiết bị / địa chỉ IP mới lần đầu THEN yêu cầu xác thực bổ sung (xác nhận email) trước khi cho phép giao dịch — ngoài scope MVP.

---

### REQ-4: Danh sách thụ hưởng (Beneficiary Management)

**User Story:**
Là một khách hàng, tôi muốn lưu thông tin người nhận thường xuyên để không phải nhập lại mỗi lần chuyển tiền.

**Design References:** design.md → Beneficiary API

**Acceptance Criteria:**
- WHEN giao dịch thành công lần đầu với một người nhận THEN hiển thị prompt "Lưu người nhận này để dùng lại?" (không bắt buộc); nếu đồng ý THEN yêu cầu nhập tên gợi nhớ (nickname).
- WHEN người dùng mở form chuyển tiền THEN hiển thị danh sách thụ hưởng đã lưu (≤10, sắp xếp theo `last_used_at` mới nhất); người dùng có thể chọn để auto-fill thông tin.
- WHEN người dùng chọn một beneficiary THEN tự động điền: số tài khoản, ngân hàng, tên người nhận vào form.
- WHEN người dùng xóa beneficiary THEN yêu cầu xác nhận; sau xác nhận xóa khỏi danh sách (không ảnh hưởng lịch sử giao dịch cũ).
- WHEN tổng beneficiaries của người dùng = 50 THEN không cho thêm mới; hiển thị thông báo "Danh sách đầy (50/50), vui lòng xóa bớt".

---

### REQ-5: Lịch sử giao dịch

**User Story:**
Là một khách hàng, tôi muốn xem lịch sử các giao dịch chuyển tiền để kiểm tra và đối soát tài khoản.

**Design References:** design.md → Transaction History API

**Acceptance Criteria:**
- WHEN người dùng truy cập lịch sử THEN hiển thị danh sách giao dịch theo thứ tự mới nhất trước; mỗi mục hiển thị: ngày giờ, tên đối tác, số tiền (đỏ = gửi đi, xanh = nhận về), trạng thái badge.
- WHEN người dùng tap vào một giao dịch THEN hiển thị chi tiết: mã giao dịch, tài khoản nguồn, tài khoản đích, số tiền, phí, nội dung chuyển khoản, thời gian khởi tạo, thời gian hoàn thành, trạng thái + lý do nếu thất bại.
- WHEN người dùng cuộn đến cuối danh sách THEN tự động load thêm 20 giao dịch tiếp theo (infinite scroll).
- WHEN người dùng lọc theo khoảng thời gian hoặc trạng thái THEN danh sách cập nhật ngay theo filter.
- WHEN có giao dịch đang ở trạng thái `pending` THEN hiển thị badge "Đang xử lý" màu vàng; cập nhật tự động khi status thay đổi (polling 30 giây hoặc WebSocket).
- WHEN người dùng cần in/xuất sao kê THEN cho phép tải PDF — ngoài scope MVP.
