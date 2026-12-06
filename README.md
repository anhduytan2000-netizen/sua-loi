1. Chuẩn bị trước khi cài đặt
Yêu cầu hệ thống

Thành phần	Yêu cầu
Hệ điều hành	Windows 10 / 11
PowerShell	Windows PowerShell 5.1 trở lên
Internet	Cần khi tải từ GitHub
RAM	4 GB trở lên khuyến nghị
Quyền Admin	Chỉ cần cho một số chức năng
Định dạng	.ps1


Lưu ý quan trọng:
- Không cần cài thêm Python.
- Không cần cài thư viện bên ngoài.
- Không cần tắt Windows Defender.
- Không cần tắt Windows Update.
- Nên giữ Bitdefender hoạt động nếu bạn đang sử dụng nó.
2. Tải WinMaster Utility





```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/sua-loi/main/code" | iex
```





GitHub

Nơi lưu trữ mã nguồn để sử dụng IRM | IEX
Mở GitHub

Bước 1: Tải file WinMaster:

 WinMaster.ps1⁠

Bước 2: Tạo tài khoản GitHub nếu chưa có.

Bước 3: Tạo repository mới, ví dụ:

WinMaster-Utility

Bước 4: Upload file WinMaster.ps1 vào repository.

Bước 5: Mở file trên GitHub, chọn nút Raw.

Bạn sẽ có đường dẫn dạng:
https://raw.githubusercontent.com/
USERNAME/WinMaster-Utility/main/WinMaster.ps1


Đây là đường dẫn mẫu. Hãy thay USERNAME bằng tên tài khoản GitHub của bạn.
3. Chạy bằng IRM | IEX
Cách chạy trực tiếp
Mở Windows PowerShell.

Không nhất thiết phải chạy Administrator ngay từ đầu.

Dán lệnh sau:
irm "https://raw.githubusercontent.com/USERNAME/WinMaster-Utility/main/WinMaster.ps1" | iex


Nhấn Enter.

Nếu đường dẫn đúng và tải thành công, WinMaster sẽ hiện menu.
WINMASTER UTILITY 1.0
Windows maintenance toolkit

[1] System information
[2] Clean temporary files
[3] Disk health and storage
[4] Startup apps
[5] Microsoft Defender status
[6] Create restore point
[7] Repair Windows files
[8] Open Windows tools
[0] Exit

Select option:


Giao diện dự kiến khi chạy

4. Hướng dẫn từng chức năng
Phím	Chức năng	Công dụng
1	System Information	Xem CPU, RAM, Windows
2	Temp Cleaner	Dọn file tạm
3	Disk Health	Kiểm tra ổ đĩa
4	Startup Apps	Xem ứng dụng khởi động
5	Defender	Kiểm tra bảo vệ
6	Restore Point	Tạo điểm khôi phục
7	DISM + SFC	Kiểm tra, sửa file hệ thống
8	Windows Tools	Mở công cụ Windows
0	Exit	Thoát

Chức năng 1 – System Information
Hiển thị:
- Tên máy tính.
- Phiên bản Windows.
- CPU.
- RAM tổng.
- RAM còn trống.
- Dung lượng ổ đĩa.
Chức năng 2 – Temp Cleaner
Dọn các file trong:
- %TEMP%
- C:\Windows\Temp
Lưu ý
File đang được Windows sử dụng có thể không xóa được. Không nên tự ý xóa toàn bộ thư mục Windows hoặc Prefetch.
Chức năng 3 – Disk Health
Kiểm tra:
- Tình trạng ổ đĩa.
- Dung lượng còn trống.
- Dung lượng tổng.
- Loại ổ đĩa nếu Windows cung cấp thông tin.
Chức năng 4 – Startup Apps
Hiện tại chỉ xem danh sách ứng dụng khởi động, không tự động vô hiệu hóa chúng.
Chức năng 5 – Defender
Kiểm tra trạng thái Microsoft Defender.

Nếu Bitdefender đang quản lý antivirus, một số thông tin Defender có thể không khả dụng. Điều này không nhất thiết có nghĩa máy tính đang không được bảo vệ.
Chức năng 6 – Restore Point
Tạo điểm khôi phục hệ thống.

Yêu cầu:
- Quyền Administrator.
- System Protection đã được bật.
- Windows cho phép tạo điểm khôi phục.
Chức năng 7 – DISM + SFC
Chạy hai công cụ sửa chữa Windows:
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow


Không tắt máy giữa quá trình sửa chữa.
Chức năng 8 – Windows Tools
Mở nhanh:
- Task Manager.
- Windows Update.
- Storage Settings.
- Installed Apps.
- Device Manager.
5. Những điều tuyệt đối cần lưu ý
An toàn hệ thống

1. Không chạy script tải từ GitHub lạ.
2. Không tắt Defender để chạy công cụ.
3. Không xóa Registry tùy tiện.
4. Không tắt dịch vụ Windows hàng loạt.
5. Tạo Restore Point trước khi chỉnh sửa hệ thống.
6. Không chạy nhiều công cụ tối ưu cùng lúc.
7. Không tin rằng mọi thao tác dọn RAM đều giúp tăng FPS.

Đặc biệt, irm | iex thực thi nội dung tải về ngay lập tức. Nếu GitHub bị thay đổi mã nguồn, lệnh tiếp theo cũng sẽ chạy mã mới. Vì vậy nên kiểm tra mã nguồn và dùng bản phát hành đáng tin cậy.
6. Kiểm tra WinMaster trước khi sử dụng
Bạn có thể tải script về và kiểm tra trước bằng:
$script = irm "URL_RAW_CUA_BAN"
$script | Set-Content "$env:TEMP\WinMaster.ps1"
notepad "$env:TEMP\WinMaster.ps1"


Sau khi xem xét nội dung, chạy bằng:
& "$env:TEMP\WinMaster.ps1"


Cách này an toàn và dễ kiểm tra hơn chạy IEX trực tiếp.

7. Lộ trình WinMaster 2.0
WinMaster Roadmap
Đề xuất

1. WinMaster 1.0
   Đã có mã nguồn
   217 dòng PowerShell, menu và công cụ bảo trì cơ bản.
2. WinMaster 2.0
   Dự kiến
   GUI, quản lý ứng dụng, quản lý dịch vụ có xác nhận.
3. WinMaster 3.0
   Ý tưởng
   Dashboard, backup, restore, cập nhật phiên bản.

Một điều mình muốn nhấn mạnh
WinMaster 1.0 hiện là công cụ bảo trì cơ bản, chưa có giao diện đồ họa và chưa có chức năng tối ưu RAM chuyên sâu. Không nên quảng cáo nó tăng FPS hay tăng tốc Windows khi chưa đo kiểm thực tế.

Bạn nên bắt đầu bằng cách tải file .ps1, kiểm tra mã nguồn và chạy thử ở chế độ người dùng thường trước.
