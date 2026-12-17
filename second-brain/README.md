# Second brain dùng chung mọi máy

Thư mục này giúp Claude trả lời giống nhau dù chị làm ở máy nào: máy 1, máy 2, máy khác, hay phiên chạy trên đám mây.
Nó chỉ chứa **quy tắc, công thức và quy trình đã được chị duyệt**. Không có số liệu thật.

## Ba lớp, mỗi lớp một chỗ

| Lớp | Để ở đâu | Máy nào đọc được | Ví dụ |
|---|---|---|---|
| Quy tắc và công thức đã duyệt | Repo này (`CLAUDE.md`, `second-brain/`) | Mọi máy, mọi phiên | Đối chiếu 2 nguồn, công thức công nợ NCC, hoa hồng CTV |
| Bảng tham số của siêu thị | Drive của chị (thư mục riêng, không chia sẻ) | Máy có đăng nhập Drive của chị | Bảng % chiết khấu từng NCC, danh sách CTV |
| Dữ liệu thật và bản gốc vault | Máy của chị (raw, wiki, production, bộ nhớ) | Chỉ máy đó | Hóa đơn, đơn hàng, lương, BHXH, sao kê |

Nguyên tắc: **bản gốc ở máy, bản sao đã duyệt ở repo.** Sửa luật thì sửa ở `CLAUDE.md` của vault trên máy trước, rồi đưa lên đây qua một PR để chị duyệt.

## Danh sách tệp

- `01-quy-tac-so-lieu.md`: cách kiểm tra và trình bày số liệu.
- `02-cong-thuc-sieu-thi.md`: công thức công nợ NCC, hoa hồng CTV, nguồn và thứ tự làm.
- `03-quy-trinh-phien.md`: mở phiên, khép phiên, ghi việc treo.
- `04-khong-dua-len.md`: danh sách thứ không bao giờ đưa lên repo hay Drive chia sẻ.

## Dùng thế nào trên từng loại máy

**Phiên Claude trên đám mây (claude.ai, project này):** repo đã gắn vào project, Claude tự đọc `CLAUDE.md` và thư mục này. Chị không phải làm gì.

**Máy mới hoặc máy khách chưa có vault:**
1. Cài Git, rồi chạy `git clone https://github.com/caothe61289-netizen/tro-ly-family-wellness`.
2. Mở Claude ngay trong thư mục vừa tải về. Claude đọc được hiến chương và second brain.
3. Không chép dữ liệu thật sang máy khách. Cần số liệu thật thì làm qua máy chính bằng điều khiển từ xa.

**Máy chính có vault (ví dụ thư mục laude):** thêm một dòng vào `CLAUDE.md` của vault để Claude đọc cả bản trên repo:

> Đọc thêm hiến chương và quy tắc dùng chung ở `<đường dẫn repo>\CLAUDE.md` và `<đường dẫn repo>\second-brain\`. Hai nơi nói khác nhau thì dừng lại hỏi chị.

Định kỳ chạy `git pull` trong thư mục repo để lấy bản mới.

## Khi nào cập nhật

- Chị duyệt một quy tắc mới, một công thức mới, hay sửa tỉ lệ hoa hồng: Claude mở PR sửa tệp ở đây.
- Chị gộp PR thì mọi máy đọc được bản mới ở lần mở phiên sau.
