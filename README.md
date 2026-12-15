# Lab 7: CameraX, Runtime Permissions & ImageCapture

- **Sinh viên:** Nguyen Minh Thuan
- **Mã số sinh viên (MSSV):** 2500114700

## 📌 Tổng quan ứng dụng
Lab 7 xây dựng ứng dụng Android sử dụng **Jetpack CameraX** và cơ chế **Runtime Permissions**, bao gồm các tính năng:
1. **Xin quyền Camera động an toàn:** Sử dụng `ActivityResultContracts.RequestPermission()` để xin quyền `CAMERA` trước khi mở camera. Xử lý trường hợp người dùng từ chối quyền hiển thị thông báo hướng dẫn.
2. **Hiển thị Camera Preview thời gian thực:** Sử dụng `ProcessCameraProvider` kết hợp `Preview` Use Case và `PreviewView`.
3. **Chụp ảnh tĩnh chất lượng cao (`ImageCapture`):** Chụp ảnh, chuyển đổi `ImageProxy` thành `Bitmap` (có giảm mẫu `inSampleSize = 2` tránh lỗi OutOfMemory và xoay góc `rotationDegrees` đúng chiều dọc).
4. **Hiển thị Thumbnail & Giải phóng bộ đệm:** Hiển thị ảnh chụp lên `ImageView` góc dưới màn hình và **bắt buộc gọi `image.close()`** trong khối `finally` để tránh tràn bộ đệm khung hình sau nhiều lần chụp.
5. **Đổi Camera Trước / Sau:** Hỗ trợ chuyển đổi linh hoạt giữa camera trước và sau.

---

## 📸 Hướng dẫn chụp ảnh màn hình nộp bài (Screenshots Checklist)

Để hoàn thiện README nộp bài, bạn hãy chụp **3 ảnh màn hình** thực tế khi chạy app (lưu vào thư mục `screenshots/` hoặc cùng cấp với README) với nội dung sau:

### Ảnh 1: Hộp thoại xin quyền lần đầu (Runtime Permission)
- **Nội dung cần chụp:** Hộp thoại hệ thống hỏi cấp quyền truy cập Camera khi mở app lần đầu (`While using the app` / `Allow`).
- **Gợi ý tên file:** `permission_dialog.png`
- **Mã Markdown chèn vào README:**
  ```markdown
  ![Hộp thoại xin quyền](screenshots/permission_dialog.png)
  ```
![img.png](img.png)
### Ảnh 2: Giao diện Camera Preview hoạt động
- **Nội dung cần chụp:** Màn hình chính của app hiển thị khung ngắm camera thời gian thực (`PreviewView`), nút **Chụp ảnh** ở dưới và nút **Đổi Camera** ở góc trên phải.
- **Gợi ý tên file:** `camera_preview.png`
- **Mã Markdown chèn vào README:**
  ```markdown
  ![Camera Preview](screenshots/camera_preview.png)
  ```
![img_1.png](img_1.png)
### Ảnh 3: Sau khi chụp ảnh (Hiển thị Thumbnail & Toast kích thước)
- **Nội dung cần chụp:** Màn hình sau khi bấm nút chụp, xuất hiện ảnh thumbnail thu nhỏ ở góc dưới bên trái (`ImageView`) và Toast thông báo kích thước ảnh (VD: `Đã chụp ảnh 1080 x 1920 px`).
- **Gợi ý tên file:** `capture_success.png`
- **Mã Markdown chèn vào README:**
  ```markdown
  ![Chụp ảnh thành công](screenshots/capture_success.png)
  ```
![img_2.png](img_2.png)
### Ảnh 4: Đổi Camera trước / sau
![img_5.png](img_5.png)
---


