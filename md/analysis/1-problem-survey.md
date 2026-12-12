# BƯỚC 1: KHẢO SÁT & HIỂU BÀI TOÁN (5 CÂU HỎI KHẢO SÁT NGHIỆP VỤ)

> **Đầu vào:** [Đề bài & Yêu cầu gốc (`md/requirement.md`)](../requirement.md)
> **Chuẩn áp dụng:** [1_problem_survey_5_questions.md](../../.agents/rules/2-analysis/1_problem_survey_5_questions.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Bóc tách bài toán **Setup động danh sách nhân viên nhận đơn & Điều phối bắn đơn sửa tại nhà đồng thời 3 đợt bán kính (`3km -> 7km -> 10km`) theo vị trí GPS và khung giờ làm việc**, gắn trực tiếp với bảng `Schedule` và `EmployeeLatestLocation` sẵn có, tối giản tuyệt đối chỉ với 2 Collection mới.

---

## 1. Mô hình Chuyển hóa Yêu cầu Hệ thống

```
Pain Points (Thiếu danh sách động KTV đi ngoài, chia đơn thủ công chậm, dễ xung đột & thiếu cơ chế bắn lại khi KTV hủy)
  ➔ Business Goals (2 Mục tiêu hệ thống OBJ-01 .. OBJ-02)
  ➔ System Boundary (Setup KTV động + Lọc DateScheduled & Ca 08h-19h ➔ Geocoding & Bắn đồng thời 3 đợt 3/7/10km ➔ Chốt nguyên tử / Hủy bắn lại / Về cơ sở)
  ➔ Acceptance Criteria (Tiêu chí nghiệm thu kiểm chứng được)
```

---

## 2. Năm Câu hỏi Khảo sát & Hiểu bài toán gốc

### Câu 1: Tại sao cần xây dựng hệ thống này? *(Business Value & System Boundary)*

#### 1.1. Giá trị Kinh doanh Cốt lõi (Business Value)
1. **Quản lý linh hoạt 3 nhóm nhân sự thực tế (Danh sách động `EmployeesAvailability`):** Nhân sự 24h có người chuyên đi sửa tại nhà, người thi thoảng mới đi ngoài và người chuyên trực cố định tại cơ sở. Admin thêm/xóa trực tiếp nhân sự thuộc đội đi ngoài vào bảng `EmployeesAvailability`, còn người trong bảng tự bật/tắt `is_available` (hoặc Admin bật/tắt hộ) để không bắn nhầm cho nhân sự cố định tại cơ sở.
2. **Tự động điều phối đúng thời điểm hẹn, bắn đồng thời 3 đợt bán kính & chống xung đột tuyệt đối:**
   - Chỉ bắn đơn trong ca làm việc của KTV (`08:00 - 19:00` giờ VN) khi giờ hẹn `DateScheduled` sắp tới `<= DISPATCH_LEAD_TIME_MINUTES` (`60` phút), đồng thời tự động gom các đơn đặt hẹn ngoài giờ (`19:00` hôm trước -> `08:00` hôm nay) để bắn lúc `08:00` sáng.
   - Bắn **đồng thời (Broadcast)** cho toàn bộ KTV đủ điều kiện theo **3 đợt mở rộng bán kính (`3km -> 7km -> 10km`)** với thời gian chờ cấu hình động từ `.env` (`OFFER_TIMEOUT_MS`), tự động loại trừ KTV đang bận đơn sửa tại nhà trong ngày (`"Nhân viên kiểm tra"`, `"Đang sửa"`), khóa nguyên tử chống trùng khi nhiều người bấm nhận cùng lúc và cho phép KTV hủy đơn đang `"Nhân viên kiểm tra"` để bắn lại.

#### 1.2. Ranh giới Hệ thống (System Boundary)
- **Bên trong phạm vi hệ thống (`In-Scope`):**
  - **Màn hình Thiết lập động danh sách nhân viên nhận đơn** (cho Quản trị viên): tìm/lọc nhân sự từ `Employee`, thêm/xóa nhân viên khỏi `EmployeesAvailability` và bật/tắt hộ `is_available`.
  - **Công tắc tự bật/tắt nhận đơn** (`is_available`), **Popup Nhận đơn / Bỏ qua đếm ngược theo `OFFER_TIMEOUT_MS`** và **API Hủy nhận đơn để bắn lại** (khi đơn đang ở `"Nhân viên kiểm tra"`).
  - Worker quét tự động (`SchedulePoller` — Indexed Watermark Polling) + API tiếp nhận `schedule_id` kiểm tra thuần theo `DateScheduled` và khung giờ làm việc `08:00 - 19:00`; Geocoding địa chỉ khách (`Schedule.PositionUser`) ra tọa độ GPS `(lat, lng)`.
  - Tiến trình điều phối 3 đợt (`3km -> 7km -> 10km`): nhảy thẳng qua đợt `0` KTV không cần chờ timeout, lọc bỏ KTV đang có đơn tại nhà (`Type = 1`) hôm nay ở trạng thái `"Nhân viên kiểm tra"` / `"Đang sửa"`, bắn đồng thời và khóa nguyên tử CAS + Mutex KTV khi bấm `ACCEPT`; chuyển đơn về cơ sở (`KEPT_AT_BRANCH`) nếu hết 3 đợt không ai nhận.
- **Bên ngoài phạm vi hệ thống (`Out-of-Scope` — Đã có sẵn hoặc không cần thiết, KHÔNG làm):**
  - Không làm lại Đăng nhập & Phân quyền gốc (dùng thẳng `UserToken` và `Permission` trên DB `group24h`).
  - Không làm lại gửi GPS nhân viên hay bản đồ `/employee-monitoring`.
  - Không làm màn hình *"Theo dõi trạng thái chia đơn"* hay *"Cấu hình tham số trên UI"* (kết quả chia đơn/hủy đơn đã ghi trực tiếp vào `Schedule.HistoryAction`; mọi ngưỡng bán kính, thời gian chờ, khung giờ làm việc đọc từ `.env`).

---

### Câu 2: Hiện tại quy trình đang làm như thế nào? *(As-Is Process trên `suachualaptop24h` & `24hgroup_noibo`)*

1. **Tạo đơn từ 3 nguồn vào bảng `Schedule` với `ID_Employee: []`:**
   - Khách đặt từ Website (`/Order-New-Schedule-Website`) hoặc App (`OrderSchedule`): tạo ngay bản ghi sửa tại nhà (`Type = 1`) có `Status = "Đặt lịch thành công"`, `DateScheduled`, `PositionUser`, `ID_Branch` và `ID_Employee: []`.
   - CSKH nhập từ Hotline/Zalo/FB/Caresoft (`ver3/CustomerCare`): tạo phiếu `"Chờ xác nhận"`, sau khi gọi chốt khách mới chuyển sang `Status = "Đặt lịch thành công"`.
2. **Đơn nằm chờ thụ động tại Cơ sở & Thiếu lọc KTV rảnh theo ca/vị trí:** Bảng `Employee` gộp chung toàn bộ nhân sự toàn công ty, chưa tự lọc ai đang bận đơn tại nhà trong ngày và chưa tự động gom đơn đặt ngoài giờ (`19:00 -> 08:00`) cho đầu ca sáng.
3. **Gán tay 1 chiều:** Quản lý cơ sở phải tự liên hệ từng KTV rồi gán thủ công (`ID_Employee` object 5 trường `{ Id, Name, Phone, Image, WorkPlace }`, đổi `Status` sang `"Nhân viên kiểm tra"`).

---

### Câu 3: Vấn đề (Nỗi đau) hiện tại là gì? *(Pain Points ➔ System Objectives)*

| Vấn đề hiện tại | Hệ quả | Mục tiêu hệ thống tương ứng |
|---|---|---|
| **1. Bảng `Employee` gộp chung mọi nhân sự, không tách động ai được đi sửa tại nhà & ai đang bật trực** | Không phân biệt được nhóm chuyên đi tại nhà, nhóm thi thoảng đi hỗ trợ và nhóm ngồi cố định ở cơ sở. | **`OBJ-01` — Thiết lập động danh sách KTV nhận đơn (`EmployeesAvailability`):** Admin thêm/xóa nhân viên thuộc đội đi tại nhà và bật/tắt hộ `is_available`; KTV trong bảng tự bật/tắt linh hoạt. |
| **2. Chia đơn thủ công chậm, bắn tuần tự từng người mất nhiều thời gian chờ, chưa chặn KTV đang bận đơn và thiếu luồng bắn lại khi KTV hủy** | Bắn lần lượt từng người khiến đơn trễ lâu; KTV đang kiểm tra/sửa máy vẫn bị bắn thêm đơn; khách đặt ban đêm nổ thông báo ngoài giờ làm việc. | **`OBJ-02` — Điều phối đồng thời 3 đợt (`3/7/10km`) theo `DateScheduled` & Ca `08h-19h`, chống xung đột & hỗ trợ hủy bắn lại:** Gom đơn ngoài giờ bắn lúc `08:00`, chỉ bắn đơn sắp tới hẹn `<= 60p`, loại KTV đang bận đơn tại nhà trong ngày, bắn đồng thời trong từng đợt với hạn `OFFER_TIMEOUT_MS` từ `.env`, khóa nguyên tử người nhận đầu tiên và cho phép hủy khi đang `"Nhân viên kiểm tra"` để bắn lại. |

---

### Câu 4: Ai là người tham gia sử dụng? *(Target Users thô)*

| Nhóm đối tượng (thô) | Căn cứ trong thực tế 24h | Nhu cầu chính |
|---|---|---|
| **1. Kỹ thuật viên nội bộ (`ACT`)** | Nhân viên kỹ thuật thuộc danh sách đi sửa tại nhà dùng App/Web nội bộ 24h. | Tự bật/tắt trạng thái nhận đơn (`is_available`), bấm **Nhận đơn / Bỏ qua** trên popup đếm ngược (`OFFER_TIMEOUT_MS`), và **Hủy nhận đơn** (khi đang `"Nhân viên kiểm tra"`) nếu gặp sự cố để hệ thống bắn lại. |
| **2. Quản trị viên (`ACT`)** | Nhân sự quản lý được phân quyền trên Web nội bộ `24hgroup_noibo`. | **Thiết lập động danh sách nhân viên nhận đơn** (thêm/xóa khỏi `EmployeesAvailability` & điều chỉnh `is_available`). |
| **3. Hệ thống 24h (`EXT`)** | Hệ thống `suachualaptop24h` & `24hgroup_noibo` hiện hữu. | Cung cấp dữ liệu `Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`, `UserToken`, `Permission` và tiếp nhận kết quả gán KTV hoặc đơn trả về cơ sở. |
| **4. Dịch vụ Bản đồ & Thông báo đẩy (`EXT`)** | Dịch vụ Geocoding (Nominatim/Photon) & Firebase FCM / WebPush / Socket.IO. | Đổi địa chỉ chữ `PositionUser` ra tọa độ `(lat, lng)` và bắn thông báo đồng thời + tín hiệu đóng popup tức thì tới các thiết bị của KTV. |

---

### Câu 5: Kết quả mong muốn là gì? *(Acceptance Criteria)*

| Mục tiêu hệ thống | Tiêu chí đạt cụ thể (kiểm chứng được) |
|---|---|
| **`OBJ-01` — Setup động danh sách nhân viên nhận đơn** | • Quản trị viên thêm/xóa nhân viên từ bảng `Employee` vào `EmployeesAvailability` và bật/tắt `is_available` cho từng người.<br>• Chỉ KTV có mặt trong `EmployeesAvailability` mới tự bật/tắt được `is_available`. |
| **`OBJ-02` — Điều phối đồng thời 3 đợt theo GPS & khung giờ, chống xung đột và hủy bắn lại** | • **Đúng giờ làm việc & giờ hẹn:** Chỉ bắn trong khung `08:00 - 19:00` (giờ VN) với đơn `Type = 1`, `Status = "Đặt lịch thành công"`, `ID_Employee: []` có `DateScheduled` trong `[19:00 hôm qua .. min(now + DISPATCH_LEAD_TIME_MINUTES, 19:00 hôm nay))`; đơn ngoài giờ `19:00 -> 08:00` tự động gom bắn lúc `08:00` sáng.<br>• **Bắn đồng thời 3 đợt `3km -> 7km -> 10km`:** Đợt nào `0` KTV đủ điều kiện thì nhảy ngay sang đợt kế tiếp không chờ; đợt có KTV thì bắn đồng thời cho tất cả với thời gian đếm ngược lấy từ `OFFER_TIMEOUT_MS` trong `.env`; hết 3 đợt không ai nhận thì chuyển `KEPT_AT_BRANCH` (đơn về cơ sở).<br>• **Chặn KTV đang bận:** KTV có đơn sửa tại nhà (`Type = 1`) với `DateScheduled` hôm nay đang ở `"Nhân viên kiểm tra"` hoặc `"Đang sửa"` không bị bắn đơn và không được nhận thêm đơn.<br>• **Chống xung đột tuyệt đối:** Nhiều KTV cùng bấm `ACCEPT` 1 đơn -> chỉ 1 người thắng, các KTV còn lại nhận `409 ORDER_ALREADY_TAKEN` và tự đóng popup (`TAKEN_BY_OTHER`); 1 KTV bấm 2 đơn cùng lúc -> chỉ trúng 1 đơn, đơn kia bị chặn `409 TECHNICIAN_BUSY`.<br>• **Hủy đơn bắn lại:** Chỉ KTV đang phụ trách đơn `"Nhân viên kiểm tra"` mới được hủy; hủy trong ca `08:00 - 19:00` thì bắn lại ngay (loại trừ KTV vừa hủy), hủy ngoài giờ `>= 19:00` thì đợi `08:00` sáng hôm sau tự bắn lại. |

---

## 3. Bảng Các Quyết định Nghiệp vụ & Kiến trúc Đã Chốt

| Mã | Hạng mục Quyết định | Nội dung Đã Chốt & Trạng thái |
|:---:|---|---|
| **`DEC-01`** | **Xét thuần `DateScheduled` & Ca làm việc KTV (`08:00 - 19:00` VN)** | **`[Đã xác nhận]`** Độc lập hoàn toàn với `createdAt`. Chỉ bắn đơn trong ca `DISPATCH_WORK_START_HOUR=8` đến `DISPATCH_WORK_END_HOUR=19` khi `DateScheduled <= now + DISPATCH_LEAD_TIME_MINUTES` (`60` phút) và `< 19:00` hôm nay; toàn bộ đơn hẹn ngoài giờ `[19:00 hôm qua .. 08:00 hôm nay]` được gom bắn lúc `08:00` sáng. |
| **`DEC-02`** | **Setup động danh sách KTV (`EmployeesAvailability`)** | **`[Đã xác nhận]`** Có mặt trong bảng `EmployeesAvailability` = thuộc đội đi sửa tại nhà; KTV tự bật/tắt `is_available` hoặc Admin bật/tắt hộ. |
| **`DEC-03`** | **Tối giản tuyệt đối UI & Database (Chỉ 2 Collection mới)** | **`[Đã xác nhận]`** Chỉ tạo đúng **2 Collection mới** trên DB `suachualaptop24h`: `EmployeesAvailability` và `DispatchSession`. Mọi tham số (`DISPATCH_RADIUS_TIERS_KM`, `OFFER_TIMEOUT_MS`, `GPS_ONLINE_MINUTES`, `DISPATCH_LEAD_TIME_MINUTES`, `DISPATCH_WORK_START_HOUR`, `DISPATCH_WORK_END_HOUR`) đọc động từ `.env`. |
| **`DEC-04`** | **Bắn đồng thời 3 đợt (`3/7/10km`) & Khóa nguyên tử chống xung đột trên MongoDB Standalone** | **`[Đã xác nhận]`** Bắn đồng thời tới mảng `current_offer_employee_ids` theo 3 đợt bán kính `3km -> 7km -> 10km` (đợt trống nhảy ngay không chờ). Dùng **Compare-And-Swap (`findOneAndUpdate`)** trên `DispatchSession` kết hợp **Mutex ngắn hạn (`claiming_schedule_id` / `claiming_until`)** trên `EmployeesAvailability` và kiểm tra đơn bận `Type = 1` trong ngày (`"Nhân viên kiểm tra"`, `"Đang sửa"`) để chống xung đột 100% không cần Replica Set Transaction. |
| **`DEC-05`** | **Cho phép KTV hủy đơn `"Nhân viên kiểm tra"` & Tự động bắn lại** | **`[Đã xác nhận]`** KTV phụ trách được hủy khi đơn còn ở `"Nhân viên kiểm tra"`: trả `Schedule` về `"Đặt lịch thành công"`, ghi `canceled_employee_ids` chống bắn ngược lại người hủy, bắn lại ngay nếu trong ca `08:00 - 19:00` hoặc hoãn sang `08:00` sáng hôm sau nếu ngoài giờ. |
| **`DEC-06`** | **Kế thừa `UserToken`, `Permission` & Hạ tầng Push 24h** | **`[Đã xác nhận]`** Xác thực qua `UserToken`, phân quyền Admin qua `Permission` trên DB `group24h`; đẩy thông báo đồng thời qua `Socket.IO` (`/schedule-dispatches/socket.io`), `Firebase FCM` và `WebPush`. |
