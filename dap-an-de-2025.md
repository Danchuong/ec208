# ĐÁP ÁN ĐỀ THI CUỐI KỲ 2024–2025 — QUẢN TRỊ DỰ ÁN TMĐT
> Giải bởi 3 solver độc lập + trọng tài vét cạn kiểm chứng. Tự luận: 3/3 lời giải trùng khớp từng con số.

---

## PHẦN 1 — TRẮC NGHIỆM (25 câu × 0.2đ)

| Câu | Đáp án | Lý do 1 dòng |
|---|---|---|
| 1 | **B** | Identify Stakeholders thuộc nhóm Khởi động (Initiating) |
| 2 | **B** | Reserve Analysis = quản lý quỹ dự phòng cho rủi ro |
| 3 | **B** | σ = (P−O)/6 = (18−6)/6 = **2 ngày** |
| 4 | **B** | SAI vì Control Scope làm LIÊN TỤC suốt dự án, không phải khi hoàn thành |
| 5 | **B** | Thuê máy chủ theo lưu lượng = đổi theo mức dùng = chi phí BIẾN ĐỔI |
| 6 | **A** | CPI = EV/AC = 400/500 = **0.8** < 1 → vượt ngân sách |
| 7 | **A** | NPV = 300/1.1² − 200 = 247.93 − 200 = **47.93 triệu** |
| 8 | **B** | Monte Carlo = mô phỏng dự đoán XÁC SUẤT hoàn thành đúng hạn |
| 9 | **C** | Thuê bên ngoài gánh rủi ro = **Transfer** (chuyển giao) |
| 10 | **B** | Inspection (kiểm tra) thuộc Control Quality |
| 11 | **A** | RAM/RACI lập trong Plan Resource Management |
| 12 | **C** | Product Owner ~ Customer Representative (đại diện khách hàng) |
| 13 | **B** | DoD đảm bảo increment đạt chất lượng đã thỏa thuận |
| 14 | **A** | Burndown = theo dõi công việc CÒN LẠI trong Sprint |
| 15 | **A** | Qualitative Risk Analysis xếp ưu tiên theo XÁC SUẤT và TÁC ĐỘNG |
| 16 | **B** | X trên đường găng trễ 2 tuần → dự án trễ ĐÚNG 2 tuần (đường kia vẫn 48.2, max(50.2, 48.2)=50.2) |
| 17 | **B** | Vroom = thuyết KỲ VỌNG: phần thưởng gắn kết quả tạo động lực |
| 18 | **A** | Control chart theo dõi sự ỔN ĐỊNH quy trình (Pareto=80/20 tần suất; Ishikawa=nguyên nhân gốc; Histogram=phân bố) |
| 19 | **C** | Đào tạo để giảm khả năng lỗi = **Mitigate** (giảm thiểu) |
| 20 | **C** | EV = 50%×800 = 400; CV = EV−AC = 400−600 = **−200** → vượt ngân sách |
| 21 | **C** | EMV = P×lợi − (1−P)×phí: NCC3 = 0.75×45000 − 0.25×12000 = **30.750** cao nhất |
| 22 | **B** | Daily = 15 phút, nhóm Dev (+SM có thể dự) |
| 23 | **C** | Scrum = trách nhiệm TẬP THỂ → toàn bộ nhóm phát triển |
| 24 | **B** | SM đảm bảo tuân thủ Scrum + loại bỏ trở ngại |
| 25 | **C** | Retro = đánh giá & cải thiện QUY TRÌNH làm việc |

**Mẹo trắc nghiệm:** câu hỏi "chọn phát biểu SAI" đọc kỹ từng lựa chọn; câu tính (3, 6, 7, 20, 21) viết công thức ra nháp trước.

---

## PHẦN 2 — TỰ LUẬN (lời giải từng bước)

### Câu 1a — Sơ đồ AON + ES/EF/LS/LF (1đ)

**Cách làm (thuộc lòng quy trình này):**
1. **Forward pass** (trái→phải): ES = max(EF các việc trước); EF = ES + thời gian. Việc đầu ES=0.
2. **Backward pass** (phải→trái): LF = min(LS các việc sau); LS = LF − thời gian. Việc cuối LF = thời gian dự án.
3. **Float = LS − ES** (hoặc LF − EF). Float = 0 → việc găng.

| Việc | Trước | Tuần | ES | EF | LS | LF | Float |
|---|---|---|---|---|---|---|---|
| A | – | 3 | 0 | 3 | 0 | 3 | **0** |
| B | – | 4 | 0 | 4 | 9 | 13 | 9 |
| C | – | 4 | 0 | 4 | 11 | 15 | 11 |
| D | A | 5 | 3 | 8 | 3 | 8 | **0** |
| G | D | 5 | 8 | 13 | 8 | 13 | **0** |
| H | A | 9 | 3 | 12 | 14 | 23 | 11 |
| F | B,G | 7 | 13 | 20 | 13 | 20 | **0** |
| I | C | 6 | 4 | 10 | 15 | 21 | 11 |
| K | F | 3 | 20 | 23 | 20 | 23 | **0** |
| L | F | 10 | 20 | 30 | 20 | 30 | **0** |
| M | F,I | 9 | 20 | 29 | 21 | 30 | 1 |
| N | H,K | 7 | 23 | 30 | 23 | 30 | **0** |
| P | L,M,N | 12 | 30 | 42 | 30 | 42 | **0** |

### Câu 1b — Đường găng + thời gian dự án (0.5đ)

Các đường từ đầu đến cuối:
- **A–D–G–F–K–N–P** = 3+5+5+7+3+7+12 = **42 tuần** ← GĂNG
- **A–D–G–F–L–P** = 3+5+5+7+10+12 = **42 tuần** ← GĂNG
- A–D–G–F–M–P = 41 (M float 1) | B–F–L–P = 33 | A–H–N–P = 31 | C–I–M–P = 31

→ **2 đường găng, thời gian dự án = 42 tuần.**

### Câu 1c — Rút ngắn tối đa + chi phí tối thiểu (1đ)

**Cách làm:** mỗi tuần rút, phải rút TẤT CẢ đường găng hiện hành cùng 1 tuần; chọn phương án rẻ nhất; sau mỗi lần rút kiểm tra đường khác có thành găng không (chú ý đường qua M chỉ dư 1 tuần!).

| Bước | Dự án | Rút | Chi phí (triệu) |
|---|---|---|---|
| 1 | 42→41 | D −1 (chung cả 2 đường găng) | 3 |
| 2 | 41→40 | G −1 (chung) | 5 |
| 3 | 40→39 | K −1 + L −1 (2 nhánh tách nhau sau F) | 4+6 = 10 |
| 4 | 39→38 | F −1 (chung) | 11 |
| 5 | 38→37 | F −1 (hết quota F) | 11 |
| 6 | 37→36 | L −1 + M −1 + N −1 (3 đường cùng găng) | 6+10+7 = 23 |

→ **Rút tối đa 6 tuần (42 → 36 tuần)**, vì nhánh L chỉ rút được 2 và A, P không rút được.
→ **Tổng chi phí bổ sung tối thiểu = 3+5+10+11+11+23 = 63 triệu.**
→ Tổng kết: D−1, G−1, F−2, K−1, L−2, M−1, N−1.

### Câu 2 — EVM tại cuối tuần 12

**Cách làm (3 con số):**
- **PV** = cộng chi phí KẾ HOẠCH của những việc lẽ ra phải xong đến tuần 12 theo lịch ES (việc đang chạy dở tính theo tỷ lệ tuần).
- **EV** = cộng (% hoàn thành THỰC × chi phí kế hoạch từng việc).
- **AC** = cộng chi phí THỰC TẾ đã chi.

**a) (1đ)**
- PV: A=40, B=45, C=50, D=70, G (lịch chạy tuần 8–13, đến hết 12 được 4/5) = 40, H=40, I=110, F (lịch bắt đầu tuần 13) = 0 → **PV = 395 triệu**
- EV: A=40, B=45, C=50, D=70, G=90%×50=45, H=80%×40=32, F=10%×70=7, I=70%×110=77 → **EV = 366 triệu**
- AC = 45+40+55+80+45+40+10+90 = **405 triệu**

**b) (0.5đ)**
- SV = EV−PV = 366−395 = **−29 triệu** < 0 → CHẬM tiến độ
- CV = EV−AC = 366−405 = **−39 triệu** < 0 → VƯỢT chi phí

**c) (0.5đ)**
- BAC = tổng chi phí kế hoạch 13 việc = **925 triệu**
- CPI = EV/AC = 366/405 = **0.904**
- **EAC = BAC/CPI = 925/0.904 ≈ 1.023,6 triệu (~1,02 tỷ)** → dự kiến lố ~98,6 triệu

**d) (0.5đ)**
- SPI = EV/PV = 366/395 = **0.927**
- Thời gian hoàn thành ước tính = thời gian kế hoạch / SPI = 42/0.927 ≈ **45,3 tuần** (trễ ~3,3 tuần; còn ~33,3 tuần tính từ cuối tuần 12)

**Kết luận:** dự án vừa chậm tiến độ vừa vượt ngân sách.
