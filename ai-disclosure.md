# 🤖 AI Disclosure - Lab 7 CameraX

- **Sinh viên thực hiện:** [Họ và tên của bạn] - [MSSV]
- **Môn học:** Phát triển Ứng dụng Di động & Tích hợp AI (VLSC)
- **Công cụ AI sử dụng:** Gemini / Android Studio Assistant

---

## 1. Yêu cầu & Prompt chính đã sử dụng
- **Prompt:** 
  > *"Đọc file PDF hướng dẫn Lab 7 CameraX, Runtime Permissions & ImageCapture và xây dựng toàn bộ mã nguồn chuẩn Kotlin DSL, ViewBinding, CameraX 1.4.1 bao gồm AndroidManifest, build.gradle.kts, activity_main.xml, strings.xml, themes.xml và MainActivity.kt với đầy đủ tính năng xin quyền Runtime, PreviewView, ImageCapture sang Bitmap, xoay góc, đóng ImageProxy trong finally và đổi camera trước/sau."*

---

## 2. Phân định phần việc giữa AI và Sinh viên

### 🛠️ Phần do AI hỗ trợ / gợi ý:
- Cấu trúc toàn bộ dự án Android theo chuẩn Kotlin DSL và Gradle Version Catalogs (`libs.versions.toml`).
- Cấu hình các dependency chuẩn cho Jetpack CameraX `1.4.1` (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`).
- Xây dựng logic vòng đời CameraX với `ProcessCameraProvider` và `bindToLifecycle` để tránh rò rỉ tài nguyên.
- Thuật toán chuyển đổi `ImageProxy` sang `Bitmap`, tối ưu bộ nhớ bằng `inSampleSize = 2` và xử lý xoay hướng theo `rotationDegrees`.

### 🧠 Phần sinh viên tự kiểm tra, hiểu và vận dụng:
- Hiểu rõ cơ chế xin quyền động `ActivityResultContracts.RequestPermission()` và lý do phải khai báo launcher ở mức thuộc tính Activity trước khi khởi động.
- Nắm vững tầm quan trọng sống còn của việc gọi `image.close()` trong khối `finally` để tránh đứng máy sau vài lần chụp.
- Hiểu cách ràng buộc bố cục giao diện `ConstraintLayout` với `PreviewView` và các nút điều khiển.
- Kiểm thử thực tế trên thiết bị ảo (AVD) / thiết bị thật, cấu hình camera AVD và xử lý các trường hợp từ chối quyền.
