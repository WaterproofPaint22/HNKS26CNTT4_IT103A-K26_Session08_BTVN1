# Bảng trả lời

| Đo | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| Bề rộng `main` | 960 px | 351,35px |
| Bề rộng khung đặt lịch tính đến viền | 1011,2px | 351,35px |
| Mép phải khung đặt lịch ( lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1011,2px | 370,875px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30px/30px | 30px/37,5px |

## Giải thích

- Vì sao khung đặt lịch rộng 100% mà vẫn tràn: Vì mặc định trình duyệt dùng box-sizing: content-box, nên width: 100% chỉ tính riêng cho vùng nội dung (bằng bề rộng của main). Các lớp đệm (padding: 24px mỗi bên) và viền (border: 2px mỗi bên) bị cộng dồn thêm ra phía ngoài, làm tổng bề rộng của hộp lớn hơn phần tử cha 52 px (cộng thêm trước khi sửa main đang bị chốt cứng 960 px), dẫn đến khung bị tràn ra ngoài và trang phải cuộn ngang.

- Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt: Vì mục tiêu của việc đổi sang rem là giúp chữ phóng to theo cài đặt của người đọc để dễ đọc hơn.Padding và border chỉ đóng vai trò tạo khoảng thở thẩm mỹ và đường khung phân tách; nếu giữ cố định bằng px, khi chữ lớn lên khung vẫn giữ độ mảnh gọn gàng, không chiếm quá nhiều diện tích màn hình (đặc biệt là trên điện thoại 390 px) và không đẩy chữ xuống quá nhiều dòng.
