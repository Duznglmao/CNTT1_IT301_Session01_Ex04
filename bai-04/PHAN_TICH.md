# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng prices.sort(reverse=True) sắp xếp ngay trên list gốc nên thứ tự niêm yết bị đổi thành từ cao xuống thấp. Cách sửa: tạo bản sao bằng prices.copy() rồi chỉ sắp xếp bản sao, list gốc giữ nguyên. Bộ nhớ phụ sau khi sửa là O(n) vì bản sao chứa n phần tử.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

sort() sửa list tại chỗ và trả về None, nên ranked nhận giá trị None. Lệnh ranked[:k] sẽ báo TypeError vì không thể lấy lát cắt từ None.

## 3. Bản sao trong average_price

Dòng copy = prices[:] tạo thêm 100.000 phần tử với gian hàng 100.000 sản phẩm. Hàm không cần bản sao này vì tính tổng chỉ cần duyệt list gốc. Bộ nhớ phụ trước khi sửa là O(n), sau khi sửa là O(1).

## 4. ZeroDivisionError và cách sửa

average_price([]) thực hiện total / len(copy) với len(copy) = 0 nên báo ZeroDivisionError. Cách sửa: kiểm tra list rỗng ở đầu hàm và return None trước khi chia.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

Không tạo list mới: discounted và prices là hai tên cùng trỏ vào một list. Lệnh discounted[i] = discounted[i] * (100 - percent) // 100 ghi đè lên list gốc nên toàn bộ giá niêm yết bị giảm 10%.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Dùng lowest = min(prices) rồi trả về lowest * (100 - percent) // 100. Không cần tạo list giá sau giảm vì mọi sản phẩm giảm cùng một phần trăm nên sản phẩm rẻ nhất trước khi giảm vẫn rẻ nhất sau khi giảm.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
