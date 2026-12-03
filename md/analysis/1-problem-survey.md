# BƯỚC 1: KHẢO SÁT & HIỂU BÀI TOÁN (5 CÂU HỎI KHẢO SÁT NGHIỆP VỤ)

> **Đầu vào:** [Đề bài & Yêu cầu gốc (`md/requirement.md`)](../requirement.md)
> **Chuẩn áp dụng:** [1_problem_survey_5_questions.md](../../.agents/rules/2-analysis/1_problem_survey_5_questions.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Bóc tách bài toán bổ sung tính năng **Setup động danh sách nhân viên nhận đơn & Bắn đơn sửa tại nhà xoay vòng 30s theo vị trí GPS** gắn trực tiếp với bảng `Schedule` và bảng `EmployeeLatestLocation` sẵn có, tối giản tuyệt đối không sinh màn hình hay bảng dữ liệu dư thừa.

---

## 1. Mô hình Chuyển hóa Yêu cầu Hệ thống

```
Pain Points (2 Điểm thiếu hụt trong khâu lọc nhân sự đi ngoài & chia đơn Schedule hiện tại)
  ➔ Business Goals (2 Mục tiêu hệ thống OBJ-01 .. OBJ-02)
  ➔ System Boundary (Setup danh sách KTV động + Nhận schedule_id ➔ Geocoding & Bắn 30s xoay vòng ➔ Cập nhật Schedule hoặc giữ ID_Branch)
  ➔ Acceptance Criteria (Tiêu chí nghiệm thu kiểm chứng được)
```

---

## 2. Năm Câu hỏi Khảo sát & Hiểu bài toán gốc

### Câu 1: Tại sao cần xây dựng hệ thống này? *(Business Value & System Boundary)*

#### 1.1. Giá trị Kinh doanh Cốt lõi (Business Value)
1. **Quản lý linh hoạt 3 nhóm nhân sự thực tế (Danh sách động `EmployeesAvailability`):** Nhân sự 24h có người chuyên đi sửa tại nhà, người thi thoảng mới đi ngoài và người chuyên trực cố định tại cơ sở. Admin thêm/xóa trực tiếp nhân sự thuộc đội đi ngoài vào bảng `EmployeesAvailability`, còn người trong bảng tự bật/tắt `is_available` (hoặc Admin bật/tắt hộ) để không bắn nhầm cho nhân sự cố định tại cơ sở.
2. **Tự động quét GPS bắn đơn xoay vòng 30s & Chống trùng tuyệt đối:** Ngay khi đơn sửa tại nhà (`Type = 1`) đạt trạng thái `"Đặt lịch thành công"`, hệ thống đối chiếu tọa độ khách với `EmployeeLatestLocation` sẵn có để bắn thông báo 30s tuần tự (`KTV A ➔ KTV B`), đảm bảo khóa nguyên tử **không để 1 đơn gửi cho 2 KTV** và **không để 1 KTV đang hiện popup 30s bị bắn đè đơn khác**.

#### 1.2. Ranh giới Hệ thống (System Boundary)
- **Bên trong phạm vi hệ thống (`In-Scope`):**
  - **Màn hình Thiết lập động danh sách nhân viên nhận đơn** (cho Quản trị viên): tìm/lọc nhân sự từ `Employee`, thêm/xóa nhân viên khỏi bảng danh sách `EmployeesAvailability` và bật/tắt hộ trạng thái trực (`is_available`).
  - **Công tắc tự bật/tắt nhận đơn** (`is_available`, dành cho KTV có mặt trong bảng `EmployeesAvailability`) và **Màn hình/Popup Nhận đơn mới trong 30 giây** (`Nhận đơn` / `Bỏ qua`).
  - Nhận tín hiệu kích hoạt chia đơn (`schedule_id`) khi đơn sửa tại nhà (`Type = 1`) đạt `Status = "Đặt lịch thành công"` và `ID_Employee: []`; Geocoding địa chỉ khách (`Schedule.PositionUser`) ra tọa độ GPS `(lat, lng)`.
  - Tiến trình ngầm quét KTV thuộc bảng `EmployeesAvailability` có `is_available = true` + Online GPS (`last_updated <= 15 phút`) trong bán kính `.env`, khóa 30s chống trùng và bắn thông báo xoay vòng; cập nhật thẳng vào `Schedule` (`ID_Employee`, `Status = "Nhân viên kiểm tra"`, `HistoryAction`, `CountSchedule`) khi có KTV nhận hoặc giữ nguyên `ID_Branch` khi không ai nhận.
- **Bên ngoài phạm vi hệ thống (`Out-of-Scope` — Đã có sẵn hoặc không cần thiết, KHÔNG làm):**
  - Không làm lại Đăng nhập & Phân quyền gốc (dùng thẳng `UserToken` và `Permission` trên DB `group24h`).
  - Không làm lại gửi GPS nhân viên hay bản đồ `/employee-monitoring`.
  - Không làm màn hình *"Danh sách đơn đã nhận của KTV"* (nhận xong đơn chuyển sang `"Nhân viên kiểm tra"` và hiện ngay ở mục Lịch sửa chữa sẵn có của KTV).
  - Không làm màn hình *"Theo dõi trạng thái chia đơn"* hay *"Cấu hình tham số trên UI"* (kết quả chia đơn đã ghi trực tiếp vào `Schedule.HistoryAction` sẵn có; tham số hằng số đặt trong `.env`).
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
| **1. Bảng `Employee` gộp chung mọi nhân sự, không tách động ai được đi sửa tại nhà & ai đang bật trực** | Không phân biệt được nhóm chuyên đi tại nhà, nhóm thi thoảng mới đi và nhóm ngồi cố định ở cơ sở; bắn thông báo đại trà sẽ nhầm người. | **`OBJ-01` — Thiết lập động danh sách KTV nhận đơn (`EmployeesAvailability`):** Admin thêm/xóa nhân viên thuộc đội đi tại nhà và bật/tắt hộ `is_available`; KTV trong bảng tự bật/tắt mình linh hoạt. |
| **2. Đơn sửa tại nhà đạt `"Đặt lịch thành công"` (`ID_Employee: []`) phải chờ gán tay, không tự tìm người gần nhất và xoay vòng 30s** | Mất thời gian liên hệ thủ công dù đã có GPS nhân viên trong `EmployeeLatestLocation`; người được hỏi bận thì đơn bị chờ lâu. | **`OBJ-02` — Tự động quét GPS, khóa chống trùng & xoay vòng 30s khớp chuẩn `Schedule`:** Geocoding `PositionUser`, quét KTV đủ điều kiện bắn tuần tự **30s** (`KTV A ➔ KTV B`); ai nhận thì ghi chuẩn vào `Schedule`, không ai nhận thì giữ nguyên tại `ID_Branch`. |

---

### Câu 4: Ai là người tham gia sử dụng? *(Target Users thô)*

| Nhóm đối tượng (thô) | Căn cứ trong thực tế 24h | Nhu cầu chính |
|---|---|---|
| **1. Kỹ thuật viên nội bộ (`ACT`)** | Nhân viên kỹ thuật thuộc danh sách đi sửa tại nhà dùng App nội bộ 24h. | Tự bật/tắt trạng thái nhận đơn (`is_available`) của mình và bấm **Nhận đơn / Bỏ qua** trên popup đếm ngược 30 giây. |
| **2. Quản trị viên (`ACT`)** | Nhân sự quản lý được phân quyền trên Web nội bộ `24hgroup_noibo`. | **Thiết lập động danh sách nhân viên nhận đơn** (thêm/xóa khỏi `EmployeesAvailability` & điều chỉnh `is_available`). |
| **3. Hệ thống 24h (`EXT`)** | Hệ thống `suachualaptop24h` & `24hgroup_noibo` hiện hữu. | Kích hoạt `schedule_id` khi đơn tại nhà (`Type = 1`) đạt `"Đặt lịch thành công"`; cung cấp DB `UserToken`, `Permission`, `Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`. |
| **4. Dịch vụ Bản đồ & Thông báo đẩy (`EXT`)** | Dịch vụ Geocoding (Nominatim/Photon) & Firebase FCM / Socket. | Đổi địa chỉ chữ `PositionUser` ra tọa độ `(lat, lng)` và bắn thông báo đẩy 30s tới App của KTV. |

---

### Câu 5: Kết quả mong muốn là gì? *(Acceptance Criteria)*

| Mục tiêu hệ thống (từ Câu 3) | Tiêu chí đạt cụ thể (kiểm chứng được) |
|---|---|
| **`OBJ-01` — Setup động danh sách nhân viên nhận đơn** | • Quản trị viên thêm/xóa nhân viên từ bảng `Employee` vào danh sách nhận đơn tại nhà (`EmployeesAvailability`) và bật/tắt được trạng thái `is_available` cho từng người.<br>• Chỉ KTV có mặt trong bảng `EmployeesAvailability` mới tự bật/tắt được công tắc `is_available` trên App nội bộ; nhân sự trực cố định tại cơ sở (không nằm trong bảng) không thể tự bật. |
| **`OBJ-02` — Quét GPS xoay vòng 30s, chống trùng & cập nhật chuẩn `Schedule`** | • Chỉ kích hoạt khi đơn `Schedule` là lịch sửa tại nhà (`Type = 1` / `type = 1`), có `Status == "Đặt lịch thành công"` (bỏ qua đơn CSKH còn `"Chờ xác nhận"`) và `ID_Employee` đang rỗng (`[]`).<br>• Khóa kép nguyên tử: **1 đơn không bao giờ gửi cho 2 KTV cùng lúc**, và **1 KTV đang trong 30 giây hiện popup chờ bấm không bị bắn thêm đơn khác** (sau khi bấm Nhận/Bỏ qua hoặc hết 30s thì giải phóng khóa ngay).<br>• KTV bấm **Nhận đơn** hợp lệ ➔ ghi object `{ Id, Name, Phone, Image, WorkPlace }` vào `Schedule.ID_Employee`, chuyển `Status` sang **`"Nhân viên kiểm tra"`**, ghi `HistoryAction` và cập nhật `CountSchedule`.<br>• Lỗi Geocoding hoặc hết danh sách không ai nhận ➔ giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"`, `ID_Branch` ban đầu và ghi `HistoryAction`. |

---

## 3. Bảng Các Quyết định Nghiệp vụ & Kiến trúc Đã Chốt

| Mã | Hạng mục Quyết định | Nội dung Đã Chốt & Trạng thái |
|:---:|---|---|
| **`DEC-01`** | **Khớp 100% luồng & cấu trúc bảng `Schedule` hiện hữu** | **`[Đã xác nhận]`** Chỉ kích hoạt khi đơn tại nhà (`Type = 1`) đạt `Status = "Đặt lịch thành công"` và `ID_Employee: []`. Khi KTV nhận: ghi đúng object 5 trường `{ Id, Name, Phone, Image, WorkPlace }` vào `Schedule.ID_Employee`, đổi `Status = "Nhân viên kiểm tra"`, đẩy `HistoryAction` & cập nhật `CountSchedule`. Không ai nhận thì giữ nguyên `ID_Branch` và `Status = "Đặt lịch thành công"`. |
| **`DEC-02`** | **Setup động danh sách KTV (`EmployeesAvailability`)** | **`[Đã xác nhận]`** Có mặt trong bảng `EmployeesAvailability` = thuộc đội đi sửa tại nhà (Admin thêm mới hoặc xóa thẳng khỏi bảng khi bỏ); KTV trong bảng tự bật/tắt `is_available` (hoặc Admin bật/tắt hộ). |
| **`DEC-03`** | **Tối giản tuyệt đối UI & Database (Chỉ 2 Collection mới)** | **`[Đã xác nhận]`** Bỏ hoàn toàn màn hình Theo dõi chia đơn, màn hình Cấu hình UI và danh sách đơn đã nhận của KTV. Chỉ tạo đúng **2 Collection mới** trên DB `suachualaptop24h`: `EmployeesAvailability` và `DispatchSession` (lưu vết lâu dài lịch sử điều phối). |
| **`DEC-04`** | **Khóa nguyên tử chống trùng 30s (`Partial Unique Index`)** | **`[Đã xác nhận]`** Thuần MongoDB, không lưu trùng 2 bảng: dùng **Partial Unique Index** trên `DispatchSession.current_employee_id` (chỉ khóa trong **30 giây** đang hiện popup chờ bấm); sau khi KTV bấm Nhận/Bỏ qua hoặc hết 30s thì nhả khóa ngay để KTV vẫn nhận tiếp được đơn mới nếu không tự tắt công tắc trực. |
| **`DEC-05`** | **Kế thừa `UserToken`, `Permission` & Hạ tầng 24h** | **`[Đã xác nhận]`** Xác thực qua `UserToken` và phân quyền Admin qua bảng `Permission` (`groupUserId` + `functionCode`) trên DB `group24h`; bắn thông báo qua Firebase FCM / Socket sẵn có. |
