# 🎮 Hướng Dẫn Cài Đặt Game Nện (NenPrivateOffline)

Hướng dẫn nhanh cách cài đặt game **Nện Private Offline** lên các dòng máy chơi game cầm tay hỗ trợ **PortMaster**.
chỉ hỗ trợ Máy chơi game có portmaster ( không hỗ trợ android ,ios , máy tính vì đã có bản gốc)
game này chỉ là dựng lại nhằm mục địch cá nhân - không thương mại

## Bước 1: Tải file game

1. Truy cập trang phát hành chính thức: [GitHub Releases](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ftruongliu75-sketch%2F360bolac%2Freleases)
2. Kéo xuống mục **Assets** của phiên bản mới nhất và tải về 2 file sau:
   - `NenPrivateOffline.love`
   - `NenPrivateOffline.sh`

&lt;!-- Kéo thả ảnh minh họa mục Assets vào đây khi chỉnh sửa trên GitHub --&gt;

## Bước 2: Tạo thư mục và chép vào thẻ nhớ

1. Tạo một thư mục mới đặt tên chính xác là `nenprivate` (viết thường, không dấu).
2. Chép file `NenPrivateOffline.love` vào bên trong thư mục `nenprivate`.
3. Dán cả **thư mục `nenprivate`** và **file `NenPrivateOffline.sh`** vào thư mục `Ports` trên thẻ nhớ *(đường dẫn cụ thể tùy thuộc vào Firmware bạn đang dùng, ví dụ: `Roms/Ports/`)*.

Cấu trúc thư mục sau khi chép xong sẽ trông như sau:

```text
Ports/
├── nenprivate/
│   └── NenPrivateOffline.love
└── NenPrivateOffline.sh
```

&lt;!-- Kéo thả ảnh minh họa thư mục Roms/Ports vào đây khi chỉnh sửa trên GitHub --&gt;

## Bước 3: Kiểm tra Runtime LÖVE 11.5

1. Kiểm tra trong thư mục `Ports/PortMaster/runtimes/` xem đã có sẵn thư mục `love_11.5` hay chưa.
2. Nếu **chưa có**, hãy mở ứng dụng **PortMaster** trên máy chơi game (có kết nối Wi-Fi) để cập nhật PortMaster và tải thêm runtime **LÖVE 11.5**.

&lt;!-- Kéo thả ảnh minh họa thư mục PortMaster/runtimes/love_11.5 vào đây khi chỉnh sửa trên GitHub --&gt;

## Bước 4: Mở game và tận hưởng

1. Lắp lại thẻ nhớ vào máy chơi game, vào mục **Ports** và mở **NenPrivateOffline**.
2. **Tự động cập nhật:** Game được cập nhật liên tục. Nếu máy có kết nối **Wi-Fi**, khi mở game hệ thống sẽ tự động phát hiện và tải bản cập nhật mới nhất mà không cần cài lại thủ công.

&lt;!-- Kéo thả ảnh minh họa màn hình Cập Nhật Tự Động vào đây khi chỉnh sửa trên GitHub --&gt;
