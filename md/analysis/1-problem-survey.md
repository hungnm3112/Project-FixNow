# BƯỚC 1: KHẢO SÁT & HIỂU BÀI TOÁN (5 CÂU HỎI KHẢO SÁT NGHIỆP VỤ)

> **Đầu vào:** [Đề bài & Yêu cầu gốc (`md/requirement.md`)](../requirement.md)
> **Chuẩn áp dụng:** [1_problem_survey_5_questions.md](../../.agents/rules/2-analysis/1_problem_survey_5_questions.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Bóc tách bài toán bổ sung tính năng **Setup động danh sách nhân viên nhận đơn & Bắn đơn sửa tại nhà xoay vòng 30s theo vị trí GPS** gắn trực tiếp với bảng `Schedule` và bảng `EmployeeLatestLocation` sẵn có, loại bỏ hoàn toàn các màn hình trùng lặp với hệ thống 24h hiện hữu.

---

## 1. Mô hình Chuyển hóa Yêu cầu Hệ thống

```
Pain Points (3 Điểm thiếu hụt trong khâu lọc nhân sự đi ngoài & chia đơn Schedule hiện tại)
  ➔ Business Goals (3 Mục tiêu hệ thống OBJ-01 .. OBJ-03)
  ➔ System Boundary (Setup danh sách KTV động + Nhận schedule_id ➔ Geocoding & Bắn 30s ➔ Cập nhật Schedule hoặc giữ ID_Branch)
  ➔ Acceptance Criteria (Tiêu chí nghiệm thu kiểm chứng được)
```

---

## 2. Năm Câu hỏi Khảo sát & Hiểu bài toán gốc

### Câu 1: Tại sao cần xây dựng hệ thống này? *(Business Value & System Boundary)*

#### 1.1. Giá trị Kinh doanh Cốt lõi (Business Value)
1. **Quản lý linh hoạt 3 nhóm nhân sự thực tế (Setup danh sách động 2 lớp):** Nhân sự 24h có người chuyên đi sửa tại nhà, người thi thoảng mới đi ngoài và người chuyên trực cố định tại cơ sở. Cơ chế 2 lớp (`is_eligible` do Quản trị viên cấp phép + `is_available` cho phép cả KTV và Quản trị viên bật/tắt động) giúp lọc đúng người đi ngoài mà không bắn nhầm cho nhân sự cố định tại cơ sở.
2. **Tự động gán KTV gần nhất theo GPS cho đơn sửa tại nhà (`Schedule`):** Ngay khi đơn sửa tại nhà (`Type = 1`) đạt trạng thái `"Đặt lịch thành công"`, hệ thống đối chiếu tọa độ khách với bảng `EmployeeLatestLocation` sẵn có để bắn thông báo cho KTV đang bật trực gần nhất.
3. **Xoay vòng 30 giây & Khớp 100% quy trình `Schedule` hiện hữu:** KTV A không nhận thì sau **30 giây** tự chuyển sang KTV B; KTV bấm nhận thì ghi đúng chuẩn dữ liệu vào `Schedule` (`ID_Employee` + `Status = "Nhân viên kiểm tra"`); không ai nhận thì giữ nguyên `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu để cơ sở xử lý ngay.

#### 1.2. Ranh giới Hệ thống (System Boundary)
- **Bên trong phạm vi hệ thống (`In-Scope`):**
  - **Màn hình Thiết lập động danh sách nhân viên nhận đơn** (cho Quản trị viên): tìm/lọc nhân sự từ `Employee`, thêm/gỡ khỏi danh sách được nhận đơn tại nhà (`is_eligible`) và bật/tắt hộ trạng thái trực (`is_available`).
  - **Công tắc tự bật/tắt nhận đơn** (`is_available`, dành cho KTV có `is_eligible = true`) và **Màn hình/Popup Nhận đơn mới trong 30 giây** (`Nhận đơn` / `Bỏ qua`).
  - Nhận tín hiệu kích hoạt chia đơn (`schedule_id`) khi đơn sửa tại nhà (`Type = 1`) đạt `Status = "Đặt lịch thành công"` và `ID_Employee: []`; Geocoding địa chỉ khách (`Schedule.PositionUser`) ra tọa độ GPS `(lat, lng)`.
  - Tiến trình ngầm quét KTV thỏa `is_eligible = true` + `is_available = true` + Online GPS (`last_updated <= 15 phút`) trong bán kính `.env`, bắn thông báo xoay vòng 30s; cập nhật `Schedule` (`ID_Employee`, `Status = "Nhân viên kiểm tra"`, `HistoryAction`, `CountSchedule`) khi có KTV nhận hoặc giữ nguyên `ID_Branch` khi không ai nhận.
  - **Màn hình Theo dõi trạng thái chia đơn** để giám sát tiến trình & lịch sử các lượt bắn 30s của từng đơn.
- **Bên ngoài phạm vi hệ thống (`Out-of-Scope` — Đã có sẵn, KHÔNG làm lại):**
  - Không làm lại Đăng nhập (dùng thẳng `UserToken` trên DB `group24h` của `24hgroup_noibo`).
  - Không làm lại gửi GPS nhân viên hay bản đồ `/employee-monitoring`.
  - Không làm màn hình *"Danh sách đơn đã nhận của KTV"* (nhận xong đơn chuyển sang `"Nhân viên kiểm tra"` và hiện ngay ở mục Lịch sửa chữa sẵn có của KTV).
  - Không làm màn hình *"Cấu hình tham số hệ thống trên UI"* (bán kính `DISPATCH_RADIUS_KM`, `DISPATCH_TIMEOUT_SECONDS=30`, `GPS_ONLINE_MINUTES=15` đặt trong `.env`).
  - Không làm màn hình *"Cơ sở tiếp nhận đơn fallback"* (không ai nhận thì đơn giữ nguyên `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu trên `Schedule`).

---

### Câu 2: Hiện tại quy trình đang làm như thế nào? *(As-Is Process trên `suachualaptop24h` & `24hgroup_noibo`)*

1. **Tạo đơn từ 3 nguồn vào bảng `Schedule` với `ID_Employee: []`:**
   - Khách đặt từ Website (`/api/schedule-client-non-auth` / `Order-New-Schedule-Website`) hoặc App (`/api/schedule-client` / `OrderSchedule`): tạo ngay bản ghi sửa tại nhà (`Type = 1`) có `Status = "Đặt lịch thành công"`, `PositionUser`, `ID_Branch` và `ID_Employee: []`.
   - CSKH nhập từ Hotline/Zalo/FB/Caresoft (`ver3/CustomerCare`): tạo phiếu ở trạng thái `"Chờ xác nhận"`, sau khi gọi chốt khách mới chuyển sang `Status = "Đặt lịch thành công"`.
2. **Đơn nằm chờ thụ động tại Cơ sở & Thiếu danh sách động KTV đi ngoài:** Bảng `Employee` chứa chung toàn bộ nhân sự toàn công ty (chuyên đi ngoài, thi thoảng đi ngoài, trực cố định tại cơ sở, khối văn phòng), chưa có danh sách cấu hình động ai đang nhận đơn sửa tại nhà và chưa nối `PositionUser` với `EmployeeLatestLocation`.
3. **Gán tay 1 chiều không có cơ chế Nhận/Từ chối 30s:** Quản lý cơ sở phải mở danh sách đơn chờ, tự gọi điện/nhắn Zalo hỏi từng KTV rồi bấm gán thủ công (`ModelSchedule.update_tranfer_employee`) để ép `ID_Employee` (object 5 trường `{ Id, Name, Phone, Image, WorkPlace }`) và đổi `Status` sang `"Nhân viên kiểm tra"`.

---

### Câu 3: Vấn đề (Nỗi đau) hiện tại là gì? *(Pain Points ➔ System Objectives)*

| Vấn đề hiện tại | Hệ quả | Mục tiêu hệ thống tương ứng |
|---|---|---|
| **1. Bảng `Employee` gộp chung mọi nhân sự, không tách động ai được đi sửa tại nhà & ai đang rảnh** | Không phân biệt được nhóm chuyên đi tại nhà, nhóm thi thoảng mới đi và nhóm ngồi cố định ở cơ sở; gọi/bắn đại trà sẽ nhầm người. | **`OBJ-01` — Thiết lập động danh sách KTV nhận đơn 2 lớp (`is_eligible` & `is_available`):** Admin quản lý danh sách nhân viên được nhận đơn và bật/tắt hộ; KTV trong danh sách tự bật/tắt mình linh hoạt theo ca/thời điểm. |
| **2. Đơn sửa tại nhà đạt `"Đặt lịch thành công"` (`ID_Employee: []`) phải chờ gán tay, không tự chuyển người khi KTV bận** | Mất thời gian liên hệ thủ công dù đã có GPS nhân viên trong `EmployeeLatestLocation`; người được hỏi bận thì đơn bị ngâm lâu. | **`OBJ-02` — Tự động quét GPS & Xoay vòng 30s khớp chuẩn `Schedule`:** Geocoding `PositionUser`, quét KTV (`is_eligible && is_available && GPS <= 15p`) bắn tuần tự **30s** (`KTV A ➔ KTV B`); ai nhận thì ghi chuẩn vào `Schedule`, không ai nhận thì giữ nguyên tại `ID_Branch`. |
| **3. Bảng `Schedule` hiện tại chưa lưu chi tiết các lượt bắn 30s qua từng KTV** | Không biết đơn đã bắn qua những KTV nào, khoảng cách bao xa, ai bấm bỏ qua hay để trôi hết 30s. | **`OBJ-03` — Lưu vết & Theo dõi phiên chia đơn:** Ghi nhận từng lượt bắn 30s và hiển thị trên màn hình Theo dõi trạng thái chia đơn. |

---

### Câu 4: Ai là người tham gia sử dụng? *(Target Users thô)*

| Nhóm đối tượng (thô) | Căn cứ trong thực tế 24h | Nhu cầu chính |
|---|---|---|
| **1. Kỹ thuật viên nội bộ (`ACT`)** | Nhân viên kỹ thuật thuộc danh sách đi sửa tại nhà dùng App nội bộ 24h. | Tự bật/tắt trạng thái nhận đơn (`is_available`) của mình và bấm **Nhận đơn / Bỏ qua** trên popup đếm ngược 30 giây. |
| **2. Quản trị viên / Giám sát (`ACT`)** | Nhân sự quản lý vận hành trên Web nội bộ `24hgroup_noibo`. | **Thiết lập động danh sách nhân viên nhận đơn** (`is_eligible` & `is_available`) và xem màn hình **Theo dõi trạng thái chia đơn**. |
| **3. Hệ thống 24h (`EXT`)** | Hệ thống `suachualaptop24h` & `24hgroup_noibo` hiện hữu. | Kích hoạt `schedule_id` khi đơn tại nhà (`Type = 1`) đạt `"Đặt lịch thành công"`; cung cấp DB `UserToken`, `Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`. |
| **4. Dịch vụ Bản đồ & Thông báo đẩy (`EXT`)** | Dịch vụ Geocoding (Nominatim/Photon) & Firebase FCM / Socket. | Đổi địa chỉ chữ `PositionUser` ra tọa độ `(lat, lng)` và bắn thông báo đẩy 30s tới App của KTV. |

---

### Câu 5: Kết quả mong muốn là gì? *(Acceptance Criteria)*

| Mục tiêu hệ thống (từ Câu 3) | Tiêu chí đạt cụ thể (kiểm chứng được) |
|---|---|
| **`OBJ-01` — Setup động danh sách nhân viên nhận đơn (2 lớp)** | • Quản trị viên thêm/gỡ nhân viên từ bảng `Employee` vào danh sách nhận đơn tại nhà (`is_eligible = true/false`) và bật/tắt được trạng thái `is_available` cho từng người (khi gỡ `is_eligible = false` thì tự động khóa `is_available = false`).<br>• Chỉ KTV có `is_eligible = true` mới tự bật/tắt được công tắc `is_available` trên App nội bộ; nhân sự trực cố định tại cơ sở (`is_eligible = false`) không thể tự bật. |
| **`OBJ-02` — Quét GPS xoay vòng 30s & Cập nhật chuẩn `Schedule`** | • Chỉ kích hoạt khi đơn `Schedule` là lịch sửa tại nhà (`Type = 1` / `type = 1`), có `Status == "Đặt lịch thành công"` (bỏ qua đơn CSKH còn `"Chờ xác nhận"`) và `ID_Employee` đang rỗng (`[]`).<br>• Geocoding `PositionUser` ra `(lat, lng)`, lọc KTV thỏa `is_eligible = true` + `is_available = true` + `EmployeeLatestLocation.last_updated <= 15 phút` trong bán kính `DISPATCH_RADIUS_KM`, xếp từ gần đến xa và bắn tuần tự **30 giây/người**.<br>• KTV bấm **Nhận đơn** hợp lệ ➔ khóa phiên chống trùng, ghi object `{ Id, Name, Phone, Image, WorkPlace }` vào `Schedule.ID_Employee`, chuyển `Status` sang **`"Nhân viên kiểm tra"`**, ghi `HistoryAction` và cập nhật `CountSchedule`.<br>• Lỗi Geocoding hoặc hết danh sách không ai nhận ➔ giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"`, `ID_Branch` ban đầu và ghi `HistoryAction`. |
| **`OBJ-03` — Theo dõi trạng thái chia đơn** | • Màn hình Theo dõi hiển thị rõ trạng thái từng đơn chia tự động và chi tiết từng lượt bắn 30s (`KTV nào`, `khoảng cách km`, `accepted / rejected / expired`). |

---

## 3. Bảng Các Quyết định Nghiệp vụ & Kiến trúc Đã Chốt

| Mã | Hạng mục Quyết định | Nội dung Đã Chốt & Trạng thái |
|:---:|---|---|
| **`DEC-01`** | **Khớp 100% luồng & cấu trúc bảng `Schedule` hiện hữu** | **`[Đã xác nhận]`** Chỉ kích hoạt khi đơn tại nhà (`Type = 1`) đạt `Status = "Đặt lịch thành công"` và `ID_Employee: []`. Khi KTV nhận: ghi đúng object 5 trường `{ Id, Name, Phone, Image, WorkPlace }` (lấy `WorkPlace` từ `GroupUser.Name`) vào `Schedule.ID_Employee`, đổi `Status = "Nhân viên kiểm tra"`, đẩy `HistoryAction` & cập nhật `CountSchedule`. Không ai nhận thì giữ nguyên `ID_Branch` và `Status = "Đặt lịch thành công"`. |
| **`DEC-02`** | **Setup động danh sách KTV 2 lớp (`is_eligible` + `is_available`)** | **`[Đã xác nhận]`** Quản trị viên setup danh sách nhân viên được đi sửa tại nhà (`is_eligible`) và điều chỉnh hộ trạng thái trực (`is_available`); KTV thuộc danh sách (`is_eligible = true`) tự bật/tắt mình (`is_available`) tùy thời điểm đi ngoài hay ngồi cơ sở. |
| **`DEC-03`** | **Giao diện Tối giản (Không trùng lặp)** | **`[Đã xác nhận]`** Phía KTV chỉ có **Công tắc bật/tắt nhận đơn** và **Popup Nhận đơn 30s** (nhận xong làm tiếp ở mục Lịch sửa chữa sẵn có). Phía Quản trị chỉ có **2 màn hình**: **Thiết lập danh sách nhân viên nhận đơn** và **Theo dõi trạng thái chia đơn**; các tham số hằng số (`DISPATCH_RADIUS_KM`, `30s`, `15p`) đặt trong `.env`. |
| **`DEC-04`** | **Điều kiện KTV được bắn thông báo 30s** | **`[Đã xác nhận]`** KTV phải thỏa đồng thời 4 điều kiện: `is_eligible = true` + `is_available = true` + Online GPS (`EmployeeLatestLocation <= 15p`) trong bán kính `DISPATCH_RADIUS_KM` + không đang giữ lượt chờ 30s của đơn khác. |
| **`DEC-05`** | **Kế thừa `UserToken` & Hạ tầng 24h** | **`[Đã xác nhận]`** Xác thực qua bảng `UserToken` (DB `group24h`), không làm lại Đăng nhập; bắn thông báo qua Firebase FCM / Socket sẵn có. |
