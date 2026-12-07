Phân tích từng dòng sai trong diff của agent:

1. Dòng const today = now.toISOString().slice(0, 10)
   - Lỗi: toISOString() chuyển thời điểm now sang múi giờ UTC thay vì dùng giờ máy
   - Hậu quả: Ở múi giờ Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng, giờ UTC vẫn đang là ngày hôm trước nên danh sách hiển thị nhầm các việc của hôm qua thay vì việc đến hạn hôm nay.

2. Dòng return tasks.filter(t => t.due === today)
   - Lỗi: Điều kiện lọc thiếu kiểm tra !t.done (trạng thái chưa xong) theo đúng yêu cầu của bài.
   - Hậu quả Các công việc đã hoàn thành nhưng có hạn là hôm nay vẫn bị liệt kê vào mục "Hôm nay cần xong", làm màn hình buổi sáng hiện thừa việc đã làm xong.