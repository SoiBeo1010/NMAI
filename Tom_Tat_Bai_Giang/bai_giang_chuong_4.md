# Bài Giảng Tóm Tắt Chi Tiết: Chương 4 — Chơi Trò Chơi Đối Kháng (Game Playing)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_4_turnbased.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_4_turnbased.pdf) (32 trang — giáo trình gốc: *Artificial Intelligence*, Chương 12, Elaine Rich & Kevin Knight).
>
> Các khái niệm chỉ nêu tiêu đề trên slide (như *Credit assignment problem*, 5 kỹ thuật *Additional Refinements*, và ký hiệu bị lỗi font ở Slide 24) đều đã được giải thích đầy đủ và trực quan.

---

## Bức tranh tổng thể Chương 4

Ở Chương 2 và Chương 3, chỉ có **một mình ta** đi tìm đường đến đích (bài toán 1 người chơi — *one-person game*). Sang Chương 4, ta bước sang **trò chơi 2 người đối kháng theo lượt (*two-person turn-based games*)** như Cờ vua, Cờ ca-rô, Cờ vây — nơi mỗi khi ta đi một nước, **đối thủ sẽ chủ động chọn nước đi làm hại ta nhất**.

Chương gồm 4 phần chính:
1. **Tổng quan (Overview)**: Tại sao game khó và cần 2 công cụ gì?
2. **Tìm kiếm Minimax (Minimax Search)**: Cách suy nghĩ "mình chọn max, địch chọn min" và kỹ thuật gộp hàm *Negamax*.
3. **Cắt tỉa Alpha-Beta (Alpha-Beta Cutoffs)**: Cách bỏ qua hàng loạt nhánh thừa mà vẫn giữ kết quả chính xác 100%.
4. **Các cải tiến bổ sung (Additional Refinements)**: 5 kỹ thuật thực chiến giúp AI chơi game mạnh hơn.

---

## 1. Tổng quan về Game Playing (Slides 3–9)

### 1.1. Niềm tin ban đầu vs. Thực tế bùng nổ tổ hợp (Slides 3–4)
- **Niềm tin cũ (*Old beliefs*)**:
  - Trò chơi là bài toán có luật rõ ràng, dễ đánh giá thắng/thua.
  - Người ta từng tưởng game không cần nhiều tri thức và có thể giải dễ dàng bằng tìm kiếm trực tiếp.
- **Thực tế với Cờ vua (*Chess*)**:
  - Hệ số phân nhánh trung bình `b ≈ 35` nước đi hợp lệ mỗi lượt.
  - Một ván cờ trung bình mỗi bên đi khoảng 50 nước ⇒ tổng cộng **100 lượt (100 plies)**.
  - Số thế cờ phải duyệt nếu vét cạn lên tới **`35^100`** — con số lớn vượt xa số nguyên tử trong vũ trụ! ⇒ Tìm kiếm thông thường hoàn toàn bất lực.

### 1.2. Hai mũi nhọn cải tiến & Hai thành phần cốt lõi (Slides 5–8)
Để giải quyết bài toán khổng lồ này, ta phải cải tiến cả hai vế của *Generate-and-Test*:
1. **Cải tiến bộ sinh nước đi (*Generate procedure*)**: Thay vì sinh toàn bộ nước đi hợp lệ (**`legal-moves`**), chỉ sinh ra các nước đi hợp lý/tiềm năng (**`plausible-moves`**).
2. **Cải tiến bộ kiểm tra (*Test procedure*)**: Nhận diện và duyệt các nước đi tốt nhất trước để giảm tổng số nước phải đánh giá (**`less moves to be evaluated`**).

Hơn nữa, vì **không thể tìm kiếm sâu tới tận lúc kết thúc ván cờ** (thắng/thua), ta buộc phải dừng ở một độ sâu giới hạn và dùng **Hàm đánh giá tĩnh (`Static evaluation function`)** để ước lượng xem thế cờ hiện tại đang có lợi cho ta đến mức nào.

> [!TIP]
> **Credit Assignment Problem (Minsky, 1963 — Slide 7) là gì?**
> Khi một ván cờ kéo dài 50 nước và kết thúc bằng chiến thắng hoặc thất bại, rất khó để quy kết **chính xác nước đi nào trong 50 nước đó** là nguyên nhân thực sự dẫn đến thắng/thua (có thể nước sai lầm chết người nằm từ nước thứ 12, còn 38 nước sau chỉ là cố gắng vô vọng). Đây là thách thức lớn khi muốn máy tự học để cải thiện hàm đánh giá tĩnh.

**Tóm lại (Slide 8), một AI chơi game giỏi cần 2 trụ cột:**
1. **Good plausible-move generator** *(Bộ sinh nước đi hợp lý tốt)*.
2. **Good static evaluation function** *(Hàm đánh giá tĩnh tốt)*.

---

## 2. Tìm kiếm Minimax (Minimax Search — Slides 10–18)

### 2.1. Tư tưởng cốt lõi (Slide 10)
Minimax là chiến lược tìm kiếm **theo chiều sâu (`depth-first`)** và **giới hạn độ sâu (`depth-limited`)**, hoạt động trên giả định **đối thủ cũng chơi thông minh tối ưu**:
- Tại lượt của **Người chơi (`Player` — `Maximizing ply`)**: Chọn nước đi **tối đa hóa (`maximize`)** điểm số.
- Tại lượt của **Đối thủ (`Opponent` — `Minimizing ply`)**: Đối thủ sẽ chọn nước đi **tối thiểu hóa (`minimize`)** điểm số của ta.

### 2.2. Ví dụ chạy tay: Tìm kiếm 2 tầng (`Two-ply search` — Slides 11–12)

Xét cây trò chơi có độ sâu 2 (1 nước của ta, 1 nước đáp trả của đối thủ). Các số ở tầng lá là điểm do hàm đánh giá tĩnh tính ra (càng lớn càng có lợi cho ta):

```text
Tầng 0 (MAX - Player):                [ A: -2 ]
                                   /      |      \
Tầng 1 (MIN - Opponent):     [ B: -6 ] [ C: -2 ] [ D: -4 ]
                             /   |   \   /   \     /   \
Tầng lá (Static value):     E    F   G  H     I   J     K
                            9   -6   0  0    -2  -4    -3
```

**Cách tính ngược từ dưới lên (Back-up values):**
1. **Tầng Đối thủ (`MIN`)**:
   - Tại `B`: Đối thủ chọn `min(9, -6, 0)` = **`-6`**.
   - Tại `C`: Đối thủ chọn `min(0, -2)` = **`-2`**.
   - Tại `D`: Đối thủ chọn `min(-4, -3)` = **`-4`**.
2. **Tầng Người chơi (`MAX`)**:
   - Tại `A`: Người chơi chọn `max(-6, -2, -4)` = **`-2`** ⇒ **Chọn đi sang `C`!**

> [!IMPORTANT]
> **Bài học trực quan:** Nhánh `B` có lá `E = 9` rất hấp dẫn, nhưng nếu ta ham hố đi vào `B`, đối thủ thông minh sẽ lập tức đi vào `F = -6` khiến ta thua đậm. Chọn `C` đảm bảo trong trường hợp xấu nhất ta vẫn giữ được `-2` — đó chính là ý nghĩa của cái tên **Mini-Max** *(Tối đa hóa giá trị tối thiểu có thể nhận được)*.

### 2.3. Cài đặt Minimax: Từ 2 hàm đệ quy chéo sang 1 hàm Negamax (Slides 13–18)

- **Cách viết truyền thống (Slides 13–14)**: Viết 2 hàm gọi chéo lẫn nhau:
  - `Player(Position, Depth)` gọi `Opponent(S, Depth + 1)` và tìm `MAX-SCORE`.
  - `Opponent(Position, Depth)` gọi `Player(S, Depth + 1)` và tìm `MIN-SCORE`.
- **Cách viết gọn thanh lịch — `Any-Player` / Negamax (Slide 15)**:
  - Trong trò chơi tổng bằng không (*zero-sum game*), điểm có lợi cho đối thủ chính là **số âm** của điểm có lợi cho ta (dựa trên đẳng thức toán học $\min(a, b) = -\max(-a, -b)$).
  - Do đó, ta chỉ cần **1 hàm duy nhất**! Ở mọi tầng, ai đến lượt cũng đều đi tìm **MAX** của giá trị đối dấu trả về từ đối thủ:
    $$\text{NEW-VALUE} = -\text{VALUE}(\text{MINIMAX}(\text{SUCC}, \text{Depth} + 1, \text{Opp}(\text{Player})))$$

#### Thuật toán `MINIMAX(Position, Depth, Player)` đầy đủ (Slides 16–18)
Sử dụng 3 hàm phụ trợ:
- `MOVE-GEN(Position, Player)`: Sinh các trạng thái kế tiếp hợp lý cho `Player`.
- `STATIC(Position, Player)`: Tính giá trị tĩnh của `Position` **đứng từ góc nhìn của `Player`**.
- `DEEP-ENOUGH(Position, Depth)`: Trả về `True` nếu đã chạm giới hạn độ sâu tìm kiếm.

```text
MINIMAX(Position, Depth, Player):
1. Nếu DEEP-ENOUGH(Position, Depth) đúng:
       return (VALUE = STATIC(Position, Player), PATH = nil)
2. SUCCESSORS = MOVE-GEN(Position, Player)
3. Nếu SUCCESSORS rỗng (hết nước đi):
       return (VALUE = STATIC(Position, Player), PATH = nil)
4. Khởi tạo BEST-SCORE = -∞, BEST-PATH = nil
   Với mỗi SUCC ∈ SUCCESSORS:
       RESULT-SUCC = MINIMAX(SUCC, Depth + 1, Opp(Player))
       NEW-VALUE = - VALUE(RESULT-SUCC)
       Nếu NEW-VALUE > BEST-SCORE:
           BEST-SCORE = NEW-VALUE
           BEST-PATH = PATH(RESULT-SUCC) + SUCC
5. return (VALUE = BEST-SCORE, PATH = BEST-PATH)
```

---

## 3. Cắt tỉa Alpha-Beta (Adding Alpha-Beta Cutoffs — Slides 19–30)

### 3.1. Ý tưởng nhánh và cận (`Branch-and-Bound` — Slide 19)
Minimax phải duyệt toàn bộ cây tìm kiếm (`O(b^d)`), rất tốn thời gian. **Cắt tỉa Alpha-Beta** áp dụng nguyên lý **Nhánh và Cận** để cắt bỏ ngay các nhánh con chắc chắn không bao giờ được chọn — **cho kết quả hoàn toàn giống hệt Minimax** nhưng nhanh hơn vượt trội!

Ta duy trì **2 ngưỡng chặn**:
- **$\alpha$ (Alpha — ngưỡng của MAX / Player)**: Giá trị **lớn nhất** mà Player đã chắc chắn đảm bảo được trên đường đi hiện tại *(cận dưới của MAX)*.
- **$\beta$ (Beta — ngưỡng của MIN / Opponent)**: Giá trị **nhỏ nhất** mà Opponent đã chắc chắn đảm bảo được trên đường đi hiện tại *(cận trên của MIN)*.

> [!WARNING]
> **Lưu ý sửa lỗi font trên Slide 24:** Trên Slide 24, biểu thức hiển thị là `α ε β` thực chất là lỗi font ký hiệu toán học của **`α ≥ β`**!
> - **Quy tắc cắt tỉa duy nhất cần nhớ**: Bất cứ khi nào tại một nút xuất hiện **`α ≥ β`** (hay `β ≤ α`), lập tức **DỪNG và CẮT BỎ** toàn bộ các nhánh con còn lại chưa duyệt của nút đó!

### 3.2. Ví dụ 1: Cắt tỉa Alpha (`Alpha Cutoff` — Slides 20–21)

```text
Tầng 0 (MAX - Player):            [ A: α = 3 ]
                                  /          \
Tầng 1 (MIN - Opponent):     [ B: 3 ]     [ C: ≤ -5 ]
                              /    \        /     \
Tầng lá:                    [D]    [E]    [F]   [X CẮT BỎ: G]
                             3      5     -5    (Alpha cutoff)
```

- **Bước 1**: Duyệt `B` (MIN) thấy `D = 3`, `E = 5` ⇒ `Val(B) = 3`. Lúc này `A` (MAX) biết chắc mình đạt ít nhất `3` (**`α = 3`**).
- **Bước 2**: Sang `C` (MIN), vừa duyệt con đầu tiên thấy `F = -5` ⇒ `Val(C)` chắc chắn **`≤ -5`**.
- **Kết luận**: Dù `G` có điểm lớn hay nhỏ thế nào, `C` vẫn không bao giờ vượt quá `-5`, chắc chắn thua `3` mà `A` đã có ở `B` (`β_C = -5 ≤ α_A = 3`) ⇒ **Cắt bỏ toàn bộ nhánh `G`!**

### 3.3. Ví dụ 2: Kết hợp cả Cắt tỉa Alpha và Beta (Slides 22–23)

Đây là ví dụ kinh điển cực hay ra thi vẽ cây cắt tỉa! Hãy theo dõi từng bước duyệt theo chiều sâu từ trái sang phải trên cây 4 tầng (Slides 22–23):

```text
Tầng 0 (MAX):                  [ A: α=3 → KQ=4 ]
                              /                 \
Tầng 1 (MIN):           [ B: 3 ]              [ C: β=5 → KQ=4 ]
                        /      \             /        |        \
Tầng 2 (MAX):        [D: 3]  [E: 5]      [F: 5]    [G: ≥7]    [H: 4]
                                         /    \     /    \
Tầng 3 (MIN):                        [I: ≤0] [J]  [M]  [X CẮT: N(8)]
                                      /   \   5    7   (Beta cutoff)
Tầng 4 (Lá):                        [K] [X CẮT: L(7)]
                                     0  (Alpha cutoff)
```

**Giải thích từng nhát cắt:**
1. Duyệt `B` (MIN): `D = 3`, `E = 5` ⇒ `Val(B) = 3`. Nút gốc `A` (MAX) cập nhật **`α = 3`** *(từ đây trở đi, `A` chỉ quan tâm nhánh nào cho giá trị `> 3`)*.
2. Sang `C` (MIN) → `F` (MAX) → `I` (MIN):
   - Gặp con đầu tiên `K = 0` ⇒ `I` (MIN) có `β = 0` (tức `Val(I) ≤ 0`).
   - So sánh với `α = 3` truyền từ `A` xuống: **`β = 0 ≤ α = 3`**! *(Dù `L` bằng mấy, `I` vẫn `≤ 0`, không thể nào giúp nhánh `F` vượt qua ngưỡng `3` của `A`)* ⇒ **Cắt bỏ `L` (Alpha cutoff)!**
3. Quay về `F` (MAX), duyệt tiếp con thứ hai `J = 5` ⇒ `Val(F) = max(0, 5) = 5`.
4. Quay về `C` (MIN): Cập nhật **`β = 5`** *(từ đây `C` chỉ quan tâm nhánh nào cho giá trị `< 5`)*.
5. Sang `G` (MAX):
   - Gặp con đầu tiên `M = 7` ⇒ `G` (MAX) cập nhật `α = 7` (tức `Val(G) ≥ 7`).
   - So sánh với `β = 5` truyền từ `C` xuống: **`α = 7 ≥ β = 5`**! *(Dù `N` bằng mấy, `G` vẫn `≥ 7`, nên `C` (MIN) đời nào thèm chọn `G` khi đã có `F = 5`)* ⇒ **Cắt bỏ `N` (Beta cutoff)!**
6. Cuối cùng duyệt `H = 4` ⇒ `Val(C) = min(5, 7, 4) = 4` ⇒ `Val(A) = max(3, 4) = 4` (chọn `C`).

### 3.4. Thuật toán `MINIMAX-A-B` (Slides 25–30)

Tương tự Minimax, ta có 2 cách viết mã giả:
- **2 hàm riêng biệt `Player(Position, Depth, α, β)` và `Opponent(Position, Depth, α, β)` (Slides 25–26)**:
  - Ở `Player`: cập nhật `α = max(α, NEW-VALUE)`; nếu `α ≥ β` thì `return α`.
  - Ở `Opponent`: cập nhật `β = min(β, NEW-VALUE)`; nếu `β ≤ α` thì `return β`.
- **1 hàm Negamax duy nhất `Any-Player(Position, Depth, α, β)` (Slide 27)** — hay còn gọi là **`MINIMAX-A-B(Position, Depth, Player, UseTd, PassTd)` (Slides 28–30)**:

| Biến trên Slide 28–30 | Tương đương trong Slide 27 | Ý nghĩa | Giá trị khởi tạo ở gốc |
| :--- | :---: | :--- | :---: |
| **`UseTd`** *(Use Threshold)* | **`β`** | Ngưỡng dùng để **kiểm tra cắt tỉa** (do cấp trên truyền xuống). | **`+∞`** |
| **`PassTd`** *(Pass Threshold)* | **`α`** | Giá trị **tốt nhất hiện tại** tìm được ở nút này (sẽ truyền xuống cho con). | **`-∞`** |

```text
MINIMAX-A-B(Position, Depth, Player, UseTd, PassTd):
1. Nếu DEEP-ENOUGH(Position, Depth) đúng:
       return (VALUE = STATIC(Position, Player), PATH = nil)
2. SUCCESSORS = MOVE-GEN(Position, Player)
3. Nếu SUCCESSORS rỗng:
       return (VALUE = STATIC(Position, Player), PATH = nil)
4. Với mỗi SUCC ∈ SUCCESSORS:
       // Đảo vai và đảo dấu hai ngưỡng khi gọi đệ quy cho đối thủ!
       RESULT-SUCC = MINIMAX-A-B(SUCC, Depth + 1, Opp(Player), -PassTd, -UseTd)
       NEW-VALUE = - VALUE(RESULT-SUCC)
       Nếu NEW-VALUE > PassTd:
           PassTd = NEW-VALUE
           BEST-PATH = PATH(RESULT-SUCC) + SUCC
       Nếu PassTd ≥ UseTd:                 // ĐIỀU KIỆN CẮT TỈA!
           return (VALUE = PassTd, PATH = BEST-PATH)
5. return (VALUE = PassTd, PATH = BEST-PATH)
```

> [!TIP]
> **Hiệu quả của Alpha-Beta phụ thuộc rất mạnh vào thứ tự duyệt nước đi!**
> Nếu các nước đi tốt nhất được duyệt trước (nhờ sắp xếp nước đi tốt), độ phức tạp tìm kiếm giảm từ `O(b^d)` xuống còn **`O(b^(d/2))`** — nghĩa là trong cùng khoảng thời gian, máy tính có thể **nhìn sâu gấp đôi**!

---

## 4. Năm cải tiến bổ sung (Additional Refinements — Slide 31)

Trong thực tế xây dựng chương trình chơi cờ mạnh, chỉ có Minimax + Alpha-Beta là chưa đủ. Slide 31 liệt kê **5 kỹ thuật tinh chỉnh** rất hay xuất hiện trong câu hỏi lý thuyết:

1. **Futility cutoffs (Cắt tỉa vô ích)**:
   - Khi một nước đi chỉ mang lại mức cải thiện quá nhỏ (không đáng kể) so với phương án tốt nhất hiện có, hoặc ở gần lá mà thế cờ đang thua thiệt quá nặng không thể gỡ nổi trong vài nước còn lại → cắt bỏ sớm để tiết kiệm tài nguyên tính toán.
2. **Waiting for quiescence (Chờ trạng thái tĩnh lặng — *Quiescence Search*)**:
   - *Vấn đề (Hiệu ứng chân trời — Horizon Effect)*: Nếu cắt cứng ở độ sâu `d` đúng lúc hai bên đang ăn đổi quân ác liệt (VD: ta vừa ăn Xe địch ở tầng `d`, nhưng ngay tầng `d + 1` địch ăn lại Hậu của ta), hàm `STATIC` ở tầng `d` sẽ bị đánh lừa rằng ta đang lời lớn!
   - *Cách khắc phục*: Không dừng ở trạng thái đang biến động mạnh; tiếp tục mở rộng thêm vài nước cho đến khi bàn cờ đạt trạng thái **tĩnh lặng (*quiescent*)** (hết chuỗi ăn quân/chiếu liên tiếp) mới đánh giá tĩnh.
3. **Secondary search (Tìm kiếm thứ cấp)**:
   - Sau khi chọn được nước đi tốt nhất ở độ sâu `d`, ta **tìm kiếm sâu thêm vài tầng riêng cho đúng nhánh tốt nhất đó** để kiểm tra lại xem ngay sau giới hạn độ sâu có ẩn chứa bẫy chết người nào không rồi mới quyết định đi thật.
4. **Using book moves (Sử dụng thư viện nước đi mẫu)**:
   - Giai đoạn **khai cuộc (opening)** và **tàn cuộc (endgame)** đã được con người và máy tính phân tích cực kỳ kỹ. Thay vì chạy Minimax tốn thời gian, chương trình tra cứu thẳng từ cơ sở dữ liệu có sẵn (*opening books*, *endgame tablebases*).
5. **Not assuming opponent's optimal move (Không mặc định đối thủ luôn đi tối ưu)**:
   - Minimax luôn giả định đối thủ chơi hoàn hảo 100%. Tuy nhiên, nếu ta đang ở thế thua chắc chắn trước một đối thủ hoàn hảo, đi theo Minimax chỉ khiến ta "chết chắc từ từ". Trong tình huống đó (hoặc khi biết điểm yếu tâm lý của đối thủ người), việc chấp nhận mạo hiểm giăng bẫy để dụ đối thủ mắc sai lầm đôi khi lại mang lại tỷ lệ thắng cao hơn!

---

## 5. Bài tập về nhà (Slide 32)

- **Homework**: Làm bài tập **1–7 và 9** trong **Chương 12** sách *Artificial Intelligence* (Elaine Rich & Kevin Knight).

> [!TIP]
> **Mẹo ôn thi nhanh Chương 4:**
> 1. **Chắc chắn có bài tự luận chạy tay Minimax & Cắt tỉa Alpha-Beta**: Khi làm bài, luôn ghi rõ cặp `(α, β)` tại từng nút khi đi xuống và cập nhật khi quay ngược lên; đánh dấu rõ nút/nhánh nào bị cắt và cắt do **Alpha cutoff** (tại tầng MIN khi `β ≤ α`) hay **Beta cutoff** (tại tầng MAX khi `α ≥ β`).
> 2. Nắm rõ cách chuyển từ 2 hàm `Player`/`Opponent` sang 1 hàm Negamax (`NEW-VALUE = -VALUE(...)` và đảo cận `(-PassTd, -UseTd)`).
> 3. Học thuộc ý nghĩa của **Hàm đánh giá tĩnh**, **Credit assignment problem**, và **5 kỹ thuật Additional Refinements** (đặc biệt là *Waiting for quiescence* để chống *Horizon effect*).
