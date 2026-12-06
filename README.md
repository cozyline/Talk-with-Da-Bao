# Talk with Đá Bào

App luyện nói tiếng Anh cho bé lớp 2, cùng chú chim Đá Bào. Nội dung theo 16 bài của sách Tiếng Anh 2 (Global Success) và 10 chủ đề giao tiếp chung.

- **Mở app:** https://cozyline.github.io/Talk-with-Da-Bao/
- **Trang giới thiệu cho phụ huynh:** https://cozyline.github.io/Talk-with-Da-Bao/gioi-thieu.html

## Bản lớp 6: Talk with Siro

App luyện nói tiếng Anh lớp 6 cùng Siro, theo 12 bài của sách Tiếng Anh 6 (Global Success) và 4 chủ đề luyện nói thêm. Nằm trong thư mục `lop6/`.

- **Mở app lớp 6:** https://cozyline.github.io/Talk-with-Da-Bao/lop6/
- **Sửa bài học lớp 6:** file `lop6/lessons.txt`

## Tennis Group: app quản lý hội tennis

Nằm trong thư mục `tennis/`. Một file `tennis/index.html` chạy được ở hai nơi:
- **Bản web và điện thoại** (giống Đá Bào): https://cozyline.github.io/Talk-with-Da-Bao/tennis/. Cài lên màn hình chính được. Dữ liệu chung lưu trên Firebase (miễn phí). Đăng nhập bằng Google hoặc email, chủ app cấp quyền ghi. Hướng dẫn bật Firebase: [`tennis/HUONG-DAN-FIREBASE.md`](tennis/HUONG-DAN-FIREBASE.md).
- **Bản trên claude.ai**: https://claude.ai/artifact/JLfzTMwLiYeUKD29tFydHz (phát hành lại `tennis/index.html` lên artifact).

Chức năng: thành viên, Ban điều hành, lịch chơi, chia cặp ngẫu nhiên, xếp hạng (thắng 3, hòa 1), hội phí và tiền banh, quỹ minh bạch, tournament, đơn gia nhập (khảo sát 12 kỹ thuật), nhắc phí qua Zalo, slide giới thiệu.

| File trong `tennis/` | Nội dung |
|---|---|
| `index.html` | App Tennis Group |
| `firebase-config.js` | Cấu hình Firebase của hội (không phải mật khẩu) |
| `firestore.rules` | Quy tắc bảo mật dữ liệu: dán vào Firebase Console |
| `HUONG-DAN-FIREBASE.md` | Hướng dẫn bật bản web từng bước |
| `manifest.webmanifest`, `icon-*.png` | Tên và biểu tượng khi cài lên điện thoại |
| `ban-cu.html` | Bản cũ chỉ lưu trên máy (giữ lại để lấy dữ liệu cũ nếu cần) |

## Các file
| File | Nội dung |
|---|---|
| `index.html` | App Đá Bào |
| `lessons.txt` | Kịch bản bài học: chủ đề, câu hỏi, câu gợi ý, từ mới (`WORDS:`). Cách viết ghi ở đầu file. |
| `gioi-thieu.html` | Trang giới thiệu cho phụ huynh |
| `manifest.webmanifest`, `icon-180.png`, `icon-512.png` | Tên và biểu tượng khi thêm app ra màn hình chính |

## Sửa bài học
Mở `lessons.txt` trên GitHub, bấm biểu tượng bút (Edit), sửa rồi bấm **Commit changes**. Khoảng 1–2 phút sau app tự cập nhật.
