# Audit 03 — Kiểm tra ĐÚNG/SAI chuyên môn — a4-cheatsheet.md

**Đối tượng:** `/Users/mrchuongdan/Documents/GitHub/ec208/a4-cheatsheet.md`
**Đối chiếu chuẩn:** `de-cuong-on-tap.md` (Section 8A Keywork — công thức chuẩn thầy cho) + PMBOK 6/8, Scrum Guide 2020, Herzberg, Tuckman, BMC (Osterwalder).
**Người kiểm:** auditor quản trị dự án TMĐT.

Quy ước mức: **SAI** (trả lời thi sẽ mất điểm) / **LỆCH** (có thể bị trừ điểm) / **OK-NHƯNG** (đơn giản hóa chấp nhận được, có ghi chú).

---

## A. KIỂM TRA CÔNG THỨC (PERT, EVM)

### A1. PERT — TE và σ (C6, dòng 55–57) — OK
- Sheet: `TE = (O + 4M + P) ÷ 6`, `σ = (P − O) ÷ 6`. Khớp 100% keywork thầy (Section 8A).
- Ví dụ: O=4, M=6, P=14 → TE = (4+24+14)/6 = 42/6 = **7**. Đúng.
- σ = (14−4)/6 = 10/6 = **1,667** ≈ 1,67. Đúng.
- **Kết luận:** Công thức và phép tính chính xác.

### A2. EVM — CPI/SPI/EAC (C10–C11, ghi nhớ nhanh) — OK
- `CPI = EV/AC`, `SPI = EV/PV`, `EAC = BAC/CPI`. Khớp keywork thầy.
- C11 nêu **đúng điều kiện** áp dụng `EAC = BAC/CPI`: "dùng khi tin rằng mức tiêu xài hiện tại sẽ TIẾP TỤC như vậy đến cuối" (giả định CPI giữ nguyên đến hết dự án). Đây là điều kiện chuẩn của PMBOK — đạt yêu cầu.
- Ví dụ EAC: BAC=100tr, CPI=0,8 → 100/0,8 = **125tr**. Đúng (lố 25tr).
- Ghi nhớ nhanh ghi `EAC=BAC/CPI` không kèm điều kiện, nhưng C11 đã giải thích đầy đủ → chấp nhận (góc giấy là tóm tắt).

### A3. CV / SV — THIẾU (ghi nhớ nhanh + C10) — OK-NHƯNG
- Sheet KHÔNG có Cost Variance (CV = EV − AC) và Schedule Variance (SV = EV − PV).
- Keywork thầy (Section 8A) cũng **không liệt kê CV/SV** — chỉ có PV/EV/AC/BAC/CPI/SPI/EAC. Vậy không lệch chuẩn thầy.
- **Ghi chú:** Nếu đề hỏi "phân tích chênh lệch chi phí/tiến độ bằng số tuyệt đối" thì thiếu CV/SV. Nên thêm 1 dòng vào góc ghi nhớ: `CV=EV−AC ; SV=EV−PV (âm là XẤU)` để phòng hờ. Không bắt buộc.

---

## B. ĐỊNH NGHĨA CÓ THỂ MẤT ĐIỂM

### B1. QA vs QC (C13, dòng 89–91) — OK
- QA = lo QUY TRÌNH, phòng ngừa lỗi (phòng bệnh); QC = kiểm tra sản phẩm, bắt lỗi (chữa bệnh). Đúng chuẩn PMBOK + khớp keywork. Ví dụ checkout/payment hợp lý.

### B2. Float/Slack (C7, dòng 62) — OK
- "Float = số ngày 1 việc được phép trễ mà không làm trễ dự án; việc trên đường găng có Float = 0." Đúng (đây là Total Float). Khớp keywork.
- **Ghi chú nhỏ (không trừ điểm):** Đây là *total float*; còn *free float* (trễ mà không ảnh hưởng việc kế tiếp) không nhắc — nhưng đề/keywork không yêu cầu phân biệt nên OK.

### B3. FS / SS / FF (C5, dòng 49–51) — LỆCH (1 chỗ FF)
- FS: "A xong thì B mới bắt đầu" — Đúng.
- SS: "A bắt đầu thì B được bắt đầu cùng" — Đúng.
- FF: "A xong thì B mới được tính là xong. VD: test chỉ xong khi sửa lỗi xong." — **Định nghĩa đúng, nhưng VÍ DỤ ngược logic.**
  - FF nghĩa là: predecessor (A) phải finish thì successor (B) mới được finish. Trong câu "test chỉ xong khi sửa lỗi xong" → việc "xong" của *test* (B) phụ thuộc việc "xong" của *sửa lỗi* (A). Vậy A = sửa lỗi, B = test. Nhưng về mặt nghiệp vụ, "sửa lỗi" lại thường bắt đầu *sau* khi test phát hiện lỗi → quan hệ thực tế giữa test và sửa lỗi rối, dễ khiến người đọc hiểu nhầm chiều phụ thuộc.
  - **Mức:** LỆCH — định nghĩa không sai, nhưng ví dụ dễ gây nhầm chiều predecessor/successor, giám khảo khó tính có thể trừ.
  - **Sửa đề xuất ví dụ FF rõ ràng hơn:** "Viết nội dung và biên tập bài: việc *biên tập* chỉ XONG khi việc *viết nội dung* đã XONG (cả hai cùng kết thúc gần nhau)." Hoặc: "Nhập liệu đơn hàng và đối soát: đối soát chỉ xong khi nhập liệu xong."

### B4. RACI — quy tắc "chỉ 1 A mỗi việc" (C20, dòng 121) — OK
- Sheet ghi rõ: "A = người CHỊU TRÁCH NHIỆM cuối cùng (mỗi việc CHỈ 1 người A)". Đạt yêu cầu cốt lõi.
- **Kiểm bảng RACI mẫu (dòng 124–130):** mỗi hàng (deliverable) có đúng 1 chữ A:
  - Kế hoạch dự án: A,R (PM) → 1 A. OK
  - Thiết kế giao diện: A (PM) → 1 A. OK
  - Code giỏ hàng+thanh toán: A (PM) → 1 A. OK
  - Kiểm thử + UAT: A (PM) → 1 A. OK
  - Go-live: A (Sponsor) → 1 A. OK
  - **Tất cả 5 hàng đều đúng quy tắc 1 A.** Mỗi hàng cũng có ít nhất 1 R. Bảng hợp lệ.
- **Ghi chú LỆCH nhẹ (không trừ điểm):** Hàng "Go-live" để Sponsor = A, PM = C. Thực tế PM thường là A của go-live, Sponsor là A ở cấp quyết định cao hơn. Cả hai cách đều biện hộ được (Sponsor chịu trách nhiệm cuối với tổ chức) → chấp nhận, nhưng nếu muốn an toàn nên để PM = A, Sponsor = C cho nhất quán với các hàng khác.

### B5. Scrum roles/events/artifacts (C21, dòng 132–136) — OK-NHƯNG (events)
- Roles: PO / Scrum Master / Dev team. Đúng + khớp keywork.
- Artifacts: Product backlog / Sprint backlog / Increment. Đúng.
- Events: sheet ghi **"4 sự kiện"**: Planning / Daily / Review / Retro.
  - **Scrum Guide 2020** coi **Sprint** là một event (container chứa 4 event kia) → tổng **5 events**.
  - **Tuy nhiên keywork thầy (Section 8A) ghi đúng 4 events:** "Events: Planning/Daily/Review/Retro" — KHÔNG tính Sprint là event.
  - **Kết luận:** Sheet KHỚP với chuẩn thầy → trả lời theo sheet sẽ ĐƯỢC điểm. Mức OK-NHƯNG.
  - **Ghi chú phòng hờ:** Nếu giám khảo chấm theo Scrum Guide 2020 thuần, nên thêm 1 dòng: "Sprint là khung bao 4 sự kiện trên (Scrum Guide tính 5 events, trong đó Sprint là container)." An toàn cho cả hai cách chấm.

### B6. Sprint backlog "chốt rồi giữ nguyên" (C22, dòng 140) — OK-NHƯNG
- Sheet: "Sprint backlog... chốt rồi thì giữ nguyên trong sprint đó."
- **Scrum Guide chính xác:** Sprint Goal cố định, nhưng *Sprint Backlog có thể được làm rõ và đàm phán lại* giữa PO và Dev khi hiểu thêm về công việc (scope có thể điều chỉnh miễn không phá Sprint Goal). "Giữ nguyên" là đơn giản hóa hơi cứng.
- **Mức:** OK-NHƯNG — chấp nhận ở mức cheat sheet; ý cốt lõi (Sprint backlog do Dev quản, ổn định hơn Product backlog) là đúng và đủ để được điểm.
- **Sửa đề xuất (tùy chọn):** "...chốt phạm vi cho sprint; có thể tinh chỉnh chi tiết với PO nhưng không đổi mục tiêu sprint."

### B7. Herzberg (C18, dòng 110–114) — OK
- Hai nhóm: Duy trì (hygiene: lương, điều kiện làm việc, chính sách) → đủ thì hết bất mãn nhưng không tạo động lực; Động viên (motivator: công nhận, trách nhiệm, thăng tiến) → tạo hài lòng. Đúng chuẩn.

### B8. Tuckman (C19, dòng 116–118) — OK
- Forming → Storming → Norming → Performing, mô tả đúng từng giai đoạn. Đúng. (Không nhắc Adjourning nhưng đề/keywork chỉ yêu cầu 4 giai đoạn → OK.)

---

## C. THIẾU Ý CỐT LÕI SO VỚI ĐỀ CƯƠNG / KEYWORK

### C1. BMC — 9 mảnh ghép Business Model Canvas — SAI (THIẾU HOÀN TOÀN)
- **Đề cương Section 6** liệt kê rõ nội dung ôn: "...thiết kế **9 mảnh ghép BMC**" và tài liệu Osterwalder (Business Model Generation Ch.1, 2, 4) + Chaffey Ch.2.
- **Cheat sheet KHÔNG có một dòng nào về BMC** (grep "BMC/canvas/business model/value proposition/9 mảnh" → 0 kết quả).
- **Mức:** SAI / mất điểm — nếu đề thi hỏi BMC (chủ đề chính thức trong đề cương, có hẳn 3 đầu sách tham khảo), thí sinh sẽ KHÔNG có gì để chép → mất trọn câu.
- **Sửa đề xuất — thêm 1 mục mới (gợi ý đặt cạnh C21–C23 phần Agile/BMC):**
  > **BMC — 9 mảnh ghép (Osterwalder):**
  > 1. Customer Segments (phân khúc khách hàng) — bán cho ai
  > 2. Value Propositions (giá trị mang lại) — giải quyết vấn đề gì cho khách
  > 3. Channels (kênh) — tiếp cận/giao hàng qua đâu (web, app, mạng XH)
  > 4. Customer Relationships (quan hệ KH) — chăm sóc thế nào (tự phục vụ, CSKH)
  > 5. Revenue Streams (dòng doanh thu) — kiếm tiền cách nào (bán hàng, phí ship, ads)
  > 6. Key Resources (nguồn lực chính) — cần gì (web, kho, đội ngũ)
  > 7. Key Activities (hoạt động chính) — làm gì (vận hành web, marketing, giao hàng)
  > 8. Key Partnerships (đối tác chính) — hợp tác với ai (cổng thanh toán, đơn vị vận chuyển)
  > 9. Cost Structure (cơ cấu chi phí) — tốn tiền vào đâu (hạ tầng, ads, nhân sự)
  >
  > Mẹo nhớ 4 khối: (Phải) khách hàng & giá trị; (Trái) hạ tầng vận hành; (Dưới) tiền vào – tiền ra.
- **Đây là finding nghiêm trọng nhất của bản audit.**

### C2. Tool evidence / bằng chứng công cụ (keywork 8A dòng 77) — LỆCH
- Keywork thầy có mục: "**Tool evidence:** Board screenshot + Timeline/Gantt + bug log/issue + weekly status (1 trang)."
- Cheat sheet có C25 (chọn tool) và C26 (weekly status) nhưng **không gói lại thành "4 loại bằng chứng cần nộp/trình bày"**.
- **Mức:** LỆCH — nếu đề hỏi "cần những bằng chứng/sản phẩm công cụ nào để chứng minh quản trị dự án?" thì câu trả lời rời rạc, dễ thiếu ý.
- **Sửa đề xuất:** Thêm 1 dòng vào C25 hoặc C26: "**4 bằng chứng công cụ:** ảnh chụp bảng (board) + sơ đồ Gantt/timeline + log lỗi/issue + báo cáo tuần 1 trang."

---

## D. KIỂM TRA CÁC VÍ DỤ SỐ / LOGIC TÌNH HUỐNG

### D1. PERT ví dụ (C6) — Đã kiểm ở A1 — Đúng.
### D2. EAC ví dụ (C11) — Đã kiểm ở A2 — Đúng.
### D3. EVM ví dụ định tính (C9, dòng 73) — OK
- PV=45tr, EV=40tr, AC=50tr → CPI=40/50=0,8 (<1, tiêu quá tay), SPI=40/45≈0,89 (<1, chậm). Các con số nhất quán, minh họa hợp lý cho C10. Đúng.
### D4. Logic C28 (rút 12→10 tuần) — OK
- Thứ tự fast-tracking (không tốn tiền) trước → crashing (tốn tiền) sau là khuyến nghị chuẩn. Coi là CR, đưa stakeholder 3 lựa chọn. Đúng logic PMBOK.
### D5. Logic C30 (UAT fail 2 ca critical) — OK
- Mặc định HOÃN, tiêu chí: đụng tiền/dữ liệu/bảo mật → bắt buộc hoãn; workaround; % ảnh hưởng; cân thiệt hại. Quy trình re-test → re-UAT → sign-off mới. Đúng và đầy đủ.
### D6. Triple Constraint (C27, dòng 154) — OK
- "Phạm vi – Thời gian – Chi phí là 3 cạnh, Chất lượng ở giữa; kéo 1 cạnh thì cạnh khác đổi." Đúng mô hình tam giác ràng buộc.

---

## TỔNG HỢP FINDING

| Mức | Số lượng | Mã finding |
|---|---|---|
| **SAI (mất điểm)** | **1** | C1 (Thiếu hoàn toàn BMC 9 mảnh) |
| **LỆCH (có thể bị trừ)** | **2** | B3 (ví dụ FF nhầm chiều), C2 (thiếu gói "4 tool evidence") |
| **OK-NHƯNG (đơn giản hóa chấp nhận được)** | **4** | A3 (thiếu CV/SV — đúng chuẩn thầy), B5 (4 vs 5 events Scrum), B6 (sprint backlog "giữ nguyên"), B4-ghi chú (Go-live A=Sponsor) |
| **OK (đúng hoàn toàn)** | A1, A2, B1, B2, B7, B8, D1–D6 | — |

---

## CÁC FINDING MỨC "SAI" (ƯU TIÊN SỬA NGAY)

### SAI-01 — Thiếu hoàn toàn Business Model Canvas (9 mảnh)
- **Vị trí:** toàn bộ cheat sheet (không có mục nào).
- **Vì sao SAI:** Đề cương Section 6 liệt kê BMC 9 mảnh là nội dung ôn chính thức, kèm 3 nguồn tham khảo (Osterwalder Ch.1/2/4, Chaffey Ch.2). Nếu ra đề, thí sinh không có gì để chép → mất trọn điểm câu BMC.
- **Bản sửa:** Bổ sung mục "BMC — 9 mảnh ghép" như đề xuất ở phần C1 (liệt kê đủ 9: Customer Segments, Value Propositions, Channels, Customer Relationships, Revenue Streams, Key Resources, Key Activities, Key Partnerships, Cost Structure + ví dụ shop online cho mỗi mảnh).

---

**Đánh giá tổng quát:** Cheat sheet có chất lượng tốt — mọi công thức và phép tính đều chính xác, đa số định nghĩa đạt chuẩn và khớp keywork của thầy. Lỗ hổng nghiêm trọng duy nhất là **thiếu BMC**. Cần khắc phục SAI-01 trước kỳ thi; hai finding LỆCH (B3, C2) nên sửa để chắc điểm; các mục OK-NHƯNG chỉ cần bổ sung ghi chú phòng hờ nếu còn chỗ trống trên tờ A4.
