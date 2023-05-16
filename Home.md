# Welcome to the CheckinV3-Wiki!

# #1 Đón tiếp: Khoa CĐHA

Khởi tạo: `12/12/2022`  
Cập nhật: `16/05/2023`

## Hướng dẫn cấu hình chung

Nhập license hệ thống lần đầu tiên khi khởi chạy chương trình!

Các phím tắt:

- F2: Mở giao diện cấu hình khởi động, ghi nhập giá trị thì giao diện sẽ tự động gợi nhắc
- F1: Mở file cài đặt (hiển thị toàn bộ các cấu hình hệ thống, khuyến nghị sử dụng chức năng F2)

### Màn hình dành cho bệnh nhân (Cây lấy phiếu đón tiếp)

1. Mở giao diện cấu hình (F2)

- Nhập: Tên BV
- Nhập: Tên Khoa
- Main Form: `XepHang/LaySoDonTiepCDHA`
- Lobby Form: `(Bỏ qua cấu hình này)`
- hisConnectorAPI: Nhập địa chỉ kết nối HIS, ví dụ: `https://bvdkdomain.example.com/async`
- cdhaFilters: Thêm mã loại DVKT được phép lấy số đón tiếp tại cây (F1, cấu hình nâng cao)

2. Hoàn tất cấu hình

- Bấm: Về trang chủ
- Bấm: Vào trang chính

3. Các chức năng

- Quẹt mã vạch đón tiếp: QRCode, Barcode, CCCD
- Hiển thị danh sách chỉ định DVKT
- Tích chọn in phiếu chỉ định và cấp số đón tiếp (optional)
- Chọn phòng thực hiện nếu DVKT có nhiều hơn 2 phòng (optional).

![image](https://github.com/hsdt/CheckinV3-Wiki/assets/3768250/cb0b6c54-0314-40bf-a788-06fcc1daca40)

* Lưu ý: Phòng thực hiện và DVKT được cấu hình trên hệ thống Cloud CheckinV3.

## Màn hình dành cho Kỹ thuật viên

1. Mở giao diện cấu hình (F2)

- Nhập: Tên BV
- Nhập: Tên Khoa
- Nhập: Mã cửa đón tiếp
- Main Form: `XepHang/DsChoDonTiepCDHA`
- Lobby Form: `XepHang/GoiSttDonTiepCDHA`
- hisConnectorAPI: Nhập địa chỉ kết nối HIS, ví dụ: `https://bvdkdomain.example.com/async`
- ON/OFF: Tự động mở màn hình chờ gọi tên
- ON/OFF: Tự động mở chỉ khi có 02 màn hình
- ON/OFF: Phím tắt chức năng màn hình chính. Mục 4 hoạt động được, khi cấu hình này được bật ON

2. Hoàn tất cấu hình

- Bấm: Về trang chủ
- Bấm: Vào trang chính

3. Các chức năng

- Bấm gọi số: **Gọi BN**
- Bấm xác nhận bệnh nhân đã vào phòng: **Đã vào phòng**
- Thông tin bệnh nhân đang được gọi
- Xem các thông tin: Số bệnh nhân đã phát phiếu đón tiếp, số bệnh nhân đã gọi.

4. Phím tắt chức năng

- F8: Gọi bệnh nhân hiện tại
- F9: Gọi bệnh nhân tiếp theo

Lưu ý: Bật cấu hình sử dụng phím tắt

![image](https://github.com/hsdt/CheckinV3-Wiki/assets/3768250/edfbac69-dc4a-48ba-945c-0c139dda6c48)

# #2 Đón tiếp: Khoa Xét nghiệm

Khởi tạo: `12/12/2022`  
Cập nhật: `16/05/2023`

To be update ...

# FAQ: Tình huống thường gặp

### Q: 3. Thu ngắn phiếu in và in đậm phòng thực hiện lên đậm và to

A: Chỉnh sửa cấu hình mẫu phiếu in => sử dụng hệ thống Cloud để sửa mẫu (html)

### Q: 4. Thêm chữ phòng vào trước phòng thực hiện khi đọc ( hiện tại là đang đọc Nguyễn Văn A SN… vào XQuang số 1)

A: Thêm cấu hình `lobby.template`, ví dụ:

```json
	"lobby": {
		"action": "none",
		"template": "Mời bệnh nhân {{tenBenhNhan}} sinh năm {{namSinh}}, vào phòng {{tenPhong}}"
	},
```