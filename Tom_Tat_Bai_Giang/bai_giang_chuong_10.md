# Bài Giảng Tóm Tắt Chi Tiết: Chương 10 — Học Máy & Cây Quyết Định (Machine Learning & Decision Trees)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_10_ML.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_10_ML.pdf) (69 trang — giáo trình gốc: *Machine Learning*, Chương 2 & Chương 3, Tom Mitchell).
>
> **Cảnh báo mức độ quan trọng khi thi**: Phần **Cây Quyết Định (Decision Tree — ID3)** xuất hiện ở **8/8 đề thi cuối kỳ (100%!)**, luôn đi kèm với Naïve Bayes (~2 điểm). Tài liệu bao quát trọn vẹn từ **Học khái niệm (Find-S, Candidate-Elimination, Inductive Bias)** đến **Cây quyết định (Entropy, Gain, Overfitting)**, kèm **2 bài giải mẫu chuẩn đề thi thật HK251 & HK252** (đã kiểm chứng 100% số liệu bằng Python).

---

## Bức tranh tổng thể Chương 10

Ở các chương 6–9, con người phải tự tay lập trình sẵn các luật logic hoặc bảng xác suất vào máy tính. Sang **Chương 10 (Machine Learning)**, ta để máy tính **tự học quy luật (giả thuyết — *hypothesis*) từ dữ liệu kinh nghiệm** để dự đoán cho các trường hợp mới chưa từng gặp!

Chương gồm 4 phần chính:
1. **Tổng quan Học Máy (Slides 2–13)**: Định nghĩa `(T, P, E)`, Học có giám sát vs. Không giám sát.
2. **Học Khái niệm (*Concept Learning* — Slides 14–42)**: Không gian giả thuyết, thuật toán **Find-S**, **List-then-Eliminate**, Không gian phiên bản (*Version Space*) và **Candidate-Elimination**.
3. **Thiên kiến Quy nạp (*Inductive Bias* — Slides 43–50)**: Tại sao máy *bắt buộc* phải có thiên kiến mới phân loại được mẫu mới?
4. **Cây Quyết Định (*Decision Trees — ID3*, Slides 51–69 — 🔴 TRỌNG TÂM RA THI 100%)**: Công thức **Entropy**, **Information Gain**, *Preference Bias* vs. *Restriction Bias*, và hiện tượng **Quá khớp (*Overfitting*)**.

---

## 1. Tổng quan về Học Máy (Slides 2–13)

### 1.1. Hai định nghĩa kinh điển (Slides 3–7)
- **Arthur Samuel (1959)**: *"Lĩnh vực nghiên cứu giúp máy tính có khả năng tự học mà không cần được lập trình tường minh."*
- **Tom Mitchell (1997)** — Định nghĩa toán học chuẩn qua bộ ba **`(T, P, E)`**:
  > *"Một chương trình máy tính được gọi là học từ **kinh nghiệm `E`** đối với lớp **nhiệm vụ `T`** và **độ đo hiệu năng `P`**, nếu hiệu năng của nó trên các nhiệm vụ `T` (đo bằng `P`) được **cải thiện** theo kinh nghiệm `E`."*

| Bài toán (Slides 6–7) | Nhiệm vụ **`T`** (*Task*) | Độ đo **`P`** (*Performance*) | Kinh nghiệm **`E`** (*Experience*) |
| :--- | :--- | :--- | :--- |
| **Chơi cờ vua** | Chơi các ván cờ vua | Tỷ lệ ván thắng trước các đối thủ | Chơi các ván tập tự đấu với chính mình |
| **Nhận dạng chữ viết tay** | Nhận dạng và phân loại từ viết tay | Tỷ lệ từ được phân loại đúng | Tập các từ viết tay đã được gán nhãn đúng |

### 1.2. Quy trình Học Máy & Phân loại (Slides 9–13)
- **Quy trình 3 pha (Slide 9)**: `Training Data` → **Training** *(tạo ra Hypothesis)* → `Testing Data` → **Testing** *(đánh giá)* → `Real Data` → **Applying** *(áp dụng thực tế)*.
- **Bản chất (Slide 12)**: Học là một quá trình **khái quát hóa / quy nạp (*generalization / induction*)** liên tục từ các ví dụ cụ thể.
- **Hai nhánh chính (Slide 13)**:
  - **Học có giám sát (*Supervised learning*)**: Học từ dữ liệu **có gán nhãn (*labelled examples*)** — đã biết sẵn đầu ra mong muốn (như các bài toán phân loại trong chương này).
  - **Học không giám sát (*Unsupervised learning*)**: Học từ dữ liệu **không gán nhãn (*unlabelled examples*)** — chưa biết đầu ra mong muốn (như gom cụm).

---

## 2. Học Khái niệm: Find-S & Candidate-Elimination (Concept Learning — Slides 14–42)

### 2.1. Mô hình hóa & Không gian giả thuyết (Slides 14–21)
- **Học khái niệm (*Concept Learning*)**: Suy ra một hàm nhị phân $c: X \to \{0, 1\}$ từ các ví dụ huấn luyện (VD bài toán **`EnjoySport`**: 6 thuộc tính `<Sky, AirTemp, Humidity, Wind, Water, Forecast>` → `Yes / No`).
- **3 khái niệm đánh giá giả thuyết $h$ (Slide 16)**:
  - *Thỏa mãn (**Satisfaction**)*: $h(x) = 1 \iff x$ thỏa mọi ràng buộc của $h$.
  - *Nhất quán (**Consistency**)*: $h(x) = c(x)$ với mọi mẫu $x$ trong **tập huấn luyện**.
  - *Đúng đắn (**Correctness**)*: $h(x) = c(x)$ với mọi mẫu $x$ trong **toàn bộ không gian $X$**.
- **Biểu diễn giả thuyết (Slide 18)**: Một bộ ràng buộc `<a1, a2, ..., a6>`, trong đó mỗi vị trí nhận 1 trong 3 dạng:
  - **`?`**: Chấp nhận **mọi giá trị** *(tổng quát nhất)*.
  - **Một giá trị cụ thể** (VD: `Sunny`, `Warm`).
  - **`∅`**: **Không chấp nhận giá trị nào** *(cụ thể nhất)*.
- **Thứ tự tổng quát – cụ thể (*General-to-specific ordering* — Slide 19)**:
  $$h_j \ge_g h_k \iff \forall x \in X:\; h_k(x) = 1 \implies h_j(x) = 1$$
  *(Đọc: "$h_j$ tổng quát hơn hoặc bằng $h_k$" — mọi mẫu mà $h_k$ nhận là `Yes` thì $h_j$ cũng nhận là `Yes`. Ví dụ: `h2 = <Sunny, ?, ?, ?, ?, ?>` tổng quát hơn `h1 = <Sunny, ?, ?, Strong, ?, ?>` và `h3 = <Sunny, ?, ?, ?, Cool, ?>`, còn `h1` và `h3` không so sánh được với nhau → tạo thành một **dàn thứ tự bộ phận / Lattice**.)*

#### Kích thước không gian của bài toán `EnjoySport` (Slides 30, 43)
Với 6 thuộc tính có số giá trị lần lượt là `3, 2, 2, 2, 2, 2`:
- **Không gian mẫu**: $|X| = 3 \times 2 \times 2 \times 2 \times 2 \times 2 = \mathbf{96}$ mẫu.
- **Không gian khái niệm** *(mọi tập con của $X$)*: $|C| = 2^{|X|} = \mathbf{2^{96}}$.
- **Không gian giả thuyết ngữ nghĩa** *(mọi giả thuyết có ít nhất một `∅` đều là tập rỗng nên chỉ tính là `+1`; mỗi vị trí thêm dấu `?`)*:
  $$|H| = (4 \times 3 \times 3 \times 3 \times 3 \times 3) + 1 = \mathbf{973} \ll 2^{96}$$

---

### 2.2. Thuật toán Find-S (Slides 22–31)

**Thuật toán (Slide 23):**
1. Khởi tạo $h$ là giả thuyết **cụ thể nhất**: $h = \langle \emptyset, \emptyset, \emptyset, \emptyset, \emptyset, \emptyset \rangle$.
2. Với **mỗi mẫu huấn luyện DƯƠNG** *(bỏ qua hoàn toàn mẫu âm!)*:
   - Với mỗi thuộc tính $a_i$ trong $h$: nếu $a_i$ chưa khớp giá trị $x_i$ của mẫu:
     - Nếu $a_i = \emptyset \implies$ thay $a_i = x_i$.
     - Nếu $a_i \ne x_i \implies$ thay $a_i = \text{?}$.
3. Trả về $h$.

**Chạy tay trên 4 mẫu `EnjoySport` (Slides 22, 24):**
- Khởi tạo: $h_0 = \langle \emptyset, \emptyset, \emptyset, \emptyset, \emptyset, \emptyset \rangle$
- Mẫu 1 (`Sunny, Warm, Normal, Strong, Warm, Same` → **Yes**): $h_1 = \langle \text{Sunny, Warm, Normal, Strong, Warm, Same} \rangle$
- Mẫu 2 (`Sunny, Warm, High, Strong, Warm, Same` → **Yes**): $h_2 = \langle \text{Sunny, Warm, ?, Strong, Warm, Same} \rangle$
- Mẫu 3 (`Rainy, Cold, High, Strong, Warm, Change` → **No**): **Bỏ qua!** $h_3 = h_2$
- Mẫu 4 (`Sunny, Warm, High, Strong, Cool, Change` → **Yes**): **$h_4 = \langle \text{Sunny, Warm, ?, Strong, ?, ?} \rangle$**
- **Dự đoán (Slide 24)**: Mẫu 5 (`Rainy,...`) → `No`; Mẫu 6 (`Sunny, Warm, Normal, Strong,...`) → `Yes`; Mẫu 7 (`Sunny, Warm, Low, Strong,...`) → `Yes`.

**4 hạn chế lớn của Find-S (Slides 27–31):**
1. Không biết thuật toán đã hội tụ về đúng khái niệm đích chưa (vì có thể có nhiều giả thuyết khác cũng nhất quán với dữ liệu).
2. Tại sao lại thiên vị chọn giả thuyết *cụ thể nhất*?
3. Không xử lý được nếu có nhiều giả thuyết cụ thể cực đại khác nhau.
4. **Rất nhạy cảm với nhiễu / dữ liệu gán nhãn sai** (và vì bỏ qua mẫu âm nên thậm chí không phát hiện ra dữ liệu mâu thuẫn như ở Slide 28 khi mẫu 5 là `No` nhưng khớp $h$!).

---

### 2.3. Không gian Phiên bản (*Version Space*) & Thuật toán Candidate-Elimination (Slides 32–42)

- **Không gian phiên bản (*Version Space* — Slide 32)**: Tập hợp **TẤT CẢ** các giả thuyết trong $H$ nhất quán với dữ liệu huấn luyện $D$.
- **List-then-Eliminate (Slides 32–33)**: Liệt kê hết mọi $h \in H$ rồi duyệt từng mẫu loại bỏ những $h$ sai → *nhược điểm*: phải vét cạn toàn bộ $H$ nên không thực tế.
- **Biểu diễn nén Version Space bằng 2 biên $\langle G, S \rangle$ (Slides 34–35)**:
  - **$G$ (*Generic boundary*)**: Tập các giả thuyết **tổng quát nhất** nhất quán với $D$.
  - **$S$ (*Specific boundary*)**: Tập các giả thuyết **cụ thể nhất** nhất quán với $D$.
  - Mọi giả thuyết trong Version Space đều kẹp giữa $G$ và $S$: $\text{VS} = \{h \in H \mid \exists g \in G,\, \exists s \in S:\; g \ge_g h \ge_g s\}$.

#### Thuật toán Candidate-Elimination (Slides 38–40)
- Khởi tạo: $S_0 = \{\langle \emptyset, \dots, \emptyset \rangle\}$, $G_0 = \{\langle ?, \dots, ? \rangle\}$.
- **Gặp mẫu DƯƠNG $d$** *(thu hẹp $G$, mở rộng $S$)*:
  1. Xóa khỏi $G$ mọi giả thuyết không khớp $d$.
  2. Với mỗi $s \in S$ không khớp $d$: xóa $s$, thêm vào $S$ mọi **tổng quát hóa tối thiểu** $h$ của $s$ sao cho $h$ khớp $d$ và có ít nhất 1 $g \in G$ tổng quát hơn $h$; xóa khỏi $S$ mọi giả thuyết tổng quát hơn một giả thuyết khác trong $S$.
- **Gặp mẫu ÂM $d$** *(thu hẹp $S$, chuyên biệt hóa $G$)*:
  1. Xóa khỏi $S$ mọi giả thuyết khớp nhầm $d$.
  2. Với mỗi $g \in G$ khớp nhầm $d$: xóa $g$, thêm vào $G$ mọi **chuyên biệt hóa tối thiểu** $h$ của $g$ sao cho $h$ không khớp $d$ và có ít nhất 1 $s \in S$ cụ thể hơn $h$; xóa khỏi $G$ mọi giả thuyết cụ thể hơn một giả thuyết khác trong $G$.

**Kết quả trên 4 mẫu `EnjoySport` (Slides 36–37, 42):**
- $S_4 = \{\langle \text{Sunny, Warm, ?, Strong, ?, ?} \rangle\}$
- $G_4 = \{\langle \text{Sunny, ?, ?, ?, ?, ?} \rangle,\; \langle \text{?, Warm, ?, ?, ?, ?} \rangle\}$
- Cả **Version Space** gồm đúng **6 giả thuyết** (1 ở $S_4$, 2 ở $G_4$, và 3 giả thuyết trung gian: `<Sunny, ?, ?, Strong, ?, ?>`, `<Sunny, Warm, ?, ?, ?, ?>`, `<?, Warm, ?, Strong, ?, ?>`).
- **Phân loại mẫu mới bằng luật đa số (*Majority rule* — Slide 42)**: Với mẫu 5 `<Rainy, Warm, High, Strong, Cool, Same>`, có **2 giả thuyết bỏ phiếu `+`** (`<?, Warm, ?, Strong, ?, ?>` và `<?, Warm, ?, ?, ?, ?>`) và **4 giả thuyết bỏ phiếu `−`** ⇒ phân loại là **`No`**!

---

## 3. Thiên kiến Quy nạp (Inductive Bias — Slides 43–50)

- **Nếu dùng không gian giả thuyết "không thiên kiến" $H'$** (chứa đủ mọi $2^{96}$ khái niệm bằng công thức tuyển/hội mệnh đề — Slides 45–46):
  - Sau khi học mẫu dương $\{x_1, x_2, x_3\}$ và mẫu âm $\{x_4, x_5\}$: biên cụ thể nhất chỉ ghi nhớ vẹt $S = \{x_1 \vee x_2 \vee x_3\}$, biên tổng quát nhất là $G = \{\neg x_4 \wedge \neg x_5\}$.
  - Với **BẤT KỲ mẫu mới $x_6$ nào chưa từng thấy**, đúng **một nửa** Version Space dự đoán `Yes` và **một nửa** dự đoán `No` ⇒ **HOÀN TOÀN KHÔNG PHÂN LOẠI ĐƯỢC!**
- **Định lý cốt lõi (Slide 49)**:
  > *"Một bộ học không đưa ra bất kỳ giả định tiên nghiệm (thiên kiến quy nạp) nào về bản chất khái niệm đích thì **không thể phân loại được bất kỳ mẫu mới nào** chưa từng thấy!"*
  *(Minh họa trực quan ở Slide 47 `EasyTicket` — cần thiên kiến phân biệt ngày thường vs cuối tuần; và Slide 48 `Buy` — nếu không giả định `Quality` hay `Price` quan trọng hơn thì chịu thua mẫu `<Good, High>`!)*

---

## 4. Cây Quyết Định — Decision Trees & Thuật toán ID3 (Slides 51–69) 🔴 TRỌNG TÂM 100% RA THI

### 4.1. Biểu diễn & Sức mạnh của Cây Quyết Định (Slides 51–55)
- Mỗi **nút trong** kiểm tra **1 thuộc tính**, mỗi **nhánh** ứng với **1 giá trị** của thuộc tính đó, mỗi **nút lá** mang **1 nhãn phân loại (`Yes / No`)**.
- **Quan hệ với biểu thức Logic (Slide 53)**: Mỗi đường đi từ gốc đến lá `Yes` là một **phép hội ($\wedge$)**, và cả cây là **phép tuyển ($\vee$)** của tất cả các đường đi tới lá `Yes`!
  - VD Slide 53: `(Sky = Sunny) ∨ (Sky = Cloudy ∧ AirTemp = Warm)`
  - *(Đây là lý do **Cây quyết định biểu diễn được phép TUYỂN**, vượt trội hơn hẳn Find-S vốn chỉ biểu diễn được 1 phép hội duy nhất — nhớ câu 5b đề `040619`!)*

### 4.2. Hai công thức "vàng" của Thuật toán ID3 (Slides 57–59)

1. **Entropy — Độ hỗn tạp (*Impurity measure*) của tập mẫu $S$**:
   - Trường hợp tổng quát ($c$ lớp):
     $$\text{Entropy}(S) = -\sum_{i=1}^{c} p_i \log_2 p_i$$
   - Trường hợp nhị phân ($+$ và $-$):
     $$\text{Entropy}(S) = -p_+ \log_2 p_+ - p_- \log_2 p_-$$
   - *Quy ước & đặc tính*: $0 \log_2 0 = 0$; nếu $S$ **thuần 1 lớp** ($p_+ = 1$ hoặc $p_- = 1$) $\implies \text{Entropy}(S) = \mathbf{0}$; nếu $S$ **chia đều 50/50** ($p_+ = p_- = 0.5$) $\implies \text{Entropy}(S) = \mathbf{1}$ (đạt cực đại).

2. **Information Gain — Độ lợi thông tin khi chọn thuộc tính $A$ để chia tập $S$**:
   $$\text{Gain}(S, A) = \text{Entropy}(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} \text{Entropy}(S_v)$$
   - Trong đó $S_v = \{x \in S \mid A(x) = v\}$ là tập con các mẫu có giá trị thuộc tính $A$ bằng $v$.
   - **Quy tắc chọn nút của ID3**: Tại mỗi bước, chọn thuộc tính $A^*$ có **$\text{Gain}(S, A^*)$ LỚN NHẤT** làm nút phân nhánh, rồi lặp đệ quy trên từng nhánh chưa thuần cho đến khi mọi nhánh đều là nút lá thuần!

#### Bảng tra nhanh giá trị Entropy hay gặp khi đi thi *(bấm máy tính $\log_2 x = \frac{\ln x}{\ln 2}$)*

| Tỷ lệ `(+, −)` trong tập con | Giá trị `Entropy` | Tỷ lệ `(+, −)` trong tập con | Giá trị `Entropy` |
| :---: | :---: | :---: | :---: |
| Thuần `(k, 0)` hoặc `(0, k)` | **`0.000`** | `(3, 2)` hoặc `(2, 3)` *(n = 5)* | **`0.971`** |
| Cân bằng `(k, k)` | **`1.000`** | `(4, 1)` hoặc `(1, 4)` *(n = 5)* | **`0.722`** |
| `(2, 1)` hoặc `(1, 2)` *(n = 3, 6)* | **`0.918`** | `(5, 3)` hoặc `(3, 5)` *(n = 8)* | **`0.954`** |
| `(3, 1)` hoặc `(1, 3)` *(n = 4, 8)* | **`0.811`** | `(5, 2)` hoặc `(2, 5)` *(n = 7)* | **`0.863`** |

### 4.3. Ví dụ trên Slides 60–62 (`EnjoySport` 6 mẫu: 4 Yes, 2 No)
- $\text{Entropy}(S) = -\frac{4}{6}\log_2\frac{4}{6} - \frac{2}{6}\log_2\frac{2}{6} \approx 0.389 + 0.528 = \mathbf{0.918}$ *(slide làm tròn `0.917`)*.
- **Thuộc tính `Sky`** (`Sunny`: 3+, 0−; `Rainy`: 0+, 1−; `Cloudy`: 1+, 1−):
  $$\text{Gain}(S, \text{Sky}) = 0.918 - \left[\frac{3}{6}(0) + \frac{1}{6}(0) + \frac{2}{6}(1)\right] = 0.918 - 0.333 = \mathbf{0.585}$$
- **Thuộc tính `Water`** (`Warm`: 2+, 1−; `Cool`: 2+, 1−):
  $$\text{Gain}(S, \text{Water}) = 0.918 - \left[\frac{3}{6}(0.918) + \frac{3}{6}(0.918)\right] = \mathbf{0}$$
- Chia tiếp nhánh `S_Cloudy` (1+, 1−, $\text{Entropy} = 1$): `Gain(S_Cloudy, AirTemp) = 1` (`Warm → Yes`, `Cold → No`), còn `Gain(S_Cloudy, Humidity) = 0`.
- *(Lưu ý kỹ: Slides 60–62 minh họa chọn `Sky` trước để cho thấy cây 2 tầng; thực tế nếu tính hết cả 6 cột ở tầng gốc thì `AirTemp` chia sạch `4 Warm → Yes` và `2 Cold → No` nên `Gain(S, AirTemp) = 0.918` cao nhất!)*

### 4.4. Thiên kiến Quy nạp của Cây Quyết Định & Quá khớp (*Overfitting* — Slides 63–68)

#### So sánh Thiên kiến Quy nạp (Slides 63–65 — cực hay hỏi lý thuyết!)
| Thuật toán | Không gian giả thuyết $H$ | Cách tìm kiếm | Loại Thiên kiến (*Inductive Bias*) |
| :--- | :--- | :--- | :--- |
| **Decision Tree (ID3)** | **Đầy đủ (*complete*)** *(biểu diễn được mọi hàm rời rạc!)* | Tìm kiếm **không đầy đủ** (tham lam theo Gain, ưu tiên cây ngắn hơn — *Occam's Razor*) | **Preference bias** *(Thiên kiến ưu tiên / tìm kiếm)* |
| **Candidate-Elimination** | **Không đầy đủ (*incomplete*)** *(chỉ biểu diễn được phép hội)* | Tìm kiếm **đầy đủ** (giữ toàn bộ các giả thuyết nhất quán) | **Restriction bias** *(Thiên kiến giới hạn / ngôn ngữ)* |

#### Hiện tượng Quá khớp (*Overfitting* — Slides 66–68)
- **Định nghĩa (Slide 66)**: Giả thuyết $h \in H$ bị gọi là **quá khớp (*overfit*)** dữ liệu huấn luyện nếu tồn tại một giả thuyết $h' \in H$ sao cho:
  - Trên **tập huấn luyện**: $\text{error}_{\text{train}}(h) < \text{error}_{\text{train}}(h')$ *(h làm tốt hơn h' trên tập train)*, **NHƯNG**
  - Trên **toàn bộ phân bố / tập kiểm tra**: $\text{error}_{\text{test}}(h) > \text{error}_{\text{test}}(h')$ *(h lại làm tệ hơn h' ngoài thực tế!)*.
- **2 nguyên nhân chính (Slide 67)**:
  1. Dữ liệu huấn luyện bị **nhiễu (*noise*)**.
  2. Số lượng mẫu huấn luyện **quá ít**, không đủ đại diện cho khái niệm đích.
- **Đồ thị nhận diện (Slide 68)**: Theo thời gian học / độ sâu cây, đường lỗi trên **tập huấn luyện** giảm đều về 0, nhưng đường lỗi trên **tập kiểm tra** giảm đến một điểm tối ưu ($h'$) rồi **bắt đầu tăng vọt ngược trở lại** ($h$ — vùng Overfitting!).

- **Bài tập về nhà (Slides 50, 69)**: Exercises `2.1–2.5` (Chương 2) và `3.1–3.4` (Chương 3), sách *Machine Learning* (Tom Mitchell).

---

## 5. Giải mẫu 2 câu Decision Tree (ID3) chuẩn thi CO3061 (đã kiểm chứng bằng Python!)

### Bài mẫu 1 — Dạng đầy đủ nhiều tầng *(Câu 2a Đề HK252: Học khái niệm `Project Success` — 8 mẫu)*

| Sample | Budget | Deadline | Team Experience | **Project Success** |
| :-: | :-: | :-: | :-: | :-: |
| 1 | High | Flexible | High | **Yes** |
| 2 | High | Tight | Medium | **Yes** |
| 3 | Low | Tight | Low | **No** |
| 4 | Medium | Flexible | Low | **No** |
| 5 | Medium | Tight | High | **Yes** |
| 6 | Low | Flexible | Medium | **Yes** |
| 7 | Low | Tight | Medium | **No** |
| 8 | High | Flexible | Low | **Yes** |

**Bước 1 — Chọn nút gốc** ($S$ gồm 5 `Yes`, 3 `No`):
- $\text{Entropy}(S) = -\frac{5}{8}\log_2\frac{5}{8} - \frac{3}{8}\log_2\frac{3}{8} \approx \mathbf{0.954}$
- **`Budget`** (`High`: 3+, 0−; `Medium`: 1+, 1−; `Low`: 1+, 2−):
  $$\text{Gain}(S, \text{Budget}) = 0.954 - \left[\frac{3}{8}(0) + \frac{2}{8}(1) + \frac{3}{8}(0.918)\right] = 0.954 - 0.594 = \mathbf{0.360}$$
- **`Deadline`** (`Flexible`: 3+, 1−; `Tight`: 2+, 2−):
  $$\text{Gain}(S, \text{Deadline}) = 0.954 - \left[\frac{4}{8}(0.811) + \frac{4}{8}(1)\right] = 0.954 - 0.906 = \mathbf{0.049}$$
- **`Team Experience`** (`High`: 2+, 0−; `Medium`: 2+, 1−; `Low`: 1+, 2−):
  $$\text{Gain}(S, \text{TeamExp}) = 0.954 - \left[\frac{2}{8}(0) + \frac{3}{8}(0.918) + \frac{3}{8}(0.918)\right] = 0.954 - 0.689 = \mathbf{0.266}$$
⇒ Chọn **`Budget`** làm nút gốc (`Gain = 0.360` lớn nhất)!

**Bước 2 — Chia tiếp các nhánh chưa thuần**:
- Nhánh `Budget = High` (`#1, #2, #8`: 3+, 0−) ⇒ Nút lá **`Yes`**.
- Nhánh `Budget = Medium` (`#4, #5`: 1+, 1−; $\text{Entropy} = 1.000$):
  - $\text{Gain}(S_{\text{Medium}}, \text{Deadline}) = 1 - 0 = \mathbf{1.000}$; $\text{Gain}(S_{\text{Medium}}, \text{TeamExp}) = 1 - 0 = \mathbf{1.000}$.
  - Chọn **`Deadline`**: `Flexible → No`, `Tight → Yes` *(hoặc chọn `Team Experience`: `Low → No`, `High → Yes`)*.
- Nhánh `Budget = Low` (`#3, #6, #7`: 1+, 2−; $\text{Entropy} = 0.918$):
  - $\text{Gain}(S_{\text{Low}}, \text{Deadline}) = 0.918 - [\frac{1}{3}(0) + \frac{2}{3}(0)] = \mathbf{0.918}$
  - $\text{Gain}(S_{\text{Low}}, \text{TeamExp}) = 0.918 - [\frac{1}{3}(0) + \frac{2}{3}(1)] = \mathbf{0.252}$
  - Chọn **`Deadline`**: `Flexible → Yes`, `Tight → No`.

**Cây quyết định kết quả:**
```text
                    [ Budget ]
             /          |           \
          High        Medium        Low
          /             |             \
       (Yes)       [ Deadline ]   [ Deadline ]
                    /       \      /        \
               Flexible    Tight Flexible  Tight
                 /           \      /         \
               (No)         (Yes) (Yes)       (No)
```

---

### Bài mẫu 2 — Dạng chống BẪY ĐẢO NHÃN *(Câu 6b Đề HK251: Học khái niệm **`Game không hay`**)*
- **Đề cho bảng 5 mẫu** với cột cuối tên là **`Game hay`**: `#1(yes), #2(no), #3(yes), #4(no), #5(yes)`, nhưng yêu cầu học khái niệm **`Game không hay`**!
- **Bước chống bẫy bắt buộc**: Thêm ngay cột quy đổi **`Game không hay`** (đảo ngược nhãn!):
  - `#1: No` (`Đồ họa đẹp = yes`), `#2: Yes` (`Đồ họa đẹp = no`), `#3: No` (`yes`), `#4: Yes` (`no`), `#5: No` (`yes`) ⇒ có **2 `Yes`**, **3 `No`** ($\text{Entropy}(S) = 0.971$).
- **Tính Gain**:
  - `Gain(S, Góc nhìn) = 0.000` *(mọi dòng đều FPS)*
  - `Gain(S, Đồ họa đẹp) = 0.971 - 0 = 0.971` *(tách thuần 100%!)*
  - `Gain(S, Online) = 0.020`, `Gain(S, PvP) = 0.020`
- **Cây quyết định cho khái niệm `Game không hay`**:
  - `Đồ họa đẹp = yes` → **`No`** *(không phải game không hay)*
  - `Đồ họa đẹp = no` → **`Yes`** *(là game không hay)*!
  *(Nếu quên đảo nhãn mà viết ngược `yes → Yes`, `no → No` là mất oan điểm ngay!)*
