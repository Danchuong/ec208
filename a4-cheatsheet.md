# TỜ A4 VIẾT TAY — EC208 (chép nguyên văn, chữ nhỏ, 2 mặt)

> Khung trả lời 5 bước (ghi đầu trang, áp cho MỌI câu):
> **(1) Định nghĩa → (2) Quy trình/đầu ra → (3) Công cụ/công thức → (4) Ví dụ TMĐT → (5) Kết luận**
> Ví dụ TMĐT dùng chung cho cả bài: **"Website bán hàng MVP 12 tuần: Checkout + Payment + Order Management"**

---

## MẶT 1 — KHÁI NIỆM + CÔNG THỨC

### ① SCOPE (câu 1–4)
- **Product scope** = tính năng SẢN PHẨM (vd: web có giỏ hàng, thanh toán MoMo)
- **Project scope** = CÔNG VIỆC phải làm để tạo sản phẩm (vd: design, code, test, deploy, training)
- **In-scope MVP**: catalog, giỏ hàng, checkout, payment sandbox, quản lý đơn
- **Out-scope MVP**: app mobile, loyalty, đa ngôn ngữ, AI gợi ý
- **WBS** = phân rã công việc theo deliverable, dạng cây. **Nguyên tắc 100%**: tổng con = 100% cha, không thừa không thiếu
- **WBS chống scope creep**: việc KHÔNG có trong WBS = ngoài phạm vi → muốn thêm phải qua Change Request
- **Scope creep** = phạm vi phình do yêu cầu phát sinh không kiểm soát
- **WBS mẫu (cấp 1–2)**:
  - 1. Checkout: 1.1 UI giỏ hàng, 1.2 tính phí ship, 1.3 mã giảm giá
  - 2. Payment: 2.1 tích hợp cổng (sandbox), 2.2 xử lý lỗi/refund
  - 3. Order Mgmt: 3.1 dashboard đơn, 3.2 cập nhật trạng thái, 3.3 email thông báo
  - 4. QLDA: 4.1 plan, 4.2 test/UAT, 4.3 go-live

### ② SCHEDULE (câu 5–8)
- **Activity list** = danh sách công việc từ WBS + mô tả
- **Dependency**: **FS** (xong A mới làm B — code xong mới test) | **SS** (A bắt đầu thì B bắt đầu — code & viết test song song) | **FF** (A xong thì B mới xong — test xong khi fix bug xong)
- **PERT**: `TE = (O + 4M + P)/6` ; `σ = (P − O)/6`
  - O = lạc quan, M = khả dĩ nhất, P = bi quan
  - TE = thời gian kỳ vọng; σ = độ bất định (σ lớn = rủi ro cao)
  - VD: O=4, M=6, P=14 → TE=(4+24+14)/6=7 ngày; σ=(14−4)/6≈1.67
- **Critical path** (đường găng) = chuỗi DÀI NHẤT từ đầu→cuối; task trên đường găng có **Float = 0**; trễ task găng → trễ cả dự án
- **Float/Slack** = thời gian được phép trễ mà không trễ dự án = LS − ES
- **Fast-tracking** = làm SONG SONG việc vốn tuần tự → rủi ro: làm lại (rework), KHÔNG tốn thêm tiền
- **Crashing** = THÊM nguồn lực (người, OT) → rủi ro: TĂNG chi phí, hiệu suất giảm dần

### ③ EVM (câu 9–11)
- EVM trả lời 3 câu: *đã làm được gì? tốn bao nhiêu? bao giờ/bao nhiêu thì xong?*
- **PV** = giá trị KẾ HOẠCH đến hôm nay | **EV** = giá trị việc ĐÃ làm (theo giá kế hoạch) | **AC** = chi phí THỰC đã chi | **BAC** = tổng ngân sách
- `CPI = EV/AC` (<1 = vượt chi) ; `SPI = EV/PV` (<1 = chậm tiến độ)
- `CV = EV−AC` ; `SV = EV−PV` (âm = xấu)
- `EAC = BAC/CPI` → dùng khi hiệu suất chi hiện tại TIẾP DIỄN đến cuối dự án
- **CPI<1, SPI<1 → 2 hành động PM**: (1) phân tích nguyên nhân gốc + nén tiến độ/điều chỉnh scope, (2) báo cáo stakeholder + cập nhật dự báo EAC
- VD: BAC=100tr, EV=40tr, AC=50tr, PV=45tr → CPI=0.8 (chi 1đ thu 0.8đ), SPI=0.89 (chậm), EAC=125tr

### ④ QUALITY (câu 12–15)
- **QA** = đảm bảo QUY TRÌNH đúng → PHÒNG lỗi (vd: checklist code review, chuẩn coding trước khi build payment)
- **QC** = kiểm tra SẢN PHẨM → BẮT lỗi (vd: chạy test case checkout, test thanh toán thật sandbox)
- **Quality plan tối thiểu TMĐT**: tiêu chuẩn (bảo mật HTTPS/OWASP, tốc độ <3s, mobile), test plan + test case, quality gates (QA vòng 1/2 + UAT), DoD, vai trò người test
- **UAT** = User Acceptance Test — NGƯỜI DÙNG/khách hàng test theo kịch bản nghiệp vụ thật
- **Sign-off** = văn bản XÁC NHẬN chấp nhận chính thức → chuyển trách nhiệm, được go-live
- **DoD** = Definition of Done, tiêu chí "xong". **DoD Payment (sandbox)**: ① giao dịch thành công/thất bại/refund chạy đúng sandbox ② có log giao dịch ③ xử lý lỗi + timeout ④ qua security check ⑤ UAT pass + sign-off ⑥ có docs

### ⑤ RISK + PEOPLE (câu 16–20)
- **Risk register cột**: ID | Mô tả | P (xác suất) | I (tác động) | Score=P×I | **Trigger** | Owner | Response | Contingency
- **Trigger quan trọng** vì = dấu hiệu ĐO ĐƯỢC báo rủi ro sắp xảy ra → hành động sớm trước khi thành vấn đề
- **Response**: Avoid (né) / Mitigate (giảm) / Transfer (chuyển—mua bảo hiểm, thuê ngoài) / Accept (chấp nhận + contingency)
- **3 rủi ro TMĐT + trigger**: ① Payment fraud — trigger: tỷ lệ chargeback >1% ② Traffic spike sập web — trigger: response time >3s / CPU >80% ③ Ads bị reject — trigger: tài khoản ads cảnh báo/CTR giảm >50%
- **Herzberg**: 2 nhóm yếu tố. **Hygiene** (lương, điều kiện, chính sách) — có thì KHÔNG BẤT MÃN, không tạo động lực. **Motivator** (công nhận, thành tựu, phát triển) — tạo HÀI LÒNG thật. → Hết bất mãn ≠ có động lực
- **Tuckman**: **Forming** (làm quen, lệ thuộc leader) → **Storming** (xung đột vai trò — PM phải điều phối) → **Norming** (ổn định chuẩn chung) → **Performing** (tự chủ, hiệu suất cao). Nhóm dự án 12 tuần: tuần 1–2 forming, 3–4 storming, PM đặt RACI sớm để qua nhanh
- **RACI**: **R**esponsible (người LÀM) | **A**ccountable (người CHỊU TRÁCH NHIỆM cuối — CHỈ 1 người/việc) | **C**onsulted (hỏi ý kiến) | **I**nformed (được báo)
- **RACI 5 deliverables** (PM/Dev/Designer/Tester/Sponsor): Plan: A-PM,R-PM,I-cả nhóm | UI design: R-Designer,A-PM,C-Dev | Code checkout: R-Dev,A-PM,C-Designer | Test/UAT: R-Tester,A-PM,C-Dev,I-Sponsor | Go-live: R-Dev,A-Sponsor,C-PM,I-all

### ⑥ AGILE + BMC (câu 21–23)
- **Scrum roles**: PO (own backlog, ưu tiên) / Scrum Master (gỡ vướng, bảo vệ quy trình) / Dev team
- **Events**: Sprint Planning → Daily (15') → Sprint Review (demo) → Retro (cải tiến); Sprint = 1–4 tuần
- **Artifacts**: Product backlog / Sprint backlog / Increment
- **Product backlog** = TOÀN BỘ yêu cầu, PO sở hữu, đổi liên tục ≠ **Sprint backlog** = phần CAM KẾT cho 1 sprint, Dev sở hữu, cố định trong sprint
- **Kanban WIP limit** = giới hạn số việc đang làm → lộ điểm nghẽn, ép làm xong trước khi nhận mới, flow liên tục
- **BMC 9 mảnh**: Customer Segments, Value Proposition, Channels, Customer Relationships, Revenue Streams, Key Resources, Key Activities, Key Partners, Cost Structure

---

## MẶT 2 — CÂU TÌNH HUỐNG (24–30) + CHANGE

### ⑦ CHANGE CONTROL (câu 27)
- **CR 5 bước**: ① Log request → ② Phân tích impact (scope/time/cost/risk/quality) → ③ Quyết định (approve/defer/reject) → ④ Cập nhật baseline → ⑤ Communicate
- **Triple constraint**: Scope–Time–Cost (Quality ở giữa). Đổi 1 cạnh → ít nhất 1 cạnh khác đổi theo. VD: thêm tính năng (scope↑) → thêm thời gian hoặc tiền

### Câu 24 — Scrum hay Kanban cho 12 tuần? → CHỌN SCRUM, 3 lý do:
① Yêu cầu TMĐT thay đổi nhanh → sprint 2 tuần nhận feedback định kỳ ② Deliver tăng dần → demo được cho stakeholder mỗi sprint ③ Timebox rõ → khớp deadline 12 tuần (6 sprint), dễ đo velocity. (Kanban hợp vận hành/bug/content sau go-live)

### Câu 25 — Chọn tool theo tiêu chí:
Quy mô team / phương pháp (Agile↔Waterfall) / chi phí / tích hợp / learning curve
- **Jira**: team dev, Scrum, cần report + tích hợp CI/CD
- **Trello**: team nhỏ, Kanban đơn giản, miễn phí, dễ học
- **MS Project**: Waterfall, cần Gantt + critical path + báo cáo formal

### Câu 26 — Weekly status 1 trang:
① Tiến độ vs kế hoạch (% + milestone) ② Việc làm tuần này/tuần tới ③ Chỉ số (SPI/CPI hoặc burndown) ④ Risks & Issues mới ⑤ Quyết định cần xin (decisions needed) ⑥ Blockers

### Câu 28 — Rút 12 → 10 tuần:
① Coi như Change Request → phân tích impact ② Nén đường găng: **fast-track** (làm song song) trước, **crash** (thêm người) nếu có budget ③ Đề xuất cắt scope ngoài MVP (defer phase 2) ④ Trình stakeholder chọn: thêm tiền / bớt scope / chấp nhận rủi ro ⑤ Cập nhật baseline + thông báo

### Câu 29 — Budget −30% vẫn go-live:
- **GIỮ** (core đem doanh thu): catalog, giỏ hàng, checkout, payment, quản lý đơn cơ bản — KHÔNG cắt test/bảo mật payment
- **CẮT/DỜI** phase 2: loyalty, đa ngôn ngữ, app mobile, AI gợi ý, tích hợp marketing nâng cao
- Nguyên tắc: bảo vệ MVP + critical path + quality gates; làm CR, cập nhật baseline

### Câu 30 — UAT fail 2 case critical:
→ **DELAY** (mặc định). Tiêu chí quyết định: ① Severity: lỗi đụng TIỀN/dữ liệu/bảo mật (payment sai, mất đơn) → bắt buộc delay ② Có workaround tạm? ③ Tần suất ảnh hưởng user ④ Chi phí delay vs chi phí mất uy tín/khách. Nếu lỗi critical ở payment → không bao giờ go-live; fix → re-test → UAT lại → sign-off mới go-live

---

## MẸO PHÒNG THI (không cần chép)
- Câu nào cũng trả lời đủ 5 bước → ăn điểm cấu trúc
- Ví dụ TMĐT: luôn xài "web bán hàng MVP: checkout/payment/order" — 1 ví dụ xài cả bài
- Câu tính toán: viết công thức trước, thay số sau (có điểm từng bước)
- σ là chữ sigma; nhớ cặp: CPI–AC (tiền), SPI–PV (tiến độ) — chữ P trong SPI = Plan
