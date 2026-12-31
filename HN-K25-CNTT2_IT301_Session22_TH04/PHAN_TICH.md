# Phân tích và thiết kế: nhập lô mã đơn Ahamove

## 1. Input / Output

Hệ thống lưu các mã đơn đã nhập theo thứ tự trong `stock` (`list`), đồng bộ với tập `known` (`set`) và từ điển `positions` (`dict` ánh xạ `mã -> vị trí từ 1`).

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mã đã nhập | Không nhập thêm | In `<stt>. <mã>` cho từng mã, cuối cùng `Có <n> mã` | Kho rỗng in `Có 0 mã`, không lỗi. |
| 2. Kiểm tra lô (`parse_batch`, `first_duplicate`) | Chuỗi mã cách nhau bởi dấu `,` (`str`) | Không nhập vào hệ thống; in `Lô <n> mã: không có mã lặp` hoặc `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | Bẫy 1 (`ah000201`, `AH000201 `): chuẩn hóa trước khi so nên nhận ra là một mã.<br>Bẫy 2 (`201, 202, 203, 202, 201`): báo mã thứ 4 lặp lại mã thứ 2, không phải mã thứ 5.<br>Bẫy 4: lô rỗng / chỉ có `,` báo `Lỗi: Lô không có mã nào`; có mã sai dạng báo `Lỗi: Mã đơn không hợp lệ: <chuỗi đã nhập>`.<br>Bẫy 5 (200.000 mã): chạy trong 2 giây. |
| 3. Nhập lô (`parse_batch`, `import_batch`) | Chuỗi mã cách nhau bởi dấu `,` (`str`) | Thêm mã mới vào cuối `stock`, cập nhật `known` và `positions`; in `Đã nhập <a> mã, bỏ <b> mã trùng`, nếu `b > 0` in thêm `Mã bị bỏ: <các mã cách nhau bởi ", ">` | Bẫy 1: chuẩn hóa trước khi kiểm tra.<br>Bẫy 3: mã lặp trong chính lô chỉ thêm 1 lần, mã đã có bị bỏ, danh sách bị bỏ giữ đúng thứ tự gặp.<br>Bẫy 4: lô rỗng hoặc có bất kỳ mã sai dạng nào thì `parse_batch` báo lỗi trước, không nhập mã nào.<br>Bẫy 5 (lô lớn 200.000+ mã): xong trong 2 giây. |
| 4. Tra một mã (`position_of`) | Chuỗi 1 mã đơn (`str`) | In `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` (mã đã chuẩn hóa) | Bẫy 1 (`ah000202`): chuẩn hóa thành `AH000202` rồi tra.<br>Bẫy 4 (mã sai): `Lỗi: Mã đơn không hợp lệ: <chuỗi đã nhập>`.<br>Bẫy 5: tra bằng từ điển `O(1)`, không duyệt list. |
| 5. Thoát | Lựa chọn `"5"` (`str`) | In `Hệ thống có <n> mã. Tạm biệt!` và kết thúc | Không có lỗi. |
| Chọn menu sai | Chuỗi khác `"1"`..`"5"` | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu | Chương trình không dừng. |

## 2. Luồng chương trình

`nhap_lo.py` xử lý tách lô, chuẩn hóa, tìm lặp, nhập lô, tra vị trí và ném `ValueError` khi sai dữ liệu; `main.py` chạy vòng lặp menu, đồng bộ 3 cấu trúc dữ liệu và bắt `ValueError` để in `Lỗi: <thông báo>`.

```plaintext
Bắt đầu
  stock = make_stock()
  known = set(stock)
  positions = {code: i với i bắt đầu từ 1 cho từng code trong stock}

  Lặp mãi mãi:
    In menu chính (1-5)
    Đọc choice = input().strip()

    Nếu choice == "5":
      In "Hệ thống có <len(stock)> mã. Tạm biệt!"
      Thoát vòng lặp

    Nếu choice không thuộc {"1", "2", "3", "4"}:
      In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
      Tiếp tục vòng lặp

    Thử (try):
      Nếu choice == "1":
        In từng "<stt>. <mã>" trong stock và "Có <len(stock)> mã"
      Nếu choice == "2":
        Đọc chuỗi lô -> codes = parse_batch(text)
        Gọi dup = first_duplicate(codes)
        Nếu dup là None: in "Lô <len(codes)> mã: không có mã lặp"
        Ngược lại: in "Lô <len(codes)> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)"
      Nếu choice == "3":
        Đọc chuỗi lô -> codes = parse_batch(text)
        Lưu start = len(stock)
        added, skipped = import_batch(stock, known, codes)
        Cập nhật positions[stock[i]] = i + 1 với i từ start đến len(stock) - 1
        In "Đã nhập <added> mã, bỏ <len(skipped)> mã trùng"
        Nếu skipped không rỗng: in "Mã bị bỏ: <nối bằng ', '>"
      Nếu choice == "4":
        Đọc mã -> pos = position_of(positions, text)
        code = text.strip().upper()
        Nếu pos là None: in "Chưa có mã <code>"
        Ngược lại: in "Mã <code> ở vị trí <pos>"
    Bắt ValueError as error:
      In "Lỗi: <error>"
Kết thúc
```

## 3. Các bước, lưu đồ của first_duplicate; chạy tay

### Các bước của `first_duplicate(codes)`

- **B1:** Khởi tạo từ điển rỗng `seen = {}` (khóa là mã đơn, giá trị là vị trí xuất hiện đầu tiên tính từ 1).
- **B2:** Duyệt lần lượt từng mã `code` kèm vị trí `pos` từ `1` đến `len(codes)`:
  - **B2.1:** Tra trước: nếu `code` đã có trong `seen`, trả về `(seen[code], pos)` và dừng ngay.
  - **B2.2:** Ghi sau: lưu `seen[code] = pos`.
- **B3:** Duyệt hết danh sách mà không có mã lặp thì trả về `None`.

### Lưu đồ

```mermaid
flowchart TD
    A(["Bắt đầu"]) --> B["Khởi tạo seen = {}; pos = 1"]
    B --> C{"pos <= len(codes)?"}
    C -- "Không" --> H["Trả về None"]
    H --> I(["Kết thúc"])
    C -- "Có" --> D["code = codes[pos - 1]"]
    D --> E{"code có trong seen?"}
    E -- "Có" --> F["Trả về (seen[code], pos)"]
    F --> I
    E -- "Không" --> G["seen[code] = pos; pos = pos + 1"]
    G --> C
```

### Bảng chạy tay với lô `AH000201, AH000202, AH000203, AH000202, AH000201`

| Mã thứ | Mã | Đã gặp chưa? | Từ điển sau bước |
|---|---|---|---|
| 1 | `AH000201` | Chưa | `{AH000201: 1}` |
| 2 | `AH000202` | Chưa | `{AH000201: 1, AH000202: 2}` |
| 3 | `AH000203` | Chưa | `{AH000201: 1, AH000202: 2, AH000203: 3}` |
| 4 | `AH000202` | Có (ở vị trí 2) -> Trả về `(2, 4)` và dừng | `{AH000201: 1, AH000202: 2, AH000203: 3}` |

Vì dừng ngay tại mã thứ 4, chương trình không xét tiếp mã thứ 5 (`AH000201`) và trả về đúng lần lặp gặp đầu tiên là `(2, 4)`.

## 4. Ba cấu trúc dữ liệu song song

Nếu chỉ dùng list `stock`, việc kiểm tra trùng khi nhập lô hay tra vị trí đều phải quét tuyến tính `O(n)` nên rất chậm khi dữ liệu lớn. Vì vậy chương trình duy trì song song 3 cấu trúc:

- **List `stock`:** lưu các mã theo đúng thứ tự đã nhập. Trả lời câu hỏi: *"Hệ thống đang có những mã nào theo thứ tự nhập và tổng cộng bao nhiêu mã?"* (dùng ở chức năng 1 và 5).
- **Tập `known` (`set`):** lưu tập hợp các mã đã có trong hệ thống. Trả lời câu hỏi trong `O(1)`: *"Mã này đã có trong hệ thống (hoặc đã xuất hiện trước đó trong lô) chưa?"* (dùng ở chức năng 3 `import_batch`).
- **Từ điển `positions` (`dict`):** ánh xạ `mã -> số thứ tự từ 1`. Trả lời câu hỏi trong `O(1)`: *"Mã này đang ở vị trí nào trong hệ thống, hay chưa tồn tại?"* (dùng ở chức năng 4 `position_of`, không cần duyệt `stock`).

**Thời điểm cập nhật để giữ đồng bộ:**
- Khi khởi động chương trình: dựng `known = set(stock)` và `positions` từ `make_stock()`.
- Khi nhập lô thành công ở chức năng 3: `import_batch` thêm mã mới vào cuối `stock` và vào `known`; ngay sau đó `main()` bổ sung vị trí của các mã mới thêm vào `positions`. Nếu lô có lỗi thì `parse_batch` dừng sớm nên cả 3 không thay đổi.

## 5. Số phép so và Big-O

**Số phép so của bản cũ với lô 200.000 mã không lặp:**
Bản cũ so mỗi mã thứ `j` với toàn bộ `j - 1` mã đứng trước nó. Khi lô có `m` mã và không lặp, tổng số phép so là:
`0 + 1 + 2 + ... + (m - 1) = m * (m - 1) / 2`.

Với `m = 200.000`:
`200.000 * 199.999 / 2 = 19.999.900.000` phép so (gần 20 tỷ phép so).

**So sánh Big-O** (gọi `n` là số mã đang có trong hệ thống, `m` là số mã trong lô):

| Thao tác | Cách cũ (thời gian / bộ nhớ phụ) | Cách mới dùng bảng băm (thời gian trung bình / bộ nhớ phụ) |
|---|---|---|
| Kiểm tra lô (`first_duplicate`) | `O(m^2)` / `O(1)` | `O(m)` / `O(m)` (từ điển `seen`) |
| Nhập lô (`import_batch`) | `O(m * (n + m))` / `O(m)` | `O(m)` / `O(m)` (tra và thêm `O(1)` vào `known`, `positions`) |
| Tra một mã (`position_of`) | `O(n)` / `O(1)` | `O(1)` / `O(1)` mỗi lượt tra (duy trì sẵn `positions` tốn `O(n)`) |
