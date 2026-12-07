# HP40A-Firmware-Flasher

**Công cụ nạp firmware** và **khôi phục hệ thống (unbrick)** dành cho phần cứng HP40A.

## Tổng quan

HP40A-Firmware-Flasher hướng tới việc hỗ trợ giao tiếp kỹ thuật với Android TV Box phần cứng HP40A để khôi phục hệ thống, sửa chữa phần cứng, bảo trì thiết bị và thử nghiệm ROM tùy chỉnh hoặc firmware mã nguồn mở.

## Tính năng và tình trạng triển khai

- Nền tảng mục tiêu được dự án xác định: HP40A.
- README trước đây mô tả quy trình nạp firmware bằng batch trên Windows và trình điều khiển USB được đóng gói trong các tệp lưu trữ. Nội dung bên trong các tệp này chưa được kiểm tra độc lập; README này không xác nhận chức năng, độ an toàn, nguồn gốc, bản quyền hay khả năng tương thích của chúng.
- Cây thư mục hiện không có mã nguồn, tệp thực thi hoặc script nạp firmware độc lập ở thư mục gốc. Vì vậy, không thể xác nhận chức năng nhận diện thiết bị, kiểm tra kết nối, ghi image hay ghi log dựa trên nội dung hiện có.

## Hướng Dẫn Cài Đặt

### Bước 1: Cài Đặt Driver USB + USB
#### Cài đặt driver USB
1. Tắt thiết bị HP40A hoàn toàn
2. Mở thư mục `Tool Driver/usb_driver/`
3. Nhấp chuột phải vào `android_winusb.inf` → **Install**
4. Chọn thư mục tương ứng với hệ thống của bạn:
   - **Windows 32-bit**: Dùng driver từ thư mục `i386/`
   - **Windows 64-bit**: Dùng driver từ thư mục `amd64/`
5. Chờ quá trình cài đặt hoàn tất

#### Chuẩn bị USB
1. Cắm một USB vào máy tính
2. Định dạng USB sang FAT32 (chuột phải vào ổ USB → Format → Chọn FAT32)
3. Dùng Win32DiskImager hoặc công cụ tương tự để ghi file `EMMC_AUTO.BIN.BOOT1` vào USB
4. Sau khi ghi xong, rút USB ra khỏi máy tính và cắm vào HP40A ở cổng USB màu đen

### Bước 2:

1. Kết nối HP40A với máy tính bằng cáp USB
2. Chuyển thiết bị vào chế độ Recovery/Download:
![Recovery Mode](image.png)
![Download Mode](reset.png)
- Chạm 2 điểm trên thiết bị sau đó cắm nguồn để vào Recovery Mode
- Chờ đến khi Laptop nhận thiết bị(âm thanh kết nối USB).

3. Mở thư mục `HP40A-Firmware-Flasher/hp40a khien evoca atv10/`
4. Nhấp đôi vào `HP40a.bat` để khởi động quá trình flash
5. Chờ quá trình hoàn tất (không ngắt kết nối USB)
6. Thiết bị sẽ khởi động lại tự động

**Lưu ý*: Quá trình flash nếu hiện thông báo: `<... any device>` thì rút nguồn thiết bị>cắm nguồn>mở device manager trên máy tính>chọn thiết bị có dấu chấm than>cập nhật driver>chọn driver ở thư mục `Tool Driver/usb_driver`. Sau đó chạy lại `HP40a.bat`.

## Cấu trúc repository

```text
HP40A-Firmware-Flasher/
├── .gitattributes                         # Cấu hình Git LFS cho tệp RAR
├── README.md
├── Tool Driver.rar                        # Tệp Git LFS; nội dung chưa được kiểm tra
├── hp40a khien evoca atv10.rar             # Tệp Git LFS; nội dung chưa được kiểm tra
├── image.png                              # Hình tham khảo
└── reset.png                              # Hình tham khảo
```

## Miễn trừ trách nhiệm và thông báo pháp lý

Dự án hướng đến việc cung cấp cơ chế kỹ thuật giao tiếp và khôi phục phần mềm cho mục đích học tập, nghiên cứu, sửa chữa phần cứng, unbrick, thử nghiệm ROM tùy chỉnh hoặc firmware mã nguồn mở, bảo trì phần cứng và giảm thiểu rác thải điện tử. Chỉ sử dụng với thiết bị và phần mềm mà bạn có quyền bảo trì. Người dùng tự chịu trách nhiệm xác minh tính hợp pháp, nguồn gốc, tính toàn vẹn và khả năng tương thích của phần mềm/image, cũng như mọi hậu quả phát sinh.

**Tình trạng nội dung repository:** Repository hiện lưu trữ hai tệp RAR, trong đó README cũ mô tả một tệp là gói firmware. Nội dung và tình trạng quyền sử dụng của các archive chưa được xác minh. Vì vậy, hiện chưa thể khẳng định repository không chứa firmware độc quyền của bên thứ ba. Chủ repository nên kiểm tra các archive và xác minh quyền phân phối; nếu phát hiện nội dung độc quyền không được phép phân phối, cần gỡ bỏ và xử lý cả lịch sử Git, bao gồm lịch sử Git LFS nếu có. Dự án không chủ ý liên kết tới nơi tải firmware của bên thứ ba.

Tên HP40A chỉ được dùng để nhận diện phần cứng mà dự án hướng tới. Dự án độc lập, không tuyên bố là sản phẩm chính thức và không ngụ ý được nhà sản xuất phần cứng, nhà cung cấp dịch vụ hoặc bên thứ ba nào chứng thực.
