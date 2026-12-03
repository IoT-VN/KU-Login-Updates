# KU-Login-Updates

Nơi phát hành bản cài đặt KuLogin cho Windows x64 và macOS (chip Apple, chip Intel). Mã nguồn không nằm ở đây.

Bản mới nhất: [Releases → Latest](https://github.com/IoT-VN/KU-Login-Updates/releases/latest)

## Windows

### Cài lần đầu

1. Vào [bản mới nhất](https://github.com/IoT-VN/KU-Login-Updates/releases/latest), mục
   **Assets**, tải `KuLogin-<phiên bản>-windows-x64.zip`.
2. Chuột phải file zip → **Extract All...**, chọn nơi giải nén, ví dụ `D:\KuLogin`.
   Không chạy thẳng từ trong file zip.
3. Mở thư mục `KuLogin` vừa giải nén, chạy `KuLogin.exe`.
4. Nếu Windows SmartScreen báo "Windows protected your PC": bấm **More info** →
   **Run anyway**.

Giữ nguyên cấu trúc thư mục: `KuLogin.exe` phải nằm cạnh thư mục `python`.

```
KuLogin\
├── KuLogin.exe
└── python\
```

### Cập nhật tự động (mặc định)

Không cần làm gì. Mỗi lần mở, KuLogin kiểm tra bản mới nhất ở đây:

1. Có bản mới hơn: màn hình chờ hiện `Cập nhật KuLogin vX.Y.Z...`.
2. App tải bản mới, thay `KuLogin.exe`, tự đóng rồi mở lại bản mới.
3. Lần mở sau, file `KuLogin.old` (bản cũ) tự bị xoá.

Không có mạng hoặc tải lỗi: app chạy tiếp bản đang có, lần mở sau sẽ thử lại.

Phiên bản đang dùng là phiên bản trong tên file zip đã tải lần cuối; sau khi tự cập nhật,
đó là bản `Latest` trên trang Releases.

### Cập nhật thủ công

Dùng khi tự cập nhật không chạy (máy chặn GitHub, thư mục chỉ đọc...) hoặc khi ghi chú
phát hành yêu cầu tải lại bản đầy đủ.

1. Đóng KuLogin và mọi trình duyệt do KuLogin mở.
2. Tải zip bản mới nhất như phần "Cài lần đầu" ở trên.
3. Giải nén đè lên thư mục `KuLogin` cũ, chọn **Replace the files in the destination**.
   Cài đặt và hồ sơ trình duyệt không bị mất.
4. Chạy lại `KuLogin.exe`.

## macOS

Chọn đúng file theo loại máy ( → **About This Mac**):

| Máy | File |
| --- | --- |
| Chip Apple (M1, M2, M3, M4...) | `KuLogin-<phiên bản>-macos-arm64.zip` |
| Chip Intel | `KuLogin-<phiên bản>-macos-x64.zip` (chỉ có trình duyệt Fox) |

### Cài

1. Tải zip, bấm đúp để giải nén, được `KuLogin.app`.
2. Kéo `KuLogin.app` vào thư mục **Applications**.
3. Mở lần đầu: app chưa được Apple ký nên macOS chặn. Mở **Terminal** và chạy:

   ```bash
   xattr -dr com.apple.quarantine /Applications/KuLogin.app
   ```

   Sau đó mở KuLogin như bình thường. Cách khác: mở app một lần, vào **System Settings** →
   **Privacy & Security**, kéo xuống, bấm **Open Anyway**.
4. Dữ liệu (hồ sơ trình duyệt, cài đặt) nằm ở `~/Library/Application Support/KuLogin`.
5. Key licence của Mac khác với key trên Windows: gửi mã máy hiện trong app cho người quản lý.

### Cập nhật

Bản Mac **chưa tự cập nhật**. Khi có bản mới:

1. Thoát KuLogin (⌘Q).
2. Tải zip bản mới, giải nén, kéo `KuLogin.app` vào **Applications**, chọn **Replace**.
3. Chạy lại lệnh `xattr` ở bước 3 phần Cài.

Dữ liệu trong `Application Support` giữ nguyên.

## Sự cố thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| Không tự cập nhật | Kiểm tra mạng mở được github.com; thư mục KuLogin không nằm trong `Program Files` hoặc nơi cần quyền admin. Không được thì cập nhật thủ công |
| Báo thiếu Python / lỗi khi RUN | Thư mục `python` bị xoá hoặc thiếu: tải zip và giải nén lại đầy đủ |
| Antivirus xoá `KuLogin.exe` | Thêm thư mục KuLogin vào danh sách ngoại lệ rồi giải nén lại |
| Bản mới lỗi | Báo lại cho người quản lý. Bản cũ có trong [danh sách release](https://github.com/IoT-VN/KU-Login-Updates/releases): tải zip bản trước, giải nén đè |

## Lịch sử phiên bản

Xem ghi chú từng bản tại [Releases](https://github.com/IoT-VN/KU-Login-Updates/releases).
