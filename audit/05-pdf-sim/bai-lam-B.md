# Bài làm EC208 - Thí sinh B

> Em làm bài chỉ dựa vào tờ A4 của em (file a4-cheatsheet.pdf). Em theo khung 5 bước in ở góc trên bên trái: ①là gì → ②dùng làm gì → ③công thức / "đi shop" → ④ví dụ → ⑤kết luận.

---

## Câu 11. EAC là gì? Khi nào dùng BAC/CPI?

**①Là gì:** EAC là cái dự báo xem cuối dự án sẽ tốn tổng cộng bao nhiêu tiền. (Trên tờ giấy ô số 11 ghi "EAC = dự báo cuối dự án tiêu tổng bao nhiêu".)

**②Dùng làm gì:** Để biết trước cuối dự án tốn bao nhiêu mà còn "cảnh báo sớm thay vì cuối kỳ vỡ lở". Tức là biết sớm để lo, đỡ bị bất ngờ.

**③Công thức:** Tờ giấy ghi hai công thức:
- EAC = BAC / CPI → dùng "khi tin mức tiêu hiện tại TIẾP DIỄN" (nghĩa là nếu nghĩ rằng mình tiêu tiền kiểu này sẽ giữ y như vậy tới cuối thì lấy tổng kế hoạch BAC chia cho CPI).
- (Ở ô EAC=BAC/CPI phía trên cũng nhắc lại công thức này.)

**④Ví dụ:** Trong ô 11 có ví dụ: EAC = 100/0,8 = 125tr → lố 25tr. Nghĩa là kế hoạch ban đầu 100tr, vì làm hơi quá tay (CPI=0,8) nên dự báo cuối cùng tốn 125tr, lố ra 25tr.

**⑤Kết luận:** Khi mình tin là cách tiêu tiền hiện tại sẽ cứ tiếp tục như vậy thì dùng EAC = BAC / CPI để dự báo, nhờ vậy cảnh báo sớm.

**[Ghi chú thí sinh]:** Tìm ô số 11 và ô "EAC=BAC/CPI" khá nhanh, khoảng 1 phút vì có viết chữ EAC to. Em hiểu được công thức và ví dụ. Nhưng câu hỏi hỏi "khi nào dùng BAC/CPI" thì em chỉ thấy ghi "khi tin mức tiêu hiện tại tiếp diễn", em chép lại đúng vậy. Em không chắc chắn 100% nhưng có chép từ tờ giấy nên không phải đoán mò.

---

## Câu 12. Quality plan (kế hoạch chất lượng) gồm những gì tối thiểu cho TMĐT?

**①Là gì:** Đây là ô số 12 "Quality plan tối thiểu" - tức là kế hoạch chất lượng tối thiểu phải có những thứ gì.

**②/③ Gồm các phần (tờ giấy ghi 5 cái đánh số):**
1. **Tiêu chuẩn:** bảo mật (HTTPS = ổ khóa trình duyệt, mã hóa dữ liệu), tải web phải < 3 giây, có chạy được trên mobile (điện thoại).
2. **Test case:** là tình huống bấm thử (ví dụ đặt hàng / thanh toán hoàn tiền).
3. **Cổng chất lượng:** test nội bộ vòng 1-2 → rồi cho khách thử (UAT, ô số 14).
4. **DoD:** là cái tiêu chí "xong" (xem ô số 15).
5. **Ai test, khi nào.**

**④Ví dụ:** web bán hàng phải bảo mật, mở nhanh dưới 3 giây, đặt hàng và hoàn tiền đều bấm thử được.

**⑤Kết luận:** Tờ giấy chốt: "thế nào là xong → nghiệm thu hết cãi". Nghĩa là kế hoạch chất lượng phải nói rõ thế nào là xong để sau khỏi cãi nhau.

**[Ghi chú thí sinh]:** Ô số 12 có sẵn 5 gạch đầu dòng nên em chép theo, mất khoảng 1 phút. Chỗ "cổng chất lượng" em không hiểu lắm "cổng" nghĩa là gì nhưng đoán là cửa kiểm tra trước khi cho khách dùng. Không bịa thêm gì ngoài tờ giấy.

---

## Câu 13. QA vs QC: cho ví dụ minh họa trong checkout/payment (thanh toán).

**①Là gì:** Ô số 13 ghi:
- **QA = lo QUY TRÌNH, PHÒNG lỗi** (quy định code thanh toán phải người thứ 2 soát).
- **QC = kiểm SẢN PHẨM, BẮT lỗi** (bấm thử đặt hàng 20 lần).

**②Khác nhau:** Tờ giấy ví von rất dễ hiểu: "QA phòng bệnh (trước/trong), QC chữa bệnh (sau)". QA là làm trước để khỏi bị lỗi, QC là kiểm sau để bắt lỗi ra.

**④Ví dụ trong thanh toán (checkout/payment):**
- QA: đặt quy định là code thanh toán bắt buộc phải có một người thứ 2 ngồi soát lại (phòng lỗi từ đầu).
- QC: bấm thử đặt hàng 20 lần để xem có bị lỗi gì không (bắt lỗi sau khi làm).

**⑤Kết luận:** Tờ giấy ghi "thanh toán làm gắt nhất vì đụng tiền". Nghĩa là với thanh toán thì phải làm cả QA và QC kỹ nhất.

**[Ghi chú thí sinh]:** Ô số 13 viết rất rõ, có sẵn ví dụ thanh toán luôn nên em chép gần như nguyên, mất chưa tới 1 phút. Câu này em làm được trọn vẹn, không đoán.

---

## Câu 14. UAT là gì? sign-off nghĩa là gì?

**①Là gì:** Ô số 14:
- **UAT = khách TỰ TAY dùng thử** theo tình huống thật trước khi cho chạy (go-live).
- **Sign-off = khách KÝ vào văn bản chấp nhận** → mới được go-live, là bằng chứng khi tranh cãi.

**②Dùng làm gì:** UAT để khách dùng thử xem ổn không. Sign-off để có giấy tờ khách ký, sau này có cãi nhau thì lấy ra làm bằng chứng.

**④Ví dụ:** khách vào web tự bấm đặt hàng thử (UAT), thấy ổn thì ký giấy chấp nhận (sign-off), rồi mới cho web chạy thật.

**⑤Kết luận:** Phải có khách dùng thử (UAT) và khách ký (sign-off) thì mới cho go-live, để có bằng chứng tránh cãi.

**[Ghi chú thí sinh]:** Ô số 14 ngắn gọn, dễ chép, mất khoảng 40 giây. "go-live" em tra trong ô "TỪ ĐIỂN MINI" trang 2 thấy ghi "go-live = đưa web ra chạy thật cho khách" nên hiểu được. Không đoán mò.

---

## Câu 15. Viết DoD cho module Payment (sandbox).

**①Là gì:** Ô số 15 "DoD Payment (sandbox = môi trường thử, tiền giả)". DoD là tiêu chí "xong". Sandbox là môi trường thử dùng tiền giả (ô từ điển trang 2 ghi "Sandbox = môi trường thử, tiền giả").

**②/③ DoD gồm (tờ giấy đánh 6 số):**
1. Thành công / thất bại / hoàn tiền chạy đúng.
2. Có log (ghi lại) giao dịch.
3. Xử lý lỗi không mạng / quá giờ (ý là khi rớt mạng hoặc lâu quá vẫn xử được).
4. UAT đạt.
5. Sign-off (khách ký).
6. Có tài liệu.

**④Ví dụ viết DoD module Payment:** Module thanh toán coi như XONG khi: đặt hàng trả tiền thành công được, trả tiền thất bại cũng báo đúng, hoàn tiền được; có ghi log lại; lúc rớt mạng hay quá giờ vẫn không bị loạn; khách dùng thử (UAT) đạt; khách ký (sign-off); và có viết tài liệu.

**⑤Kết luận:** Tờ giấy chốt: "DoD viết trước, nhóm + khách đồng ý → hết cãi 'xong chưa'". Nghĩa là DoD phải viết trước để khỏi cãi nhau là xong hay chưa.

**[Ghi chú thí sinh]:** Ô số 15 có sẵn 6 ý đánh số nên em chép lại thành câu, mất khoảng 1 phút rưỡi. Ý số 3 "xử lý lỗi không mạng / quá giờ" em hơi không chắc "quá giờ" là gì, em đoán là giao dịch chờ lâu quá. Phần này em có ghi nhưng không chắc 100%.

---

## Câu 16. Risk register cần các cột nào? Vì sao trigger quan trọng?

**①Là gì:** Ô số 16 "Risk register - Trigger". Em hiểu risk register là cái bảng ghi rủi ro.

**②Các cột (tờ giấy ghi):** Rủi ro | P (xác suất) | I (thiệt hại) | Điểm = P×I | Trigger | Owner | Ứng phó.
(Nghĩa là: tên rủi ro, khả năng xảy ra P, mức thiệt hại I, điểm = P nhân I, dấu hiệu báo trước (trigger), người chịu trách nhiệm (owner), cách ứng phó.)

**③4 ứng phó:** Né / Giảm / Chuyển (bảo hiểm, thuê ngoài) / Chấp nhận + dự phòng.

**Vì sao trigger quan trọng:** Tờ giấy ghi **"Trigger = dấu hiệu ĐO ĐƯỢC báo rủi ro sắp xảy"** và chốt **"Có trigger = chặn trước, không chữa cháy"**. Nghĩa là trigger giúp biết trước rủi ro sắp tới để chặn từ sớm, đỡ phải chữa cháy lúc đã xảy ra.

**④Ví dụ (tờ giấy có):** "sập web khi sale | P=3 | I=5 | 15 | máy chủ >80% | kỹ thuật | giảm: thuê thêm máy chủ + bật chia tải". Tức là khi máy chủ chạy quá 80% thì đó là trigger báo sắp sập, lúc đó thuê thêm máy chủ.

**⑤Kết luận:** Bảng rủi ro cần đủ các cột trên, và trigger quan trọng vì nó báo sớm để chặn trước.

**[Ghi chú thí sinh]:** Ô số 16 rõ ràng, có ví dụ luôn, mất khoảng 1 phút. Chữ "P×I" và "P=3, I=5, =15" em hiểu là nhân lại. "bật chia tải" em không hiểu rõ là gì nhưng có chép lại. Câu này làm được trọn vẹn.

---

## Câu 17. Cho 3 rủi ro chí mạng cho TMĐT (payment/fraud, traffic spike, ads reject) + trigger đo được.

**①Là gì:** Ô số 17 "3 rủi ro TMĐT + trigger + ứng phó". Đúng 3 cái như đề hỏi.

**Ba rủi ro (chép từ tờ giấy):**
1. **Gian lận thanh toán** (chargebreak / chargeback): **Trigger:** >1% đơn (số đơn bị đòi lại tiền hơn 1%) → **Ứng phó:** thêm lớp xác thực.
2. **Đông khách sập web** (traffic spike): **Trigger:** tải > 3 giây / máy chủ >80% → **Ứng phó:** thuê thêm máy chủ tự động.
3. **Ads bị khóa** (ads reject): **Trigger:** tài khoản cảnh báo, hiển thị rớt mạnh → **Ứng phó:** kênh quảng cáo dự phòng.

Tờ giấy chốt: "Mỗi rủi ro = trigger đo được + owner + cách xử chuẩn bị trước."

**④Ví dụ:** Khi tỉ lệ đơn bị đòi tiền lại vượt quá 1% thì biết đang bị gian lận, phải thêm bước xác thực. Khi web tải hơn 3 giây hoặc máy chủ trên 80% thì biết quá đông, thuê thêm máy chủ.

**⑤Kết luận:** 3 rủi ro chí mạng và mỗi cái phải có trigger đo được + người lo + cách xử đã chuẩn bị trước.

**[Ghi chú thí sinh]:** Ô số 17 viết đúng 3 cái đề hỏi nên em chép thẳng, mất khoảng 1 phút. Chữ trong ô viết "chargebreak" hay "chargeback" em đọc hơi mờ, em ghi cả hai. Câu này làm trọn vẹn, trigger đều có số đo được.

---

## Câu 18. Herzberg: 'hài lòng' vs 'không bất mãn' khác nhau ra sao?

**①Là gì:** Ô số 18 "Herzberg - 2 nhóm yếu tố":
- **DUY TRÌ** (lương, chỗ ngồi, chính sách): đủ thì KHÔNG bất mãn, nhưng không hăng hơn.
- **ĐỘNG VIÊN** (khen, việc quan trọng, thăng tiến): mới tạo HÀI LÒNG.

**②Khác nhau ra sao:** Theo tờ giấy, "không bất mãn" với "hài lòng" là hai chuyện khác nhau:
- Nhóm DUY TRÌ chỉ làm cho người ta **không bất mãn** thôi (không khó chịu), chứ không làm họ hăng hái hơn.
- Nhóm ĐỘNG VIÊN mới làm người ta thật sự **hài lòng**.

**④Ví dụ (tờ giấy có):** "Lương đủ chỉ hết bất mãn; muốn cháy hết mình cần công nhận + phát triển." Nghĩa là trả lương đủ thì người ta chỉ hết khó chịu, còn muốn họ làm hăng thì phải khen và cho cơ hội phát triển.

**⑤Kết luận:** Lương/chỗ ngồi (duy trì) chỉ giúp hết bất mãn; còn khen ngợi và thăng tiến (động viên) mới làm hài lòng và làm việc hăng.

**[Ghi chú thí sinh]:** Ô số 18 dễ hiểu nhờ ví dụ "cháy hết mình", mất khoảng 1 phút. Trang 2 ô "CẬP HAY NHẦM" cũng nhắc "Hygiene hết bất mãn ≠ Motivator tạo hài lòng" nên em chắc chắn hơn. Làm được trọn vẹn.

---

## Câu 19. Tuckman: forming–storming–norming–performing áp vào nhóm dự án thế nào?

**①Là gì:** Ô số 19 "Tuckman - 4 giai đoạn nhóm":
- **Forming** (dè dặt, chờ chỉ việc) → **Storming** (cãi nhau, tranh vai - nguy hiểm nhất) → **Norming** (thống nhất luật chung) → **Performing** (tự giác, hiệu suất cao).

**②Áp vào nhóm dự án (tờ giấy có ví dụ 12 tuần):** "12 tuần: tuần 1-2 forming, 3-4 storming → PM phân vai RACI (ô 20) sớm." Nghĩa là:
- Tuần 1-2 cả nhóm còn dè dặt chờ giao việc (forming).
- Tuần 3-4 bắt đầu cãi nhau, tranh xem ai làm gì (storming) - đây là lúc nguy hiểm nhất.
- Lúc này PM nên phân vai bằng bảng RACI (ô 20) cho sớm để hết tranh cãi.
- Sau đó nhóm thống nhất cách làm chung (norming) rồi làm việc hăng và hiệu quả (performing).

**④Ví dụ:** Nhóm làm web bán hàng 12 tuần, mấy tuần đầu còn chờ chỉ việc, tuần 3-4 cãi nhau ai làm phần nào, PM phân vai rõ thì nhóm yên và chạy tốt.

**⑤Kết luận:** Tờ giấy ghi "Xung đột đầu kỳ bình thường, PM giúp qua nhanh." Nghĩa là cãi nhau lúc đầu là bình thường, PM cần giúp nhóm vượt qua nhanh bằng cách phân vai sớm.

**[Ghi chú thí sinh]:** Ô số 19 có sẵn 4 giai đoạn và ví dụ 12 tuần nên em ghép lại, mất khoảng 1 phút rưỡi. Em hiểu hết, chỉ là "RACI" thì phải nhảy qua ô 20 để xem. Làm được trọn vẹn.

---

## Câu 20. RACI là gì? Lập RACI cho 5 deliverables.

**①Là gì:** Ô số 20 "RACI + bảng mẫu":
- **R = LÀM**, **A = CHỊU TRÁCH NHIỆM cuối (CHỈ 1 A/việc)**, **C = hỏi ý**, **I = báo tin.**

**②Thứ tự cột (tờ giấy ghi):** PM / Dev / Designer / Tester / Sponsor.

**③Bảng mẫu 5 deliverables (chép nguyên từ tờ giấy):**

| Deliverable | PM | Dev | Designer | Tester | Sponsor |
|---|---|---|---|---|---|
| Kế hoạch | A | R | I | I | C |
| Thiết kế UI | A | C | R | I | I |
| Code giỏ + thanh toán | A | R | C | I | I |
| Test + UAT | A | C | I | R | I |
| Go-live | A | C | I | I | R |

(Em đọc từ tờ giấy: "Kế hoạch: A,R / I / I / C", "Thiết kế UI: A / C / R / I / I", "Code giỏ+thanh toán: A / R / C / I / I", "Test+UAT: A / C / I / R / I", "Go-live: A / C / I / I / R".)

**④Ví dụ giải thích 1 dòng:** Với "Thiết kế UI": PM chịu trách nhiệm cuối (A), Designer là người làm (R), Dev được hỏi ý (C), còn Tester và Sponsor chỉ được báo tin (I).

**⑤Kết luận:** Tờ giấy chốt "Rõ ai làm - ai chịu - hỏi ai - báo ai → hết đùn đẩy." Nghĩa là RACI giúp ghi rõ ai làm, ai chịu, hỏi ai, báo ai để không ai đùn đẩy việc.

**[Ghi chú thí sinh]:** Ô số 20 hơi khó đọc nhất vì các chữ A/R/C/I viết san sát theo từng dòng, em phải dò kỹ khoảng 2 phút để khớp cột PM/Dev/Designer/Tester/Sponsor. Dòng đầu "Kế hoạch: A,R / I / I / C" em hơi bối rối vì có 2 chữ A,R chung một ô (chắc PM vừa chịu trách nhiệm vừa làm), em ghi A và R cho cột PM. Phần này em không chắc 100% cách đọc bảng nhưng số liệu em chép đúng từ tờ giấy chứ không bịa.
