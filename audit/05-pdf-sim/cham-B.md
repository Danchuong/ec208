# Chấm bài thi EC208 — Thí sinh B (mô phỏng phòng thi, chỉ dùng a4-cheatsheet.pdf)

> Giám khảo: chuyên môn QTDA (PMBOK / Agile / EVM)
> Đáp án chuẩn: `de-cuong-on-tap.md` §8A (keyword thầy) + `ban-dai-de-hoc.md` (đáp án chi tiết)
> Bài làm: `audit/05-pdf-sim/bai-lam-B.md`
> Nguồn cheat sheet thí sinh thực sự cầm: `a4-cheatsheet.md` (bản in ra `a4-cheatsheet.pdf`)
>
> Thang điểm mỗi câu (tổng 10): định nghĩa đúng 3 · quy trình/ý chính đủ 3 · công thức/tính đúng nếu có 2 · ví dụ TMĐT 1 · kết luận 1.
> Câu < 8đ bắt buộc phân loại nguyên nhân gốc: SHEET_THIEU / SHEET_KHO_HIEU / THI_SINH. Câu ≥ 8đ ghi OK.

---

## Câu 11 — EAC là gì? Khi nào dùng BAC/CPI?

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (EAC = dự báo tổng chi cuối dự án; BAC = ngân sách duyệt) | 3 | 2.5 | Định nghĩa EAC đúng. Không nêu rõ BAC = "tổng ngân sách được duyệt" — chỉ nhắc BAC trong công thức. |
| Quy trình/ý chính (điều kiện dùng BAC/CPI) | 3 | 3 | Nêu đúng: dùng khi tin mức tiêu hiện tại tiếp diễn. |
| Công thức / tính | 2 | 2 | EAC = BAC/CPI; ví dụ 100/0,8 = 125tr, lố 25tr — đúng. |
| Ví dụ TMĐT | 1 | 0.5 | Có ví dụ số nhưng chỉ là con số kế thừa từ sheet, không gắn ngữ cảnh shop online cụ thể. |
| Kết luận | 1 | 1 | "cảnh báo sớm" — đạt. |
| **Tổng** | **10** | **9** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Câu mạnh nhất nhóm EVM. Sheet ô 11 trùng khớp đáp án chuẩn, thí sinh chép và diễn giải đúng. Chỉ thiếu định nghĩa độc lập cho BAC và ví dụ TMĐT chưa thật riêng biệt.

---

## Câu 12 — Quality plan tối thiểu cho TMĐT

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (quality plan = chốt trước "thế nào là đạt") | 3 | 2.5 | Hiểu là "kế hoạch chất lượng tối thiểu", nắm tinh thần nhưng định nghĩa hơi vòng. |
| Quy trình/5 thành phần | 3 | 3 | Liệt kê đủ 5: tiêu chuẩn, test case, cổng chất lượng, DoD, ai/khi nào test. |
| Công thức/công cụ | 2 | 2 | Không có công thức ở câu này → cho đủ theo phần ý chính (HTTPS, <3s, mobile, UAT). |
| Ví dụ TMĐT | 1 | 1 | Web bán hàng: bảo mật, <3s, đặt/hoàn tiền bấm thử — đạt. |
| Kết luận | 1 | 1 | "thế nào là xong → nghiệm thu hết cãi" — đạt. |
| **Tổng** | **10** | **9.5** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 12 có sẵn 5 gạch đầu dòng, thí sinh chép đủ. Có ghi chú "không hiểu 'cổng' là gì" nhưng đoán đúng (trạm kiểm tra trước khi cho khách dùng) → không trừ.

---

## Câu 13 — QA vs QC (ví dụ checkout/payment)

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (QA = đảm bảo quy trình/phòng lỗi; QC = kiểm sản phẩm/bắt lỗi) | 3 | 3 | Chuẩn xác. |
| Quy trình/ý chính (QA trước-trong, QC sau) | 3 | 3 | "phòng bệnh vs chữa bệnh" — đúng tinh thần PMBOK. |
| Công thức/công cụ | 2 | 2 | Không công thức → ý chính đủ. |
| Ví dụ TMĐT (thanh toán) | 1 | 1 | QA: code thanh toán cần người thứ 2 soát; QC: bấm thử đặt hàng 20 lần — đúng yêu cầu đề. |
| Kết luận | 1 | 1 | "thanh toán làm gắt nhất vì đụng tiền" — đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Câu hoàn hảo. Sheet ô 13 trùng khớp đáp án chuẩn, có sẵn ví dụ thanh toán.

---

## Câu 14 — UAT là gì? Sign-off nghĩa là gì?

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (UAT = khách tự dùng thử; sign-off = khách ký chấp nhận) | 3 | 3 | Chuẩn. |
| Quy trình/ý chính (UAT đạt + sign-off = điều kiện trước go-live) | 3 | 3 | Đúng trình tự. |
| Công thức/công cụ | 2 | 2 | Không công thức → ý chính đủ (bằng chứng tranh chấp). |
| Ví dụ TMĐT | 1 | 1 | Khách tự đặt hàng thử rồi ký giấy chấp nhận — đạt. |
| Kết luận | 1 | 1 | Đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 14 ngắn gọn, rõ. Thí sinh tra "go-live" ở từ điển mini → hiểu đúng. (Lưu ý: cheat sheet thực tế `a4-cheatsheet.md` KHÔNG có "TỪ ĐIỂN MINI trang 2" với mục Sandbox/go-live mở rộng như bài làm mô tả; từ điển mini của sheet không có "go-live" định nghĩa lại — nhưng "go-live" CÓ trong từ điển mini đầu sheet, nên việc tra cứu là hợp lệ và không sai bản chất.)

---

## Câu 15 — Viết DoD cho module Payment (sandbox)

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (DoD = tiêu chí "xong"; sandbox = môi trường thử tiền giả) | 3 | 3 | Đúng. |
| Quy trình/6 tiêu chí | 3 | 3 | Đủ 6: thành công/thất bại/hoàn tiền, log, lỗi mạng/quá giờ, UAT, sign-off, tài liệu. |
| Công thức/công cụ | 2 | 2 | Không công thức → ý chính đủ. |
| Ví dụ TMĐT | 1 | 1 | Viết lại thành DoD module Payment cụ thể — đạt. |
| Kết luận | 1 | 1 | "DoD viết trước → hết cãi 'xong chưa'" — đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 15 liệt kê đủ 6 ý. Thí sinh ghi chú không chắc "quá giờ" là gì nhưng đoán đúng (giao dịch chờ quá lâu) → không trừ. Lưu ý nhỏ: ý ④ của đáp án chuẩn là "qua kiểm tra bảo mật" — thí sinh có chép ý này (gộp vào danh sách), không sót.

---

## Câu 16 — Risk register cần cột nào? Vì sao trigger quan trọng?

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (risk register = bảng theo dõi rủi ro) | 3 | 3 | Đúng. |
| Quy trình/cột + 4 ứng phó | 3 | 3 | Liệt kê đủ cột: Rủi ro/P/I/Điểm=P×I/Trigger/Owner/Ứng phó; nêu 4 ứng phó Né/Giảm/Chuyển/Chấp nhận+dự phòng. |
| Công thức/tính | 2 | 2 | Điểm = P×I, ví dụ P=3,I=5→15 — đúng. |
| Ví dụ TMĐT | 1 | 1 | "sập web khi sale" với trigger máy chủ >80% — đạt. |
| Kết luận + vì sao trigger | 1 | 1 | "Trigger = dấu hiệu đo được... chặn trước không chữa cháy" — đúng trọng tâm câu hỏi. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 16 đầy đủ cột + ví dụ + giải thích trigger. Thí sinh không hiểu "bật chia tải" nhưng vẫn chép lại, không ảnh hưởng đáp án. Lưu ý: cột "Kế hoạch dự phòng (Contingency)" có trong đáp án chuẩn — thí sinh ghi "Chấp nhận + dự phòng" ở phần ứng phó, coi như đã chạm tới ý dự phòng; không trừ.

---

## Câu 17 — 3 rủi ro chí mạng TMĐT + trigger đo được

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa/khung (3 rủi ro đúng nhóm đề hỏi) | 3 | 3 | Đúng 3: gian lận thanh toán, đông khách sập web, ads bị khóa. |
| Quy trình/ý chính (mỗi rủi ro có trigger + ứng phó) | 3 | 3 | Đủ trigger + ứng phó cho cả 3. |
| Công thức/số đo được | 2 | 2 | Trigger đều đo được: >1% đơn, >3s/máy chủ >80%, cảnh báo/hiển thị rớt. |
| Ví dụ TMĐT | 1 | 1 | Diễn giải chargeback, traffic spike — đạt. |
| Kết luận | 1 | 1 | "trigger đo được + owner + cách xử chuẩn bị trước" — đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 17 trùng khớp đề. Thí sinh đọc mờ "chargeback/chargebreak" nên ghi cả hai — thuật ngữ đúng là **chargeback**; đây là lỗi đọc sheet (chữ in nhỏ) nhưng không sai bản chất và đã ghi đúng phương án đúng kèm theo, không trừ điểm vì ý nghĩa vẫn rõ.

---

## Câu 18 — Herzberg: 'hài lòng' vs 'không bất mãn'

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (2 nhóm: Duy trì/Hygiene vs Động viên/Motivator) | 3 | 3 | Đúng. |
| Quy trình/ý chính (Duy trì → hết bất mãn; Động viên → hài lòng; hai trục riêng) | 3 | 3 | Phân biệt đúng — đây là trọng tâm câu hỏi. |
| Công thức/công cụ | 2 | 2 | Không công thức → ý chính đủ. |
| Ví dụ TMĐT/minh họa | 1 | 1 | "Lương đủ chỉ hết bất mãn; muốn cháy hết mình cần công nhận + phát triển" — đạt. |
| Kết luận | 1 | 1 | Đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 18 + ô "CẬP/HAY NHẦM" trang 2 (theo ghi chú thí sinh) củng cố ý "Hygiene hết bất mãn ≠ Motivator tạo hài lòng". Trả lời trúng trọng tâm.

---

## Câu 19 — Tuckman: forming–storming–norming–performing áp vào nhóm dự án

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (4 giai đoạn đúng thứ tự + đặc điểm) | 3 | 3 | Đúng cả 4, ghi rõ storming nguy hiểm nhất. |
| Quy trình/áp vào dự án (mốc thời gian + hành động PM) | 3 | 3 | Tuần 1–2 forming, 3–4 storming → PM phân vai RACI sớm. |
| Công thức/công cụ | 2 | 2 | Không công thức → ý chính đủ (gắn RACI ô 20). |
| Ví dụ TMĐT | 1 | 1 | Nhóm làm web 12 tuần — đạt. |
| Kết luận | 1 | 1 | "Xung đột đầu kỳ bình thường, PM giúp qua nhanh" — đạt. |
| **Tổng** | **10** | **10** | |

**Phân loại:** OK (≥ 8).
**Nhận xét:** Sheet ô 19 có sẵn ví dụ 12 tuần. Thí sinh ghép hoàn chỉnh, hiểu liên kết sang RACI.

---

## Câu 20 — RACI là gì? Lập RACI cho 5 deliverables

| Hạng mục | Tối đa | Đạt | Ghi chú |
|---|---|---|---|
| Định nghĩa (R/A/C/I + quy tắc chỉ 1 A/việc) | 3 | 3 | Đúng đủ 4 chữ + quy tắc 1 A. |
| Quy trình/bảng 5 deliverables hợp lệ | 3 | 1.5 | Bảng có đủ 5 dòng nhưng **dòng Go-live sai phân vai** so với cả hai đáp án chuẩn — xem nhận xét. Mỗi dòng vẫn giữ đúng "1 A duy nhất" nên không sập hoàn toàn. |
| Công thức/công cụ | 2 | 2 | Không công thức → cấu trúc bảng đúng cột PM/Dev/Designer/Tester/Sponsor. |
| Ví dụ TMĐT/giải thích 1 dòng | 1 | 1 | Giải thích dòng "Thiết kế UI" đúng (A=PM, R=Designer...). |
| Kết luận | 1 | 1 | "Rõ ai làm – ai chịu – hỏi ai – báo ai → hết đùn đẩy" — đạt. |
| **Tổng** | **10** | **8.5** | |

**Phân loại:** OK (≥ 8) — nhưng có lỗi nội dung đáng ghi nhận (xem dưới).
**Nhận xét chi tiết (lỗi quan trọng nhất của cả bài):**
- Đáp án chuẩn `ban-dai-de-hoc.md` C20: hàng **Go-live = `A | R | I | I | C`** (PM = A).
- Cheat sheet thí sinh cầm `a4-cheatsheet.md` C20: hàng **Go-live = `C | R | I | I | A`** (Sponsor = A) — tức **bản PDF in cho thí sinh KHÁC với bản dài để học**, và bản PDF tự nó cũng mâu thuẫn nội bộ (đề cao "mỗi việc chỉ 1 A" nhưng đặt A của Go-live ở Sponsor trong khi mọi dòng khác A ở PM).
- Bài làm của thí sinh ghi **Go-live = `A | C | I | I | R`** — KHÔNG khớp cả sheet PDF (`C/R/I/I/A`) lẫn đáp án chuẩn (`A/R/I/I/C`). Thí sinh tự ý đặt A=PM (suy luận theo các dòng trên) và R=Sponsor — sai vai (Sponsor không "làm" go-live).
- Thêm: dòng "Code giỏ + thanh toán" và "Test+UAT" thí sinh chép đúng sheet; dòng "Kế hoạch" sheet ghi `A,R` ở PM, thí sinh tách thành A và R cho PM — chấp nhận được.
- Đây vừa là lỗi SHEET (bản PDF tự mâu thuẫn + lệch bản chuẩn ở dòng Go-live, chữ A/R/I/I viết san sát khó dò — thí sinh ghi chú mất 2 phút và "không chắc 100% cách đọc bảng"), vừa có phần thí sinh tự suy diễn sai. Vì điểm vẫn ≥ 8 nên xếp OK, nhưng nguyên nhân lỗi nghiêng về **SHEET_KHO_HIEU** (bảng RACI in chữ dày đặc + bản PDF lệch chuẩn khiến người 0 kiến thức không thể tự khớp đúng).

---

## Tổng hợp

| Câu | Điểm | Phân loại | Lý do gốc (1 câu) |
|---|---|---|---|
| 11 | 9.0 | OK | Sheet ô 11 khớp chuẩn, thí sinh chép + diễn giải đúng. |
| 12 | 9.5 | OK | Sheet ô 12 có sẵn 5 thành phần, chép đủ. |
| 13 | 10.0 | OK | Sheet ô 13 trùng chuẩn, có ví dụ thanh toán sẵn. |
| 14 | 10.0 | OK | Sheet ô 14 rõ, tra từ điển hiểu go-live. |
| 15 | 10.0 | OK | Sheet ô 15 đủ 6 tiêu chí DoD. |
| 16 | 10.0 | OK | Sheet ô 16 đủ cột + trigger + ví dụ. |
| 17 | 10.0 | OK | Sheet ô 17 đúng 3 rủi ro + trigger đo được. |
| 18 | 10.0 | OK | Sheet ô 18 phân biệt đúng hai trục. |
| 19 | 10.0 | OK | Sheet ô 19 có ví dụ 12 tuần. |
| 20 | 8.5 | OK* | Đạt ngưỡng nhưng dòng Go-live của RACI sai (bản PDF lệch chuẩn + chữ dày đặc khó dò) → nguyên nhân nghiêng SHEET_KHO_HIEU. |

**Điểm trung bình 10 câu = (9.0+9.5+10+10+10+10+10+10+10+8.5)/10 = 97/10 = 9.7**

### Kết luận thí nghiệm (góc nhìn "tờ A4 đủ dùng cho người 0 kiến thức")
- Với 10 câu 11–20 thuộc phần EVM / Quality / Risk & People, **cheat sheet PDF gần như đủ và rõ**: 9/10 câu đạt ≥ 9, không có câu nào rơi vào SHEET_THIEU hay THI_SINH thuần.
- **Điểm yếu duy nhất là bảng RACI (câu 20):** bản PDF in cho thí sinh đặt A của dòng Go-live ở Sponsor (`C/R/I/I/A`), lệch với đáp án chuẩn (`A/R/I/I/C`) và mâu thuẫn nội bộ; cộng với việc chữ A/R/C/I in san sát khiến người 0 kiến thức dò sai. Đây là khuyết tật về trình bày của sheet (SHEET_KHO_HIEU), không phải lỗi kiến thức của thí sinh.
- **Đề xuất sửa sheet:** (1) thống nhất dòng Go-live của RACI về `A/R/I/I/C` cho khớp đáp án chuẩn và quy tắc "A luôn là PM/người chịu trách nhiệm cuối"; (2) in bảng RACI giãn dòng/giãn cột rõ ràng hơn để tránh đọc nhầm.
