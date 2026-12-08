# Bài Giảng Tóm Tắt Chi Tiết: Chương 3 — Tìm Kiếm Heuristic (Heuristic Search)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_3_Heuristic.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_3_Heuristic.pdf) (56 trang — thầy Vương Bá Thịnh / GS. Cao Hoàng Trụ, CSE HCMUT).

---

## Bức tranh tổng thể Chương 3

Ở Chương 2, ta thấy các thuật toán tìm kiếm mù (BFS, DFS) sẽ "đứng hình" trước **bùng nổ tổ hợp**. Chương 3 giải quyết bài toán đó bằng **5 chiến lược tìm kiếm Heuristic** đi từ đơn giản đến nâng cao, chia thành hai phong cách lớn:

1. **Tìm kiếm cục bộ & tối ưu hóa theo điểm đơn**: *Generate-and-Test* → *Hill Climbing* → *Simulated Annealing*.
2. **Tìm kiếm trên đồ thị/cây có hàng đợi ưu tiên**: *Best-First Search* (*Greedy*, *Uniform-Cost*, và thuật toán "ngôi sao" **A***).
3. **Tìm kiếm tiến hóa theo quần thể**: *Genetic Algorithm (Giải thuật di truyền)*.

---

## 1. Generate-and-Test (Sinh và Kiểm tra — Slides 4–8)

Đây là thuật toán đơn giản nhất trong họ tìm kiếm: cứ sinh thử nghiệm rồi kiểm tra xem có đúng đích hay không.

### Thuật toán cơ bản (Slide 4)
1. **Generate**: Sinh ra một lời giải khả dĩ (một trạng thái hoặc một đường đi).
2. **Test**: Kiểm tra xem nó có thực sự là lời giải (trạng thái đích) không.
3. Nếu đúng → **Dừng**; ngược lại → **quay lại bước 1**.

### Đánh giá & 3 biến thể (Slides 5–6)
- **Ưu/Nhược**: Chấp nhận được cho bài toán đơn giản (không gian nhỏ), nhưng **rất kém hiệu quả** khi không gian trạng thái lớn.
- **3 mức cải tiến**:
  1. **Exhaustive generate-and-test** *(Vét cạn)*: Sinh và thử hết mọi khả năng (tương đương tìm kiếm mù).
  2. **Heuristic generate-and-test**: Bỏ qua, không xét những nhánh/ứng viên có vẻ ít khả năng dẫn tới lời giải.
  3. **Plan generate-test**: Lập trước một danh sách các ứng viên tiềm năng (dựa trên tri thức bài toán), sau đó mới chạy generate-and-test trên danh sách rút gọn đó.

### Ví dụ minh họa: Bài toán 4 khối lập phương màu (Colored Blocks — Slides 7–8)
- **Đề bài**: Xếp 4 khối lập phương 6 mặt thành một hàng ngang; mỗi mặt được sơn 1 trong 4 màu. Yêu cầu: trên cả **4 mặt dài xung quanh** của dãy khối (trên, dưới, trước, sau), mỗi mặt đều phải hiển thị **đủ 4 màu khác nhau**.
- **Ví dụ áp dụng Heuristic (Slide 8)**: Nếu đếm tổng cộng thấy **màu đỏ** xuất hiện nhiều hơn hẳn các màu khác, thì khi đặt một khối có nhiều mặt đỏ, hãy xoay sao cho **càng ít mặt đỏ lộ ra mặt ngoài càng tốt** (giấu mặt đỏ vào hai đầu tiếp giáp giữa các khối). Nhờ luật kinh nghiệm này, ta loại ngay hàng loạt cách xoay vô vọng!

---

## 2. Hill Climbing (Thuật toán Leo đồi — Slides 9–27)

### 2.1. Ý tưởng cốt lõi (Slides 9–10)
> **Tìm kiếm trạng thái đích = Leo lên đỉnh một ngọn đồi.**
> **Hill Climbing = Generate-and-Test + Hướng di chuyển (`direction to move`).**

Thay vì thử mù quáng như Generate-and-Test, ta trang bị cho thuật toán một **Hàm Heuristic (Heuristic function)** để ước lượng *trạng thái hiện tại gần đích đến mức nào* (tưởng tượng đó là "độ cao" hiện tại). Ta cứ bước sang trạng thái láng giềng nào **cao hơn** cho tới khi không còn chỗ nào cao hơn nữa.

> [!TIP]
> **Vai trò của hàm Heuristic (Slide 13):** Là cầu nối để **đưa tri thức đặc thù của bài toán (`task-specific knowledge`)** vào quy trình điều khiển tìm kiếm.
> *Ví dụ cho bài toán 4 khối màu*: `h(state)` = tổng số màu khác nhau xuất hiện trên cả 4 mặt dài của dãy khối. Mỗi mặt có tối đa 4 màu khác nhau ⇒ trạng thái đích có điểm cao nhất là **`4 × 4 = 16`**.

### 2.2. Hai biến thể của Hill Climbing (Slides 11–15)

| Tiêu chí | Simple Hill Climbing *(Leo đồi đơn giản)* | Steepest-Ascent Hill Climbing *(Leo đồi dốc nhất / Gradient Search)* |
| :--- | :--- | :--- |
| **Cách chọn bước tiếp theo** | Lần lượt áp dụng từng toán tử. Hễ gặp trạng thái mới **đầu tiên** tốt hơn hiện tại là **chuyển sang ngay**! | Áp dụng **TẤT CẢ** các toán tử hợp lệ, đánh giá hết mọi láng giềng, rồi mới chọn láng giềng **tốt nhất (dốc nhất)**. |
| **Đặc điểm** | **Không thử hết mọi trạng thái mới có thể** (Slide 12) → nhanh hơn ở mỗi bước, nhưng đường đi có thể quanh co. | Chậm hơn ở mỗi bước (tốn công duyệt hết láng giềng), nhưng luôn tiến theo hướng tăng nhanh nhất. |

### 2.3. Ba "cái bẫy" chết người & Cách thoát (Slides 16–19)

Vì Hill Climbing là một **phương pháp cục bộ (`local method`)** — chỉ nhìn thấy các láng giềng ngay sát chân mình mà không thấy toàn cảnh — nó rất dễ bị kẹt ở 3 địa hình sau:

| Cái bẫy | Mô tả trực quan | Cách thoát (Ways Out — Slide 19) |
| :--- | :--- | :--- |
| **1. Local Maximum** *(Cực đại cục bộ — Slide 16)* | Trạng thái hiện tại **tốt hơn mọi láng giềng** xung quanh, nhưng vẫn **thua trạng thái đích ở xa hơn**. (Đứng trên ngọn đồi nhỏ mà tưởng mình đang ở đỉnh Everest). | **Backtrack (Quay lui)** về nút trước đó và thử rẽ sang hướng khác. |
| **2. Plateau** *(Bình nguyên / Vùng phẳng — Slide 17)* | Một vùng bằng phẳng mà **mọi trạng thái láng giềng đều có cùng giá trị heuristic**. (Đứng giữa sân bóng không biết bước hướng nào mới dốc lên). | **Make a big jump (Nhảy một bước lớn)** sang một vùng hoàn toàn khác trong không gian tìm kiếm. |
| **3. Ridge** *(Sống núi / Gờ dốc — Slide 18)* | Sống núi chạy **chéo** so với các hướng đi đơn lẻ cho phép (VD: chỉ được đi 4 hướng Đông/Tây/Nam/Bắc, nhưng đỉnh lại nằm theo hướng Đông-Bắc). Đi 1 bước theo bất kỳ hướng nào cũng tụt xuống dốc, nhưng đi **2 bước liên tiếp** (Bắc rồi Đông) lại lên cao hơn! | **Moving in several directions at once** (Áp dụng đồng thời nhiều luật / gộp nhiều bước đi liên tiếp trước khi kiểm tra). |

### 2.4. Ví dụ kinh điển: Local Heuristic vs. Global Heuristic trên Blocks World (Slides 20–26)

> [!IMPORTANT]
> Đây là ví dụ **cực kỳ dễ ra thi tự luận**! Hãy nắm chắc cách tính điểm của cả hai hàm heuristic dưới đây.

**Bài toán (Slide 21):**
- **Start**: 1 chồng từ dưới lên gồm `B - C - D - A` *(tức `B` trên bàn, `C` trên `B`, `D` trên `C`, `A` trên cùng)*.
- **Goal**: 1 chồng từ dưới lên gồm `A - B - C - D` *(tức `A` trên bàn, `B` trên `A`, `C` trên `B`, `D` trên cùng)*.

#### Thử nghiệm 1: Dùng Local Heuristic (Slides 22–24)
- **Định nghĩa**: `+1` cho mỗi khối đang đặt *đúng* lên vật nó cần đặt lên; `-1` cho mỗi khối đặt *sai*.
- **Tính điểm**:
  - **Start** (`B-C-D-A`): `B(-1)` + `C(+1)` + `D(+1)` + `A(-1)` = **`0`**. *(Đích `A-B-C-D` = **`+4`**)*.
  - **Bước 1**: Nhấc `A` đặt xuống bàn → chồng `B-C-D` và `A` trên bàn.
    - Điểm: `B(-1)` + `C(+1)` + `D(+1)` + `A(+1)` = **`+2`** (Tăng `0 → 2`, leo ngay!).
  - **Bước 2**: Từ trạng thái điểm `2`, xét cả 3 nước đi có thể:
    1. Đặt `A` lại lên `D` (`B-C-D-A`) → điểm **`0`**.
    2. Đặt `D` lên `A` (`B-C` và `A-D`) → `B(-1) + C(+1) + A(+1) + D(-1)` = **`0`**.
    3. Đặt `D` xuống bàn (`B-C`, `A`, `D`) → `B(-1) + C(+1) + A(+1) + D(-1)` = **`0`**.
  - **Kết cục**: Mọi láng giềng đều có điểm `0 < 2` ⇒ **Kẹt cứng tại Local Maximum = 2!** Lý do: hàm heuristic quá "cận thị", thấy `C` trên `B` và `D` trên `C` liền thưởng điểm mà không nhận ra cả cụm `B-C-D` đang thiếu `A` ở dưới đáy!

#### Thử nghiệm 2: Nâng cấp lên Global Heuristic (Slides 25–26)
- **Định nghĩa**: Với mỗi khối, xét **toàn bộ cấu trúc nâng đỡ bên dưới nó** (các khối nằm phía dưới nó trong chồng):
  - Nếu **toàn bộ** cấu trúc bên dưới đều đúng như đích: cộng **`+1`** cho **mỗi khối** trong cấu trúc nâng đỡ đó.
  - Nếu có **bất kỳ chỗ nào sai** trong cấu trúc bên dưới: trừ **`-1`** cho **mỗi khối** trong cấu trúc nâng đỡ đó.
  *(Khối đặt trực tiếp trên bàn có 0 khối bên dưới → luôn đóng góp `0` điểm).*
- **Tính điểm**:
  - **Goal** (`A-B-C-D`): `A(0)` + `B(+1)` + `C(+2)` + `D(+3)` = **`+6`**.
  - **Start** (`B-C-D-A`): `B(0)` + `C(-1)` + `D(-2)` + `A(-3)` = **`-6`**.
  - **Bước 1** (nhấc `A` xuống bàn → `B-C-D` và `A`): `B(0) + C(-1) + D(-2) + A(0)` = **`-3`** (tăng `-6 → -3`, đi!).
  - **Bước 2** (xét 3 nước đi từ `-3`):
    1. Về lại Start (`B-C-D-A`): **`-6`**.
    2. Đặt `D` lên `A` (`B-C` và `A-D`): `B(0) + C(-1) + A(0) + D(-1)` = **`-2`**.
    3. Đặt `D` xuống bàn (`B-C`, `A`, `D`): `B(0) + C(-1) + A(0) + D(0)` = **`-1`**.
  - **Kết cục**: Vì **`-1 > -2 > -3`**, thuật toán tự tin chọn đặt `D` xuống bàn (`-1`), rồi bước tiếp hạ `C` xuống bàn (`0`), đặt `B` lên `A` (`+1`), `C` lên `B` (`+3`), `D` lên `C` (`+6`) ⇒ **Về đích hoàn hảo!**

### Kết luận về Hill Climbing (Slide 27)
- Kém hiệu quả trên không gian rộng và gồ ghề.
- Dùng *Global heuristic* khắc phục được nhưng phải trả giá bằng **chi phí tính toán cao**.
- **Cách dùng thực tế tốt nhất**: Kết hợp với phương pháp khác — dùng thuật toán toàn cục đưa tới đúng khu vực đích, rồi dùng Hill Climbing leo nhanh lên đỉnh.

---

## 3. Simulated Annealing (Tôi luyện mô phỏng — Slides 28–31)

### 3.1. Ý tưởng & Cảm hứng vật lý (Slides 28–30)
Để thoát khỏi cực đại cục bộ mà không phải thiết kế hàm heuristic phức tạp, **Simulated Annealing** cải tiến Hill Climbing bằng một ý tưởng táo bạo: **ở giai đoạn đầu, cho phép thỉnh thoảng "đi xuống dốc" (`downhill moves`)!**

- **Lợi ích**:
  1. Thăm dò đủ rộng toàn bộ không gian ở đầu quá trình → kết quả cuối **ít phụ thuộc vào điểm xuất phát**.
  2. **Giảm mạnh nguy cơ mắc kẹt** tại cực đại cục bộ, bình nguyên, hay sống núi.
- **Ẩn dụ vật lý — Ủ/Tôi kim loại (Physical Annealing)**:
  - Nung chảy vật chất ở **nhiệt độ `T` cao** rồi **làm nguội từ từ** đến khi đông cứng ở **trạng thái năng lượng cực tiểu** (tinh thể hoàn hảo nhất).
  - Nếu **lịch làm nguội (`annealing schedule`)** giảm `T` đủ chậm, hệ thống sẽ đạt tới đích toàn cục.
  - Ở nhiệt độ `T`, xác suất để hệ nhảy lên một trạng thái năng lượng cao hơn (xấu hơn) một lượng $\Delta E$ là:
    $$p = e^{-\Delta E / (kT)}$$

### 3.2. Thuật toán Simulated Annealing (Slide 31)
1. Đánh giá trạng thái ban đầu.
2. Lặp cho đến khi tìm thấy đích hoặc không còn toán tử mới:
   - Cập nhật nhiệt độ `T` theo **lịch làm nguội** (`annealing schedule`, `T` giảm dần về 0).
   - Chọn ngẫu nhiên và áp dụng một toán tử mới sinh ra `new state`.
   - Đánh giá `new state`:
     - Nếu là đích → **Dừng (`quit`)**.
     - Tính độ chênh lệch:
       $$\Delta E = \text{Val}(\text{current state}) - \text{Val}(\text{new state})$$
     - Nếu $\Delta E < 0$ *(nghĩa là `Val(new) > Val(current)` — trạng thái mới **tốt hơn**)* → **Chấp nhận ngay** làm trạng thái hiện tại mới.
     - Ngược lại ($\Delta E \ge 0$, trạng thái mới **xấu hơn hoặc bằng**) → **Chấp nhận với xác suất $p = e^{-\Delta E / (kT)}$**.

> [!TIP]
> **Cách nhớ trực giác công thức $p = e^{-\Delta E / (kT)}$:**
> - **Khi mới bắt đầu (`T` rất lớn)**: $-\Delta E / (kT) \approx 0 \Rightarrow p \approx e^0 = 1$ → thuật toán "nhiệt huyết" chấp nhận đi xuống để nhảy khỏi các thung lũng cục bộ.
> - **Khi về cuối (`T → 0`)**: $-\Delta E / (kT) \to -\infty \Rightarrow p \to 0$ → không đi xuống nữa, chuyển hẳn thành Hill Climbing để chốt đỉnh.
> - **Khi $\Delta E$ nhỏ (xấu đi ít)**: $p$ khá cao, dễ chấp nhận. **Khi $\Delta E$ lớn (tụt dốc sâu)**: $p$ rất nhỏ, hiếm khi chấp nhận.

---

## 4. Best-First Search & Thuật toán A* (Slides 32–43)

### 4.1. Động lực: Kết hợp DFS và BFS (Slides 32–34)
- **DFS**: *Ưu điểm*: không phải mở rộng mọi nhánh cạnh tranh cùng lúc. *Nhược điểm*: dễ mắc kẹt ở nhánh cụt (`dead-end paths`).
- **BFS**: *Ưu điểm*: không bao giờ kẹt nhánh cụt. *Nhược điểm*: phải mở rộng đồng loạt mọi nhánh cạnh tranh (tốn bộ nhớ & thời gian).
- **Ý tưởng của Best-First Search**: **Đi theo một nhánh tại một thời điểm (như DFS), nhưng lập tức chuyển sang nhánh khác (như BFS) hễ thấy có nhánh cạnh tranh nào hứa hẹn hơn!**

### 4.2. Minh họa cơ chế "Chuyển nhánh" (Slide 35)
*(Quy ước: số bên dưới nút là ước lượng khoảng cách đến đích → **càng nhỏ càng tốt**)*

```text
                    [ A ]
                 /    |    \
            [B: 3]  [C: 5]  [D: 1]
            /    \          /    \
        [G: 6]  [H: 5]  [E: 4]  [F: 6]
                        /    \
                    [I: 2]  [J: 1]
```

**Thứ tự mở rộng từng bước:**
1. Mở rộng `A` → `OPEN = {D(1), B(3), C(5)}`. Chọn tốt nhất: **`D(1)`**.
2. Mở rộng `D` → sinh `E(4), F(6)`. Lúc này `OPEN = {B(3), E(4), C(5), F(6)}` → vì `B(3)` nhỏ hơn `E(4)`, thuật toán **bỏ tạm nhánh D, nhảy sang mở rộng `B(3)`**!
3. Mở rộng `B` → sinh `G(6), H(5)`. Lúc này `OPEN = {E(4), C(5), H(5), F(6), G(6)}` → lại **nhảy về mở rộng `E(4)`**!
4. Mở rộng `E` → sinh `I(2), J(1)`. Chọn tốt nhất tiếp theo: **`J(1)`**.

### 4.3. Cấu trúc dữ liệu & Thuật toán tổng quát (Slides 36–37)
Best-First Search quản lý 2 danh sách:
- **`OPEN`** (tổ chức như **hàng đợi ưu tiên — Priority Queue**): Lưu các nút *đã được sinh ra nhưng chưa mở rộng*, luôn lấy ra nút tốt nhất trước.
- **`CLOSED`**: Lưu các nút *đã được kiểm tra/mở rộng*. Dùng để phát hiện nút trùng lặp và tránh vòng lặp vô hạn.

**Thuật toán (Slide 37):**
1. Khởi tạo `OPEN = {initial state}`, `CLOSED = ∅`.
2. Lặp cho đến khi tìm thấy đích hoặc `OPEN` rỗng:
   - Lấy nút tốt nhất từ `OPEN` (đưa vào `CLOSED`; nếu là đích → dừng).
   - Sinh ra tất cả các nút con (`successors`).
   - Với mỗi nút con:
     - Nếu là nút **mới** (chưa từng sinh ra): đánh giá nó, thêm vào `OPEN`, ghi lại nút cha.
     - Nếu **đã từng sinh ra trước đó**: nếu đường đi mới tốt hơn đường cũ → **đổi nút cha (`change parent`)**, và nếu nó đã có con cháu (nằm trong `CLOSED`) thì **lan truyền cập nhật lại chi phí cho các nút con cháu (`update successors`)**.

### 4.4. Ba thuật toán tiêu biểu: Greedy, Uniform-Cost và A* (Slides 38–43)

Gọi:
- `g(n)` = chi phí đường đi rẻ nhất từ **trạng thái ban đầu → nút `n`** (quãng đường *đã đi*).
- `h(n)` = chi phí đường đi rẻ nhất từ **nút `n` → trạng thái đích** (quãng đường *còn lại*).

| Thuật toán | Hàm đánh giá | Đầy đủ (Complete)? | Tối ưu (Optimal)? | Nhận xét trên Slide |
| :--- | :--- | :---: | :---: | :--- |
| **Greedy Search** *(Tham lam)* | Chỉ dùng `h(n)` | **Không** | **Không** | *Neither optimal nor complete* — chỉ nhìn đích, bỏ qua chi phí đã đi nên dễ chọn đường vòng hoặc lặp vô tận. |
| **Uniform-Cost Search (UCS)** | Chỉ dùng `g(n)` | **Có** | **Có** | *Optimal and complete, but very inefficient* — bản chất là tìm kiếm mù theo chi phí (như Dijkstra), loang rộng rất chậm. |
| **Thuật toán A\*** *(Hart et al., 1968)* | `f(n) = g(n) + h(n)` | **Có** *(với heuristic phù hợp)* | **Có** *(nếu heuristic không đánh giá quá mức)* | **Cân bằng hoàn hảo**: vừa đảm bảo tìm ra đường ngắn nhất (nhờ `g`), vừa định hướng nhanh về đích (nhờ `h`). |

> [!WARNING]
> **Lưu ý cực quan trọng về ký hiệu dấu `*` trên Slide 42–43!**
> Trong bộ slide của trường (theo sách GS. Cao Hoàng Trụ & Rich/Knight), quy ước ký hiệu là:
> - `f(n) = g(n) + h(n)` là hàm **lý tưởng/thực tế**.
> - `f*(n) = g*(n) + h*(n)` là hàm **ước lượng mà A\* thực sự chạy**:
>   - `g*(n)` *(depth factor)*: xấp xỉ của `g(n)` mà A* tìm được cho tới lúc hiện tại.
>   - `h*(n)` *(heuristic factor)*: hàm heuristic ước lượng của `h(n)`.
>
> *(Chú ý: Khi đọc sách Russell & Norvig AIMA, ký hiệu dấu `*` lại viết ngược lại — `h*(n)` là chi phí thật, `h(n)` là ước lượng. Khi làm bài thi ở lớp, hãy bám sát ký hiệu trên Slide 43!)*
>
> **Điều kiện để A\* chắc chắn tìm được đường đi tối ưu (tính chấp nhận được — Admissibility)**: Hàm ước lượng heuristic không bao giờ được đánh giá **lớn hơn** chi phí thực tế còn lại đến đích (theo ký hiệu slide: $0 \le h^*(n) \le h(n)$).

---

## 5. Genetic Algorithm — Giải thuật Di truyền (GA — Slides 44–55)

### 5.1. Ý tưởng khác biệt (Slides 44–45)
- **Hill Climbing / Gradient Search** chỉ thả **1 người leo núi** vào địa hình → rơi vào ngọn đồi thấp là kẹt luôn.
- **Genetic Algorithm (GA)** thả **cả một quần thể (nhiều cá thể cùng lúc)** rải khắp không gian, mô phỏng **tiến hóa tự nhiên** (chọn lọc, lai ghép, đột biến) qua nhiều thế hệ để tìm đỉnh cao nhất toàn cục!

### 5.2. Chu trình 5 pha của Genetic Algorithm

```text
┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│ 1. Initial Population│ ──► │ 2. Fitness Function  │ ──► │ 3. Selection         │
│ (Khởi tạo quần thể)  │     │ (Đánh giá thích nghi)│     │ (Chọn lọc bố mẹ)     │
└──────────────────────┘     └──────────────────────┘     └──────────────────────┘
                                        ▲                            │
                                        │ (Thế hệ mới)               ▼
                             ┌──────────────────────┐     ┌──────────────────────┐
                             │ 5. Mutation (pm)     │ ◄── │ 4. Crossover (pc)    │
                             │ (Đột biến gen)       │     │ (Lai ghép bố mẹ)     │
                             └──────────────────────┘     └──────────────────────┘
```

Hãy theo dõi ví dụ xuyên suốt **8-Queens** trên Slides 47–55 qua từng pha:

#### Pha 1: Initial Population — Khởi tạo quần thể (Slides 46–48)
- **Mã hóa lời giải** thành **nhiễm sắc thể (chromosome / chuỗi DNA)** (thường là chuỗi bit hoặc chuỗi số), rồi sinh ngẫu nhiên một quần thể các cá thể hợp lệ.
- *Ví dụ 8-Queens*: Mỗi cột đặt đúng 1 quân Hậu ⇒ mỗi trạng thái là một chuỗi 8 chữ số từ `1..8` ghi nhận vị trí **hàng** (đếm từ dưới lên) của quân Hậu ở từng cột.
  - Hình bàn cờ Slide 48 tương ứng chuỗi `[4, 2, 7, 3, 6, 8, 1, 5]`.
  - Quần thể khởi tạo mẫu (4 cá thể): `24748552`, `32752411`, `24415124`, `32543213`.

#### Pha 2: Fitness Function — Hàm thích nghi (Slide 49)
- Đo "độ tốt" của từng cá thể để quyết định xác suất được chọn làm bố mẹ.
- *Ví dụ 8-Queens*: `Fitness` = **số cặp quân Hậu KHÔNG ăn nhau**.
  - Với 8 quân Hậu, tổng số cặp là $C_8^2 = \frac{8 \times 7}{2} = 28$ ⇒ lời giải hoàn hảo đạt **`fitness = 28`**.
  - Quần thể mẫu có điểm lần lượt là: `24` (31%), `23` (29%), `20` (26%), `11` (14%) *(tổng = 78)*.

#### Pha 3: Selection — Chọn lọc (Slides 50–51)
Slide 50 giới thiệu **3 phương pháp chọn lọc** phổ biến:
1. **Fitness Proportionate Selection** *(Chọn lọc theo tỷ lệ thích nghi / Bánh xe Roulette)*: Xác suất cá thể $i$ được chọn là:
   $$p_i = \frac{f_i}{\sum f_j}$$
2. **Tournament Selection** *(Chọn lọc đấu giải)*: Chọn ngẫu nhiên nhóm kích thước `T` (*tournament size*), cá thể có fitness cao nhất trong nhóm thắng và được chọn.
3. **Rank Selection** *(Chọn lọc theo thứ hạng)*: Sắp xếp quần thể tăng dần theo fitness, gán xác suất chọn theo **thứ hạng** thay vì giá trị fitness thô (tránh việc 1 cá thể trội sớm chiếm sạch quần thể làm mất đa dạng).

- *Kết quả chọn lọc trên Slide 51*: Cá thể yếu nhất `32543213` (11 điểm) bị loại; các cá thể mạnh được chọn ghép thành 2 cặp bố mẹ:
  - Cặp 1: `32752411` và `24748552`
  - Cặp 2: `32752411` và `24415124`

#### Pha 4: Crossover — Lai ghép (Slides 52–53)
- Kết hợp đoạn gen của hai cá thể bố mẹ để tạo con mới kế thừa ưu điểm của cả hai.
- **2 kiểu lai ghép**:
  - **Single-point Crossover** *(1 điểm cắt)*: Cắt tại 1 vị trí rồi tráo phần đuôi.
  - **Multi-point Crossover** *(Nhiều điểm cắt)*: Cắt tại 2 (hoặc nhiều) vị trí rồi tráo các đoạn tương ứng.
- **Tham số `p_c` (crossover rate)**: Không phải mọi cặp được chọn đều lai ghép; lai ghép xảy ra với xác suất `p_c`.
- *Minh họa Slide 53*:
  - Cặp 1 cắt sau vị trí 3: `327|52411` × `247|48552` → con: **`32748552`** và **`24752411`**.
  - Cặp 2 cắt sau vị trí 5: `32752|411` × `24415|124` → con: **`32752124`** và **`24415411`**.

#### Pha 5: Mutation — Đột biến (Slides 54–55)
- Thay đổi ngẫu nhiên giá trị của một vài gen trong nhiễm sắc thể (với chuỗi nhị phân gọi là đảo bit — *Bit inversion*) theo **xác suất đột biến `p_m` (mutation rate)** (thường rất nhỏ).
- **Ý nghĩa sống còn (hình Slide 54)**: Nếu cả quần thể bị tụ tập quanh một **cực trị cục bộ (`local optimum`)**, lai ghép giữa chúng chỉ tạo ra con loanh quanh đỉnh đó. Chính **đột biến** giúp tạo ra "cú nhảy" sang ngọn núi cao hơn (tìm kiếm toàn cục)!
- *Minh họa Slide 55*:
  - `32748552` → `32748`**`1`**`52`
  - `24752411` → `24752411` *(không đột biến)*
  - `32752124` → `32`**`2`**`52124`
  - `24415411` → `2441541`**`7`**

---

## 6. Gợi ý thiết kế Heuristic cho Bài tập cuối Chương 3 (Slide 56)

| Bài toán | Gợi ý Hàm Heuristic / Hàm thích nghi | Thuật toán phù hợp |
| :--- | :--- | :--- |
| **1. 8-Puzzle** | - `h1(n)` = số ô số đang nằm **sai vị trí** so với đích (không tính ô trống).<br>- `h2(n)` = **tổng khoảng cách Manhattan** ($\|x - x_{\text{goal}}\| + \|y - y_{\text{goal}}\|$) của 8 ô số tới đúng vị trí. *(Cả `h1` và `h2` đều không đánh giá vượt quá chi phí thực → A\* đảm bảo tối ưu; `h2` tốt hơn `h1` vì sát thực tế hơn).* | **A\*** (tối ưu), Hill Climbing |
| **2. Graph-Coloring** | - Với Local Search / GA: mã hóa màu của từng đỉnh thành chuỗi `[c1, c2, ..., cn]`; hàm đánh giá = **số cạnh có 2 đầu mút trùng màu** (cần tối thiểu hóa về `0`). | Hill Climbing, Simulated Annealing, GA |
| **3. 8-Queens** | - Với Hill Climbing / SA: `h(n)` = **số cặp hậu đang ăn nhau** (tối thiểu hóa về `0`).<br>- Với GA: `fitness` = **số cặp hậu KHÔNG ăn nhau** (tối đa hóa lên `28`). | Hill Climbing, Simulated Annealing, GA |
| **4. Sudoku** | - Mã hóa bảng 9×9 (giữ cố định các ô đề cho, mỗi khối 3×3 hoặc mỗi hàng điền đủ hoán vị `1..9`); hàm chi phí = **tổng số xung đột trùng số** trên các hàng/cột còn lại (cần đưa về `0`). | Simulated Annealing, GA, hoặc Backtracking kết hợp heuristic (chọn ô ít khả năng nhất trước) |

---

> [!TIP]
> **Tóm tắt 5 điểm vàng cần thuộc trước khi thi Chương 3:**
> 1. Phân biệt **Simple** vs. **Steepest-Ascent Hill Climbing** và thuộc 3 cái bẫy (**Local maximum, Plateau, Ridge**) + 3 cách thoát tương ứng.
> 2. Tự tính tay lại được ví dụ **Blocks World** với cả **Local heuristic** (kẹt ở `2`) và **Global heuristic** (`-6 → -3 → -1 → ... → +6`).
> 3. Hiểu công thức $p = e^{-\Delta E / (kT)}$ trong **Simulated Annealing** và tác động của `T`, $\Delta E$.
> 4. Biết chạy tay **Best-First Search / A\*** với 2 danh sách `OPEN` (Priority Queue) và `CLOSED`, nhớ bảng so sánh **Greedy vs. UCS vs. A\***, và nhớ quy ước `f*(n) = g*(n) + h*(n)`.
> 5. Nắm vững **5 pha của Genetic Algorithm** (đặc biệt cách tính xác suất chọn lọc Roulette, lai ghép 1/nhiều điểm và vai trò thoát cực trị cục bộ của Đột biến).
