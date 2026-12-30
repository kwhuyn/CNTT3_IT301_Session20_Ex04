
# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Xem các bưu cục | Không có dữ liệu nhập | Danh sách các bưu cục kèm số lượng bưu phẩm theo dạng STT. Tên bưu cục: n bưu phẩm. | Bưu cục rỗng vẫn hiển thị 0 bưu phẩm. |
| 2. Nhận bưu phẩm | office_text (chuỗi số nguyên từ 1 đến k), code (chuỗi dạng VP và 4 chữ số, không phân biệt hoa thường), time_text (chuỗi giờ HH:MM từ 06:00 đến 21:00) | Đã nhận mã tại bưu cục tên bưu cục và thêm (giờ, mã) vào cuối danh sách của bưu cục đó. | Kiểm tra theo đúng thứ tự: Bưu cục sai in Lỗi: Bưu cục phải từ 1 đến k. Mã sai định dạng in Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số. Mã trùng in Lỗi: Mã bưu phẩm đã có: mã. Giờ sai in Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00. Giờ sớm hơn bưu phẩm cuối in Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (giờ). |
| 3. Xem bảng kê chung | Không có dữ liệu nhập | Danh sách bảng kê chung theo định dạng STT. giờ | mã và dòng cuối Tổng n bưu phẩm, c phép so sánh. Không sửa dữ liệu gốc của các bưu cục. | Không có bưu cục hoặc mọi bưu cục rỗng: danh sách rỗng, 0 phép so sánh. Chỉ một bưu cục: trả về list mới khác tham chiếu với list gốc. |
| 4. Xem bưu phẩm trong khung giờ | start_text, end_text (chuỗi giờ HH:MM từ 06:00 đến 21:00) | Các bưu phẩm có giờ nhận nằm trong đoạn từ start đến end (tính cả hai đầu). | Không có bưu phẩm khớp: Không có bưu phẩm trong khung giờ này. Giờ sai định dạng: Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00. Giờ bắt đầu lớn hơn giờ kết thúc: Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc. |
| 5. Thoát | Chọn 5 | Tạm biệt! và dừng chương trình. | Nhập ngoài 1 đến 5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo dữ liệu mẫu offices = make_offices().
2. Vào vòng lặp while True:
* In menu chính gồm 5 chức năng.
* Đọc lựa chọn choice và bỏ khoảng trắng thừa.
* Dùng match choice:
* case "1": Duyệt qua offices và in tên bưu cục kèm số lượng bưu phẩm.
* case "2": Đọc số bưu cục, mã bưu phẩm, giờ nhận. Gọi add_parcel trong try...except ValueError. Thành công thì in xác nhận, lỗi thì in Lỗi: thông báo.
* case "3": Gọi merge_all(offices), in từng dòng bằng show_rows(rows), sau đó in Tổng n bưu phẩm, c phép so sánh.
* case "4": Đọc giờ bắt đầu và giờ kết thúc. Gọi in_window trong try...except ValueError. Nếu rỗng in Không có bưu phẩm trong khung giờ này, có dữ liệu thì in bằng show_rows(rows).
* case "5": In Tạm biệt! và break thoát vòng lặp.
* case _: In thông báo lựa chọn không hợp lệ.





## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Giải thuật merge_all:

1. Khởi tạo merged = [] (list kết quả rỗng) và total_comparisons = 0.
2. Duyệt lần lượt từng cặp (tên bưu cục, danh sách bưu phẩm) trong offices.
3. Với mỗi bưu cục, gọi merge_two(merged, danh sách bưu phẩm của bưu cục đó).
* Dùng hai con trỏ i, j duyệt qua left và right.
* Mỗi lần so sánh giờ nhận left[i][0] <= right[j][0], tăng biến đếm comparisons lên 1.
* Nếu nhỏ hơn hoặc bằng thì lấy phần tử của left đưa vào result và tăng i; ngược lại lấy phần tử của right và tăng j.
* Khi một trong hai list hết phần tử, chép toàn bộ phần còn lại của list kia vào result.


4. Cập nhật merged bằng list mới trả về và cộng dồn comparisons vào total_comparisons.
5. Sau khi duyệt hết các bưu cục, trả về (merged, total_comparisons).

Lưu đồ (dạng văn bản):
Bắt đầu -> merged = [], total = 0 -> Còn bưu cục chưa trộn? -> (Có) -> merged, c = merge_two(merged, parcels) -> total = total + c -> Quay lại kiểm tra -> (Không) -> Trả về (merged, total) -> Kết thúc.

Chạy tay trên 3 bưu cục mẫu:

* Bưu cục 1 (Cầu Giấy): trộn [] với [(07:10, VP1001), (08:40, VP1004), (10:05, VP1007)].
* Vì left rỗng nên vòng lặp while không chạy.
* Kết quả: [VP1001 (07:10), VP1004 (08:40), VP1007 (10:05)].
* Số phép so sánh: 0. Tổng: 0.


* Bưu cục 2 (Hà Đông): trộn kết quả trên với [(07:10, VP1002), (09:00, VP1005)].
* So sánh 1: 07:10 <= 07:10 (đúng, lấy VP1001).
* So sánh 2: 08:40 <= 07:10 (sai, lấy VP1002).
* So sánh 3: 08:40 <= 09:00 (đúng, lấy VP1004).
* So sánh 4: 10:05 <= 09:00 (sai, lấy VP1005).
* Chép phần còn lại: VP1007.
* Kết quả: [VP1001 (07:10), VP1002 (07:10), VP1004 (08:40), VP1005 (09:00), VP1007 (10:05)].
* Số phép so sánh lần này: 4. Tổng cộng: 0 + 4 = 4.


* Bưu cục 3 (Long Biên): trộn kết quả 5 phần tử trên với [(06:55, VP1003), (08:40, VP1006), (11:30, VP1008)].
* So sánh 1: 07:10 <= 06:55 (sai, lấy VP1003).
* So sánh 2: 07:10 <= 08:40 (đúng, lấy VP1001).
* So sánh 3: 07:10 <= 08:40 (đúng, lấy VP1002).
* So sánh 4: 08:40 <= 08:40 (đúng, lấy VP1004).
* So sánh 5: 09:00 <= 08:40 (sai, lấy VP1006).
* So sánh 6: 09:00 <= 11:30 (đúng, lấy VP1005).
* So sánh 7: 10:05 <= 11:30 (đúng, lấy VP1007).
* Chép phần còn lại: VP1008.
* Kết quả: [VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008].
* Số phép so sánh lần này: 7. Tổng cộng: 4 + 7 = 11.



## 4. Quy định cùng giờ

Trong hàm merge_two(left, right), điều kiện so sánh là left[i][0] <= right[j][0]. Khi hai bưu phẩm có cùng giờ nhận, dấu bằng khiến phần tử của list left luôn được ưu tiên lấy trước.

Kết hợp với thứ tự trộn lần lượt từ bưu cục đầu tiên đến bưu cục cuối cùng trong merge_all, mọi bưu phẩm đã nằm trong merged đều thuộc các bưu cục đứng trước bưu cục đang xét. Do đó, quy định cùng giờ thì bưu cục đứng trước đi trước luôn được bảo đảm tuyệt đối (ví dụ VP1001 của Cầu Giấy luôn đứng trước VP1002 của Hà Đông khi cùng giờ 07:10).

## 5. Chi phí khi có k bưu cục

Nếu có k bưu cục và mỗi bưu cục có m bưu phẩm:

* Lần trộn thứ 1 chép m phần tử.
* Lần trộn thứ 2 chép 2m phần tử.
* Lần trộn thứ 3 chép 3m phần tử.
* ...
* Lần trộn thứ k chép km phần tử.

Tổng số phần tử được chép qua các lần trộn lần lượt là m + 2m + 3m + ... + km = m * k * (k + 1) / 2, cỡ k^2 * m / 2.

Cách trộn khác tốn ít hơn: Dùng kỹ thuật chia để trị (trộn theo cặp nhị phân như Merge Sort) hoặc dùng cấu trúc Min-Heap (trộn k đường). Khi trộn theo cặp, tổng số phần tử được chép giảm từ cỡ k^2 * m xuống còn cỡ k * m * log2(k), nhanh hơn rất nhiều khi k lớn.