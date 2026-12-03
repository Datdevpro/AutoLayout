<div align="center">

<img src="docs/assets/logo.png" alt="AutoLayout Logo" width="112" height="112" />

# AutoLayout

**Minimalist Desktop Window Automatical-Layout Manager for Windows**

Lưu và khôi phục chính xác vị trí, kích thước và thứ tự cửa sổ làm việc trên Windows chỉ với **1 cú click** hoặc **1 phím tắt**.  
100% cục bộ · Không tài khoản · Không cloud · Không telemetry · Khít sát từng pixel (không hở viền 14px).

[![Latest Release](https://img.shields.io/badge/version-v0.3.0-18181b?style=flat-square)](https://github.com/Datdevpro/AutoLayout/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-0078d4?style=flat-square&logo=windows)](https://github.com/Datdevpro/AutoLayout/releases/latest)
[![Portable](https://img.shields.io/badge/portable-~3.6%20MB-10b981?style=flat-square)](https://github.com/Datdevpro/AutoLayout/releases/latest)
[![Tauri](https://img.shields.io/badge/Tauri-v2-24c8db?style=flat-square&logo=tauri)](https://v2.tauri.app/)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a?style=flat-square)](LICENSE)

<br />

<a href="https://github.com/Datdevpro/AutoLayout/releases/latest">
  <img src="https://img.shields.io/badge/⬇%20Tải%20về%20AutoLayout%20v0.3.0%20(Windows%20x64)-18181b?style=for-the-badge" alt="Download AutoLayout for Windows" />
</a>

<br />

<p align="center">
  <img src="docs/assets/demo.gif" alt="AutoLayout v0.3 Demo" width="840" />
</p>

</div>

---

## Tính năng nổi bật

- **Pop-up tức thì (`< 16ms`):** Chạy nền gọn nhẹ ở **System Tray**, không chiếm thanh Taskbar hay `Alt + Tab`. Gọi lên bằng 1 click hoặc phím tắt **`Alt + Space`**, chọn xong tự ẩn.
- **Xem trước trực quan (Mini-Layout Wireframe):** Mỗi workspace hiển thị bản thu nhỏ vị trí các cửa sổ kèm màu sắc phân biệt, nhìn 0.5 giây là nhận ra ngay.
- **Khít sát từng pixel (Bù viền vô hình DWM):** Triệt tiêu hoàn toàn khe hở ~14px giữa các cửa sổ đặt cạnh nhau trên Windows 10/11.
- **Smart Reuse thông minh (kể cả khi mở nhiều cửa sổ cùng 1 app):**
  - Không bao giờ mở trùng ứng dụng đang chạy sẵn.
  - Khi mở nhiều cửa sổ Chrome, Edge hay VS Code, AutoLayout **tự nhận diện tiêu đề cửa sổ** để trả từng tab/project về đúng vị trí cũ và bảo toàn thứ tự xếp chồng (**Z-order**).
- **Tự mở ứng dụng còn thiếu:** Ứng dụng nào chưa chạy sẽ tự khởi chạy song song (hỗ trợ cả `.exe` lẫn app Microsoft Store / UWP) rồi tự snap vào đúng chỗ.
- **Clean Switch:** Tùy chọn tự thu nhỏ toàn bộ cửa sổ thừa ngoài layout để desktop gọn sạch tức thì.
- **Đa màn hình & Tự chuyển khi cắm/rút dock:** Tự thích ứng DPI Scaling (`PerMonitorV2`) và tự áp dụng layout khớp dàn màn hình khi bật tùy chọn trong Cài đặt.
- **Khởi động cùng Windows & Phím tắt nhanh `Alt + 1..9`:** Bật 1 click trong mục Cài đặt (`⚙`), hỗ trợ Windows Virtual Desktops và cảnh báo minh bạch các cửa sổ quyền Admin (UAC).

---

## Hướng dẫn cài đặt & sử dụng (Bản dùng thử)

### 1. Tải về & Chạy ngay (Không cần cài đặt)
1. Tải file **`AutoLayout-v0.3.0-windows-x64.zip`** tại trang [**Releases mới nhất**](https://github.com/Datdevpro/AutoLayout/releases/latest).
2. Giải nén ra một thư mục cố định (ví dụ `C:\Apps\AutoLayout\`).
3. Click đúp vào **`AutoLayout.exe`** để khởi chạy.

> [!NOTE]
> **Lưu ý Windows SmartScreen:** Do đây là bản dùng thử cá nhân chưa mua chứng thư ký số thương mại, lần đầu mở Windows có thể hiện bảng xanh *"Windows protected your PC"*. Bạn chỉ cần bấm **More info** → **Run anyway**. Bạn có thể đối chiếu mã kiểm tra trong file `SHA256SUMS.txt` đi kèm bản phát hành.

### 2. Lưu & khôi phục bố cục làm việc
1. Sắp xếp sẵn các ứng dụng bạn hay dùng trên màn hình.
2. Click icon **AutoLayout** ở khay hệ thống (System Tray) → bấm **`+ Chụp`** → kiểm tra hình xem trước → đặt tên (ví dụ `Deep Coding`) → bấm **`Lưu layout`**.
3. Khôi phục bất cứ lúc nào bằng 1 trong 3 cách:
   - Click icon **AutoLayout** ở khay hệ thống → bấm 1 cái vào thẻ workspace.
   - Nhấn **`Alt + Space`** ở bất kỳ đâu → gõ vài chữ tên layout → nhấn **`Enter`**.
   - Nhấn trực tiếp **`Alt + 1` .. `Alt + 9`** (nếu đã gán phím tắt nhanh).

### 3. Bảng phím tắt

| Phím tắt | Chức năng |
| :--- | :--- |
| `Alt + Space` | Mở / ẩn **Command Palette** *(tự chuyển sang `Ctrl + Alt + Space` nếu máy đang chạy PowerToys Run / Flow Launcher)* |
| `Alt + 1` .. `Alt + 9` | Áp dụng nhanh workspace đã gán vào slot tương ứng |
| `↑` / `↓` + `Enter` | Chọn và áp dụng workspace trong Command Palette |
| `Esc` | Đóng Pop-up ngay lập tức |

### 4. Công cụ dòng lệnh đi kèm (`autolayout-cli.exe`)
Trong gói tải về có kèm sẵn bản CLI nhẹ dùng chung 1 file cấu hình:
```powershell
.\autolayout-cli.exe inspect                 # Quét các cửa sổ đang mở
.\autolayout-cli.exe capture work --force    # Chụp layout hiện tại
.\autolayout-cli.exe apply work --clean      # Áp dụng layout & thu nhỏ app thừa
.\autolayout-cli.exe list                    # Liệt kê các layout đã lưu
.\autolayout-cli.exe doctor                  # Kiểm tra DPI, màn hình, UAC
```

---

## Quyền riêng tư & Dữ liệu

- **100% ngoại tuyến (Offline-first):** AutoLayout không kết nối internet, không đăng nhập, không thu thập dữ liệu sử dụng.
- Toàn bộ cấu hình và tọa độ bố cục được lưu thuần văn bản tại: `%APPDATA%\autolayout\layouts.toml`.

---

## Góp ý & Báo lỗi

Nếu bạn gặp lỗi trên màn hình/ứng dụng cụ thể hoặc có ý tưởng tính năng mới, vui lòng tạo bài tại mục [**Issues**](https://github.com/Datdevpro/AutoLayout/issues).

---

<div align="center">
  <sub>© 2026 Datdevpro · Phát hành miễn phí cho mục đích dùng thử cá nhân (All Rights Reserved).</sub>
</div>
