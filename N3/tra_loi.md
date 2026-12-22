# Trả lời bài N3

- **Phần đầu trang:** `.header` dùng `position: sticky` với điểm tựa là mép trên khung nhìn (`top: 0`) và `z-index: 20`, nên thanh tiêu đề luôn dính phía trên và nằm trên các thẻ món khi cuộn.
- **Nhãn “Món mới”:** `.menu-item` dùng `position: relative` làm điểm tựa. `.new-tag` dùng `position: absolute`, `top: 0.75rem`, `right: 0.75rem`, `margin: 0`. Vì vậy nhãn được đặt ở góc trên bên phải thẻ mà không làm thẻ dịch chuyển. Khoảng đệm bên phải cho tên món ở cả màn hình và riêng ở 390 px ngăn nhãn đè lên chữ.
- **Nút “Gọi đặt bàn”:** `.call-button` dùng `position: fixed` với `right: 1rem` và `bottom: 1rem`, nên điểm tựa là khung nhìn và nút luôn cách 16 px hai mép khi cuộn tới đâu. `z-index: 10` đặt nút trên thẻ món.
- **Chân trang:** `footer` có `padding-bottom: 5rem`, tạo vùng đệm đủ để dòng địa chỉ không bị nút che khi cuộn hết trang.

Nếu bỏ `z-index` khỏi nút, nút vẫn được cố định theo khung nhìn, nhưng lớp cố định của nó có thể nằm sau thẻ món/đối tượng có thứ tự lớp khác. Vì phần tử đứng trước `main` trong mã nguồn không tự đảm bảo nằm trên, cần một `z-index` nhỏ để xác định thứ tự lớp và giữ nút phía trên thẻ món.
