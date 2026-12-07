# HP40A-Firmware-Flasher

**Công cụ nạp firmware** và **khôi phục hệ thống (unbrick)** dành cho phần cứng HP40A.

## Tổng quan

HP40A-Firmware-Flasher hướng tới việc hỗ trợ giao tiếp kỹ thuật với Android TV Box phần cứng HP40A để khôi phục hệ thống, sửa chữa phần cứng, bảo trì thiết bị và thử nghiệm ROM tùy chỉnh hoặc firmware mã nguồn mở.

## Tính năng và tình trạng triển khai

- Nền tảng mục tiêu được dự án xác định: HP40A.
- README trước đây mô tả quy trình nạp firmware bằng batch trên Windows và trình điều khiển USB được đóng gói trong các tệp lưu trữ. Nội dung bên trong các tệp này chưa được kiểm tra độc lập; README này không xác nhận chức năng, độ an toàn, nguồn gốc, bản quyền hay khả năng tương thích của chúng.
- Cây thư mục hiện không có mã nguồn, tệp thực thi hoặc script nạp firmware độc lập ở thư mục gốc. Vì vậy, không thể xác nhận chức năng nhận diện thiết bị, kiểm tra kết nối, ghi image hay ghi log dựa trên nội dung hiện có.

## Yêu cầu và hướng dẫn sử dụng

### Yêu cầu được nêu trong hướng dẫn trước

- Máy tính Windows; hướng dẫn trước liệt kê Windows XP, Vista, 7, 8, 10 và 11 (32-bit hoặc 64-bit). Các phiên bản này chưa được kiểm thử độc lập.
- Thiết bị HP40A và cáp USB kết nối với máy tính.
- Quyền quản trị viên Windows nếu cần cài đặt trình điều khiển.
- USB được định dạng FAT32 nếu thực hiện quy trình chuẩn bị USB như hướng dẫn trước.

### Các bước hướng dẫn hiện có

Các bước dưới đây được giữ lại từ README cũ để bảo toàn thông tin thao tác của dự án. Hai gói RAR trong repository chưa được kiểm tra nội dung; các đường dẫn và tệp được nhắc đến bên trong gói chỉ được mô tả trong README cũ, chưa được xác minh. Hãy kiểm tra nguồn gốc, nội dung, quyền sử dụng và tính tương thích trước khi sử dụng. Việc ghi sai image hoặc gián đoạn quá trình có thể khiến thiết bị không khởi động được.

1. **Giải nén các gói lưu trữ:** README cũ hướng dẫn giải nén `hp40a khien evoca atv10.rar` và `Tool Driver.rar` vào thư mục dự án. Không đưa mật khẩu giải nén cũ vào README này; chỉ sử dụng mật khẩu từ nguồn hợp pháp và đáng tin cậy.
2. **Cài đặt trình điều khiển USB (theo hướng dẫn cũ):** Tắt thiết bị HP40A; mở thư mục `Tool Driver/usb_driver/`; cài đặt `android_winusb.inf` bằng quyền phù hợp và chọn thành phần tương ứng với hệ thống 32-bit hoặc 64-bit. Các tệp này nằm trong archive và chưa được xác minh.
3. **Chuẩn bị USB (theo hướng dẫn cũ):** Định dạng USB thành FAT32. README cũ đề cập đến việc ghi `EMMC_AUTO.BIN.BOOT1` lên USB bằng công cụ ghi image tương thích, sau đó cắm USB vào thiết bị. Chỉ thực hiện nếu đã xác minh tệp image và hiểu rõ thao tác ghi sẽ tác động lên thiết bị nào.
4. **Kết nối và vào chế độ phục hồi:** Kết nối HP40A với máy tính bằng cáp USB. README cũ mô tả thao tác dùng hai điểm tiếp xúc trên thiết bị rồi cấp nguồn để vào chế độ Recovery/Download, và chờ máy tính nhận kết nối USB. Thao tác phần cứng chưa được xác minh; hãy tham khảo tài liệu bảo trì phù hợp với đúng thiết bị.
5. **Chạy quy trình nạp (theo hướng dẫn cũ):** README cũ chỉ đến thư mục `hp40a khien evoca atv10/` và tệp `HP40a.bat`. Tệp batch chưa được kiểm tra, nên không thể xác nhận lệnh, tác động hoặc mức độ an toàn. Không chạy trước khi tự kiểm tra nội dung và xác minh nguồn.
6. **Chờ hoàn tất:** Nếu đã xác minh và tự quyết định tiếp tục, không ngắt kết nối nguồn hoặc USB trong quá trình ghi. README cũ nói thiết bị sẽ khởi động lại sau khi hoàn tất; điều này chưa được kiểm thử độc lập.

**Lưu ý:** README cũ có ghi một cách xử lý khi công cụ không tìm thấy thiết bị, nhưng phần hướng dẫn đó không đầy đủ trong nội dung đã kiểm tra. Không nên suy đoán hoặc áp dụng các thao tác thay đổi driver/thiết bị khi chưa có hướng dẫn đã xác minh.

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

Hai tệp RAR được lưu bằng Git LFS. Tệp con trỏ Git LFS ghi kích thước đối tượng lần lượt khoảng 52 MB và 584 MB. Tên tệp và README cũ không đủ để xác định chính xác nội dung archive.

## Miễn trừ trách nhiệm và thông báo pháp lý

Dự án hướng đến việc cung cấp cơ chế kỹ thuật giao tiếp và khôi phục phần mềm cho mục đích học tập, nghiên cứu, sửa chữa phần cứng, unbrick, thử nghiệm ROM tùy chỉnh hoặc firmware mã nguồn mở, bảo trì phần cứng và giảm thiểu rác thải điện tử. Chỉ sử dụng với thiết bị và phần mềm mà bạn có quyền bảo trì. Người dùng tự chịu trách nhiệm xác minh tính hợp pháp, nguồn gốc, tính toàn vẹn và khả năng tương thích của phần mềm/image, cũng như mọi hậu quả phát sinh.

**Tình trạng nội dung repository:** Repository hiện lưu trữ hai tệp RAR, trong đó README cũ mô tả một tệp là gói firmware. Nội dung và tình trạng quyền sử dụng của các archive chưa được xác minh. Vì vậy, hiện chưa thể khẳng định repository không chứa firmware độc quyền của bên thứ ba. Chủ repository nên kiểm tra các archive và xác minh quyền phân phối; nếu phát hiện nội dung độc quyền không được phép phân phối, cần gỡ bỏ và xử lý cả lịch sử Git, bao gồm lịch sử Git LFS nếu có. Dự án không chủ ý liên kết tới nơi tải firmware của bên thứ ba.

Tên HP40A chỉ được dùng để nhận diện phần cứng mà dự án hướng tới. Dự án độc lập, không tuyên bố là sản phẩm chính thức và không ngụ ý được nhà sản xuất phần cứng, nhà cung cấp dịch vụ hoặc bên thứ ba nào chứng thực.
