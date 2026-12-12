# ĐỀ BÀI & YÊU CẦU BÀI TOÁN: PROJECT-FIXNOW

## 1. Bối cảnh thực tế

**24h Group** đang vận hành hệ thống đặt lịch sửa chữa (bảng `Schedule` trên DB `suachualaptop24h`, tiếp nhận lịch từ App khách hàng, các Website và bộ phận CSKH sau khi xác nhận với sẵn địa chỉ khách `PositionUser`, thời gian hẹn `DateScheduled` và cơ sở `ID_Branch`), cùng với ứng dụng nội bộ `24hgroup_noibo` đã có sẵn tính năng đăng nhập (`UserToken`), thông báo đẩy (`Firebase FCM`, `WebPush`, `Socket.IO`) và **theo dõi vị trí GPS nhân viên (`EmployeeLatestLocation`)**.

Tuy nhiên, nhân sự trong bảng `Employee` gồm nhiều nhóm đặc thù (người chuyên đi sửa tại nhà, người thi thoảng mới đi ngoài và người chuyên môn trực cố định tại cơ sở/văn phòng). Trước đây hệ thống chưa có cơ chế thiết lập động danh sách nhân viên nhận đơn tại nhà, cũng như chưa tự động dựa vào thời gian hẹn (`DateScheduled`), vị trí khách hàng và vị trí GPS của kỹ thuật viên đang trực để bắn đơn đồng thời theo các vòng bán kính mở rộng.

---

## 2. Yêu cầu bài toán

Xây dựng tính năng **Điều phối bắn đơn sửa tại nhà tự động theo vị trí GPS** tích hợp vào hệ thống/app nội bộ của 24h Group với các quy tắc nghiệp vụ cốt lõi:
- **Setup động danh sách nhân viên nhận đơn tại nhà:** Quản trị viên thiết lập động danh sách những nhân viên được phép nhận đơn sửa tại nhà (`EmployeesAvailability`) và có thể bật/tắt trạng thái nhận đơn cho từng người; bản thân Kỹ thuật viên nằm trong danh sách có thể chủ động bật/tắt trạng thái sẵn sàng (`is_available`) trên App/Web nội bộ.
- **Khung giờ làm việc KTV & Điều kiện thời gian hẹn (`DateScheduled`):**
  - Xét thuần theo thời gian khách hẹn sửa (`DateScheduled`), không phụ thuộc thời điểm tạo đơn (`createdAt`).
  - Kỹ thuật viên làm việc từ **`08:00` sáng đến `19:00` tối** (cấu hình qua `DISPATCH_WORK_START_HOUR`, `DISPATCH_WORK_END_HOUR` theo giờ Việt Nam `UTC+7`).
  - Trong khung giờ làm việc, hệ thống chỉ lấy đơn sửa tại nhà (`Type = 1`, `Status = "Đặt lịch thành công"`, `ID_Employee` rỗng) có thời gian hẹn sắp tới trong vòng **`DISPATCH_LEAD_TIME_MINUTES`** (mặc định `60` phút = `1h`) và `< 19:00` hôm nay. Các đơn đặt hẹn ngoài giờ làm việc từ **`19:00` tối hôm trước tới `08:00` sáng hôm nay** được gom tự động vào danh sách bắn lúc **`08:00` sáng hôm nay**.
- **Bắn đồng thời (Broadcast) 3 đợt theo bán kính mở rộng `3km -> 7km -> 10km` & Thời gian chờ cấu hình từ `.env`:**
  - Hệ thống quét tìm KTV theo **3 đợt bán kính** (`DISPATCH_RADIUS_TIERS_KM=3,7,10`): Đợt 1 (`<= 3km`), Đợt 2 (`<= 7km`), Đợt 3 (`<= 10km`). Nếu đợt hiện tại có `0` KTV đủ điều kiện thì **nhảy thẳng ngay lập tức** sang đợt tiếp theo mà không phải chờ.
  - Ở mỗi đợt có KTV đủ điều kiện, hệ thống **bắn thông báo đồng thời cho toàn bộ KTV trong phạm vi**, đếm ngược theo thời gian cấu hình trong `.env` (**`OFFER_TIMEOUT_MS`**, không fix cứng). Nếu tất cả bấm *Bỏ qua* hoặc hết thời gian chờ mà chưa ai nhận thì chuyển sang đợt kế tiếp; sau cả 3 đợt không ai nhận thì **đơn tự động về cơ sở** (`KEPT_AT_BRANCH`, giữ nguyên `ID_Branch` và `Status = "Đặt lịch thành công"`).
- **Chặn bắn/nhận đơn đối với KTV đang bận đơn tại nhà trong ngày & Chống xung đột đồng thời:**
  - Một KTV đang có đơn sửa tại nhà (`Type = 1`) có `DateScheduled` trong ngày hôm nay nằm ở trạng thái **`"Nhân viên kiểm tra"`** hoặc **`"Đang sửa"`** thì không được nhận thêm đơn (không bắn đơn mới và chặn nhận trùng).
  - Khóa nguyên tử chống xung đột khi nhiều KTV cùng bấm *Nhận đơn* một lúc (chỉ đúng 1 người đầu tiên thắng đơn, tự động tắt popup của tất cả người còn lại) và chặn 1 KTV bấm nhận 2 đơn cùng tích tắc.
- **Cho phép KTV hủy đơn đã nhận và bắn lại:**
  - Khi đơn đang ở trạng thái **`"Nhân viên kiểm tra"`**, KTV đang phụ trách được phép hủy nhận đơn: đơn trả về `"Đặt lịch thành công"` (`ID_Employee: []`), loại trừ KTV vừa hủy khỏi phiên đó và tự động bắn lại từ Đợt 1 (`3km -> 7km -> 10km`) ngay nếu đang trong giờ làm việc `08:00 - 19:00` (hoặc đợi `08:00` sáng hôm sau nếu hủy sau `19:00`).

---

## 3. Luồng nghiệp vụ tổng thể

1. Quản trị viên thiết lập động danh sách nhân viên có thể nhận đơn tại nhà; Kỹ thuật viên trong danh sách bật trạng thái sẵn sàng nhận đơn (`is_available = true`).
2. Trong khung giờ làm việc `08:00 - 19:00` (bao gồm đợt gom đơn mở ca lúc `08:00` sáng cho các lịch hẹn `19:00` hôm qua -> `08:00` hôm nay), khi đơn sửa tại nhà (`Type = 1`, `Status = "Đặt lịch thành công"`, `ID_Employee: []`) bước vào ngưỡng hẹn `<= DISPATCH_LEAD_TIME_MINUTES` (60 phút), hệ thống phân giải địa chỉ khách (`PositionUser`) sang tọa độ GPS (`Geocoding`).
3. Hệ thống quét KTV theo 3 đợt bán kính **`3km -> 7km -> 10km`**: lọc KTV có `is_available = true`, GPS còn hạn (`<= GPS_ONLINE_MINUTES`), chưa bị loại trừ ở đợt trước/hủy đơn và **không có đơn tại nhà hôm nay đang ở trạng thái `"Nhân viên kiểm tra"` hoặc `"Đang sửa"`**.
4. Bắn đồng thời (`Socket.IO` + `Firebase FCM` + `WebPush`) cho toàn bộ KTV đủ điều kiện của đợt hiện tại với đồng hồ đếm ngược đọc từ **`OFFER_TIMEOUT_MS`**.
5. KTV bấm **Nhận đơn (`ACCEPT`)** nhanh nhất được khóa nguyên tử gán vào `Schedule.ID_Employee`, chuyển `Status` sang `"Nhân viên kiểm tra"`, ghi `HistoryAction`, cập nhật `CountSchedule` và đóng tức thì popup trên màn hình các KTV còn lại.
6. Nếu KTV đã nhận đơn (đang ở `"Nhân viên kiểm tra"`) gặp sự cố bấm **Hủy nhận đơn**, hệ thống trả đơn về `"Đặt lịch thành công"` và tự động bắn lại cho các KTV khác (hoặc xếp hàng chờ `08:00` sáng hôm sau nếu đã ngoài giờ `19:00`). Nếu hết cả 3 đợt không ai nhận, đơn giữ nguyên tại Cơ sở (`ID_Branch`) để xử lý theo quy trình hiện hữu.
