# BƯỚC 3: THIẾT KẾ SƠ ĐỒ NGỮ CẢNH (DFD LEVEL 0)

> **Đầu vào:** [Bước 2 — Truy vết & Bóc tách Tác nhân (`md/analysis/2-actor-identification.md`)](./2-actor-identification.md)
> **Chuẩn áp dụng:** [3_dfd_level_0_standard.md](../../.agents/rules/2-analysis/3_dfd_level_0_standard.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Mô hình hóa hệ thống theo nguyên tắc Hộp đen Yourdon–DeMarco (`Process 0`) với đúng **4 Actor** từ Bảng 1 của Bước 2 và lập **Bảng Đặc tả 5 Cột (7 Hành động)** làm đầu vào cho **Bước 4 (FDD & RBAC)** và **Bước 5 (Database)**.

---

## 1. Nguyên tắc Hộp đen (Yourdon–DeMarco) & Quy ước Biểu diễn

1. **Hộp đen duy nhất (`Process 0`):** Toàn bộ tính năng thiết lập động danh sách nhân viên nhận đơn, nhận `schedule_id` ➔ Geocoding địa chỉ khách ➔ Khóa 30s & bắn thông báo xoay vòng cho KTV gần nhất ➔ Cập nhật `Schedule` (hoặc giữ `ID_Branch` ban đầu) được biểu diễn bằng 1 khối tròn trung tâm **`Hệ Thống Điều Phối Đơn FixNow (Process 0)`**.
2. **Đúng 4 Actor từ Bảng 1 của Bước 2:**
   - **2 Actor Con người:** `ACT-01 (Kỹ thuật viên nội bộ)`, `ACT-02 (Quản trị viên)` *(dùng trực tiếp `UserToken` & `Permission` sẵn có của `24hgroup_noibo`)*.
   - **2 Actor Hệ thống ngoài:** `EXT-01 (Hệ thống 24h)`, `EXT-02 (Dịch vụ Bản đồ & Thông báo đẩy)`.
   - **Loại trừ:** Tác vụ chạy ngầm `AUTO-01` nằm bên trong hộp đen nên **không vẽ trên sơ đồ DFD Level 0** (sẽ đưa vào cây FDD ở Bước 4).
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
    A1 -->|"Tự bật/tắt trực &<br/>Nhận/Bỏ qua 30s"| SYS
    SYS -->|"Popup đơn 30s &<br/>Trạng thái trực"| A1

    E1 -->|"Mã schedule_id &<br/>DB Schedule, Employee, GPS"| SYS
    SYS -->|"Cập nhật Schedule<br/>hoặc giữ ID_Branch"| E1

    %% SYS <-> Right Actors (Output first, Input second)
    SYS -->|"Danh sách KTV nhận đơn<br/>& Trạng thái GPS"| A2
    A2 -->|"Setup thêm/gỡ KTV &<br/>Bật/tắt hộ trực"| SYS

    SYS -->|"Địa chỉ khách &<br/>Lệnh FCM/Socket"| E2
    E2 -->|"Tọa độ GPS &<br/>Trạng thái gửi"| SYS

    style SYS fill:#4338ca,stroke:#818cf8,stroke-width:2px,color:#ffffff

    %% Màu mũi tên Input (Xanh lá)
    linkStyle 0,2,5,7 stroke:#10b981,stroke-width:2px,color:#10b981
    %% Màu mũi tên Output (Cam)
    linkStyle 1,3,4,6 stroke:#f97316,stroke-width:2px,color:#f97316
```

---

## 3. Bảng Đặc tả Actor - Hành động 5 Cột (7 Hành động)

| Actor | Mã | Hành động | Dữ liệu Input (Actor gửi vào) | Dữ liệu Output (Actor nhận lại) |
|---|---|---|---|---|
| **ACT-01: Kỹ thuật viên nội bộ** | `[Kỹ thuật viên - 01]` | Tự bật/tắt trạng thái trực nhận đơn tại nhà | Trạng thái công tắc (`is_available: true / false`) kèm `token` phiên đăng nhập sẵn có. | Xác nhận lưu trạng thái nhận đơn của KTV (hoặc báo `403` chưa thuộc danh sách nhận đơn tại nhà nếu không có trong `EmployeesAvailability`). |
| **ACT-01: Kỹ thuật viên nội bộ** | `[Kỹ thuật viên - 02]` | Phản hồi thông báo nhận đơn trong 30 giây | Mã đơn/phiên (`schedule_id`), quyết định (`accept` / `reject`). | Kết quả xác nhận: nếu nhận kịp trong 30s ➔ mở khóa KTV, gán nhân viên vào `Schedule.ID_Employee`, chuyển `Status = "Nhân viên kiểm tra"` & báo thành công; nếu quá 30s ➔ báo hết lượt. |
| **ACT-02: Quản trị viên** | `[Quản trị viên - 01]` | Thiết lập động danh sách nhân viên nhận đơn | Bộ lọc tìm nhân sự (`keyword`, `branch_id`, `group_user_id`, `in_list`), hoặc yêu cầu thêm mới (`employee_id`, `is_available`), bật/tắt `is_available`, hoặc xóa khỏi danh sách (`DELETE`). | Danh sách nhân viên trong đội nhận đơn (hoặc danh sách tìm từ `Employee`) kèm trạng thái đang bật trực (`is_available`) và tín hiệu GPS hiện tại (`Online / Offline`). |
| **EXT-01: Hệ thống 24h** | `[Hệ thống 24h - 01]` | Kích hoạt yêu cầu chia đơn từ `Schedule` | API Key xác thực, `schedule_id` của đơn sửa tại nhà (`Type = 1`) đã đạt `Status = "Đặt lịch thành công"` với `ID_Employee: []` *(kèm đọc `PositionUser`, `ID_Branch`, thông tin khách từ `Schedule`)*. | Xác nhận tiếp nhận phiên chia đơn (`202 Accepted`) và mã phiên (`session_id`). |
| **EXT-01: Hệ thống 24h** | `[Hệ thống 24h - 02]` | Đọc nhân sự/GPS & Lưu kết quả vào `Schedule` | Dữ liệu `read-only` từ `UserToken`, `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` và kết quả cập nhật `Schedule`, `CountSchedule`. | Ghi `ID_Employee: [{ Id, Name, Phone, Image, WorkPlace }]`, đổi `Status = "Nhân viên kiểm tra"`, đẩy `HistoryAction` & cập nhật `CountSchedule` (hoặc giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"`, `ID_Branch` kèm log `HistoryAction` khi không ai nhận). |
| **EXT-02: Dịch vụ Bản đồ & Push** | `[Dịch vụ Bản đồ/Push - 01]` | Phân giải địa chỉ `PositionUser` sang tọa độ GPS | Chuỗi địa chỉ chữ chuẩn hóa (`PositionUser`) lấy từ đơn `Schedule`. | Tọa độ GPS (`latitude`, `longitude`) hoặc trạng thái không phân giải được. |
| **EXT-02: Dịch vụ Bản đồ & Push** | `[Dịch vụ Bản đồ/Push - 02]` | Gửi thông báo đẩy 30s (Firebase FCM / Socket) | `employee_id` (Firebase topic / Socket room), thông tin khách, địa chỉ, khoảng cách và hạn 30s. | Trạng thái gửi thông báo (`sent` / `failed`). |

---

## 4. Tổng hợp Hợp nhất Hành động (Chuẩn bị cho Công thức Bảo toàn Bước 4)

Theo công thức bảo toàn tại [4_fdd_and_rbac_standard.md](../../.agents/rules/2-analysis/4_fdd_and_rbac_standard.md):
> **Tổng Chức năng Cấp 2 = 7 (Hành động Actor Bước 3) − 3 (Hành động nhúng trong luồng tự động) + 1 (`AUTO-01` Bước 2) = 5 Chức năng Cấp 2**

| Nhóm hợp nhất | Mã hành động ở Bước 3 | Chức năng Cấp 2 tương ứng ở Bước 4 | Số lượng giảm |
|---|---|---|:---:|
| **1. Geocoding địa chỉ khách** | `[Hệ thống 24h - 01]`, `[Dịch vụ Bản đồ/Push - 01]` | Hợp nhất thành **`FDD-03: Tiếp nhận yêu cầu chia đơn`** | `-1` |
| **2. Bắn FCM/Socket & Cập nhật `Schedule`** | `AUTO-01`, `[Dịch vụ Bản đồ/Push - 02]`, `[Hệ thống 24h - 02]` | Hợp nhất vào **`FDD-04: Điều phối bắn đơn xoay vòng 30s`** | `-2` |
