# Bài Giảng Tóm Tắt Chi Tiết: Chương 11 — Mô Hình Naïve Bayes

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_11_NB.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_11_NB.pdf) (40 trang — TS. Lê Thành Sách, Khoa KH&KT Máy tính, HCMUT).
>
> **Cảnh báo mức độ quan trọng khi thi**: **Naïve Bayes** xuất hiện ở **7/7 đề thi cuối kỳ gần nhất (100% từ 2021 đến HK252!)**, luôn đi cặp với Decision Tree. Tài liệu trình bày chuẩn xác công thức phân loại, cách ước lượng tham số cho **biến rời rạc & biến liên tục (Gaussian)**, xử lý xác suất 0 (*Laplace smoothing*), và **2 bài giải mẫu chuẩn phòng thi từ Đề HK252 & HK251**.

---

## Bức tranh tổng thể Chương 11

Nếu Chương 9 giới thiệu Mạng Bayes tổng quát và Chương 10 giới thiệu học máy bằng Cây quyết định, thì **Chương 11 (Naïve Bayes)** chính là cầu nối thanh lịch giữa hai chương đó: dùng **trường hợp đơn giản nhất của Mạng Bayes** (hình sao) để xây dựng một bộ phân loại Học máy cực nhanh, dễ tính tay và hiệu quả cao!

Chương gồm 4 phần chính:
1. **Mô hình Naïve Bayes là gì? (Slides 3–8)**: Cấu trúc hình sao, giả định độc lập "ngây thơ" và bộ tham số.
2. **Naïve Bayes cho bài toán Phân loại (Slides 9–17)**: Công thức Bayes, kỹ thuật đổi sang tổng `log`, và ví dụ *Chẩn đoán Ung thư phổi*.
3. **Ước lượng tham số (Huấn luyện — Slides 18–40)**: Trường hợp biến **rời rạc** (Histogram / Đếm tần suất) và biến **liên tục** (Phân bố chuẩn Gaussian), kèm ví dụ `Play Tennis`.
4. **Giải mẫu chuẩn thi CO3061 (Đề HK252 & HK251)** và checklist trình bày trọn điểm.

---

## 1. Mô hình Naïve Bayes là gì? (Slides 3–8)

### 1.1. Cấu trúc đồ thị & Giả định "ngây thơ" (*Naïve Independence Assumption*)
**Naïve Bayes** là trường hợp đặc biệt của **Mạng Bayes có cấu trúc hình sao**:
```text
                         [ C ]  (Biến lớp / Nhãn cần phân loại)
                    /    /    \    \
                   ▼    ▼      ▼    ▼
                [X₁]  [X₂] ... [Xᵢ] ... [X_D]   (D thuộc tính / đặc trưng)
```
- Nút gốc duy nhất là **biến lớp $C$** (nhận $K$ giá trị $\{c_1, c_2, \dots, c_K\}$).
- Có $D$ mũi tên đi từ $C$ sang $D$ **biến đặc trưng $X_1, X_2, \dots, X_D$** — **không có mũi tên nối giữa các $X_i$ với nhau**!
- **Ý nghĩa của giả định "ngây thơ" (*naïve*)**: Khi đã biết lớp $C$, tất cả các đặc trưng $X_1, X_2, \dots, X_D$ **độc lập có điều kiện với nhau**:
  $$P(X_1, X_2, \dots, X_D \mid C) = \prod_{i=1}^{D} P(X_i \mid C)$$
  *(Thực tế các thuộc tính có thể vẫn hơi tương quan, nhưng giả định "ngây thơ" này giúp giảm số tham số từ hàm mũ xuống cực nhỏ và mô hình vẫn phân loại cực tốt!)*

### 1.2. Bộ tham số của mô hình (Slides 6–8)
Để xác định hoàn chỉnh một mô hình Naïve Bayes, ta cần học **2 nhóm bảng xác suất**:
1. **Bảng xác suất tiên nghiệm (*Prior*)** $P(C)$: Gồm $K$ giá trị $p_1, p_2, \dots, p_K$ với $\sum_{k=1}^K p_k = 1$.
2. **$D$ bảng xác suất có điều kiện (*Likelihood*)** $P(X_i \mid C)$ cho từng thuộc tính $X_i$ ($i = 1 \dots D$):
   - **Nếu $X_i$ rời rạc** (nhận $F_i$ giá trị — Slide 7): Bảng liệt kê $P(X_i = x_{i,j} \mid C = c_k)$ sao cho với mỗi lớp $c_k$, tổng theo mọi giá trị của $X_i$ bằng **1** ($\sum_{j=1}^{F_i} P(X_i = x_{i,j} \mid C = c_k) = 1$).
   - **Nếu $X_i$ liên tục** (Slide 8): Không lập bảng rời rạc được mà lưu bộ tham số phân bố xác suất $\theta_{k, i}$ (phổ biến nhất là **phân bố Gaussian** gồm trung bình và độ lệch chuẩn $(\mu_{k, i}, \sigma_{k, i})$).

---

## 2. Naïve Bayes cho bài toán Phân loại (Slides 9–17)

### 2.1. Công thức Phân loại chuẩn (Slides 11–12)
Cho một mẫu mới có véc-tơ đặc trưng $\mathbf{x} = (x_1, x_2, \dots, x_D)$, ta muốn tìm lớp $C$ có **xác suất hậu nghiệm (*Posterior*)** $P(C \mid \mathbf{x})$ lớn nhất:
$$P(C \mid \mathbf{x}) = \frac{P(C) \times P(\mathbf{x} \mid C)}{P(\mathbf{x})} = \frac{P(C) \times \prod_{i=1}^{D} P(x_i \mid C)}{P(\mathbf{x})}$$

Vì mẫu số $P(\mathbf{x})$ **không phụ thuộc vào $C$** (giống nhau với mọi lớp khi so sánh), ta bỏ $P(\mathbf{x})$ và dùng công thức tỉ lệ:
$$P(C \mid \mathbf{x}) \propto P(C) \times \prod_{i=1}^{D} P(x_i \mid C)$$
$$\hat{c} = \arg\max_{C} \left[ P(C) \times \prod_{i=1}^{D} P(x_i \mid C) \right]$$

> [!TIP]
> **Kỹ thuật chuyển tích thành tổng Logarit (Slide 12):**
> Khi số thuộc tính $D$ rất lớn, nhân nhiều xác suất nhỏ dễ gây tràn số dưới (*numerical underflow* → bằng 0 trên máy tính). Vì $\log_2$ là hàm đồng biến, ta đổi phép nhân thành phép cộng:
> $$\hat{c} = \arg\max_{C} \left[ \log_2 P(C) + \sum_{i=1}^{D} \log_2 P(x_i \mid C) \right]$$

### 2.2. Ví dụ minh họa: Chẩn đoán Ung thư phổi (Slides 13–17)
Các biến: Ung thư phổi `K` (`+` = có: `0.001`, `−` = không: `0.999`); triệu chứng Thở dốc `B`, Đau ngực `P`, Ho `C`, và chụp X-Quang `X`.

- **Ví dụ 1 (Slide 15)** — Bệnh nhân có $\mathbf{x} = [B=+, P=+, C=-]$:
  - $P(K=+ \mid \mathbf{x}) \propto P(K=+)\,P(B=+\mid +)\,P(P=+\mid +)\,P(C=-\mid +) = 0.001 \times 0.8 \times 0.95 \times 0.3 = \mathbf{0.000228}$
  - $P(K=- \mid \mathbf{x}) \propto P(K=-)\,P(B=+\mid -)\,P(P=+\mid -)\,P(C=-\mid -) = 0.999 \times 0.3 \times 0.2 \times 0.6 = \mathbf{0.035964}$
  - Vì $0.000228 < 0.035964$ ⇒ Kết luận: **Không ung thư phổi!**
- **Ví dụ 2 (Slide 17)** — Bổ sung kết quả X-Quang dương tính `X = +` (biết $P(X=+\mid K=+)=0.999$, $P(X=+\mid K=-)=0.002$):
  - $P(K=+ \mid \mathbf{x}) \propto 0.000228 \times 0.999 \approx \mathbf{0.00023}$
  - $P(K=- \mid \mathbf{x}) \propto 0.035964 \times 0.002 \approx \mathbf{0.000072}$
  - Vì $0.00023 > 0.000072$ ⇒ Đảo ngược kết luận thành **Ung thư phổi!**

---

## 3. Ước lượng Tham số — Pha Huấn luyện (Slides 18–40)

Cho tập dữ liệu huấn luyện gồm $N$ dòng; tách thành từng nhóm ứng với mỗi lớp $c_k$ (giả sử lớp $c_k$ có $N_k$ dòng, với $\sum_{k=1}^K N_k = N$).

### 3.1. Trường hợp 1: Biến rời rạc (Slides 19–22, 27–40) — 🔴 DẠNG RA THI 100%
1. **Ước lượng xác suất tiên nghiệm**:
   $$P(C = c_k) = \frac{\text{count}(C = c_k)}{N} = \frac{N_k}{N}$$
2. **Ước lượng xác suất điều kiện (tính Histogram từng cột $X_i$ trong nhóm $C = c_k$)**:
   $$P(X_i = v \mid C = c_k) = \frac{\text{count}(X_i = v \wedge C = c_k)}{N_k}$$

- **Ví dụ `Play Tennis` trên Slides 27–40** ($N = 14$: `Play = Yes` có $N_1 = 9$, `Play = No` có $N_2 = 5$):
  - $P(\text{Yes}) = 9/14$, $P(\text{No}) = 5/14$.
  - Trên cột `Outlook`:
    - Với `Yes` (9 dòng): `Overcast = 4/9`, `Rain = 3/9`, `Sunny = 2/9`.
    - Với `No` (5 dòng): `Overcast = 0/5 = 0.0`, `Rain = 2/5 = 0.4`, `Sunny = 3/5 = 0.6`.
  - Tương tự cho các cột `Temperature`, `Humidity`, `Wind`.

> [!WARNING]
> **Xử lý trường hợp tần suất bằng `0` (*Zero-frequency problem*) khi đi thi:**
> - Khi đề chỉ yêu cầu **"Học khái niệm X bằng Naive Bayes"** (lập bảng tham số), theo đúng Slide 35 của thầy Lê Thành Sách ta **tính trực tiếp bằng tần suất thô** (VD `0/5 = 0.0`).
> - Nếu đề có thêm câu **dự đoán 1 mẫu mới** mà mẫu đó gặp 1 ô bằng `0` (làm cả tích xác suất biến thành `0` bất kể các thuộc tính khác mạnh tới đâu!), ta áp dụng **Làm mịn Laplace (*Laplace smoothing*)** (có ghi chú rõ):
>   $$P(X_i = v \mid C = c_k) = \frac{\text{count}(X_i = v \wedge C = c_k) + 1}{N_k + |V_i|}$$
>   *(với $|V_i|$ là số giá trị phân biệt của thuộc tính $X_i$).*

### 3.2. Trường hợp 2: Biến liên tục — Gaussian Naïve Bayes (Slides 23–26)
Với mỗi lớp $c_k$ ($N_k$ dòng) và mỗi thuộc tính liên tục $X_d$, ta tính trung bình mẫu $\mu_{k,d}$ và phương sai mẫu $\sigma_{k,d}^2$:
$$\mu_{k,d} = \frac{1}{N_k} \sum_{i=1}^{N_k} x_d^{[i]}, \qquad \sigma_{k,d}^2 = \frac{1}{N_k - 1} \sum_{i=1}^{N_k} \bigl(x_d^{[i]} - \mu_{k,d}\bigr)^2$$
*(Lưu ý sửa lỗi in nhỏ trên Slide 26: công thức trên slide gõ thiếu số mũ `2` trên $\sigma_{k,d}$ ở vế trái — công thức đúng là phương sai $\sigma_{k,d}^2$, lấy căn bậc hai mới ra độ lệch chuẩn $\sigma_{k,d}$!)*

Khi dự đoán cho giá trị $x$ mới, thay vào hàm mật độ chuẩn Gaussian:
$$p(x;\, \mu_{k,d},\, \sigma_{k,d}) = \frac{1}{\sigma_{k,d}\sqrt{2\pi}} \exp\left\{-\frac{1}{2}\left(\frac{x - \mu_{k,d}}{\sigma_{k,d}}\right)^2\right\}$$

---

## 4. Giải mẫu chuẩn thi CO3061 (Trọn bộ 4 phần ăn 10/10 điểm)

> [!TIP]
> **Checklist 4 thứ PHẢI có khi đề hỏi *"Học khái niệm X bằng giải thuật Naive Bayes"*:**
> 1. **Sơ đồ cấu trúc mạng Naïve Bayes** (nút lớp `C` ở gốc → mũi tên ra tất cả thuộc tính).
> 2. **Bảng xác suất tiên nghiệm $P(C)$** *(kiểm tra kỹ bẫy đảo nhãn / gom lớp!)*.
> 3. **Đầy đủ các bảng xác suất điều kiện $P(X_i \mid C)$** cho từng thuộc tính (tổng mỗi lớp = 1!).
> 4. **Công thức phân loại mẫu mới**: $\hat{c} = \arg\max_C P(C)\prod P(X_i \mid C)$.

### Bài mẫu 1 — Câu 2b Đề HK252 (*Học khái niệm `Project Success` — 8 mẫu*)
Dữ liệu: `Budget` (`B`), `Deadline` (`D`), `Team Experience` (`E`) → `Project Success` (`C`: 5 `Yes`, 3 `No`).

1. **Cấu trúc mạng**: `C → B`, `C → D`, `C → E`.
2. **Xác suất tiên nghiệm $P(C)$**:
   - $P(C = \text{Yes}) = \mathbf{5/8} = 0.625$, $\quad P(C = \text{No}) = \mathbf{3/8} = 0.375$.
3. **Các bảng xác suất có điều kiện**:

| Thuộc tính | Giá trị | $P(X_i \mid C = \text{Yes})$ *(trên 5 mẫu)* | $P(X_i \mid C = \text{No})$ *(trên 3 mẫu)* |
| :--- | :--- | :---: | :---: |
| **`Budget (B)`** | `High` | `3/5 = 0.6` | `0/3 = 0.0` |
| | `Medium` | `1/5 = 0.2` | `1/3 ≈ 0.333` |
| | `Low` | `1/5 = 0.2` | `2/3 ≈ 0.667` |
| **`Deadline (D)`** | `Flexible` | `3/5 = 0.6` | `1/3 ≈ 0.333` |
| | `Tight` | `2/5 = 0.4` | `2/3 ≈ 0.667` |
| **`Team Exp (E)`** | `High` | `2/5 = 0.4` | `0/3 = 0.0` |
| | `Medium` | `2/5 = 0.4` | `1/3 ≈ 0.333` |
| | `Low` | `1/5 = 0.2` | `2/3 ≈ 0.667` |

4. **Quy tắc phân loại mẫu mới $(b, d, e)$**:
   $$\hat{c} = \arg\max_{c \in \{\text{Yes}, \text{No}\}} \Bigl[ P(C = c)\cdot P(B = b \mid C = c)\cdot P(D = d \mid C = c)\cdot P(E = e \mid C = c) \Bigr]$$

---

### Bài mẫu 2 — Câu 6a Đề HK251 (*Chống BẪY ĐẢO NHÃN: Học khái niệm **`Game không hay`***)
- Bảng có cột `Game hay` (3 `yes`, 2 `no`), nhưng đề hỏi học khái niệm **`Game không hay` (`C`)** ⇒ quy đổi rõ:
  - `C = Yes` (*Game không hay*): gồm mẫu `#2, #4` → **$P(C = \text{Yes}) = 2/5 = 0.4$**.
  - `C = No` (*Không phải game không hay*, tức game hay): gồm mẫu `#1, #3, #5` → **$P(C = \text{No}) = 3/5 = 0.6$**.
- **Bảng xác suất điều kiện**:

| Thuộc tính | Giá trị | $P(X_i \mid \text{Game không hay = Yes})$ *(2 mẫu: #2, #4)* | $P(X_i \mid \text{Game không hay = No})$ *(3 mẫu: #1, #3, #5)* |
| :--- | :--- | :---: | :---: |
| **Góc nhìn** | `FPS` | `2/2 = 1.0` | `3/3 = 1.0` |
| **Đồ họa đẹp** | `yes` / `no` | `0/2 = 0.0` / `2/2 = 1.0` | `3/3 = 1.0` / `0/3 = 0.0` |
| **Có chế độ online** | `yes` / `no` | `1/2 = 0.5` / `1/2 = 0.5` | `1/3 ≈ 0.333` / `2/3 ≈ 0.667` |
| **Có chế độ PvP** | `yes` / `no` | `1/2 = 0.5` / `1/2 = 0.5` | `2/3 ≈ 0.667` / `1/3 ≈ 0.333` |

- *(Chú ý: Luôn kiểm tra tổng xác suất của từng thuộc tính trên MỖI cột lớp phải đúng bằng `1.0`!)*
