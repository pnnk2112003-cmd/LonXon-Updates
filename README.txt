LONXON UPDATE SERVER TEMPLATE

BỘ MẪU ĐÃ BAO GỒM BẢN 1.2.0
- manifest.json: thông tin phiên bản hiện tại và địa chỉ tải RBZ.
- releases/LonXon_Material_Manager_v1.2.0.rbz: gói cài đặt hiện tại.

CÁCH ĐƯA LÊN GITHUB (MIỄN PHÍ)
1. Tạo repository công khai tên LonXon-Updates.
2. Tải toàn bộ nội dung trong thư mục này lên repository, giữ nguyên cấu trúc thư mục.
3. Mở manifest.json và thay USERNAME bằng tên tài khoản GitHub của bạn.
4. Commit thay đổi.
5. Trong SketchUp > LonXon > Cập nhật, dán địa chỉ:
   https://raw.githubusercontent.com/USERNAME/LonXon-Updates/main/manifest.json
   (nhớ thay USERNAME bằng tài khoản GitHub của bạn), rồi nhấn KIỂM TRA CẬP NHẬT.

MỖI LẦN PHÁT HÀNH BẢN MỚI
1. Tăng VERSION trong mã nguồn, ví dụ 1.2.1.
2. Đóng gói RBZ mới và tải vào releases/ với tên có version.
3. Trên Windows chạy PowerShell:
   Get-FileHash .\LonXon_Material_Manager_v1.2.1.rbz -Algorithm SHA256
4. Sửa manifest.json: version = 1.2.1; download_url trỏ đến RBZ mới; sha256 = Hash vừa tính; cập nhật changelog.
5. Commit manifest.json. Những máy đã cài 1.2.0 sẽ thấy phiên bản 1.2.1 khi bấm Kiểm tra cập nhật.

LƯU Ý
- Repository phải để Public để SketchUp tải được file mà không cần đăng nhập.
- Chỉ dùng repository do bạn kiểm soát. SHA-256 giúp kiểm tra gói tải về có đúng nội dung đã khai báo trong manifest hay không.
- Mỗi người dùng chỉ cần cấu hình URL manifest một lần. Những lần sau chỉ cần bấm Kiểm tra cập nhật và Cập nhật ngay.
