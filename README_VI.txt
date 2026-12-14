ĐỨC THÁI AOV — BẢN 3105 CÓ THÊM TAB "GỘP MOD" (v2.1)
=====================================================

Gói này là bộ mã nguồn app 3105 (bản gốc open source 2.0) đã được sửa để
thêm một tab mới tên "Gộp Mod" ngay trong app.


1. ĐÃ SỬA NHỮNG GÌ
------------------
- Thêm tab thứ 5 "Gộp Mod" vào thanh tab dưới: bấm vào là mở thẳng trang gộp
  (engine gộp chạy ngay trong app, không upload gói lên máy chủ).
   -> Nếu mất mạng, tab hiện thông báo "Không có kết nối" + nút Thử lại.
- Vì trong app đã có thanh tab riêng, tab web (thanh tab dưới của trang) được
  ẩn đi để không bị hai thanh chồng nhau.
- Tên app ngoài màn hình chính: Đức Thái AOV
- Logo: con báo xanh (1024x1024)
- Phiên bản: 2.1 (build 9)

Các tệp đã sửa (muốn xem thì mở đúng mấy tệp này):
- ThreeOneOSFive/helpers/AppTabNavigationState.swift   -> thêm case .merge
- ThreeOneOSFive/ContentView.swift                      -> tab + màn hình Gộp Mod
- ThreeOneOSFive/vi.lproj/Localizable.strings           -> chữ tiếng Việt
- ThreeOneOSFive/en.lproj/Localizable.strings           -> chữ tiếng Anh
- ThreeOneOSFive/zh-Hans.lproj/Localizable.strings      -> chữ tiếng Trung
- ThreeOneOSFive/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png -> logo mới
- ThreeOneOSFive.xcodeproj/project.pbxproj              -> tên app + số phiên bản
- .github/workflows/build.yml                           -> build tự động ra IPA


2. CÁCH RA FILE .IPA MÀ KHÔNG CẦN MAC (khuyên dùng)
---------------------------------------------------
Máy không có macOS/Xcode thì không tự biên dịch được, nhưng GitHub lo phần đó
miễn phí (máy Mac của GitHub build hộ):

Bước 1. Tạo tài khoản GitHub (nếu chưa có): https://github.com/signup
Bước 2. Tạo repo mới: https://github.com/new
        - Repository name: duc-thai-aov
        - Chọn Public (hoặc Private cũng được)
        - Bấm Create repository
Bước 3. Đưa mã nguồn này lên repo. Chọn 1 trong 2 cách:
     Cách A (trên máy tính, dễ nhất): mở repo -> Add file -> Upload files ->
            kéo TOÀN BỘ thư mục trong gói này vào -> Commit changes.
     Cách B (bằng dòng lệnh, nếu có máy tính):
            git init
            git add .
            git commit -m "DucThaiAOV v2.1 - them tab Gop Mod"
            git branch -M main
            git remote add origin https://github.com/<tên-bạn>/duc-thai-aov.git
            git push -u origin main
Bước 4. Vào tab "Actions" của repo -> chọn "Build DucThaiAOV IPA (unsigned)"
        -> bấm "Run workflow" -> Run workflow.
        (Nếu đẩy code lên thì nó tự chạy luôn, không cần bấm.)
Bước 5. Đợi khoảng 5-10 phút, vào đúng lượt build vừa chạy -> kéo xuống mục
        "Artifacts" -> tải "DucThaiAOV-unsigned-ipa".
        Trong đó có file DucThaiAOV-2.1-unsigned.ipa.
Bước 6. Cài lên máy: ký file IPA đó bằng Esign (hoặc công cụ anh đang dùng),
        rồi cài như bình thường.

LƯU Ý QUAN TRỌNG KHI KÝ:
- App này cần chứng chỉ enterprise và cần quyền app-group
  systemgroup.com.apple.mobilegestaltcache. Trong gói có sẵn tệp:
  sign/DucThaiAOV.entitlements — nhập tệp này vào Esign khi ký
  (Ký thiếu quyền đó thì mở app sẽ trắng/không đọc được dữ liệu app khác).
- Bundle ID giữ nguyên: com.apple.mobile.MobileHouseArrest
  (đổi là hỏng phần đọc dữ liệu app).


3. CÁCH BUILD BẰNG XCODE (nếu có Mac)
-------------------------------------
Mở ThreeOneOSFive.xcodeproj -> chọn scheme "3105" -> chọn signing của anh
-> Product > Archive -> Distribute -> để ra .ipa.


4. GHI CHÚ
----------
- Tab Gộp Mod cần mạng ở lần mở đầu tiên (để tải giao diện). Sau khi trang đã
  tải, phần gộp / chuẩn hoá / 3105→ZIP chạy hoàn toàn tại máy, không upload gói.
- Trang được mở: https://ducthaiaov.web.zaka.live/#/merge
  Muốn đổi sang tên miền khác thì sửa 1 dòng trong ContentView.swift:
  private static let mergePageURL = URL(string: "https://.../#/merge")!
- Muốn thêm tab cho Kho Mod / Chuyển Đổi / Cài Đặt thì nói một câu, làm thêm
  vài dòng là xong.
