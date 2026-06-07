# Audit 04 — Tính khả thi vật lý + tra cứu nhanh của tờ A4 cheat sheet

File kiểm tra: `a4-cheatsheet.md`
Bối cảnh: chép tay toàn bộ lên 1 tờ A4 (2 mặt), tra nhanh trong phòng thi.

---

## 1. ĐẾM — Nội dung có vừa 2 mặt A4 không?

### Số liệu thực đo

| Chỉ số | Giá trị |
|---|---|
| Tổng từ (wc -w, gồm cả ký hiệu markdown) | 2.887 từ |
| Tổng từ sau khi bỏ markup (`**`, `##`, `\|`, `>`, `---`) — tức số từ THẬT phải chép tay | ~2.820 từ |
| Tổng ký tự (có dấu cách) | 12.730 |
| Tổng ký tự (không dấu cách) | 9.901 |
| Số dòng | 190 |
| Tổng từ riêng phần thân 30 câu | ~2.220 từ |
| Header + Từ điển mini + Ghi nhớ nhanh (phần phụ) | ~600 từ |

### Sức chứa 1 tờ A4 viết tay chữ nhỏ (~2mm)

- 1 mặt: ~60–70 dòng × ~15–18 từ/dòng = **1.000–1.200 từ/mặt**
- 2 mặt: **2.000–2.400 từ** (ngưỡng trần thực tế)

### Kết luận đếm

- Nội dung hiện tại ~**2.820 từ** > trần **2.400 từ**.
- **KHÔNG VỪA.** Thừa khoảng **420–820 từ**.
- So với mốc giữa của sức chứa (2.200 từ): thừa ~**28%**.
- So với trần lạc quan nhất (2.400 từ): thừa ~**18%**.
- So với mốc an toàn dễ đọc (2.000 từ): thừa ~**41%**.

> Cảnh báo thực tế: con số "vừa" 2.400 từ giả định chữ rất nhỏ, đều, không lỗi, không chừa lề. Người viết tay bình thường nên nhắm **2.000–2.200 từ** để còn đọc được dưới áp lực phòng thi. Vậy mục tiêu cắt thực tế: **giảm ~600–800 từ (khoảng 25–28%)**.

---

## 2. PHƯƠNG ÁN CẮT/NÉN (không bỏ câu nào — chỉ nén)

Xếp hạng các block nặng nhất (đơn vị: từ):

| Hạng | Câu | Từ | Ghi chú |
|---|---|---|---|
| 1 | C20 (RACI + bảng) | 139 | nặng nhất, có bảng 6 cột |
| 2 | C21 (Scrum) | 107 | liệt kê 3+4+3 |
| 3 | C9 (EVM) | 102 | có ví dụ dài |
| 3 | C27 (Change Request) | 102 | có đoạn triple constraint dài |
| 5 | C16 (Risk register) | 95 | liệt kê cột |
| 6 | C28 (rút tuần) | 92 | |
| 7 | C10 / C30 | 90 | |
| 8 | C18 (Herzberg) | 85 | |
| 9 | C3 (WBS) | 84 | |

### 2A. Ba đề xuất nén LỚN NHẤT (ưu tiên làm trước)

**(1) C20 — RACI: nén bảng + bỏ chú thích thừa. Tiết kiệm ~55 từ.**
Dòng định nghĩa R/A/C/I giữ nguyên (ngắn). Bảng 5 hàng × 6 cột chép tay tốn diện tích kinh khủng → chuyển sang **dạng liệt kê 1 dòng/sản phẩm** (xem mục 4). Bỏ phần "(mỗi việc CHỈ 1 người A)" gộp vào ký hiệu.

Bản nén đề xuất:
```
C20. RACI: R=làm, A=chịu trách nhiệm cuối (chỉ 1/việc), C=hỏi ý kiến, I=báo tin.
Bảng (PM/Dev/Designer/Tester/Sponsor):
- Kế hoạch:        A,R / I / I / I / C
- Thiết kế GD:     A / C / R / I / I
- Code giỏ+TT:     A / R / C / I / I
- Kiểm thử+UAT:    A / C / I / R / I
- Go-live:         C / R / I / I / A
```
(Viết thành 5 dòng đơn, không kẻ bảng — đỡ ~40% diện tích so với kẻ ô.)

**(2) C9 + C10 + C11 — gộp cụm EVM, bỏ ví dụ trùng. Tiết kiệm ~70 từ.**
Ba câu này dùng chung 1 ví dụ số. Hiện C9 có 1 ví dụ, C11 có 1 ví dụ riêng → gộp về 1 ví dụ duy nhất, các câu khác chỉ ghi công thức + 1 dòng nghĩa.

Bản nén đề xuất:
```
C9. EVM = đo sức khỏe DA bằng tiền. PV=kế hoạch phải xong tới nay; EV=thực xong (giá kế hoạch); AC=tiền thật đã tiêu.
C10. CPI=EV/AC (<1=tiêu quá tay). SPI=EV/PV (<1=chậm). Nhớ: P trong SPI=Plan=thời gian; C=Cost=tiền. PM: tìm gốc rễ→rút tiến độ/cắt việc + báo sếp + tính lại EAC.
C11. BAC=ngân sách duyệt; EAC=BAC/CPI (dự báo tổng chi nếu giữ nhịp tiêu hiện tại).
VD chung (tuần 6): PV=45tr, EV=40tr, AC=50tr → CPI=0,8; SPI=0,89; BAC=100tr → EAC=125tr (lố 25tr).
```

**(3) C27 — Triple constraint: rút gọn đoạn giải thích dài. Tiết kiệm ~35 từ.**
Quy trình 5 bước giữ nguyên (load-bearing). Đoạn triple constraint đang giải thích vòng vo.

Bản nén đề xuất:
```
C27. Change Request 5 bước: ① Ghi nhận → ② Phân tích ảnh hưởng (phạm vi/thời gian/tiền/rủi ro/chất lượng) → ③ Quyết: duyệt/hoãn/từ chối → ④ Cập nhật baseline → ⑤ Báo mọi người.
Triple constraint: Phạm vi–Thời gian–Chi phí (Chất lượng ở giữa). Kéo 1 cạnh → cạnh khác phải đổi. VD: thêm tính năng → thêm thời gian/tiền, không thì chất lượng giảm.
```

### 2B. Các nén bổ sung (làm thêm nếu vẫn thừa)

- **Từ điển mini (7 dòng, ~70 từ):** giữ 4 mục hay quên (Baseline, Scope, MVP, Stakeholder), bỏ 3 mục hiển nhiên (Dự án TMĐT, PM, Go-live đã lặp ở thân bài). Tiết kiệm ~30 từ.
- **Header "Cách dùng" (~120 từ):** nén còn 2 dòng: quy tắc 5 bước trả lời + 1 ví dụ dự án. Tiết kiệm ~50 từ.
- **C21 Scrum:** bỏ định nghĩa dài đầu câu, dùng cấu trúc gạch đầu dòng 3/4/3. Tiết kiệm ~25 từ.
- **C16 Risk register:** liệt kê cột dạng inline ngăn cách bằng `|` thay vì câu văn. Tiết kiệm ~20 từ.
- **C3 WBS:** gộp 2 câu giải thích scope creep thành 1. Tiết kiệm ~15 từ.
- **C28/C29/C30:** ba câu tình huống đều mở đầu bằng "chạy quy trình CR (C27)" — chỉ cần ghi "→ CR (C27)" thay vì viết lại. Tiết kiệm ~20 từ.

**Tổng tiết kiệm khả thi:** ~55 + 70 + 35 + (30+50+25+20+15+20) = **~320 từ chắc chắn**, lên tới **~400–450 từ** nếu nén kỹ tay → đưa tổng về ~2.350–2.450, sát trần. Muốn an toàn (về 2.100–2.200) cần nén tay thêm khi chép: bỏ từ đệm ("là", "thì", "được", "các"), dùng mũi tên/ký hiệu thay câu.

---

## 3. TRA CỨU NHANH — bố cục & layout

### Đánh số có khớp đề cương không?

- Có đủ **30 câu (C1–C30)**, không thiếu câu nào. ✔
- **Thứ tự bị xáo ở Mặt 2:** C27 đặt TRƯỚC C24 (ghi chú "học trước vì C28–30 dùng lại"). Hợp lý về mặt học, NHƯNG **phá tra cứu nhanh**: trong phòng thi tìm "C25" mà mắt quét theo thứ tự thì C27 nằm sai chỗ gây khựng.
  - Khuyến nghị: giữ C27 ở vị trí học, nhưng **viết số "C27" TO + đóng khung**, và ở đầu Mặt 2 ghi 1 dòng mục lục: `Mặt 2: C27(*) C24 C25 C26 C28 C29 C30`. Dấu (*) báo "lệch thứ tự cố ý".

### Bố cục hiện tại có tra nhanh được không?

- Ưu điểm: mỗi câu mở đầu bằng `**Cx.**` in đậm → khi chép tay nên giữ làm "mỏ neo".
- Nhược điểm khi chép tay 1 cột chạy dài: số câu chìm trong khối chữ, khó nhảy mắt.

### Layout viết tay đề xuất

1. **Chia 2 cột mỗi mặt** (gập dọc tờ A4 làm chuẩn). 2 cột giúp dòng ngắn (~8–9 từ), mắt quét nhanh hơn 1 cột dài. Mỗi mặt ~2 cột × 70 dòng.
2. **Số câu TO + khoanh tròn/đóng khung** ở lề trái mỗi câu (VD ⟨C10⟩). Đây là điểm neo tra cứu — to gấp đôi cỡ chữ thân.
3. **Mục lục mini ở đầu mỗi mặt** (1 dòng): liệt kê dải câu của mặt đó.
   - Mặt 1: `C1–C23 (scope, WBS, lịch, EVM, chất lượng, rủi ro, con người, Agile)`
   - Mặt 2: `C24–C30 tình huống + C27 CR`
4. **Highlight/ghạch chân chỉ công thức** (TE, σ, CPI, SPI, EAC) — đóng khung riêng. Giữ nguyên block "GHI NHỚ NHANH" ở góc dưới mặt 2 làm tra cứu công thức tức thì, KHÔNG cắt block này.
5. **Cụm hóa theo chủ đề bằng đường kẻ ngang đậm** giữa các nhóm: Phạm vi (C1–4) / Lịch (C5–8) / Tiền (C9–11) / Chất lượng (C12–15) / Rủi ro (C16–17) / Con người (C18–20) / Agile (C21–23) / Tình huống (C24–30). Giúp định vị "câu này ở vùng nào" trước khi tìm số.

---

## 4. Bảng RACI trong C20 — chép tay khả thi không?

**Đánh giá:** Bảng 6 cột × 6 hàng (gồm header) **rất tốn diện tích và rủi ro khi kẻ tay** — kẻ ô thẳng tốn thời gian, dễ lệch, chiếm ~1/4 cột. Không nên kẻ ô đầy đủ.

**Cách trình bày gọn hơn (khả thi, tiết kiệm ~40% diện tích):** bỏ kẻ ô, viết mỗi sản phẩm 1 dòng theo thứ tự cột cố định `PM/Dev/Designer/Tester/Sponsor`, ngăn bằng dấu `/`:

```
C20. RACI: R=làm · A=chịu trách nhiệm cuối (1 người/việc) · C=hỏi ý · I=báo tin
Cột theo thứ tự: PM / Dev / Designer / Tester / Sponsor
- Kế hoạch DA:   A,R / I / I / I / C
- Thiết kế GD:   A / C / R / I / I
- Code giỏ+TT:   A / R / C / I / I
- Kiểm thử+UAT:  A / C / I / R / I
- Go-live:       C / R / I / I / A
```

Mẹo nhớ kèm (nếu quên dòng): "**A của ai** đi từ trên xuống là PM·Designer·PM·PM·Sponsor; **R** là PM·Designer·Dev·Tester·Dev". Một dòng mnemonic thay được cả bảng nếu bí chỗ.

---

## TÓM TẮT TRẢ VỀ

- **Tổng từ hiện tại:** ~2.820 từ chép tay (wc thô 2.887; 12.730 ký tự).
- **Vừa hay không:** KHÔNG vừa 2 mặt A4 chữ ~2mm.
- **Thừa bao nhiêu:** thừa ~18% so với trần lạc quan (2.400), ~28% so với mốc thực tế (2.200), ~41% so với mốc an toàn dễ đọc (2.000). Cần cắt ~600–800 từ để đọc được thoải mái.
- **3 đề xuất nén lớn nhất:**
  1. **C20 RACI** — bỏ kẻ ô, viết 5 dòng liệt kê + gọn chú thích → tiết kiệm ~55 từ.
  2. **Gộp cụm EVM C9–C10–C11** — dùng 1 ví dụ số chung thay 2 ví dụ riêng → tiết kiệm ~70 từ.
  3. **C27 triple constraint** — rút gọn đoạn giải thích vòng vo, giữ 5 bước → tiết kiệm ~35 từ.

Bổ sung: nén Header + Từ điển mini + dùng ký hiệu/mũi tên thay từ đệm khi chép tay để gỡ thêm ~250 từ. Layout: chia 2 cột, số câu to đóng khung, mục lục đầu mặt, đóng khung công thức, giữ block "Ghi nhớ nhanh".
