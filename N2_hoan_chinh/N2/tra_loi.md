# Kết quả bài N2

- Ở chiều rộng 390 px: nhãn ngày mở cửa nằm trên **3 dòng** (3, 3, 1 nhãn).
- Ở chiều rộng 1280 px: nhãn ngày mở cửa nằm trên **1 dòng** (7 nhãn).
- Khoảng từ gian cuối đến mép dưới của `.exhibit-list` trước khi sửa: **1rem = 16px**, do `.exhibit` có `margin-bottom: 1rem`.
- Khoảng từ gian cuối đến mép dưới của `.exhibit-list` sau khi sửa: **0px**, do đã bỏ lề dưới của `.exhibit`; khoảng cách giữa các gian được tạo bằng `gap: 1rem` trên `.exhibit-list`.

## Các thay đổi CSS

- `.visit-days`: thêm `display: flex`, `flex-flow: row wrap`, `row-gap: 0.75rem`, `column-gap: 0.5rem`, `padding: 0` và `list-style: none`.
- `.exhibit-list`: thêm `display: flex`, `flex-direction: column` và `gap: 1rem`.
- `.exhibit`: đổi `margin-bottom` thành `0`.
