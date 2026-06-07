# Audit 01 — Góc nhìn người đọc 0 kiến thức

> **Vai:** Học sinh cấp 2, chưa từng học quản trị dự án / kinh tế / công nghệ. Chỉ có đúng tờ A4 này trong phòng thi.
> **Mục tiêu:** Tìm mọi chỗ khiến người 0 kiến thức bị khựng lại: thuật ngữ chưa giải thích, tiếng Anh không có nghĩa Việt, viết tắt không giải nghĩa, giải thích vòng vo, chỗ ngầm định kiến thức nền.

---

## TỔNG KẾT SỐ LƯỢNG

| Mức độ | Ý nghĩa | Số finding |
|---|---|---|
| **CAO** | Chắc chắn không hiểu | **11** |
| **TRUNG** | Có thể đoán mò được | **9** |
| **THẤP** | Hơi gợn, đa số vượt qua được | **7** |
| **TỔNG** | | **27** |

---

## 3 FINDING NGHIÊM TRỌNG NHẤT

1. **C12 — "khóa HTTPS", "chống hack" (dòng 87):** Cụm "bảo mật (khóa HTTPS, chống hack)" dùng HTTPS như từ phổ thông. Người 0 kiến thức không biết HTTPS là gì, "khóa" ở đây là cái ổ khóa hiển thị trên trình duyệt hay khóa mật mã. Đây là thuật ngữ kỹ thuật trần trụi, không có chú thích.

2. **C12 — "cổng chất lượng" + "(UAT)" + "(DoD)" dồn cục (dòng 87):** Một câu nhét 3 khái niệm lạ liền nhau: "các 'cổng chất lượng': test nội bộ vòng 1, 2 rồi mới cho khách test (UAT)" và "Định nghĩa 'xong' (DoD)". UAT và DoD được nhắc TRƯỚC khi có định nghĩa đầy đủ (định nghĩa thật ở C14 và C15, tức nhiều dòng sau). Người đọc tuyến tính sẽ tắc ngay.

3. **C9/C11 — "tính theo giá kế hoạch", "trị giá", "EAC" lồng nhau (dòng 71–73, 79):** EV được định nghĩa là "lượng việc THẬT SỰ đã làm xong, tính theo giá kế hoạch" — khái niệm "đo việc bằng tiền/giá kế hoạch" là trừu tượng, không có ví dụ tách bạch. Đồng thời ở C10 dòng 79 chữ "(EAC)" xuất hiện trước khi EAC được định nghĩa ở C11. Đây là giải thích vòng vo + dùng trước định nghĩa, cụm tài chính nặng nhất tờ giấy.

---

## DANH SÁCH FINDING THEO MỨC ĐỘ

### 🔴 MỨC CAO — Chắc chắn không hiểu

| # | Vị trí | Trích dẫn nguyên văn | Vì sao khó | Đề xuất sửa (câu thay thế) |
|---|---|---|---|---|
| H1 | C12, dòng 87 | "bảo mật (khóa HTTPS, chống hack)" | "HTTPS" là viết tắt kỹ thuật, không giải nghĩa. Người đọc không biết "khóa HTTPS" là gì. | "bảo mật: website phải có 'khóa an toàn' (gọi là HTTPS — thấy hình ổ khóa trên thanh địa chỉ trình duyệt, nghĩa là dữ liệu khách được mã hóa, kẻ xấu không đọc trộm được)". |
| H2 | C12, dòng 87 | "rồi mới cho khách test (UAT). ④ Định nghĩa 'xong' (DoD)." | UAT và DoD dùng TRƯỚC khi định nghĩa (định nghĩa ở C14, C15 phía sau). Người đọc tuyến tính tắc. | Thêm chú thích ngay tại chỗ: "(UAT = cho khách tự dùng thử, xem C14)" và "(DoD = bảng tiêu chí thế nào là 'làm xong', xem C15)". |
| H3 | C9, dòng 71 | "EV = lượng việc THẬT SỰ đã làm xong, tính theo giá kế hoạch." | Khái niệm "đo lượng việc bằng tiền/giá kế hoạch" trừu tượng, người 0 kiến thức không hình dung nổi "việc trị giá bao nhiêu". | "EV = phần việc đã làm xong THẬT, quy ra tiền theo bảng giá đã định lúc lập kế hoạch. VD: kế hoạch ghi 'làm xong giỏ hàng = 20 triệu'; nếu đã làm xong giỏ hàng thì EV cộng thêm 20 triệu." |
| H4 | C10, dòng 79 | "tính lại dự báo tổng chi (EAC)." | "EAC" xuất hiện ở C10 nhưng mãi C11 mới định nghĩa → dùng trước khi giải thích. | Đổi thành "tính lại xem cuối dự án sẽ tiêu hết bao nhiêu (gọi là EAC — xem C11)." |
| H5 | C16, dòng 101 | "Điểm = P×I" | P và I là viết tắt (Probability, Impact) chưa giải nghĩa tại chỗ rõ ràng; "P×I" giả định người đọc hiểu nhân xác suất với thiệt hại. | "Điểm rủi ro = Xác suất (P) × Mức thiệt hại (I). VD: khả năng xảy ra 'cao' tính 3 điểm, thiệt hại 'nặng' tính 3 điểm → điểm rủi ro = 9, càng cao càng phải lo trước." |
| H6 | C6, dòng 56 | "σ = (P − O) ÷ 6 → độ DAO ĐỘNG" | Ký hiệu "σ" (sigma) là chữ Hy Lạp, học sinh cấp 2 không biết đọc/không biết là gì. "độ dao động" cũng mơ hồ. | Thêm: "σ (đọc là 'xích-ma', là con số cho biết thời gian dự đoán CHẮC hay KHÔNG CHẮC). σ càng lớn = thời gian càng khó đoán = rủi ro cao." |
| H7 | C8, dòng 65 | "việc sau bắt đầu khi việc trước chưa xong hẳn" | Giải thích fast-tracking bằng cách giả định người đọc đã hiểu quan hệ trước–sau (FS) và vì sao "chưa xong hẳn" lại sinh rủi ro làm lại. Vòng vo. | "Fast-tracking = làm 2 việc cùng lúc thay vì chờ việc 1 xong mới làm việc 2. VD: chưa thiết kế xong đã code luôn → nếu thiết kế đổi thì phải code lại (mất công), nhưng không tốn thêm tiền." |
| H8 | C21, dòng 134 | "PO (chủ sản phẩm — quyết làm gì trước)" | "PO" viết tắt Product Owner, chỉ có nghĩa Việt rút gọn "chủ sản phẩm" nhưng vai trò vẫn mơ hồ với người chưa biết Scrum. | "PO (Product Owner = 'chủ sản phẩm', là người quyết định tính năng nào làm trước, tính năng nào làm sau)." |
| H9 | C21, dòng 135 | "Daily (15 phút mỗi sáng...) → Review (demo cho khách xem)" | "demo" là tiếng Anh không kèm nghĩa Việt; người 0 kiến thức không chắc "demo" là gì. | Đổi "demo" → "trình diễn thử (demo) cho khách xem phần đã làm được". |
| H10 | C17, dòng 106 | "tỷ lệ đòi hoàn tiền (chargeback) vượt 1%" | "chargeback" là thuật ngữ thanh toán; "vượt 1%" giả định người đọc hiểu tỷ lệ phần trăm trên cái gì. | "tỷ lệ khách đòi hoàn tiền (gọi là chargeback — khách báo ngân hàng đòi lại tiền) vượt quá 1% tổng số đơn." |
| H11 | C12, dòng 87 | "test nội bộ vòng 1, 2" + "test case" + "UAT" + "DoD" trong 1 đoạn | Cả câu C12 nhồi 4–5 thuật ngữ lạ liên tiếp (cổng chất lượng, test case, UAT, DoD), không xuống dòng, không ví dụ. Quá tải nhận thức. | Tách thành danh sách gạch đầu dòng, mỗi mục 1 dòng kèm 1 chú thích ngắn; chuyển định nghĩa UAT/DoD lên hoặc thêm "(xem C14/C15)". |

### 🟡 MỨC TRUNG — Có thể đoán mò được

| # | Vị trí | Trích dẫn nguyên văn | Vì sao khó | Đề xuất sửa |
|---|---|---|---|---|
| M1 | Dòng 7 (ví dụ chung) | "Giỏ hàng–thanh toán (Checkout/Payment) và Quản lý đơn hàng (Order Management)" | Có nghĩa Việt nhưng dùng song song tiếng Anh ngay câu đầu, gây cảm giác "phải biết tiếng Anh". | Bỏ tiếng Anh ở câu mở đầu hoặc để ngoặc nhỏ: "Giỏ hàng – thanh toán, và Quản lý đơn hàng" (tên tiếng Anh để cuối, không bắt buộc nhớ). |
| M2 | C5, dòng 49–51 | "FS (Finish-to-Start)... SS (Start-to-Start)... FF (Finish-to-Finish)" | Viết tắt + tiếng Anh; tuy có dịch nhưng người đọc dễ rối 3 cặp gần giống nhau. | Giữ nguyên nhưng thêm 1 dòng mẹo: "Chữ đầu = việc A, chữ sau = việc B. F=xong, S=bắt đầu. VD FS = A-xong-thì-B-bắt đầu." |
| M3 | C6, dòng 54 | "O = nhanh nhất, M = thường là vậy, P = chậm nhất" | O/M/P là viết tắt (Optimistic/Most likely/Pessimistic) không nói rõ chữ gốc; người đọc nhớ tắt nhưng không hiểu vì sao là O,M,P. | Thêm: "O (lạc quan = nhanh nhất), M (thường gặp nhất), P (bi quan = chậm nhất)." |
| M4 | C7, dòng 60 | "Critical path (đường găng)" | "đường găng" là từ chuyên ngành tiếng Việt nhưng cũng lạ với học sinh; "găng" nghĩa gì? | Thêm: "đường găng = chuỗi việc quan trọng nhất, quyết định dự án xong sớm hay muộn (trễ chuỗi này là trễ cả dự án)." Đã có giải thích phía sau nên chỉ cần thêm 1 câu mở. |
| M5 | C16, dòng 103 | "Né (avoid) / Giảm (mitigate) / Đẩy cho bên khác... (transfer) / Chấp nhận (accept)" | 4 từ tiếng Anh trong ngoặc không cần thiết với người 0 kiến thức, gây nhiễu (dù có dịch Việt). | Có thể giữ vì đã dịch, nhưng nên bỏ tiếng Anh hoặc để rất nhỏ. Nội dung Việt đã đủ. |
| M6 | C29, dòng 174 | "thông báo stakeholder" | "stakeholder" dùng lại tiếng Anh dù từ điển mini đầu trang đã dịch. Người đọc phải lật lên tra. | Đổi thành "thông báo cho các bên liên quan (stakeholder)" để tự đủ nghĩa ngay tại câu. |
| M7 | C15, dòng 97 | "module Payment (bản thử sandbox)" | "module" và "sandbox" là tiếng Anh không dịch; "sandbox" đặc biệt lạ. | "phần Thanh toán (Payment), chạy trên môi trường thử (sandbox = sân tập, tiêu tiền giả không phải tiền thật)." |
| M8 | C26, dòng 166 | "Việc đang bị KẸT (blocker)" | "blocker" tiếng Anh; tuy có chữ "KẸT" cạnh bên nên đoán được. | Ổn, chỉ cần đảm bảo thứ tự "việc bị kẹt (blocker)" — đã có. Mức nhẹ. |
| M9 | C9, dòng 69 | "EVM = cách đo sức khỏe dự án bằng tiền" | "EVM" viết tắt (Earned Value Management) không bung chữ gốc; "đo sức khỏe bằng tiền" hơi ẩn dụ. | "EVM (Earned Value Management = 'đo giá trị đạt được') = cách kiểm tra dự án đang tốt hay xấu bằng cách so 3 con số tiền." |

### 🟢 MỨC THẤP — Hơi gợn

| # | Vị trí | Trích dẫn nguyên văn | Vì sao gợn | Đề xuất sửa |
|---|---|---|---|---|
| L1 | C1, dòng 25 | "thanh toán MoMo" | "MoMo" giả định người đọc biết đây là ví điện tử (đa số học sinh VN biết). | Có thể thêm "(ví điện tử MoMo)" cho chắc. Rủi ro thấp. |
| L2 | C12, dòng 87 | "tốc độ tải trang <3 giây" | Ký hiệu "<" giả định biết dấu nhỏ hơn (toán cấp 2 đã học). | Có thể viết "dưới 3 giây" cho an toàn. |
| L3 | C2, dòng 31 | "AI gợi ý" | "AI" không giải nghĩa, nhưng phổ thông. | Tùy chọn thêm "(AI = trí tuệ nhân tạo, máy tự gợi ý sản phẩm)". |
| L4 | C20, dòng 122 | "Dev=lập trình, Designer=thiết kế, Tester=kiểm thử, Sponsor=sếp" | Tiếng Anh nhưng ĐÃ dịch ngay tại chỗ → ổn. Chỉ gợn vì dày tiếng Anh. | Giữ nguyên, đã xử lý tốt. |
| L5 | C21, dòng 133 | "theo từng vòng ngắn (sprint) 1–4 tuần" | "sprint" tiếng Anh nhưng có ngữ cảnh "vòng ngắn" → đoán được. | Ổn; có thể thêm "(sprint = một chặng làm việc ngắn)". |
| L6 | C23, dòng 144 | "Kanban = bảng 3 cột" | "Kanban" là tên riêng không dịch được, nhưng giải thích ngay sau nên ổn. | Giữ nguyên. |
| L7 | C19, dòng 117 | "Forming... Storming... Norming... Performing" | 4 từ tiếng Anh, nhưng MỖI từ có giải thích Việt ngay trong ngoặc → ổn. Chỉ gợn vì phải đọc tiếng Anh. | Giữ nguyên, đã chú thích đầy đủ. |

---

## GHI CHÚ CHUNG CHO NGƯỜI BIÊN SOẠN

- **Điểm mạnh của tờ giấy:** Đa số thuật ngữ ĐƯỢC dịch Việt ngay tại chỗ, có ví dụ "shop online", có từ điển mini đầu trang. Cấu trúc 5 bước trả lời rất tốt.
- **Vấn đề lặp lại nhất:** Một số viết tắt/thuật ngữ được **dùng TRƯỚC khi định nghĩa** (UAT, DoD ở C12 nhưng định nghĩa ở C14/C15; EAC ở C10 định nghĩa ở C11). Cách khắc phục rẻ nhất: thêm "(xem Cxx)" ngay tại lần dùng đầu tiên.
- **Cụm nặng nhất:** Phần tài chính (C9–C11: PV/EV/AC/CPI/SPI/EAC/BAC) và phần kỹ thuật bảo mật (C12 HTTPS). Đây là nơi người 0 kiến thức dễ bỏ cuộc nhất → nên thêm 1 ví dụ bằng số thật xuyên suốt.
