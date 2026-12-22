# CLAUDE.md — Midnight Movers AI Studio Rules

## 1. Dự án
- **Tên game:** Midnight Movers (Co-op Extraction 1–4 người trên Roblox).
- **Vòng lặp lõi:** 1 Hợp đồng = 3 Đêm (mỗi đêm 6 phút, giới nghiêm lúc 04:30). Vào biệt thự ma ám ghép phòng modular, khiêng dị vật (Nhẹ / Vừa / Nặng 2 người) về Xe Tải Siết Nợ trước 06:00.
- **Kinh tế tách đôi:** `Cash` (tạm thời trong Hợp đồng, dùng trả KPI & mua vật tư) và `Credits` (vĩnh viễn, mở Class & trang trí Xe Tải).
- **Công thức KPI:** `round_10((500 + (Contract - 1) * 450) * (1 + 0.25 * (Players - 1)))`.

## 2. Quy ước đặt tên (Tránh đụng độ)
- Code & identifier dùng **tiếng Anh**; text hiển thị cho người chơi (UI/thông báo) dùng **tiếng Việt** hoặc tách qua bảng localization.
- Phân biệt rõ Class và Monster:
  - Class *Giám Định Viên* = `Class_Appraiser`
  - Quái *Kẻ Phê Bình Mỹ Thuật* = `Entity_Critic` (không đặt trùng tên Appraiser)
  - 4 quái còn lại: `Entity_BlindButler`, `Entity_NightMaid`, `Entity_Copycat`, `Entity_SeekKid`.

## 3. Luật kỹ thuật bắt buộc (Chống nát dự án)
1. **Strict Luau & Modular:** Mọi file bắt đầu bằng `--!strict`. Giới hạn mỗi file **tối đa 250 dòng** và đúng 1 trách nhiệm. Cấm viết file "thần thánh" (god-script).
2. **Server Authority tuyệt đối:** Không bao giờ tin Client gửi `Cash`, `Credits`, `Durability`, `ItemValue`, hay tọa độ bán đồ. Client chỉ gửi yêu cầu hành động (`RequestPickup(itemId)`, `RequestDrop()`, `RequestSell()`). Server tự kiểm tra khoảng cách, trạng thái sở hữu, tốc độ gửi (rate-limit), và tính tiền.
3. **Cấm Ragdoll vật lý tự do cho khiêng đồ:** Cơ chế khiêng 1–2 người dùng `AlignPosition` / tính điểm trung bình CFrame do Server điều phối để không bị văng xuyên tường hay lag mạng Mobile.
4. **Sinh bản đồ Modular:** Dùng các phòng mẫu có Part đánh dấu `Socket`, ghép ngẫu nhiên kèm kiểm tra va chạm Bounding Box. Không sinh lưới địa hình phức tạp bằng code.
5. **Data-Driven:** Thuộc tính 8+ dị vật, 5 quái vật và 5 Class đặt hoàn toàn trong `src/shared/Configs/`. Logic từng lời nguyền / hành vi quái tách file riêng trong `src/server/Modules/`.
6. **Không bịa API Roblox:** Nếu không chắc chắn tên thuộc tính/hàm Roblox hoặc trạng thái thư viện ngoài (như ProfileStore), ghi rõ `[CẦN XÁC MINH]` thay vì đoán bừa.

## 4. Quy tắc tiết kiệm Token & Kiểm chéo
- **Đầu phiên:** Chỉ đọc `CLAUDE.md`, `company/docs/PROJECT_MAP.md` và file SPEC/file mã nguồn liên quan trực tiếp. Không quét toàn bộ repo nếu không được yêu cầu.
- **Tách logic thuần túy:** Mọi công thức (KPI, trừ độ bền, chia tiền, xác suất spawn đồ, kiểm tra góc xoay phòng) viết thành hàm thuần túy trong `src/shared/Utils/` để **Lune** chạy test được bên ngoài Roblox Studio.
- **Cuối phiên:** Cập nhật ngắn gọn `company/docs/PROJECT_MAP.md` (tên file mới, hàm public, RemoteEvent mới).
- **Trạng thái task:** `TODO` -> `SPEC_READY` -> `IN_DEV` -> `AUDIT_FAIL` / `AUDIT_PASS` -> `CEO_DONE`.

## 5. Định dạng báo cáo cuối mỗi lượt
1. Tóm tắt đã làm gì (tối đa 3 dòng).
2. Danh sách file đã tạo/sửa.
3. Kết quả kiểm tra (`selene`, `stylua`, `lune`) hoặc điểm cần CEO test trong Roblox Studio.
4. Cập nhật `PROJECT_MAP.md` (nếu có API mới).
