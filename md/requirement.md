# ĐỀ BÀI & YÊU CẦU BÀI TOÁN: PROJECT-FIXNOW

## 1. Bối cảnh thực tế

**24h Group** đang vận hành hệ thống đặt lịch sửa chữa (bảng `Schedule` trên DB `suachualaptop24h`, tiếp nhận lịch từ App khách hàng, các Website và bộ phận CSKH sau khi xác nhận với sẵn địa chỉ khách `PositionUser` và cơ sở `ID_Branch`), cùng với ứng dụng nội bộ `24hgroup_noibo` đã có sẵn tính năng đăng nhập (`UserToken`), thông báo đẩy (`Firebase FCM`) và **theo dõi vị trí GPS nhân viên (`EmployeeLatestLocation`)**.

Tuy nhiên, nhân sự trong bảng `Employee` gồm nhiều nhóm đặc thù (người chuyên đi sửa tại nhà, người thi thoảng mới đi ngoài và người chuyên môn trực cố định tại cơ sở/văn phòng). Hiện tại hệ thống chưa có cơ chế thiết lập động danh sách nhân viên nhận đơn tại nhà, cũng như chưa tự động dựa vào vị trí khách hàng và vị trí GPS của kỹ thuật viên đang trực để bắn thông báo xoay vòng 30 giây khi có đơn sửa tại nhà mới.

---

## 2. Yêu cầu bài toán

Xây dựng tính năng **Điều phối bắn đơn sửa tại nhà tự động theo vị trí GPS** tích hợp vào hệ thống/app nội bộ của 24h Group với phạm vi gọn nhẹ, sát thực tế:
- **Setup động danh sách nhân viên nhận đơn tại nhà:** Quản trị viên thiết lập động danh sách những nhân viên được phép nhận đơn sửa tại nhà (phù hợp cho cả nhóm chuyên đi ngoài và nhóm thi thoảng đi hỗ trợ, loại trừ nhân sự trực cố định tại cơ sở) và có thể bật/tắt trạng thái nhận đơn cho từng người; bản thân Kỹ thuật viên nằm trong danh sách có thể chủ động bật/tắt mình nhận đơn trên App nội bộ.
- **Tự động quét GPS khi đơn sửa tại nhà đạt `"Đặt lịch thành công"`:** Khi đơn sửa tại nhà (`Type = 1`) trên bảng `Schedule` đạt trạng thái `"Đặt lịch thành công"` và chưa có nhân viên nhận (`ID_Employee` rỗng), hệ thống tự động đổi địa chỉ khách (`PositionUser`) ra tọa độ GPS (`Geocoding`), sau đó đối chiếu với tọa độ trong `EmployeeLatestLocation` của các kỹ thuật viên thuộc danh sách đang bật nhận đơn để bắn thông báo cho người gần nhất.
- **Cơ chế xoay vòng 30 giây & Auto về Cơ sở:** Nếu **Kỹ thuật viên A** không nhận đơn (hoặc bấm bỏ qua) thì sau **30 giây** tự động chuyển thông báo sang **Kỹ thuật viên B** gần tiếp theo. Nếu có KTV bấm nhận thì cập nhật thông tin nhân viên vào `Schedule.ID_Employee` và chuyển trạng thái đơn sang `"Nhân viên kiểm tra"`; nếu không có KTV nào nhận thì **giữ nguyên trạng thái `"Đặt lịch thành công"` và `ID_Branch` ban đầu** để Cơ sở tiếp nhận xử lý như quy trình hiện hữu.

---

## 3. Luồng nghiệp vụ tổng thể

1. Quản trị viên thiết lập động danh sách nhân viên có thể nhận đơn tại nhà; Kỹ thuật viên trong danh sách bật trạng thái sẵn sàng nhận đơn trên App nội bộ.
2. Đơn đặt lịch sửa tại nhà (`Type = 1`) đạt trạng thái `"Đặt lịch thành công"` trên bảng `Schedule` (từ App, các Website hoặc sau khi CSKH xác nhận) với `ID_Employee` đang rỗng ➔ Kích hoạt sang phân hệ `Project-FixNow` kèm `schedule_id`.
3. Hệ thống đọc địa chỉ khách (`PositionUser`), phân giải sang tọa độ GPS (`Geocoding`) và quét các kỹ thuật viên thuộc danh sách nhận đơn + đang bật trực + đang Online GPS trong bán kính cấu hình (xếp từ gần đến xa).
4. Bắn thông báo nhận đơn (đếm ngược **30 giây**) cho **Kỹ thuật viên A**; quá 30s không nhận hoặc bấm bỏ qua thì tự chuyển sang **Kỹ thuật viên B**.
5. Nếu KTV bấm **Nhận đơn** ➔ cập nhật object nhân viên vào `Schedule.ID_Employee`, chuyển `Status` sang `"Nhân viên kiểm tra"`, ghi `HistoryAction` và cập nhật `CountSchedule` (KTV xem và xử lý tiếp ngay trên mục Lịch sửa chữa sẵn có); nếu hết danh sách không ai nhận ➔ giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu để đơn ở lại Cơ sở xử lý.
