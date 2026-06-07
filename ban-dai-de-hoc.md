# BẢN DÀI ĐỂ HỌC — EC208 QUẢN TRỊ DỰ ÁN TMĐT
# (đọc bản này để HIỂU; vào phòng thi dùng bản nén chép tay)

> **Cách trả lời MỌI câu thi — 5 bước:** ① Nó là gì → ② Dùng để làm gì / quy trình → ③ Công thức/công cụ (nếu có) → ④ Ví dụ shop online → ⑤ Kết luận 1 câu.
>
> **Ví dụ dùng cho CẢ BÀI THI:** "Dự án làm website bán hàng trong 12 tuần, gồm 3 phần: Giỏ hàng – Thanh toán và Quản lý đơn hàng."

---

## TỪ ĐIỂN MINI (đọc trước, 1 phút)
- **Dự án TMĐT** = làm ra 1 website bán hàng
- **PM** = người quản lý dự án (trưởng nhóm)
- **Scope** = phạm vi = "làm những gì, KHÔNG làm những gì"
- **Stakeholder** = các bên liên quan (sếp, khách hàng, nhóm làm)
- **Baseline** = bản kế hoạch GỐC đã chốt (sườn để so sánh)
- **Go-live** = đưa website ra chạy thật cho khách dùng
- **MVP** = bản tối thiểu chạy được (chỉ có tính năng cốt lõi để bán được hàng)
- **Sandbox** = môi trường thử, "sân tập" — thanh toán bằng tiền giả, không mất tiền thật
- **HTTPS** = "khóa an toàn" của website — hình ổ khóa trên thanh địa chỉ trình duyệt, nghĩa là dữ liệu của khách được mã hóa, kẻ xấu không đọc trộm được
- **Demo** = trình diễn thử phần đã làm được cho khách xem

---

## PHẦN 1 — SCOPE (PHẠM VI) — Câu 1–4

**C1. Product scope vs Project scope?**
- Product scope = SẢN PHẨM có những tính năng gì. VD: web có giỏ hàng, có thanh toán qua ví điện tử MoMo.
- Project scope = những CÔNG VIỆC phải làm để ra sản phẩm đó. VD: thiết kế giao diện, viết code, kiểm thử, đào tạo nhân viên.
- Mẹo nhớ: Product = cái nhà có mấy phòng; Project = các việc xây nhà (đổ móng, xây tường, sơn).
- Kết luận: phải chốt CẢ HAI từ đầu — sản phẩm có gì, và làm những việc gì để ra nó.

**C2. In-scope / Out-of-scope cho web bán hàng MVP:**
- In-scope (CÓ làm): trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn, đăng nhập.
- Out-of-scope (KHÔNG làm đợt này): app điện thoại, tích điểm khách quen, nhiều ngôn ngữ, AI gợi ý sản phẩm (AI = máy tự gợi ý).
- Kết luận: viết rõ 2 danh sách ngay từ đầu để sau này khách không cãi "tưởng có cái này".

**C3. WBS là gì? Sao chống được scope creep?**
- WBS = bảng chia nhỏ toàn bộ công việc dự án thành từng việc con, dạng cây (việc lớn → việc nhỏ).
- Quy tắc 100%: cộng hết việc con = đúng 100% việc cha, không thiếu không thừa.
- Scope creep = phạm vi PHÌNH RA vì khách cứ xin thêm tính năng mà không ai kiểm soát.
- WBS chống creep vì: việc nào KHÔNG nằm trong WBS = không làm; muốn thêm phải làm thủ tục xin thay đổi (Change Request — xem C27).

**C4. WBS mẫu (cấp 1–2) cho web bán hàng:**
1. Giỏ hàng–Checkout: 1.1 giao diện giỏ hàng, 1.2 tính phí ship, 1.3 mã giảm giá
2. Thanh toán–Payment: 2.1 nối cổng thanh toán (bản thử), 2.2 xử lý lỗi/hoàn tiền
3. Quản lý đơn: 3.1 màn hình xem đơn, 3.2 đổi trạng thái đơn, 3.3 email báo khách
4. Quản lý dự án: 4.1 lập kế hoạch, 4.2 kiểm thử, 4.3 đưa lên chạy thật

---

## PHẦN 2 — SCHEDULE (TIẾN ĐỘ) — Câu 5–8

**C5. Activity list? FS/SS/FF?**
- Activity list = danh sách các việc cụ thể lấy ra từ WBS.
- Quan hệ trước–sau giữa 2 việc A và B (mẹo: chữ đầu = việc A, chữ sau = việc B; F = Finish = xong, S = Start = bắt đầu):
  - **FS** (Finish-to-Start): A XONG thì B mới BẮT ĐẦU. VD: code xong mới test. (phổ biến nhất)
  - **SS** (Start-to-Start): A bắt đầu thì B được bắt đầu cùng. VD: vừa code vừa viết tài liệu hướng dẫn.
  - **FF** (Finish-to-Finish): A xong thì B mới được tính là xong (2 việc kết thúc gần nhau). VD: việc "viết mô tả sản phẩm" và việc "duyệt nội dung": duyệt chỉ XONG khi viết đã XONG.
- Kết luận: xác định đúng quan hệ trước–sau là cơ sở để vẽ đường găng và tính tiến độ; trong dự án TMĐT phổ biến nhất là FS (code → test → go-live).

**C6. PERT, TE và σ?**
- Ước lượng thời gian 1 việc bằng 3 con số: **O** (Optimistic = lạc quan, nhanh nhất), **M** (Most likely = thường gặp nhất), **P** (Pessimistic = bi quan, chậm nhất).
- **TE = (O + 4M + P) ÷ 6** → thời gian DỰ KIẾN hợp lý (Time Expected).
- **σ** (chữ Hy Lạp, đọc là "xích-ma") **= (P − O) ÷ 6** → con số cho biết dự đoán CHẮC hay KHÔNG CHẮC. σ càng lớn = thời gian càng khó đoán = rủi ro càng cao.
- VD: O=4, M=6, P=14 ngày → TE = (4+24+14)/6 = **7 ngày**; σ = (14−4)/6 ≈ **1,67**.
- Kết luận: PERT cho con số dự kiến có cơ sở thay vì đoán bừa 1 con số.

**C7. Critical path? Float?**
- Critical path (đường găng) = chuỗi việc QUAN TRỌNG NHẤT, quyết định dự án xong sớm hay muộn. Cụ thể: chuỗi công việc nối từ đầu đến cuối dự án có TỔNG thời gian DÀI NHẤT.
- Việc trên đường găng trễ 1 ngày → CẢ DỰ ÁN trễ 1 ngày.
- Float (Slack) = số ngày 1 việc được phép trễ mà không làm trễ dự án. Việc trên đường găng có Float = 0.
- VD: chuỗi Thiết kế giao diện → Code giỏ hàng → Code thanh toán → Test → Go-live là đường găng; nếu Code thanh toán trễ 2 ngày thì go-live trễ 2 ngày. Còn việc "viết tài liệu hướng dẫn" có float 3 ngày → trễ vài ngày không sao.
- Kết luận: PM phải canh sát nhất các việc trên đường găng.

**C8. Fast-tracking vs Crashing (2 cách rút ngắn tiến độ):**
- **Fast-tracking** = làm 2 việc CÙNG LÚC thay vì chờ việc 1 xong mới làm việc 2. VD: chưa thiết kế xong đã code luôn → nếu thiết kế đổi thì phải code lại (rủi ro LÀM LẠI), nhưng KHÔNG tốn thêm tiền.
- **Crashing** = THÊM người / làm thêm giờ. Nhanh hơn nhưng TỐN THÊM TIỀN, và thêm người nhiều quá thì hiệu quả giảm dần (người mới cần thời gian bắt nhịp).
- Kết luận: ưu tiên fast-tracking trước (miễn phí), crashing sau (nếu còn ngân sách); cả hai chỉ áp lên việc trên ĐƯỜNG GĂNG mới có tác dụng.

---

## PHẦN 3 — COST & EVM (TIỀN) — Câu 9–11
> Đây là phần khó nhất — đọc chuyện sơn phòng trước, hiểu xong mới đọc tiếp.

**CHUYỆN SƠN PHÒNG (đọc 2 phút, hiểu cả EVM):**
Bạn thuê thợ sơn 10 phòng, công 1 triệu/phòng (tổng = **BAC = 10tr**), hẹn mỗi ngày xong 1 phòng. Hết ngày 5 bạn đi kiểm tra:
- **PV = HẸN**: theo lời hẹn, lẽ ra xong 5 phòng = trị giá **5tr**
- **EV = LÀM**: thật sự mới xong 4 phòng = trị giá **4tr** — đếm số phòng XONG nhân giá ĐÃ HẸN (1tr/phòng). Thợ tốn bao nhiêu sơn, bao nhiêu giờ — KỆ THỢ, mình chỉ đếm phòng xong.
- **AC = TRẢ**: bạn đã đưa thợ **6tr** (thợ ứng tiền mua sơn xịn hơn, làm chậm hơn)

Giờ tự trả lời được 2 câu:
- Trả 6tr mà mới được 4tr việc → **CPI = LÀM/TRẢ = 4/6 ≈ 0,67** → mỗi đồng trả ra chỉ thu 0,67 đồng việc → **LỖ**
- Hẹn 5 phòng mới xong 4 → **SPI = LÀM/HẸN = 4/5 = 0,8** → chạy 80% tốc độ → **CHẬM**
- Cứ đà này thì sơn hết 10 phòng tốn: **EAC = BAC/CPI = 10/0,67 = 15tr** thay vì 10tr như hẹn

Vì sao EV tính theo giá HẸN chứ không phải tiền thợ tốn? Vì mình đo "được bao nhiêu VIỆC", không đo "thợ khổ bao nhiêu". Phòng xong = 1tr giá trị, dù thợ tốn 2tr hay 0,5tr để sơn nó.

Áp vào dự án web: thay "phòng" = "tính năng" (giỏ hàng = 20tr, thanh toán = 30tr...), cách tính y hệt. Dưới đây là ví dụ theo kiểu đề thi:

**Tình huống dùng chung:** dự án 12 tuần, tổng ngân sách BAC = 100 triệu. Đến hết tuần 6, kế hoạch ghi: "phải xong lượng việc trị giá 45 triệu". Thực tế: mới xong lượng việc trị giá 40 triệu, và đã tiêu 50 triệu.

**C9. EVM là gì? PV/EV/AC?**
- EVM (Earned Value Management = "quản lý theo giá trị đạt được") = cách kiểm tra dự án đang tốt hay xấu bằng cách so 3 con số tiền.
- Ý tưởng cốt lõi: mỗi việc trong kế hoạch được GÁN 1 GIÁ TIỀN từ đầu (vd: "làm xong giỏ hàng = 20 triệu"). Làm xong việc nào thì "ghi điểm" bằng đúng giá đã gán cho việc đó.
- **PV** (Planned Value) = theo kế hoạch, đến hôm nay PHẢI làm xong lượng việc trị giá bao nhiêu. → tình huống trên: PV = 45tr.
- **EV** (Earned Value) = lượng việc THẬT SỰ đã xong, tính theo giá đã gán lúc lập kế hoạch. VD: kế hoạch ghi "giỏ hàng = 20tr"; đã xong giỏ hàng → EV cộng 20tr (bất kể thực tế tốn bao nhiêu). → tình huống trên: EV = 40tr.
- **AC** (Actual Cost) = số tiền THẬT đã tiêu. → tình huống trên: AC = 50tr.
- Kết luận: EVM trả lời 3 câu: kế hoạch đến nay phải làm được bao nhiêu (PV)? thực tế làm được bao nhiêu (EV)? đã tiêu bao nhiêu (AC)?

**C10. CPI<1, SPI<1 nghĩa gì? 2 hành động PM?**
- **CPI = EV ÷ AC** (C = Cost = TIỀN). Nghĩa: bỏ 1 đồng thu về bao nhiêu đồng việc. CPI < 1 = tiêu QUÁ tay.
- **SPI = EV ÷ PV** (S = Schedule = LỊCH; P trong SPI = Plan). Nghĩa: chạy được bao nhiêu % tốc độ kế hoạch. SPI < 1 = CHẬM tiến độ.
- Tính với tình huống trên: CPI = 40/50 = **0,8** → bỏ 1 đồng chỉ thu 0,8 đồng việc → lỗ. SPI = 40/45 ≈ **0,89** → mới chạy 89% tốc độ → chậm.
- 2 hành động PM làm ngay: ① họp tìm nguyên nhân gốc + rút ngắn tiến độ (fast-track) hoặc cắt việc phụ; ② tính lại dự báo tổng chi cuối dự án (gọi là EAC — xem C11) và báo cáo sếp/khách.
- Kết luận: cả 2 chỉ số = 1 là đúng chuẩn, < 1 là xấu, > 1 là tốt.

**C11. EAC? Khi nào dùng BAC/CPI?**
- BAC (Budget At Completion) = tổng ngân sách được duyệt. EAC (Estimate At Completion) = DỰ BÁO cuối dự án sẽ tiêu hết tổng bao nhiêu.
- **EAC = BAC ÷ CPI** — dùng khi tin rằng mức tiêu xài hiện tại sẽ TIẾP TỤC y vậy đến cuối dự án.
- Tính với tình huống trên: EAC = 100 ÷ 0,8 = **125 triệu** → nếu không sửa gì, cuối dự án sẽ lố 25 triệu.
- Kết luận: EAC giúp PM cảnh báo sớm cho sếp "sẽ lố bao nhiêu" thay vì để cuối dự án mới vỡ lở.

---

## PHẦN 4 — QUALITY (CHẤT LƯỢNG) — Câu 12–15

**C12. Quality plan tối thiểu cho TMĐT gồm:** (kế hoạch chất lượng — chốt trước "thế nào là đạt")
- ① Tiêu chuẩn chất lượng: bảo mật (web phải có khóa an toàn HTTPS, chống hack), tốc độ tải trang dưới 3 giây, chạy tốt trên điện thoại.
- ② Danh sách ca kiểm thử (test case = từng tình huống bấm thử: đặt hàng, thanh toán, hoàn tiền).
- ③ Các "cổng chất lượng" (quality gate = trạm kiểm tra phải qua mới được đi tiếp): test nội bộ vòng 1, vòng 2 → rồi mới cho khách dùng thử (UAT — xem C14).
- ④ Định nghĩa "xong" (DoD = bảng tiêu chí thế nào là làm xong — xem C15).
- ⑤ Phân công: ai test, test khi nào.
- VD web bán hàng: tiêu chuẩn = trang tải dưới 3s + thanh toán mã hóa; test case = đặt hàng/thanh toán/hoàn tiền; cổng = QA vòng 1–2 rồi UAT.
- Kết luận: quality plan giúp chốt trước "thế nào là đạt" để lúc nghiệm thu không tranh cãi.

**C13. QA vs QC?**
- **QA** (Quality Assurance = ĐẢM BẢO chất lượng) = lo cho QUY TRÌNH đúng để KHÔNG SINH RA lỗi (phòng bệnh). VD: đặt quy định "code phần thanh toán phải có người thứ 2 soát lại rồi mới được chạy".
- **QC** (Quality Control = KIỂM SOÁT chất lượng) = KIỂM TRA sản phẩm để BẮT lỗi (chữa bệnh). VD: bấm thử đặt hàng + thanh toán 20 lần xem có lỗi không.
- Kết luận: QA = phòng bệnh (lo quy trình, làm TRƯỚC/TRONG khi code); QC = chữa bệnh (bắt lỗi trên sản phẩm, làm SAU khi có sản phẩm). Dự án TMĐT cần cả hai, phần thanh toán phải làm gắt nhất vì đụng tiền.

**C14. UAT? Sign-off?**
- UAT (User Acceptance Test) = bước cho NGƯỜI DÙNG/KHÁCH HÀNG tự tay dùng thử theo tình huống thật (đặt hàng, trả tiền) trước khi web chạy thật.
- Sign-off = khách KÝ XÁC NHẬN bằng văn bản "tôi chấp nhận sản phẩm" → từ đó mới được go-live; sau này có tranh cãi thì lấy chữ ký làm bằng chứng.
- Kết luận: UAT đạt + có sign-off = điều kiện bắt buộc trước khi go-live.

**C15. DoD cho phần Thanh toán (chạy trên sandbox = môi trường thử, tiền giả):**
Được tính là XONG khi: ① thanh toán thành công / thất bại / hoàn tiền đều chạy đúng trên môi trường thử; ② có lưu lại lịch sử giao dịch (log); ③ xử lý được lỗi mạng, lỗi quá giờ; ④ qua kiểm tra bảo mật; ⑤ khách test UAT đạt và đã ký sign-off; ⑥ có tài liệu hướng dẫn.
- Kết luận: DoD viết trước, cả nhóm và khách cùng đồng ý → hết cãi nhau "xong hay chưa".

---

## PHẦN 5 — RISK & PEOPLE (RỦI RO & CON NGƯỜI) — Câu 16–20

**C16. Risk register cần cột gì? Sao trigger quan trọng?**
- Risk register = bảng theo dõi rủi ro, gồm cột: Tên rủi ro | Xác suất xảy ra (P) | Mức thiệt hại (I) | Điểm rủi ro = P×I | **Trigger** | Người phụ trách (Owner) | Cách ứng phó | Kế hoạch dự phòng.
- Điểm rủi ro = Xác suất × Thiệt hại. VD: khả năng xảy ra "cao" = 3 điểm, thiệt hại "nặng" = 5 điểm → điểm = 15, càng cao càng phải lo trước.
- 4 cách ứng phó: **Né** (avoid — đổi cách làm để rủi ro không thể xảy ra) / **Giảm** (mitigate — làm cho nhẹ bớt) / **Chuyển** (transfer — đẩy cho bên khác, vd mua bảo hiểm, thuê ngoài) / **Chấp nhận** (accept — chịu, nhưng chuẩn bị sẵn phương án dự phòng).
- Trigger = DẤU HIỆU ĐO ĐƯỢC báo rủi ro sắp xảy ra → thấy dấu hiệu là hành động SỚM, không đợi cháy mới chữa.
- VD 1 dòng register: rủi ro "sập web khi sale" | P=3 | I=5 | điểm=15 | trigger: máy chủ chạy quá 80% công suất | Owner: kỹ thuật | Ứng phó: giảm (thuê thêm máy chủ) | Dự phòng: bật hệ thống chia tải.
- Kết luận: register + trigger giúp PM hành động sớm thay vì chữa cháy.

**C17. 3 rủi ro chí mạng TMĐT + trigger đo được:**
- ① Gian lận thanh toán — trigger: tỷ lệ khách đòi hoàn tiền (chargeback = khách báo ngân hàng đòi lại tiền) vượt 1% tổng số đơn. → Ứng phó: bật lớp xác thực thêm khi thanh toán, đặt ngưỡng cảnh báo.
- ② Khách vào đông sập web — trigger: trang tải chậm hơn 3 giây / máy chủ chạy quá 80% công suất. → Ứng phó: thuê thêm máy chủ tự động khi đông khách.
- ③ Quảng cáo bị từ chối/khóa — trigger: tài khoản quảng cáo nhận cảnh báo, lượt hiển thị rớt mạnh. → Ứng phó: chuẩn bị sẵn kênh quảng cáo dự phòng (kênh khác, email, mạng xã hội).
- Kết luận: mỗi rủi ro phải có trigger đo được + người phụ trách + cách xử lý chuẩn bị TRƯỚC.

**C18. Herzberg: 'hài lòng' vs 'không bất mãn'?**
- Thuyết 2 nhóm yếu tố về động lực làm việc:
- Nhóm DUY TRÌ (lương, chỗ ngồi, chính sách công ty): có đủ thì nhân viên KHÔNG BẤT MÃN — nhưng không vì thế mà hăng hái hơn.
- Nhóm ĐỘNG VIÊN (được khen, được giao việc quan trọng, được thăng tiến): cái này mới tạo HÀI LÒNG, làm việc hăng.
- Kết luận: trả lương đủ chỉ làm hết bất mãn; muốn nhân viên cháy hết mình phải có công nhận + cơ hội phát triển. Hết bất mãn ≠ có động lực.

**C19. Tuckman — 4 giai đoạn phát triển nhóm:**
- **Forming** (mới lập — còn dè dặt, chờ trưởng nhóm chỉ việc) → **Storming** (bão tố — cãi nhau, tranh vai trò, giai đoạn nguy hiểm nhất) → **Norming** (vào nề nếp — thống nhất luật chơi chung) → **Performing** (chạy mượt — tự giác, hiệu suất cao).
- Áp vào dự án 12 tuần: tuần 1–2 forming, tuần 3–4 dễ storming → PM nên phân vai rõ ràng (bảng RACI — xem C20) ngay từ đầu để vượt qua storming nhanh.
- Kết luận: xung đột đầu dự án là BÌNH THƯỜNG; PM giỏi giúp nhóm qua storming nhanh chứ không né nó.

**C20. RACI là gì? + bảng mẫu 5 sản phẩm:**
- R = **R**esponsible = người LÀM | A = **A**ccountable = người CHỊU TRÁCH NHIỆM cuối cùng (mỗi việc CHỈ 1 người A) | C = **C**onsulted = người được HỎI Ý KIẾN | I = **I**nformed = người được BÁO TIN.
- Bảng mẫu (nhóm: PM, Dev = lập trình, Designer = thiết kế, Tester = kiểm thử, Sponsor = sếp):

| Sản phẩm | PM | Dev | Designer | Tester | Sponsor |
|---|---|---|---|---|---|
| Kế hoạch dự án | A,R | I | I | I | C |
| Thiết kế giao diện | A | C | R | I | I |
| Code giỏ hàng + thanh toán | A | R | C | I | I |
| Kiểm thử + UAT | A | C | I | R | I |
| Go-live | A | R | I | I | C |

- Kết luận: RACI làm rõ "ai làm – ai chịu trách nhiệm – hỏi ai – báo ai" → hết đùn đẩy.

---

## PHẦN 6 — AGILE & BMC — Câu 21–24

**C21. Scrum: roles/events/artifacts?**
- Scrum = cách làm dự án theo từng vòng ngắn gọi là **sprint** (1 chặng làm việc 1–4 tuần), mỗi vòng ra 1 phần sản phẩm dùng được.
- 3 vai trò: **PO** (Product Owner = "chủ sản phẩm" — người quyết định tính năng nào làm trước, làm sau) / **Scrum Master** (gỡ vướng cho nhóm, giữ đúng luật chơi Scrum) / **Dev team** (nhóm làm).
- 4 sự kiện: **Planning** (họp đầu sprint, chọn việc sẽ làm) → **Daily** (15 phút mỗi sáng: hôm qua làm gì, nay làm gì, vướng gì) → **Review** (cuối sprint, trình diễn thử — demo — cho khách xem) → **Retro** (nhóm tự rút kinh nghiệm). *(Ghi chú phòng hờ: Scrum Guide 2020 tính cả Sprint là sự kiện thứ 5 — sprint là "khung bao" chứa 4 sự kiện trên.)*
- 3 sản phẩm: **Product backlog** / **Sprint backlog** / **Increment** (phần sản phẩm chạy được sau mỗi sprint).

**C22. Product backlog vs Sprint backlog?**
- Product backlog = danh sách TẤT CẢ mọi thứ muốn làm, PO quản, xếp theo ưu tiên, thay đổi liên tục.
- Sprint backlog = phần NHỎ được chọn ra để làm trong 1 sprint, nhóm Dev quản; chốt phạm vi cho sprint (có thể tinh chỉnh chi tiết nhưng không đổi mục tiêu sprint).
- Ví nôm na: Product backlog = cả thực đơn; Sprint backlog = món đã gọi cho bữa nay.

**C23. Kanban WIP limit để làm gì?**
- Kanban = bảng 3 cột: Cần làm – Đang làm – Xong.
- WIP limit (Work In Progress limit) = GIỚI HẠN số việc được nằm ở cột "Đang làm" (vd tối đa 3 việc).
- Tác dụng: ép làm XONG việc cũ rồi mới nhận việc mới → không ôm đồm, lộ ra chỗ tắc nghẽn, công việc chảy đều.
- Kết luận: Kanban hợp với việc vận hành, sửa lỗi, đăng nội dung — luồng việc liên tục không theo vòng.

**C-BMC. Business Model Canvas — 9 mảnh ghép (Osterwalder):** *(chủ đề 6 đề cương — phải thuộc)*
Bảng 1 trang mô tả TOÀN BỘ cách 1 doanh nghiệp kiếm tiền, gồm 9 ô (kèm ví dụ shop online):
1. **Customer Segments** (phân khúc khách hàng) — bán cho AI? → giới trẻ 18–25 mua phụ kiện
2. **Value Propositions** (giá trị mang lại) — giải quyết vấn đề GÌ cho khách? → hàng rẻ, giao nhanh 2h
3. **Channels** (kênh) — tiếp cận/giao hàng qua ĐÂU? → website, mạng xã hội, shipper
4. **Customer Relationships** (quan hệ khách hàng) — chăm sóc THẾ NÀO? → chat hỗ trợ, đổi trả 7 ngày
5. **Revenue Streams** (dòng doanh thu) — kiếm tiền CÁCH NÀO? → bán hàng, phí ship, quảng cáo
6. **Key Resources** (nguồn lực chính) — CẦN GÌ để chạy? → website, kho hàng, đội ngũ
7. **Key Activities** (hoạt động chính) — phải LÀM GÌ hằng ngày? → vận hành web, marketing, giao hàng
8. **Key Partnerships** (đối tác chính) — hợp tác với AI? → cổng thanh toán, đơn vị vận chuyển, nhà cung cấp
9. **Cost Structure** (cơ cấu chi phí) — TỐN TIỀN vào đâu? → thuê máy chủ, quảng cáo, nhân sự
- Mẹo nhớ 4 khối: bên PHẢI = khách hàng & giá trị (1–5); bên TRÁI = hạ tầng vận hành (6–8); DƯỚI = tiền ra (9), tiền vào (5).

**C24. Chọn Scrum hay Kanban cho dự án 12 tuần? → CHỌN SCRUM, 3 lý do:**
- ① Yêu cầu web bán hàng hay thay đổi → sprint 2 tuần giúp nhận góp ý của khách thường xuyên, sửa hướng kịp.
- ② Mỗi sprint giao 1 phần chạy được → sếp/khách thấy tiến triển, yên tâm.
- ③ 12 tuần chia đẹp = 6 sprint, có nhịp rõ ràng, dễ đo tốc độ nhóm.
- (Kanban hợp hơn cho vận hành, sửa lỗi lặt vặt SAU khi web đã chạy.)

---

## PHẦN 7 — TOOL & BÁO CÁO — Câu 25–26

**C25. Chọn tool (Jira/Trello/MS Project) theo tiêu chí nào?**
- Tiêu chí: nhóm to hay nhỏ? làm Agile hay truyền thống? tiền? cần báo cáo gì? dễ học không?
- **Trello**: nhóm nhỏ, bảng Kanban đơn giản, miễn phí, dễ học nhất.
- **Jira**: nhóm lập trình làm Scrum, cần báo cáo + nối với công cụ code.
- **MS Project**: dự án kiểu truyền thống, cần sơ đồ Gantt (sơ đồ thanh ngang theo thời gian) + đường găng + báo cáo cho sếp lớn.
- **4 bằng chứng công cụ cần có** (keywork thầy): ① ảnh chụp bảng công việc (board) ② sơ đồ Gantt/timeline ③ sổ ghi lỗi (bug log/issue) ④ báo cáo tuần 1 trang.

**C26. Báo cáo tuần (1 trang) gồm:**
① Tiến độ so với kế hoạch (% xong, mốc nào đạt/trễ) ② Tuần này làm gì – tuần sau làm gì ③ Chỉ số sức khỏe (SPI/CPI) ④ Rủi ro & vấn đề mới ⑤ Việc đang bị KẸT (blocker) ⑥ Việc cần sếp QUYẾT.

---

## PHẦN 8 — CHANGE & TÌNH HUỐNG — Câu 27–30

**C27. Quy trình Change Request (xin thay đổi) 5 bước:**
- ① GHI NHẬN yêu cầu vào sổ → ② PHÂN TÍCH ảnh hưởng tới 5 thứ: phạm vi/thời gian/tiền/rủi ro/chất lượng → ③ QUYẾT ĐỊNH: duyệt / hoãn / từ chối → ④ CẬP NHẬT kế hoạch gốc (baseline) → ⑤ THÔNG BÁO cho mọi người.
- **Triple constraint (bộ 3 ràng buộc)** = Phạm vi – Thời gian – Chi phí là 3 cạnh tam giác, Chất lượng nằm giữa. Kéo 1 cạnh thì cạnh khác PHẢI đổi theo. VD: khách đòi thêm tính năng (phạm vi tăng) → phải thêm thời gian hoặc thêm tiền, không thì chất lượng giảm.

**C28. Bị rút 12 tuần → 10 tuần, làm gì?**
- ① Coi đây là 1 yêu cầu thay đổi → chạy quy trình CR 5 bước (C27), phân tích ảnh hưởng.
- ② Rút ngắn ĐƯỜNG GĂNG: ưu tiên fast-tracking (làm song song — không tốn tiền) trước, rồi mới crashing (thêm người — tốn tiền) nếu có ngân sách.
- ③ Đề xuất dời tính năng không cốt lõi sang đợt 2.
- ④ Đưa sếp/khách 3 lựa chọn: thêm tiền / bớt tính năng / chấp nhận rủi ro — HỌ chọn, không phải PM tự quyết.
- ⑤ Chốt xong: cập nhật kế hoạch gốc + báo các bên liên quan.

**C29. Budget bị cắt 30% mà vẫn phải go-live?**
- GIỮ (thứ ra tiền): trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn cơ bản. TUYỆT ĐỐI không cắt kiểm thử + bảo mật phần thanh toán.
- CẮT/DỜI sang đợt 2: tích điểm, đa ngôn ngữ, app điện thoại, AI gợi ý, marketing nâng cao.
- Kết luận: bảo vệ MVP + chất lượng phần đụng đến TIỀN của khách; làm thủ tục CR (C27), cập nhật baseline, thông báo các bên liên quan (stakeholder).

**C30. UAT rớt 2 ca critical: go-live hay hoãn?**
- Trả lời: HOÃN (mặc định an toàn). Tiêu chí quyết định:
  - ① Lỗi có đụng TIỀN / dữ liệu khách / bảo mật không (vd: trừ tiền sai, mất đơn hàng)? → đụng là BẮT BUỘC hoãn.
  - ② Có cách chữa cháy tạm (workaround) không?
  - ③ Bao nhiêu % khách bị ảnh hưởng?
  - ④ So sánh: thiệt hại do hoãn vs thiệt hại mất uy tín nếu chạy mà lỗi.
- Quy trình: sửa lỗi → test lại → UAT lại → khách ký sign-off mới → go-live.

---

## GHI NHỚ NHANH (sẽ nằm góc tờ A4)
- TE = (O+4M+P)/6 ; σ = (P−O)/6
- CPI = EV/AC ; SPI = EV/PV ; EAC = BAC/CPI ; CV = EV−AC ; SV = EV−PV (âm/dưới 1 là XẤU)
- CR 5 bước: Ghi → Phân tích → Quyết → Cập nhật → Báo
- BMC 9 ô: Khách – Giá trị – Kênh – Quan hệ – Doanh thu – Nguồn lực – Hoạt động – Đối tác – Chi phí
- Câu nào cũng: định nghĩa → công dụng → công thức → ví dụ shop online → kết luận
