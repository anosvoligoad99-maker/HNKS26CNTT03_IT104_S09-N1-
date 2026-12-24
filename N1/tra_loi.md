Câu 1:
| Khu vực | Kích thước 390 px | Kích thước 1280 px |
| :--- | :--- | :--- |
| Danh sách điều hướng | 2 dòng  | 1 dòng  |
| Danh sách nhãn | 4 dòng | 2 dòng |

Câu 2:
Vì `.variety-list` dùng `display: flex` nhưng mặc định có `flex-wrap: nowrap`, nên cả 8 nhãn đều bị nén nằm trên cùng một hàng ngang vượt quá mức chiều rộng màn hình (đặc biệt ở 390 px) và xảy ra ngang cho tới khi thêm `flex-wrap: wrap`.