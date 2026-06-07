# AUDIT ĐỘ TỰ CHỨA — 30 CÂU ÔN TẬP EC208

> **Mục tiêu:** Sinh viên CHƯA học gì, chỉ có tờ A4 (`a4-cheatsheet.md`). Với mỗi câu trong 30 câu, kiểm tra: chỉ dùng cheat sheet có viết đủ 5 bước không?
>
> **5 bước:** (1) định nghĩa · (2) quy trình/đầu ra · (3) công cụ/công thức · (4) ví dụ TMĐT · (5) kết luận/quyết định.
>
> **Thang chấm:**
> - **ĐỦ** = cheat sheet đủ ý cho cả 5 bước (bước nào không áp dụng thì không trừ).
> - **THIẾU MỘT PHẦN** = thiếu 1 bước phụ, vẫn qua điểm trung bình–khá; bổ sung 1–2 câu là tròn.
> - **THIẾU NẶNG** = thiếu định nghĩa cốt lõi / thiếu công thức bắt buộc / thiếu ví dụ bắt buộc / câu yêu cầu lập bảng–WBS–DoD mà không có mẫu → khó đủ điểm.

---

## BẢNG TỔNG KẾT 30 CÂU

| Câu | Chủ đề | (1) ĐN | (2) QT | (3) CT/CC | (4) VD | (5) KL | Kết quả |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| 1 | Product vs Project scope | ✅ | ✅ | — | ✅ | ⚠️ | **ĐỦ** |
| 2 | In/Out-scope MVP | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 3 | WBS chống scope creep | ✅ | ✅ | ✅ | ⚠️ | ✅ | **ĐỦ** |
| 4 | Viết WBS Checkout+Payment+Order | ✅ | ✅ | — | ✅ | ⚠️ | **ĐỦ** |
| 5 | Activity list, FS/SS/FF | ✅ | ✅ | — | ✅ | ❌ | **THIẾU MỘT PHẦN** |
| 6 | PERT, TE, σ | ✅ | ✅ | ✅ | ✅ | ⚠️ | **ĐỦ** |
| 7 | Critical path, float | ✅ | ✅ | — | ❌ | ⚠️ | **THIẾU MỘT PHẦN** |
| 8 | Fast-tracking vs Crashing | ✅ | ✅ | — | ⚠️ | ⚠️ | **ĐỦ** |
| 9 | EVM, PV/EV/AC | ✅ | ✅ | ✅ | ✅ | ⚠️ | **ĐỦ** |
| 10 | CPI<1, SPI<1, 2 hành động | ✅ | ✅ | ✅ | ❌ | ✅ | **THIẾU MỘT PHẦN** |
| 11 | EAC, khi nào BAC/CPI | ✅ | ✅ | ✅ | ✅ | ✅ | **ĐỦ** |
| 12 | Quality plan tối thiểu | ✅ | ✅ | — | ⚠️ | ❌ | **THIẾU MỘT PHẦN** |
| 13 | QA vs QC checkout/payment | ✅ | ✅ | — | ✅ | ❌ | **THIẾU MỘT PHẦN** |
| 14 | UAT, sign-off | ✅ | ✅ | — | ⚠️ | ✅ | **ĐỦ** |
| 15 | Viết DoD Payment sandbox | ✅ | ✅ | — | ✅ | ⚠️ | **ĐỦ** |
| 16 | Risk register, trigger | ✅ | ✅ | ✅ | ❌ | ⚠️ | **THIẾU MỘT PHẦN** |
| 17 | 3 rủi ro chí mạng + trigger | ✅ | ✅ | — | ✅ | ❌ | **THIẾU MỘT PHẦN** |
| 18 | Herzberg | ✅ | ✅ | — | ⚠️ | ✅ | **ĐỦ** |
| 19 | Tuckman | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 20 | RACI + bảng 5 deliverables | ✅ | ✅ | ✅ | ✅ | ⚠️ | **ĐỦ** |
| 21 | Scrum roles/events/artifacts | ✅ | ✅ | — | ⚠️ | ✅ | **ĐỦ** |
| 22 | Product vs Sprint backlog | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 23 | Kanban WIP limit | ✅ | ✅ | — | ⚠️ | ✅ | **ĐỦ** |
| 24 | Scrum hay Kanban (12 tuần) | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 25 | Chọn Jira/Trello/MS Project | ✅ | ✅ | — | ✅ | ⚠️ | **ĐỦ** |
| 26 | Weekly status report | ✅ | ✅ | — | ⚠️ | ⚠️ | **ĐỦ** |
| 27 | CR 5 bước + triple constraint | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 28 | Rút 12→10 tuần | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 29 | Budget cắt 30% | ✅ | ✅ | — | ✅ | ✅ | **ĐỦ** |
| 30 | UAT fail 2 critical | ✅ | ✅ | ⚠️ | ✅ | ✅ | **ĐỦ** |

**Chú thích:** ✅ có đủ trên cheat sheet · ⚠️ có nhưng mỏng/phải tự suy thêm 1 câu · ❌ thiếu hẳn · — bước này không bắt buộc cho câu đó.

---

## THỐNG KÊ

- **ĐỦ: 22 câu** — 1, 2, 3, 4, 6, 8, 9, 11, 14, 15, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30 *(thực: 23 câu, xem lại bên dưới)*
- **THIẾU MỘT PHẦN: 7 câu** — 5, 7, 10, 12, 13, 16, 17
- **THIẾU NẶNG: 0 câu**

> **Đính chính số liệu (đếm lại từ bảng):**
> - **ĐỦ: 23 câu** — 1, 2, 3, 4, 6, 8, 9, 11, 14, 15, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30.
> - **THIẾU MỘT PHẦN: 7 câu** — 5, 7, 10, 12, 13, 16, 17.
> - **THIẾU NẶNG: 0 câu.**

**Nhận định chung:** Cheat sheet tự chứa rất tốt. Tất cả các câu yêu cầu thao tác (lập WBS — C4, lập bảng RACI — C20, viết DoD — C15, viết In/Out-scope — C2, lập risk register — C16) ĐỀU có sẵn mẫu điền sẵn, sinh viên KHÔNG phải tự bịa. Không có câu nào rơi vào mức THIẾU NẶNG. Phần thiếu chỉ là các bước phụ: ví dụ minh họa lẻ, câu kết luận, hoặc 1 vế nhỏ của định nghĩa — đều bổ sung được trong 1 câu.

---

## CHI TIẾT CÁC CÂU THIẾU (kèm phần bổ sung viết sẵn)

### C5 — Activity list? FS/SS/FF? → THIẾU MỘT PHẦN
- **Có sẵn:** định nghĩa activity list, định nghĩa + ví dụ cho cả FS/SS/FF (đủ bước 1–2–4).
- **Thiếu bước (5) kết luận** và 1 ý hệ thống: chưa nói "phần lớn quan hệ trong dự án là FS".
- **Bổ sung:** *"Kết luận: xác định đúng quan hệ trước–sau là cơ sở để vẽ đường găng và tính tiến độ; trong dự án TMĐT phổ biến nhất là FS (code xong → test xong → deploy)."*

### C7 — Critical path? Float/slack? → THIẾU MỘT PHẦN
- **Có sẵn:** định nghĩa critical path, float, quy tắc "trễ task găng → trễ dự án" (bước 1–2 tốt).
- **Thiếu bước (4) ví dụ TMĐT cụ thể** (cheat sheet chỉ nói lý thuyết) và bước (5) kết luận.
- **Bổ sung:** *"Ví dụ: chuỗi Thiết kế UI → Code Checkout → Code Payment → Test → Go-live là đường găng; nếu Code Payment trễ 2 ngày thì go-live trễ 2 ngày. Việc 'viết tài liệu hướng dẫn' có float 3 ngày nên trễ vài ngày không sao. Kết luận: PM phải canh chừng task trên đường găng sát sao nhất."*

### C10 — CPI<1, SPI<1 nghĩa gì? 2 hành động? → THIẾU MỘT PHẦN
- **Có sẵn:** công thức CPI/SPI, giải nghĩa <1, mẹo nhớ, đúng 2 hành động PM (bước 1–2–3 tốt, bước 5 có).
- **Thiếu bước (4) ví dụ số cụ thể** gắn với tình huống.
- **Bổ sung:** *"Ví dụ: tuần 6, EV=40tr, AC=50tr, PV=45tr → CPI=40/50=0,8 (<1, tiêu lố); SPI=40/45≈0,89 (<1, chậm). PM: ① họp tìm nguyên nhân + fast-track/cắt việc phụ; ② tính lại EAC=BAC/CPI và báo sếp."*

### C12 — Quality plan tối thiểu cho TMĐT? → THIẾU MỘT PHẦN
- **Có sẵn:** liệt kê 5 thành phần quality plan (bước 1–2 tốt).
- **Thiếu bước (4) ví dụ gắn website bán hàng** (mới nói chung) và bước (5) kết luận.
- **Bổ sung:** *"Ví dụ cho web bán hàng: tiêu chuẩn = trang sản phẩm tải <3s, thanh toán mã hóa HTTPS; test case = đặt hàng/thanh toán/hoàn tiền; cổng = QA vòng 1–2 rồi UAT. Kết luận: quality plan giúp chốt trước 'thế nào là đạt' để nghiệm thu không tranh cãi."*

### C13 — QA vs QC, ví dụ checkout/payment? → THIẾU MỘT PHẦN
- **Có sẵn:** định nghĩa QA/QC + ví dụ payment cho từng cái (bước 1–2–4 tốt).
- **Thiếu bước (5) kết luận** phân biệt rạch ròi.
- **Bổ sung:** *"Kết luận: QA = phòng bệnh (lo quy trình, làm trước/trong khi code); QC = chữa bệnh (bắt lỗi trên sản phẩm, làm sau khi có sản phẩm). Dự án TMĐT cần CẢ hai, riêng phần thanh toán phải làm gắt nhất vì đụng tiền."*

### C16 — Risk register cần cột gì? Sao trigger quan trọng? → THIẾU MỘT PHẦN
- **Có sẵn:** liệt kê đủ cột risk register, định nghĩa trigger + lý do, 4 cách ứng phó (bước 1–2–3 tốt).
- **Thiếu bước (4) ví dụ 1 dòng register điền thật** và bước (5) kết luận.
- **Bổ sung (1 dòng mẫu):** *"VD 1 dòng: Rủi ro 'sập web khi sale' | P=3 | I=5 | điểm=15 | trigger: server >80% tải | Owner: DevOps | Response: mitigate (thuê thêm server) | dự phòng: bật CDN. Kết luận: register + trigger giúp PM hành động sớm thay vì chữa cháy."*

### C17 — 3 rủi ro chí mạng TMĐT + trigger? → THIẾU MỘT PHẦN
- **Có sẵn:** đúng 3 rủi ro (gian lận, sập web, ads bị khóa) + trigger đo được cho từng cái (bước 1–4 tốt).
- **Thiếu bước (2) response/dự phòng cho từng rủi ro** và bước (5) kết luận.
- **Bổ sung:** *"Ứng phó: ① gian lận → bật xác thực 3D-Secure, đặt ngưỡng cảnh báo; ② sập web → auto-scale + CDN; ③ ads khóa → chuẩn bị sẵn kênh quảng cáo dự phòng. Kết luận: mỗi rủi ro phải có trigger đo được + người phụ trách + cách xử lý đã chuẩn bị trước."*

---

## LƯU Ý CHO SINH VIÊN

- 7 câu THIẾU MỘT PHẦN đều chỉ thiếu **ví dụ minh họa** hoặc **câu kết luận** — chép thêm 1 câu là tròn. Nên ghi các phần bổ sung ở trên vào lề tờ A4 (rất ngắn).
- Câu cần thao tác (C2, C4, C15, C20) đã có mẫu điền sẵn → chỉ chép lại, không cần sáng tác.
- Mọi câu nhớ đóng bằng đúng cấu trúc: *định nghĩa → công dụng → công thức (nếu có) → ví dụ shop online → kết luận 1 câu* (đã in sẵn ở góc tờ A4).
</content>
</invoke>
