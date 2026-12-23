# MEETING_PROTOCOL — Quy chế Họp Hội Đồng Midnight Movers

## 1. Khi nào mới mở họp?
- Chỉ họp khi: (a) chốt tính năng lớn (P0), (b) cân bằng lại KPI/kinh tế/giá Robux, (c) xử lý bug kiến trúc hoặc quyết định chủ đề Update Thứ 7.
- Không mở họp cho tác vụ code nhỏ hằng ngày (đi thẳng luồng `CTO → Dev → QA`).

## 2. Quy tắc bắt buộc trong cuộc họp
1. **Ngắn gọn:** Mỗi phát biểu tối đa **150–200 từ**, dùng gạch đầu dòng. Không viết lời chào, không khen ngợi xã giao.
2. **Bắt buộc có mâu thuẫn lành mạnh:** Ở Vòng 2, mỗi phòng ban phải nêu ít nhất **1 rủi ro cụ thể** đối với đề xuất của phòng khác (chí ít 1 điểm chưa tối ưu).
3. **Tôn trọng quyền phủ quyết (Veto):**
   - `QA` có quyền cắm cờ `[VETO-SECURITY]` nếu cơ chế dễ bị dupe tiền/hack.
   - `CTO` có quyền cắm cờ `[VETO-PERF]` nếu tính năng dễ gây lag Mobile hoặc phá giới hạn modular.
4. **Quyết định cuối thuộc về CEO:** Chủ tọa không được tự chốt các mâu thuẫn lớn giữa doanh thu và độ vui mà phải trình tối đa 2 phương án ngắn gọn (Phương án A vs B kèm đánh đổi) để CEO chọn.

## 3. Đầu ra bắt buộc sau cuộc họp
- Cập nhật mục đã chốt vào `company/docs/DECISIONS.md` (ghi ngày + lý do ngắn gọn).
- Chuyển Action Items thành dòng Ticket trong `company/docs/BACKLOG.md`.
- Lưu bản ghi sang `company/meetings/archive/YYYY-MM-DD_<chu-de>.md` và xóa trắng `active_meeting.md`.