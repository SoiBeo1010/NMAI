# Bài Giảng Tóm Tắt Chi Tiết: Chương 6 (Biểu Diễn Tri Thức) & Chương 7 (Sử Dụng Logic)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ hai bộ slide môn **Nhập môn Trí tuệ Nhân tạo (CO3061 — CSE HCMUT)**:
> - **Chương 6**: [Chapter_6_KB.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_6_KB.pdf) (9 trang — *Knowledge Representation*)
> - **Chương 7**: [Chapter_7_Logic.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_7_Logic.pdf) (43 trang — *Using Logic*, giáo trình gốc: *Artificial Intelligence*, Chương 5, Elaine Rich & Kevin Knight)
>
> Toàn bộ các ví dụ để trống lời giải trên slide (như *Is Marcus alive?*, *Resolution Logic Mệnh đề*, *Chứng minh `hate(Marcus, Caesar)`*, *Question Answering*, và *bài mẫu chuẩn đề thi HK242*) đều đã được giải chi tiết từng bước!

---

## Bức tranh tổng thể Chương 6 & Chương 7

Từ Chương 2 đến Chương 5, ta giải quyết bài toán chủ yếu bằng **tìm kiếm và lập kế hoạch**. Bắt đầu từ **Chương 6**, ta bước sang trụ cột thứ hai của AI: **Biểu diễn Tri thức và Suy diễn (*Knowledge Representation & Reasoning — KR&R*)** — làm sao mã hóa tri thức của con người vào máy tính để máy tự rút ra kết luận mới.

- **Chương 6 (Biểu diễn Tri thức)**: Nêu bản chất của ánh xạ giữa *Sự thật* và *Biểu diễn*, chứng minh chọn đúng biểu diễn có thể biến bài toán cực khó thành siêu dễ (*Bàn cờ khuyết 2 góc*).
- **Chương 7 (Sử dụng Logic)**: Cung cấp ngôn ngữ hình thức kinh điển nhất để biểu diễn và suy diễn — **Logic Vị từ (FOL)**, **Hợp nhất (Unification)**, **9 bước chuyển dạng chuẩn CNF**, **Phản chứng – Phân giải (Resolution)**, **Trả lời câu hỏi (Question Answering)** và **PROLOG**. *(Chiếm 1 câu tự luận chắc chắn ~2 điểm ở 6/8 đề thi CO3061!)*

---
---

# CHƯƠNG 6: BIỂU DIỄN TRI THỨC (KNOWLEDGE REPRESENTATION)

## 1. Biểu diễn và Ánh xạ (Representation and Mapping — Slides 2–6)

Để máy tính suy luận được về thế giới thực, ta phải phân biệt rõ **2 tầng riêng biệt** (Slide 2):
- **Sự thật (*Facts*)**: Những chân lý, đối tượng, mối quan hệ tồn tại trong thế giới thực mà ta muốn mô tả.
- **Biểu diễn của sự thật (*Representations of facts*)**: Cấu trúc ký hiệu lưu bên trong máy tính mà chương trình có thể thao tác, tính toán được.

### Sơ đồ ánh xạ kinh điển (Slide 3)

```text
   ┌────────────────┐     desired real reasoning     ┌────────────────┐
   │  Initial facts │ - - - - - - - - - - - - - - -> │  Final facts   │
   └───────┬────────┘      (suy luận mong muốn       └───────▲────────┘
           │                trong thế giới thực)             │
  forward  │                                                 │ backward
  mapping  │ (mã hóa vào máy)            (dịch ngược ra      │ mapping
           ▼                              ngôn ngữ người)    │
   ┌────────────────────────┐   operation of program   ┌─────────────────────────┐
   │ Internal representations│ ───────────────────────► │ Internal representations│
   │    of initial facts     │   (chương trình chạy    │     of final facts      │
   └────────────────────────┘      suy diễn nội bộ)    └─────────────────────────┘
```

- **Ví dụ minh họa (Slides 4–5)**:
  - *Initial facts (Thế giới thực)*: *"Spot is a dog."* + *"Every dog has a tail."*
  - *Forward mapping (Mã hóa sang Logic vị từ)*: `dog(Spot)` và `∀x: dog(x) → hastail(x)`.
  - *Operation of program (Máy tính suy diễn)*: Rút ra `hastail(Spot)`.
  - *Backward mapping (Dịch ngược ra tiếng người)*: *"Spot has a tail."*

### Hai nguyên lý cốt lõi (Slide 6)
1. **Ánh xạ sự thật → biểu diễn KHÔNG phải 1–1 (*not one-to-one*)**: Một sự thật ngoài đời có thể được biểu diễn theo rất nhiều cách khác nhau (bằng logic, bảng số, đồ thị, ma trận...).
2. **Biểu diễn tốt có thể biến một chương trình suy diễn khó thành tầm thường (*Good representation can make a reasoning program trivial*)**!

---

## 2. Ví dụ kinh điển: Bàn cờ khuyết 2 góc (*The Mutilated Checkerboard Problem* — Slides 7–8)

- **Đề bài (Slide 7)** *(slide gõ nhầm "Multilated" / "donimoes")*:
  Cho bàn cờ 8×8 (64 ô) bị cắt bỏ 2 ô ở **hai góc đối diện nhau** (còn lại **62 ô**). Hỏi có thể dùng **31 quân domino** (mỗi quân phủ đúng 2 ô kề nhau) để phủ kín hoàn toàn bàn cờ mà không chồng lên nhau và không tràn viền hay không?
- **Nếu chọn biểu diễn TỆ (lưu tọa độ 62 ô rồi dùng tìm kiếm thử đặt domino)**:
  - Số cách thử đặt domino bùng nổ tổ hợp khổng lồ — chương trình chạy rất lâu mới kết luận được là vô nghiệm!
- **Nếu chọn biểu diễn TỐT (tô màu bàn cờ trắng–đen — Slide 8)**:
  - Trên bàn cờ vua, **hai góc đối diện luôn CÙNG MÀU** (cùng màu đen).
  - Bàn cờ chuẩn có 32 ô đen & 32 ô trắng ⇒ sau khi cắt bỏ 2 góc đen, bàn cờ khuyết chỉ còn:
    - **Số ô đen = `30`**
    - **Số ô trắng = `32`**
  - Mỗi quân domino luôn phủ 2 ô kề nhau ⇒ luôn phủ đúng **1 ô đen + 1 ô trắng**.
  - Do đó, 31 quân domino bất kỳ chỉ phủ được đúng **31 ô đen và 31 ô trắng** ≠ (`30` đen, `32` trắng).
  - ⇒ **Kết luận ngay lập tức: KHÔNG THỂ PHỦ ĐƯỢC!** *(Từ bài toán tìm kiếm bùng nổ thành phép đếm lớp 1 chỉ nhờ chọn đúng cách biểu diễn!)*

- **Bài đọc thêm (Slide 9)**: R. Davis, H. Shrobe, P. Szolovits (1993), *"What is a knowledge representation?"*

---
---

# CHƯƠNG 7: SỬ DỤNG LOGIC (USING LOGIC)

## 1. Từ Logic Mệnh đề sang Logic Vị từ (Slides 2–18)

### 1.1. Logic Mệnh đề (*Propositional Logic* — Slides 2–3)
- Dùng các ký hiệu nguyên tử để biểu diễn các sự thật đơn lẻ:
  - *"It is raining"* → `RAINING`
  - *"If it is raining, then it is not sunny"* → `RAINING → ¬SUNNY`
- **Hạn chế lớn nhất (Slide 3)**: **Không biểu diễn được đối tượng (*objects*) và lượng từ (*quantification*: mọi $\forall$, tồn tại $\exists$)**. Ví dụ muốn nói *"Mọi con chó đều có đuôi"* thì Logic mệnh đề buộc phải liệt kê vô số mệnh đề riêng lẻ cho từng con chó!

### 1.2. Logic Vị từ (*Predicate Logic / First-Order Logic — FOL*, Slides 4–14)
Khắc phục triệt để hạn chế trên bằng **đối tượng/hằng**, **biến**, **hàm**, **vị từ (quan hệ)** và **2 lượng từ** $\forall$ (*với mọi*), $\exists$ (*tồn tại*).

#### Ví dụ kinh điển: Marcus & Caesar (Slides 5–13)

| STT | Câu tiếng Anh (Slide 5) | Biểu diễn Logic Vị từ (Slides 6–13) |
| :-: | :--- | :--- |
| 1 | Marcus was a man. | `man(Marcus)` |
| 2 | Marcus was a Pompeian. | `Pompeian(Marcus)` |
| 3 | All Pompeians were Romans. | $\forall x: \text{Pompeian}(x) \to \text{Roman}(x)$ |
| 4 | Caesar was a ruler. | `ruler(Caesar)` |
| 5 | All Romans were either loyal to Caesar or hated him. *(Slide 5 ghi Pompeians, Slide 10 & 35 viết Roman)* | **Inclusive-OR** *(hoặc, có thể cả hai)*:<br>$\forall x: \text{Roman}(x) \to \text{loyalto}(x, \text{Caesar}) \vee \text{hate}(x, \text{Caesar})$<br>**Exclusive-OR** *(chỉ 1 trong 2)*:<br>$\forall x: \text{Roman}(x) \to (\text{loyalto}(x, \text{Caesar}) \wedge \neg\text{hate}(x, \text{Caesar})) \vee (\neg\text{loyalto}(x, \text{Caesar}) \wedge \text{hate}(x, \text{Caesar}))$ |
| 6 | Everyone is loyal to someone. | $\forall x\,\exists y: \text{loyalto}(x, y)$ |
| 7 | People only try to assassinate rulers they are not loyal to. | $\forall x\,\forall y: \text{person}(x) \wedge \text{ruler}(y) \wedge \text{tryassassinate}(x, y) \to \neg\text{loyalto}(x, y)$ |
| 8 | Marcus tried to assassinate Caesar. | `tryassassinate(Marcus, Caesar)` |

> [!IMPORTANT]
> **Ba lưu ý cực kỳ quan trọng khi dịch sang FOL (rất hay bị mất điểm khi đi thi!):**
> 1. **Cặp lượng từ – phép nối chuẩn**:
>    - **$\forall$ luôn đi với $\to$**: *"Mọi sinh viên đều học AI"* = $\forall x: \text{SV}(x) \to \text{HocAI}(x)$ *(KHÔNG viết $\forall x: \text{SV}(x) \wedge \text{HocAI}(x)$, vì câu đó nghĩa là "mọi thứ trên đời đều là sinh viên"!)*.
>    - **$\exists$ luôn đi với $\wedge$**: *"Có sinh viên giỏi Toán"* = $\exists x: \text{SV}(x) \wedge \text{GioiToan}(x)$ *(KHÔNG viết $\exists x: \text{SV}(x) \to \text{GioiToan}(x)$, vì chỉ cần 1 hòn đá không phải sinh viên cũng làm câu kéo theo đó đúng!)*.
> 2. **Thứ tự lượng từ làm đổi hẳn nghĩa câu (Slide 11)**:
>    - $\forall x\,\exists y: \text{loyalto}(x, y)$: *Mỗi người đều trung thành với một ai đó* (người này có thể trung thành với A, người kia trung thành với B).
>    - $\exists y\,\forall x: \text{loyalto}(x, y)$: *Tồn tại một người đặc biệt duy nhất mà TẤT CẢ mọi người đều trung thành với người đó*!
> 3. **Tri thức hiển nhiên bị ẩn (*Obvious information* — Slides 14–15)**:
>    - Ở Slide 14, để trả lời *"Was Marcus loyal to Caesar?"*, ta có `man(Marcus)`, `ruler(Caesar)`, `tryassassinate(Marcus, Caesar)`, nhưng Luật 7 lại yêu cầu **`person(x)`** chứ không phải `man(x)`!
>    - Máy tính **không tự hiểu** "đàn ông là con người" ⇒ ta bắt buộc phải bổ sung luật nền: **$\forall x: \text{man}(x) \to \text{person}(x)$** mới suy ra được $\neg\text{loyalto}(\text{Marcus}, \text{Caesar})$!

#### Bốn thách thức khi biểu diễn bằng FOL (Slide 15)
1. Ngôn ngữ tự nhiên thường **nhập nhằng (*ambiguous*)** (VD: "hoặc" là inclusive-or hay exclusive-or? Câu 6 có 2 cách hiểu lượng từ).
2. Thường có **nhiều cách chọn biểu diễn** khác nhau.
3. Các **thông tin hiển nhiên** với con người vẫn phải khai báo tường minh cho máy tính mới suy diễn được.
4. Ta không phải lúc nào cũng biết trước nên đi chứng minh $P$ hay $\neg P$.

#### Ví dụ suy diễn theo thời gian: *"Is Marcus alive?"* (Slides 16–18)
1. `Pompeian(Marcus)`
2. *"All Pompeians died when the volcano erupted in 79 A.D."*:<br>
   $\text{erupted}(\text{volcano}, 79) \wedge \forall x: \text{Pompeian}(x) \to \text{died}(x, 79)$
3. *"It is now 2008 A.D."* → $\text{now} = 2008$
4. **Các luật nền cần bổ sung để máy suy diễn được**:
   - Đã chết ở thời điểm $t_1$ thì tại mọi thời điểm $t_2 > t_1$ đều ở trạng thái đã chết (Slide 18):
     $$\forall x\,\forall t_1\,\forall t_2: \text{died}(x, t_1) \wedge \text{greater-than}(t_2, t_1) \to \text{dead}(x, t_2)$$
   - Liên hệ chết và sống: $\forall x\,\forall t: \text{dead}(x, t) \to \neg\text{alive}(x, t)$ và sự kiện $\text{greater-than}(2008, 79)$.
   - **Suy ra**: `Pompeian(Marcus)` $\to$ `died(Marcus, 79)` $\to$ `dead(Marcus, 2008)` $\to$ **`¬alive(Marcus, 2008)`** *(Marcus không còn sống!)*.

---

## 2. Phương pháp Phản chứng – Phân giải (Resolution — Slides 19–36)

Được J. A. Robinson đề xuất năm 1965, **Phân giải (*Resolution*)** là thuật toán suy diễn tự động **nổi tiếng nhất và ra thi nhiều nhất** của Logic.

### 2.1. Hai ý tưởng nền tảng (Slides 20–22)
1. **Nguyên lý Phản chứng (*Proof by Refutation*)**:
   $$KB \models \alpha \iff KB \wedge \neg \alpha \models \text{false}\; (\square)$$
   *(Muốn chứng minh $\alpha$ đúng từ cơ sở tri thức $KB$, ta **giả sử điều ngược lại $\neg\alpha$ đúng**, thêm $\neg\alpha$ vào $KB$, rồi suy diễn cho tới khi nảy sinh **mâu thuẫn / mệnh đề rỗng $\square$**!)*
2. **Luật Phân giải (*Resolution Rule*)**:
   $$(\alpha \vee \neg \beta) \wedge (\gamma \vee \beta) \implies (\alpha \vee \gamma)$$
   *(Hai mệnh đề chứa 1 cặp vị từ đối lập $\beta$ và $\neg\beta$ sẽ triệt tiêu cặp đó và gộp phần còn lại thành mệnh đề mới — gọi là **resolvent**. Đặc biệt: từ $P$ và $\neg P$ suy ra **$\square$**!)*
3. **Tính chất lý thuyết (Slide 22)**: Phản chứng – Phân giải có tính **đúng đắn (*sound*)** và **đầy đủ phản chứng (*refutation-complete*)** (nếu $KB \models \alpha$ thì chắc chắn tìm được đường dẫn về $\square$).

---

### 2.2. Phân giải trong Logic Mệnh đề (Slides 23–24)

**Thuật toán 3 bước (Slide 23):**
1. Chuyển toàn bộ các câu trong $KB$ sang **dạng chuẩn mệnh đề (CNF / Clause form)** → thu được tập $S$.
2. **Phủ định $\alpha$** thành $\neg\alpha$, chuyển sang CNF, rồi thêm vào $S$.
3. Lặp cho đến khi tìm ra **mâu thuẫn ($\square$)** hoặc không sinh thêm được mệnh đề mới nào:
   - Chọn 2 mệnh đề có dạng $(\alpha \vee \neg P)$ và $(\gamma \vee P)$.
   - Phân giải sinh mệnh đề mới $(\alpha \vee \gamma)$ và thêm vào $S$.

#### Giải chi tiết Ví dụ Slide 24
- **Đề**: $KB = \{P,\; (P \wedge Q) \to R,\; (S \vee T) \to Q,\; T\}$. Chứng minh $\alpha = R$.
- **Bước 1 — Chuyển $KB$ sang CNF**:
  1. $P$
  2. $(P \wedge Q) \to R \equiv \neg(P \wedge Q) \vee R \equiv \mathbf{\neg P \vee \neg Q \vee R}$
  3. $(S \vee T) \to Q \equiv \neg(S \vee T) \vee Q \equiv (\neg S \wedge \neg T) \vee Q \equiv (\neg S \vee Q) \wedge (\neg T \vee Q)$
     Tách thành 2 mệnh đề riêng: **(3a)** $\mathbf{\neg S \vee Q}$ và **(3b)** $\mathbf{\neg T \vee Q}$
  4. $T$
- **Bước 2 — Phủ định mục tiêu $\alpha = R$**:
  5. **$\neg R$**
- **Bước 3 — Vẽ cây Phản chứng – Phân giải**:

```text
      (5) ¬R         (2) ¬P ∨ ¬Q ∨ R
         \                 /
          (6) ¬P ∨ ¬Q          (1) P
                \               /
                 (7) ¬Q            (3b) ¬T ∨ Q
                     \                 /
                      (8) ¬T       (4) T
                          \         /
                           □ (Mâu thuẫn!)
```
⇒ Suy ra $KB \models R$ (Điều phải chứng minh!).

---

### 2.3. Hợp nhất trong Logic Vị từ (*Unification* — Slides 25–30)

Trong Logic Vị từ, các vị từ có chứa **biến** (VD: `P(x)` và `¬P(a)`). Muốn phân giải hai vị từ trái dấu, ta phải tìm một **phép thế (*substitution*)** $\theta$ làm cho chúng trở nên **giống hệt nhau**:
$$\text{UNIFY}(p, q) = \theta \quad \text{sao cho} \quad \text{SUBST}(\theta, p) = \text{SUBST}(\theta, q)$$
*(Quy ước trên slide: `{Jane/x}` nghĩa là **thay biến `x` bằng `Jane`**.)*

#### Các ví dụ & 3 quy tắc vàng của Unification (Slides 27–30)

1. **Ví dụ hợp nhất cơ bản (Slide 27)**:
   - `UNIFY(knows(John, x), knows(John, Jane))` = **`{Jane/x}`**
   - `UNIFY(knows(John, x), knows(y, Leonid))` = **`{Leonid/x, John/y}`**
   - `UNIFY(knows(John, x), knows(y, mother(y)))` = **`{John/y, mother(John)/x}`** *(lưu ý: `y` thế thành `John` kéo theo `mother(y)` thành `mother(John)`, rồi thế vào `x`!)*
   - `UNIFY(knows(John, x), knows(x, Elizabeth))` = **`FAIL`** *(nếu dùng chung tên biến `x` thì `x` không thể đồng thời vừa là `John` vừa là `Elizabeth`!)*.
2. **Quy tắc 1 — Chuẩn hóa biến (*Standardization apart* — Slide 28)**:
   - Hai mệnh đề khác nhau phải dùng **tên biến riêng biệt** trước khi hợp nhất!
   - Đổi `x` trong `knows(x, Elizabeth)` thành `y` ⇒ `UNIFY(knows(John, x), knows(y, Elizabeth))` = **`{John/y, Elizabeth/x}`** *(Thành công!)*.
3. **Quy tắc 2 — Phép hợp nhất tổng quát nhất (*Most General Unifier — MGU*, Slide 29)**:
   - Khi hợp nhất `knows(John, x)` và `knows(y, z)`, có vô số phép thế thỏa mãn: `{John/y, John/x, John/z}`, `{John/y, Jane/x, Jane/z}`, `{John/y, v/x, v/z}`, `{John/y, z/x, Jane/v}`, và **`{John/y, z/x}`**.
   - Ta **luôn chọn MGU = `{John/y, z/x}`** *(hoặc `{John/y, x/z}`)* — tức là phép thế **ít ràng buộc nhất**, không tự ý gán biến thành hằng (`John`, `Jane`) khi không bắt buộc!
4. **Quy tắc 3 — Kiểm tra xuất hiện (*Occur check* — Slide 30)**:
   - `UNIFY(knows(x, x), knows(y, mother(y)))` = **`FAIL`**!
   - *Lý do*: khớp vị trí 1 cho `x = y`; khớp vị trí 2 cho `x = mother(y) = mother(x)` ⇒ một biến **không bao giờ được hợp nhất với một biểu thức có chứa chính nó** (sẽ sinh vòng lặp vô hạn `mother(mother(mother(...)))`)!

---

### 2.4. Quy trình 9 bước chuẩn chuyển FOL sang dạng chuẩn mệnh đề (*Conversion to Clause Form / CNF* — Slides 31–33)

> [!IMPORTANT]
> **Checklist 9 bước vàng (chép thẳng vào tài liệu giấy khi đi thi CO3061!):**

| Bước | Tên bước (Slide 33) | Công thức / Ví dụ minh họa (Slides 31–32) |
| :-: | :--- | :--- |
| **1** | **Khử phép kéo theo `→`** *(Eliminate $\to$)* | $P \to Q \equiv \neg P \vee Q$ *(nếu có $P \leftrightarrow Q$ thì đổi thành $(P \to Q) \wedge (Q \to P)$ trước)* |
| **2** | **Đẩy `¬` vào sát từng vị từ** *(Reduce scope of $\neg$)* | $\neg(P \vee Q) \equiv \neg P \wedge \neg Q$; $\;\neg(P \wedge Q) \equiv \neg P \vee \neg Q$<br>$\neg\forall x: P \equiv \exists x: \neg P$; $\;\neg\exists x: P \equiv \forall x: \neg P$; $\;\neg\neg P \equiv P$ |
| **3** | **Chuẩn hóa biến** *(Standardize variables)* | Mỗi lượng từ gắn một tên biến riêng:<br>$(\forall x: P(x)) \vee (\exists x: Q(x)) \equiv (\forall x: P(x)) \vee (\exists y: Q(y))$ |
| **4** | **Đưa toàn bộ lượng từ sang trái** *(Move quantifiers left)* | Giữ nguyên thứ tự tương đối của các lượng từ:<br>$(\forall x: P(x)) \vee (\exists y: Q(y)) \equiv \forall x\,\exists y: (P(x) \vee Q(y))$ |
| **5** | **Khử `∃` — Skolem hóa** *(Skolemization)* | - Không có $\forall$ đứng trước $\exists$: thay bằng **hằng Skolem** mới $c$: $\exists x: P(x) \equiv P(c)$<br>- Có $\forall x$ đứng trước $\exists y$: thay $y$ bằng **hàm Skolem** phụ thuộc mọi biến $\forall$ đứng trước nó: $\forall x\,\exists y: P(x, y) \equiv \forall x: P(x, f(x))$ |
| **6** | **Bỏ toàn bộ lượng từ `∀`** *(Drop $\forall$)* | $\forall x: P(x) \equiv P(x)$ *(mọi biến còn lại đều ngầm hiểu là lượng từ phổ quát $\forall$)* |
| **7** | **Đưa về hội của các tuyển (CNF)** | Dùng luật phân phối $\vee$ vào $\wedge$:<br>$(P \wedge Q) \vee R \equiv (P \vee R) \wedge (Q \vee R)$ |
| **8** | **Tách thành tập các mệnh đề (Clauses)** | Mỗi cụm nối nhau bằng dấu $\wedge$ tách thành **1 mệnh đề riêng**. |
| **9** | **Đổi tên biến riêng giữa các mệnh đề** *(Standardize apart)* | Đảm bảo 2 mệnh đề khác nhau không dùng chung tên biến (VD: đổi $x$ thành $x_1, x_2, \dots$). |

---

### 2.5. Giải trọn vẹn Ví dụ Marcus & Caesar (Slides 34–36)

**Đề bài**: Từ 8 câu về Marcus & Caesar (Slide 35) + luật hiển nhiên $\forall x: \text{man}(x) \to \text{person}(x)$, dùng Phản chứng – Phân giải chứng minh **`hate(Marcus, Caesar)`**.

#### Bước 1: Chuyển toàn bộ $KB$ sang dạng chuẩn CNF (sau 9 bước)
1. `man(Marcus)`
2. `Pompeian(Marcus)`
3. `¬Pompeian(x1) ∨ Roman(x1)`
4. `ruler(Caesar)`
5. `¬Roman(x2) ∨ loyalto(x2, Caesar) ∨ hate(x2, Caesar)`
6. `loyalto(x3, f(x3))` *(từ $\forall x\,\exists y: \text{loyalto}(x, y)$ — Skolem hóa $y$ thành hàm $f(x_3)$!)*
7. `¬person(x4) ∨ ¬ruler(y4) ∨ ¬tryassassinate(x4, y4) ∨ ¬loyalto(x4, y4)`
8. `tryassassinate(Marcus, Caesar)`
9. `¬man(x5) ∨ person(x5)` *(luật nền hiển nhiên)*

#### Bước 2: Phủ định câu cần chứng minh
10. **`¬hate(Marcus, Caesar)`**

#### Bước 3: Cây Phản chứng – Phân giải
- **(10) + (5)** với `{Marcus/x2}` $\implies$ **(11)** `¬Roman(Marcus) ∨ loyalto(Marcus, Caesar)`
- **(11) + (3)** với `{Marcus/x1}` $\implies$ **(12)** `¬Pompeian(Marcus) ∨ loyalto(Marcus, Caesar)`
- **(12) + (2)** $\implies$ **(13)** `loyalto(Marcus, Caesar)`
- **(13) + (7)** với `{Marcus/x4, Caesar/y4}` $\implies$ **(14)** `¬person(Marcus) ∨ ¬ruler(Caesar) ∨ ¬tryassassinate(Marcus, Caesar)`
- **(14) + (4)** $\implies$ **(15)** `¬person(Marcus) ∨ ¬tryassassinate(Marcus, Caesar)`
- **(15) + (8)** $\implies$ **(16)** `¬person(Marcus)`
- **(16) + (9)** với `{Marcus/x5}` $\implies$ **(17)** `¬man(Marcus)`
- **(17) + (1)** $\implies$ **$\square$ (Mâu thuẫn!)**

⇒ Kết luận: **`hate(Marcus, Caesar)` là ĐÚNG!**

---

## 3. Trả lời câu hỏi (Question Answering) & PROLOG (Slides 37–42)

### 3.1. Cách trả lời câu hỏi "Ai? Khi nào? Cái gì?" bằng Phân giải (Slide 37)

Đây chính là **dạng câu hỏi cực kỳ hay ra ở Câu 4 các đề thi gần đây (HK242, HK251)** — ví dụ: *"Tìm xem nguồn điện trên xe máy của ai chưa hỏng?"* hay *"Whom did Marcus hate?"*.

**Kỹ thuật chuẩn (*Answer Extraction*):**
- Ví dụ Câu 2 Slide 37: *"Whom did Marcus hate?"* — tức tìm đối tượng $x$ sao cho `hate(Marcus, x)` đúng ($\exists x: \text{hate}(\text{Marcus}, x)$).
- **Cách làm**:
  - Phủ định câu hỏi thành **`¬hate(Marcus, x)`** *(cách viết chuẩn sách giáo khoa: gắn thêm vị từ câu trả lời **`¬hate(Marcus, x) ∨ Ans(x)`** để theo dõi tự động giá trị thế vào `x`!)*.
  - Đưa vào phân giải giống hệt như chứng minh ở mục 2.5:
    - `¬hate(Marcus, x) ∨ Ans(x)` + `(5)` với **`{Marcus/x2, Caesar/x}`** $\implies$ `¬Roman(Marcus) ∨ loyalto(Marcus, Caesar) ∨ Ans(Caesar)`
    - Phân giải tiếp y hệt các bước (11)→(17) ở trên sẽ triệt tiêu sạch toàn bộ các vị từ còn lại, chỉ còn lại duy nhất **`Ans(Caesar)`** *(nếu không viết `Ans(x)` thì sẽ ra **$\square$** kèm phép thế `{Caesar/x}`)*.
  - ⇒ **Đáp án: Caesar!**

**Cách viết câu hỏi phủ định cho 4 câu còn lại trên Slide 37:**
- *1. When did Marcus die?* → Phủ định `∃t: died(Marcus, t)` ⇒ `¬died(Marcus, t) ∨ Ans(t)` → tìm ra `t = 79`.
- *3. Who tried to assassinate a ruler?* → Phủ định `∃x ∃y: ruler(y) ∧ tryassassinate(x, y)` ⇒ `¬ruler(y) ∨ ¬tryassassinate(x, y) ∨ Ans(x)` → tìm ra `x = Marcus`.
- *4. What happened in 79 A.D.?* → Phủ định `∃x: erupted(x, 79)` (hoặc các sự kiện năm 79) → `volcano erupted` / `Pompeians died`.
- *5. Did Marcus hate everyone?* → Câu hỏi là $\forall x: \text{hate}(\text{Marcus}, x)$ ⇒ phủ định là $\exists x: \neg\text{hate}(\text{Marcus}, x)$ ⇒ Skolem thành `¬hate(Marcus, c)` (với hằng Skolem $c$) — không dẫn tới $\square$ nên không chứng minh được là đúng!

---

### 3.2. Ngôn ngữ Logic PROLOG & 5 giới hạn quan trọng (Slides 38–42)

PROLOG là ngôn ngữ lập trình logic hiện thực cơ chế suy diễn phân giải, nhưng để chạy nhanh trong thực tế, PROLOG đánh đổi bằng **5 đặc điểm / hạn chế** sau (rất hay gặp ở câu hỏi lý thuyết / trắc nghiệm!):

| Đặc điểm của PROLOG | Ý nghĩa & Hệ quả (Slides 38–42) | Ví dụ minh họa trên slide |
| :--- | :--- | :--- |
| **1. Chỉ nhận Mệnh đề Horn (*Horn clauses*)** | Mỗi mệnh đề chỉ có **tối đa 1 vị từ khẳng định**: $H \leftarrow B_1, B_2, \dots, B_k$ (tương đương $H \vee \neg B_1 \vee \dots \vee \neg B_k$). Không viết trực tiếp được câu tuyển 2 khẳng định như $A \vee B$. | `loyalto(x, C) ∨ hate(x, C)` không phải mệnh đề Horn! |
| **2. Bỏ qua `occur-check`** | Để hợp nhất chạy nhanh hơn, PROLOG không kiểm tra biến xuất hiện trong chính nó ⇒ **Mất tính đúng đắn (*unsound*)**! | `test ← P(x, x)` và `P(x, f(x))`: PROLOG hợp nhất sai `x = f(x)` và kết luận `test` đúng! |
| **3. Suy diễn lùi + DFS (*Backward chaining with DFS*)** | Duyệt luật theo thứ tự từ trên xuống dưới theo chiều sâu ⇒ **Mất tính đầy đủ (*incomplete*)** vì dễ rơi vào vòng lặp vô hạn! | `P(x, y) ← Q(x, y)`, `P(x, x)`, `Q(x, y) ← Q(y, x)`: hỏi `P(a, a)` sẽ lặp vô tận ở `Q(a, a) → Q(a, a)` mà không xuống được `P(x, x)`! |
| **4. Toán tử cắt không an toàn (*Unsafe cut `!`*)** | Dấu `!` cấm PROLOG quay lui thử các nhánh thay thế trước `!` ⇒ **Mất tính đầy đủ (*incomplete*)** nếu nhánh sau `!` thất bại! | `A ← B, C`; `B ← D, !, E`; `D ←`: sau khi qua `D` gặp `!`, nếu `E` sai thì PROLOG không quay lui thử luật khác cho `B` hay `A`. |
| **5. Phủ định theo thất bại (*Negation as failure*)** | Kết luận `¬P` đúng nếu **không chứng minh được `P`** *(dựa trên giả thiết thế giới đóng — khác với phủ định logic chuẩn!)*. | Nếu cơ sở dữ liệu không có `fly(Tweety)`, PROLOG suy ra `¬fly(Tweety)`. |

---

## 4. Bài tập về nhà & Giải mẫu chuẩn đề thi CO3061 (Slide 43)

- **Homework (Slide 43)**: Làm bài tập **1–13, Chương 5**, sách *Artificial Intelligence* (Elaine Rich & Kevin Knight).

### Giải mẫu chuẩn phòng thi: Câu 4 Đề HK242 *(cấu trúc giống hệt Câu 4 Đề HK251!)*

> **Đề bài**:
> 1. Một xe máy cần xăng và hệ thống đánh lửa để khởi động.
> 2. Hệ thống đánh lửa cần nguồn điện để hoạt động.
> 3. Nguồn điện trên xe máy của An bị hỏng (không có điện).
> 4. Xe máy của Bình có thể khởi động.
>
> (a) Chuyển sang Logic vị từ, sau đó chuyển về dạng chuẩn CNF.
> (b) Dùng phản chứng – phân giải chứng minh: *Xe máy của An không thể khởi động*, và *Tìm xem nguồn điện trên xe máy của ai chưa hỏng*.

#### (a) Dịch sang FOL & Chuyển sang dạng chuẩn CNF

> [!WARNING]
> **Bẫy chết người hay gặp nhất ở đề Bách Khoa**: Câu *"A **cần** B để hoạt động"* là **điều kiện CẦN** — phải viết chiều **`HoatDong(x) → CoB(x)`** *(nghĩa là nếu hoạt động được thì chắc chắn phải có B; ngược lại nếu B hỏng thì không hoạt động được!)* — **tuyệt đối KHÔNG viết ngược `CoB(x) → HoatDong(x)`!**

Định nghĩa vị từ (với $x$ là xe máy của người $x$): `KhoiDong(x)` (khởi động được), `CoXang(x)` (có xăng), `DanhLua(x)` (hệ thống đánh lửa hoạt động), `NguonDien(x)` (nguồn điện chưa hỏng / có điện).

1. $\forall x: \text{KhoiDong}(x) \to \text{CoXang}(x) \wedge \text{DanhLua}(x)$
   - Khử $\to$: $\neg\text{KhoiDong}(x) \vee (\text{CoXang}(x) \wedge \text{DanhLua}(x))$
   - Phân phối & tách mệnh đề:
     - **(1a)** `¬KhoiDong(x1) ∨ CoXang(x1)`
     - **(1b)** `¬KhoiDong(x2) ∨ DanhLua(x2)`
2. $\forall x: \text{DanhLua}(x) \to \text{NguonDien}(x)$
   - CNF: **(2)** `¬DanhLua(x3) ∨ NguonDien(x3)`
3. `¬NguonDien(An)` → CNF: **(3)** `¬NguonDien(An)`
4. `KhoiDong(Binh)` → CNF: **(4)** `KhoiDong(Binh)`

#### (b1) Chứng minh: *"Xe máy của An không thể khởi động"* (`¬KhoiDong(An)`)
- Phủ định câu cần chứng minh: **(5)** `KhoiDong(An)`
- Phân giải:
  - **(5) + (1b)** với `{An/x2}` $\implies$ **(6)** `DanhLua(An)`
  - **(6) + (2)** với `{An/x3}` $\implies$ **(7)** `NguonDien(An)`
  - **(7) + (3)** $\implies$ **$\square$ (Mâu thuẫn!)**
- ⇒ Kết luận: **Xe máy của An không thể khởi động.**

#### (b2) Tìm xem: *"Nguồn điện trên xe máy của ai chưa hỏng?"* ($\exists y: \text{NguonDien}(y)$)
- Phủ định câu hỏi: **(8)** `¬NguonDien(y)` *(hoặc viết `¬NguonDien(y) ∨ Ans(y)`)*
- Phân giải:
  - **(8) + (2)** với `{y/x3}` $\implies$ **(9)** `¬DanhLua(y)`
  - **(9) + (1b)** với `{y/x2}` $\implies$ **(10)** `¬KhoiDong(y)`
  - **(10) + (4)** với **`{Binh/y}`** $\implies$ **$\square$ (Mâu thuẫn!)** *(với phép thế `y = Binh`)*
- ⇒ Kết luận: **Nguồn điện trên xe máy của Bình chưa hỏng!**
