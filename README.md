# Trò chơi cho bé 3-4 tuổi — Android

Ứng dụng game cho bé 3-4 tuổi, gồm 3 trò: **Màu sắc & Hình dạng**, **Con vật & Tiếng kêu**, **Đếm số 1 đến 10**.
Bản web được đóng gói thành app Android bằng [Capacitor](https://capacitorjs.com/) (app id: `com.spark.trochoichobe`, màn hình dọc).

## Cách lấy file APK (không cần cài gì)

Mỗi lần push code lên nhánh `main`, GitHub Actions tự build APK và tạo một **Release** mới.

1. Mở tab **Releases** của repo (hoặc tab **Actions** -> chọn lần chạy mới nhất -> mục **Artifacts** -> `app-debug`).
2. Trong release mới nhất, tải file `app-debug.apk` về điện thoại.
3. Mở file `.apk` để cài đặt. Nếu máy hỏi, cho phép "Cài đặt từ nguồn không xác định" cho trình duyệt/trình quản lý file đó.
4. Lần đầu mở app sau khi cài, cho phép app truy cập mạng nếu máy hỏi (để tải font và kiểm tra bản mới).

Lưu ý: APK này là bản debug để cài trực tiếp, chưa phải bản phát hành lên Google Play.

## App tự báo bản cập nhật

App **tự kiểm tra bản mới** mỗi khi mở (sau khoảng 4 giây):

1. App hỏi GitHub xem có release mới hơn bản đang cài không.
2. Nếu có, màn hình chính hiện banner: **"🎉 Có bản mới vX.Y.Z!"** kèm nút **"⬇️ Cập nhật"** và nút **"Để sau"**.
3. Bấm **"Cập nhật"** sẽ mở trang release mới nhất trên trình duyệt, tải file APK về rồi mở file đó để cài đặt.
4. Khi cài đặt, Android hiện hộp thoại hệ thống — bấm **"Cài đặt"** một lần là xong, dữ liệu game không mất.

Vì app không qua CH Play nên Android **không cho tự cài im lặng** — luôn cần người dùng bấm "Cài đặt" một lần ở hộp thoại hệ thống. Đây là giới hạn của Android, không phải lỗi của app. Nếu mất mạng hoặc GitHub lỗi thì banner không hiện, game vẫn chơi bình thường.

Muốn cập nhật **hoàn toàn tự động chạy nền, không cần bấm gì**, cần đưa app lên CH Play sau này (CH Play tự cập nhật app đã cài).

## Số phiên bản hoạt động thế nào

- Mỗi lần build trên GitHub Actions, số phiên bản được đóng theo số lần chạy CI: `1.0.<số lần chạy>` (ví dụ `1.0.42`), tag release là `v1.0.42`.
- CI tự thay `APP_VERSION` trong `www/index.html` và `versionName`/`versionCode` trong `android/app/build.gradle` trước khi build, rồi `npx cap sync android` để đồng bộ.
- App so sánh `APP_VERSION` của mình với `tag_name` của release mới nhất trên GitHub để biết có bản mới hay không.

## Chạy / build bằng Android Studio (trên máy tính)

Yêu cầu: Node.js 18+, JDK 17, Android Studio (kèm Android SDK).

```bash
npm install
npx cap sync android
npx cap open android
```

Trong Android Studio: bấm **Run** để chạy trên máy thật/máy ảo, hoặc **Build > Build App Bundle(s) / APK(s) > Build APK(s)** để build file APK.

Lưu ý: dự án không còn dùng Gradle Wrapper (`gradlew`) để tránh file nhị phân trong repo; build bằng Gradle đã cài sẵn trên máy (`gradle assembleDebug` trong thư mục `android`) hoặc bằng Android Studio.

## Cập nhật nội dung game

Game là file `www/index.html` (1 file HTML tự chứa). Sau khi sửa file này, chạy lại:

```bash
npx cap sync android
```

để đồng bộ sang thư mục `android/app/src/main/assets/public` rồi mới build lại APK. Đừng sửa tay file trong `android/app/src/main/assets/public` vì lần `cap sync` sau sẽ ghi đè.
