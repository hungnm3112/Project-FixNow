# BƯỚC 4: SƠ ĐỒ PHÂN RÃ CHỨC NĂNG (FDD 3 CẤP) & MA TRẬN RBAC

> **Đầu vào:**
> - [Bước 1 — Khảo sát & Hiểu bài toán (`md/analysis/1-problem-survey.md`)](./1-problem-survey.md)
> - [Bước 2 — Truy vết & Bóc tách Tác nhân (`md/analysis/2-actor-identification.md`)](./2-actor-identification.md)
> - [Bước 3 — Sơ đồ Ngữ cảnh DFD Level 0 (`md/analysis/3-dfd-context-diagram.md`)](./3-dfd-context-diagram.md)
>
> **Chuẩn áp dụng:** [4_fdd_and_rbac_standard.md](../../.agents/rules/2-analysis/4_fdd_and_rbac_standard.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Phân rã hộp đen hệ thống theo Miền nghiệp vụ & Phân tách trách nhiệm (`SoD`) thành cây chức năng tối giản **2 Phân hệ — 6 Chức năng Cấp 2 (`FDD-01` .. `FDD-06`)**, ánh xạ sang đúng **2 Collection mới** tại **Bước 5 (Database Design)**.

---

## 1. Nguyên tắc MECE, Phân tách Trách nhiệm (SoD) & Công thức Bảo toàn

1. **Chia nhánh theo 2 Miền nghiệp vụ cốt lõi (Core Entity) & Tách bạch SoD:**
   - **Phân hệ 1 — Quản lý danh sách nhân viên nhận đơn (`EmployeesAvailability`):** Tách rõ quyền **Quản trị danh sách nguồn (`FDD-01` — Admin thêm/xóa KTV thuộc đội đi sửa tại nhà & bật/tắt hộ `is_available`)** và quyền **Vận hành cá nhân (`FDD-02` — KTV thuộc danh sách tự bật/tắt `is_available`)**.
   - **Phân hệ 2 — Quản lý điều phối và nhận đơn tại nhà (`DispatchSession` + `Schedule`):** Tiếp nhận đơn đủ điều kiện theo `DateScheduled` & khung giờ làm việc `08:00 - 19:00` (`FDD-03`), quét lọc KTV rảnh và bắn đồng thời theo 3 đợt mở rộng bán kính `3km -> 7km -> 10km` (`FDD-04`), xử lý phản hồi Nhận/Bỏ qua chống xung đột nguyên tử (`FDD-05`), và cho phép KTV hủy đơn `"Nhân viên kiểm tra"` để bắn lại (`FDD-06`).
2. **Loại bỏ 100% tính năng dư thừa / trùng lặp:**
   - Không làm lại Đăng nhập & Phân quyền (`UserToken` & `Permission` trên DB `group24h`); không làm màn hình Theo dõi chia đơn riêng (lịch sử đã ghi trong `Schedule.HistoryAction`); mọi tham số thời gian & bán kính đọc từ `.env`.
3. **Tuân thủ 100% cú pháp `Động từ + Danh từ`** ở mọi cấp và **Kiểm chứng Công thức Bảo toàn Chức năng Cấp 2:**
   > **Tổng Chức năng Cấp 2 = Tổng Hành động Actor (Bước 3) − Số Hành động nhúng + Số Tác vụ tự động (Bước 2)**
   > **`6 = 8 − 3 + 1`** *(Khớp chính xác 100% từ `FDD-01` đến `FDD-06`)*.

---

## 2. Sơ đồ Cây Phân rã Chức năng FDD 4 Tầng (`Cấp 0 ➔ Cấp 1 ➔ Cấp 2 ➔ Cấp 3 IPO`)

```mermaid
%%{init: {
  'theme': 'dark',
  'themeVariables': { 'fontSize': '14px' },
  'flowchart': {
    'rankSpacing': 35,
    'nodeSpacing': 14,
    'padding': 12
  }
}}%%
flowchart LR
    %% Cấp 0: Root Node
    ROOT["<b>[0] HỆ THỐNG ĐIỀU PHỐI ĐƠN FIXNOW</b>"]

    %% Cấp 1: 2 Phân hệ cốt lõi theo Miền nghiệp vụ
    M1["<b>PHÂN HỆ 1</b><br/>Quản lý danh sách nhân viên nhận đơn"]
    M2["<b>PHÂN HỆ 2</b><br/>Quản lý điều phối và nhận đơn tại nhà"]

    ROOT --> M1 & M2

    %% Phân hệ 1: Cấp 2 & Cấp 3 (IPO)
    F01["<b>FDD-01</b><br/>Thiết lập danh sách nhân viên nhận đơn"]
    F02["<b>FDD-02</b><br/>Bật tắt trạng thái trực nhận đơn"]
    M1 --> F01 & F02

    F01 --> IPO01["• <b>Input:</b> Tìm nhân sự Employee, thêm/xóa KTV hoặc bật/tắt hộ is_available<br/>• <b>Process:</b> Kiểm tra quyền Permission & kiểm tra tồn tại Employee<br/>• <b>Output:</b> Cập nhật bảng EmployeesAvailability & trả danh sách"]
    F02 --> IPO02["• <b>Input:</b> Gạt công tắc bật hoặc tắt nhận đơn (is_available)<br/>• <b>Process:</b> Xác thực UserToken & kiểm tra KTV có trong EmployeesAvailability<br/>• <b>Output:</b> Cập nhật is_available hoặc chặn 403 nếu ngoài danh sách"]

    %% Phân hệ 2: Cấp 2 & Cấp 3 (IPO)
    F03["<b>FDD-03</b><br/>Tiếp nhận đơn tại nhà hợp lệ"]
    F04["<b>FDD-04</b><br/>Điều phối bắn đơn đồng thời 3 đợt"]
    F05["<b>FDD-05</b><br/>Phản hồi thông báo nhận đơn"]
    F06["<b>FDD-06</b><br/>Hủy nhận đơn và bắn lại"]
    M2 --> F03 & F04 & F05 & F06

    F03 --> IPO03["• <b>Input:</b> Quét hoặc nhận schedule_id trong ca 08:00-19:00 (gồm gom đơn 19h-08h)<br/>• <b>Process:</b> Kiểm tra Type=1, Đặt lịch thành công, DateScheduled <= +60p & Geocoding<br/>• <b>Output:</b> Tạo phiên DispatchSession & kích hoạt FDD-04 (hoặc giữ tại cơ sở)"]
    F04 --> IPO04["• <b>Input:</b> Đọc tọa độ khách, đợt bán kính (3/7/10km), KTV rảnh & GPS còn hạn<br/>• <b>Process:</b> Loại KTV bận đơn Type=1 hôm nay; đợt 0 KTV nhảy ngay sang đợt kế<br/>• <b>Output:</b> Bắn đồng thời theo OFFER_TIMEOUT_MS; hết 3 đợt đưa về cơ sở"]
    F05 --> IPO05["• <b>Input:</b> KTV bấm ACCEPT hoặc REJECT trong hạn OFFER_TIMEOUT_MS<br/>• <b>Process:</b> Khóa Mutex KTV + CAS DispatchSession chống xung đột nhiều người nhận<br/>• <b>Output:</b> Gán KTV vào Schedule, tắt popup các KTV còn lại hoặc chuyển đợt sớm"]
    F06 --> IPO06["• <b>Input:</b> KTV đang phụ trách gửi yêu cầu hủy nhận đơn kèm lý do<br/>• <b>Process:</b> Kiểm tra đúng KTV phụ trách & đơn đang ở Nhân viên kiểm tra<br/>• <b>Output:</b> Trả Schedule về Đặt lịch thành công, lưu canceled_employee_ids & bắn lại"]

    classDef rootNode fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#ffffff,width:220px
    classDef moduleNode fill:#312e81,stroke:#6366f1,stroke-width:1.5px,color:#ffffff,width:260px
    classDef funcNode fill:#1f2937,stroke:#10b981,stroke-width:1.5px,color:#f4f4f5,width:250px
    classDef ipoNode fill:#27272a,stroke:#52525b,stroke-width:1px,color:#e4e4e7,text-align:left,white-space:nowrap

    class ROOT rootNode
    class M1,M2 moduleNode
    class F01,F02,F03,F04,F05,F06 funcNode
    class IPO01,IPO02,IPO03,IPO04,IPO05,IPO06 ipoNode
```

---

## 3. Đặc tả Chi tiết Tác vụ Cấp 3 theo Nhịp IPO (`FDD-01` ➔ `FDD-06`)

| Mã FDD | Tên Chức năng Cấp 2 | Nhịp 1 — Input *(Tiếp nhận đầu vào)* | Nhịp 2 — Process *(Ràng buộc & Xử lý lõi)* | Nhịp 3 — Output *(Lưu trữ & Phát sinh kết quả)* |
|:---:|---|---|---|---|
| **`FDD-01`** | **Thiết lập danh sách nhân viên nhận đơn** | Nhận bộ lọc tra cứu nhân sự (`keyword`, `branch_id`, `group_user_id`) hoặc thao tác từ Quản trị viên: thêm vào danh sách (`employee_id`, `is_available`), bật/tắt `is_available`, hoặc xóa khỏi danh sách (`DELETE`). | Kiểm tra quyền Admin qua bảng `Permission` (`group24h`) và kiểm tra nhân viên tồn tại trong bảng `Employee` (kèm đọc `Branch`, `GroupUser`, `EmployeeLatestLocation`). | Thêm/cập nhật `is_available` hoặc xóa bản ghi khỏi `EmployeesAvailability`; trả về danh sách nhân viên nhận đơn kèm trạng thái trực + tín hiệu GPS hiện tại. |
| **`FDD-02`** | **Bật tắt trạng thái trực nhận đơn** | Nhận trạng thái công tắc (`is_available: true / false`) từ KTV trên App/Web nội bộ (xác thực qua `UserToken`). | Xác định `employee_id` từ `UserToken` và tìm bản ghi trong `EmployeesAvailability`; nếu không có trong danh sách ➔ chặn `403 Forbidden`. | Cập nhật `is_available` vào `EmployeesAvailability`; trả trạng thái trực mới cho KTV. |
| **`FDD-03`** | **Tiếp nhận đơn tại nhà hợp lệ** | Nhận `schedule_id` qua API hoặc tự động từ `SchedulePoller` trong khung giờ làm việc `08:00 - 19:00` VN (bao gồm quét mở ca `08:00` sáng). | 1. Kiểm tra `Schedule`: `Type == 1`, `Status == "Đặt lịch thành công"`, `ID_Employee` rỗng, chưa có `DispatchSession`, đang trong ca `[DISPATCH_WORK_START_HOUR .. DISPATCH_WORK_END_HOUR)` và `DateScheduled` thuộc `[19:00 hôm qua .. min(now + DISPATCH_LEAD_TIME_MINUTES, 19:00 hôm nay))` (không phụ thuộc `createdAt`).<br>2. Đọc `PositionUser` / `User.Address` và gọi **Geocoding** để lấy `customer_location` (`[lng, lat]`). | 1. Tạo `DispatchSession` (`dispatch_status: 'SEARCHING'`, `current_round: 0`) nếu có tọa độ.<br>2. Nếu không phân giải được tọa độ ➔ lưu `dispatch_status: 'KEPT_AT_BRANCH'`, `$push` ghi chú vào `Schedule.HistoryAction` và giữ đơn tại cơ sở. |
| **`FDD-04`** | **Điều phối bắn đơn đồng thời 3 đợt** *(Tự động `AUTO-01`)* | Đọc `DispatchSession`, cấu hình `.env` (`DISPATCH_RADIUS_TIERS_KM = 3,7,10`, `OFFER_TIMEOUT_MS`, `GPS_ONLINE_MINUTES`), `EmployeesAvailability`, `EmployeeLatestLocation` và `Schedule`. | 1. Lọc KTV có `is_available = true`, chưa nằm trong `tried_employee_ids` / `canceled_employee_ids`, GPS `last_updated <= GPS_ONLINE_MINUTES`, và **không đứng tên đơn `Type = 1` nào có `DateScheduled` hôm nay đang ở trạng thái `"Nhân viên kiểm tra"` hoặc `"Đang sửa"`**.<br>2. Duyệt 3 đợt bán kính **`3km -> 7km -> 10km`**: nếu đợt hiện tại có `0` KTV đủ điều kiện ➔ **nhảy thẳng ngay lập tức** sang đợt kế tiếp không cần chờ.<br>3. Khi đợt có `>= 1` KTV: ghi `current_round`, `current_radius_km`, `current_offer_employee_ids`, `current_expired_at = now + OFFER_TIMEOUT_MS`, cộng dồn `tried_employee_ids` và đặt Timer `OFFER_TIMEOUT_MS`. | 1. Bắn thông báo **đồng thời** qua `Socket.IO` + `Firebase FCM` + `WebPush` cho toàn bộ KTV trong `current_offer_employee_ids`.<br>2. Khi hết `OFFER_TIMEOUT_MS` mà chưa ai nhận ➔ đóng popup đợt cũ, tự chuyển sang đợt bán kính lớn hơn.<br>3. Nếu hết cả 3 đợt không ai nhận ➔ chuyển `KEPT_AT_BRANCH` và ghi `Schedule.HistoryAction` (đơn về cơ sở). |
| **`FDD-05`** | **Phản hồi thông báo nhận đơn** | Nhận thao tác của KTV: `schedule_id` và `decision` (`ACCEPT` hoặc `REJECT`). | 1. Kiểm tra KTV nằm trong `current_offer_employee_ids` (chưa `REJECT`) và còn hạn `current_expired_at`.<br>2. **Nếu `REJECT`:** Thêm vào `rejected_employee_ids`, đóng popup trên các thiết bị của KTV đó; nếu **100% KTV trong đợt đều đã `REJECT`** ➔ hủy Timer và nhảy sớm sang đợt bán kính tiếp theo.<br>3. **Nếu `ACCEPT` (Chống xung đột 3 lớp):**<br>  - *Lớp 1:* Chiếm khóa Mutex ngắn hạn trên `EmployeesAvailability` (`claiming_schedule_id`, `claiming_until`) + kiểm tra lại không bận đơn `Type = 1` hôm nay.<br>  - *Lớp 2:* Khóa nguyên tử CAS `DispatchSession` (`SEARCHING -> ASSIGNED_EMPLOYEE`); người đến sau nhận `409 ORDER_ALREADY_TAKEN`.<br>  - *Lớp 3:* Cập nhật nguyên tử `Schedule` (`Status = "Đặt lịch thành công"`, `ID_Employee: []`). | • **Người thắng `ACCEPT`:** Ghi KTV vào `Schedule.ID_Employee`, đổi `Status = "Nhân viên kiểm tra"`, ghi `HistoryAction`, đồng bộ `CountSchedule`, phát Socket `TAKEN_BY_OTHER` tắt popup toàn bộ KTV còn lại trong đợt, và rút người thắng khỏi các phiên `SEARCHING` khác.<br>• **Người đến trễ / đang bận:** Nhận lỗi `409` rõ ràng và tự đóng popup. |
| **`FDD-06`** | **Hủy nhận đơn và bắn lại** | Nhận yêu cầu hủy nhận đơn từ KTV (`schedule_id`, `reason`). | 1. Kiểm tra đơn `Schedule` là `Type == 1`, đang đứng tên đúng `employee_id` trong `ID_Employee`, và **`Status == "Nhân viên kiểm tra"`** (chặn `409 CANNOT_CANCEL_IN_CURRENT_STATUS` nếu đã sang `"Đang sửa"` hoặc trạng thái khác).<br>2. Hoàn trả nguyên tử `Schedule` về `Status = "Đặt lịch thành công"`, `ID_Employee: []`, ghi `HistoryAction` và đồng bộ lại `CountSchedule`.<br>3. Đưa `employee_id` vào `DispatchSession.canceled_employee_ids` (không bắn ngược cho người vừa hủy) và reset `current_round = 0`, `tried_employee_ids = []`. | • Nếu đang **trong giờ làm việc (`08:00 - 19:00` VN)**: Kích hoạt bắn lại ngay từ Đợt 1 (`3km -> 7km -> 10km`).<br>• Nếu đã **ngoài giờ làm việc (`>= 19:00` hoặc `< 08:00` VN)**: Hoãn bắn ban đêm (`DEFERRED_NEXT_SHIFT`), tự động bắn lại lúc `08:00` sáng ca tiếp theo. |

---

## 4. Ma trận Truy vết RBAC & Phân tách Trách nhiệm (SoD)

### 4.1. Cơ chế Xác thực (`UserToken`) & Phân quyền Kế thừa (`Permission`)
- **Xác thực phiên (`Auth Guard`):** Đọc trực tiếp `token` từ Header/Cookie đối chiếu với bảng **`UserToken`** (`status = 'active'`) trên DB **`group24h`** để lấy `employee_id`, sau đó lấy `ID_GroupUser` từ bảng `Employee`.
- **Phân quyền & Tách bạch trách nhiệm (`SoD`):**
  - **`admin` (Quản trị viên):** Kiểm tra `ID_GroupUser` qua bảng **`Permission`** trên DB `group24h`, quản trị danh sách nhân viên nhận đơn (`FDD-01`).
  - **`technician` (Kỹ thuật viên nội bộ):** Tự bật/tắt `is_available` cá nhân (`FDD-02`), phản hồi Nhận/Bỏ qua trên đợt đơn được bắn cho mình (`FDD-05`), và hủy đơn tại nhà do chính mình đang phụ trách ở trạng thái `"Nhân viên kiểm tra"` (`FDD-06`).
  - **`system_24h` (Tích hợp nội bộ / Poller):** Khởi tạo phiên và kích hoạt chu kỳ điều phối (`FDD-03`, `FDD-04`).

### 4.2. Bảng Ma trận Truy vết Chức năng ➔ Database ➔ Phân quyền RBAC

| STT | Mã FDD | Tên chức năng Cấp 2 | Nguồn Hành động / Tác vụ (Bước 2 & 3) | Bảng DB ánh xạ (Bước 5) | Quyền theo từng Role (`technician` \| `admin` \| `system_24h`) |
|:---:|:---:|---|---|---|---|
| **1** | **`FDD-01`** | Thiết lập danh sách nhân viên nhận đơn | `[Quản trị viên - 01]` | `EmployeesAvailability` + *Read:* `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` | • `admin`: Quản trị toàn bộ danh sách *(All Scope)*<br>• `technician`: Không |
| **2** | **`FDD-02`** | Bật tắt trạng thái trực nhận đơn | `[Kỹ thuật viên - 01]` | `EmployeesAvailability` + *Read:* `UserToken`, `Employee` | • `technician`: `toggle_self` *(Own Scope, khi có trong `EmployeesAvailability`)* |
| **3** | **`FDD-03`** | Tiếp nhận đơn tại nhà hợp lệ | `[Hệ thống 24h - 01]`, `[Dịch vụ Bản đồ/Push - 01]` | `DispatchSession` + *Read/Update:* `Schedule` | • `system_24h` / `admin`: Khởi tạo phiên điều phối |
| **4** | **`FDD-04`** | Điều phối bắn đơn đồng thời 3 đợt | `AUTO-01`, `[Dịch vụ Bản đồ/Push - 02]`, `[Hệ thống 24h - 02]` | `DispatchSession`, `EmployeesAvailability` + *24h DB:* `EmployeeLatestLocation`, `Employee`, `Schedule` | *Tiến trình tự động chạy ngầm (`SchedulePoller` / `DispatchService`)* |
| **5** | **`FDD-05`** | Phản hồi thông báo nhận đơn | `[Kỹ thuật viên - 02]` | `DispatchSession`, `EmployeesAvailability` + *Read:* `Employee`, `GroupUser` + *Update:* `Schedule`, `CountSchedule` | • `technician`: `submit_decision` *(Own Scope — có mặt trong `current_offer_employee_ids`)* |
| **6** | **`FDD-06`** | Hủy nhận đơn và bắn lại | `[Kỹ thuật viên - 03]` | `DispatchSession` + *Update:* `Schedule`, `CountSchedule` | • `technician`: `cancel_accepted_schedule` *(Own Scope — đang đứng tên đơn `"Nhân viên kiểm tra"`)* |

---

> **Đầu ra chuyển tiếp sang Bước 5:** Toàn bộ 6 chức năng Cấp 2 vẫn chỉ sử dụng đúng **2 Collection mới siêu gọn** (`EmployeesAvailability` và `DispatchSession`) đặt trên DB `suachualaptop24h`, đặc tả chi tiết tại [5-database-design.md](./db/5-database-design.md).
