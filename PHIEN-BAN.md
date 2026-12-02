# Phiên bản MepoCAD / Version info

| Mục | Giá trị |
|---|---|
| Phiên bản mới nhất | **3.6.10** |
| Nền tảng | Windows 64-bit |
| Dung lượng | 159.284.121 byte (≈ 152 MB) |
| SHA-256 | `6c1aa2a129f617aedc6231f154eb836ec6b20a309f97aec025a1ad46cfaa3617` |
| Tải về | <https://mepocad.com/downloads/MepoCAD-3.6.10-win-x64.zip> |
| Nguồn số liệu | <https://mepocad.com/cap-nhat.json> (tệp ứng dụng hỏi khi kiểm tra bản mới) |

Dạng máy đọc: [`phien-ban.json`](phien-ban.json). Cách tải và kiểm tra: [TAI-VE.md](TAI-VE.md).

## Ghi chú phát hành 3.6.10

Bản sửa lỗi, từ đợt kiểm như người dùng thật trên bản 3.6.9. Không đổi định dạng tệp: mở lại mọi bản vẽ cũ như thường.

- **Chọn và bắt điểm.** Chọn bằng khung khi tập chọn cũ còn sống không còn xoá nhầm dữ liệu. Bắt điểm nửa cạnh gần điểm đầu của lệnh. `EXPLODE` khối động ra đúng hình đang thấy. `LIST` kích thước và dòng đầu của Thuộc tính nhanh ghi đúng loại vật.
- **Giao diện.** Chọn ngôn ngữ xong, phím gõ lệnh vào đúng ô lệnh. Tên bản vẽ theo tên tệp khi lưu và mở. Dải tab bản vẽ cuộn tới tab đang mở. Chuỗi giao diện dịch đủ 50 ngôn ngữ.
- **Cầu MCP.** Cầu qua HTTP có thêm lớp đăng nhập OAuth 2.1 tuỳ chọn, chỉ bật khi chạy với `--public-url`; không bật thì cầu chạy y như trước. Lớp này mới có bài kiểm tự động, chưa thử với ChatGPT thật.
- **Chưa có trong bản này.** `DIMCONSTRAINT` nhánh Form (Static / Dynamic) vẫn báo "chưa có"; nhập tệp bản vẽ rất lớn (hơn 14.000 vật) vẫn chậm.

Ghi chú các bản cũ hơn: <https://mepocad.com/tai-ve>.

© 2026 MEPOCAD. Bảo lưu mọi quyền.
