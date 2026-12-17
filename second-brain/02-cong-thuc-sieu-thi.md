# Công thức kế toán siêu thị đã duyệt

Chỉ ghi công thức và căn cứ. Tỉ lệ từng NCC, tên CTV và số liệu thật để trên máy và Drive của chị.

## 1. Công nợ nhà cung cấp (NCC) hàng tháng

**Công thức mặc định (cách 1, chị chọn ngày 17/12/2026):**

> Phải trả NCC trong tháng = Doanh số bán hàng của NCC trong tháng × (1 − % chiết khấu NCC dành cho siêu thị)

- Căn cứ doanh số: đơn bán **đã xuất hóa đơn** và **đã giao hàng thành công** trong tháng.
- Hợp với hàng ký gửi, bán hộ: siêu thị chỉ trả phần đã bán, hàng còn tồn chưa trả.
- Một số NCC chị duyệt tính theo **giá mua vào** thay cho cách 1 (có NCC tính cả thuế). Danh sách NCC ngoại lệ nằm trong bảng chiết khấu trên máy và Drive.
- NCC chưa có tỉ lệ trong bảng thì để trống, đánh dấu và hỏi chị, không tự điền.

**Nguồn cần có (đối chiếu chéo):**
1. Hóa đơn mua vào trên trang Tổng cục Thuế (có mã, không mã).
2. Phiếu nhập kho trên web siêu thị.
3. Đơn bán đã xuất hóa đơn, đã giao thành công trên web siêu thị.
4. Bảng tỉ lệ % chiết khấu từng NCC.
5. Tồn đầu kỳ (cuối tháng trước), nếu có.

**Kết quả:** mỗi NCC một bảng (một sheet), gồm nhập, xuất, tồn kho và giá trị công nợ theo % chiết khấu. Có khối "Kiểm tra số liệu".

**Hai cách còn lại (chỉ dùng khi chị chỉ định):**
- Cách 2, hàng mua đứt: phải trả = giá trị nhập theo hóa đơn × (1 − % chiết khấu).
- Cách 3: giá vốn của số lượng đã bán. Thường dùng để tính giá vốn, ít dùng cho công nợ.

## 2. Hoa hồng cộng tác viên (CTV)

> Hoa hồng = Doanh thu **trước thuế** của CTV trong kỳ × tỉ lệ theo hạng

| Hạng CTV | Tỉ lệ |
|---|---|
| C | 20% |
| E | 10% |

- Kỳ tính và người duyệt: chưa chốt, hỏi chị trước khi chạy.
- Thuế TNCN trên hoa hồng: chưa có kết luận đã duyệt. Phải tra văn bản gốc và hỏi chị, không tự áp.

## 3. Thứ tự làm một việc đối chiếu

1. Nêu kế hoạch ngắn cho chị duyệt.
2. Lấy dữ liệu bằng cách **đọc và xuất** (không bấm cập nhật, không sửa gì trên web, phần mềm hóa đơn, EasyBooks).
3. Lưu dữ liệu thô vào thư mục làm việc trên máy.
4. Tính bằng công thức chạy lại được, đối chiếu 2 nguồn.
5. Lệch thì dừng, hỏi chị.
6. Xuất kết quả, chờ chị duyệt rồi mới đưa vào production và Drive.
