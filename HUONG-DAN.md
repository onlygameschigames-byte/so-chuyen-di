# Đưa "Sổ chuyến đi" lên iPhone

## Phần 1: đưa app lên mạng (GitHub Pages)
1. Tạo tài khoản tại github.com.
2. Tạo repository mới, chọn Public, ví dụ tên `so-chuyen-di`.
3. Bấm "uploading an existing file", kéo tất cả file trong thư mục này vào, bấm Commit changes.
4. Vào Settings > Pages. Ở Branch chọn `main`, thư mục `/ (root)`, bấm Save.
5. Đợi vài phút, trang sẽ hiện link dạng `https://<tên-bạn>.github.io/so-chuyen-di/`.

## Phần 2: để nhiều người cùng sửa (Firebase)
Làm phần này TRƯỚC khi nhập dữ liệu: dữ liệu đã lưu riêng trên máy sẽ không tự chuyển lên.
1. Vào console.firebase.google.com, tạo project (gói miễn phí).
2. Build > Authentication > Get started > bật "Anonymous".
3. Build > Firestore Database > Create database, chọn khu vực gần Việt Nam.
4. Mở tab Rules, dán nội dung file `firestore.rules`, bấm Publish.
5. Project settings > Your apps > biểu tượng Web `</>`, đăng ký app và chép đoạn `firebaseConfig`.
6. Trên GitHub, mở `config.js`, bấm bút chì và sửa thành:
   `window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", appId: "..." };`
7. Authentication > Settings > Authorized domains: thêm `<tên-bạn>.github.io`.

## Phần 3: cài lên iPhone
1. Mở link ở Phần 1 bằng Safari.
2. Bấm Chia sẻ > Thêm vào MH chính.
3. Mở app từ màn hình chính, tạo chuyến đi.
4. Vào Cài đặt, gửi mã mời cho bạn đi cùng. Người nhận cài app như trên, bấm "Nhập mã mời" (hoặc Cài đặt > Nhập mã chuyến khác).

Lưu ý: ai có mã đều xem và sửa được chuyến đi, chỉ gửi cho người đi cùng.
