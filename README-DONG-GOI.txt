SỔ CHI TIÊU - MÃ NGUỒN ĐÓNG GÓI ANDROID VÀ IOS (CAPACITOR)

Thư mục www/ chứa ứng dụng (một tệp index.html). Thư mục android/ và ios/ là dự án gốc của từng nền tảng.
Tích hợp sẵn CapacitorHttp nên đồng bộ Google Sheets không bị chặn bởi CORS.

=== ANDROID: CÁCH DỄ NHẤT, KHÔNG CẦN CÀI GÌ TRÊN MÁY ===
1. Tạo tài khoản GitHub miễn phí, tạo một kho (repository) riêng tư mới.
2. Tải toàn bộ nội dung thư mục này lên kho (giữ nguyên thư mục .github).
3. Vào tab Actions, chọn "Build Android APK", bấm "Run workflow".
4. Sau 5 đến 10 phút, mở lần chạy đó, tải mục "So-Chi-Tieu-APK" ở cuối trang. Giải nén ra tệp app-debug.apk.
5. Chép tệp sang điện thoại Android, mở lên và cho phép "Cài đặt từ nguồn không rõ" khi được hỏi.

=== ANDROID: TỰ BUILD TRÊN MÁY TÍNH ===
Cần Node.js 20+, JDK 17+ và Android Studio.
  npm install
  npx cap sync android
  npx cap open android      (trong Android Studio chọn Build > Build APK)

=== IPHONE (IOS) ===
Bắt buộc có máy Mac cài Xcode.
  npm install
  npx cap sync ios
  npx cap open ios
Trong Xcode chọn Signing & Capabilities, chọn tài khoản Apple của bạn, cắm iPhone rồi bấm Run.
Tài khoản Apple miễn phí cài được lên máy của chính bạn nhưng ứng dụng hết hạn sau 7 ngày. Muốn dùng lâu dài hoặc đưa lên App Store cần Apple Developer Program (khoảng 99 USD mỗi năm).
Nếu chưa có Mac, cách nhanh hơn là dùng gói PWA: mở địa chỉ web bằng Safari rồi chọn "Thêm vào MH chính".

=== SỬA GIAO DIỆN ===
Sửa www/index.html, sau đó chạy: npx cap sync
Đổi tên gói ứng dụng (com.sochitieu.app) trong capacitor.config.json trước khi phát hành thật.

LƯU Ý
- Tệp APK tạo ra là bản debug, dùng để tự cài. Muốn đưa lên Google Play cần ký bản release bằng khóa riêng của bạn.
- Dữ liệu lưu trong ứng dụng trên thiết bị. Gỡ ứng dụng sẽ mất dữ liệu chưa đồng bộ Google Sheets.
