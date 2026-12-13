# Tổng Hợp Toàn Bộ Thuật Toán Ra Thi Cuối Kỳ — Nhập Môn Trí Tuệ Nhân Tạo (CO3061)

> [!NOTE]
> Tài liệu được tổng hợp trực tiếp từ **8 đề thi cuối kỳ thực tế (2019 – HK252)** trong thư mục [De/No Key](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key), đối chiếu chuẩn xác 100% với **Đề cương học phần mới HK261** ([DCMH.CO3061](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/DCMH.CO3061_Introduction%20to%20Artificial%20Intelligence.pdf)) và toàn bộ các bộ slide bài giảng gốc.
>
> **Lưu ý cực quan trọng cho HK261**: Đề cương `DCMH.CO3061` áp dụng từ HK261 ghi hình thức thi cuối kỳ là **90 phút — Trắc nghiệm và Tự luận**, và đặc biệt đẩy mạnh trọng tâm **Mạng Nơ-ron nhân tạo / Perceptron** (đã xuất hiện ngay trong đề [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf)). Do đó, danh sách dưới đây được **xếp hạng theo 4 tầng ưu tiên** để bạn ôn tập từ chắc điểm nhất đến phòng hờ!

---

## Ma trận tần suất ra thi trên 8 đề thực tế & Đề cương HK261

| Tầng | Thuật toán / Phương pháp | Tần suất (8 đề) | Có trong HK252 / ĐC HK261? | Tài liệu chi tiết |
| :---: | :--- | :---: | :---: | :--- |
| 🔴 **1** | **Mạng Bayes (Bayesian Network)** | **8 / 8 (100%)** | Có (HK252 + ĐC Ch.8) | [Chapter_9_Bayes_fuzzy.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_9_Bayes_fuzzy.pdf) |
| 🔴 **1** | **Cây Quyết Định (Decision Tree — ID3)** | **8 / 8 (100%)** | Có (HK252 + ĐC Ch.10) | [Chapter_10_ML.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_10_ML.pdf) |
| 🔴 **1** | **Phân loại Naïve Bayes** | **7 / 8 (87.5%)**<br>*(7/7 đề gần nhất)* | Có (HK252 + ĐC Ch.9) | [Chapter_11_NB.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_11_NB.pdf) |
| 🔴 **1** | **Minimax & Cắt tỉa Alpha-Beta** | **6 / 8 (75%)**<br>*(5/5 đề gần nhất)* | Có (HK252 + ĐC Ch.4) | [bai_giang_chuong_4.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_4.md) |
| 🔴 **1** | **Mạng Nơ-ron (Feedforward & Backprop / Perceptron)** | **Xu hướng MỚI**<br>*(HK252 ra 2 điểm)* | **Trọng tâm ĐC HK261** (Ch.11) | [NNs.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/NNs.pdf) |
| 🟠 **2** | **Tìm kiếm & Heuristic (BFS, DFS, UCS, Greedy, A\*, Hill Climbing)** | **7 / 8 (87.5%)** | Có (HK252 + ĐC Ch.2, 3, 5) | [bai_giang_chuong_1_va_2.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_1_va_2.md), [bai_giang_chuong_3.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_3.md) |
| 🟠 **2** | **Goal Stack Planning (STRIPS — Blocks World)** | **6 / 8 (75%)** | Form cổ điển (tới HK251) | [bai_giang_chuong_5.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_5.md) |
| 🟠 **2** | **Logic Vị Từ (FOL) & Phản chứng – Phân giải (Resolution)** | **6 / 8 (75%)**<br>*(+1 đề viết luật FOL)* | Có (ĐC Ch.6) | [Chapter_7_Logic.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_7_Logic.pdf) |
| 🟡 **3** | **Đồ thị Tồn tại (Existential Graphs)** | **3 / 8 (37.5%)** | 040619, HK231, HK232 | [Chapter_8_Graph_.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_8_Graph_.pdf) |
| 🟡 **3** | **Find-S & Candidate-Elimination** | **1 / 8 (12.5%)** | Chỉ ở 040619 | [Chapter_10_ML.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_10_ML.pdf) |
| 🔵 **4** | **Expectimax, Simulated Annealing, Genetic Algorithm, Backtracking CSP, Fuzzy Logic** | **0 / 8 tự luận** | **Có tên trong ĐC HK261 / Slide**<br>*(Phòng câu Trắc nghiệm)* | [bai_giang_chuong_3.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_3.md), ĐC Ch.4–5 |

---

## 🔴 NHÓM 1: "CHẮC CHẮN RA" — ÔN ĐẦU TIÊN (CHIẾM 6–8 ĐIỂM)

### 1. Mạng Bayes (Bayesian Network — 8/8 đề)

- **Dạng bài ra thi**:
  1. **Xây dựng mạng từ đề văn** *(xu hướng mới: HK242, HK251, HK252 Ver A)*: Xác định các nút biến cố, vẽ đồ thị có hướng không chu trình (DAG) theo chiều **Nguyên nhân → Kết quả**, lập đầy đủ **bảng xác suất có điều kiện (CPT)** cho mọi nút.
  2. **Suy luận xác suất** *(8/8 đề)*: Tính xác suất đồng thời $P(A, B)$, xác suất biên $P(A)$, xác suất điều kiện $P(Q \mid E)$ (suy luận nhân quả, chẩn đoán ngược, hoặc đảo chiều mũi tên như `040619` Câu 4b).
  3. **Kiểm tra độc lập / độc lập có điều kiện** *(19092021, 25122021)*: Xác định 2 biến có độc lập (hoặc độc lập có điều kiện khi biết biến chứng cứ $E$) hay không.

- **Công thức & Quy tắc chuẩn (`Chapter_9_Bayes_fuzzy.pdf`)**:
  1. **Quy tắc dây chuyền trên mạng Bayes (Chain Rule)**:
     $$P(X_1, X_2, \dots, X_n) = \prod_{i=1}^{n} P(X_i \mid \text{Parents}(X_i))$$
  2. **Biên hóa (Marginalization — cộng dồn biến ẩn $Y$)**:
     $$P(X) = \sum_{y} P(X, Y = y)$$
  3. **Xác suất có điều kiện & Định lý Bayes**:
     $$P(A \mid B) = \frac{P(A, B)}{P(B)} = \frac{P(B \mid A) \cdot P(A)}{P(B)}$$
     *(Mẹo chuẩn hóa $\alpha$ trên Slide 26: tính $u_1 = P(Q = T, E)$ và $u_2 = P(Q = F, E)$, suy ra $P(Q = T \mid E) = \frac{u_1}{u_1 + u_2}$.)*
  4. **Kiểm tra độc lập có điều kiện ($d$-separation — Slide 30)**: $X$ và $Y$ độc lập có điều kiện khi biết tập chứng cứ $E$ nếu **mọi đường đi vô hướng** giữa $X$ và $Y$ đều bị **chặn** tại ít nhất một nút trung gian $Z$ thuộc 1 trong 3 cấu trúc:
     - **Chuỗi nối tiếp** ($X \to Z \to Y$ hoặc $X \leftarrow Z \leftarrow Y$): **Bị chặn** khi $Z \in E$ (đã biết $Z$).
     - **Phân nhánh / Nguyên nhân chung** ($X \leftarrow Z \to Y$): **Bị chặn** khi $Z \in E$ (đã biết $Z$).
     - **Hội tụ / Hệ quả chung (*V-structure*)** ($X \to Z \leftarrow Y$): **Bị chặn** khi **$Z \notin E$ VÀ mọi con cháu của $Z$ đều $\notin E$** *(ngược lại với 2 dạng trên: hễ biết $Z$ hoặc con cháu của $Z$ thì đường đi lại **MỞ**!)*.

- **Bẫy hay gặp**:
  - Quên bổ sung cột/dòng xác suất bù $1 - p$ trong bảng CPT (tổng xác suất trên mỗi dòng CPT phải bằng $1$).
  - Khi đề không nói xác suất trường hợp "không xảy ra" (ví dụ: không rõ nguồn gốc → có thể không cho $P(\text{Thu hồi} \mid \neg \text{Cảnh báo})$): cần ghi chú rõ giả định hoặc chỉ điền những gì đề cho + phần bù.
  - Nhầm chiều quy tắc **V-structure**: 2 nguyên nhân độc lập nhau (`Động đất` và `Cháy nhà`) sẽ trở nên **phụ thuộc nhau** khi ta biết kết quả chung (`Chuông reo`)!

---

### 2. Cây Quyết Định (Decision Tree — Thuật toán ID3 — 8/8 đề)

- **Dạng bài ra thi**: Cho bảng dữ liệu huấn luyện (5–10 mẫu, 3–4 thuộc tính rời rạc), yêu cầu *"Học khái niệm X bằng giải thuật Decision Tree"*.

- **Công thức chuẩn (`Chapter_10_ML.pdf`, Slides 57–62)**:
  1. **Entropy (Độ hỗn tạp của tập mẫu $S$)**:
     $$\text{Entropy}(S) = -\sum_{i=1}^{c} p_i \log_2 p_i$$
     Với bài toán học khái niệm nhị phân ($+$ và $-$):
     $$\text{Entropy}(S) = -p_+ \log_2 p_+ - p_- \log_2 p_-$$
     *(Quy ước: $0 \log_2 0 = 0$; nếu tập thuần 1 lớp ⇒ $\text{Entropy} = 0$; nếu chia đều 50/50 ⇒ $\text{Entropy} = 1$.)*
  2. **Information Gain (Độ lợi thông tin khi chia tập $S$ theo thuộc tính $A$)**:
     $$\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} \text{Entropy}(S_v)$$

- **Quy trình chạy tay thuật toán ID3**:
  1. **Xác định đúng 2 lớp** ($+$/$-$) theo đúng khái niệm đề bài hỏi.
  2. Nếu mọi mẫu trong $S$ cùng 1 lớp ⇒ trả về **nút lá** mang nhãn đó.
  3. Tính $\text{Entropy}(S)$.
  4. Với mỗi thuộc tính $A$ chưa dùng: tách $S$ thành các tập con $S_v$, tính $\text{Entropy}(S_v)$ và $\text{Gain}(S, A)$.
  5. Chọn thuộc tính $A^*$ có **$\text{Gain}(S, A^*)$ lớn nhất** làm nút phân nhánh.
  6. Tạo nhánh cho từng giá trị $v \in \text{Values}(A^*)$ và **gọi đệ quy** trên các tập con $S_v$ chưa thuần cho đến khi mọi nhánh đều kết thúc bằng nút lá *(nếu hết thuộc tính mà vẫn chưa thuần thì lấy nhãn đa số)*.
  7. **Vẽ sơ đồ cây quyết định hoàn chỉnh** ở cuối bài!

- **Bẫy hay gặp**:
  - **Bẫy đảo nhãn / đa lớp**: Đề cho cột là `Game hay` (`yes/no`) nhưng hỏi học khái niệm **`Game không hay`** (`AI_Final_HK251`), hoặc bảng có 3 lớp (`Attack / Defend / Run`) nhưng chỉ hỏi học khái niệm **`Defend`** (`DeThi_25122021`). Cần quy đổi rõ về `Yes` (thuộc khái niệm cần học) và `No` (không thuộc) trước khi tính!
  - Bấm máy tính $\log_2(x)$: nếu máy cầm tay không có phím $\log_2$, bấm $\frac{\ln(x)}{\ln(2)}$; ghi nhớ nhanh một số giá trị hay gặp:
    - `1/2` vs `1/2` ⇒ `Entropy = 1.000`
    - `2/3` vs `1/3` ⇒ `Entropy ≈ 0.918`
    - `3/4` vs `1/4` ⇒ `Entropy ≈ 0.811`
    - `3/5` vs `2/5` ⇒ `Entropy ≈ 0.971`
    - `4/5` vs `1/5` ⇒ `Entropy ≈ 0.722`
    - `4/6` vs `2/6` (bằng `2/3` vs `1/3`) ⇒ `Entropy ≈ 0.918`
    - `5/8` vs `3/8` ⇒ `Entropy ≈ 0.954`

---

### 3. Phân loại Naïve Bayes (7/8 đề — 7/7 đề gần nhất)

- **Dạng bài ra thi**: Thường đi cặp ngay với Decision Tree trên cùng bảng dữ liệu: *"Học khái niệm X bằng giải thuật Naive Bayes"*.

- **Cấu trúc & Công thức chuẩn (`Chapter_11_NB.pdf`, Slides 3–39)**:
  1. **Mô hình đồ thị**: Trường hợp đặc biệt của Mạng Bayes hình sao — nút lớp $C$ ở gốc, có mũi tên đi ra từng thuộc tính $X_1, X_2, \dots, X_D$ *(giả định các thuộc tính độc lập có điều kiện với nhau khi đã biết lớp $C$)*.
  2. **Bước huấn luyện (Ước lượng tham số bằng tần suất — Histogram)**:
     - Xác suất tiên nghiệm của từng lớp $c_k$:
       $$P(C = c_k) = \frac{\text{count}(C = c_k)}{N}$$
     - Xác suất có điều kiện của từng giá trị thuộc tính $v$ trên mỗi thuộc tính $X_i$:
       $$P(X_i = v \mid C = c_k) = \frac{\text{count}(X_i = v \wedge C = c_k)}{\text{count}(C = c_k)}$$
  3. **Bước phân loại / Dự đoán cho mẫu mới $\mathbf{x} = (x_1, x_2, \dots, x_D)$**:
     $$P(C = c_k \mid \mathbf{x}) \propto P(C = c_k) \prod_{i=1}^{D} P(X_i = x_i \mid C = c_k)$$
     Chọn lớp $\hat{c} = \arg\max_{c_k} \left[ P(C = c_k) \prod_{i=1}^{D} P(X_i = x_i \mid C = c_k) \right]$.

- **Lưu ý chuẩn trình bày theo slide HCMUT**:
  - Khi đề hỏi *"Học khái niệm X bằng Naive Bayes"*, cần trình bày đủ **4 thứ**: (1) Vẽ sơ đồ mạng hình sao $C \to X_1, \dots, X_D$; (2) Bảng $P(C)$; (3) Đầy đủ các bảng $P(X_i \mid C)$ cho từng thuộc tính; (4) Viết công thức phân loại $P(C \mid \mathbf{x}) \propto P(C)\prod P(X_i \mid C)$.
  - Theo đúng Slide 35 (`Chapter_11_NB.pdf`), bảng CPT tính trực tiếp bằng tần suất thô (kể cả `0/5 = 0.0`). Chỉ áp dụng làm mịn **Laplace** $\frac{\text{count} + 1}{N_c + |V_i|}$ nếu đề yêu cầu rõ hoặc có câu dự đoán mẫu mới bị nhân với xác suất $0$ (khi đó ghi chú rõ).

---

### 4. Minimax & Cắt tỉa Alpha-Beta (6/8 đề — 5/5 đề gần nhất)

- **Dạng bài ra thi**: Cho sẵn cây trò chơi 2 người sâu 3–4 tầng kèm điểm số ở các nút lá.
  - Câu (a): Điền giá trị lượng giá của tất cả các nút theo **Minimax**.
  - Câu (b): Chỉ ra chính xác **các nhánh/nút nào bị cắt** khi áp dụng **Alpha-Beta Cutoff** (duyệt từ trái sang phải).

- **Quy tắc chuẩn (`Chapter_4_turnbased.pdf` / [bai_giang_chuong_4.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_4.md))**:
  1. **Minimax (tính ngược từ lá lên gốc)**:
     - Nút **MAX**: chọn $\max$ giá trị các nút con.
     - Nút **MIN**: chọn $\min$ giá trị các nút con.
  2. **Alpha-Beta Cutoff (duyệt DFS từ trái sang phải)**:
     - Truyền cặp $(\alpha, \beta)$ từ cha xuống con (tại gốc khởi tạo $\alpha = -\infty$, $\beta = +\infty$).
     - $\alpha$: giá trị **lớn nhất** mà MAX đã chắc chắn đảm bảo được.
     - $\beta$: giá trị **nhỏ nhất** mà MIN đã chắc chắn đảm bảo được.
     - Tại nút **MAX**: sau mỗi con trả về $v$, cập nhật $\alpha = \max(\alpha, v)$. Nếu **$\alpha \ge \beta$** ⇒ **Cắt bỏ toàn bộ các con còn lại** (*Beta cutoff*).
     - Tại nút **MIN**: sau mỗi con trả về $v$, cập nhật $\beta = \min(\beta, v)$. Nếu **$\beta \le \alpha$** ⇒ **Cắt bỏ toàn bộ các con còn lại** (*Alpha cutoff*).

- **Bẫy chết người hay gặp trong đề Bách Khoa**:
  - **ĐỌC KỸ CÂU ĐẦU ĐỀ XEM GỐC LÀ `MAX` HAY `MIN`!** Đề HK231 và đề HK251 cố tình ghi: *"Người đi trước lựa chọn nước đi có giá trị lượng giá **càng nhỏ càng tốt**"* ⇒ nút gốc là **MIN** (không phải MAX!).
  - Phải xét đúng điều kiện cắt **có dấu bằng ($\alpha \ge \beta$)**! Nếu $\alpha = 5$ và $\beta = 5$ là **ĐÃ CẮT**, đừng bỏ sót nhánh cắt khi bằng nhau!
  - Giá trị tại nút gốc sau khi chạy Alpha-Beta **bắt buộc phải giống hệt** Minimax (dùng để kiểm tra lại bài).

---

### 5. Mạng Nơ-ron Nhân tạo — Feedforward & Backpropagation (Xu hướng MỚI HK252 & ĐC HK261)

- **Dạng bài ra thi (`Hk252-Review.pdf` Câu 3 Ver A & B)**: Cho mạng 1 lớp ẩn (2–3 nút ẩn, 1 nút đầu ra), trọng số & bias khởi tạo, hàm kích hoạt Sigmoid (hoặc ReLU ở lớp ẩn) và tốc độ học $\eta$.
  - Câu (a): Tính **lan truyền tiến (Feedforward)** cho các mẫu đầu vào và kiểm tra xem mạng dự đoán đúng/sai (so với ngưỡng `0.5`).
  - Câu (b): Chọn 1 mẫu dự đoán sai (hoặc mẫu đề chỉ định) và tính **lan truyền ngược (Backpropagation)** để cập nhật trọng số & bias.

- **Công thức chuẩn khớp 100% [NNs.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/NNs.pdf)**:
  - **Hàm kích hoạt & đạo hàm**:
    - **Sigmoid**: $\sigma(z) = \frac{1}{1 + e^{-z}}$, đạo hàm $\sigma'(z) = \sigma(z)\bigl(1 - \sigma(z)\bigr)$.
    - **ReLU**: $\text{ReLU}(z) = \max(0, z)$, đạo hàm $\text{ReLU}'(z) = \begin{cases} 1 & \text{nếu } z > 0 \\ 0 & \text{nếu } z \le 0 \end{cases}$.
  - **Bước 1 — Lan truyền tiến (Feedforward)**:
    - Với từng nút ẩn $j$:
      $$z_j^{(1)} = \sum_i w_{ji} x_i + b_{hj}, \qquad h_j = f\bigl(z_j^{(1)}\bigr)$$
    - Tại nút đầu ra:
      $$z^{(2)} = \sum_j v_j h_j + b_y, \qquad \hat{y} = g\bigl(z^{(2)}\bigr) = \frac{1}{1 + e^{-z^{(2)}}}$$
    - So sánh với ngưỡng `0.5`: nếu $\hat{y} \ge 0.5 \Rightarrow$ dự đoán `1`; nếu $\hat{y} < 0.5 \Rightarrow$ dự đoán `0`.
  - **Bước 2 — Hàm mất mát MSE & Lan truyền ngược (Backpropagation)**:
    - Hàm mất mát: $L = \frac{1}{2}(\hat{y} - y)^2 \implies \frac{\partial L}{\partial \hat{y}} = \hat{y} - y$.
    - **Gradient lớp đầu ra**:
      $$\delta^{(2)} = (\hat{y} - y) \cdot g'\bigl(z^{(2)}\bigr) = (\hat{y} - y) \cdot \hat{y}(1 - \hat{y})$$
    - **Gradient theo trọng số & bias lớp đầu ra**:
      $$\frac{\partial L}{\partial v_j} = \delta^{(2)} \cdot h_j, \qquad \frac{\partial L}{\partial b_y} = \delta^{(2)}$$
    - **Gradient lớp ẩn** (với mỗi nút ẩn $j$):
      $$\delta_j^{(1)} = \delta^{(2)} \cdot v_j \cdot f'\bigl(z_j^{(1)}\bigr)$$
      *(Nếu lớp ẩn dùng Sigmoid thì $f'(z_j^{(1)}) = h_j(1 - h_j)$; nếu dùng ReLU thì $1$ khi $z_j^{(1)} > 0$ và $0$ khi $z_j^{(1)} \le 0$.)*
    - **Gradient theo trọng số & bias lớp ẩn**:
      $$\frac{\partial L}{\partial w_{ji}} = \delta_j^{(1)} \cdot x_i, \qquad \frac{\partial L}{\partial b_{hj}} = \delta_j^{(1)}$$
  - **Bước 3 — Cập nhật trọng số & bias (Gradient Descent với learning rate $\eta$)**:
    $$v_j^{\text{new}} = v_j - \eta \cdot \delta^{(2)} \cdot h_j, \qquad b_y^{\text{new}} = b_y - \eta \cdot \delta^{(2)}$$
    $$w_{ji}^{\text{new}} = w_{ji} - \eta \cdot \delta_j^{(1)} \cdot x_i, \qquad b_{hj}^{\text{new}} = b_{hj} - \eta \cdot \delta_j^{(1)}$$

- **Bổ sung — Luật học Perceptron đơn lớp (ĐC HK261 Ch. 11.2)**:
  - Đầu ra bước nhảy: $\hat{y} = 1$ nếu $\sum_i w_i x_i + b \ge 0$, ngược lại $0$.
  - Cập nhật khi dự đoán sai:
    $$w_i^{\text{new}} = w_i + \eta (y - \hat{y}) x_i, \qquad b^{\text{new}} = b + \eta (y - \hat{y})$$
  - *(Chú ý: Perceptron 1 lớp chỉ học được bài toán **phân tách tuyến tính** như AND, OR — KHÔNG học được XOR, nên phải dùng MLP có lớp ẩn!)*

- **Bẫy hay gặp**:
  - **Nhầm dấu $(\hat{y} - y)$ với $(y - \hat{y})$**: Luôn nhớ kiểm tra chiều — nếu nhãn thật $y = 1$ mà mạng dự đoán $\hat{y} = 0.4$ (quá thấp) và $h_j > 0$, thì trọng số $v_j^{\text{new}}$ phải **TĂNG lên**! (Kiểm tra: $\delta^{(2)} < 0 \Rightarrow -\eta \cdot \delta^{(2)} \cdot h_j > 0 \Rightarrow v_j$ tăng — chuẩn!)
  - Khi tính $\delta_j^{(1)}$ của lớp ẩn, nhớ phải dùng giá trị **$v_j$ CŨ** (trước khi cập nhật), không được dùng $v_j^{\text{new}}$!
  - Đọc kỹ xem đề yêu cầu cập nhật **toàn bộ trọng số** (HK252 Ver A) hay **chỉ lớp ra $v_1, v_2, b_y$** (HK252 Ver B) để tránh mất thời gian thừa.

---

## 🟠 NHÓM 2: "RẤT HAY RA" — PHẢI THÀNH THẠO (CHIẾM 2–4 ĐIỂM)

### 6. Các thuật toán Tìm kiếm & Heuristic (7/8 đề)

- **Dạng bài ra thi**:
  1. **Mô hình hóa không gian trạng thái & Hàm Heuristic (BTL1 / Đong nước / Sokoban)**: Trình bày `State`, `Start`, `Goal`, `Operators / Legal moves`, thiết kế hàm $h(n)$ và giải thích ngắn gọn.
  2. **Chạy tay vẽ cây hoặc liệt kê thứ tự mở rộng nút** trên đồ thị có trọng số (HK252 Ver B), 8-puzzle (HK242), Đong nước (040619, 25122021, HK231), hoặc lưới 1D (HK252 Ver A).

- **Bảng so sánh nhanh 6 thuật toán tìm kiếm hay ra thi nhất**:

| Thuật toán | Cấu trúc hàng đợi (`OPEN`) | Tiêu chí chọn nút mở rộng tiếp theo | Đầy đủ? | Tối ưu? | Ghi chú phòng thi |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **BFS** *(Chiều rộng)* | **FIFO Queue** | Nút nông nhất (ít cạnh nhất) | Có | Có *(nếu mọi cạnh chi phí = 1)* | Lưu ý kiểm tra trùng trạng thái đã thăm (`CLOSED`). |
| **DFS** *(Chiều sâu)* | **LIFO Stack** | Nút sâu nhất (mới sinh ra) | Không *(nếu có chu trình / nhánh vô hạn)* | Không | Đề hay giới hạn độ sâu (VD: vẽ tới depth = 3 ở HK242). |
| **UCS** *(Chi phí đồng nhất)* | **Priority Queue** | **$g(n)$ nhỏ nhất** *(tổng trọng số từ gốc đến $n$)* | Có *(nếu mọi cạnh $\ge \epsilon > 0$)* | **Có** | Chỉ dừng khi nút đích được **lấy ra khỏi hàng đợi để mở rộng**, không dừng ngay lúc vừa sinh ra! |
| **Greedy Best-First** | **Priority Queue** | **$h(n)$ nhỏ nhất** *(ước lượng đến đích)* | Không *(dễ lặp nếu không chặn)* | Không | Chỉ dùng $h(n)$, bỏ qua $g(n)$. |
| **A\*** | **Priority Queue** | **$f(n) = g(n) + h(n)$ nhỏ nhất** | **Có** | **Có** *(nếu $h$ chấp nhận được: $0 \le h(n) \le h^*(n)$)* | Khi 8-puzzle: hay dùng $h_1$ (số ô sai vị trí) hoặc $h_2$ (tổng khoảng cách Manhattan). |
| **Hill Climbing** *(Leo đồi)* | **Không lưu cây** *(tìm kiếm cục bộ)* | **Simple**: chọn láng giềng **đầu tiên** tốt hơn.<br>**Steepest-Ascent**: chọn láng giềng **tốt nhất**. | Không | Không | Dễ kẹt ở 3 bẫy: *Local Maximum*, *Plateau* (HK252 Ver A cho sẵn luật thoát!), *Ridge*. |

- **Bẫy hay gặp**:
  - Trong **UCS và A\***, nếu phát hiện đường đi mới tới một nút đang nằm trong `OPEN` có chi phí $g$ (hoặc $f$) nhỏ hơn thì phải **cập nhật lại chi phí & nút cha**!
  - Đọc kỹ đề HK252 Ver B định nghĩa $h(n)$: *"số cạnh ít nhất từ $n$ đến đích; nếu không có đường đi thì $h(n) = \infty$"* — phải tính đúng bảng $(g, h, f)$ của từng nút trước khi chạy!

---

### 7. Lập kế hoạch Ngăn xếp Mục tiêu — Goal Stack Planning (6/8 đề)

- **Dạng bài ra thi**: Cho hình vẽ trạng thái `start` và `goal` của bài toán **Blocks World** (2–3 khối). Yêu cầu vẽ từng bước **(Stack + Database)** *(được gộp bước khi Database không đổi)* và rút ra chuỗi hành động `Plan`.

- **Tóm tắt cốt lõi (xem hướng dẫn chạy tay chi tiết tại [bai_giang_chuong_5.md](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Tom_Tat_Bai_Giang/bai_giang_chuong_5.md))**:
  - **4 toán tử STRIPS chuẩn (`Chapter_5_planning.pdf` Slides 10–11)**:

| Hành động | `P` (Precondition) | `D` (Delete) | `A` (Add) |
| :--- | :--- | :--- | :--- |
| **`STACK(x, y)`** | `CLEAR(y) ∧ HOLDING(x)` | `CLEAR(y) ∧ HOLDING(x)` | `ARMEMPTY ∧ ON(x, y)` |
| **`UNSTACK(x, y)`** | `ON(x, y) ∧ CLEAR(x) ∧ ARMEMPTY` | `ON(x, y) ∧ ARMEMPTY` | `HOLDING(x) ∧ CLEAR(y)` |
| **`PICKUP(x)`** | `CLEAR(x) ∧ ONTABLE(x) ∧ ARMEMPTY` | `ONTABLE(x) ∧ ARMEMPTY` | `HOLDING(x)` |
| **`PUTDOWN(x)`** | `HOLDING(x)` | `HOLDING(x)` | `ONTABLE(x) ∧ ARMEMPTY` |

  - **4 luật xử lý đỉnh Stack**:
    1. **Mục tiêu phức**: Đều đúng trong DB ⇒ Pop; còn cái sai ⇒ **giữ nguyên mục tiêu phức**, đẩy các mục tiêu con chưa thỏa lên trên.
    2. **Mục tiêu đơn chưa thỏa**: Thay bằng toán tử có nó trong `ADD`, đẩy `PRECONDITION` của toán tử đó lên đỉnh.
    3. **Toán tử**: Pop, ghi vào `Plan`, cập nhật DB (`Xóa D → Thêm A`).
    4. **Mục tiêu đơn đã thỏa**: Pop.

- **Bẫy hay gặp**:
  - Quên liệt kê `CLEAR(...)` và `ARMEMPTY` trong Database ban đầu.
  - Quên xóa `ARMEMPTY` khi `PICKUP`/`UNSTACK`, hoặc quên xóa `CLEAR(y)` khi `STACK(x, y)`.
  - Đẩy sai thứ tự mục tiêu con làm kế hoạch dài lê thê: hãy ưu tiên **xây tháp từ dưới lên trên** (đẩy mục tiêu tầng dưới lên đỉnh Stack để giải trước!).

---

### 8. Logic Vị từ (FOL) & Phản chứng – Phân giải (Resolution — 6/8 đề)

- **Dạng bài ra thi**: Cho 4–5 câu tiếng Việt mô tả một thế giới đóng.
  - Câu (a): Dịch sang **Logic vị từ (FOL)** và chuyển toàn bộ sang **dạng chuẩn mệnh đề (Clause Form / CNF)**.
  - Câu (b): Dùng **Phản chứng – Phân giải** để: (1) Chứng minh một phát biểu là đúng; (2) *"Tìm xem đối tượng nào / của ai thỏa mãn tính chất Q?"* (rất phổ biến ở HK242, HK251!).

- **Quy trình 3 bước chuẩn (`Chapter_7_Logic.pdf`, Slides 19–37)**:
  1. **Dịch tiếng Việt → FOL**:
     - *"Mọi $x$ là $P$ thì là $Q$"* ⇒ $\forall x: P(x) \Rightarrow Q(x)$ *(lượng từ $\forall$ luôn đi với $\Rightarrow$)*.
     - *"Tồn tại $x$ là $P$ và là $Q$"* ⇒ $\exists x: P(x) \wedge Q(x)$ *(lượng từ $\exists$ luôn đi với $\wedge$)*.
     - Chú ý câu *"A cần B và C để D"*: hiểu là điều kiện cần — $\forall x: D(x) \Rightarrow B(x) \wedge C(x)$ *(nếu xe máy khởi động được thì nó phải có xăng và hệ thống đánh lửa hoạt động!)* — **Cực hay ra ở HK242 & HK251!**
  2. **Chuyển sang dạng chuẩn CNF (9 bước chuẩn Slide 33)**:
     1. **Khử $\Rightarrow$**: $P \Rightarrow Q \equiv \neg P \vee Q$.
     2. **Đẩy $\neg$ vào sát vị từ**: $\neg(P \vee Q) \equiv \neg P \wedge \neg Q$; $\neg(P \wedge Q) \equiv \neg P \vee \neg Q$; $\neg\forall x\, P \equiv \exists x\, \neg P$; $\neg\exists x\, P \equiv \forall x\, \neg P$; $\neg\neg P \equiv P$.
     3. **Chuẩn hóa biến**: mỗi lượng từ dùng một tên biến riêng.
     4. **Đưa lượng từ ra đầu** (giữ nguyên thứ tự tương đối).
     5. **Skolem hóa (khử $\exists$)**: $\exists x\, P(x) \equiv P(c)$ *(hằng Skolem)*; $\forall x\,\exists y\, P(x, y) \equiv \forall x\, P(x, f(x))$ *(hàm Skolem phụ thuộc mọi $\forall$ đứng trước)*.
     6. **Bỏ $\forall$**.
     7. **Phân phối $\vee$ vào $\wedge$**: $(P \wedge Q) \vee R \equiv (P \vee R) \wedge (Q \vee R)$.
     8. **Tách thành tập mệnh đề** (mỗi vế nối bởi $\wedge$ thành 1 câu riêng).
     9. **Chuẩn hóa tên biến giữa các mệnh đề** (*standardize apart*).
  3. **Hợp nhất (*Unification*) & Phân giải (*Resolution*)**:
     - Tìm phép thế tổng quát nhất (**MGU** $\theta$) sao cho hai vị từ trái dấu khớp nhau (chú ý *occur check*: không thế $x$ bằng biểu thức chứa $x$).
     - Luật phân giải: từ $(\alpha \vee \neg \beta)$ và $(\gamma \vee \beta)$ suy ra $(\alpha \vee \gamma)\theta$.
     - **Chứng minh $P$**: Thêm $\neg P$ vào tập mệnh đề ⇒ phân giải liên tiếp cho tới khi thu được **mệnh đề rỗng $\square$ (*false*)**.
     - **Tìm đối tượng $x$ thỏa $Q(x)$**: Thêm $\neg Q(x)$ *(hoặc $\neg Q(x) \vee \text{Ans}(x)$)* vào tập mệnh đề ⇒ phân giải tới $\square$ (hoặc $\text{Ans}(a)$) ⇒ giá trị hằng $a$ thế cho $x$ chính là đáp án!

- **Bẫy hay gặp**:
  - Dịch sai câu *"A cần B để hoạt động"* thành $B \Rightarrow A$ (sai chiều! Nếu $B$ hỏng $\neg B$, ta cần suy ra $\neg A$ nên phải là **$A \Rightarrow B$**!).
  - Phủ định câu hỏi *"Nếu $P$ thì $Q$"* (`AI_final_HK231` Câu 1b): $\neg(P \Rightarrow Q) \equiv P \wedge \neg Q$ (tách thành **2 mệnh đề**: $P$ và $\neg Q$!).

---

## 🟡 NHÓM 3: "PHÒNG HỜ / TẦN SUẤT TRUNG BÌNH"

### 9. Đồ thị Tồn tại — Existential Graphs (3/8 đề: 040619, HK231, HK232)

- **Dạng bài ra thi**: Cho $KB$ bằng logic mệnh đề, dùng **Đồ thị tồn tại (Peirce's $\alpha$-graphs)** để chứng minh $KB \models \alpha$.

- **Quy ước biểu diễn (`Chapter_8_Graph_.pdf`, Slides 8–19)**:
  - **Hội ($P \wedge Q$)**: viết $P$ và $Q$ cạnh nhau trong cùng một vùng.
  - **Phủ định ($\neg P$)**: vẽ 1 vòng khép kín (*cut*) bao quanh $P$: `( P )`.
  - **Kéo theo ($P \Rightarrow Q \equiv \neg(P \wedge \neg Q)$)**: `( P ( Q ) )`.
  - **Tuyển ($P \vee Q \equiv \neg(\neg P \wedge \neg Q)$)**: `( ( P ) ( Q ) )`.
  - **Độ sâu vùng**: Vùng ngoài cùng (0 vòng cắt) và vùng nằm trong số **chẵn** vòng cắt (0, 2, 4...) là **vùng dương / chẵn (*positive/even*)**; vùng nằm trong số **lẻ** vòng cắt (1, 3, 5...) là **vùng âm / lẻ (*negative/odd*)**.

- **5 luật suy diễn chuẩn (Slide 10)**:
  1. **Erasure (Xóa)**: Trong **vùng chẵn**, được xóa bất kỳ đồ thị con nào.
  2. **Insertion (Thêm)**: Trong **vùng lẻ**, được thêm bất kỳ đồ thị con nào.
  3. **Iteration (Lặp)**: Được sao chép một đồ thị vào **cùng vùng** hoặc vào **bất kỳ vùng nào lồng sâu hơn bên trong** nó.
  4. **Deiteration (Khử lặp)**: Được xóa một đồ thị nếu có bản sao giống hệt nó nằm ở **cùng vùng** hoặc ở **vùng bao ngoài** nó.
  5. **Double Negation (Hai nét cắt lồng nhau)**: Được thêm hoặc xóa **2 vòng cắt lồng sát nhau** (không có gì nằm giữa 2 vòng).

- **Chiến thuật biến đổi nhanh**: Vẽ tất cả các câu trong $KB$ lên tờ giấy (vùng 0) ⇒ dùng **Deiteration** để xóa bỏ các thành phần đã biết (nhờ có bản sao ở vùng ngoài) ⇒ dùng **Double Negation** mở vỏ bọc ⇒ dùng **Erasure** ở vùng chẵn để xóa sạch các câu thừa còn lại cho đến khi chỉ còn đúng hình vẽ của $\alpha$!

---

### 10. Học khái niệm: Find-S & Candidate-Elimination (1/8 đề cũ `040619`)

- **Biểu diễn giả thuyết $h = \langle a_1, a_2, \dots, a_n \rangle$**: mỗi vị trí là một giá trị cụ thể, `?` (chấp nhận mọi giá trị), hoặc $\emptyset$ (không chấp nhận giá trị nào).
- **Thuật toán Find-S (`Chapter_10_ML.pdf`, Slide 23)**:
  1. Khởi tạo $h = \langle \emptyset, \emptyset, \dots, \emptyset \rangle$ *(giả thuyết cụ thể nhất)*.
  2. Duyệt từng **mẫu dương** *(bỏ qua mẫu âm!)*: nếu thuộc tính $a_i$ của $h$ chưa khớp giá trị $x_i$ của mẫu:
     - Nếu $a_i = \emptyset \Rightarrow$ thay $a_i = x_i$.
     - Nếu $a_i \ne x_i \Rightarrow$ thay $a_i = \text{?}$.
  3. Trả về $h$ *(chỉ biểu diễn được **phép hội** các điều kiện — không biểu diễn được phép tuyển như Cây quyết định!)*.
- **Thuật toán Candidate-Elimination (Slides 34–40)**: Duy trì song song 2 tập biên $S_0 = \{\langle \emptyset, \dots, \emptyset \rangle\}$ và $G_0 = \{\langle ?, \dots, ? \rangle\}$:
  - Gặp **mẫu dương $d$**: loại bỏ khỏi $G$ mọi giả thuyết không khớp $d$; với mỗi $s \in S$ không khớp $d$, tổng quát hóa tối thiểu $s$ sao cho khớp $d$ và vẫn cụ thể hơn ít nhất 1 phần tử trong $G$.
  - Gặp **mẫu âm $d$**: loại bỏ khỏi $S$ mọi giả thuyết khớp $d$; với mỗi $g \in G$ khớp $d$, chuyên biệt hóa tối thiểu $g$ sao cho không khớp $d$ và vẫn tổng quát hơn ít nhất 1 phần tử trong $S$.

---

## 🔵 NHÓM 4: PHÒNG CÂU TRẮC NGHIỆM (MCQ) THEO ĐỀ CƯƠNG MỚI HK261

Đề cương `DCMH.CO3061` (HK261) liệt kê thêm 4 thuật toán sau trong mục lục giảng dạy — bạn chỉ cần nắm chắc **ý tưởng + công thức cốt lõi** để xử lý nhanh nếu gặp câu trắc nghiệm hoặc câu hỏi phụ:

1. **Expectimax *(ĐC Ch. 4.3)***:
   - Mở rộng của Minimax cho trò chơi có **yếu tố ngẫu nhiên** (tung xúc xắc, đối thủ đi ngẫu nhiên).
   - Thay nút MIN bằng nút **CHANCE** (tính giá trị kỳ vọng):
     $$V_{\text{CHANCE}}(s) = \sum_{s'} P(s' \mid s) \cdot V(s')$$
   - Nút MAX vẫn chọn $\max$ các con. Không cắt tỉa Alpha-Beta đơn thuần được trừ khi biết cận trên/dưới của giá trị lá.
2. **Simulated Annealing — Luyện kim *(Slide Ch. 3 & ĐC Ch. 5.3)***:
   - Giải quyết bẫy *Local Maximum* của Hill Climbing bằng cách chọn ngẫu nhiên 1 láng giềng:
     - Nếu tốt hơn ($\Delta E > 0$): **luôn chấp nhận**.
     - Nếu xấu hơn ($\Delta E \le 0$): vẫn chấp nhận với xác suất $p = e^{\Delta E / T}$ (với nhiệt độ $T > 0$ giảm dần theo lịch làm nguội *annealing schedule*; $T$ càng lớn càng dễ đi bước xấu để khám phá, $T \to 0$ trở về Hill Climbing).
3. **Genetic Algorithm — Giải thuật Di truyền *(Slide Ch. 3 & ĐC Ch. 5.4)***:
   - Tối ưu hóa trên một **quần thể (population)** các cá thể (chuỗi gen/nhiễm sắc thể) qua chu trình lặp: **Đánh giá Fitness → Chọn lọc (Selection) → Lai ghép (Crossover) → Đột biến (Mutation)**.
4. **Backtracking cho CSP *(ĐC Ch. 5.1)***:
   - Tìm kiếm DFS gán giá trị lần lượt cho từng biến trong Bài toán Thỏa mãn Ràng buộc (*Constraint Satisfaction Problem*); kiểm tra ràng buộc ngay sau mỗi phép gán và **quay lui sớm** ngay khi vi phạm (hay kết hợp heuristic chọn biến **MRV** — ít giá trị hợp lệ nhất, và **Forward Checking**).
5. **Logic Mờ — Fuzzy Logic *(Slide Ch. 9 — phòng hờ nhẹ)***:
   - Phép toán cơ bản: $\mu_{\neg A}(u) = 1 - \mu_A(u)$, $\mu_{A \cap B}(u) = \min(\mu_A(u), \mu_B(u))$, $\mu_{A \cup B}(u) = \max(\mu_A(u), \mu_B(u))$.
   - 3 công thức giải mờ (*Defuzzification*):
     - **Center of Area (COA)**: $x = \frac{\sum A(z) \cdot z}{\sum A(z)}$
     - **Center of Maxima (COM)**: $x = \frac{\min M + \max M}{2}$ *(với $M = \{z \mid A(z) = \max A\}$)*
     - **Mean of Maxima (MOM)**: $x = \frac{\sum_{z \in M} z}{|M|}$

---

## Thứ tự ôn tập thông minh đề xuất (tối đa hóa điểm số nhanh nhất)

```text
Bước 1 (Chắc 4–5 điểm) : Minimax & Alpha-Beta  →  Decision Tree (ID3) & Naive Bayes
Bước 2 (Chắc 6–7 điểm) : Mạng Bayes (vẽ mạng + CPT + tính XS + d-separation)
Bước 3 (Bứt phá 8–9 đ) : Mạng Nơ-ron (Feedforward + Backprop Sigmoid/ReLU) + Tìm kiếm (UCS, Greedy, A*, Hill Climbing)
Bước 4 (Chốt 9–10 đ)   : Goal Stack Planning  +  Logic FOL (CNF + Phản chứng Phân giải)
Bước 5 (Phòng hờ 100%) : Lướt nhanh Existential Graphs (5 luật) + 4 thuật toán Nhóm 4 (Expectimax, SA, GA, Backtracking CSP)
```
