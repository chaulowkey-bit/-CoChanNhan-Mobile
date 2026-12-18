# Cổ Chân Nhân Mobile Edition — Android project

Dự án Android Studio đóng gói bản game web/PixiJS vào Android WebView. **Đây là source project, chưa phải APK đã biên dịch.**

## Phần đã có trong bản hiện tại

- Màn hình ngang, fullscreen, WebView tăng tốc phần cứng.
- Renderer PixiJS 7/WebGL (Canvas2D fallback nếu WebGL không khởi tạo được).
- PvP 1v1 qua PeerJS/WebRTC, tạo phòng/mã phòng, vào phòng và chơi với bot.
- HUD chiến đấu dạng glass/neon/gold, portrait hai phe, thanh HP/MP, trạng thái và VS badge.
- Bộ sprite nhân vật 4×4 (16 frame) được tích hợp trong Pixi renderer: idle, run, slash, special.
- Background pixel-art `stage_moonlit.png` dùng trong Pixi và Canvas2D fallback.
- Atlas 12 icon kỹ năng được gắn vào skill dock.
- Nhạc nền và 5 hiệu ứng âm thanh prototype tự tổng hợp, lưu local trong APK.
- Phân biệt hiệu ứng: đánh thường chỉ vệt kiếm; Q/Cửu Trọng là nhiều tầng kiếm khí; R/Đao Hà mới gọi long ảnh.
- Đồng bộ hiệu ứng long ảnh chiêu R sang người chơi PvP còn lại.

## Tài nguyên trong `app/src/main/assets/public/assets/`

| Tài nguyên | Nội dung | Trạng thái |
|---|---|---|
| `hero_pixel_atlas.png` + JSON | 16 frame nhân vật trong atlas 4×4 | Đã nối vào Pixi renderer |
| `dragon_boss_atlas.png` + JSON | 4 frame boss rồng: idle/windup/roar/lunge | Đã tạo, chưa nối vào gameplay boss |
| `stage_moonlit.png` | Đấu trường đêm trăng | Đã nối vào renderer |
| `stage_frost.png` | Đấu trường băng | Tài nguyên dự phòng, chưa có chọn map |
| `stage_ember.png` | Đấu trường dung nham | Tài nguyên dự phòng, chưa có chọn map |
| `stage_abyss.png` | Đấu trường u minh | Tài nguyên dự phòng, chưa có chọn map |
| `skill_icons.png` + JSON | 12 icon pixel 48×48 | Đã nối vào skill dock |
| `portraits/` | Portrait người chơi và đối thủ | Đã nối vào HUD |
| `audio/` | BGM 36 giây và SFX slash/thunder/dragon/dash/hit | Đã gắn BGM + 4 SFX chính; hit SFX được kích hoạt khi nhận đòn |
| `concept/` | 3 bảng định hướng hình ảnh | Chỉ để tham khảo, không dùng làm texture trong trận |

## Build APK debug

1. Cài Android Studio ổn định, JDK 17 và Android SDK Platform 35.
2. Giải nén ZIP và mở thư mục `ccn_mobile_project` bằng Android Studio.
3. Chờ Gradle Sync; chấp nhận cài SDK/Build Tools nếu IDE yêu cầu.
4. Chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. APK debug dự kiến ở `app/build/outputs/apk/debug/app-debug.apk`.
6. Chuyển APK sang điện thoại Android, cho phép cài từ nguồn bạn chọn và cài đặt.

## Kết nối và phụ thuộc mạng

- Game cần Internet cho PvP.
- Bản này vẫn tải PixiJS và PeerJS từ CDN HTTPS khi chạy; ảnh, sprite, icon và audio game được đóng gói local. Nếu muốn chạy hoàn toàn offline (trừ PvP), cần vendor hai thư viện JS này vào assets ở một bước tiếp theo.
- WebRTC P2P có thể gặp hạn chế NAT/firewall ở một số mạng di động; dịch vụ TURN riêng sẽ tăng độ tin cậy.

## Dung lượng

123 MB vẫn là **mục tiêu**, chưa đạt trong bản này. Các tài nguyên game hiện có là nội dung thật: sprite, stage, icon, portrait, audio và concept boards. Không dùng file rỗng hoặc dữ liệu giả để ép dung lượng. Kích thước APK cuối cùng sẽ khác kích thước ZIP/source do nén và đóng gói.

## Chưa hoàn tất / cần test

- Chưa biên dịch APK trong môi trường hiện tại vì không có Android SDK/Gradle executable.
- Chưa chạy test hai thiết bị PvP thực tế.
- Boss atlas và ba stage phụ đã tạo nhưng chưa đưa vào hệ thống chọn boss/map.
- Sprite đối thủ đang tái sử dụng atlas nhân vật chính với tint màu khác; cần thiết kế bộ sprite đối thủ riêng.
- Cần benchmark trên Redmi Note 15 Pro; 120 FPS là mục tiêu, không phải cam kết.
- Trước khi đưa CH Play cần tạo keystore release, xuất bản release/AAB, kiểm tra yêu cầu Play Console và bổ sung chính sách quyền riêng tư nếu có thu thập dữ liệu.
