# S04-B05 [Khá] Thuộc tính xác thực và kiểm bốn cách cho biểu mẫu Ba Lô Mây Trắng

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 30 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: Session 03 Lesson 02 (`required`, `placeholder`, `pattern`, `min`, `max`, `value`, `maxlength`); thuộc tính mới `minlength`; trình kiểm W3C, gửi thử, ngăn Accessibility

Tệp phát: `S04_B05.zip`, giải nén rồi mở thư mục `S04_B05/bai_05` (link tải gắn trên LMS)

## 1. Bối cảnh

Cửa hàng Ba Lô Mây Trắng đã có biểu mẫu đặt mua đủ các ô. Nhưng biểu mẫu chưa chặn gì: khách gõ họ tên một chữ, bỏ trống số điện thoại vẫn gửi được. Bài này thêm thuộc tính để trình duyệt chặn đơn thiếu hoặc sai dạng ngay khi khách bấm Đặt mua, rồi kiểm trang bằng bốn cách và ghi kết quả vào phiếu.

Cửa hàng, sản phẩm, người trong bài đều là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang có khung thẻ ngữ nghĩa đủ năm vùng; biểu mẫu gửi tới `/dat-mua` bằng `post`, đủ sáu ô chữ, hai nút thanh toán, ba ô dịch vụ, danh sách Tỉnh thành, ô Ghi chú giao hàng, nút "Đặt mua" và "Nhập lại". Chưa có thuộc tính xác thực nào.
- `starter/noi_dung.txt`: chữ của trang.
- `starter/ket_qua_kiem.md`: phiếu ghi kết quả kiểm, còn trống.
- `kiem_tra.py`; ảnh mẫu `mau/mau_390.png`, `mau/mau_1280.png`. Thư mục `cong_cu` nằm cạnh thư mục `bai_05`, giữ nguyên.

**Thuộc tính mới `minlength`.** Bạn đã học `maxlength`: số ký tự tối đa của ô. `minlength` là **số ký tự tối thiểu**. `minlength` chỉ kiểm khi ô đã có chữ; ô để trống vẫn qua. Ô nào vừa bắt buộc nhập vừa cần đủ số ký tự thì ghi cả `required` lẫn `minlength`. Ví dụ (không thuộc bài):

```html
<label for="ma-gioi-thieu">Mã giới thiệu</label>
<input type="text" id="ma-gioi-thieu" name="ma_gioi_thieu" minlength="6" maxlength="10">
```

## 3. Việc cần làm

1. Thêm thuộc tính cho các ô để trình duyệt kiểm đúng quy định dưới đây. Chữ gợi ý chỉ là ví dụ, ô nào cũng giữ nhãn của nó.

   | Ô | Quy định của cửa hàng |
   |---|---|
   | Họ tên | Bắt buộc; ít nhất 2 ký tự; chữ gợi ý `Ví dụ: Lê Minh Thư` |
   | Email | Bắt buộc; chữ gợi ý `ten@example.com` |
   | Mật khẩu | Bắt buộc; ít nhất 8 ký tự |
   | Số điện thoại | Bắt buộc; đúng 10 chữ số, chữ số đầu là 0; chữ gợi ý `0912345678` |
   | Số lượng | Bắt buộc; từ 1 đến 3; giá trị ban đầu 1 |
   | Ngày nhận hàng | Bắt buộc |
   | Phương thức thanh toán | Bắt buộc chọn một |
   | Dịch vụ kèm theo, Tỉnh thành | Không thêm gì |
   | Ghi chú giao hàng | Không bắt buộc; tối đa 200 ký tự; chữ gợi ý `Ví dụ: gọi trước khi giao 15 phút` |

2. Script: chạy `python kiem_tra.py 5`, sửa tới khi mọi mục đạt. Ghi số mục đạt vào phiếu. Trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload"): **không lỗi và không cảnh báo**.
3. Gửi thử: mở `index.html` trực tiếp bằng trình duyệt (bấm đúp tệp). Dữ liệu thử: Họ tên `Lê Minh Thư`, Email `minhthu@example.com`, Mật khẩu `maytrang26`, Số điện thoại `0912345678`, Số lượng 1, Ngày nhận hàng 05/12/2026, Trả tiền mặt khi nhận hàng, Gói quà, Đà Nẵng. Gõ các ô chữ bằng bàn phím.
   - Lần 1: không điền gì, bấm Đặt mua. Ghi con trỏ dừng ở ô nào.
   - Lần 2: điền dữ liệu thử nhưng mật khẩu gõ `may2026` (7 ký tự). Ghi con trỏ dừng ở ô nào.
   - Lần 3: điền đủ dữ liệu thử. Ghi thanh địa chỉ hiện gì sau khi bấm.
   - Lần 4: đổi tạm `method` thành `get`, lưu, tải lại trang, gửi như lần 3. Ghi thanh địa chỉ hiện gì. **Đổi lại `post`, lưu.**
4. Ngăn Accessibility: F12, thẻ Elements, chọn từng vùng rồi từng ô. Ghi số vùng, vai trò từng vùng, tên (Name) của ô mật khẩu. Rồi chế độ thiết bị 390 px và bề rộng 1280 px: đọc được, không cuộn ngang.
5. Điền đủ các dòng của phiếu `ket_qua_kiem.md` bằng điều bạn thấy trên máy mình, không chép từ đề.

Không có máy chủ nào nhận đơn của bạn. Lần 3 trang báo "không tìm thấy tệp" là bình thường: biểu mẫu đã qua mọi bước kiểm và được gửi tới `/dat-mua`, chỉ là không có máy chủ ở đó.

## 4. Kết quả mong đợi

- Ô Họ tên, Email, Số điện thoại, Ghi chú giao hàng hiện chữ gợi ý mờ; ô Số lượng hiện sẵn số 1.
- Script báo mọi mục đạt. Trình kiểm W3C: 0 lỗi, 0 cảnh báo.
- Gửi thử thiếu hoặc sai thì bị chặn ở ô sai đầu tiên tính từ trên xuống; gửi bằng `post` thì địa chỉ không chứa dữ liệu nào.
- Ngăn Accessibility: 5 vùng. Không cuộn ngang ở 390 px và 1280 px.
- Phiếu `ket_qua_kiem.md` điền đủ; `index.html` nộp vẫn dùng `post`.

![Trang hoàn chỉnh ở 390 px](mau/mau_390.png)

![Trang hoàn chỉnh ở 1280 px](mau/mau_1280.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script:

1. VS Code: File, Open Folder, mở thư mục `bai_05`.
2. Menu Terminal, New Terminal.
3. Gõ `python kiem_tra.py 5` rồi Enter. Windows báo không có lệnh `python` thì thử `py kiem_tra.py 5`; macOS thử `python3 kiem_tra.py 5`.

Lỗi thường gặp:

- Ghi `maxlength="8"` cho mật khẩu: đó là tối đa 8 ký tự, ngược với quy định.
- Có `minlength="8"` nhưng quên `required`: để trống mật khẩu vẫn gửi được.
- Mẫu số điện thoại chỉ nhận 9 chữ số: đếm lại, chữ số 0 rồi bao nhiêu chữ số nữa?
- Thêm `required` cho Ghi chú giao hàng: khách không có gì để ghi chú cũng bị chặn.
- Quên đổi `method` về `post` sau lần gửi thử 4.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S04_B05` (ví dụ `CNTT1_IT104_S04_B05`). Gốc kho là nội dung thư mục `starter` sau khi làm: `index.html`, `ket_qua_kiem.md`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
