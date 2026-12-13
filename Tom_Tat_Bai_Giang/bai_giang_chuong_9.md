# Bài Giảng Tóm Tắt Chi Tiết: Chương 9 — Biểu Diễn & Suy Diễn Tri Thức Bất Định (Uncertain KR&R)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_9_Bayes_fuzzy.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_9_Bayes_fuzzy.pdf) (70 trang — *Uncertain Knowledge Representation & Reasoning*, môn Nhập môn Trí tuệ Nhân tạo CO3061, CSE HCMUT).
>
> **Cảnh báo mức độ quan trọng khi thi**: Phần **Mạng Bayes (Bayesian Networks)** xuất hiện ở **8/8 đề thi cuối kỳ (100%!)** và luôn chiếm ~2 điểm. Tài liệu đã giải chi tiết toàn bộ 3 câu hỏi mở trên Slide 25, giải thích trọn vẹn ví dụ kiểm tra độc lập có điều kiện trên Slide 32, giải bài toán cộng/nhân số mờ Slide 57, và bổ sung **2 bài giải mẫu Mạng Bayes từ đề thi thật HK251 & HK252**!

---

## Bức tranh tổng thể Chương 9

Ở Chương 7 & 8, Logic cổ điển chỉ có 2 giá trị tuyệt đối `Đúng / Sai`. Nhưng thế giới thực đầy rẫy **sự không chắc chắn (*uncertainty*)** và **sự mơ hồ (*vagueness / imprecision*)**. Chương 9 xử lý hai bài toán đó bằng **3 phần lớn**:

1. **Lý thuyết Xác suất (Probability — Slides 3–16)**: Tại sao FOL thất bại trong môi trường bất định, các tiên đề xác suất, Định lý Bayes và độc lập có điều kiện.
2. **Mạng Bayes (Bayesian Networks — Slides 17–32 — 🔴 TRỌNG TÂM RA THI 100%)**: Cú pháp (DAG + CPT), Ngữ nghĩa (Chain Rule), 4 kiểu suy diễn xác suất, và 3 quy tắc kiểm tra độc lập có điều kiện (*d-separation*).
3. **Tập mờ & Logic mờ (Fuzzy Sets & Fuzzy Logic — Slides 33–70)**: Hàm thuộc, $\alpha$-cut, phép toán tập mờ, số mờ & phép toán khoảng, quy trình Bộ điều khiển mờ & 3 công thức giải mờ (*Defuzzification*).

---

## 1. Xác suất & Định lý Bayes (Probability — Slides 3–16)

### 1.1. Tại sao Logic Vị từ (FOL) thất bại trong thế giới thực? (Slide 3)
Ba nguyên nhân kinh điển (hay hỏi lý thuyết):
1. **Sự lười biếng (*Laziness*)**: Quá tốn công để liệt kê đầy đủ mọi luật và ngoại lệ (VD: mọi nguyên nhân có thể gây đau răng), và nếu liệt kê đủ thì hệ luật khổng lồ đến mức không thể dùng nổi.
2. **Thiếu tri thức lý thuyết (*Theoretical ignorance*)**: Chưa có một lý thuyết khoa học hoàn chỉnh nào cho miền bài toán (như y khoa).
3. **Thiếu tri thức thực tiễn (*Practical ignorance*)**: Ngay cả khi biết hết luật, ta cũng không thể chạy đủ mọi xét nghiệm cần thiết cho một bệnh nhân cụ thể.

### 1.2. Bản chất xác suất & Lý thuyết quyết định (Slide 4)
- **Xác suất (*Probability*)** = **mức độ tin cậy (*degree of belief*)**.
- 3 trường phái xác định xác suất:
  - *Frequentist* (Tần suất): từ thực nghiệm và thống kê.
  - *Objectivist* (Khách quan): thuộc tính thực của tự nhiên (VD: đồng xu cân đối).
  - *Subjectivist* (Chủ quan): mức độ niềm tin của tác tử.
- **Lý thuyết quyết định (*Decision Theory*)** = **Lý thuyết Xác suất (*Probability Theory*) + Lý thuyết Độ hữu ích (*Utility Theory*)**.

### 1.3. Các công thức xác suất cốt lõi (Slides 5–13)

| Khái niệm | Công thức & Ý nghĩa | Ví dụ trên slide |
| :--- | :--- | :--- |
| **Xác suất tiên nghiệm (*Prior*)** | Xác suất khi **chưa có thêm bằng chứng** nào. | `P(Dice = 2) = 1/6`; phân bố `P(Dice) = <1/6, ..., 1/6>` |
| **Xác suất có điều kiện (*Conditional*)** | $P(A \mid B) = \dfrac{P(A \wedge B)}{P(B)} \iff P(A \wedge B) = P(A \mid B)\cdot P(B)$ | `P(Dice = 2 | even) = 1/3`; `P(Dice = 2 | odd) = 0` |
| **3 Tiên đề & Tính chất dẫn xuất** | $0 \le P(A) \le 1$; $P(\text{true}) = 1, P(\text{false}) = 0$<br>$P(A \vee B) = P(A) + P(B) - P(A \wedge B)$<br>$P(\neg A) = 1 - P(A)$; nếu $\{A_i\}$ xung khắc & đầy đủ: $P(U) = \sum P(A_i) = 1$ | — |
| **Định lý Bayes (*Bayes' Theorem*)** | $P(H_i \mid E) = \dfrac{P(E \mid H_i) \cdot P(H_i)}{\sum_j P(E \mid H_j) \cdot P(H_j)}$ | **Slide 7** (*Cứng cổ `S` & Viêm màng não `M`*):<br>$P(S \mid M) = 0.5,\; P(M) = \frac{1}{50000},\; P(S) = \frac{1}{20}$<br>$\Rightarrow P(M \mid S) = \dfrac{0.5 \times 1/50000}{1/20} = \mathbf{\dfrac{1}{5000}}$ |
| **Độc lập (*Independence*)** | $P(A \wedge B) = P(A)\cdot P(B) \iff P(A \mid B) = P(A)$ | — |
| **Độc lập có điều kiện (*Conditional Independence*)** | $P(A \wedge B \mid E) = P(A \mid E)\cdot P(B \mid E)$<br>$\iff P(A \mid E \wedge B) = P(A \mid E)$ | **Slide 13**: Khi đã biết bị sâu răng (`Cavity`), đau răng (`Toothache`) và que thăm mắc kẹt (`Catch`) độc lập với nhau! |

> [!TIP]
> **Vấn đề bùng nổ của Bảng phân bố đồng thời đầy đủ (*Full Joint Distribution* — Slide 12)**:
> Nếu có $n$ biến nhị phân, bảng $P(X_1, X_2, \dots, X_n)$ cần tới **$2^n$ dòng** (tăng theo hàm mũ — không lưu nổi!). **Mạng Bayes** ra đời để lợi dụng **tính độc lập có điều kiện** nhằm nén số tham số từ hàm mũ xuống cực nhỏ!

---

## 2. Mạng Bayes (Bayesian Networks — Slides 17–32) 🔴 TRỌNG TÂM 100% RA THI

Được Judea Pearl đề xuất năm 1982.

### 2.1. Cú pháp (Syntax — Slides 18–19)
Một Mạng Bayes gồm **4 yếu tố**:
1. **Tập nút (*Nodes*)**: Mỗi nút là một biến ngẫu nhiên.
2. **Tập cung có hướng (*Directed links*)**: Nối từ nguyên nhân ($X$) sang kết quả ($Y$: $X \to Y$, gọi $X$ là **cha** của $Y$).
3. **Đồ thị KHÔNG có chu trình có hướng (*DAG — Directed Acyclic Graph*)**.
4. **Bảng xác suất có điều kiện (*CPT — Conditional Probability Table*)**: Mỗi nút có 1 bảng CPT định lượng xác suất của nó phụ thuộc vào mọi tổ hợp giá trị của các **nút cha** (`Parents`). *(Nút không có cha chỉ cần xác suất tiên nghiệm!)*

#### Ví dụ kinh điển: Mạng Báo Động (*Burglary – Earthquake – Alarm*, Slide 18)

```text
  [Burglary: P(B)=0.001]         [Earthquake: P(E)=0.002]
                \                  /
                 ▼                ▼
                      [Alarm]
                  ┌───┬───┬───────┐
                  │ B │ E │ P(A)  │
                  ├───┼───┼───────┤
                  │ T │ T │  0.95 │
                  │ T │ F │  0.94 │
                  │ F │ T │  0.29 │
                  │ F │ F │ 0.001 │
                  └───┴───┴───────┘
                   /             \
                  ▼               ▼
       [JohnCalls]                 [MaryCalls]
       A=T → P(J)=0.90             A=T → P(M)=0.70
       A=F → P(J)=0.05             A=F → P(M)=0.01
```
*(Nhận xét sức mạnh nén tham số: 5 biến nhị phân nếu dùng bảng đầy đủ cần $2^5 - 1 = 31$ số, nhưng dùng Mạng Bayes chỉ cần $1 + 1 + 4 + 2 + 2 = \mathbf{10}$ số!)*

### 2.2. Ngữ nghĩa & Quy tắc Dây chuyền (*Semantics / Chain Rule* — Slides 20–21)
Sắp thứ tự các nút sao cho nút tiền nhiệm đứng trước ($X_i$ là tổ tiên của $X_j \Rightarrow i < j$). Nhờ tính chất **"mỗi nút độc lập có điều kiện với các nút đi trước nó khi đã biết các nút cha trực tiếp"**:
$$P(X_1, X_2, \dots, X_n) = \prod_{i=1}^{n} P\bigl(X_i \mid \text{Parents}(X_i)\bigr)$$

- **Ví dụ Slide 21**: Tính xác suất *"John gọi, Mary gọi, chuông reo, nhưng không có trộm và không có động đất"*:
  $$P(J, M, A, \neg B, \neg E) = P(J \mid A)\cdot P(M \mid A)\cdot P(A \mid \neg B, \neg E)\cdot P(\neg B)\cdot P(\neg E)$$
  $$= 0.90 \times 0.70 \times 0.001 \times (1 - 0.001) \times (1 - 0.002) = \mathbf{0.00062811} \approx 0.000628$$
  *(Slide 21 viết làm tròn cắt đuôi thành `0.00062`.)*

### 2.3. Bốn kiểu Suy diễn trên Mạng Bayes & Giải trọn vẹn Q1, Q2, Q3 (Slides 23–26)

**4 kiểu truy vấn $P(\text{Query} \mid \text{Evidence})$ (Slide 23):**
1. **Chẩn đoán (*Diagnostic* — từ kết quả suy ngược về nguyên nhân)**: VD $P(B \mid J)$.
2. **Nhân quả (*Causal* — từ nguyên nhân suy xuôi tới kết quả)**: VD $P(J \mid B)$.
3. **Liên nguyên nhân (*Intercausal* — giữa các nguyên nhân của cùng một kết quả)**: VD $P(B \mid A, E)$ *(hiệu ứng "giải thích loại trừ / explaining away": biết có động đất `E` làm giảm khả năng có trộm `B` khi chuông `A` reo!)*.
4. **Hỗn hợp (*Mixed*)**: VD $P(A \mid J, \neg E)$, $P(B \mid J, \neg E)$.

**Kỹ thuật chuẩn hóa $\alpha$ (Slide 26)**: Khi tính $P(B \mid A)$, thay vì tính riêng $P(A)$ phức tạp, ta chỉ cần tính 2 tử số $u_1 = P(B, A)$ và $u_2 = P(\neg B, A)$, rồi chuẩn hóa:
$$P(B \mid A) = \alpha P(B, A), \quad P(\neg B \mid A) = \alpha P(\neg B, A) \implies \alpha = \frac{1}{P(B, A) + P(\neg B, A)}$$

#### Giải chi tiết 3 câu hỏi trên Slide 25 (đã kiểm chứng bằng Python!)
1. **Q1: Nếu có động đất, xác suất John gọi điện là bao nhiêu? ($P(J \mid E)$)**
   - Bước 1 — Tính $P(A \mid E)$ (biên hóa theo biến ẩn $B$; vì $B$ độc lập với $E$ nên $P(B \mid E) = P(B)$):
     $$P(A \mid E) = P(A \mid B, E)\cdot P(B) + P(A \mid \neg B, E)\cdot P(\neg B)$$
     $$= 0.95 \times 0.001 + 0.29 \times 0.999 = 0.00095 + 0.28971 = \mathbf{0.29066}$$
   - Bước 2 — Tính $P(J \mid E)$ (biên hóa theo biến ẩn $A$; khi biết $A$ thì $J$ độc lập với $E$):
     $$P(J \mid E) = P(J \mid A)\cdot P(A \mid E) + P(J \mid \neg A)\cdot P(\neg A \mid E)$$
     $$= 0.90 \times 0.29066 + 0.05 \times (1 - 0.29066) = 0.261594 + 0.035467 = \mathbf{0.297061} \approx \mathbf{29.71\%}$$

2. **Q2: Nếu chuông báo động reo, xác suất nhà bị trộm là bao nhiêu? ($P(B \mid A)$)**
   - Tính $P(B, A)$ (biên hóa theo $E$):
     $$P(B, A) = P(B)\bigl[P(A \mid B, E)P(E) + P(A \mid B, \neg E)P(\neg E)\bigr]$$
     $$= 0.001 \times (0.95 \times 0.002 + 0.94 \times 0.998) = 0.001 \times 0.94002 = \mathbf{0.00094002}$$
   - Tính $P(\neg B, A)$ (biên hóa theo $E$):
     $$P(\neg B, A) = P(\neg B)\bigl[P(A \mid \neg B, E)P(E) + P(A \mid \neg B, \neg E)P(\neg E)\bigr]$$
     $$= 0.999 \times (0.29 \times 0.002 + 0.001 \times 0.998) = 0.999 \times 0.001578 = \mathbf{0.001576422}$$
   - Chuẩn hóa:
     $$P(B \mid A) = \frac{0.00094002}{0.00094002 + 0.001576422} = \frac{0.00094002}{0.002516442} \approx \mathbf{0.37355} \approx \mathbf{37.36\%}$$

3. **Q3: Nếu chuông báo động reo, xác suất cả John và Mary cùng gọi là bao nhiêu? ($P(J, M \mid A)$)**
   - Vì $J$ và $M$ **độc lập có điều kiện khi đã biết nút cha chung $A$** (phân nhánh $J \leftarrow A \to M$ bị chặn tại $A$!):
     $$P(J, M \mid A) = P(J \mid A)\cdot P(M \mid A) = 0.90 \times 0.70 = \mathbf{0.63} = \mathbf{63\%}$$

---

### 2.4. Kiểm tra Độc lập có Điều kiện tổng quát (*General Conditional Independence / d-separation* — Slides 27–32)

> [!IMPORTANT]
> **Hai định lý địa phương & Quy tắc 3 cấu trúc (*d-separation*) — cực kỳ hay ra câu (b) đề thi!**

1. **Định lý 1 — Không phải hậu duệ (Slide 28)**: Một nút $X$ độc lập có điều kiện với **mọi nút không phải con cháu của nó (*non-descendants*)** khi đã biết **các nút cha trực tiếp** của $X$.
2. **Định lý 2 — Vòng chắn Markov (*Markov Blanket* — Slide 29)**: Một nút $X$ độc lập có điều kiện với **TẤT CẢ các nút còn lại trong mạng** khi đã biết **vòng chắn Markov** của nó gồm 3 nhóm: **(1) cha của $X$**, **(2) con của $X$**, và **(3) cha khác của các con của $X$** (*co-parents*).
3. **Quy tắc tổng quát (*d-separation* — Slide 30)**: Hai nút $X$ và $Y$ độc lập có điều kiện khi biết tập chứng cứ $E$ $\iff$ **MỌI đường đi vô hướng** nối $X$ và $Y$ đều bị **CHẶN** tại ít nhất 1 nút trung gian $Z$ thuộc 1 trong 3 dạng:

| Cấu trúc tại nút trung gian $Z$ | Hình dạng | Đường đi bị **CHẶN** (độc lập) khi nào? | Đường đi **MỞ** (phụ thuộc) khi nào? |
| :--- | :---: | :--- | :--- |
| **1. Chuỗi nối tiếp** *(Causal chain)* | `→ Z →` hoặc `← Z ←` | Khi **$Z \in E$** *(đã biết $Z$)* | Khi $Z \notin E$ |
| **2. Phân nhánh / Nguyên nhân chung** *(Common cause)* | `← Z →` | Khi **$Z \in E$** *(đã biết $Z$)* | Khi $Z \notin E$ |
| **3. Hội tụ / Hệ quả chung** *(V-structure / Common effect)* | `→ Z ←` | Khi **$Z \notin E$ VÀ mọi con cháu của $Z$ đều $\notin E$** | Khi **$Z \in E$ HOẶC có con cháu của $Z$ thuộc $E$**! |

#### Phân tích trọn vẹn Ví dụ Xe hơi (Slides 31–32)
Mạng: `Radio ← Battery → Ignition → Starts ← Gas` và `Starts → Moves`.
Xét đường đi duy nhất giữa **`Gas`** và **`Radio`**: `Gas → Starts ← Ignition ← Battery → Radio`:
1. **`Gas ⊥ Radio | Ignition`**: Độc lập — vì biết `Ignition` chặn cấu trúc chuỗi `Battery → Ignition → Starts`!
2. **`Gas ⊥ Radio | Battery`**: Độc lập — vì biết `Battery` chặn cấu trúc phân nhánh `Radio ← Battery → Ignition`!
3. **`Gas ⊥ Radio` (không có chứng cứ nào)**: Độc lập — vì tại nút hội tụ (V-structure) `Ignition → Starts ← Gas`, ta **không biết `Starts`** và **không biết con cháu `Moves`** ⇒ đường đi bị **CHẶN tự nhiên**!
4. **`Gas ↔ Radio | Starts`**: **PHỤ THUỘC!** — biết `Starts` đã **MỞ KHÓA** nút hội tụ `Starts` (nếu biết xe không nổ máy `¬Starts` và còn xăng `Gas`, khả năng hỏng `Battery` tăng vọt → `Radio` cũng tắt!).
5. **`Gas ↔ Radio | Moves`**: **PHỤ THUỘC!** — biết `Moves` (con của nút hội tụ `Starts`) cũng **MỞ KHÓA** nút hội tụ `Starts`!

---

## 3. Tập mờ, Số mờ & Logic mờ (Fuzzy Sets & Fuzzy Logic — Slides 33–70)

### 3.1. Sự mơ hồ (*Vagueness*) vs. Sự bất định (*Uncertainty*) (Slides 33–34)
- Các từ ngôn ngữ tự nhiên như *"thông minh, cao, béo, trẻ"* không có ranh giới rạch ròi (*no bright line*) giữa thuộc và không thuộc.
- **Phân biệt cực quan trọng (Slide 34)**:
  - **Không chính xác / Mơ hồ (*Imprecision — Fuzzy*)**: *"Cái chai đầy khoảng một nửa"* — nói về **mức độ** thực tế là nửa chai.
  - **Bất định (*Uncertainty — Probability*)**: *"Có xác suất 0.5 là cái chai đầy"* — thực tế cái chai chỉ có thể **đầy hẳn** hoặc **không đầy**, ta chỉ không chắc rơi vào trường hợp nào!

### 3.2. Định nghĩa & Đặc trưng Tập mờ (*Fuzzy Sets* — Slides 35–47)
Được Lotfi A. Zadeh đề xuất năm 1965.
- **Hàm thuộc (*Membership function*)**: Ánh xạ mỗi phần tử $u \in U$ vào một **mức độ thuộc** trong đoạn $[0, 1]$: $\mu_A: U \to [0, 1]$ *(ký hiệu tắt $A(u)$)*.
  - *Miền rời rạc (Slide 37)*: `high-dice score = {1:0, 2:0, 3:0.2, 4:0.5, 5:0.9, 6:1}`.
  - *Miền liên tục (Slide 37)*: `young`: $A(u) = 1$ với $u \in [0, 25]$; $A(u) = \frac{40 - u}{15}$ với $u \in [25, 40]$; $A(u) = 0$ với $u \in [40, 150]$.
- **Các khái niệm đặc trưng (Slides 38–41)**:
  - **$\alpha$-cut**: $A^\alpha = \{u \in U \mid A(u) \ge \alpha\}$; **Strong $\alpha$-cut**: $A^{\alpha+} = \{u \in U \mid A(u) > \alpha\}$.
    *(Định lý biểu diễn Slide 39: $A(u) = \sup\{\alpha \mid u \in A^\alpha\}$. Lưu ý nhỏ: trên Slide 38 ghi minh họa $A^{0.5} = [0, 30]$, nhưng nếu tính đúng theo công thức $\frac{40-u}{15} \ge 0.5$ thì $u \le 32.5$.)*
  - **Miền hỗ trợ (*Support*)**: $\text{supp}(A) = \{u \mid A(u) > 0\} = A^{0+}$.
  - **Lõi (*Core*)**: $\text{core}(A) = \{u \mid A(u) = 1\} = A^1$.
  - **Chiều cao (*Height*)**: $h(A) = \sup_{u \in U} A(u)$.
  - **Tập mờ chuẩn hóa (*Normal*)**: $h(A) = 1$; **Chưa chuẩn hóa (*Sub-normal*)**: $h(A) < 1$.
- **Xác định hàm thuộc bằng Mô hình bỏ phiếu (*Voting model* — Slides 42–44)**: Nếu có 10 người bầu xem mặt xúc xắc nào là "điểm cao" (`3`: 2 phiếu, `4`: 5 phiếu, `5`: 9 phiếu, `6`: 10 phiếu) ⇒ $A(u) = \text{tỷ lệ số người chọn } u$ (`{1:0, 2:0, 3:0.2, 4:0.5, 5:0.9, 6:1}`)!
- **Quan hệ tập con & 3 Phép toán chuẩn (Slides 45–47)**:
  - **Tập con**: $A \subseteq B \iff A(u) \le B(u),\; \forall u \in U$ (*$A$ chuyên biệt hơn $B$*).
  - **Phần bù (*Complement* — $\neg A$)**: $\overline{A}(u) = 1 - A(u)$.
  - **Giao (*Intersection* — $A \cap B$)**: $(A \cap B)(u) = \min\bigl[A(u), B(u)\bigr]$.
  - **Hợp (*Union* — $A \cup B$)**: $(A \cup B)(u) = \max\bigl[A(u), B(u)\bigr]$.
  - *Ví dụ Slide 47*: $\text{middle-age} = \text{not young} \cap \text{not old} = \overline{\text{young}} \cap \overline{\text{old}}$.

### 3.3. Quan hệ mờ & Số mờ (*Fuzzy Relations & Fuzzy Numbers* — Slides 48–60)
- **Quan hệ mờ (*Fuzzy relation* — Slides 48–50)**: Là một tập mờ trên tích Đề-các $U_1 \times \dots \times U_n$, thường viết dưới dạng ma trận (VD `R = "very far"` giữa `{NY, Paris}` và `{Beijing, NY, London}` trên Slide 50).
- **Số mờ (*Fuzzy number* — Slides 51–53)**: Tập mờ trên $\mathbb{R}$ thỏa đủ 3 điều kiện:
  1. Chuẩn hóa ($h(A) = 1$).
  2. Mọi $\alpha$-cut $A^\alpha$ với $\alpha \in (0, 1]$ là **đoạn đóng** $[a, b]$.
  3. $\text{supp}(A) = A^{0+}$ bị **chặn**.
  *(Dạng hay dùng nhất ở Slide 53: **Số mờ tam giác** và **Số mờ hình thang**!)*
- **Phép toán trên Số mờ theo khoảng $\alpha$-cut (Slides 54–57)**:
  $$(A \circ B)^\alpha = A^\alpha \circ B^\alpha$$
  Với 2 đoạn đóng $[a, b]$ và $[d, e]$ (Slide 56):
  - $[a, b] + [d, e] = [a + d,\; b + e]$
  - $[a, b] - [d, e] = [a - e,\; b - d]$
  - $[a, b] \times [d, e] = [\min(ad, ae, bd, be),\; \max(ad, ae, bd, be)]$
  - $[a, b] / [d, e] = [a, b] \times [1/e,\; 1/d]$ *(với $0 \notin [d, e]$)*
  - **Giải ví dụ Slide 57** (`about 2` tam giác trên $[1, 3]$ đỉnh $2$ $\Rightarrow A^\alpha = [1+\alpha,\; 3-\alpha]$; `about 3` tam giác trên $[2, 4]$ đỉnh $3$ $\Rightarrow B^\alpha = [2+\alpha,\; 4-\alpha]$):
    - `about 2 + about 3`: $(A + B)^\alpha = [3 + 2\alpha,\; 7 - 2\alpha]$ ⇒ số mờ tam giác trên $[3, 7]$ đỉnh $5$ (*about 5*).
    - `about 2 × about 3`: $(A \times B)^\alpha = [(1+\alpha)(2+\alpha),\; (3-\alpha)(4-\alpha)] = [\alpha^2 + 3\alpha + 2,\; \alpha^2 - 7\alpha + 12]$ ⇒ số mờ trên $[2, 12]$ đỉnh $6$ (hai cạnh cong parabol).
- **Nguyên lý mở rộng (*Extension principle* — miền rời rạc, Slides 58–60)**:
  $$(A \circ B)(v) = \sup_{\{(x_i, y_j) \mid v = x_i \circ y_j\}} \min\bigl\{A(x_i),\; B(y_j)\bigr\}$$

### 3.4. Logic mờ & Bộ điều khiển mờ (*Fuzzy Controller* — Slides 61–69)
- **Suy diễn mờ tổng quát (*Generalized Modus Ponens* — Slides 61–62)**: Từ luật `IF x is A THEN y is B` và sự kiện `x is A*` (tương tự với $A$), suy ra `y is B*`.
- **Kiến trúc Bộ điều khiển mờ (*Fuzzy Controller* — Slide 65)**: Dùng khi khó xây dựng mô hình toán học chính xác hoặc mô hình quá đắt đỏ. Gồm 3 khâu liên hoàn:
  1. **Mờ hóa (*Fuzzification* — Slide 66)**: Biến giá trị đo rõ $x_0$ thành mức độ thuộc của các tập mờ (hoặc một số mờ quanh $x_0$).
  2. **Động cơ suy diễn mờ (*Fuzzy inference engine*) + Cơ sở luật mờ (*Fuzzy rule base*)**: Áp dụng các luật dạng `IF ... AND ... THEN ...` (Slide 64) để sinh ra tập mờ kết quả đầu ra $A(z)$.
  3. **Giải mờ (*Defuzzification* — Slides 67–69)**: Biến tập mờ đầu ra $A(z)$ ngược lại thành **1 con số điều khiển cụ thể $x$** bằng 1 trong **3 công thức chuẩn**:

| Phương pháp Giải mờ | Công thức (Slides 67–69) |
| :--- | :--- |
| **1. Tâm diện tích (*Center of Area — COA*)** | $x = \dfrac{\sum A(z)\cdot z}{\sum A(z)}$ |
| **2. Tâm các cực đại (*Center of Maxima — COM*)** | Với $M = \{z \mid A(z) = h(A)\}$: $\quad x = \dfrac{\min M + \max M}{2}$ |
| **3. Trung bình các cực đại (*Mean of Maxima — MOM*)** | Với $M = \{z \mid A(z) = h(A)\}$: $\quad x = \dfrac{\sum_{z \in M} z}{|M|}$ |

- **Bài tập về nhà (Slide 70)**: Klir–Yuan's textbook: `1.9, 1.10, 2.11, 2.12, 4.5`.

---

## 4. Giải mẫu 2 dạng Mạng Bayes chuẩn thi CO3061 (Đề HK251 & HK252)

### Dạng 1 — Tự đọc đề văn → Vẽ mạng + CPT + Tính XS *(Câu 5 Đề HK251)*
- **Đề tóm tắt**: Phát hiện thực phẩm giả dựa trên `U` (*Không rõ nguồn gốc*, `3%`) và `L` (*Nhãn mác sai lệch*, `5%`). Hệ thống phát cảnh báo `A` với xác suất: `(U=T, L=T): 98%`; `(U=T, L=F): 85%`; `(U=F, L=T): 80%`; `(U=F, L=F): 5%`. Nếu có cảnh báo `A`, sản phẩm bị thu hồi `R` với xác suất `90%`. Nếu không rõ nguồn gốc `U`, có nguy cơ ngộ độc `P` với xác suất `70%`.
- **(a) Cấu trúc DAG & Bảng CPT**:
  - Mũi tên: `U → A`, `L → A`, `A → R`, `U → P`.
  - Lập đủ 5 bảng CPT: $P(U) = 0.03$ ($\neg U: 0.97$); $P(L) = 0.05$ ($\neg L: 0.95$); $P(A \mid U, L)$ đủ 4 dòng + cột bù $1 - p$; $P(R = T \mid A = T) = 0.90$ *(ghi chú đề không cho $P(R \mid \neg A)$)*; $P(P = T \mid U = T) = 0.70$ *(ghi chú đề không cho $P(P \mid \neg U)$)*.
- **(b) Tính xác suất phát cảnh báo khi sản phẩm có nhãn mác sai lệch — $P(A \mid L)$**:
  - Biên hóa theo biến ẩn $U$ *(vì $U$ và $L$ là 2 nút gốc không nối nhau ⇒ $U \perp L$, suy ra $P(U \mid L) = P(U)$)*:
    $$P(A \mid L) = P(A \mid U, L)\cdot P(U) + P(A \mid \neg U, L)\cdot P(\neg U)$$
    $$= 0.98 \times 0.03 + 0.80 \times 0.97 = 0.0294 + 0.776 = \mathbf{0.8054} = \mathbf{80.54\%}$$

### Dạng 2 — Cho sẵn mạng + CPT → Tính XS có điều kiện & XS đồng thời *(Câu 5 Ver B Đề HK252)*
- **Mạng**: `V` (*SeasonalVirus*, `0.3`) $\to$ `I` (*ImmuneResponse*: `V=T → 0.9`, `V=F → 0.1`) và `F` (*Fever*: `V=T → 0.7`, `V=F → 0.2`); cả `I` và `F` $\to$ `T` (*PositiveLabTest*: `(T,T): 0.95`, `(T,F): 0.80`, `(F,T): 0.70`, `(F,F): 0.05`).
- **(a) Tính $P(T = \text{True} \mid V = \text{False})$**:
  - Khi biết $V = F$, hai biến $I$ và $F$ **độc lập có điều kiện** ($I \leftarrow V \to F$). Biên hóa qua đủ 4 tổ hợp của $(I, F)$:
    $$P(T \mid \neg V) = \sum_{i, f} P(T \mid i, f)\cdot P(i \mid \neg V)\cdot P(f \mid \neg V)$$
    $$= (0.95)(0.1)(0.2) + (0.80)(0.1)(0.8) + (0.70)(0.9)(0.2) + (0.05)(0.9)(0.8)$$
    $$= 0.019 + 0.064 + 0.126 + 0.036 = \mathbf{0.245} = \mathbf{24.5\%}$$
- **(b) Tính xác suất đồng thời $P(I = \text{True}, F = \text{True})$**:
  - Biên hóa theo biến cha chung $V$ *(lưu ý: chưa biết $V$ nên $I$ và $F$ KHÔNG độc lập — bắt buộc cộng 2 trường hợp $V=T$ và $V=F$!)*:
    $$P(I, F) = P(V)\cdot P(I \mid V)\cdot P(F \mid V) + P(\neg V)\cdot P(I \mid \neg V)\cdot P(F \mid \neg V)$$
    $$= (0.3)(0.9)(0.7) + (0.7)(0.1)(0.2) = 0.189 + 0.014 = \mathbf{0.203} = \mathbf{20.3\%}$$
