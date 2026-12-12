# BƯỚC 3: THIẾT KẾ SƠ ĐỒ NGỮ CẢNH (DFD LEVEL 0)

> **Đầu vào:** [Bước 2 — Truy vết & Bóc tách Tác nhân (`md/analysis/2-actor-identification.md`)](./2-actor-identification.md)
> **Chuẩn áp dụng:** [3_dfd_level_0_standard.md](../../.agents/rules/2-analysis/3_dfd_level_0_standard.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Mô hình hóa hệ thống theo nguyên tắc Hộp đen Yourdon–DeMarco (`Process 0`) với đúng **4 Actor** từ Bảng 1 của Bước 2 và lập **Bảng Đặc tả 5 Cột (8 Hành động)** làm đầu vào cho **Bước 4 (FDD & RBAC)** và **Bước 5 (Database)**.

---

## 1. Nguyên tắc Hộp đen (Yourdon–DeMarco) & Quy ước Biểu diễn

1. **Hộp đen duy nhất (`Process 0`):** Toàn bộ tính năng thiết lập động danh sách nhân viên nhận đơn, quét/tiếp nhận `schedule_id` theo `DateScheduled` & khung giờ làm việc `08:00 - 19:00` ➔ Geocoding địa chỉ khách ➔ Bắn thông báo đồng thời 3 đợt (`3km -> 7km -> 10km`) theo hạn `OFFER_TIMEOUT_MS` ➔ Chốt nguyên tử chống xung đột hoặc Hủy nhận đơn để bắn lại được biểu diễn bằng 1 khối tròn trung tâm **`Hệ Thống Điều Phối Đơn FixNow (Process 0)`**.
2. **Đúng 4 Actor từ Bảng 1 của Bước 2:**
   - **2 Actor Con người:** `ACT-01 (Kỹ thuật viên nội bộ)`, `ACT-02 (Quản trị viên)` *(dùng trực tiếp `UserToken` & `Permission` sẵn có của `24hgroup_noibo`)*.
   - **2 Actor Hệ thống ngoài:** `EXT-01 (Hệ thống 24h)`, `EXT-02 (Dịch vụ Bản đồ & Thông báo đẩy)`.
   - **Loại trừ:** Tác vụ chạy ngầm `AUTO-01` nằm bên trong hộp đen nên **không vẽ trên sơ đồ DFD Level 0** (đưa vào cây FDD ở Bước 4).
3. **Quy ước luồng dữ liệu:**
   - **Mũi tên màu xanh lá (`#10b981`):** Luồng vào hệ thống (**Input** — Actor ➔ Hệ thống).
   - **Mũi tên màu cam (`#f97316`):** Luồng ra khỏi hệ thống (**Output** — Hệ thống ➔ Actor).

---

## 2. Sơ đồ Ngữ cảnh DFD Level 0

```mermaid
%%{init: {
  'theme': 'dark',
  'themeVariables': { 'fontSize': '13px' },
  'flowchart': {
    'nodeSpacing': 36,
    'rankSpacing': 100,
    'padding': 16
  }
}}%%
flowchart LR
    A1["<b>ACT-01: Kỹ thuật viên nội bộ</b>"]
    E1["<b>EXT-01: Hệ thống 24h<br/>(Schedule & GPS DB)</b>"]

    SYS(("<b>Hệ Thống Điều Phối Đơn FixNow</b><br/>Process 0"))

    A2["<b>ACT-02: Quản trị viên</b>"]
    E2["<b>EXT-02: Dịch vụ Bản đồ<br/>& Thông báo đẩy</b>"]

    %% Left Actors <-> SYS (Input first, Output second)
    A1 -->|"Bật/tắt trực, Nhận/Bỏ qua<br/>& Hủy đơn đã nhận"| SYS
    SYS -->|"Popup đơn đồng thời, Lệnh đóng<br/>popup & Trạng thái trực"| A1

    E1 -->|"Mã schedule_id &<br/>DB Schedule, Employee, GPS"| SYS
    SYS -->|"Cập nhật Schedule / Hoàn trả đơn<br/>hoặc giữ ID_Branch"| E1

    %% SYS <-> Right Actors (Output first, Input second)
    SYS -->|"Danh sách KTV nhận đơn<br/>& Trạng thái GPS"| A2
    A2 -->|"Setup thêm/gỡ KTV &<br/>Bật/tắt hộ trực"| SYS

    SYS -->|"Địa chỉ khách &<br/>Lệnh FCM/WebPush/Socket"| E2
    E2 -->|"Tọa độ GPS &<br/>Trạng thái gửi"| SYS

    style SYS fill:#4338ca,stroke:#818cf8,stroke-width:2px,color:#ffffff

    %% Màu mũi tên Input (Xanh lá)
    linkStyle 0,2,5,7 stroke:#10b981,stroke-width:2px,color:#10b981
    %% Màu mũi tên Output (Cam)
    linkStyle 1,3,4,6 stroke:#f97316,stroke-width:2px,color:#f97316
```

---

## 3. Bảng Đặc tả Actor - Hành động 5 Cột (8 Hành động)

| Actor | Mã | Hành động | Dữ liệu Input (Actor gửi vào) | Dữ liệu Output (Actor nhận lại) |
|---|---|---|---|---|
| **ACT-01: Kỹ thuật viên nội bộ** | `[Kỹ thuật viên - 01]` | Tự bật/tắt trạng thái trực nhận đơn tại nhà | Trạng thái công tắc (`is_available: true / false`) kèm `token` phiên đăng nhập sẵn có. | Xác nhận lưu trạng thái nhận đơn của KTV (hoặc báo `403` nếu không nằm trong `EmployeesAvailability`). |
| **ACT-01: Kỹ thuật viên nội bộ** | `[Kỹ thuật viên - 02]` | Phản hồi thông báo nhận đơn trong hạn `OFFER_TIMEOUT_MS` | Mã đơn (`schedule_id`), quyết định (`ACCEPT` / `REJECT`). | Nếu `ACCEPT` thắng khóa nguyên tử đầu tiên ➔ gán KTV vào `Schedule.ID_Employee`, chuyển `Status = "Nhân viên kiểm tra"`, đóng popup toàn bộ KTV còn lại trong đợt; nếu người khác vừa nhận trước ➔ báo `409 ORDER_ALREADY_TAKEN`; nếu đang bận đơn tại nhà hôm nay ➔ báo `409 TECHNICIAN_BUSY`. |
| **ACT-01: Kỹ thuật viên nội bộ** | `[Kỹ thuật viên - 03]` | Hủy đơn sửa tại nhà đã nhận để bắn lại | Mã đơn (`schedule_id`), lý do hủy (`reason`) kèm `token` của KTV đang đứng tên đơn. | Nếu đơn đang ở `"Nhân viên kiểm tra"` ➔ trả `Schedule` về `"Đặt lịch thành công"` (`ID_Employee: []`), thêm KTV vào `canceled_employee_ids` và bắn lại ngay (hoặc hẹn `08:00` sáng hôm sau nếu ngoài giờ `19:00`). |
| **ACT-02: Quản trị viên** | `[Quản trị viên - 01]` | Thiết lập động danh sách nhân viên nhận đơn | Bộ lọc tìm nhân sự (`keyword`, `branch_id`, `group_user_id`), hoặc yêu cầu thêm mới (`employee_id`, `is_available`), bật/tắt `is_available`, hoặc xóa khỏi danh sách (`DELETE`). | Danh sách nhân viên trong đội nhận đơn kèm trạng thái đang bật trực (`is_available`) và tín hiệu GPS hiện tại (`Online / Offline`). |
| **EXT-01: Hệ thống 24h** | `[Hệ thống 24h - 01]` | Kích hoạt / Cung cấp đơn tại nhà đủ điều kiện từ `Schedule` | `schedule_id` của đơn sửa tại nhà (`Type = 1`, `Status = "Đặt lịch thành công"`, `ID_Employee: []`, `DateScheduled` thuộc cửa sổ điều phối của ca `08:00 - 19:00`). | Xác nhận khởi tạo phiên chia đơn (`DispatchSession`) và trạng thái tiếp nhận vòng bắn (`201 Created` / `202 Accepted`). |
| **EXT-01: Hệ thống 24h** | `[Hệ thống 24h - 02]` | Đọc nhân sự/GPS/đơn bận & Lưu kết quả vào `Schedule` | Dữ liệu từ `UserToken`, `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, danh sách đơn bận trong ngày trên `Schedule` và kết quả cập nhật `Schedule`, `CountSchedule`. | Ghi `ID_Employee: [{ Id, Name, Phone, Image, WorkPlace }]`, đổi `Status = "Nhân viên kiểm tra"` (hoặc hoàn trả `"Đặt lịch thành công"` khi KTV hủy / giữ nguyên `ID_Branch` kèm log `HistoryAction` khi hết 3 đợt không ai nhận). |
| **EXT-02: Dịch vụ Bản đồ & Push** | `[Dịch vụ Bản đồ/Push - 01]` | Phân giải địa chỉ `PositionUser` sang tọa độ GPS | Chuỗi địa chỉ chữ chuẩn hóa (`PositionUser` / `User.Address`) lấy từ đơn `Schedule`. | Tọa độ GPS (`latitude`, `longitude`) hoặc trạng thái không phân giải được. |
| **EXT-02: Dịch vụ Bản đồ & Push** | `[Dịch vụ Bản đồ/Push - 02]` | Gửi thông báo đồng thời & tín hiệu đóng popup (`FCM / WebPush / Socket.IO`) | Danh sách `employee_ids` trong đợt bán kính hiện tại, thông tin khách, đợt quét (`current_round`, `current_radius_km`), khoảng cách và thời hạn từ `OFFER_TIMEOUT_MS`. | Trạng thái đẩy thông báo đồng thời (`dispatch:new_offer`) và đồng bộ đóng popup (`dispatch:offer_expired`). |

---

## 4. Tổng hợp Hợp nhất Hành động (Chuẩn bị cho Công thức Bảo toàn Bước 4)

Theo công thức bảo toàn tại [4_fdd_and_rbac_standard.md](../../.agents/rules/2-analysis/4_fdd_and_rbac_standard.md):
> **Tổng Chức năng Cấp 2 = 8 (Hành động Actor Bước 3) − 3 (Hành động nhúng trong luồng tự động) + 1 (`AUTO-01` Bước 2) = 6 Chức năng Cấp 2**

| Nhóm hợp nhất | Mã hành động ở Bước 3 | Chức năng Cấp 2 tương ứng ở Bước 4 | Số lượng giảm |
|---|---|---|:---:|
| **1. Tiếp nhận đơn & Geocoding địa chỉ khách** | `[Hệ thống 24h - 01]`, `[Dịch vụ Bản đồ/Push - 01]` | Hợp nhất thành **`FDD-03: Tiếp nhận đơn tại nhà hợp lệ`** | `-1` |
| **2. Bắn đồng thời 3 đợt & Cập nhật `Schedule`** | `AUTO-01`, `[Dịch vụ Bản đồ/Push - 02]`, `[Hệ thống 24h - 02]` | Hợp nhất vào **`FDD-04: Điều phối bắn đơn đồng thời 3 đợt`** | `-2` |
