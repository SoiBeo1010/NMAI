# Bài Giảng Tóm Tắt Chi Tiết: Nhập Môn Trí Tuệ Nhân Tạo (Chương 1 & Chương 2)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide môn **Nhập môn Trí tuệ Nhân tạo (CO3061 — CSE HCMUT)** của thầy Vương Bá Thịnh (kế thừa từ GS. Cao Hoàng Trụ):
> - **Chương 1**: [Chapter_1_intro.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_1_intro.pdf) (19 trang)
> - **Chương 2**: [Chapter_2_searching.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_2_searching.pdf) (49 trang)
>
> Các dấu `???` và chỗ trống trên slide đều đã được **giải đáp đầy đủ** dựa theo giáo trình gốc *Artificial Intelligence: A Modern Approach (Russell & Norvig)* và *Trí tuệ nhân tạo = Thông minh + Giải thuật (Cao Hoàng Trụ)*.

---

# CHƯƠNG 1: GIỚI THIỆU VỀ TRÍ TUỆ NHÂN TẠO (INTRODUCTION)

## 1. Bức tranh toàn cảnh môn học

Trước khi đi vào chi tiết, hãy hình dung môn Nhập môn AI giống như hành trình dạy máy tính "biết suy nghĩ và giải quyết vấn đề" qua **4 chặng lớn** (tương ứng 9 phần trong đề cương slide):

1. **Giải quyết bài toán bằng Tìm kiếm (Chương 2, 3, 4, 5)**: Mô hình hóa bài toán thành không gian trạng thái → Tìm kiếm mù (BFS/DFS) → Tìm kiếm Heuristic (Leo đồi, A*,...) → Chơi game đối kháng (Minimax, Alpha-Beta) → Lập kế hoạch (Planning).
2. **Biểu diễn tri thức & Suy diễn (Chương 6, 7)**: Logic mệnh đề, Logic vị từ, Mạng ngữ nghĩa (Semantic networks), Khung (Frames), Đồ thị khái niệm.
3. **Xử lý sự bất định và không chính xác (Chương 8)**: Xác suất, Mạng Bayes, Tập mờ & Logic mờ (Fuzzy Logic).
4. **Học máy — Machine Learning (Chương 9+)**: Học khái niệm, Cây quyết định (Decision Trees), Naive Bayes, Mạng nơ-ron...

---

## 2. Trí tuệ nhân tạo (AI) là gì?

Theo từ điển Oxford:
- **Intelligence (Trí tuệ)**: Khả năng *học hỏi (learn)*, *thấu hiểu (understand)* và *suy nghĩ (think)*.
- **Artificial (Nhân tạo)**: Được tạo ra để *mô phỏng* cái gì đó tự nhiên; không phải tự nhiên có sẵn.

Trong lịch sử, giới nghiên cứu định nghĩa AI theo **4 hướng tiếp cận** chia theo 2 trục: **Suy nghĩ vs. Hành động** và **Giống con người vs. Hợp lý (tối ưu theo chuẩn mực logic/toán học)**:

| | **Giống con người (Humanly)** | **Hợp lý (Rationally)** |
| :--- | :--- | :--- |
| **Suy nghĩ (Thinking)** | **1. Thinking Humanly**<br>*(Mô hình hóa nhận thức)* | **2. Thinking Rationally**<br>*(Quy luật tư duy — Logic)* |
| **Hành động (Acting)** | **3. Acting Humanly**<br>*(Phép thử Turing)* | **4. Acting Rationally**<br>*(Tác tử hợp lý)* |

Hãy cùng phân tích sâu từng góc phần tư (bao gồm các câu hỏi `???` trên slide):

### 2.1. Hành động như người (Acting Humanly) — Phép thử Turing (Turing Test)
- **Ý tưởng**: Có một người thẩm vấn `C` giao tiếp qua văn bản với hai đối tượng giấu mặt: máy tính `A` và con người `B`. Nếu sau khi hỏi đáp, `C` không thể phân biệt được đâu là máy, đâu là người → máy vượt qua Turing Test.
- Để vượt qua **Turing Test tiêu chuẩn**, máy tính cần **4 năng lực cốt lõi**:
  1. **Natural Language Processing (Xử lý ngôn ngữ tự nhiên)**: Để giao tiếp trôi chảy bằng ngôn ngữ của con người.
  2. **Knowledge Representation (Biểu diễn tri thức)**: Để lưu trữ những gì nó biết hoặc nghe được.
  3. **Automated Reasoning (Suy diễn tự động)**: Để dùng tri thức đã lưu trả lời câu hỏi và rút ra kết luận mới.
  4. **Machine Learning (Học máy)**: Để thích nghi với hoàn cảnh mới, phát hiện và khái quát hóa các quy luật.
- **Giải đáp hai dấu `???` trên Slide 10 (Total Turing Test — Kiểm thử Turing toàn phần)**: Khi cho phép tương tác qua tín hiệu hình ảnh và truyền vật thể thật qua cửa sổ, máy cần thêm 2 năng lực:
  5. **Computer Vision (Thị giác máy tính)**: Để nhận diện vật thể.
  6. **Robotics (Người máy học)**: Để thao tác với vật thể và di chuyển.

### 2.2. Suy nghĩ như người (Thinking Humanly) — Mô hình hóa nhận thức (Cognitive Modeling)
- Không chỉ quan tâm đầu ra giống người, hướng này đòi hỏi ta phải **"đi vào bên trong cơ chế hoạt động thực sự của bộ não/tâm trí con người"** (*get inside the actual workings of human minds*).
- Cách tiếp cận: Kết hợp Khoa học máy tính với Khoa học nhận thức (Cognitive Science) thông qua tự quán chiếu (introspection), thí nghiệm tâm lý học, và chụp ảnh hoạt động não bộ để biến tiến trình tư duy thành chương trình máy tính.

### 2.3. Suy nghĩ hợp lý (Thinking Rationally) — "Các quy luật tư duy" (Laws of Thought)
- Bắt nguồn từ tam đoạn luận của Aristotle. Ví dụ trên slide:
  > *"Socrates là đàn ông; mọi người đàn ông đều phải chết; suy ra, Socrates phải chết."*
- Hướng này dùng **Logic hình thức** để đảm bảo: nếu tiền đề đúng → kết luận chắc chắn đúng.
- **Giải đáp dấu `???` trên Slide 12 (Hai trở ngại chính của hướng tiếp cận Logic)**:
  1. **Khó hình thức hóa tri thức đời thường**: Rất khó chuyển tri thức phi chính thức (informal knowledge) thành các công thức logic chính xác, đặc biệt khi tri thức không chắc chắn 100%.
  2. **Khoảng cách giữa lý thuyết và thực tế**: Một bài toán "giải được về mặt nguyên lý" khác rất xa với "giải được trong thực tế". Chỉ cần vài trăm sự kiện, số bước suy diễn tổ hợp có thể tăng bùng nổ làm cạn kiệt tài nguyên máy tính nếu không có định hướng.

### 2.4. Hành động hợp lý (Acting Rationally) — Tác tử hợp lý (Rational Agent)
- **Tác tử (Agent)**: Đơn giản là bất cứ thực thể nào có khả năng *hành động* (cảm nhận môi trường và tác động lên môi trường).
- **Tác tử hợp lý (Rational agent)**: Là tác tử hành động nhằm đạt được **kết quả tốt nhất**; hoặc trong môi trường có yếu tố bất định (uncertainty), đạt được **kết quả kỳ vọng tốt nhất** (*best expected outcome*).
- **Giải đáp dấu `???` trên Slide 13 (Ưu điểm của hướng Tác tử hợp lý)**:
  1. **Tổng quát hơn hướng "Quy luật tư duy"**: Suy luận logic đúng đắn chỉ là *một* cách để hành động hợp lý, không phải cách duy nhất (ví dụ: rụt tay lại khi chạm vào bếp nóng là phản xạ hợp lý hơn là ngồi chứng minh định lý rồi mới rụt tay).
  2. **Thuận lợi hơn cho nghiên cứu khoa học so với mô phỏng con người**: Chuẩn mực "hợp lý" có thể định nghĩa chặt chẽ bằng toán học và mang tính phổ quát, còn hành vi con người thì dễ sai sót và khó đo lường chuẩn xác.

> [!IMPORTANT]
> **Thông điệp cốt lõi của Chương 1 (Slide 17):**
> - AI **KHÔNG phải** nói về việc con người làm được gì.
> - AI nói về việc **làm sao hướng dẫn máy tính thực hiện được những gì con người có thể làm**!
> - Công thức ghi nhớ: **`AI = Algorithm + Intelligence`** (Trí tuệ nhân tạo = Giải thuật + Thông minh).

---

## 3. Hai bài toán mở đầu minh họa thách thức của AI

### Bài toán 1: Chơi cờ Ca-rô 3×3 (Tic-Tac-Toe — Slide 15)
Cho bàn cờ đang ở trạng thái:
```text
| X |   | X |
|   | O |   |
|   |   |   |
```
- Con người nhìn thoáng qua biết ngay `O` phải đánh vào ô `(1, 2)` để chặn `X` thắng.
- **Vấn đề AI**: Máy tính không có "trực giác". Ta phải biểu diễn bàn cờ thành cấu trúc dữ liệu, định nghĩa luật đánh giá nguy hiểm/cơ hội hoặc xây dựng cây tìm kiếm các nước đi tương lai để máy tự suy ra ô `(1, 2)` là tối ưu.

### Bài toán 2: Trả lời câu hỏi (Question Answering — Slide 16)
Đoạn văn bản (Facts):
> *"Mary went shopping for a new coat. She found a red one she really liked. When she got it home, she discovered that it went perfectly with her favorite dress."*

Hãy xem mức độ khó tăng dần của 3 câu hỏi:
- **Q1**: *What did Mary go shopping for?*
  - **A1**: **A new coat.** *(Dễ — chỉ cần khớp từ khóa trực tiếp ở câu 1).*
- **Q2**: *What did Mary find that she liked?*
  - **A2**: **A red coat.** *(Trung bình — máy phải giải bài toán đồng tham chiếu: hiểu chữ `"one"` thay thế cho `"coat"` ở câu trước).*
- **Q3**: *Did Mary buy anything?*
  - **A3**: **Yes, she bought the red coat.** *(Khó — trong đoạn văn **không hề xuất hiện từ "buy" hay "bought"**! Máy buộc phải có **tri thức nền/lẽ thường** về thế giới thực: đi mua sắm + thích một món đồ + mang nó về nhà ⇒ đã mua món đồ đó).*

### Ứng dụng tiêu biểu & Bài toán kinh điển (Slides 18–19)
- **Ứng dụng thực tế**: Xe tự hành (Robotic vehicles), nhận dạng giọng nói, chơi game, lọc thư rác, lập kế hoạch hậu cần (logistics), robot, dịch máy. *(Bức tranh vui về CAPTCHA trên slide 18 nhấn mạnh AI ngày càng giỏi nhận dạng đến mức thách thức ngược lại ranh giới phân biệt người và bot).*
- **Các bài toán đồ chơi (toy problems) dùng để rèn tư duy thuật toán**: Missionaries & Cannibals, 8-Queens, 8-Puzzle, 2048, UnBlock Me, Tháp Hà Nội, Pacman, Tank 1990, Chicken Invaders, Tower Defense.

---
---

# CHƯƠNG 2: BÀI TOÁN VÀ TÌM KIẾM (PROBLEMS AND SEARCH)

Nếu Chương 1 trả lời câu hỏi *"AI là gì?"*, thì Chương 2 đưa ra **công cụ nền tảng đầu tiên** để giải bài toán AI: **Biến mọi bài toán thành bài toán tìm kiếm đường đi trong không gian trạng thái**.

---

## 1. Tìm kiếm trong không gian trạng thái (State Space Search)

### 1.1. Mô hình hóa 4 thành phần
> **Giải quyết bài toán (Problem solving) = Tìm kiếm trạng thái đích (Searching for the goal state).**

Để máy tính hiểu và giải được một bài toán, bạn luôn phải xác định đủ **4 thành phần** (Slide 4 & Slide 8):
1. **Không gian trạng thái (State space)**: Tập tất cả các cấu hình (trạng thái) có thể có của các đối tượng liên quan.
2. **Trạng thái ban đầu (Initial state)**: Điểm xuất phát của bài toán.
3. **Trạng thái đích (Goal state)**: Một trạng thái cụ thể hoặc điều kiện nhận diện đã hoàn thành mục tiêu.
4. **Tập các luật / bước đi hợp lệ (Legal Moves / Rules)**: Cách chuyển từ `Current state → Next state`.

### 1.2. Ví dụ 1: Chơi cờ vua (Playing Chess — Giải đáp chỗ trống Slide 5)
- **State**: Cấu hình bàn cờ 8×8 ghi nhận vị trí các quân cờ hiện tại (kèm thông tin lượt đi của bên nào, quyền nhập thành, bắt tốt qua đường).
- **Initial state**: Vị trí sắp xếp chuẩn của 32 quân cờ lúc khai cuộc, Trắng đi trước.
- **Goal state**: Bất kỳ trạng thái bàn cờ nào mà Vua của đối phương bị chiếu bí (checkmate).
- **Legal Moves**: Tập quy tắc di chuyển hợp lệ của từng quân cờ (chuyển từ thế cờ hiện tại sang thế cờ kế tiếp sao cho Vua mình không bị chiếu).

### 1.3. Ví dụ 2: Bài toán đong nước (Water Jug Problem — Slides 6–7)
**Đề bài**: Có 2 bình không vạch chia dung tích **4 lít** và **3 lít**, cùng một vòi bơm nước. Làm sao lấy được **đúng 2 lít nước trong bình 4 lít**?

**Phát biểu không gian trạng thái:**
- **State**: Cặp số nguyên `(x, y)` với `0 ≤ x ≤ 4` (số lít trong bình 4L) và `0 ≤ y ≤ 3` (số lít trong bình 3L).
- **Initial state**: `(0, 0)` (cả 2 bình đều rỗng).
- **Goal state**: `(2, n)` với `n` bất kỳ (`0 ≤ n ≤ 3`).
- **Tập 9 luật chuyển trạng thái (Legal Moves)**:
  1. `(x, y) → (4, y)` nếu `x < 4` *(bơm đầy bình 4L)*
  2. `(x, y) → (x, 3)` nếu `y < 3` *(bơm đầy bình 3L)*
  3. `(x, y) → (0, y)` nếu `x > 0` *(đổ cạn bình 4L)*
  4. `(x, y) → (x, 0)` nếu `y > 0` *(đổ cạn bình 3L)*
  5. `(x, y) → (4, y - (4 - x))` nếu `x + y ≥ 4` và `y > 0` *(rót từ bình 3L sang đầy bình 4L)*
  6. `(x, y) → (x - (3 - y), 3)` nếu `x + y ≥ 3` và `x > 0` *(rót từ bình 4L sang đầy bình 3L)*
  7. `(x, y) → (x + y, 0)` nếu `x + y ≤ 4` và `y > 0` *(rót hết từ bình 3L sang bình 4L)*
  8. `(x, y) → (0, x + y)` nếu `x + y ≤ 3` và `x > 0` *(rót hết từ bình 4L sang bình 3L)*
  9. `(0, 2) → (2, 0)` *(trường hợp đặc biệt của luật 7 để nhấn mạnh bước dứt điểm)*

**Một lời giải minh họa (6 bước):**
`(0, 0)` --(Luật 2)--> `(0, 3)` --(Luật 7)--> `(3, 0)` --(Luật 2)--> `(3, 3)` --(Luật 5)--> `(4, 2)` --(Luật 3)--> `(0, 2)` --(Luật 9/7)--> **`(2, 0)`** (Đạt đích!).

---

## 2. Các chiến lược tìm kiếm (Search Strategies)

Khi đã có không gian trạng thái, ta cần một **chiến lược** để duyệt qua các trạng thái đó tìm đích.

### 2.1. Ba yêu cầu của một chiến lược tìm kiếm tốt (Slide 9)
1. **Gây ra sự dịch chuyển (Causes motion)**: Phải thay đổi trạng thái hiện tại, nếu cứ đứng yên hoặc quay vòng tại chỗ thì không bao giờ tìm được lời giải.
2. **Có hệ thống (Systematic)**: Duyệt có quy luật rõ ràng để không bỏ sót hoặc lặp lại vô ích, tránh tốn nhiều bước hơn mức cần thiết.
3. **Hiệu quả (Efficient)**: Tìm được một lời giải *tốt* (không nhất thiết lúc nào cũng tối ưu tuyệt đối) trong chi phí thời gian và bộ nhớ chấp nhận được.

### 2.2. Hai họ chiến lược & Cây tìm kiếm (Slides 10–11)
- **Tìm kiếm mù (Uninformed / Blind search)**: Không có chút thông tin nào về việc trạng thái hiện tại còn cách đích bao xa. Chỉ biết mở rộng lần lượt và kiểm tra xem có trùng đích chưa.
- **Tìm kiếm có thông tin (Informed / Heuristic search)**: Có thêm tri thức ước lượng độ gần đích → hiệu quả hơn nhiều so với tìm kiếm mù.

Quá trình áp dụng các luật từ trạng thái gốc sẽ tạo ra **Cây tìm kiếm (Search Tree)** như ví dụ Water Jug (Slide 11):

```text
                         (0, 0)
                      /          \
                  (4, 0)         (0, 3)
                /   |    \      /   |    \
            (4,3) (0,0) (1,3) (4,3) (0,0) (3,0)
                  (lặp)       (lặp) (lặp)
```

> [!TIP]
> Nhìn vào cây trên, bạn sẽ thấy ngay trạng thái `(0, 0)` và `(4, 3)` xuất hiện lặp lại! Đây là lý do khi cài đặt thuật toán tìm kiếm trong thực tế, ta thường lưu danh sách các trạng thái đã thăm (`visited`/`closed`) để tránh rơi vào vòng lặp vô tận.

### 2.3. Tìm kiếm mù: BFS vs. DFS (Slides 12–14)
- **Breadth-First Search (BFS — Tìm kiếm theo chiều rộng)**: Mở rộng **toàn bộ các nút ở cùng một mức (level)** trước rồi mới đi xuống mức sâu hơn (giống như gợn sóng lan dần từ tâm, dùng hàng đợi `Queue`).
- **Depth-First Search (DFS — Tìm kiếm theo chiều sâu)**: Luôn ưu tiên mở rộng **một nút ở mức sâu nhất** hiện tại cho đến khi chạm ngõ cụt mới quay lui (giống như đi mê cung cứ rẽ một nhánh tới cùng, dùng ngăn xếp `Stack`).

**Bảng so sánh chuẩn thi cử (Slide 14):**
Ký hiệu:
- `b`: Hệ số phân nhánh tối đa (*branching factor* — mỗi nút sinh ra tối đa `b` nút con).
- `d`: Độ sâu của lời giải nông nhất (*solution depth*).
- `m`: Độ sâu tối đa của cây tìm kiếm (*maximum depth*, có thể bằng `∞`).

| Tiêu chí | Breadth-First Search (BFS) | Depth-First Search (DFS) | Giải thích dễ hiểu |
| :--- | :---: | :---: | :--- |
| **Thời gian (Time)** | `O(b^d)` | `O(b^m)` | Nếu `m >> d`, DFS có thể đi lạc rất sâu nên chậm hơn BFS rất nhiều. |
| **Bộ nhớ (Space)** | `O(b^d)` | `O(bm)` | **Điểm yếu chí mạng của BFS là RAM** (phải lưu toàn bộ nút ở tầng cuối). DFS cực kỳ tiết kiệm bộ nhớ (chỉ lưu nhánh đang đi). |
| **Tối ưu? (Optimal?)** | **Yes** *(khi chi phí bước bằng nhau)* | **No** | BFS duyệt từng tầng nên đích đầu tiên gặp chắc chắn ít bước nhất. DFS có thể tìm ra đích rất sâu trước khi xét đích nông ở nhánh bên cạnh. |
| **Đầy đủ? (Complete?)** | **Yes** *(nếu `b` hữu hạn)* | **No** | BFS chắc chắn tìm ra nếu có lời giải. DFS có thể kẹt vĩnh viễn trong một nhánh vô hạn hoặc chu trình. |

### 2.4. Tìm kiếm Heuristic (Heuristic Search — Slides 15–19)
- **Heuristic là gì?** Là phương pháp giải quyết bài toán bằng kinh nghiệm, trực giác, thử-và-sai (*trial-and-error*).
- **Sự đánh đổi (Trade-off)**: Heuristic cải thiện mạnh mẽ **hiệu quả (tốc độ)** tìm kiếm, nhưng đổi lại có thể phải **hy sinh tính đầy đủ (completeness) hoặc tính tối ưu (optimality)**.
- **Tại sao bắt buộc phải dùng Heuristic? (Slide 16)**
  1. Để chống lại **bùng nổ tổ hợp (combinatorial explosion)** — khi không gian trạng thái lớn đến mức tìm kiếm mù không thể chạy nổi.
  2. Trong thực tế, **lời giải tối ưu tuyệt đối hiếm khi thực sự cần thiết** (một lộ trình giao hàng gần tối ưu tính trong 1 giây hữu ích hơn lộ trình ngắn hơn 0.1% nhưng mất 100 năm để tính).

#### Ví dụ kinh điển: Bài toán người bán hàng (Travelling Salesman Problem — TSP, Slides 17–18)
- **Đề bài**: Người bán hàng phải đi qua tất cả `n` thành phố, mỗi thành phố đúng 1 lần rồi quay về điểm xuất phát, sao cho tổng quãng đường ngắn nhất.
- **Nếu vét cạn**: Phải thử mọi hoán vị → độ phức tạp `O(n!)` (bùng nổ tổ hợp cực nhanh: với `n = 20`, `20! ≈ 2.4 × 10^18`).
- **Chiến lược Heuristic "Láng giềng gần nhất" (Nearest Neighbour)**:
  1. Chọn một thành phố xuất phát.
  2. Từ thành phố hiện tại, chọn đi tới thành phố chưa thăm **gần nhất**.
  3. Lặp lại bước 2 cho đến khi đi qua hết các thành phố.
- **Độ phức tạp**: Giảm từ `O(n!)` xuống chỉ còn **`O(n^2)`**!

Hãy xem đồ thị minh họa trên **Slide 17** để hiểu vì sao heuristic **nhanh nhưng có thể không tối ưu**:

```text
                   (A)
                 /     \
               1        10
              /           \
           (D) ---5--(B)--5--- (E)
              \           /
              15         5
                \       /
                   (C)
```

> Nếu đi từ `D` đến `E` theo luật tham lam "chọn cạnh gần nhất": từ `D` thấy cạnh `D-A = 1` nhỏ nhất nên chọn ngay `A`, rồi từ `A` sang `E` tốn `10` → tổng **11**. Trong khi đó, bỏ qua cái lợi trước mắt để đi đường `D → B → E` chỉ tốn `5 + 5 = 10`!

- **Hàm Heuristic (Heuristic function — Slide 19)**:
  - Là một ánh xạ: **`state descriptions → measures of desirability`** (biến mô tả một trạng thái thành một con số đo mức độ "hấp dẫn / hứa hẹn" của trạng thái đó). *(Sẽ học kỹ ở Chương 3).*

---

## 3. Phân tích 7 đặc trưng của bài toán (Problem Characteristics — Slides 20–44)

Không có một thuật toán AI vạn năng nào giải tốt mọi bài toán. Trước khi chọn thuật toán, ta cần "khám bệnh" bài toán qua **7 câu hỏi đặc trưng** sau:

### 1. Bài toán có phân rã được không? (*Is the problem decomposable?*)
- **Câu hỏi**: Có thể chia bài toán lớn thành các bài toán con **giải độc lập** rồi ghép kết quả lại không?
- **Ví dụ PHÂN RÃ ĐƯỢC (Slide 22)** — *Tính tích phân*:
  $$\int (x^2 + 3x + \sin^2 x \cos^2 x)\,dx$$
  Có thể tách thành cây các tích phân con hoàn toàn độc lập:

```text
            ∫(x² + 3x + sin²x·cos²x)dx
             /          |            \
         ∫x²dx        ∫3xdx      ∫sin²x·cos²xdx
                                        |
                                ∫(1 - cos²x)cos²xdx
                                   /           \
                              ∫cos²xdx      -∫cos⁴xdx
```

- **Ví dụ KHÔNG PHÂN RÃ ĐỘC LẬP ĐƯỢC (Slides 23–24)** — *Thế giới các khối (Blocks World — Nghịch lý Sussman)*:
  - **Start**: Khối `C` đặt trên `A`; `A` và `B` đặt trên bàn.
  - **Goal**: Xếp thành 1 chồng `A` trên `B`, `B` trên `C` (`ON(B, C) ∧ ON(A, B)`).
  - **Luật**: `CLEAR(x) → ON(x, Table)` và `CLEAR(x) ∧ CLEAR(y) → ON(x, y)`.
  - Nếu ngây thơ tách thành 2 bài toán con độc lập: làm `ON(B, C)` trước (nhấc `B` đặt lên `C`, lúc này `C` vẫn đè trên `A`), thì khi làm tiếp `ON(A, B)` ta buộc phải làm `CLEAR(A)` → phải dỡ cả `B` và `C` xuống, **phá hỏng kết quả `ON(B, C)` vừa làm**! Vì các bài toán con có tác động qua lại nên không thể tách độc lập.

### 2. Các bước giải có thể bỏ qua hay hoàn tác không? (*Can solution steps be ignored or undone?*)
Chia làm **3 nhóm bài toán** rất quan trọng:

| Phân loại | Bản chất | Ví dụ trên slide | Chiến lược giải tương ứng |
| :--- | :--- | :--- | :--- |
| **Ignorable** *(Bỏ qua được)* | Lỡ làm một bước thừa cũng không hại gì, cứ kệ nó đi tiếp. | **Chứng minh định lý (Theorem Proving)** — lỡ chứng minh một bổ đề không dùng tới thì cứ bỏ qua. | Cấu trúc điều khiển đơn giản, **không cần quay lui**. |
| **Recoverable** *(Hoàn tác được)* | Đi nhầm thì có thể đi lùi lại trạng thái cũ để thử hướng khác. | **8-Puzzle** — trượt ô số sai thì trượt ngược lại. | Giải bằng kỹ thuật **Quay lui (Backtracking)**. |
| **Irrecoverable** *(Không thể hoàn tác)* | Đã thực hiện là không thể rút lại nước đi. | **Chơi cờ vua (Playing Chess)** — đã đi cờ là mất lượt/không được đi lại. | Dùng cơ chế kiểu recoverable trong giai đoạn **Lập kế hoạch (Planning)** / tính toán mô phỏng trước khi hành động thật. |

### 3. Môi trường có dự đoán được không? (*Is the universe predictable?*)
- **Kết quả chắc chắn (Certain outcome)**: Biết chính xác 100% điều gì xảy ra sau mỗi hành động.
  - *Ví dụ*: **8-Puzzle**.
  - *Cách xử lý*: Lập kế hoạch (planning) ra một chuỗi hành động từ đầu đến cuối đảm bảo chắc chắn thành công.
- **Kết quả bất định (Uncertain outcome)**: Không biết đầy đủ thông tin ẩn hoặc hành động của tác nhân khác.
  - *Ví dụ*: **Chơi bài Bridge** (không biết đối thủ cầm lá bài nào và sẽ đánh gì).
  - *Cách xử lý*: Chuỗi hành động chỉ có *xác suất cao* dẫn tới đích → Bắt buộc phải có **điều chỉnh kế hoạch liên tục (plan revision)** dựa trên phản hồi thực tế sau mỗi bước.

### 4. Lời giải tốt mang tính tuyệt đối hay tương đối? (*Is a good solution absolute or relative?*)
- **Tuyệt đối — Bài toán tìm bất kỳ đường đi nào (Any-path problem)**: Chỉ cần tìm ra *một* lời giải hợp lệ là đủ, không cần so sánh với các đường đi khác.
  - *Ví dụ (Slides 34–35)*: **Bài toán Marcus** với 7 dữ kiện: *(1) Marcus là đàn ông; (2) Marcus là người Pompeii; (3) Marcus sinh năm 40 SCN; (4) Mọi đàn ông đều phải chết; (5) Mọi người Pompeii chết vì núi lửa năm 79 SCN; (6) Không ai sống quá 150 tuổi; (7) Hiện tại là năm 2015 SCN. Hỏi: Marcus còn sống không?*
  - Ta có thể suy luận theo nhánh `(2)+(5)` (chết do núi lửa) **hoặc** nhánh `(1)+(3)+(4)+(6)+(7)` (đã quá 150 tuổi). Nhánh nào cũng cho cùng kết quả "Không", tìm được 1 nhánh là dừng ngay!
  - *Cách xử lý*: Dùng **heuristic** dẫn đường nhanh tới một đích bất kỳ.
- **Tương đối — Bài toán tìm đường đi tốt nhất (Best-path problem)**: Một lời giải chỉ biết là "tốt" khi đem so sánh với các lời giải khác.
  - *Ví dụ (Slide 36)*: **Travelling Salesman Problem (TSP)**.
  - *Cách xử lý*: Đòi hỏi **tìm kiếm vét cạn hơn nhiều** (hoặc thuật toán tối ưu như A*, Branch & Bound).

### 5. Lời giải là một trạng thái hay một đường đi? (*Is the solution a state or a path?*)
- **Lời giải là trạng thái (State-solution)**: Chỉ cần biết kết quả cuối cùng, không cần lưu quá trình tạo ra nó.
  - *Ví dụ (Slide 39)*: Hiểu câu văn NLP *"The bank president ate a dish of pasta salad with the fork"* (tìm cách diễn giải nghĩa nhất quán cuối cùng, không cần báo cáo các bước phân tích cú pháp trung gian).
- **Lời giải là đường đi (Path-solution)**: Đích đã biết trước, thứ cần tìm là **chuỗi hành động** đi đến đích.
  - *Ví dụ (Slide 40)*: **Water Jug Problem** (phải báo cáo các bước đổ/rót nước dẫn tới `(2, 0)`).
- *Mở rộng (Slide 41)*: Về mặt kỹ thuật, mọi bài toán tìm đường đi đều có thể viết lại thành bài toán tìm trạng thái bằng cách coi mỗi trạng thái chứa luôn "đường đi bộ phận" tính từ gốc. Tuy nhiên ta cần cân nhắc xem cách viết lại đó có **tự nhiên** và tiết kiệm bộ nhớ hay không.

### 6. Vai trò của tri thức là gì? (*What is the role of knowledge?*)
- **Tri thức dùng để thu hẹp không gian tìm kiếm**: *Ví dụ: Chơi cờ vua* — chỉ cần biết luật là máy có thể tìm lời giải, nhưng thêm tri thức chiến thuật sẽ giúp tìm nhanh hơn rất nhiều.
- **Tri thức bắt buộc ngay cả để nhận diện lời giải**: *Ví dụ: Đọc hiểu báo chí (Reading Newspaper)* — thiếu tri thức nền về ngôn ngữ, xã hội, ngữ cảnh thì máy thậm chí không biết mình đã hiểu đúng hay chưa.

### 7. Tác vụ có cần tương tác với con người không? (*Does the task require human-interaction?*)
- **Bài toán độc lập (Solitary problem)**: Không cần giao tiếp giữa chừng và không cần giải thích quá trình suy luận (chỉ nhận đầu vào → trả kết quả).
- **Bài toán tương tác/hội thoại (Conversational problem)**: Cần giao tiếp trung gian để con người cung cấp thêm trợ giúp/dữ liệu cho máy, hoặc máy cung cấp thêm thông tin/giải thích cho người dùng (ví dụ: hệ chuyên gia y tế hỏi thêm triệu chứng bệnh nhân).

### Kết luận về Phân loại bài toán (Slide 44)
- Có rất nhiều kỹ thuật giải quyết bài toán, nhưng **không tồn tại một phương pháp duy nhất nào giải được mọi bài toán**.
- **Không nên coi mọi bài toán mới là hoàn toàn mới**: Hãy phân tích 7 đặc trưng trên để nhận diện họ bài toán và kế thừa lời giải của các bài toán tương tự.

---

## 4. Gợi ý thực hành các Bài tập cuối Chương 2 (Slides 45–49)

Để nắm chắc Chương 2, bạn nên tự tay phát biểu **4 thành phần (State, Initial, Goal, Operators)** cho các bài tập trong slide:

1. **Bài tập mê cung hình lược (Slide 45)**:
   - *State*: Vị trí hiện tại `p ∈ {A, B, C, D, E, F, G, H, I, J}`.
   - *Operators*: Di chuyển sang các ô kề nhau theo hành lang (VD: `A ↔ B`, `A ↔ D`, `A ↔ C`; `B ↔ E`, `B ↔ F`; `E ↔ I`; `D ↔ H`, `D ↔ G`; `H ↔ J`).
   - *Luyện tập*: Thử chọn gốc `A`, đích `J`, rồi tự chạy tay thứ tự duyệt của **BFS** và **DFS**!
2. **Tháp Hà Nội — 3 đĩa (Slide 46)**:
   - *State*: Bộ 3 phần tử `(p1, p2, p3)` với `pi ∈ {A, B, C}` là cọc chứa đĩa nhỏ nhất (1), đĩa vừa (2), đĩa lớn nhất (3).
   - *Initial*: `(A, A, A)` | *Goal*: `(C, C, C)`.
   - *Operators*: Chuyển đĩa nhỏ nhất đang nằm trên đỉnh một cọc sang cọc khác sao cho không đặt đĩa lớn lên trên đĩa nhỏ.
3. **Tô màu bản đồ — Graph Coloring (Slide 47)**:
   - *State*: Gán màu cho tập con các vùng `{A, B, C, D, E, F, G}` (từ tập màu cho trước, VD: `{Đỏ, Xanh, Vàng}`).
   - *Initial*: Chưa vùng nào được tô màu.
   - *Goal*: Tất cả 7 vùng đều đã có màu và không có 2 vùng kề cạnh nhau nào trùng màu (VD: `A` kề `B, C`; `B` kề `A, C, D`; `C` kề `A, B, E, F`; `E` kề `C, F, G`;...).
   - *Operators*: Chọn một vùng chưa tô màu và gán cho nó một màu hợp lệ (khác màu các vùng kề đã tô).
4. **4-Queens (Slide 48)** *(và tổng quát **N-Queens** ở Homework Slide 49)*:
   - *Cách 1 (từ bàn cờ đã có 4 quân như hình Slide 48 — mỗi hàng 1 quân)*: State là vị trí cột của 4 quân Hậu `[c1, c2, c3, c4]` (hình đang là `[2, 1, 3, 2]`); Operator là di chuyển 1 quân Hậu sang ô khác trong cùng hàng (hoặc cột) để giảm xung đột; Goal là 0 cặp quân nào ăn nhau (cùng hàng, cột, đường chéo).
   - *Cách 2 (đặt từng quân)*: Initial là bàn cờ trống, mỗi bước đặt thêm 1 quân Hậu vào cột tiếp theo sao cho không ăn các quân đã đặt.
5. **Homework: Missionaries & Cannibals (Slide 49)**:
   - *State*: `(M, C, B)` trong đó `M, C ∈ {0..3}` là số nhà truyền giáo và kẻ ăn thịt người ở bờ trái; `B ∈ {0, 1}` là vị trí thuyền (`1` = bờ trái, `0` = bờ phải).
   - *Initial*: `(3, 3, 1)` | *Goal*: `(0, 0, 0)`.
   - *Ràng buộc trạng thái hợp lệ*: Ở cả hai bờ, nếu có nhà truyền giáo thì số kẻ ăn thịt người không được nhiều hơn số nhà truyền giáo (`M = 0` hoặc `M ≥ C` ở bờ trái; và `3 - M = 0` hoặc `3 - M ≥ 3 - C` ở bờ phải).
   - *Operators*: Đưa 1 hoặc 2 người lên thuyền sang bờ bên kia `(1M, 2M, 1C, 2C, 1M1C)` và đảo giá trị `B`.
6. **Homework: Knight's Tour — Mã đi tuần (Slide 49)**:
   - *State*: `(vị trí hiện tại (r, c), tập các ô đã đi qua)` *(chú ý: đây là bài toán Path-solution)*.
   - *Initial*: Ô xuất phát `(r0, c0)` và tập đã thăm `{(r0, c0)}`.
   - *Goal*: Tập đã thăm có đủ `N × N` ô trên bàn cờ.
   - *Operators*: Di chuyển quân Mã theo hình chữ L (`±1, ±2` hoặc `±2, ±1`) tới một ô trong bàn cờ **chưa từng đi qua**.

---

> [!TIP]
> **Mẹo ôn thi nhanh cho 2 chương đầu:**
> - **Chương 1**: Nhớ bảng 4 hướng tiếp cận AI, phân biệt Turing Test vs. Total Turing Test (6 năng lực), 2 trở ngại của Logic, và lý do câu hỏi Q3 trong ví dụ Mary cần tri thức nền.
> - **Chương 2**: Thuộc lòng bảng so sánh BFS vs. DFS (`b^d`, `b^m`, `bm`, Optimal, Complete), viết thành thạo 4 thành phần không gian trạng thái (nhất là Water Jug, Missionaries & Cannibals), và nhớ tên + ví dụ minh họa của **7 đặc trưng bài toán** (rất hay ra câu hỏi lý thuyết hoặc phân loại bài toán mới!).
