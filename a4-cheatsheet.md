# TỜ A4 — EC208 — BẢN "0 KIẾN THỨC VẪN LÀM ĐƯỢC BÀI"

> **Cách dùng tờ này:** Đề thi sẽ hỏi giống 30 câu dưới. Tìm số câu → chép đáp án → thêm 1 câu ví dụ + 1 câu kết luận là đủ ý.
>
> **Mọi câu trả lời theo 5 bước:** ① Nó là gì → ② Dùng để làm gì → ③ Công thức/công cụ (nếu có) → ④ Ví dụ shop online → ⑤ Kết luận 1 câu.
>
> **Ví dụ dùng cho CẢ BÀI THI:** "Dự án làm website bán hàng trong 12 tuần, gồm 3 phần: Giỏ hàng–thanh toán (Checkout/Payment) và Quản lý đơn hàng (Order Management)."

---

## TỪ ĐIỂN MINI (đọc trước, 30 giây)
- **Dự án TMĐT** = làm ra 1 website bán hàng
- **PM** = người quản lý dự án (trưởng nhóm)
- **Scope** = phạm vi = "làm những gì, KHÔNG làm những gì"
- **Stakeholder** = các bên liên quan (sếp, khách hàng, nhóm làm)
- **Baseline** = bản kế hoạch GỐC đã chốt (sườn để so sánh)
- **Go-live** = đưa website ra chạy thật cho khách dùng
- **MVP** = bản tối thiểu chạy được (chỉ có tính năng cốt lõi để bán được hàng)

---

## MẶT 1 — ĐÁP ÁN CÂU 1–23

**C1. Product scope vs Project scope?**
- Product scope = SẢN PHẨM có những tính năng gì. VD: web có giỏ hàng, có thanh toán MoMo.
- Project scope = những CÔNG VIỆC phải làm để ra sản phẩm đó. VD: thiết kế giao diện, viết code, kiểm thử, đào tạo nhân viên.
- Mẹo nhớ: Product = cái nhà có mấy phòng; Project = các việc xây nhà (đổ móng, xây tường, sơn).

**C2. In-scope / Out-of-scope cho web bán hàng MVP:**
- In-scope (CÓ làm): trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn, đăng nhập.
- Out-of-scope (KHÔNG làm đợt này): app điện thoại, tích điểm, nhiều ngôn ngữ, AI gợi ý.
- Viết rõ 2 danh sách này để sau khách không cãi "tưởng có cái này".

**C3. WBS là gì? Sao chống được scope creep?**
- WBS = bảng chia nhỏ toàn bộ công việc dự án thành từng việc con, dạng cây (việc lớn → việc nhỏ).
- Quy tắc 100%: cộng hết việc con = đúng 100% việc cha, không thiếu không thừa.
- Scope creep = phạm vi PHÌNH RA vì khách cứ xin thêm tính năng mà không kiểm soát.
- WBS chống creep vì: việc nào KHÔNG nằm trong WBS = không làm; muốn thêm phải làm thủ tục xin thay đổi (câu 27).

**C4. WBS mẫu (cấp 1–2):**
1. Giỏ hàng–Checkout: 1.1 giao diện giỏ hàng, 1.2 tính phí ship, 1.3 mã giảm giá
2. Thanh toán–Payment: 2.1 nối cổng thanh toán (bản thử), 2.2 xử lý lỗi/hoàn tiền
3. Quản lý đơn: 3.1 màn hình xem đơn, 3.2 đổi trạng thái đơn, 3.3 email báo khách
4. Quản lý dự án: 4.1 lập kế hoạch, 4.2 kiểm thử, 4.3 đưa lên chạy thật

**C5. Activity list? FS/SS/FF?**
- Activity list = danh sách các việc cụ thể lấy ra từ WBS.
- Quan hệ trước–sau giữa 2 việc A, B:
  - **FS** (Finish-to-Start): A XONG thì B mới BẮT ĐẦU. VD: code xong mới test. (phổ biến nhất)
  - **SS** (Start-to-Start): A bắt đầu thì B được bắt đầu cùng. VD: vừa code vừa viết tài liệu.
  - **FF** (Finish-to-Finish): A xong thì B mới được tính là xong. VD: test chỉ xong khi sửa lỗi xong.

**C6. PERT, TE và σ?**
- Ước lượng thời gian 1 việc bằng 3 con số: O = nhanh nhất, M = thường là vậy, P = chậm nhất.
- **TE = (O + 4M + P) ÷ 6** → thời gian DỰ KIẾN hợp lý.
- **σ = (P − O) ÷ 6** → độ DAO ĐỘNG; σ càng lớn = càng khó đoán = rủi ro cao.
- VD: O=4, M=6, P=14 ngày → TE = (4+24+14)/6 = **7 ngày**; σ = (14−4)/6 ≈ **1,67**.

**C7. Critical path? Float?**
- Critical path (đường găng) = chuỗi công việc nối từ đầu đến cuối dự án có TỔNG thời gian DÀI NHẤT → quyết định dự án mất bao lâu.
- Việc trên đường găng trễ 1 ngày → CẢ DỰ ÁN trễ 1 ngày.
- Float (Slack) = số ngày 1 việc được phép trễ mà không làm trễ dự án. Việc trên đường găng có Float = 0.

**C8. Fast-tracking vs Crashing (2 cách rút ngắn tiến độ):**
- **Fast-tracking** = đem 2 việc vốn làm lần lượt ra làm SONG SONG. Không tốn thêm tiền, nhưng rủi ro PHẢI LÀM LẠI (vì việc sau bắt đầu khi việc trước chưa xong hẳn).
- **Crashing** = THÊM người/làm thêm giờ. Nhanh hơn nhưng TỐN THÊM TIỀN, và thêm người nhiều quá thì hiệu quả giảm.

**C9. EVM là gì? PV/EV/AC?**
- EVM = cách đo sức khỏe dự án bằng tiền, trả lời 3 câu: kế hoạch đến nay phải làm được bao nhiêu? thực tế làm được bao nhiêu? đã tiêu bao nhiêu?
- **PV** = theo kế hoạch, đến hôm nay PHẢI làm được lượng việc trị giá bao nhiêu.
- **EV** = lượng việc THẬT SỰ đã làm xong, tính theo giá kế hoạch.
- **AC** = số tiền THẬT đã tiêu.
- VD: kế hoạch tuần 6 phải xong việc trị giá 45 triệu (PV), thật ra mới xong 40 triệu (EV), mà đã tiêu 50 triệu (AC).

**C10. CPI<1, SPI<1 nghĩa gì? PM làm gì?**
- **CPI = EV ÷ AC**. CPI < 1 = đang TIÊU QUÁ tay (1 đồng bỏ ra thu về <1 đồng việc).
- **SPI = EV ÷ PV**. SPI < 1 = đang CHẬM tiến độ.
- Mẹo nhớ: chữ P trong S**P**I = **P**lan = so với kế hoạch thời gian; CPI có C = Cost = tiền.
- 2 việc PM làm ngay: ① tìm nguyên nhân gốc rồi rút ngắn tiến độ/cắt bớt việc; ② báo cáo sếp/khách + tính lại dự báo tổng chi (EAC).

**C11. EAC? Khi nào dùng BAC/CPI?**
- BAC = tổng ngân sách được duyệt. EAC = DỰ BÁO cuối dự án sẽ tiêu hết tổng bao nhiêu.
- **EAC = BAC ÷ CPI** dùng khi tin rằng mức tiêu xài hiện tại sẽ TIẾP TỤC như vậy đến cuối.
- VD: BAC=100tr, CPI=0,8 → EAC = 100/0,8 = **125tr** (sẽ lố 25tr nếu không sửa).

**C12. Quality plan tối thiểu cho TMĐT gồm:**
① Tiêu chuẩn chất lượng: bảo mật (khóa HTTPS, chống hack), tốc độ tải trang <3 giây, chạy tốt trên điện thoại. ② Danh sách ca kiểm thử (test case). ③ Các "cổng chất lượng": test nội bộ vòng 1, 2 rồi mới cho khách test (UAT). ④ Định nghĩa "xong" (DoD). ⑤ Ai test, test khi nào.

**C13. QA vs QC?**
- **QA** = lo cho QUY TRÌNH đúng để KHÔNG SINH RA lỗi (phòng bệnh). VD: đặt quy định code thanh toán phải có người thứ 2 soát lại trước khi chạy.
- **QC** = KIỂM TRA sản phẩm để BẮT lỗi (chữa bệnh). VD: bấm thử đặt hàng + thanh toán 20 lần xem có lỗi không.

**C14. UAT? Sign-off?**
- UAT = bước cho NGƯỜI DÙNG/KHÁCH HÀNG tự tay dùng thử theo tình huống thật (đặt hàng, trả tiền) trước khi chạy thật.
- Sign-off = khách KÝ XÁC NHẬN bằng văn bản "tôi chấp nhận sản phẩm" → từ đó mới được go-live, sau này có tranh cãi thì lấy chữ ký làm bằng chứng.

**C15. DoD cho module Payment (bản thử sandbox):**
Được tính là XONG khi: ① thanh toán thành công / thất bại / hoàn tiền đều chạy đúng trên môi trường thử; ② có lưu lại lịch sử giao dịch (log); ③ xử lý được lỗi mạng, quá giờ; ④ qua kiểm tra bảo mật; ⑤ khách test UAT đạt và đã ký sign-off; ⑥ có tài liệu hướng dẫn.

**C16. Risk register cần cột gì? Sao trigger quan trọng?**
- Risk register = bảng theo dõi rủi ro, gồm cột: Tên rủi ro | Xác suất (P) | Mức thiệt hại (I) | Điểm = P×I | **Trigger** | Người phụ trách (Owner) | Cách ứng phó | Kế hoạch dự phòng.
- Trigger = DẤU HIỆU ĐO ĐƯỢC báo rủi ro sắp xảy ra. Quan trọng vì thấy dấu hiệu là hành động SỚM, không đợi cháy mới chữa.
- 4 cách ứng phó: Né (avoid) / Giảm (mitigate) / Đẩy cho bên khác như mua bảo hiểm (transfer) / Chấp nhận (accept).

**C17. 3 rủi ro chí mạng TMĐT + trigger đo được:**
① Gian lận thanh toán — trigger: tỷ lệ đòi hoàn tiền (chargeback) vượt 1%.
② Khách vào đông sập web — trigger: trang tải chậm hơn 3 giây / máy chủ chạy quá 80% công suất.
③ Quảng cáo bị từ chối/khóa — trigger: tài khoản quảng cáo nhận cảnh báo, lượt hiển thị rớt mạnh.

**C18. Herzberg: 'hài lòng' vs 'không bất mãn'?**
- Thuyết 2 nhóm yếu tố về động lực làm việc:
- Nhóm DUY TRÌ (lương, chỗ ngồi, chính sách): có đủ thì nhân viên KHÔNG BẤT MÃN — nhưng không vì thế mà hăng hái.
- Nhóm ĐỘNG VIÊN (được khen, được giao việc quan trọng, được thăng tiến): cái này mới tạo HÀI LÒNG, làm việc hăng.
- Kết luận: trả lương đủ chỉ làm hết bất mãn; muốn nhân viên cháy hết mình phải có công nhận + cơ hội phát triển.

**C19. Tuckman — 4 giai đoạn nhóm:**
Forming (mới lập, còn dè dặt, chờ trưởng nhóm chỉ) → Storming (cãi nhau, tranh vai trò — giai đoạn nguy hiểm) → Norming (thống nhất luật chơi chung) → Performing (chạy mượt, tự giác, hiệu quả cao).
- Áp vào dự án 12 tuần: tuần 1–2 forming, tuần 3–4 dễ storming → PM nên phân vai rõ (bảng RACI) ngay từ đầu để vượt nhanh.

**C20. RACI là gì? + bảng mẫu 5 sản phẩm:**
- R = người LÀM | A = người CHỊU TRÁCH NHIỆM cuối cùng (mỗi việc CHỈ 1 người A) | C = người được HỎI Ý KIẾN | I = người được BÁO TIN.
- Bảng mẫu (nhóm: PM, Dev=lập trình, Designer=thiết kế, Tester=kiểm thử, Sponsor=sếp):

| Sản phẩm | PM | Dev | Designer | Tester | Sponsor |
|---|---|---|---|---|---|
| Kế hoạch dự án | A,R | I | I | I | C |
| Thiết kế giao diện | A | C | R | I | I |
| Code giỏ hàng+thanh toán | A | R | C | I | I |
| Kiểm thử + UAT | A | C | I | R | I |
| Go-live | C | R | I | I | A |

**C21. Scrum: roles/events/artifacts?**
- Scrum = cách làm dự án theo từng vòng ngắn (sprint) 1–4 tuần, mỗi vòng ra 1 phần sản phẩm dùng được.
- 3 vai trò: **PO** (chủ sản phẩm — quyết làm gì trước) / **Scrum Master** (gỡ vướng, giữ đúng luật chơi) / **Dev team** (nhóm làm).
- 4 sự kiện: Planning (họp chọn việc cho sprint) → Daily (15 phút mỗi sáng: hôm qua làm gì, nay làm gì, vướng gì) → Review (demo cho khách xem) → Retro (nhóm tự rút kinh nghiệm).
- 3 sản phẩm: Product backlog / Sprint backlog / Increment (phần sản phẩm chạy được sau mỗi sprint).

**C22. Product backlog vs Sprint backlog?**
- Product backlog = danh sách TẤT CẢ mọi thứ muốn làm, PO quản, xếp ưu tiên, thay đổi liên tục.
- Sprint backlog = phần NHỎ được chọn ra để làm trong 1 sprint, nhóm Dev quản, chốt rồi thì giữ nguyên trong sprint đó.
- Ví nôm na: backlog = cả thực đơn; sprint backlog = món đã gọi cho bữa nay.

**C23. Kanban WIP limit để làm gì?**
- Kanban = bảng 3 cột: Cần làm – Đang làm – Xong.
- WIP limit = GIỚI HẠN số việc được nằm ở cột "Đang làm" (VD tối đa 3).
- Tác dụng: ép làm XONG việc cũ rồi mới nhận việc mới → không ôm đồm, lộ ra chỗ tắc nghẽn, công việc chảy đều.

---

## MẶT 2 — CÂU TÌNH HUỐNG 24–30 (đề hay hỏi nhất)

**C27 (học trước vì C28–30 dùng lại). Quy trình Change Request (xin thay đổi) 5 bước:**
① GHI NHẬN yêu cầu vào sổ → ② PHÂN TÍCH ảnh hưởng tới 5 thứ: phạm vi/thời gian/tiền/rủi ro/chất lượng → ③ QUYẾT ĐỊNH: duyệt / hoãn / từ chối → ④ CẬP NHẬT kế hoạch gốc (baseline) → ⑤ THÔNG BÁO cho mọi người.
- **Triple constraint (bộ 3 ràng buộc)** = Phạm vi – Thời gian – Chi phí là 3 cạnh tam giác, Chất lượng ở giữa. Kéo 1 cạnh thì cạnh khác PHẢI đổi theo. VD: khách đòi thêm tính năng (phạm vi tăng) → phải thêm thời gian hoặc thêm tiền, không thì chất lượng giảm.

**C24. Chọn Scrum hay Kanban cho dự án 12 tuần? → CHỌN SCRUM, 3 lý do:**
① Yêu cầu web bán hàng hay thay đổi → sprint 2 tuần giúp nhận góp ý của khách thường xuyên, sửa hướng kịp. ② Mỗi sprint giao 1 phần chạy được → sếp/khách thấy tiến triển, yên tâm. ③ 12 tuần chia đẹp = 6 sprint, có nhịp rõ ràng, dễ đo tốc độ nhóm. (Kanban hợp hơn cho việc vận hành, sửa lỗi lặt vặt SAU khi web đã chạy.)

**C25. Chọn tool (Jira/Trello/MS Project) theo tiêu chí nào?**
- Tiêu chí: nhóm to hay nhỏ? làm Agile hay truyền thống? tiền? cần báo cáo gì? dễ học không?
- **Trello**: nhóm nhỏ, bảng Kanban đơn giản, miễn phí, dễ học nhất.
- **Jira**: nhóm lập trình làm Scrum, cần báo cáo + nối với công cụ code.
- **MS Project**: dự án kiểu truyền thống, cần sơ đồ Gantt + đường găng + báo cáo cho sếp lớn.

**C26. Báo cáo tuần (1 trang) gồm:**
① Tiến độ so với kế hoạch (% xong, mốc nào đạt/trễ) ② Tuần này làm gì – tuần sau làm gì ③ Chỉ số sức khỏe (SPI/CPI) ④ Rủi ro & vấn đề mới ⑤ Việc đang bị KẸT (blocker) ⑥ Việc cần sếp QUYẾT.

**C28. Bị rút 12 tuần → 10 tuần, làm gì?**
① Coi đây là 1 yêu cầu thay đổi → chạy quy trình CR 5 bước (C27), phân tích ảnh hưởng. ② Rút ngắn ĐƯỜNG GĂNG: ưu tiên fast-tracking (làm song song — không tốn tiền) trước, rồi mới crashing (thêm người — tốn tiền) nếu có ngân sách. ③ Đề xuất dời tính năng không cốt lõi sang đợt 2. ④ Đưa sếp/khách 3 lựa chọn: thêm tiền / bớt tính năng / chấp nhận rủi ro — HỌ chọn. ⑤ Chốt xong cập nhật kế hoạch + báo mọi người.

**C29. Budget bị cắt 30% mà vẫn phải go-live?**
- GIỮ (thứ ra tiền): trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn cơ bản. TUYỆT ĐỐI không cắt kiểm thử + bảo mật phần thanh toán.
- CẮT/DỜI sang đợt 2: tích điểm, đa ngôn ngữ, app điện thoại, AI gợi ý, marketing nâng cao.
- Nguyên tắc trả lời: bảo vệ MVP + chất lượng phần đụng đến TIỀN của khách; làm thủ tục CR, cập nhật baseline, thông báo stakeholder.

**C30. UAT rớt 2 ca critical: go-live hay hoãn?**
- Trả lời: HOÃN (mặc định an toàn). Tiêu chí quyết định:
① Lỗi có đụng TIỀN / dữ liệu khách / bảo mật không (VD: trừ tiền sai, mất đơn hàng)? → đụng là BẮT BUỘC hoãn.
② Có cách chữa cháy tạm (workaround) không?
③ Bao nhiêu % khách bị ảnh hưởng?
④ So sánh: thiệt hại do hoãn vs thiệt hại mất uy tín nếu chạy mà lỗi.
- Quy trình: sửa lỗi → test lại → UAT lại → khách ký sign-off mới → go-live.

---

## GHI NHỚ NHANH (góc tờ giấy)
- TE=(O+4M+P)/6 ; σ=(P−O)/6
- CPI=EV/AC ; SPI=EV/PV ; EAC=BAC/CPI ; (<1 là XẤU)
- CR 5 bước: Ghi → Phân tích → Quyết → Cập nhật → Báo
- Câu nào cũng: định nghĩa → công dụng → công thức → ví dụ shop online → kết luận
