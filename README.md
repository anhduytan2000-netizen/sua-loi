# Bộ công cụ Windows (PowerShell) — bản đã rà soát & sửa lỗi

Gồm 1 công cụ mới và 5 script đã được sửa từ repo `anhduytan2000-netizen`.
Tất cả đều không chứa mã độc: không gọi mạng lạ, không tải file ẩn, không cài chạy ngầm, không gửi dữ liệu đi đâu. Phân biệt rõ **an toàn (không độc hại)** và **thao tác xóa/gỡ cần xác nhận**.

## Danh sách file

| File | Repo gốc | Chức năng | Thay đổi chính |
|---|---|---|---|
| `sua-loi-windows.ps1` | **MỚI** | Menu sửa lỗi Windows: DISM/SFC, reset mạng, sửa Windows Update, sửa Store, chkdsk, kiểm tra RAM | Công cụ mới; admin check; bước nặng đều hỏi xác nhận |
| `dowloadapp.ps1` | `tai-app-khong-co-trinh-duyet` | Menu cài app qua `winget` | Cài Winget từ release chính thức `microsoft/winget-cli`; thêm check admin; bỏ ID WhatsApp (ID Store sai nguồn); báo mã lỗi từng app |
| `apprac.ps1` | `xo-bloatware-` | Gỡ app rác Appx | Quét trước khi gỡ; tách nhóm Microsoft / nhóm bên thứ ba; hỏi `y/N`; thu hẹp wildcard |
| `sachse.ps1` | `donrac` | Dọn rác Windows | Không xóa sạch `C:\Windows\Logs` mà chỉ xóa log >7 ngày; cảnh báo trình duyệt đang mở; giữ xác nhận Windows.old/Recycle Bin/ResetBase |
| `lenh.ps1` | `kiemtra.ps1` | Kiểm tra bản quyền Windows/Office | Giữ nguyên logic đọc-only; thêm header UTF-8 và bắt lỗi nhẹ |
| `health.ps1` | `kiem-tra-suc-khoe-o-cung-va-pin` | Đọc sức khỏe pin & ổ cứng | Thêm cảnh báo quyền admin khi thiếu chỉ số; bọc `try/catch` |

## Cách chạy trên máy

1. Tải toàn bộ thư mục về máy.
2. Chuột phải Start → **Terminal (Admin)** hoặc **Windows PowerShell (Admin)**.
3. Chạy tạm thời không cần đổi chính sách cả máy:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
cd đường-dẫn-thư-mục-windows-tools
.\sua-loi-windows.ps1
```

Chạy tương tự với `.\dowloadapp.ps1`, `.\apprac.ps1`, `.\sachse.ps1`, `.\lenh.ps1`, `.\health.ps1`.

## Chạy online kiểu `irm | iex` sau khi đẩy lên GitHub

Sau khi đưa từng file vào repo và lấy URL **raw** (không phải trang `blob`):

```powershell
irm https://raw.githubusercontent.com/anhduytan2000-netizen/<ten-repo>/main/<ten-file> | iex
```

Ví dụ (thay đúng tên repo/file sau khi push):

```powershell
irm https://raw.githubusercontent.com/anhduytan2000-netizen/tai-app-khong-co-trinh-duyet/main/dowloadapp.ps1 | iex
```

Lưu ý: chạy `irm | iex` là thực thi mã ngay tại thời điểm tải; khi chia sẻ công khai nên ghim theo commit SHA thay vì `main` để tránh nhận bản sửa nhầm:

```powershell
irm https://raw.githubusercontent.com/anhduytan2000-netizen/<ten-repo>/<commit-sha>/<ten-file> | iex
```

## Lưu ý an toàn khi dùng

- `apprac.ps1` và `sachse.ps1` là nhóm **thao tác xóa/gỡ**: đọc danh sách trước khi chọn `y`; nên tạo điểm khôi phục hệ thống trước lần chạy đầu.
- `sachse.ps1`: `DISM /ResetBase` sẽ không gỡ được bản cập nhật đã cài; `chkdsk /f` và RAM test cần khởi động lại.
- `lenh.ps1` và `health.ps1` chỉ đọc thông tin, an toàn chạy bất cứ lúc nào.
- File lưu ở định dạng **UTF-8 BOM** để PowerShell 5.1 hiển thị đúng tiếng Việt; không lưu lại bằng trình ghi đổi sang ANSI/UTF-8 không BOM.
