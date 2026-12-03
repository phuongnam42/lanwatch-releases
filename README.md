# LanWatch — Cyber NOC Network Monitor

Ứng dụng giám sát & quản trị mạng LAN đa nền tảng (Windows PC + Android APK), gồm backend **FastAPI** (`/backend`) và giao diện **React + Vite + TailwindCSS + Capacitor** (`/frontend`).

## Cấu trúc dự án

- `backend/` — FastAPI server (WAN check, Scapy ARP discovery, offline MAC vendor lookup, Reverse DNS/NetBIOS, async `icmplib` ping, Access Control stub, đồng thời serve giao diện web build sẵn từ `frontend/dist`).
- `frontend/` — Giao diện web Cyber NOC Dark Mode (`React + Vite + TailwindCSS + Recharts + Lucide`) và cấu hình Capacitor (`com.lanwatch.app` / `LanWatch`).
- `frontend/android/` — Dự án Android Gradle đã khởi tạo sẵn bằng Capacitor (`cleartext: true` cho HTTP nội bộ).
- `start_lanwatch.bat` — Script khởi chạy 1-click trên Windows.

---

## 1. Chạy nhanh 1-Click trên PC (Windows)

1. Nhấp chuột phải vào file **`start_lanwatch.bat`** tại thư mục gốc `D:\LanWatch` và chọn **Run as administrator**.
   - Script sẽ tự kiểm tra/tạo môi trường ảo Python (`backend\.venv`), cài đặt thư viện từ `requirements.txt` nếu thiếu, mở cổng TCP `8000` trên Windows Firewall và khởi chạy server tại `0.0.0.0:8000`.
2. Mở trình duyệt trên PC và truy cập:
   - **Giao diện web**: `http://localhost:8000`
   - **Tài liệu API (Swagger)**: `http://localhost:8000/docs`
3. *(Tùy chọn)* Truy cập từ trình duyệt điện thoại cùng mạng Wi-Fi bằng địa chỉ `http://<IP_LAN_CUA_PC>:8000` (được in sẵn trong cửa sổ terminal khi khởi chạy).

> **Lưu ý khi phát triển giao diện**: Nếu bạn chỉnh sửa mã nguồn trong `frontend/src/`, hãy chạy `npm run build` trong thư mục `frontend/` để cập nhật bản build trong `frontend/dist/`.

---

## 2. Xuất file `.apk` cho Android bằng Android Studio

1. *(Nếu có thay đổi code web)* Đồng bộ lại bundle web sang Android:
   ```powershell
   cd D:\LanWatch\frontend
   npm run cap:sync
   ```
2. Mở **Android Studio**, chọn **Open** và trỏ tới thư mục:
   ```text
   D:\LanWatch\frontend\android
   ```
   *(Hoặc chạy `npx cap open android` trong `D:\LanWatch\frontend`.)*
3. Chờ Android Studio tải xong Gradle sync.
4. Trên thanh menu chọn:
   - **Build → Build Bundle(s) / APK(s) → Build APK(s)** (hoặc **Build → Generate Signed Bundle / APK...** nếu muốn ký bản release).
5. Khi build xong, nhấn **locate** trong thông báo góc dưới hoặc lấy file APK tại:
   ```text
   D:\LanWatch\frontend\android\app\build\outputs\apk\debug\app-debug.apk
   ```
6. Cài `.apk` lên điện thoại Android cùng mạng Wi-Fi với PC, mở app **LanWatch**, nhấn icon **Bánh răng (Settings)** ở góc trên bên phải và nhập IP LAN của PC (ví dụ `192.168.10.45:8000`) rồi bấm **Lưu cấu hình**.
