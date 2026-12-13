# Bài Giảng Tóm Tắt Chi Tiết: Chương 8 — Tri Thức Có Cấu Trúc (Structured Knowledge)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_8_Graph_.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_8_Graph_.pdf) (42 trang — *Structured Knowledge*, môn Nhập môn Trí tuệ Nhân tạo CO3061, CSE HCMUT).
>
> Mọi sơ đồ trực quan trên slide (ký hiệu Frege, 6 bước chứng minh Đồ thị tồn tại ở Slides 13–19, Mạng ngữ nghĩa, Khung kế thừa, Đồ thị khái niệm & Ontology, lỗi copy hình ở Slide 41) cùng **2 bài giải mẫu Đồ thị tồn tại từ đề thi thật HK231 & HK232** đều đã được tường minh đầy đủ.

---

## Bức tranh tổng thể Chương 8

Ở Chương 7, Logic Vị từ (FOL) là một tập phẳng các câu công thức rời rạc — mạnh về suy diễn nhưng **không trực quan khi cần gom nhóm tri thức có cấu trúc và phân cấp kế thừa**. Chương 8 trả lời câu hỏi mở đầu ở Slide 2 (*"Does logic represent well knowledge in structures?"*) bằng **5 mô hình biểu diễn tri thức có cấu trúc**:

1. **Lịch sử ký hiệu Logic & Đồ thị Tồn tại (*Existential Graphs — Peirce 1897*)**: Nền tảng đồ họa của logic và **5 luật suy diễn cực quan trọng** *(dạng bài đã ra ở 3/8 đề thi CO3061!)*.
2. **Mạng Ngữ nghĩa (*Semantic Nets*)**: Biểu diễn tri thức bằng nút khái niệm & cung quan hệ.
3. **Khung (*Frames — Minsky 1974*)**: Đóng gói tri thức theo lớp, thuộc tính (*slots*), kế thừa và ghi đè giá trị mặc định.
4. **Đồ thị Khái niệm (*Conceptual Graphs — Sowa 1984*)**: Kết hợp sức mạnh logic của Đồ thị tồn tại với cấu trúc trực quan của Mạng ngữ nghĩa.
5. **Bản thể học (*Ontology*), Phép chiếu CG (*CG Projection*) & Đồ thị lồng nhau (*Nested CGs*)**: Tổ chức phân cấp khái niệm và biểu diễn phủ định, lượng từ phổ quát, logic tình thái.

---

## 1. Lịch sử Ký hiệu Logic & Đồ thị Tồn tại (Slides 2–20)

### 1.1. Ba mốc lịch sử trước Đồ thị Tồn tại (Slides 3–7)
Để thấy rõ cách ký hiệu logic tiến hóa thành ngôn ngữ hiện đại (so sánh qua 2 câu mẫu: *"Every ball is red"* và *"Some ball is red"*):

| Tác giả & Năm | Ký hiệu đặc trưng | *"Every ball is red"* | *"Some ball is red"* |
| :--- | :--- | :--- | :--- |
| **Frege — *Begriffsschrift* (1879)** *(Slides 3–4)* | Ký hiệu đồ họa 2 chiều (nét ngang khẳng định `⊢`, nét dọc nhỏ phủ định, nhánh rẽ kéo theo, võng chữ `x` cho lượng từ $\forall$). | Dùng võng $\forall x$ nối nhánh kéo theo từ `ball(x)` đến `red(x)`. | Phủ định bên ngoài + phủ định nhánh trên: $\neg\forall x(\text{ball}(x) \to \neg\text{red}(x))$. |
| **Peirce — Đại số (1883)** *(Slides 5–6)* | Dùng tích $\Pi_x$ cho $\forall x$ và tổng $\Sigma_x$ cho $\exists x$. | $\Pi_x(\text{ball}_x \prec \text{red}_x)$ | $\Sigma_x(\text{ball}_x \cdot \text{red}_x)$ |
| **Peano & hiện đại** *(Slide 7)* | Dùng $\forall, \exists, \supset$ (hoặc $\to$), $\wedge$. | $(\forall x)(\text{ball}(x) \supset \text{red}(x))$ | $(\exists x)(\text{ball}(x) \wedge \text{red}(x))$ |

---

### 1.2. Đồ thị Tồn tại — *Existential Graphs* (Peirce, 1897 — Slides 8–20)

Đây là phần **trọng tâm ra thi của Chương 8**! Peirce tạo ra một hệ thống chứng minh logic hoàn toàn bằng **hình vẽ trên tờ giấy trắng** (*Sheet of Assertion* — bản thân tờ giấy trắng mang giá trị chân lý `True`):

#### Ba quy ước vẽ cốt lõi (Slide 8)
1. **Phép Hội ($\wedge$ — *Conjunction*)**: Đặt 2 đồ thị **cạnh nhau** (*juxtaposition*) trong cùng một vùng.
2. **Phép Phủ định ($\neg$ — *Negation*)**: Vẽ một **đường cong khép kín / vòng bầu dục (*oval enclosure / cut*)** bao quanh đồ thị. *(Khi viết gọn trên 1 dòng văn bản, ta ký hiệu 1 vòng cắt bằng cặp ngoặc `( ... )`.)*
3. **Lượng từ Tồn tại ($\exists$ — *Existential quantifier*)**: Một đường nối gọi là **đường đồng nhất (*line of identity*)** nối các vị từ chia sẻ cùng một đối tượng.

#### Bảng đổi nhanh các phép nối Logic Mệnh đề sang Đồ thị Tồn tại

| Biểu thức Logic | Biến đổi tương đương về $\wedge$ và $\neg$ | Cách vẽ (dạng vòng cắt) |
| :--- | :--- | :--- |
| **`P ∧ Q`** | `P ∧ Q` | `P   Q` *(viết cạnh nhau)* |
| **`¬P`** | `¬P` | `( P )` *(1 vòng bao quanh `P`)* |
| **`P ⇒ Q`** | `¬(P ∧ ¬Q)` | `( P  ( Q ) )` *(vòng ngoài chứa `P` và vòng trong chứa `Q`)* |
| **`P ∨ Q`** | `¬(¬P ∧ ¬Q)` | `( ( P )  ( Q ) )` *(vòng ngoài chứa 2 vòng riêng `(P)` và `(Q)`)* |

- **Ví dụ có lượng từ trên Slide 9**: *"If a farmer owns a donkey, then he beats it."*
  - Vòng ngoài chứa `farmer`, `owns`, `donkey` và một vòng trong chứa `beats`, với 2 đường đồng nhất nối `farmer`→`owns`→`beats` và `donkey`→`owns`→`beats`.
  - Nghĩa logic: $\neg\exists x\,\exists y: (\text{farmer}(x) \wedge \text{donkey}(y) \wedge \text{owns}(x, y) \wedge \neg\text{beats}(x, y))$.

#### Phân loại 3 mức của Đồ thị Tồn tại (Slide 20)
- **$\alpha$-graphs** *(Alpha-graphs)*: Tương đương **Logic Mệnh đề (*propositional logic*)** *(dạng ra thi CO3061!)*.
- **$\beta$-graphs** *(Beta-graphs)*: Tương đương **Logic Vị từ bậc nhất (*first-order logic*)** *(có thêm line of identity)*.
- **$\gamma$-graphs** *(Gamma-graphs)*: Tương đương **Logic bậc cao & Logic tình thái (*high-order and modal logic*)**.

---

### 1.3. Năm luật suy diễn của Đồ thị Tồn tại (Slide 10)

> [!IMPORTANT]
> **Khái niệm bắt buộc phải nắm trước khi áp dụng 5 luật — Độ sâu của vùng (*Context parity*):**
> - **Vùng chẵn / Vùng dương (*Positive / Even context*)**: Nằm trong **0, 2, 4, ...** vòng cắt (gồm cả tờ giấy ngoài cùng = vùng 0).
> - **Vùng lẻ / Vùng âm (*Negative / Odd context*)**: Nằm trong **1, 3, 5, ...** vòng cắt.

| Luật suy diễn (Slide 10) | Quy tắc chính xác | Mẹo nhớ 3 chữ |
| :--- | :--- | :--- |
| **1. Erasure (Xóa)** | Trong **vùng chẵn (*positive context*)**, được xóa bất kỳ đồ thị con nào. | **Chẵn → Xóa** |
| **2. Insertion (Thêm)** | Trong **vùng lẻ (*negative context*)**, được thêm bất kỳ đồ thị con nào. | **Lẻ → Thêm** |
| **3. Iteration (Lặp)** | Được sao chép một đồ thị vào **cùng vùng** hoặc vào **bất kỳ vùng nào lồng sâu hơn** bên trong nó. | **Chép vào trong** |
| **4. Deiteration (Khử lặp)** | Được xóa một đồ thị nếu có một bản sao giống hệt nó nằm ở **cùng vùng** hoặc ở **vùng bao ngoài** nó. | **Có ngoài → Xóa trong** |
| **5. Double negation (Phủ định kép)** | Được **thêm** hoặc **xóa** 2 vòng cắt lồng sát nhau (không có gì nằm ở khoảng giữa 2 vòng). | **2 vòng sát nhau ↔ bỏ/thêm** |

---

### 1.4. Giải thích chi tiết 6 bước chứng minh trên Slides 11–19

**Đề bài (Slide 11)**: Chứng minh biểu thức sau là **hằng đúng (*valid*)**:
$$\bigl((p \Rightarrow r) \wedge (q \Rightarrow s)\bigr) \Rightarrow \bigl((p \wedge q) \Rightarrow (r \wedge s)\bigr)$$

**Hình mục tiêu cần đạt (Slide 12)**: `( (p (r))   (q (s))   ( (p q (r s)) ) )`

Vì đây là bài chứng minh **hằng đúng** (không có giả thiết $KB$), ta bắt đầu từ **tờ giấy trắng (`True` — vùng 0)**:

1. **Bước 1 (Slide 13 — `Double negation`)**: Thêm 2 vòng cắt lồng sát nhau lên tờ giấy trắng:
   `( ( ) )`  *(vùng ngoài cùng = 0 chẵn; giữa 2 vòng = **1 lẻ**; trong cùng = **2 chẵn**)*.
2. **Bước 2 (Slide 14 — `Insertion`)**: Vào **vùng 1 (lẻ)**, chèn 2 đồ thị `(p (r))` và `(q (s))`:
   `( (p (r))  (q (s))  ( ) )`
3. **Bước 3 (Slide 15 — `Iteration`)**: Chép `(p (r))` từ vùng 1 vào sâu bên trong **vùng 2** (vòng rỗng bên trong):
   `( (p (r))  (q (s))  ( (p (r)) ) )`
4. **Bước 4 (Slide 16 — `Insertion`)**: Bên trong vòng `(p (r))` vừa chép là **vùng 3 (lẻ!)** ⇒ chèn `q` vào cạnh `p`:
   `( (p (r))  (q (s))  ( (p q (r)) ) )`
5. **Bước 5 (Slide 17 — `Iteration`)**: Chép `(q (s))` từ vùng 1 vào sâu tận bên trong vòng `(r)` (tức **vùng 4 — chẵn**):
   `( (p (r))  (q (s))  ( (p q (r (q (s)))) ) )`
6. **Bước 6 (Slide 18 — `Deiteration` + `Double negation`)**:
   - Trong vùng 5 (bên trong `(q (s))` mới chép) có `q`, mà vùng 3 bao ngoài đã có bản sao `q` ⇒ dùng **`Deiteration`** xóa `q` đó đi, còn `( (s) )`.
   - Dùng **`Double negation`** xóa 2 vòng cắt sát nhau quanh `s` (`( (s) )` → `s`).
   - Kết quả thu được đúng hình mục tiêu ở Slide 12: **`( (p (r))  (q (s))  ( (p q (r s)) ) )`** ⇒ **ĐPCM!**

---

## 2. Mạng Ngữ nghĩa (Semantic Nets — Slides 21–24)

### 2.1. Ý tưởng cốt lõi (Slide 21)
- Ra đời từ cuối thập niên 1950 nhằm **biểu diễn tri thức theo cấu trúc đồ thị**.
- **Triết lý nền tảng**: *Ý nghĩa của một khái niệm đến từ các mối liên kết giữa nó với những khái niệm khác.*
- **Cấu tạo**:
  - **Nút có nhãn (*labelled nodes*)**: Biểu diễn các **khái niệm / đối tượng** (*concepts*).
  - **Cung có hướng, có nhãn (*labelled arcs*)**: Biểu diễn các **quan hệ** (*relations*) như `is-a` (phân lớp), `instance` (thể hiện), `has-part` (bộ phận), `team`, `height`...

### 2.2. Ba kỹ thuật biểu diễn quan trọng (Slides 22–24)
1. **Phân cấp & Kế thừa cơ bản (Slide 22)**:
   - `Kaka` `--instance-->` `Person` `--is-a-->` `Mammal`; `Person` `--has-part-->` `Nose`; `Kaka` `--team-->` `Real`; `Kaka` `--uniform color-->` `White`.
   - Liên hệ với FOL: `person(Kaka) ≡ instance(Kaka, Person)`, `team(Kaka, Real)`. Qua cung `instance` + `is-a`, ta suy ra ngay `Kaka` là `Mammal` và có `Nose`!
2. **Biểu diễn quan hệ so sánh giá trị bằng nút trung gian (Slide 23)**:
   - Muốn biểu diễn *"John cao 1.80m và cao hơn Bill"*, ta tách chiều cao của từng người thành các nút thực thể `H1`, `H2`:
     - `John` `--height-->` `H1` `--value-->` `1.80`
     - `Bill` `--height-->` `H2`
     - `H1` `--greater-than-->` `H2`
3. **Biểu diễn quan hệ nhiều ngôi (`n`-ary predicates — Slide 24)**:
   - Vì mỗi cung chỉ nối được 2 nút (quan hệ 2 ngôi), muốn biểu diễn vị từ 3 ngôi **`give(John, Mary, book)`** (*"John gives Mary a book"*), ta tạo một **nút sự kiện trung gian `g`** (*reification*):
     - `g` `--instance-->` `Give`
     - `g` `--agent-->` `John` *(người thực hiện)*
     - `g` `--beneficiary-->` `Mary` *(người thụ hưởng)*
     - `g` `--object-->` `b` `--instance-->` `Book` *(đối tượng bị tác động)*

---

## 3. Khung (Frames — Marvin Minsky, 1974 — Slides 25–27)

- **Ý tưởng (Slide 25)**: Tổ chức tri thức thành các **gói cấu trúc mức cao** gọi là **Khung (*Frames*)** *(giống từng khung hình trong cuộn phim — rất gần với khái niệm Lớp & Đối tượng trong Lập trình Hướng đối tượng OOP!)*.
- **Cấu tạo một Frame**: **`Frame name`** (tên khung) + danh sách các **`slots`** (các khe thuộc tính kèm giá trị mặc định / giá trị cụ thể).
- **Kế thừa & Ghi đè giá trị mặc định (*Inheritance & Overriding* — Slide 26)**:

```text
                [ Animals | Alive: T, Flies: F ]
                      ▲                  ▲
                     isa                isa
          [ Birds | Legs: 2,        [ Mammals | Legs: 4 ]
                    Flies: T ]          ▲            ▲
                 ▲                     isa          isa
                isa                 [ Cats ]     [ Bats | Legs: 2,
      [ Penguins | Flies: F ]          ▲                  Flies: T ]
            ▲                       instance         ▲
         instance                      │          instance
    [ Opus | Name: Opus,      [ Bill | Name: Bill,   [ Pat | Name: Pat ]
             Friend: Bill ]            Friend: Opus ]
```
  - **Cơ chế suy diễn**: Khi hỏi `Opus` có biết bay không (`Flies`)? Tìm trong khung `Opus` (không có) → lên `Penguins` thấy **`Flies: F`** *(ghi đè giá trị `Flies: T` của `Birds`!)* ⇒ `Opus` không biết bay! Tương tự, `Pat` thuộc `Bats` nên kế thừa `Alive: T` từ `Animals`, nhưng ghi đè `Legs: 2` và `Flies: T` thay cho `Mammals`!
- **Hệ thống lai (*Hybrid Systems* — Slide 27)**: Kết hợp thế mạnh của 2 trường phái:
  - **Thành phần Khung (*Frame component*)**: Định nghĩa hệ thuật ngữ, lớp khái niệm và quan hệ phân cấp (*predicates and terms*).
  - **Thành phần Logic vị từ (*Predicate calculus component*)**: Mô tả các đối tượng cá thể và các luật suy diễn phức tạp.

---

## 4. Đồ thị Khái niệm (Conceptual Graphs — John F. Sowa, 1984 — Slides 28–41)

### 4.1. Bản chất & Cú pháp Đồ thị Khái niệm đơn (Slides 28–30)
- **Định nghĩa (Slide 28)**: **Đồ thị Khái niệm (`CG`) = Đồ thị Tồn tại của Peirce (`EGs`) + Mạng Ngữ nghĩa (`Semantic Networks`)**.
- **Cấu trúc 2 loại nút chuẩn (Slide 30)**:
  - **Hình chữ nhật `[Type : Referent]`** = **Khái niệm (*Concept*)**:
    - `Type`: kiểu/lớp khái niệm (VD: `CAT`, `MAT`).
    - `Referent`: tham chiếu — có thể là **cá thể cụ thể (*individual referent*)** như `tuna`, hoặc **tham chiếu tổng quát (*generic referent*)** ký hiệu `*` (tương ứng $\exists$ — *"một cái nào đó"*).
  - **Hình bầu dục `(Relation)`** = **Quan hệ (*Relation*)**, nối với các khái niệm qua các cung đánh số thứ tự `1, 2, ...`.
  - **Ví dụ Slide 30**:
    `[CAT: tuna] —1— (On) —2— [MAT: *]`
    *(Đọc: "Con mèo Tuna đang ở trên một tấm thảm nào đó" — tương đương $\exists x: \text{CAT}(\text{tuna}) \wedge \text{MAT}(x) \wedge \text{On}(\text{tuna}, x)$.)*

### 4.2. Bản thể học (*Ontology* — Slides 31–36)
- **Định nghĩa (Slide 31)**:
  - Triết học: Nghiên cứu về sự tồn tại (*study of "being"*).
  - Trong AI (Sowa 2000 / Passin 2004): Là **danh mục có cấu trúc phân cấp rõ ràng về tất cả các kiểu thực thể và quan hệ được giả định tồn tại trong một miền quan tâm**.
- **Phân tầng Ontology (Slides 32–36)**:
  - **Phạm trù mức cao (*Top-level categories*)**: Phân loại tổng quát nhất (VD: *Phạm trù Aristotle* Slide 33: `Being` → `Substance` / `Accident` → `Property`, `Relation`...).
  - **Phạm trù chuyên miền (*Domain-specific*)**: Chi tiết cho một lĩnh vực cụ thể (VD: *Địa lý* Slide 34: `Geographical-Feature` → `Area / Point / Line` → `Country, Mountain, River, Road...`).
  - **Gắn quan hệ lên Ontology (Slides 35–36)**: Định nghĩa quan hệ tổng quát ở tầng trên (`[ANIMAL] — (Eat) — [FOOD]`) sẽ tự động áp dụng hợp lệ cho các lớp con cụ thể bên dưới (`[PERSON: john] — (Eat) — [CAKE: *]`).

### 4.3. Phép chiếu Đồ thị Khái niệm (*CG Projection* — Slide 37)
Là phép toán cốt lõi dùng để **so khớp tri thức / kiểm tra suy diễn** giữa đồ thị tổng quát $u$ và đồ thị cụ thể $v$:
```text
Đồ thị tổng quát u:   [PERSON: john] —1— (Has-Relative) —2— [PERSON: *]
                            │                  │                  │   (Projection)
                            ▼                  ▼                  ▼
Đồ thị cụ thể v:      [PERSON: john] —1—   (Has-Wife)   —2— [WOMAN: mary]
```
- **Điều kiện chiếu hợp lệ**: Mọi kiểu khái niệm & quan hệ của $v$ phải là **lớp con (hoặc bằng)** kiểu tương ứng của $u$ trong Ontology (`Has-Wife ≤ Has-Relative`, `WOMAN ≤ PERSON`), và tham chiếu tổng quát `*` có thể thay bằng cá thể cụ thể (`mary`). Khi chiếu được $u \to v$, ta biết **$v$ chuyên biệt hơn $u$** (tức $v \models u$: *John có vợ là Mary suy ra John có một người thân*).

### 4.4. Đồ thị Khái niệm lồng nhau (*Nested Conceptual Graphs* — Slides 38–41)
Kết hợp hộp ngữ cảnh (kế thừa từ vòng cắt của Peirce) để biểu diễn phủ định, lượng từ phổ quát và logic tình thái:
1. **Phủ định (Slide 38)**: *"It is not true that cat Tuna is on a mat."*
   - Đặt đồ thị `[CAT: tuna] — (On) — [MAT: *]` vào trong một **khung phủ định `¬`** (hoặc nối quan hệ `(Neg)`).
2. **Lượng từ phổ quát $\forall$ + Đường đồng tham chiếu (*Coreference link* — Slide 39)**: *"Every cat is on a mat."*
   - Tương đương $\neg\exists x: (\text{CAT}(x) \wedge \neg(\exists y: \text{MAT}(y) \wedge \text{On}(x, y)))$:
   - Vẽ 2 khung phủ định `¬` lồng nhau: khung ngoài chứa `[CAT: *]`, khung trong chứa `[CAT: *] — (On) — [MAT: *]`, nối 2 hộp `CAT` bằng **đường nét đứt đồng tham chiếu (*coreference link*)** để chỉ cùng 1 con mèo!
3. **Logic tình thái & Thời gian (Slide 40)**: *"Julian could not fly to Mars."*
   - Khung phủ định `¬` bọc ngoài tình thái `(Poss)` bọc ngoài `[PERSON: julian] — (Fly-To) — [PLANET: mars]`, kèm nhãn thời gian `(Past)` gắn vào ngữ cảnh.
4. **Ngữ cảnh niềm tin / ý định lồng nhau (Slide 41)**: *"Tom believes that Mary wants to marry a sailor."*
   - *(Lưu ý sửa lỗi trên Slide 41: Slide 41 bị dán nhầm lại hình của Slide 40!)*
   - Biểu diễn đúng cần 2 khung lồng nhau: `[PERSON: Tom] — (Believes) — [PROPOSITION: [PERSON: Mary] — (Wants) — [SITUATION: [PERSON: Mary] — (Marry) — [SAILOR: *]]]` (có đường đồng tham chiếu nối 2 hộp `Mary`).

---

## 5. Giải mẫu chuẩn thi CO3061: Chứng minh bằng Đồ thị Tồn tại

> [!TIP]
> **Chiến thuật 4 bước giải mọi câu Đồ thị tồn tại ($KB \models \alpha$) trong đề thi CO3061:**
> 1. **Đổi từng câu trong $KB$** sang vòng cắt và đặt tất cả cạnh nhau ở **vùng 0 (chẵn)**: nhớ $P \Rightarrow Q$ là `( P ( Q ) )`, còn $P \vee Q$ là `( ( P ) ( Q ) )`.
> 2. **Xác định trước hình dạng vòng cắt của $\alpha$** cần biến đổi tới.
> 3. **Dùng `Iteration` + `Deiteration` + `Double negation`** để rút gọn dần (đặc biệt: nếu ở vùng 0 có sự kiện đơn `P`, lập tức dùng `Deiteration` xóa mọi bản sao `P` nằm trong các vòng cắt khác!).
> 4. **Cuối cùng dùng `Erasure` ở vùng chẵn (vùng 0, vùng 2...)** để xóa hết các đồ thị thừa cho đến khi chỉ còn đúng hình vẽ của $\alpha$!

### Bài mẫu 1 — Câu 5 Đề HK232 *(Chứng minh luật phân giải)*
**Đề bài**: Dùng đồ thị tồn tại để chứng minh $KB = \{A \vee \neg B,\; C \vee B\} \models A \vee C$.

- **Biểu diễn $KB$**:
  - $A \vee \neg B \equiv \neg(\neg A \wedge B) \implies$ `( ( A )  B )`
  - $C \vee B \equiv \neg(\neg C \wedge \neg B) \implies$ `( ( C )  ( B ) )`
- **Đích cần đạt**: $A \vee C \equiv \neg(\neg A \wedge \neg C) \implies$ **`( ( A )  ( C ) )`**.

**Các bước biến đổi:**
1. **Khởi đầu** *(vùng 0)*:
   `( ( A )  B )    ( ( C )  ( B ) )`
2. **`Iteration`**: Chép `( ( A ) B )` từ vùng 0 vào sâu trong vòng `( B )` *(vùng 2)* của đồ thị thứ 2:
   `( ( A )  B )    ( ( C )  ( B   ( ( A )  B ) ) )`
3. **`Deiteration`**: Trong `( ( A ) B )` mới chép *(vùng 3)* có `B`, mà ở vùng 2 bao ngoài nó đã có bản sao `B` ⇒ xóa `B` bên trong đi:
   `( ( A )  B )    ( ( C )  ( B   ( ( A ) ) ) )`
4. **`Double negation`**: Xóa 2 vòng cắt lồng sát nhau quanh `A` (`( ( A ) )` → `A`):
   `( ( A )  B )    ( ( C )  ( B  A ) )`
5. **`Erasure` (ở vùng chẵn)**:
   - `B` trong `( B A )` nằm ở **vùng 2 (chẵn)** ⇒ xóa `B`!
   - Toàn bộ đồ thị đầu `( ( A ) B )` nằm ở **vùng 0 (chẵn)** ⇒ xóa luôn!
   - Còn lại: **`( ( C )  ( A ) )`** $\equiv C \vee A \equiv A \vee C$ ⇒ **ĐPCM!**

---

### Bài mẫu 2 — Câu 4 Đề HK231 *(Dạng suy diễn dây chuyền Modus Ponens)*
**Đề bài**: Dùng đồ thị tồn tại để chứng minh $KB = \{P,\; (P \wedge Q) \to R,\; (S \vee T) \to Q,\; T\} \models R$.

- **Biểu diễn $KB$ (vùng 0)**:
  - `P` và `T`
  - $(P \wedge Q) \to R \equiv \neg(P \wedge Q \wedge \neg R) \implies$ `( P  Q  ( R ) )`
  - $(S \vee T) \to Q \equiv \neg(\neg(\neg S \wedge \neg T) \wedge \neg Q) \implies$ `( ( ( S )  ( T ) )  ( Q ) )`
- **Đích cần đạt**: **`R`**.

**Các bước biến đổi:**
1. **Khởi đầu** *(vùng 0)*:
   `P   T   ( P  Q  ( R ) )   ( ( ( S )  ( T ) )  ( Q ) )`
2. **`Deiteration`**: Vì `T` đã có ở vùng 0, xóa `T` nằm ở vùng 3 trong `( T )` *(để lại vòng cắt rỗng `( )`)*:
   `P   T   ( P  Q  ( R ) )   ( ( ( S )  ( ) )  ( Q ) )`
3. **`Erasure` (vùng 2 — chẵn)**: Trong `( ( S ) ( ) )` *(vùng 2 là vùng chẵn!)*, xóa `( S )`:
   `P   T   ( P  Q  ( R ) )   ( ( ( ) )  ( Q ) )`
4. **`Double negation`**: Trong vùng 1 có 2 vòng cắt lồng sát nhau `( ( ) )` (không có gì ở giữa) ⇒ xóa bỏ cả 2 vòng đó:
   `P   T   ( P  Q  ( R ) )   ( ( Q ) )`
5. **`Double negation`**: Xóa 2 vòng cắt lồng sát nhau quanh `Q` (`( ( Q ) )` → `Q`):
   `P   T   Q   ( P  Q  ( R ) )`
6. **`Deiteration`**: Vì `P` và `Q` đã có ở vùng 0, xóa `P` và `Q` bên trong `( P Q ( R ) )`:
   `P   T   Q   ( ( R ) )`
7. **`Double negation`**: Xóa 2 vòng cắt lồng sát nhau quanh `R`:
   `P   T   Q   R`
8. **`Erasure` (vùng 0 — chẵn)**: Xóa `P`, `T`, `Q` ở vùng 0 ⇒ còn lại duy nhất **`R`** ⇒ **ĐPCM!**

---

### Bài đọc thêm (Slide 42)
- Sowa, J. F. (2000), *Knowledge Representation: Logical, Philosophical, and Computational Foundations* (Section 1.1: History of logic).
- Way, E. C. (1994), *Conceptual Graphs – Past, Present, and Future*, Procs. of ICCS'94.
