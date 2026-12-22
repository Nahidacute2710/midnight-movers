# GDD — MIDNIGHT MOVERS (Đội Siết Nợ Siêu Nhiên)

## 1. Tổng quan & Vòng lặp cốt lõi
- **Logline:** 1–4 nhân viên chuyển nhà nghèo đói đột nhập các dinh thự bị ma ám từ nửa đêm đến bình minh để khuân tài sản trả nợ cho Ngân Hàng Quỷ.
- **Tông màu:** Goofy Horror, ánh sáng tương phản cao (vàng ấm đèn chùm, xanh neon xe tải).
- **1 Hợp đồng = 3 Đêm** (1 Đêm = 6 phút thực tế; Giờ Giới Nghiêm từ 04:30 đến 06:00).
- **Công thức KPI:** `KPI = round_10((500 + (Contract - 1) * 450) * (1 + 0.25 * (Players - 1)))`.
- **Tiền tệ:** `Cash` (tạm thời trong Hợp đồng, mất khi trượt KPI) và `Credits` (vĩnh viễn, mở Class & trang trí Xe Tải).

## 2. Cơ chế Khiêng đồ (Server-Authoritative Carry)
- Đồ chia 3 hạng: Nhẹ (1 tay/balô), Vừa (2 tay, chậm 15%), Nặng (cần 2 người khiêng; 1 người kéo chỉ đạt 40% tốc độ và gây ồn).
- Độ bền (%): va tường/rơi mạnh/bị quái đập sẽ trừ trực tiếp giá tiền ngay trước mắt người chơi.

## 3. Danh sách 8 Dị Vật Mẫu
1. **Tượng Mèo Thần Tài Rỗng** (Nhẹ, $80–120): Tự kêu mỗi 10s hút quái.
2. **Chân Nến Vàng Đốt Giờ** (Nhẹ, $150–240): Sáng xa không tốn pin, đứng yên >5s gây sát thương & giảm giá.
3. **Gương Đồng Đố Kỵ** (Nhẹ, $180–260): Đảo phím trái/phải khi nhìn quái; ném vỡ gây choáng 3s nhưng giá về $0.
4. **Đôi Giày Khiêu Vũ Quỷ Ám** (Nhẹ, $200–320): Cứ 20s bắt người cầm moonwalk giật lùi 2s.
5. **Đồng Hồ Quả Lắc Than Khóc** (Vừa, $220–300): Đúng phút tròn gõ chuông tắt mọi đèn pin gần đó 3s.
6. **Két Sắt Tự Chạy** (Nặng 2 người, $400–550): Thả >5s tự mọc chân chạy về phòng xa xe tải nhất.
7. **Đại Dương Cầm Ma (Grand Piano)** (Siêu nặng 2+, $650–900): Quệt tường trừ $40 kèm tiếng đàn kinh dị.
8. **Bình Tro Tỉ Phú (Mythic)** (Vừa, $800–1200): Càng gần xe tải càng nặng & phát cột sáng tím gọi quái.

## 4. Danh sách 5 Thực Thể (Quái vật)
1. **Entity_BlindButler** (Quản Gia Mù): Kích hoạt bằng âm thanh lớn.
2. **Entity_Critic** (Kẻ Phê Bình Mỹ Thuật): Giật món đồ trên $250 mang về kho sâu cất giấu.
3. **Entity_NightMaid** (Bà Cô Dọn Dẹp): Nổi điên 12s nếu thấy cửa mở hoặc rác/đồ vỡ.
4. **Entity_Copycat** (Cái Bóng Bắt Chước): Giả dạng đồng đội vẫy tay nhờ khiêng phụ (không có bóng đổ).
5. **Entity_SeekKid** (Đứa Bé Đòi Chơi): Xuất hiện sau 03:00; quay lưng khi nó nhìn mặt sẽ bị đóng băng 3s.

## 5. Danh sách 5 Nghề Nghiệp (Classes)
1. `Class_Intern` (Thực Tập Sinh): Miễn phí, cân bằng.
2. `Class_Mover` (Lực Sĩ): Khiêng đồ 2 người 1 mình ở tốc độ 75%, giảm 20% phạt va tường.
3. `Class_Appraiser` (Giám Định Viên): Quét xuyên tường 5s hiện viền màu giá trị đồ.
4. `Class_Locksmith` (Thợ Khóa): Cạy khóa nhanh x2, mở được Cửa Thoát Hiểm Bí Mật.
5. `Class_Troubadour` (Nhạc Công): Giảm 50% tiếng ồn đồ cầm tay, thổi kèn dụ quái.
