# Bài Giảng Tóm Tắt Chi Tiết: Mạng Nơ-ron Nhân Tạo (Neural Networks & Perceptron)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ hai bộ slide môn **Nhập môn Trí tuệ Nhân tạo (CO3061 — CSE HCMUT)**:
> - [NNs.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/NNs.pdf) (11 trang — *Mạng Neural*, công thức chuẩn tính tay Forward & Backpropagation)
> - [Intro to Neural Networks.pptx.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Intro%20to%20Neural%20Networks.pptx.pdf) (120 trang — *An Introduction to Neural Networks*: Perceptron, MLP, Activation, Loss, Cross-Validation, Training Curves & Regularization)
>
> **Cảnh báo xu hướng mới cực nóng cho HK261**: Đề cương mới `DCMH.CO3061` (Chương 11 — L.O.2.3 & L.O.4.2) và đề thi mới nhất [Hk252-Review.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/De/No%20Key/Hk252-Review.pdf) đều đưa **Mạng Nơ-ron (Feedforward & Backpropagation)** thành **1 câu tự luận riêng 2 điểm**! Toàn bộ các bài tính tay dưới đây đều đã được kiểm chứng số liệu 100% bằng Python.

---

## Bức tranh tổng thể Mạng Nơ-ron

Chương này đi từ **1 nơ-ron đơn lẻ (Perceptron)** đến **mạng nhiều lớp (MLP)** và thuật toán huấn luyện cốt lõi giúp cả kỷ nguyên Deep Learning vận hành — **Lan truyền ngược (*Backpropagation*)**:

1. **Perceptron & Mạng nhiều lớp (MLP)**: Cấu tạo 1 nơ-ron, hạn chế tuyến tính (tại sao không học được XOR) và vai trò của hàm kích hoạt phi tuyến.
2. **Lan truyền tiến (*Forward Propagation / Feedforward*)**: Công thức tính từng nút và dạng ma trận (khớp chuẩn `NNs.pdf`).
3. **Hàm mất mát (*Loss*) & Lan truyền ngược (*Backpropagation*)**: Công thức chuỗi đạo hàm tính gradient và cập nhật trọng số + bias (không bao giờ nhầm dấu!).
4. **Đánh giá & Chống Overfitting thực tế**: *Train/Validation/Test*, *k-fold Cross-Validation*, đọc *Training Curves*, và 3 kỹ thuật *Regularization* (*L1/L2, Dropout, Early Stopping*).
5. **Giải mẫu trọn vẹn Câu 3 Đề HK252 (Version B & Version A)** — chuẩn phong cách trình bày và bấm máy tính trong phòng thi.

---

## 1. Từ Perceptron đến Mạng Nơ-ron Đa lớp (MLP)

### 1.1. Perceptron — Nơ-ron nhân tạo đơn lẻ (Rosenblatt, 1958)
Một **Perceptron** nhận đầu vào $\mathbf{x} = (x_1, \dots, x_n)$, nhân với các trọng số $w_1, \dots, w_n$, cộng độ lệch (*bias*) $b$ (hay $w_0$), rồi đi qua **hàm kích hoạt (*activation function*)**:
$$z = \sum_{i=1}^{n} w_i x_i + b, \qquad \hat{y} = \sigma(z)$$

- **Luật cập nhật trọng số Perceptron đơn lớp** *(Đề cương HK261 Ch. 11.2, với hàm bước nhảy $\hat{y} \in \{0, 1\}$ và tốc độ học $\eta$)*:
  $$w_i^{\text{new}} = w_i + \eta (y - \hat{y}) x_i, \qquad b^{\text{new}} = b + \eta (y - \hat{y})$$
- **Hạn chế chí mạng (Minsky & Papert, 1969)**: Một Perceptron đơn lớp chỉ tạo ra **1 đường thẳng (siêu phẳng) phân chia**, nên chỉ học được các bài toán **phân tách tuyến tính (*linearly separable*)** như cổng `AND`, `OR` — **hoàn toàn KHÔNG học được cổng `XOR`**!

### 1.2. Mạng Nơ-ron Đa lớp (*Multi-Layer Perceptron — MLP*) & Hàm kích hoạt phi tuyến
Để giải được các bài toán phi tuyến (như `XOR`), ta ghép nhiều tầng nơ-ron: **Input Layer → Hidden Layer(s) → Output Layer**.

> [!IMPORTANT]
> **Tại sao BẮT BUỘC phải có Hàm kích hoạt PHI TUYẾN (*Non-linear activation*)?**
> Nếu không có hàm phi tuyến, việc chồng nhiều phép biến đổi tuyến tính $W^{(2)}(W^{(1)}x + b^{(1)}) + b^{(2)}$ rút gọn lại **vẫn chỉ là 1 phép biến đổi tuyến tính duy nhất** ⇒ mạng sâu 100 tầng cũng chẳng mạnh hơn 1 Perceptron đơn lẻ!

#### Ba hàm kích hoạt kinh điển & Đạo hàm cần thuộc lòng

| Hàm kích hoạt | Công thức $f(z)$ | Miền giá trị | Đạo hàm $f'(z)$ *(dùng cho Backprop!)* |
| :--- | :--- | :---: | :--- |
| **Sigmoid ($\sigma$)** | $\sigma(z) = \dfrac{1}{1 + e^{-z}}$ | $(0, 1)$ | $\sigma'(z) = \sigma(z)\bigl(1 - \sigma(z)\bigr) = h(1 - h)$ |
| **Tanh** | $\tanh(z) = \dfrac{e^z - e^{-z}}{e^z + e^{-z}}$ | $(-1, 1)$ | $\tanh'(z) = 1 - \tanh^2(z)$ |
| **ReLU** | $\text{ReLU}(z) = \max(0, z)$ | $[0, +\infty)$ | $\text{ReLU}'(z) = \begin{cases} 1 & \text{nếu } z > 0 \\ 0 & \text{nếu } z \le 0 \end{cases}$ |

---

## 2. Lan truyền tiến (Forward Propagation / Feedforward — `NNs.pdf` Slides 3–7)

Xét kiến trúc mạng 1 lớp ẩn chuẩn ra thi:
- **Lớp đầu vào (*Input layer*)**: $x_1, x_2, \dots, x_m$
- **Lớp ẩn (*Hidden layer*)**: $K$ nút $h_1, \dots, h_K$ với trọng số $w_{ji}$ (từ đầu vào $x_i$ tới nút ẩn $h_j$), bias $b_{hj}$, hàm kích hoạt $f$ *(Sigmoid hoặc ReLU)*.
- **Lớp đầu ra (*Output layer*)**: 1 nút $\hat{y}$ với trọng số $v_1, \dots, v_K$, bias $b_y$, hàm kích hoạt $g$ *(Sigmoid)*.

### Công thức tính từng nút (khớp ký hiệu Đề HK252)
1. **Tính lớp ẩn** (với từng nút ẩn $j = 1 \dots K$):
   $$z_j^{(1)} = \sum_{i} w_{ji} x_i + b_{hj}, \qquad h_j = f\bigl(z_j^{(1)}\bigr)$$
   *(Dạng ma trận trên `NNs.pdf` Slide 4: $\mathbf{z}^{(1)} = \mathbf{x} W^{(1)} + \mathbf{b}^{(1)}$, $\mathbf{h} = f(\mathbf{z}^{(1)})$.)*
2. **Tính lớp đầu ra**:
   $$z^{(2)} = \sum_{j=1}^{K} v_j h_j + b_y, \qquad \hat{y} = g\bigl(z^{(2)}\bigr) = \frac{1}{1 + e^{-z^{(2)}}}$$
   *(Lưu ý lỗi gõ nhỏ trên `NNs.pdf` Slide 4: ghi `z^(2) = xW^(2) + b^(2)`, thực tế phải là **`hW^(2) + b^(2)`** như chính Slide 7 đã tính!)*
3. **Quyết định nhãn phân loại nhị phân** (với ngưỡng `0.5`):
   - $\hat{y} \ge 0.5 \implies$ dự đoán **`1`**; $\quad \hat{y} < 0.5 \implies$ dự đoán **`0`**.

---

## 3. Hàm mất mát & Lan truyền ngược (Backpropagation — `NNs.pdf` Slides 8–11)

### 3.1. Hai hàm mất mát phổ biến (*Loss Functions*)
- **MSE (*Mean Squared Error* — chuẩn tính tay trong `NNs.pdf` và đề thi!)**:
  $$L = \frac{1}{2}(\hat{y} - y)^2 \implies \frac{\partial L}{\partial \hat{y}} = \hat{y} - y$$
  *(Hệ số $\frac{1}{2}$ được đặt vào để khi lấy đạo hàm số $2$ triệt tiêu sạch, công thức cực gọn!)*
- **Cross-Entropy** *(thường dùng trong phân loại nhiều lớp — `Intro to NNs` Slide 61)*:
  $\mathcal{L}_{\text{CCE}} = -\frac{1}{N}\sum_{i=1}^N \sum_{c=1}^C y_{i,c} \log(\hat{y}_{i,c})$.

### 3.2. Công thức Lan truyền ngược 4 bước chuẩn phòng thi (`NNs.pdf` Slides 8–11)

> [!IMPORTANT]
> **Khung 4 bước tính tay Backpropagation (chép nguyên khối này vào tài liệu giấy đi thi!):**
>
> **Bước 1 — Gradient (delta) ở lớp đầu ra:**
> $$\delta^{(2)} = \frac{\partial L}{\partial z^{(2)}} = (\hat{y} - y)\cdot g'\bigl(z^{(2)}\bigr) = (\hat{y} - y)\cdot \hat{y}(1 - \hat{y})$$
>
> **Bước 2 — Gradient theo trọng số $v_j$ và bias $b_y$ của lớp đầu ra:**
> $$\frac{\partial L}{\partial v_j} = \delta^{(2)} \cdot h_j, \qquad \frac{\partial L}{\partial b_y} = \delta^{(2)}$$
>
> **Bước 3 — Gradient (delta) truyền ngược về từng nút lớp ẩn $j$** *(NHỚ dùng trọng số **`v_j` CŨ**, chưa cập nhật!)*:
> $$\delta_j^{(1)} = \delta^{(2)} \cdot v_j \cdot f'\bigl(z_j^{(1)}\bigr)$$
> - Nếu lớp ẩn dùng **Sigmoid**: $f'\bigl(z_j^{(1)}\bigr) = h_j(1 - h_j)$.
> - Nếu lớp ẩn dùng **ReLU**: $f'\bigl(z_j^{(1)}\bigr) = 1$ nếu $z_j^{(1)} > 0$, bằng $0$ nếu $z_j^{(1)} \le 0$.
>
> **Bước 4 — Gradient lớp ẩn & Cập nhật toàn bộ trọng số (với learning rate $\eta$):**
> $$\frac{\partial L}{\partial w_{ji}} = \delta_j^{(1)} \cdot x_i, \qquad \frac{\partial L}{\partial b_{hj}} = \delta_j^{(1)}$$
> $$v_j^{\text{new}} = v_j - \eta \cdot \frac{\partial L}{\partial v_j}, \qquad b_y^{\text{new}} = b_y - \eta \cdot \frac{\partial L}{\partial b_y}$$
> $$w_{ji}^{\text{new}} = w_{ji} - \eta \cdot \frac{\partial L}{\partial w_{ji}}, \qquad b_{hj}^{\text{new}} = b_{hj} - \eta \cdot \frac{\partial L}{\partial b_{hj}}$$

> [!TIP]
> **Mẹo kiểm tra dấu trong 2 giây (chống nhầm $(\hat{y} - y)$ với $(y - \hat{y})$):**
> - Nếu nhãn thật **`y = 1`** mà mạng dự đoán **`ŷ = 0.57 < 1`** (đang dự đoán quá thấp!) và $h_j > 0$:
>   - Trọng số mới $v_j^{\text{new}}$ và bias mới $b_y^{\text{new}}$ **BẮT BUỘC PHẢI TĂNG LÊN** để kéo $\hat{y}$ tiến gần về `1`!
> - Nếu nhãn thật **`y = 0`** mà mạng dự đoán **`ŷ = 0.66 > 0`** (đang dự đoán quá cao!) và $h_j > 0$:
>   - Trọng số mới $v_j^{\text{new}}$ và bias mới $b_y^{\text{new}}$ **BẮT BUỘC PHẢI GIẢM XUỐNG** để kéo $\hat{y}$ về gần `0`!

### 3.3. Tóm tắt Ví dụ ReLU + Sigmoid trên `NNs.pdf` (Slides 5–11)
- Đầu vào $x = [0.5, 0.8]$, nhãn thật $y = 1$, $\eta = 0.1$, lớp ẩn 3 nút dùng **ReLU**, lớp ra dùng **Sigmoid**:
  - **Forward**: $z^{(1)} = [0.46, 0.82, 0.31] \xrightarrow{\text{ReLU}} h = [0.46, 0.82, 0.31]$; $z^{(2)} = 0.46(0.4) + 0.82(0.3) + 0.31(0.6) + 0.2 = 0.816 \xrightarrow{\text{Sigmoid}} \hat{y} \approx 0.693$.
  - **Backward**: $\delta^{(2)} = (0.693 - 1)\cdot 0.693(1 - 0.693) \approx -0.065$; $\frac{\partial L}{\partial W^{(2)}} = h^T \cdot (-0.065) = [-0.030, -0.053, -0.020]$; $\delta^{(1)} = (-0.065)\cdot [0.4, 0.3, 0.6]\cdot 1 = [-0.026, -0.020, -0.039]$; cập nhật $W^{(2)}_{\text{new}} = [0.403, 0.305, 0.602]$ (tất cả đều tăng lên để kéo $\hat{y}$ tiến gần $y = 1$!).

---

## 4. Đánh giá mô hình & Chống Overfitting (`Intro to NNs`, Slides 100–118)

*(Kiến thức rất hay hỏi lý thuyết / trắc nghiệm theo đề cương HK261!)*

1. **Chia tập dữ liệu (*Train / Validation / Test*)**:
   - **Train Set**: Dùng để học trọng số.
   - **Validation Set** (VD tách 80/20 từ tập train): Dùng để điều chỉnh siêu tham số và theo dõi overfitting.
   - **Test Set**: Hoàn toàn giữ kín để đánh giá khách quan lần cuối.
2. **Kiểm chứng chéo (*k-fold Cross-Validation* — Slides 102–108)**:
   - Chia tập train thành $k$ phần đều nhau (VD $k = 5$), lặp $k$ lần — mỗi lần dùng $1$ phần làm validation và $k - 1$ phần để train, rồi lấy **trung bình** kết quả qua $k$ lần (được coi là *"gold standard"* đánh giá khả năng tổng quát hóa).
3. **Đọc biểu đồ huấn luyện (*Training Curves* — Slides 113–116)** *(với Loss càng thấp càng tốt)*:
   - `validation loss > training loss` (cùng giảm và chênh nhẹ) ⇒ Mô hình **tốt (*good*)**.
   - `validation loss >> training loss` (train giảm sâu nhưng val tăng vọt) ⇒ **Quá khớp (*Overfitting*)**.
   - `validation loss ≈ training loss` (và cả hai đều còn cao) ⇒ **Dưới khớp (*Underfitting*)**.
4. **3 kỹ thuật điều chuẩn chống Overfitting (*Regularization* — Slide 117)**:
   - **L1 / L2 Regularization**: Cộng thêm thành phần phạt vào hàm mất mát — L1: $\lambda \sum |w_i|$ (khuyến khích trọng số thưa về 0), L2: $\lambda \sum w_i^2$ (giữ trọng số nhỏ).
   - **Dropout**: Ngẫu nhiên tắt một tỷ lệ nơ-ron **chỉ khi training** (tắt dropout khi testing/deploying).
   - **Early Stopping**: Dừng huấn luyện sớm ngay khi `validation loss` bắt đầu tăng trở lại.

---

## 5. Giải mẫu trọn vẹn Câu 3 Đề HK252 (đã kiểm chứng 100% bằng Python!)

### Bài mẫu 1 — Câu 3 Version B Đề HK252 *(Mạng 2 nút ẩn học cổng AND, Sigmoid cả 2 lớp, $\eta = 0.2$)*

**Đề bài**: Input $(x_1, x_2) = (1, 1)$, nhãn thật $y = 1$, $\eta = 0.2$, hàm Sigmoid $\sigma(z) = \frac{1}{1+e^{-z}}$.
- Input → Hidden: $w_{11} = 0.6, w_{12} = 0.3, b_{h1} = -0.5$; $\; w_{21} = 0.4, w_{22} = 0.7, b_{h2} = -0.2$.
- Hidden → Output: $v_1 = 0.5, v_2 = 0.8, b_y = -0.6$.

#### (a) Tính Feedforward cho mẫu $(1, 1)$
1. **Lớp ẩn**:
   - $z_1^{(1)} = 0.6(1) + 0.3(1) + (-0.5) = \mathbf{0.4} \implies h_1 = \dfrac{1}{1 + e^{-0.4}} \approx \mathbf{0.5987}$
   - $z_2^{(1)} = 0.4(1) + 0.7(1) + (-0.2) = \mathbf{0.9} \implies h_2 = \dfrac{1}{1 + e^{-0.9}} \approx \mathbf{0.7109}$
2. **Lớp đầu ra**:
   - $z^{(2)} = 0.5(0.5987) + 0.8(0.7109) + (-0.6) = 0.29935 + 0.56872 - 0.6 \approx \mathbf{0.2681}$
   - $\hat{y} = \dfrac{1}{1 + e^{-0.2681}} \approx \mathbf{0.5666}$
3. **Kết luận dự đoán (ngưỡng `0.5`)**: Vì $\hat{y} = 0.5666 \ge 0.5 \implies$ mạng dự đoán **`1`**, **khớp với nhãn thật $y = 1$ (ĐÚNG!)**.

#### (b) Tính Backpropagation cập nhật $v_1, v_2, b_y$ *(với $\eta = 0.2$)*
1. **Delta lớp đầu ra**:
   $$\delta^{(2)} = (\hat{y} - y)\cdot \hat{y}(1 - \hat{y}) = (0.5666 - 1)\cdot 0.5666\cdot (1 - 0.5666) = (-0.4334)\cdot 0.2456 \approx \mathbf{-0.10642}$$
2. **Gradient theo $v_1, v_2, b_y$**:
   - $\dfrac{\partial L}{\partial v_1} = \delta^{(2)} \cdot h_1 = (-0.10642)(0.5987) \approx \mathbf{-0.06371}$
   - $\dfrac{\partial L}{\partial v_2} = \delta^{(2)} \cdot h_2 = (-0.10642)(0.7109) \approx \mathbf{-0.07566}$
   - $\dfrac{\partial L}{\partial b_y} = \delta^{(2)} \approx \mathbf{-0.10642}$
3. **Cập nhật trọng số lớp đầu ra** ($w_{\text{new}} = w - \eta \cdot \text{grad}$):
   - $v_1^{\text{new}} = 0.5 - 0.2(-0.06371) = \mathbf{0.51274}$ *(tăng lên ✅)*
   - $v_2^{\text{new}} = 0.8 - 0.2(-0.07566) = \mathbf{0.81513}$ *(tăng lên ✅)*
   - $b_y^{\text{new}} = -0.6 - 0.2(-0.10642) = \mathbf{-0.57872}$ *(tăng lên ✅)*
4. *(Tham khảo thêm nếu đề yêu cầu cập nhật luôn **lớp ẩn** như Version A)*:
   - $\delta_1^{(1)} = \delta^{(2)}\cdot v_1 \cdot h_1(1 - h_1) = (-0.10642)(0.5)(0.5987)(0.4013) \approx \mathbf{-0.01278}$
     $\Rightarrow w_{11}^{\text{new}} = 0.6 - 0.2(-0.01278)(1) = \mathbf{0.60256}$, $w_{12}^{\text{new}} = \mathbf{0.30256}$, $b_{h1}^{\text{new}} = \mathbf{-0.49744}$.
   - $\delta_2^{(1)} = \delta^{(2)}\cdot v_2 \cdot h_2(1 - h_2) = (-0.10642)(0.8)(0.7109)(0.2891) \approx \mathbf{-0.01750}$
     $\Rightarrow w_{21}^{\text{new}} = \mathbf{0.40350}$, $w_{22}^{\text{new}} = \mathbf{0.70350}$, $b_{h2}^{\text{new}} = \mathbf{-0.19650}$.

---

### Bài mẫu 2 — Bảng kiểm tra kết quả Feedforward Câu 3 Version A Đề HK252 *(Cổng XOR — 3 nút ẩn)*
*(Để bạn tự luyện tay rồi đối chiếu kết quả bấm máy!)*

| Input $(x_1, x_2)$ | Nhãn XOR $y$ | $(h_1, h_2, h_3)$ | $z^{(2)}$ | $\hat{y} = \sigma(z^{(2)})$ | Dự đoán ($\ge 0.5$) | Đúng / Sai? |
| :-: | :-: | :---: | :---: | :---: | :-: | :-: |
| `(0, 0)` | `0` | `(0.4013, 0.2891, 0.4750)` | `0.6805` | `0.6639` | `1` | ❌ **Sai** |
| `(0, 1)` | `1` | `(0.5987, 0.3318, 0.3318)` | `0.7530` | `0.6798` | `1` | ✅ Đúng |
| `(1, 0)` | `1` | `(0.5987, 0.3318, 0.3318)` | `0.7530` | `0.6798` | `1` | ✅ Đúng |
| `(1, 1)` | `0` | `(0.7685, 0.3775, 0.2142)` | `0.8058` | `0.6912` | `1` | ❌ **Sai** |

> **Mẹo chọn mẫu cho câu (b) của Version A**: Cả `(0, 0)` và `(1, 1)` đều dự đoán sai! Hãy **ưu tiên chọn mẫu `(0, 0)`** — vì khi $x_1 = x_2 = 0$, mọi đạo hàm $\frac{\partial L}{\partial w_{ji}} = \delta_j^{(1)} \cdot 0 = \mathbf{0}$ nên toàn bộ 6 trọng số $w_{ji}$ **giữ nguyên không cần bấm máy** (chỉ cần tính cập nhật $v_1, v_2, v_3, b_y$ và $b_{h1}, b_{h2}, b_{h3}$ — tiết kiệm một nửa thời gian phòng thi)!
