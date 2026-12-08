# Kế Hoạch Ôn Tập Cuối Kỳ — Nhập Môn Trí Tuệ Nhân Tạo (CO3061)

> [!NOTE]
> Kế hoạch được thiết kế dựa trên phân tích **8 đề thi thực tế (2019 – HK252)** của Khoa KH&KT Máy tính (HCMUT) và đặc thù **thi tự luận 90 phút, ĐƯỢC SỬ DỤNG TÀI LIỆU GIẤY**.
>
> **Nhịp độ linh hoạt (7 buổi học, mỗi buổi ~2–2.5 giờ):**
> - **Gấp (1 tuần trước thi)**: Học 1 buổi/ngày.
> - **Thong thả (2–3 tuần trước thi)**: Học 2–3 buổi/tuần, xen kẽ ngày luyện lại đề.

---

## Nguyên tắc vàng khi ôn thi CO3061

1. **Không học vẹt định nghĩa** — Đề mở tài liệu giấy nên 100% điểm nằm ở **kỹ năng giải bài tập tay, vẽ hình đúng chuẩn và bấm máy không nhầm dấu**.
2. **Học đâu thực chiến đề đó** — Mỗi buổi dành 40% thời gian đọc hiểu cơ chế & công thức, 60% thời gian tự làm ngay các câu tương ứng trong kho đề [No Key](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key).
3. **Vừa ôn vừa làm "Tài liệu giấy đi thi"** — Kết thúc mỗi buổi, chắt lọc 1 mặt giấy A4 gồm công thức + 1 ví dụ mẫu chuẩn để mang thẳng vào phòng thi.

---

## Lộ Trình Chi Tiết 7 Buổi

### Buổi 1: Chốt hạ Tìm kiếm, Heuristic & Game Playing (Chương 2, 3, 4)
*Mục tiêu: Lấy trọn ~3–4 điểm phần Search & Minimax/Alpha-Beta (đã có sẵn bài giảng).*

- **Tài liệu ôn**:
  - [bai_giang_chuong_1_va_2.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_1_va_2.md)
  - [bai_giang_chuong_3.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_3.md)
  - [bai_giang_chuong_4.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_4.md)
- **Việc cần làm**:
  - [ ] Viết sẵn 1 trang nháp cho **Bài tập lớn 1 (BTL1)** của nhóm: `State`, `Initial state`, `Goal state`, `Legal moves`, và **Hàm heuristic + giải thích ngắn gọn** (câu hỏi "cho điểm" hay ra ở Câu 1).
  - [ ] Luyện chạy tay **UCS, Greedy, A\*** (phân biệt rõ `g(n)`, `h(n)`, `f(n)`) và **Simple Hill Climbing**.
  - [ ] Luyện chạy tay **Minimax + Alpha-Beta** cho cả 2 trường hợp: **gốc là MAX** và **gốc là MIN** (duyệt từ trái sang phải).
- **Bài tập thực chiến từ đề cũ**:
  - *Search/Heuristic*: Câu 1 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf) (8-puzzle DFS & A*), Câu 5 [AI_final_HK231.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK231.pdf) (Đong nước A*), Câu 4 Ver A & B [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf).
  - *Minimax/Alpha-Beta*: Câu 2 [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf) *(chú ý gốc MIN!)*, Câu 2 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf), Câu 1 [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf).

---

### Buổi 2: Lập kế hoạch với Goal Stack Planning (Chương 5)
*Mục tiêu: Làm nhanh, sạch, không thiếu vị từ `ARMEMPTY` / `CLEAR` (tần suất 6/8 đề).*

- **Tài liệu ôn**: [Chapter_5_planning.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_5_planning.pdf)
- **Việc cần làm**:
  - [ ] Chép ra 1 bảng chuẩn 4 hành động STRIPS (`STACK, UNSTACK, PICKUP, PUTDOWN`) kèm đủ **Precondition, Delete List, Add List**.
  - [ ] Nắm quy tắc xử lý đỉnh Stack: mục tiêu phức (tách thành mục tiêu con) vs. mục tiêu đơn (kiểm tra trong Database, nếu chưa thỏa thì đẩy hành động + precondition) vs. hành động (thực thi & cập nhật Database).
  - [ ] Biết cách **gộp bước khi Database không đổi** để tiết kiệm thời gian vẽ trong phòng thi.
- **Bài tập thực chiến (từ dễ đến khó)**:
  - *2 khối*: Câu 3 [AI_final_HK231.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK231.pdf), Câu 3 [AI_final_HK232.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK232.pdf).
  - *3 khối (chuẩn thi)*: Câu 3 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf), Câu 3 [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf), Câu 2 [040619.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/040619.pdf).

---

### Buổi 3: Logic Vị Từ (FOL) & Phản Chứng – Phân Giải (Chương 7)
*Mục tiêu: Thành thạo quy trình dịch → CNF → Resolution, đặc biệt dạng câu hỏi "Tìm xem của ai?" (tần suất 7/8 đề).*

- **Tài liệu ôn**: [Chapter_7_Logic.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_7_Logic.pdf)
- **Việc cần làm**:
  - [ ] Luyện dịch câu tiếng Việt sang Logic vị từ: phân biệt khi nào dùng $\forall$ đi với $\Rightarrow$ và khi nào dùng $\exists$ đi với $\wedge$.
  - [ ] Nắm chắc checklist **chuyển sang dạng chuẩn hội (CNF)**: khử $\Rightarrow$, đẩy $\neg$ vào trong (De Morgan & phủ định lượng từ), chuẩn hóa tên biến, **Skolem hóa** (khử $\exists$), bỏ $\forall$, phân phối $\vee$ vào $\wedge$, tách thành tập mệnh đề.
  - [ ] Luyện **Hợp nhất (`Unification`)** và vẽ cây **Phản chứng – Phân giải** cho 2 dạng câu hỏi:
    - Chứng minh câu $P$ đúng (phủ định thành $\neg P$ rồi suy ra $\square$).
    - Tìm đối tượng $x$ thỏa $Q(x)$ (phủ định thành $\neg Q(x)$ và theo dõi phép thế cho $x$ khi ra $\square$).
- **Bài tập thực chiến**:
  - *Khởi động (Logic mệnh đề)*: Câu 4 [DeThi_25122021.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/DeThi_25122021.pdf), Câu 3a [040619.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/040619.pdf).
  - *Chuẩn thi (FOL + tìm đối tượng)*: Câu 4 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf), Câu 4 [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf), Câu 1 [AI_final_HK231.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK231.pdf), Câu 4 [AI_final_HK232.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK232.pdf).

---

### Buổi 4: Mạng Bayes — Bayesian Network (Chương 9)
*Mục tiêu: Ăn trọn câu chắc chắn 100% có mặt trong mọi kỳ thi (8/8 đề).*

- **Tài liệu ôn**: [Chapter_9_Bayes_fuzzy.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_9_Bayes_fuzzy.pdf) *(chủ yếu phần Mạng Bayes; Fuzzy Logic chỉ đọc lướt/in công thức phòng hờ)*.
- **Việc cần làm**:
  - [ ] Kỹ năng 1: Đọc đoạn văn thống kê → xác định đúng nút nguyên nhân / kết quả, vẽ đồ thị có hướng không chu trình (DAG) và lập đầy đủ **bảng CPT** (nhớ bổ sung xác suất bù `1 - p`).
  - [ ] Kỹ năng 2: Tính xác suất đồng thời (Chain rule), xác suất biên (cộng dồn biến ẩn — Marginalization), và xác suất có điều kiện (Định lý Bayes).
  - [ ] Kỹ năng 3: Kiểm tra **độc lập có điều kiện** qua 3 cấu trúc cơ bản (*chuỗi nối tiếp*, *phân nhánh*, *hội tụ / V-structure*).
- **Bài tập thực chiến**:
  - *Dạng 1 (Cho sẵn mạng → tính XS & độc lập)*: Câu 2 [AI_final_HK231.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK231.pdf), Câu 5 [DeThi_25122021.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/DeThi_25122021.pdf), Câu 5 Ver B [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf).
  - *Dạng 2 (Tự vẽ mạng + CPT + tính XS — xu hướng mới)*: Câu 5 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf), Câu 5 [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf), Câu 5 Ver A [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf).

---

### Buổi 5: Học Máy — Decision Tree (ID3) & Naive Bayes (Chương 10 & 11)
*Mục tiêu: Làm nhanh, chuẩn xác câu chắc chắn 100% có trong đề (8/8 đề).*

- **Tài liệu ôn**: [Chapter_10_ML.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_10_ML.pdf) & [Chapter_11_NB.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_11_NB.pdf)
- **Việc cần làm**:
  - [ ] **Decision Tree (ID3)**: Thành thạo công thức $\text{Entropy}(S) = -\sum p_i \log_2 p_i$ và $\text{Gain}(S, A)$; luyện bấm máy nhanh `log2` (dùng $\frac{\ln x}{\ln 2}$ nếu máy không có phím `log2`).
  - [ ] **Naive Bayes**: Lập bảng gọn gàng gồm xác suất tiên nghiệm $P(C)$ và đầy đủ xác suất điều kiện $P(A_i = v \mid C)$ cho từng lớp (chú ý quy ước làm mịn *Laplace / m-estimate* nếu bảng có ô bằng 0).
  - [ ] **Chống bẫy**: Luôn gạch chân tên khái niệm đề yêu cầu học (VD: cột là `Game hay` nhưng đề hỏi học **`Game không hay`**, hoặc cột 3 nhãn nhưng chỉ hỏi học 1 nhãn).
- **Bài tập thực chiến**:
  - Câu 6 [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf), Câu 6 [CO3061_NMAI_242.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/CO3061_NMAI_242.pdf), Câu 2 [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf), Câu 7 [AI_final_HK232.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK232.pdf).

---

### Buổi 6: Mạng Nơ-ron (Feedforward & Backprop) + Phòng hờ Đồ thị tồn tại
*Mục tiêu: Đón đầu xu hướng mới cực quan trọng từ HK252 và không bị bất ngờ nếu ra lại Existential Graphs.*

- **Tài liệu ôn**: [NNs.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/NNs.pdf), [Intro to Neural Networks.pptx.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Intro%20to%20Neural%20Networks.pptx.pdf), và [Chapter_8_Graph_.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_8_Graph_.pdf)
- **Việc cần làm**:
  - [ ] **Mạng Nơ-ron (70% thời gian)**:
    - Tính **Feedforward**: $z_j = \sum w_{ji} x_i + b_{hj}$, $h_j = \sigma(z_j) = \frac{1}{1+e^{-z_j}}$, tương tự cho đầu ra $\hat{y}$, so sánh với ngưỡng `0.5`.
    - Tính **Backpropagation**: Ghi rõ công thức delta tầng ra $\delta_y$, delta tầng ẩn $\delta_{hj}$ (nhớ $\sigma'(z) = \sigma(z)(1-\sigma(z))$), và công thức cập nhật $w_{\text{new}} = w_{\text{old}} - \eta \frac{\partial L}{\partial w}$ (kiểm tra kỹ quy ước dấu của hàm mất mát $L = \frac{1}{2}(y - \hat{y})^2$ trong slide!).
  - [ ] **Đồ thị tồn tại (30% thời gian)**: Ghi tóm tắt 5 luật biến đổi (*Xóa ở vùng chẵn*, *Thêm ở vùng lẻ*, *Lặp*, *Khử lặp*, *Hai nét cắt lồng nhau*) + cách biểu diễn $\wedge, \neg, \vee, \Rightarrow$.
- **Bài tập thực chiến**:
  - *Neural Network*: Giải trọn vẹn Câu 3 Version A và Version B trong [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf).
  - *Đồ thị tồn tại*: Câu 4 [AI_final_HK231.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK231.pdf), Câu 5 [AI_final_HK232.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_final_HK232.pdf).

---

### Buổi 7: Thi Thử Bấm Giờ (90 Phút) & Đóng Gói "Bộ Tài Liệu Giấy"
*Mục tiêu: Rèn tốc độ phân bổ thời gian (~12–15 phút/câu) và rà soát lỗi sai ngớ ngẩn.*

- **Việc cần làm**:
  - [ ] **Đóng gói bộ tài liệu in (khoảng 6–8 trang A4 là đẹp nhất — đừng mang quá dày gây mất thời gian lật!)**:
    1. Tờ 1: BTL1 chuẩn bị sẵn + Bảng công thức Search/A*/Minimax/Alpha-Beta.
    2. Tờ 2: 4 toán tử STRIPS (Goal Stack Planning) + 1 ví dụ mẫu 3 khối.
    3. Tờ 3: Quy trình 7 bước chuyển CNF + Luật phân giải + Luật Đồ thị tồn tại.
    4. Tờ 4: Công thức Mạng Bayes + 3 cấu trúc độc lập có điều kiện.
    5. Tờ 5: Công thức Decision Tree (Entropy, Gain) + Naive Bayes.
    6. Tờ 6: Công thức Feedforward & Backpropagation Sigmoid (đã viết sẵn dạng khai triển dễ thay số).
  - [ ] **Thi thử 1 (bấm đúng 90 phút)**: Toàn bộ đề [AI_Final_HK251.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/AI_Final_HK251.pdf) *(form 6 câu cổ điển: BTL1, Minimax-AB, GSP, Logic FOL, Bayes, ML)*.
  - [ ] **Thi thử 2 (bấm đúng 90 phút)**: Toàn bộ đề [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf) *(form mới có Neural Network)*.
  - [ ] Kiểm tra máy tính cầm tay (pin, chế độ tính `ln`, `e^x`).

---

## Chiến thuật làm bài trong 90 phút phòng thi

```text
Phút 00 – 05 : Đọc lướt cả đề, khoanh ngay các "bẫy" (gốc MIN hay MAX? nhãn khẳng định hay phủ định?)
Phút 05 – 20 : Làm câu BTL1 / Search + Minimax & Alpha-Beta (ăn chắc điểm nhanh nhất)
Phút 20 – 45 : Làm Decision Tree & Naive Bayes + Mạng Bayes (tính toán thẳng tay theo công thức)
Phút 45 – 75 : Làm Goal Stack Planning + Logic FOL/Resolution (hoặc Neural Network)
Phút 75 – 90 : Kiểm tra lại phép tính cộng trừ/dấu âm, nhánh bị cắt Alpha-Beta, tổng xác suất CPT = 1
```
