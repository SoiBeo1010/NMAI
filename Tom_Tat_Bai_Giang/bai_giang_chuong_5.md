# Bài Giảng Tóm Tắt Chi Tiết: Chương 5 — Lập Kế Hoạch (Planning)

> [!NOTE]
> Tài liệu này tổng hợp và diễn giải chi tiết theo phong cách bài giảng từ bộ slide [Chapter_5_planning.pdf](file:///d:/Huy%20Tuan%20Giang/BK/HK%20261/NMAI/Slide/Chapter_5_planning.pdf) (22 trang — giáo trình gốc: *Artificial Intelligence*, Chương 13, Elaine Rich & Kevin Knight).
>
> Tất cả các phần slide rút gọn hoặc bỏ trống — bao gồm **toàn bộ quá trình chạy tay từng bước của Ví dụ 1 (4 khối)**, **chạy tay trọn vẹn Nghịch lý Sussman (10 bước & 14 bước)**, **lời giải chi tiết 3 câu hỏi mở ở Slide 21**, cùng **mẹo trình bày gộp bước chuẩn phòng thi CO3061** — đều đã được trình bày đầy đủ và trực quan.

---

## Bức tranh tổng thể Chương 5

Ở các chương 2–4, ta giải quyết bài toán bằng cách **tìm kiếm trực tiếp trong không gian trạng thái** (thử từng nước đi một). Cách làm này rất kém hiệu quả khi bài toán phức tạp có nhiều mục tiêu con cần đạt đồng thời.

Sang **Chương 5 (Planning)**, ta chuyển sang một tư duy mạnh mẽ hơn: **mô hình hóa hành động bằng tiền điều kiện & hiệu ứng (kiểu STRIPS)** và **phân rã mục tiêu lớn thành các mục tiêu con** bằng thuật toán **Goal Stack Planning (GSP)** trên bài toán kinh điển *The Blocks World*.

Chương gồm 4 phần chính:
1. **Tổng quan về Lập kế hoạch (Overview)**: Planning là gì và tại sao cần tính trước?
2. **Thế giới các khối & Đặc tả STRIPS (The Blocks World)**: 4 hành động, 5 vị từ và bảng `Precondition / Delete / Add`.
3. **Lập kế hoạch Ngăn xếp Mục tiêu (Goal Stack Planning)**: Cơ chế 4 luật xử lý Stack và chạy tay chi tiết 2 ví dụ kinh điển (*Bài toán 4 khối* & *Nghịch lý Sussman 1975*).
4. **Ba câu hỏi bản chất & Mẹo thực chiến phòng thi**: Lý giải tận gốc cấu trúc Stack, tương tác giữa các mục tiêu con và cách vẽ bài thi gọn, chuẩn, không mất điểm.

---

## 1. Tổng quan về Lập kế hoạch (Overview — Slides 2–6)

### 1.1. Problem-Solving vs. Planning (Slides 3–4, 6)
- **Giải quyết vấn đề (*Problem-solving*)**: Là quá trình tìm kiếm xuyên suốt một không gian trạng thái (*search through a state space*).
- **Lập kế hoạch (*Planning*)**: Là quá trình **tính toán trước nhiều bước** của một thủ tục giải quyết vấn đề **trước khi thực sự thực thi chúng**.
  > **Planning = Problem solving in advance** *(Giải quyết vấn đề từ trước)*.
  > **Planning = Generating a sequence of actions to achieve the goal from the start** *(Sinh ra một chuỗi hành động để đi từ trạng thái đầu tới trạng thái đích)*.

### 1.2. Tại sao Lập kế hoạch lại quan trọng? (Slide 5)
1. **Khi hành động không thể hoàn tác (*solutions cannot be undone*)**:
   - Trong không gian mô phỏng trên máy tính, ta có thể đi thử rồi quay lui (*backtrack*). Nhưng ở thế giới thực — chẳng hạn robot cắt kim loại, pha trộn hóa chất, phẫu thuật, hay điều khiển tàu vũ trụ — hành động làm sai **không thể bấm Ctrl+Z**. Do đó, ta bắt buộc phải mô phỏng và tính trọn vẹn kế hoạch trong đầu trước khi ra tay.
2. **Sửa đổi kế hoạch động (*Dynamic plan revision*)**:
   - Nếu thế giới thực **không thể dự đoán hoàn toàn (*not predictable*)** (ví dụ: có vật cản bất ngờ rơi xuống, cánh tay robot gắp trượt khối), thì kế hoạch vạch sẵn có thể **thất bại giữa chừng (*a plan can fail*)**.
   - Giải pháp: Kết hợp giám sát thực thi và **sửa đổi kế hoạch động (*dynamic plan revision / replanning*)** để điều chỉnh kế hoạch ngay khi trạng thái thực tế lệch khỏi dự kiến.

---

## 2. Thế giới các khối & Đặc tả hành động STRIPS (The Blocks World — Slides 6–12)

### 2.1. Quy tắc của môi trường *The Blocks World*
*The Blocks World* là bài toán kinh điển của AI về một **cánh tay robot** thao tác trên các khối lập phương (`A, B, C, D, ...`) đặt trên một mặt bàn phẳng:
- **Mặt bàn** rộng vô hạn (đặt bao nhiêu khối lên bàn cũng được).
- **Cánh tay robot** chỉ cầm được **tối đa 1 khối** tại một thời điểm.
- **Mỗi khối** có kích thước như nhau và chỉ đỡ trực tiếp được **tối đa 1 khối** khác nằm trên nó; muốn nhấc một khối thì mặt trên của nó phải **trống (`CLEAR`)**.

### 2.2. Bốn hành động & Năm vị từ mô tả trạng thái (Slides 7–8)

| 4 Hành động (*Actions / Operators* — Slide 7) | Ý nghĩa |
| :--- | :--- |
| **`UNSTACK(x, y)`** | Nhấc khối `x` đang nằm trên khối `y` lên (và giữ `x` trong tay). |
| **`STACK(x, y)`** | Đặt khối `x` (đang cầm trên tay) chồng lên trên khối `y`. |
| **`PICKUP(x)`** | Nhặt khối `x` đang nằm trên mặt bàn lên (và giữ `x` trong tay). |
| **`PUTDOWN(x)`** | Đặt khối `x` (đang cầm trên tay) xuống mặt bàn. |

| 5 Vị từ (*Predicates* — Slide 8) | Ý nghĩa |
| :--- | :--- |
| **`ON(x, y)`** | Khối `x` đang nằm trực tiếp trên khối `y`. |
| **`ONTABLE(x)`** | Khối `x` đang nằm trực tiếp trên mặt bàn. |
| **`CLEAR(x)`** | Mặt trên của khối `x` đang trống (không có khối nào đè lên `x`). |
| **`HOLDING(x)`** | Cánh tay robot đang giữ khối `x`. |
| **`ARMEMPTY`** | Cánh tay robot đang rỗng (không cầm khối nào). |

### 2.3. Mô hình đặc tả hành động kiểu STRIPS (Slide 9)
Mỗi hành động (toán tử — *operator*) được đặc tả bằng **3 danh sách vị từ**:
- **`PRECONDITION (P)`**: Danh sách các vị từ **phải đúng (*must be true*)** thì hành động mới được phép thực thi.
- **`DELETE (D)`**: Danh sách các vị từ cũ sẽ trở thành **sai (*become false*)** — bị xóa khỏi cơ sở dữ liệu sau khi thực thi hành động.
- **`ADD (A)`**: Danh sách các vị từ mới sẽ trở thành **đúng (*become true*)** — được thêm vào cơ sở dữ liệu sau khi thực thi hành động.
- **Giả thiết bất biến (*STRIPS Assumption*)**: Mọi vị từ **không nằm trong `ADD` lẫn `DELETE`** đều **không bị ảnh hưởng (*unaffected*)** *(Slide 9 ghi lỗi chính tả là "unaffacted")*. Quy tắc này giúp hệ thống cập nhật trạng thái thế giới cực gọn mà không cần liệt kê hàng loạt luật "những thứ không thay đổi" (*Frame Problem*).

### 2.4. Bảng chuẩn đặc tả 4 hành động (Slides 10–11)

> [!IMPORTANT]
> **Bảng "vàng" bắt buộc phải nắm chắc (và chép vào tài liệu giấy khi đi thi CO3061):**

| Hành động (*Operator*) | **`P`** (*Precondition* — Điều kiện cần) | **`D`** (*Delete list* — Bị xóa đi) | **`A`** (*Add list* — Được thêm vào) |
| :--- | :--- | :--- | :--- |
| **`STACK(x, y)`** | `CLEAR(y) ∧ HOLDING(x)` | `CLEAR(y) ∧ HOLDING(x)` | `ARMEMPTY ∧ ON(x, y)` |
| **`UNSTACK(x, y)`** | `ON(x, y) ∧ CLEAR(x) ∧ ARMEMPTY` | `ON(x, y) ∧ ARMEMPTY` | `HOLDING(x) ∧ CLEAR(y)` |
| **`PICKUP(x)`** | `CLEAR(x) ∧ ONTABLE(x) ∧ ARMEMPTY` | `ONTABLE(x) ∧ ARMEMPTY` | `HOLDING(x)` |
| **`PUTDOWN(x)`** | `HOLDING(x)` | `HOLDING(x)` | `ONTABLE(x) ∧ ARMEMPTY` |

> [!WARNING]
> **Hai điểm cực dễ gây nhầm lẫn trên Slides 10–12 (cần đặc biệt chú ý!):**
> 1. **Về vị từ `CLEAR(x)` trong `DELETE` và `ADD`**: Theo đúng giáo trình Rich & Knight và Slides 10–11, **`UNSTACK(x, y)` và `PICKUP(x)` KHÔNG xóa `CLEAR(x)`**, đồng thời **`STACK(x, y)` và `PUTDOWN(x)` cũng KHÔNG cần thêm `CLEAR(x)`**.
>    - *Lý do*: Muốn nhặt `x`, điều kiện tiên quyết đã bắt buộc `CLEAR(x)` đang đúng sẵn. Trong lúc robot giữ `x` trên không, cũng không có khối nào đè lên `x` nên `CLEAR(x)` giữ nguyên là đúng; khi đặt `x` xuống bàn hoặc chồng lên `y`, `CLEAR(x)` vẫn tự động đúng sẵn trong Database! *(Khác với một số tài liệu ngoài như Russell & Norvig có xóa rồi thêm lại `CLEAR(x)` — khi thi môn này cần bám đúng bảng Slides 10–11!)*
> 2. **Về việc lược ghi `CLEAR(...)` ở Slide 12, 15, 16, 18**: Trên Slide 12, trạng thái `start` chỉ ghi `ON(B, A) ∧ ONTABLE(A) ∧ ONTABLE(C) ∧ ONTABLE(D) ∧ ARMEMPTY` (lược bớt `CLEAR(B), CLEAR(C), CLEAR(D)` cho ngắn gọn, và ở `goal` còn gõ dư một dấu `∧` ở cuối). **Tuy nhiên, khi tự chạy tay hoặc làm bài thi**, bạn **NÊN ghi đầy đủ các vị từ `CLEAR(...)`** vào Database ban đầu để đối chiếu tiền điều kiện chính xác 100%, không bị nhầm là `CLEAR` chưa thỏa!

### 2.5. Mô tả trạng thái `start` và `goal` của bài toán mẫu (Slide 12)

```text
 [B]                       [C]  [B]
 [A]  [C]  [D]             [A]  [D]
───────────────           ───────────
     start                   goal
```

- **Trạng thái đầu (`start`)**:
  `ON(B, A) ∧ ONTABLE(A) ∧ ONTABLE(C) ∧ ONTABLE(D) ∧ CLEAR(B) ∧ CLEAR(C) ∧ CLEAR(D) ∧ ARMEMPTY`
- **Trạng thái đích (`goal`)**:
  `ON(C, A) ∧ ON(B, D) ∧ ONTABLE(A) ∧ ONTABLE(D)`
- **Ký hiệu viết tắt dùng trên Slide 16** *(rất tiện khi làm bài thi để tiết kiệm thời gian chép)*:
  - `OTACD` = `ONTABLE(A) ∧ ONTABLE(C) ∧ ONTABLE(D)`
  - `OTAD` = `ONTABLE(A) ∧ ONTABLE(D)`

---

## 3. Thuật toán Lập kế hoạch Ngăn xếp Mục tiêu (Goal Stack Planning — Slides 13–20)

### 3.1. Kiến trúc 2 thành phần (Slide 13)

Goal Stack Planning (GSP — từng được dùng trong hệ thống kinh điển **STRIPS**) duy trì song song hai cấu trúc dữ liệu:

```text
┌───────────────────────────┐       ┌─────────────────────────────────┐
│           STACK           │       │            DATABASE             │
├───────────────────────────┤       ├─────────────────────────────────┤
│ • Các mục tiêu (Goals):   │       │ • Trạng thái thế giới hiện tại  │
│   mục tiêu đơn & phức     │   +   │   (Current situation)           │
│ • Các toán tử dự kiến để  │       │ • Bảng đặc tả các hành động     │
│   thỏa mãn mục tiêu       │       │   (Specification of Operators)  │
└───────────────────────────┘       └─────────────────────────────────┘
```

### 3.2. Thuật toán 4 quy tắc xử lý đỉnh Stack (Slide 14)

**Khởi tạo**: Đẩy mục tiêu ban đầu (*original goal*) vào Stack. **Lặp cho đến khi Stack rỗng:**

| Trường hợp ở đỉnh Stack (*Stack top*) | Hành động xử lý |
| :--- | :--- |
| **1. Mục tiêu phức (*compound goal*)** — dạng $G_1 \wedge G_2 \wedge \dots \wedge G_k$ | - Nếu **mọi mục tiêu con đều đã đúng** trong Database ⇒ **Pop** mục tiêu phức ra khỏi Stack.<br>- Nếu **còn mục tiêu con chưa thỏa** ⇒ **GIỮ LẠI** mục tiêu phức ở vị trí hiện tại, và **push các mục tiêu con chưa thỏa** lên trên nó. |
| **2. Mục tiêu đơn chưa thỏa (*single unsatisfied goal*)** | **Thay thế** mục tiêu này (pop nó ra, push toán tử vào) bằng một **toán tử có danh sách `ADD` chứa mục tiêu đó**, rồi **push tiền điều kiện (`PRECONDITION`)** của toán tử đó lên đỉnh Stack. |
| **3. Toán tử (*operator*)** | **Pop** toán tử ra khỏi Stack, **thực thi** nó (ghi nhận vào danh sách `Plan`), và **cập nhật Database** theo hiệu ứng của toán tử (*xóa danh sách `DELETE`, thêm danh sách `ADD`*). *(Slide 14 ghi nhầm "affects", đúng nghĩa là "effects".)* |
| **4. Mục tiêu đơn đã thỏa (*satisfied goal*)** — đã có mặt trong Database | **Pop** trực tiếp ra khỏi Stack. |

#### Bảng tra cứu ngược: Gặp mục tiêu đơn chưa thỏa thì chọn toán tử nào?
Khi đỉnh Stack là một vị từ đơn chưa có trong Database, ta nhìn vào cột **`ADD`** của bảng STRIPS để chọn nhanh toán tử phù hợp:

| Mục tiêu đơn cần đạt | Toán tử chọn để thay thế | Cách xác định tham số |
| :--- | :--- | :--- |
| **`ON(x, y)`** | `STACK(x, y)` | Duy nhất 1 lựa chọn. |
| **`CLEAR(y)`** | `UNSTACK(x, y)` | Tìm khối `x` đang nằm trên `y` trong DB (`ON(x, y)`). |
| **`HOLDING(x)`** | `PICKUP(x)` **hoặc** `UNSTACK(x, y)` | Nếu DB có `ONTABLE(x)` ⇒ chọn `PICKUP(x)`;<br>Nếu DB có `ON(x, y)` ⇒ chọn `UNSTACK(x, y)`. |
| **`ONTABLE(x)`** | `PUTDOWN(x)` | Duy nhất 1 lựa chọn. |
| **`ARMEMPTY`** | `PUTDOWN(x)` **hoặc** `STACK(x, y)` | Tìm khối `x` đang cầm trong DB (`HOLDING(x)`).<br>Thường chọn `PUTDOWN(x)`; nhưng nếu phía dưới Stack đang có mục tiêu `ON(x, y)` thì chọn ngay `STACK(x, y)` sẽ tối ưu hơn! |

---

### 3.3. Ví dụ 1: Chạy tay trọn vẹn bài toán 4 khối (Slides 15–17)

**Đề bài**: Đưa từ trạng thái `start` (`B` trên `A`; `A, C, D` trên bàn) sang `goal` (`C` trên `A`, `B` trên `D`; `A, D` trên bàn).
*(Quy ước viết tắt: `OTACD = ONTABLE(A) ∧ ONTABLE(C) ∧ ONTABLE(D)`, `OTAD = ONTABLE(A) ∧ ONTABLE(D)`; các vị từ `CLEAR(...)` được liệt kê đầy đủ trong Database để dễ kiểm tra.)*

> [!NOTE]
> Trên **Slide 16** chỉ chiếu 2 khung đầu tiên (và có một lỗi gõ thừa dấu `∧` ở dòng `ON(B, D) ∧`), rồi **Slide 17** nhảy thẳng sang đáp án `Plan` 4 bước. Dưới đây là **toàn bộ quá trình chạy tay chi tiết từng giai đoạn** giải mã chính xác cách sinh ra đúng 4 bước của Slide 17!

#### Giai đoạn 1: Khởi tạo & Khai triển mục tiêu `ON(C, A)` *(Slide 16)*
- Đẩy mục tiêu gốc `ON(C, A) ∧ ON(B, D) ∧ OTAD`. Vì `ONTABLE(A)` và `ONTABLE(D)` đã đúng trong DB, chỉ đẩy hai mục tiêu con chưa thỏa là `ON(B, D)` và `ON(C, A)` (đặt `ON(C, A)` lên đỉnh).
- Đỉnh `ON(C, A)` chưa thỏa ⇒ thay bằng `STACK(C, A)`, đẩy tiền điều kiện `CLEAR(A) ∧ HOLDING(C)`.
- Cả `CLEAR(A)` và `HOLDING(C)` đều chưa thỏa ⇒ đẩy `HOLDING(C)` và `CLEAR(A)` lên đỉnh.

```text
STACK (đỉnh ở trên)                 DATABASE (chưa đổi)
──────────────────────────────      ──────────────────────────────────
CLEAR(A)                            ON(B, A)
HOLDING(C)                          OTACD
CLEAR(A) ∧ HOLDING(C)               CLEAR(B), CLEAR(C), CLEAR(D)
STACK(C, A)                         ARMEMPTY
ON(B, D)
ON(C, A) ∧ ON(B, D) ∧ OTAD
```

#### Giai đoạn 2: Giải `CLEAR(A)` ⇒ Thực thi Hành động 1: `UNSTACK(B, A)`
- Đỉnh là `CLEAR(A)` (chưa thỏa). DB đang có `ON(B, A)` ⇒ thay `CLEAR(A)` bằng `UNSTACK(B, A)` và đẩy tiền điều kiện `ON(B, A) ∧ CLEAR(B) ∧ ARMEMPTY`.
- Kiểm tra DB: cả `ON(B, A)`, `CLEAR(B)`, `ARMEMPTY` đều **ĐÚNG** ⇒ Pop tiền điều kiện phức!
- Đỉnh Stack giờ là toán tử **`UNSTACK(B, A)`** ⇒ **Pop và thực thi!**
  - **Delete**: `ON(B, A)`, `ARMEMPTY`
  - **Add**: `HOLDING(B)`, `CLEAR(A)`

```text
Plan: [ 1. UNSTACK(B, A) ]

STACK sau bước 1                    DATABASE mới sau bước 1
──────────────────────────────      ──────────────────────────────────
HOLDING(C)                          OTACD
CLEAR(A) ∧ HOLDING(C)               CLEAR(A), CLEAR(B), CLEAR(C), CLEAR(D)
STACK(C, A)                         HOLDING(B)
ON(B, D)
ON(C, A) ∧ ON(B, D) ∧ OTAD
```

#### Giai đoạn 3: Giải `HOLDING(C)` → `ARMEMPTY` ⇒ Thực thi Hành động 2: `STACK(B, D)`
- Đỉnh là `HOLDING(C)` (chưa thỏa). Vì DB có `ONTABLE(C)` ⇒ thay bằng `PICKUP(C)`, đẩy tiền điều kiện `CLEAR(C) ∧ ONTABLE(C) ∧ ARMEMPTY`.
- Kiểm tra DB: `CLEAR(C)` ✓, `ONTABLE(C)` ✓, **`ARMEMPTY` ✗** (tay đang cầm `B`!) ⇒ đẩy `ARMEMPTY` lên đỉnh.
- **Khúc cua quan trọng**: Để thỏa `ARMEMPTY` khi đang `HOLDING(B)`, ta có 2 lựa chọn: `PUTDOWN(B)` hoặc `STACK(B, y)`.
  - Quan sát thấy phía dưới Stack có mục tiêu `ON(B, D)` ⇒ **chọn `STACK(B, D)`** *(một mũi tên trúng hai đích: vừa làm rỗng tay, vừa đạt luôn mục tiêu `ON(B, D)`!)*.
- Thay `ARMEMPTY` bằng `STACK(B, D)` và đẩy tiền điều kiện `CLEAR(D) ∧ HOLDING(B)`.
- Kiểm tra DB: `CLEAR(D)` ✓ và `HOLDING(B)` ✓ ⇒ Pop tiền điều kiện phức!
- Đỉnh Stack là toán tử **`STACK(B, D)`** ⇒ **Pop và thực thi!**
  - **Delete**: `CLEAR(D)`, `HOLDING(B)`
  - **Add**: `ARMEMPTY`, `ON(B, D)`

```text
Plan: [ 1. UNSTACK(B, A),  2. STACK(B, D) ]

STACK sau bước 2                    DATABASE mới sau bước 2
──────────────────────────────      ──────────────────────────────────
CLEAR(C) ∧ ONTABLE(C) ∧ ARMEMPTY    ON(B, D)
PICKUP(C)                           OTACD
CLEAR(A) ∧ HOLDING(C)               CLEAR(A), CLEAR(B), CLEAR(C)
STACK(C, A)                         ARMEMPTY
ON(B, D)
ON(C, A) ∧ ON(B, D) ∧ OTAD
```

#### Giai đoạn 4: Thực thi Hành động 3: `PICKUP(C)`
- Đỉnh là `CLEAR(C) ∧ ONTABLE(C) ∧ ARMEMPTY`: cả 3 đều ✓ trong DB ⇒ Pop!
- Đỉnh là toán tử **`PICKUP(C)`** ⇒ **Pop và thực thi!**
  - **Delete**: `ONTABLE(C)`, `ARMEMPTY`
  - **Add**: `HOLDING(C)`

```text
Plan: [ 1. UNSTACK(B, A),  2. STACK(B, D),  3. PICKUP(C) ]

STACK sau bước 3                    DATABASE mới sau bước 3
──────────────────────────────      ──────────────────────────────────
CLEAR(A) ∧ HOLDING(C)               ON(B, D)
STACK(C, A)                         OTAD
ON(B, D)                            CLEAR(A), CLEAR(B), CLEAR(C)
ON(C, A) ∧ ON(B, D) ∧ OTAD          HOLDING(C)
```

#### Giai đoạn 5: Thực thi Hành động 4: `STACK(C, A)` & Dọn sạch Stack
- Đỉnh là `CLEAR(A) ∧ HOLDING(C)`: cả 2 đều ✓ trong DB ⇒ Pop!
- Đỉnh là toán tử **`STACK(C, A)`** ⇒ **Pop và thực thi!**
  - **Delete**: `CLEAR(A)`, `HOLDING(C)`
  - **Add**: `ARMEMPTY`, `ON(C, A)`
- Kiểm tra tiếp các phần tử còn lại trên Stack với DB mới (`ON(C, A), ON(B, D), OTAD, CLEAR(B), CLEAR(C), ARMEMPTY`):
  - Đỉnh là `ON(B, D)` ⇒ **Đã thỏa** trong DB ⇒ Pop!
  - Đỉnh là `ON(C, A) ∧ ON(B, D) ∧ OTAD` ⇒ **Tất cả đều đã thỏa** trong DB ⇒ Pop!
- **Stack rỗng ⇒ Thuật toán dừng!**

**Kết quả Kế hoạch (`Plan` — khớp hoàn toàn Slide 17):**
1. `UNSTACK(B, A)`
2. `STACK(B, D)`
3. `PICKUP(C)`
4. `STACK(C, A)`

> [!TIP]
> **Điều gì xảy ra ở Giai đoạn 3 nếu thuật toán KHÔNG "nhìn trước" mà chọn `PUTDOWN(B)`?**
> - Khi đó `B` bị đặt xuống bàn trước, rồi mới xếp `C` lên `A`, sau cùng phải quay lại nhặt `B` đặt lên `D`. Kế hoạch trở thành **6 bước** (vẫn hoàn toàn hợp lệ, nhưng dư 2 bước):
>   `1. UNSTACK(B, A)` → `2. PUTDOWN(B)` → `3. PICKUP(C)` → `4. STACK(C, A)` → `5. PICKUP(B)` → `6. STACK(B, D)`.
> - Còn nếu ngay từ Giai đoạn 1 ta đẩy **`ON(B, D)` nằm trên `ON(C, A)`** (giải `ON(B, D)` trước), thuật toán sẽ tự động sinh ra đúng kế hoạch **4 bước tối ưu** mà chẳng cần nhìn trước!

---

### 3.4. Ví dụ 2: Nghịch lý Sussman — *Sussman Anomaly (1975)* (Slides 18–20)

Đây là ví dụ nổi tiếng bậc nhất trong lịch sử ngành Lập kế hoạch AI (do Gerald Sussman phát hiện năm 1975), phơi bày **điểm yếu cố hữu** của Goal Stack Planning khi các mục tiêu con **tương tác và cản trở lẫn nhau (*interacting subgoals*)**.

```text
                  [A]
 [C]              [B]
 [A]  [B]         [C]
──────────       ──────
  start           goal
```

- **Start (DB ban đầu)**: `ON(C, A), ONTABLE(A), ONTABLE(B), CLEAR(B), CLEAR(C), ARMEMPTY`
- **Goal**: `ON(A, B) ∧ ON(B, C)`

#### Chạy tay chi tiết ra đúng kế hoạch 10 bước trên Slide 19 (đặt `ON(A, B)` trên `ON(B, C)`)

1. **Khởi tạo**: Đẩy `ON(A, B) ∧ ON(B, C)`, rồi tách 2 mục tiêu con với `ON(A, B)` ở trên cùng.
2. **Giải `ON(A, B)`**:
   - `ON(A, B)` ⇒ thay bằng `STACK(A, B)`, đẩy `CLEAR(B) ∧ HOLDING(A)`. Vì `CLEAR(B)` đúng, chỉ đẩy `HOLDING(A)`.
   - `HOLDING(A)` ⇒ vì `ONTABLE(A)` đúng, thay bằng `PICKUP(A)`, đẩy `CLEAR(A) ∧ ONTABLE(A) ∧ ARMEMPTY`. Chỉ có `CLEAR(A)` sai ⇒ đẩy `CLEAR(A)`.
   - `CLEAR(A)` ⇒ vì `ON(C, A)` đúng, thay bằng `UNSTACK(C, A)`, đẩy `ON(C, A) ∧ CLEAR(C) ∧ ARMEMPTY` (cả 3 đều đúng ⇒ Pop).
   - **Thực thi (1) `UNSTACK(C, A)`** ⇒ DB: `ONTABLE(A), ONTABLE(B), CLEAR(A), CLEAR(B), CLEAR(C), HOLDING(C)`.
3. **Phát hiện tương tác lần 1 (*Clobbering `ARMEMPTY`*)**:
   - Đỉnh Stack quay về tiền điều kiện phức của `PICKUP(A)`: `CLEAR(A) ∧ ONTABLE(A) ∧ ARMEMPTY`.
   - Lúc này `CLEAR(A)` đã đúng, nhưng **`ARMEMPTY` vừa bị phá hỏng** do tay đang cầm `C`! ⇒ Đẩy `ARMEMPTY` lên đỉnh.
   - `ARMEMPTY` ⇒ thay bằng `PUTDOWN(C)`, đẩy `HOLDING(C)` (đúng ⇒ Pop).
   - **Thực thi (2) `PUTDOWN(C)`** ⇒ DB: `ONTABLE(A), ONTABLE(B), ONTABLE(C), CLEAR(A), CLEAR(B), CLEAR(C), ARMEMPTY`.
4. **Hoàn tất mục tiêu con 1 (`ON(A, B)`)**:
   - Tiền điều kiện `CLEAR(A) ∧ ONTABLE(A) ∧ ARMEMPTY` đã thỏa hết ⇒ Pop.
   - **Thực thi (3) `PICKUP(A)`** ⇒ DB: `ONTABLE(B), ONTABLE(C), CLEAR(A), CLEAR(B), CLEAR(C), HOLDING(A)`.
   - Tiền điều kiện `CLEAR(B) ∧ HOLDING(A)` đã thỏa hết ⇒ Pop.
   - **Thực thi (4) `STACK(A, B)`** ⇒ DB: `ON(A, B), ONTABLE(B), ONTABLE(C), CLEAR(A), CLEAR(C), ARMEMPTY`.
   - *(Đạt xong `ON(A, B)`! Trạng thái hình học lúc này: `A` trên `B`, `C` trên bàn.)*
5. **Chuyển sang giải mục tiêu con 2 (`ON(B, C)`) — Phá hỏng mục tiêu con 1 (*Clobbering `ON(A, B)`*)**:
   - `ON(B, C)` ⇒ thay bằng `STACK(B, C)`, đẩy `CLEAR(C) ∧ HOLDING(B)` ⇒ đẩy `HOLDING(B)`.
   - `HOLDING(B)` ⇒ thay bằng `PICKUP(B)`, đẩy `CLEAR(B) ∧ ONTABLE(B) ∧ ARMEMPTY` ⇒ **`CLEAR(B)` sai** (vì `A` đang ngồi ngay trên đầu `B`!) ⇒ đẩy `CLEAR(B)`.
   - `CLEAR(B)` ⇒ thay bằng `UNSTACK(A, B)`, đẩy `ON(A, B) ∧ CLEAR(A) ∧ ARMEMPTY` (đúng hết ⇒ Pop).
   - **Thực thi (5) `UNSTACK(A, B)`** — **Chính tay phá hủy `ON(A, B)` vừa công phu tạo ra ở bước 4!**
   - Tiền điều kiện của `PICKUP(B)` lại thiếu `ARMEMPTY` ⇒ đẩy `ARMEMPTY` ⇒ **Thực thi (6) `PUTDOWN(A)`**.
   - Tiền điều kiện `PICKUP(B)` thỏa hết ⇒ **Thực thi (7) `PICKUP(B)`**.
   - Tiền điều kiện `STACK(B, C)` thỏa hết ⇒ **Thực thi (8) `STACK(B, C)`** ⇒ DB: `ON(B, C), ONTABLE(A), ONTABLE(C), CLEAR(A), CLEAR(B), ARMEMPTY`.
6. **Quay về kiểm tra mục tiêu phức gốc `ON(A, B) ∧ ON(B, C)`**:
   - `ON(B, C)` đúng, **nhưng `ON(A, B)` đang SAI** (do bị gỡ ở bước 5)!
   - Đẩy lại `ON(A, B)` lên trên mục tiêu phức ⇒ thay bằng `STACK(A, B)` ⇒ `PICKUP(A)` (mọi tiền điều kiện đều đúng sẵn!).
   - **Thực thi (9) `PICKUP(A)`** ⇒ **Thực thi (10) `STACK(A, B)`**.
   - Kiểm tra lại `ON(A, B) ∧ ON(B, C)` ⇒ **Cả hai cùng ĐÚNG** ⇒ Pop ⇒ **Stack rỗng, dừng!**

#### Phân tích mã màu Slide 20: Tại sao kế hoạch bị thừa 4 bước?

```text
 1. UNSTACK(C, A)
 2. PUTDOWN(C)
 3. PICKUP(A)        ←── [Màu cam Slide 20]  ─┐
 4. STACK(A, B)      ←── [Màu đỏ Slide 20] ─┐ │  4 BƯỚC THỪA TRIỆT TIÊU NHAU!
 5. UNSTACK(A, B)    ←── [Màu đỏ Slide 20] ─┘ │  (nhấc A đặt lên B rồi lại gỡ A đặt xuống bàn)
 6. PUTDOWN(A)       ←── [Màu cam Slide 20]  ─┘
 7. PICKUP(B)
 8. STACK(B, C)
 9. PICKUP(A)
10. STACK(A, B)
```

- Bước **4 (`STACK(A, B)`)** và bước **5 (`UNSTACK(A, B)`)** trực tiếp **hủy lẫn nhau**.
- Sau khi loại bỏ 4–5, bước **3 (`PICKUP(A)`)** và bước **6 (`PUTDOWN(A)`)** cũng **hủy lẫn nhau**.
- Bỏ 4 bước thừa đó đi, ta thu được **kế hoạch tối ưu chỉ gồm 6 bước**:
  `1. UNSTACK(C, A)` → `2. PUTDOWN(C)` → `3. PICKUP(B)` → `4. STACK(B, C)` → `5. PICKUP(A)` → `6. STACK(A, B)`.

> [!IMPORTANT]
> **Tại sao gọi là "Nghịch lý" (*Anomaly*)? Đảo thứ tự sang giải `ON(B, C)` trước có thoát được không?**
> **KHÔNG!** Nếu đặt `ON(B, C)` lên trên `ON(A, B)`:
> 1. Giải `ON(B, C)` trước: `PICKUP(B)` → `STACK(B, C)` ⇒ vô tình xếp `B` chồng lên `C` đang đè trên `A` (tạo tháp `B - C - A`)!
> 2. Sang giải `ON(A, B)`: muốn nhấc `A` thì phải gỡ cả `B` (`UNSTACK(B, C)`, `PUTDOWN(B)`) lẫn `C` (`UNSTACK(C, A)`, `PUTDOWN(C)`), rồi mới `PICKUP(A)`, `STACK(A, B)`.
> 3. Lúc này `ON(B, C)` lại bị phá hỏng ⇒ lại phải gỡ `A` ra (`UNSTACK(A, B)`, `PUTDOWN(A)`), xếp `B` lên `C` (`PICKUP(B)`, `STACK(B, C)`), rồi mới xếp lại `A` lên `B` (`PICKUP(A)`, `STACK(A, B)`) ⇒ **tốn tới 14 bước!**
>
> **Bản chất học thuật**: Goal Stack Planning là thuật toán **lập kế hoạch tuyến tính (*linear planning*)** — nó cố giải quyết trọn vẹn từng mục tiêu con lần lượt trước khi đụng sang mục tiêu kế tiếp. Để đạt lời giải tối ưu 6 bước cho Sussman Anomaly, ta cần **đan xen (*interleave*)** hành động giữa các mục tiêu con (mở đường cho `ON(A, B)` bằng 2 bước đầu, chen toàn bộ `ON(B, C)` vào giữa, rồi mới kết thúc `ON(A, B)`) — đó là lý do các thuật toán **lập kế hoạch phi tuyến (*nonlinear / partial-order planning*)** ra đời.

---

## 4. Giải đáp 3 câu hỏi cốt lõi (Questions — Slide 21)

Slide 21 đặt ra **3 câu hỏi bản chất** (rất hay xuất hiện trong câu hỏi lý thuyết hoặc vấn đáp hiểu bài):

### Câu 1: *Why are stacks used?* (Tại sao lại sử dụng cấu trúc Ngăn xếp — Stack?)
- Vì lập kế hoạch theo hướng phân rã mục tiêu (**suy diễn lùi / Means-Ends Analysis**) có bản chất **vào sau – ra trước (LIFO)**:
  - Để đạt mục tiêu $G$, ta cần thực thi toán tử $O$; nhưng muốn thực thi $O$, ta phải thỏa mãn tiền điều kiện $P$ của $O$ **trước**. Muốn thỏa mãn $P$, có thể lại phải gọi toán tử $O'$ với tiền điều kiện $P'$ trước nữa...
  - Nhờ cấu trúc **Stack**, **mục tiêu con phát sinh sau cùng** (nằm sâu nhất ở bước chuẩn bị) luôn nổi lên đỉnh để được giải quyết **đầu tiên**.
  - Ngay khi toàn bộ tiền điều kiện của $O$ ở phía trên được giải quyết xong và pop hết ra, toán tử $O$ tự động lộ ra ngay ở đỉnh Stack để được thực thi đúng thời điểm cần thiết.

### Câu 2: *Why is a compound goal retained in the stack with its subgoals?* (Tại sao mục tiêu phức vẫn được giữ lại trong Stack ngay dưới các mục tiêu con của nó?)
- Vì các mục tiêu con trong một mục tiêu phức có thể **tương tác và phá hỏng lẫn nhau (*clobbering / goal interaction*)**: chuỗi hành động dùng để thỏa mãn mục tiêu con đến sau có thể vô tình xóa mất vị từ của mục tiêu con đã đạt được trước đó!
- Việc giữ lại mục tiêu phức ngay bên dưới đóng vai trò như một **trạm kiểm tra lại (re-verification checkpoint)** để đảm bảo **tính đúng đắn (*soundness*)** của kế hoạch:
  - **Minh chứng 1 (ở mức tiền điều kiện)**: Trong Sussman Anomaly, khi chuẩn bị `PICKUP(A)`, ban đầu `ARMEMPTY` đã đúng còn `CLEAR(A)` sai. Hành động `UNSTACK(C, A)` làm `CLEAR(A)` đúng nhưng lại phá hỏng `ARMEMPTY`. Nhờ giữ lại tiền điều kiện phức `CLEAR(A) ∧ ONTABLE(A) ∧ ARMEMPTY`, thuật toán kiểm tra lại, phát hiện `ARMEMPTY` đang sai và chèn thêm `PUTDOWN(C)` trước khi `PICKUP(A)`.
  - **Minh chứng 2 (ở mức mục tiêu đích)**: Khi giải `ON(B, C)`, thuật toán buộc phải `UNSTACK(A, B)` làm hỏng `ON(A, B)` đã đạt ở bước 4. Nhờ giữ lại mục tiêu gốc `ON(A, B) ∧ ON(B, C)` ở đáy Stack, thuật toán phát hiện `ON(A, B)` chưa đúng và giải quyết lại nó (bước 9–10).

### Câu 3: *Does the order of subgoals in the stack matter?* (Thứ tự các mục tiêu con trong Stack có quan trọng không?)
- **CÓ, rất quan trọng!** Phần tử nằm ở **đỉnh Stack** sẽ được giải quyết trước, do đó thứ tự đẩy mục tiêu con quyết định trực tiếp đến:
  1. **Độ dài và hiệu quả của kế hoạch**:
     - Trong *Ví dụ 1*: Giải `ON(B, D)` trước `ON(C, A)` tự động ra ngay **4 bước tối ưu** (vì nhấc `B` khỏi `A` đặt lên `D` tiện tay dọn trống luôn `A` cho `C`); trong khi giải `ON(C, A)` trước (không dùng look-ahead) phải mất **6 bước**.
     - Trong *Sussman Anomaly*: Giải `ON(A, B)` trước mất **10 bước**, còn giải `ON(B, C)` trước mất tới **14 bước**.
  2. **Mức độ phá hỏng mục tiêu đã đạt** (và trong một số bài toán phức tạp hơn, thứ tự xấu thậm chí có thể gây lặp vô hạn khi các mục tiêu con liên tục phá nhau).
  3. **Kinh nghiệm chọn thứ tự tốt trong *Blocks World***:
     - **Xây tháp từ dưới lên trên (*bottom-up*)**: Nếu đích có chồng khối `A` trên `B` trên `C`, nên đặt mục tiêu tầng dưới `ON(B, C)` ở phía trên Stack để giải trước, tránh xếp `A` lên `B` sớm rồi lại phải dỡ ra.
     - **Ưu tiên mục tiêu giúp giải phóng khối bị đè**: Nếu giải mục tiêu này làm trống khối mà mục tiêu kia cần dùng (như `ON(B, D)` giải phóng `A` cho `ON(C, A)`), hãy giải nó trước!

---

## 5. Bài tập về nhà & Mẹo thực chiến phòng thi (Slide 22)

### 5.1. Bài tập về nhà (Slide 22)
- **Homework**: Làm bài tập **1–4** trong **Chương 13** sách *Artificial Intelligence* (Elaine Rich & Kevin Knight).

### 5.2. Checklist làm câu Goal Stack Planning trong đề thi CO3061

> [!TIP]
> Trong đề thi cuối kỳ CO3061 (tần suất xuất hiện rất cao ~6/8 đề), câu hỏi thường yêu cầu:
> *"Áp dụng giải thuật Goal Stack Planning để lập kế hoạch cho bài toán Block World... Sinh viên phải vẽ hình (Stack + Database) minh họa từng bước, có thể gộp chung các bước nếu Database không đổi."*
>
> **5 mẹo giúp bạn lấy trọn điểm nhanh và sạch:**
> 1. **Ghi tường minh `CLEAR(...)` và `ARMEMPTY` ngay từ Database ban đầu**: Đừng lược bớt như Slide 12 để tránh tự mình quên kiểm tra tiền điều kiện.
> 2. **Gộp bước thông minh khi Database không đổi**:
>    - Database **chỉ thay đổi duy nhất khi thực thi một hành động** (Pop operator).
>    - Do đó, giữa 2 lần thực thi hành động, bạn có thể trình bày gọn 1–2 khung Stack thể hiện quá trình tách mục tiêu con → thay bằng toán tử + tiền điều kiện → pop các mục tiêu đã thỏa, rồi chỉ viết lại Database mới mỗi khi thực thi xong 1 hành động!
> 3. **Cẩn thận 2 lỗi hay mất điểm nhất khi cập nhật Database**:
>    - Quên xóa **`ARMEMPTY`** khi chạy `PICKUP` / `UNSTACK`, hoặc quên thêm lại **`ARMEMPTY`** khi chạy `PUTDOWN` / `STACK`.
>    - Quên xóa **`CLEAR(y)`** khi chạy `STACK(x, y)`, hoặc quên thêm lại **`CLEAR(y)`** khi chạy `UNSTACK(x, y)`.
> 4. **Luôn giữ lại mục tiêu phức và kiểm tra lại trước khi Pop**: Đặc biệt khi chạy `UNSTACK` làm tay cầm khối (mất `ARMEMPTY`), đừng quên bước chèn `PUTDOWN` trước khi `PICKUP` khối khác!
> 5. **Tự kiểm tra 30 giây cuối**: Lấy danh sách `Plan` cuối cùng, tự dùng tay mô phỏng từng bước lên hình vẽ `start` trong đề bài xem có tạo ra đúng hình `goal` (và tay rỗng nếu đề yêu cầu) không. Nếu khớp ⇒ chắc chắn 100% logic không sai!
