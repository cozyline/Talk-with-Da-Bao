# Talk with Đá Bào

App luyện nói tiếng Anh cho bé lớp 2, cùng chú chim Đá Bào. Nội dung theo 16 bài của sách Tiếng Anh 2 (Global Success) và 10 chủ đề giao tiếp chung.

- **Mở app:** https://cozyline.github.io/Talk-with-Da-Bao/
- **Trang giới thiệu cho phụ huynh:** https://cozyline.github.io/Talk-with-Da-Bao/gioi-thieu.html

## Bản lớp 6: Talk with Siro

App luyện nói tiếng Anh lớp 6 cùng Siro, theo 12 bài của sách Tiếng Anh 6 (Global Success) và 4 chủ đề luyện nói thêm. Nằm trong thư mục `lop6/`.

- **Mở app lớp 6:** https://cozyline.github.io/Talk-with-Da-Bao/lop6/
- **Sửa bài học lớp 6:** file `lop6/lessons.txt`

## Hội Tennis: app quản lý hội tennis (12–20 thành viên)

Nằm trong thư mục `tennis/`. Mở: https://cozyline.github.io/Talk-with-Da-Bao/tennis/

- **Thành viên:** họ tên, SĐT, trình độ NTRP, vai trò (chủ nhiệm/thủ quỹ), tạm nghỉ
- **Lịch chơi:** thêm buổi, tạo lịch lặp hàng tuần, điểm danh, thống kê chuyên cần
- **Chia cặp đánh đôi:** cân bằng theo trình độ hoặc ngẫu nhiên, theo số sân; người nghỉ lượt được ưu tiên lượt sau
- **Xếp hạng:** ghi tỉ số từng trận, bảng điểm (thắng 3, thua 1)
- **Quỹ:** đánh dấu đóng phí theo tháng, thu/chi khác, tiền sân tự trừ vào quỹ
- **Gửi vào nhóm Zalo:** sao chép lịch, kết quả chia cặp, danh sách chưa đóng quỹ, báo cáo quỹ
- Dữ liệu lưu trên máy của người dùng. Vào **Cài đặt** để tải bản sao lưu hoặc khôi phục từ file.

**Bản dùng chung qua mạng:** `tennis/chung.html` (mã nguồn). Bản này chạy trên claude.ai, dữ liệu lưu chung cho cả hội: ai được mời cũng thấy và cập nhật ngay, tự bấm "Tôi tham gia" buổi chơi. Mở trực tiếp file trên GitHub Pages thì chỉ xem được giao diện, không lưu được.

## Các file
| File | Nội dung |
|---|---|
| `index.html` | App Đá Bào |
| `lessons.txt` | Kịch bản bài học: chủ đề, câu hỏi, câu gợi ý, từ mới (`WORDS:`). Cách viết ghi ở đầu file. |
| `gioi-thieu.html` | Trang giới thiệu cho phụ huynh |
| `manifest.webmanifest`, `icon-180.png`, `icon-512.png` | Tên và biểu tượng khi thêm app ra màn hình chính |

## Sửa bài học
Mở `lessons.txt` trên GitHub, bấm biểu tượng bút (Edit), sửa rồi bấm **Commit changes**. Khoảng 1–2 phút sau app tự cập nhật.
