# APK Builder

Kênh phát hành **APK Builder** (Karen Soft) – app Windows giải nén APK / APKS / XAPK bằng apktool, xem và sửa
smali, AndroidManifest, res, JS, rồi build lại APK đã zipalign + ký (apksigner). Có trợ lý AI (DeepSeek) đọc log
build và tự sửa lỗi.

- Tải bản mới nhất ở mục **Releases** → `APK-Builder-<phiên bản>.zip`, giải nén rồi chạy `APK-Builder.exe`.
- Cần Windows 10/11 64-bit, Java (JDK 11+ hoặc Android Studio) và Android SDK build-tools (zipalign, apksigner).
- App tự kiểm tra `version.json` ở repo này (đã ký số Ed25519) để tự cập nhật; bản có chữ ký sai bị từ chối.
- Free: giải nén, xem source / DEX (chỉ đọc). Pro (key Karen Soft): sửa file, build + ký APK, trợ lý AI.
- Chỉ dùng với APK bạn sở hữu hoặc được phép chỉnh sửa.

Trang chủ: https://karensoft.pages.dev
