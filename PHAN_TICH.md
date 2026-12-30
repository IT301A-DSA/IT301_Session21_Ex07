# Phân tích lỗi bộ đối chiếu ghép dịch vụ

## 1. Bộ 2
Với [480], 960, i = 0 và j = 0 khiến brute trả (0, 0). Vòng trong phải bắt đầu ở i + 1. Bộ đối chiếu sai có thể loại hàm đúng và chấp nhận hàm sai, khiến kết luận kiểm thử thiếu tin cậy.

## 2. Bộ 5
brute trả (0, 3), find_hash trả (1, 2). Cả hai có tổng 600 và chỉ số hợp lệ. So sánh result == brute(prices, budget) chỉ chấp nhận một cặp.

## 3. Điều kiện hợp lệ
| Điều kiện | Ví dụ bị loại |
|---|---|
| Chỉ số nằm trong danh sách | (0, 4) với danh sách dài 4 |
| Chỉ số đầu nhỏ hơn chỉ số sau | (3, 0) hoặc (0, 0) |
| Tổng hai giá bằng ngân sách | (0, 1) có tổng 500 khi ngân sách 600 |

## 4. Không có cặp
Cần brute để xác định khi nào None đúng. Với list rỗng, (0, 1) bị loại ở kiểm tra giới hạn chỉ số.

## 5. adjacent_only
Bộ 4 có 480 và 250 kề nhau, tổng 730. Bộ 5 có 100 và 500 kề nhau, tổng 600. Bộ 6 chỉ có 100 và 400 ở vị trí 0 và 3. Bỏ bộ 6 sẽ khiến hàm sai vượt qua toàn bộ bộ thử.

## 6. Hai bộ bổ sung
- [100, 200], 300: đáp án (0, 1), bắt hàm trả ngược (1, 0).
- [480], 960: đáp án None, bắt hàm ghép một giá với chính nó (0, 0).

## 7. Chi phí
Với m bộ, mỗi bộ n giá, brute tốn O(n²) trong trường hợp xấu nhất. cross_check tốn O(mn²) với các hàm đang xét và O(m) bộ nhớ cho danh sách bộ sai. Dữ liệu nhỏ giúp vét cạn nhanh và kiểm tra nhiều trường hợp.

## 8. Kết quả
| Hàm | Các bộ sai |
|---|---|
| find_hash | Không có |
| adjacent_only | 6 |
| Luôn trả None | 3, 4, 5, 6 |
