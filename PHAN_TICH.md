# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm              | Đầu vào (kiểu)                                         | Trả về khi hợp lệ                         | Trả về trong các bẫy                                                                                                                                        |
| ---------------- | ------------------------------------------------------ | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| find_transaction | codes: list[str], target: str, index: int (mặc định 0) | Vị trí (từ 0) của giao dịch khớp đầu tiên | Không có / list rỗng: -1. Mã thường, thừa dấu cách: vẫn khớp nhờ normalize. List 600 phần tử, khớp ở cuối: 599                                              |
| count_matches    | như trên                                               | Số giao dịch khớp (int)                   | List rỗng: 0. Mã trùng: 2                                                                                                                                   |
| search_message   | codes: list[str], target: str                          | Tìm thấy MM2403 ở dòng 3.                 | Trùng: thêm (mã xuất hiện 2 lần, cần kiểm tra trùng). Không có hoặc list rỗng: hông tìm thấy giao dịch <MÃ>.Mã trống:Mã giao dịch trống, vui lòng nhập lại. |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi       | find_transaction                                              | count_matches                                     |
| ------------- | ------------------------------------------------------------- | ------------------------------------------------- |
| Cơ sở         | index >= len(codes) trả -1; hoặc khớp tại index thì trả index | index >= len(codes) trả 0                         |
| Phần ghép     | Kết quả của index + 1 được trả nguyên (không cộng thêm)       | (1 nếu khớp, 0 nếu không) + kết quả của index + 1 |
| Tiến về cơ sở | index tăng 1 mỗi lần, đến len(codes) thì dừng                 | như bên trái                                      |

## 3. Cắt list và truyền vị trí

| Cách      | Số phần tử bị sao chép với n giao dịch                                    |
| --------- | ------------------------------------------------------------------------- |
| codes[1:] | (n-1) + (n-2) + ... + 1 = n(n-1)/2, tức O(n²). Với n = 600 khoảng 179.700 |
| index     | 0 (không tạo list mới)                                                    |

Vì list nằm trong bộ nhớ đệm dùng chung và rang buộc cấm tạo list mới nên chọn cách truyền index

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

| Lời gọi | index | codes[index] | Hành động           | Trả về khi quay lên |
| ------- | ----- | ------------ | ------------------- | ------------------- |
| 1       | 0     | A            | khác C, gọi index 1 | 2                   |
| 2       | 1     | B            | khác C, gọi index 2 | 2                   |
| 3       | 2     | C            | khớp, trả 2         | 2                   |

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Lúc sâu nhất có 600 khung find_transaction (index 0 đến 599) chồng lên nhau,
cộng khung search_message và khung chương trình chính, khoảng 602 khung,
dưới giới hạn ~1000 của Python nên chạy được.

Với 5.000 giao dịch cần ~5.000 khung, vượt giới hạn nên báo RecursionError .
Cách xử lý:

1. Đề xuất chính: chia đôi phạm vi tìm (hàm phụ nhận lo, hi, độ sâu O(log n))
   hoặc chuyển phần tra cứu sang vòng lặp.
2. Không nên chỉ tăng sys.setrecursionlimit: có thể làm sập tiến trình
   do tràn stack của C.
   Vì khách chỉ có tối đa vài trăm giao dịch, bản đệ quy theo index là đủ dùng;
   nên thêm kiểm tra độ dài hoặc bắt RecursionError cho khách bất thường.

## 6. Độ phức tạp

| Hàm              | Thời gian                                              | Bộ nhớ phụ           |
| ---------------- | ------------------------------------------------------ | -------------------- |
| find_transaction | O(n) xấu nhất (không thấy hoặc ở cuối), O(1) nếu ở đầu | O(n) (độ sâu đệ quy) |
| count_matches    | O(n) (luôn duyệt hết)                                  | O(n)                 |
| search_message   | O(n)                                                   | O(n)                 |

search_message gọi find_transaction (tối đa n + 1 lời gọi) rồi, chỉ khi thấy,
gọi count_matches (đúng n + 1 lời gọi). Tổng tối đa 2n + 2 lời gọi, vẫn là O(n).
Hai hàm chạy lần lượt nên độ sâu stack tối đa vẫn là O(n), không cộng dồn.
