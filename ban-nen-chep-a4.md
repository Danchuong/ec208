# BẢN NÉN — CHÉP TAY LÊN A4 (2 mặt)
# Học từ ban-dai-de-hoc.md TRƯỚC, rồi chép bản này. Ký hiệu: → = dẫn đến; vs = so với; ① ② = bước.

> **HƯỚNG DẪN CHÉP (không chép phần này):**
> - Mỗi mặt chia 2 cột, viết theo cột. Số câu (C1, C2...) viết TO, khoanh tròn ở lề trái.
> - Công thức đóng KHUNG. Khối "GHI NHỚ" đặt góc phải trên Mặt 1.
> - Mặt 1 = C1–C23. Mặt 2 = BMC + C24–C30. Đầu mỗi mặt ghi dòng mục lục.

---

## MẶT 1 — đầu mặt ghi: `C1-4 Scope | C5-8 Tiến độ | C9-11 Tiền | C12-15 Chất lượng | C16-20 Rủi ro/Người | C21-23 Agile`

**KHUNG TRẢ LỜI 5 BƯỚC (mọi câu):** ①nó là gì ②dùng làm gì ③công thức ④ví dụ shop ⑤kết luận 1 câu.
**Ví dụ cả bài:** web bán hàng 12 tuần: Giỏ hàng + Thanh toán + Quản lý đơn.

**[GHI NHỚ — đóng khung góc]**
- TE=(O+4M+P)/6 ; σ=(P−O)/6
- CPI=EV/AC ; SPI=EV/PV ; EAC=BAC/CPI ; CV=EV−AC ; SV=EV−PV (<1 / âm = XẤU)
- CR 5 bước: Ghi→Phân tích→Quyết→Cập nhật→Báo
- BMC: Khách–Giátrị–Kênh–Quanhệ–Doanhthu–Nguồnlực–Hoạtđộng–Đốitác–Chiphí

**C1.** Product scope = sản phẩm CÓ GÌ (web có giỏ hàng, thanh toán MoMo). Project scope = VIỆC phải làm để ra nó (thiết kế, code, test, đào tạo). Nhà có mấy phòng vs các việc xây nhà. Chốt cả hai từ đầu.

**C2.** In-scope: trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn, đăng nhập. Out-scope: app điện thoại, tích điểm, đa ngôn ngữ, AI gợi ý. Viết rõ 2 danh sách → khách hết cãi "tưởng có".

**C3.** WBS = chia nhỏ toàn bộ việc thành cây việc lớn→nhỏ. Quy tắc 100%: cộng việc con = đúng 100% việc cha. Scope creep = phạm vi phình vì khách xin thêm không kiểm soát. WBS chống creep: ngoài WBS = không làm, muốn thêm → CR (C27).

**C4.** WBS mẫu: 1.Checkout: 1.1 giao diện giỏ, 1.2 phí ship, 1.3 mã giảm. 2.Payment: 2.1 nối cổng thanh toán (bản thử), 2.2 lỗi/hoàn tiền. 3.Đơn hàng: 3.1 màn hình đơn, 3.2 trạng thái, 3.3 email. 4.QLDA: 4.1 kế hoạch, 4.2 test, 4.3 go-live.

**C5.** Activity list = danh sách việc cụ thể từ WBS. Quan hệ A→B (F=xong, S=bắt đầu): FS: A xong → B bắt đầu (code xong mới test — phổ biến nhất). SS: A bắt đầu → B bắt đầu cùng (vừa code vừa viết tài liệu). FF: A xong → B mới được tính xong (viết mô tả xong → duyệt nội dung mới xong). Kết: đúng quan hệ mới vẽ được đường găng; TMĐT đa số FS.

**C6.** PERT: O=lạc quan, M=thường nhất, P=bi quan. **TE=(O+4M+P)/6** = thời gian dự kiến. **σ("xích-ma")=(P−O)/6** = độ khó đoán, càng lớn rủi ro càng cao. VD: O=4,M=6,P=14 → TE=42/6=**7 ngày**; σ=10/6≈**1,67**. Kết: có cơ sở thay vì đoán bừa.

**C7.** Critical path (đường găng) = chuỗi việc đầu→cuối DÀI NHẤT, quyết định ngày xong; trễ 1 ngày → dự án trễ 1 ngày. Float = số ngày được trễ mà không trễ dự án; task găng Float=0. VD: Thiết kế→Code giỏ→Code thanh toán→Test→Go-live là găng, code thanh toán trễ 2 ngày → go-live trễ 2 ngày; "viết tài liệu" float 3 ngày = trễ không sao. Kết: PM canh task găng sát nhất.

**C8.** Fast-tracking = làm 2 việc SONG SONG (chưa thiết kế xong đã code) → rủi ro LÀM LẠI, không tốn tiền. Crashing = THÊM người/giờ → nhanh nhưng TỐN TIỀN, thêm người lắm hiệu quả giảm. Kết: fast-track trước, crash sau, chỉ áp lên task GĂNG.

**C9–C11 (EVM — 1 ví dụ chung):** BAC=100tr (tổng ngân sách). Hết tuần 6: kế hoạch phải xong 45tr việc (**PV**), thật xong 40tr (**EV** — việc xong quy ra tiền theo giá kế hoạch, vd "giỏ hàng=20tr" xong thì +20tr), đã tiêu 50tr (**AC**).
- **C9.** EVM = đo sức khỏe dự án bằng 3 số tiền trên: phải làm được bao nhiêu? làm được bao nhiêu? tiêu bao nhiêu?
- **C10.** **CPI=EV/AC**=40/50=**0,8**: bỏ 1đ thu 0,8đ → tiêu lố (C=Cost=tiền). **SPI=EV/PV**=40/45≈**0,89**: chạy 89% tốc độ → chậm (S=Schedule, P=Plan). =1 chuẩn, <1 xấu, >1 tốt. 2 hành động PM: ①tìm nguyên nhân + fast-track/cắt việc phụ ②tính lại EAC (C11) + báo sếp.
- **C11.** EAC = dự báo cuối dự án tiêu tổng bao nhiêu. **EAC=BAC/CPI** khi tin mức tiêu hiện tại TIẾP DIỄN. =100/0,8=**125tr** → sẽ lố 25tr. Kết: cảnh báo sớm thay vì cuối kỳ vỡ lở.

**C12.** Quality plan tối thiểu TMĐT: ①tiêu chuẩn: bảo mật (khóa an toàn HTTPS = ổ khóa trình duyệt, mã hóa dữ liệu), tải trang <3s, chạy tốt mobile ②test case = các tình huống bấm thử (đặt hàng/thanh toán/hoàn tiền) ③cổng chất lượng: test nội bộ vòng 1-2 → khách thử (UAT, C14) ④DoD = tiêu chí "xong" (C15) ⑤ai test, khi nào. Kết: chốt trước "thế nào là đạt" → nghiệm thu hết cãi.

**C13.** QA = lo QUY TRÌNH, PHÒNG lỗi (quy định code thanh toán phải người thứ 2 soát). QC = kiểm SẢN PHẨM, BẮT lỗi (bấm thử đặt hàng 20 lần). Kết: QA phòng bệnh (trước/trong), QC chữa bệnh (sau); thanh toán làm gắt nhất vì đụng tiền.

**C14.** UAT = khách TỰ TAY dùng thử theo tình huống thật trước go-live. Sign-off = khách KÝ văn bản chấp nhận → mới được go-live, là bằng chứng khi tranh cãi.

**C15.** DoD Payment (sandbox = môi trường thử, tiền giả): ①thành công/thất bại/hoàn tiền chạy đúng ②có log giao dịch ③xử lý lỗi mạng/quá giờ ④qua kiểm bảo mật ⑤UAT đạt + sign-off ⑥có tài liệu. Kết: DoD viết trước, cả nhóm + khách đồng ý → hết cãi "xong chưa".

**C16.** Risk register cột: Rủi ro | P (xác suất) | I (thiệt hại) | Điểm=P×I | Trigger | Owner | Ứng phó | Dự phòng. 4 ứng phó: Né / Giảm / Chuyển (bảo hiểm, thuê ngoài) / Chấp nhận + dự phòng. Trigger = dấu hiệu ĐO ĐƯỢC báo rủi ro sắp xảy → hành động SỚM. VD dòng mẫu: "sập web khi sale | P=3 | I=5 | 15 | máy chủ >80% | kỹ thuật | giảm: thuê thêm máy chủ | bật chia tải". Kết: có trigger = chặn trước, không chữa cháy.

**C17.** 3 rủi ro TMĐT + trigger + ứng phó: ①Gian lận thanh toán — đòi hoàn tiền (chargeback) >1% đơn — thêm lớp xác thực. ②Đông khách sập web — tải >3s / máy chủ >80% — thuê thêm máy chủ tự động. ③Ads bị khóa — tài khoản cảnh báo, hiển thị rớt mạnh — kênh quảng cáo dự phòng. Kết: mỗi rủi ro = trigger đo được + owner + cách xử chuẩn bị trước.

**C18.** Herzberg 2 nhóm: DUY TRÌ (lương, chỗ ngồi, chính sách) → đủ thì KHÔNG BẤT MÃN nhưng không hăng hơn. ĐỘNG VIÊN (khen, việc quan trọng, thăng tiến) → mới tạo HÀI LÒNG. Kết: lương đủ chỉ hết bất mãn; muốn cháy hết mình cần công nhận + phát triển.

**C19.** Tuckman: Forming (dè dặt, chờ chỉ việc) → Storming (cãi nhau, tranh vai — nguy hiểm nhất) → Norming (thống nhất luật chung) → Performing (tự giác, hiệu suất cao). 12 tuần: tuần 1-2 forming, 3-4 storming → PM phân vai RACI (C20) sớm. Kết: xung đột đầu kỳ là bình thường, PM giúp qua nhanh.

**C20.** RACI: R=LÀM | A=CHỊU TRÁCH NHIỆM cuối (CHỈ 1 A/việc) | C=hỏi ý | I=báo tin. Bảng (thứ tự cố định: PM/Dev/Designer/Tester/Sponsor):
- Kế hoạch: A,R / I / I / I / C
- Thiết kế UI: A / C / R / I / I
- Code giỏ+thanh toán: A / R / C / I / I
- Test+UAT: A / C / I / R / I
- Go-live: A / R / I / I / C
Kết: rõ ai làm–ai chịu–hỏi ai–báo ai → hết đùn đẩy.

**C21.** Scrum = làm theo vòng ngắn (sprint 1-4 tuần), mỗi vòng ra 1 phần dùng được. Roles: PO (chủ sản phẩm, quyết ưu tiên) / Scrum Master (gỡ vướng, giữ luật) / Dev. Events: Planning → Daily 15' → Review (demo khách) → Retro (rút kinh nghiệm). (Scrum Guide 2020: +Sprint = event thứ 5, khung bao). Artifacts: Product backlog / Sprint backlog / Increment.

**C22.** Product backlog = TẤT CẢ mong muốn, PO quản, đổi liên tục. Sprint backlog = phần chọn cho 1 sprint, Dev quản, giữ mục tiêu sprint. Thực đơn vs món gọi bữa nay.

**C23.** Kanban = bảng Cần làm–Đang làm–Xong. WIP limit = giới hạn cột "Đang làm" (vd ≤3) → xong cũ mới nhận mới, lộ chỗ nghẽn, chảy đều. Hợp vận hành/bug/content sau go-live.

---

## MẶT 2 — đầu mặt ghi: `BMC | C24 Scrum/Kanban | C25 Tool | C26 Báo cáo | C27 CR★ | C28-30 Tình huống`

**[BMC] 9 mảnh (Osterwalder)** — bảng 1 trang mô tả cách kiếm tiền:
①Customer Segments — bán cho AI (giới trẻ mua phụ kiện) ②Value Propositions — giá trị GÌ (rẻ, giao 2h) ③Channels — kênh NÀO (web, MXH, shipper) ④Customer Relationships — chăm sóc SAO (chat, đổi trả 7 ngày) ⑤Revenue Streams — tiền VÀO từ đâu (bán hàng, phí ship, ads) ⑥Key Resources — CẦN gì (web, kho, đội ngũ) ⑦Key Activities — LÀM gì (vận hành, marketing, giao hàng) ⑧Key Partnerships — đối tác AI (cổng thanh toán, vận chuyển) ⑨Cost Structure — tiền RA đâu (máy chủ, ads, nhân sự).
Nhớ 4 khối: PHẢI=khách+giá trị(①-⑤) | TRÁI=vận hành(⑥-⑧) | DƯỚI=tiền ra⑨ tiền vào⑤.

**C27 ★ (học trước — C28-30 dùng lại).** CR 5 bước: ①GHI nhận → ②PHÂN TÍCH ảnh hưởng 5 mặt (phạm vi/thời gian/tiền/rủi ro/chất lượng) → ③QUYẾT: duyệt/hoãn/từ chối → ④CẬP NHẬT baseline → ⑤BÁO mọi người. Triple constraint: Phạm vi–Thời gian–Chi phí = 3 cạnh tam giác, Chất lượng ở giữa; kéo 1 cạnh → cạnh khác đổi. VD: thêm tính năng → thêm thời gian hoặc tiền, không thì chất lượng giảm.

**C24.** Chọn SCRUM cho 12 tuần, 3 lý do: ①yêu cầu hay đổi → sprint 2 tuần nhận góp ý kịp ②mỗi sprint giao phần chạy được → khách yên tâm ③12 tuần = 6 sprint đều nhịp, đo được tốc độ. (Kanban hợp vận hành SAU go-live.)

**C25.** Tiêu chí chọn tool: quy mô nhóm / Agile hay truyền thống / tiền / báo cáo / dễ học. Trello: nhóm nhỏ, Kanban, miễn phí, dễ nhất. Jira: nhóm dev Scrum, báo cáo + nối công cụ code. MS Project: truyền thống, Gantt + đường găng + báo cáo sếp lớn. **4 bằng chứng công cụ:** ảnh board + Gantt/timeline + sổ lỗi + báo cáo tuần 1 trang.

**C26.** Báo cáo tuần 1 trang: ①tiến độ vs kế hoạch (%, mốc) ②tuần này/tuần tới làm gì ③SPI/CPI ④rủi ro & vấn đề mới ⑤việc KẸT (blocker) ⑥việc cần sếp QUYẾT.

**C28.** Rút 12→10 tuần: ①coi là CR → chạy 5 bước (C27) ②nén ĐƯỜNG GĂNG: fast-track trước (miễn phí), crash sau (nếu còn tiền) ③đề xuất dời tính năng phụ sang đợt 2 ④đưa sếp 3 lựa chọn: thêm tiền / bớt tính năng / chịu rủi ro — HỌ chọn ⑤cập nhật baseline + báo.

**C29.** Budget −30% vẫn go-live: GIỮ thứ ra tiền: trang sản phẩm, giỏ, thanh toán, đơn cơ bản; KHÔNG cắt test + bảo mật thanh toán. CẮT/DỜI đợt 2: tích điểm, đa ngôn ngữ, app, AI, marketing nâng cao. Kết: bảo vệ MVP + chất lượng phần đụng tiền; làm CR (C27), cập nhật baseline, báo các bên.

**C30.** UAT rớt 2 ca critical → HOÃN (mặc định). Tiêu chí: ①đụng TIỀN/dữ liệu/bảo mật (trừ tiền sai, mất đơn) → BẮT BUỘC hoãn ②có chữa cháy tạm (workaround)? ③% khách bị ảnh hưởng ④thiệt hại hoãn vs mất uy tín. Quy trình: sửa → test lại → UAT lại → sign-off mới → go-live.
