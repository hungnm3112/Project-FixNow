# BƯỚC 4: SƠ ĐỒ PHÂN RÃ CHỨC NĂNG (FDD 3 CẤP) & MA TRẬN RBAC

> **Đầu vào:**
> - [Bước 1 — Khảo sát & Hiểu bài toán (`md/analysis/1-problem-survey.md`)](./1-problem-survey.md)
> - [Bước 2 — Truy vết & Bóc tách Tác nhân (`md/analysis/2-actor-identification.md`)](./2-actor-identification.md)
> - [Bước 3 — Sơ đồ Ngữ cảnh DFD Level 0 (`md/analysis/3-dfd-context-diagram.md`)](./3-dfd-context-diagram.md)
>
> **Chuẩn áp dụng:** [4_fdd_and_rbac_standard.md](../../.agents/rules/2-analysis/4_fdd_and_rbac_standard.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Phân rã hộp đen hệ thống theo Miền nghiệp vụ & Phân tách trách nhiệm (`SoD`) thành cây chức năng **3 Phân hệ — 6 Chức năng Cấp 2** sát thực tế vận hành 24h Group, không trùng lặp bất kỳ màn hình nào đã có sẵn trên `suachualaptop24h` và `24hgroup_noibo`, làm đầu vào trực tiếp cho **Bước 5 (Database Design)**.

---

## 1. Nguyên tắc MECE, Phân tách Trách nhiệm (SoD) & Công thức Bảo toàn

1. **Chia nhánh theo Miền nghiệp vụ (Core Entity) & Tách bạch SoD:**
   - **Phân hệ 1 (`TechnicianAvailability`):** Tách rõ quyền **Quản trị danh sách nguồn (`FDD-01` — Admin setup ai thuộc diện đi sửa tại nhà `is_eligible` & điều chỉnh hộ `is_available`)** và quyền **Vận hành cá nhân (`FDD-02` — KTV thuộc danh sách tự bật/tắt `is_available`)**.
   - **Phân hệ 2 (`DispatchSession`, `DispatchAttempt`, `AddressGeoCache`):** Toàn bộ luồng tiếp nhận `schedule_id`, quét GPS bắn xoay vòng 30s và KTV phản hồi Nhận/Bỏ qua cập nhật thẳng vào bảng `Schedule`.
   - **Phân hệ 3 (Read-model Giám sát):** Theo dõi tiến trình đếm ngược realtime & tra cứu lịch sử các lượt bắn 30s.
2. **Loại bỏ 100% tính năng trùng lặp với hệ thống hiện hữu:**
   - Không làm lại Đăng nhập (`UserToken` trên DB `group24h`); không làm danh sách đơn đã nhận cho KTV (nhận xong đơn đổi sang `"Nhân viên kiểm tra"` và hiện ngay ở mục Lịch sửa chữa sẵn có); không làm UI cấu hình tham số hằng số (đọc `DISPATCH_RADIUS_KM`, `DISPATCH_TIMEOUT_SECONDS=30`, `GPS_ONLINE_MINUTES=15` từ `.env`); không làm màn hình Cơ sở nhận fallback (giữ nguyên `ID_Branch` & `Status = "Đặt lịch thành công"`).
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
    'rankSpacing': 45,
    'nodeSpacing': 16,
    'padding': 16
  }
}}%%
flowchart LR
    %% Cấp 0: Root Node
    ROOT["<b>[0] HỆ THỐNG ĐIỀU PHỐI ĐƠN FIXNOW</b>"]

    %% Cấp 1: 3 Phân hệ theo Miền nghiệp vụ
    M1["<b>PHÂN HỆ 1</b><br/>Quản lý danh sách nhân viên nhận đơn"]
    M2["<b>PHÂN HỆ 2</b><br/>Quản lý điều phối và nhận đơn 30s"]
    M3["<b>PHÂN HỆ 3</b><br/>Quản lý theo dõi chia đơn"]

    ROOT --> M1 & M2 & M3

    %% Phân hệ 1: Cấp 2 & Cấp 3 (IPO)
    F01["<b>FDD-01</b><br/>Thiết lập danh sách nhân viên nhận đơn"]
    F02["<b>FDD-02</b><br/>Bật tắt trạng thái trực nhận đơn"]
    M1 --> F01 & F02

    F01 --> IPO01["• <b>Input:</b> Chọn nhân viên & cờ được phép/trực<br/>• <b>Process:</b> Kiểm tra nhân sự & đồng bộ khóa trực<br/>• <b>Output:</b> Lưu danh sách KTV nhận đơn tại nhà"]
    F02 --> IPO02["• <b>Input:</b> Gạt công tắc bật hoặc tắt nhận đơn<br/>• <b>Process:</b> Kiểm tra thuộc danh sách được phép<br/>• <b>Output:</b> Cập nhật trạng thái sẵn sàng nhận đơn"]

    %% Phân hệ 2: Cấp 2 & Cấp 3 (IPO)
    F03["<b>FDD-03</b><br/>Tiếp nhận yêu cầu chia đơn"]
    F04["<b>FDD-04</b><br/>Điều phối bắn đơn xoay vòng 30s"]
    F05["<b>FDD-05</b><br/>Phản hồi thông báo nhận đơn 30s"]
    M2 --> F03 & F04 & F05

    F03 --> IPO03["• <b>Input:</b> Nhận schedule_id đơn tại nhà hợp lệ<br/>• <b>Process:</b> Kiểm tra trạng thái & Geocoding địa chỉ<br/>• <b>Output:</b> Tạo phiên chia đơn & kích hoạt bắn 30s"]
    F04 --> IPO04["• <b>Input:</b> Đọc tọa độ khách & KTV đủ điều kiện<br/>• <b>Process:</b> Xếp khoảng cách gần-xa & đếm ngược 30s<br/>• <b>Output:</b> Bắn thông báo KTV hoặc giữ tại ID_Branch"]
    F05 --> IPO05["• <b>Input:</b> Bấm Nhận đơn hoặc Bỏ qua trong 30s<br/>• <b>Process:</b> Kiểm tra hạn 30s & khóa phiên chống trùng<br/>• <b>Output:</b> Ghi nhân viên vào Schedule hoặc chuyển kế"]

    %% Phân hệ 3: Cấp 2 & Cấp 3 (IPO)
    F06["<b>FDD-06</b><br/>Theo dõi trạng thái chia đơn"]
    M3 --> F06

    F06 --> IPO06["• <b>Input:</b> Chọn từ khóa, ngày & trạng thái phiên<br/>• <b>Process:</b> Truy vấn phiên chia đơn & lịch sử lượt 30s<br/>• <b>Output:</b> Hiển thị tiến trình realtime & kết quả chia đơn"]

    %% Định dạng khung chuẩn 4 cột (không đặt dấu ; ngay sau mã màu hex)
    classDef rootNode fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#ffffff,width:220px
    classDef moduleNode fill:#312e81,stroke:#6366f1,stroke-width:1.5px,color:#ffffff,width:260px
    classDef funcNode fill:#1f2937,stroke:#10b981,stroke-width:1.5px,color:#f4f4f5,width:250px
    classDef ipoNode fill:#27272a,stroke:#52525b,stroke-width:1px,color:#e4e4e7,text-align:left

    class ROOT rootNode
    class M1,M2,M3 moduleNode
    class F01,F02,F03,F04,F05,F06 funcNode
    class IPO01,IPO02,IPO03,IPO04,IPO05,IPO06 ipoNode
```

---

## 3. Đặc tả Chi tiết Tác vụ Cấp 3 theo Nhịp IPO (`FDD-01` ➔ `FDD-06`)

| Mã FDD | Tên Chức năng Cấp 2 | Nhịp 1 — Input *(Tiếp nhận đầu vào)* | Nhịp 2 — Process *(Ràng buộc & Xử lý lõi)* | Nhịp 3 — Output *(Lưu trữ & Phát sinh kết quả)* |
|:---:|---|---|---|---|
| **`FDD-01`** | **Thiết lập danh sách nhân viên nhận đơn** | Nhận bộ lọc tra cứu nhân sự (`keyword`, `branch_id`, `group_user_id`, `is_eligible`) hoặc yêu cầu cập nhật từ Quản trị viên (`employee_id`, `is_eligible`, `is_available`, `note`). | 1. Đối chiếu nhân viên tồn tại & đang làm việc trong bảng `Employee` (kèm đọc `Branch`, `GroupUser` và trạng thái GPS từ `EmployeeLatestLocation`).<br>2. **Quy tắc khóa 2 lớp:** Nếu Admin gỡ nhân viên khỏi danh sách (`is_eligible = false`) ➔ tự động ép `is_available = false`; nếu nhân viên đó đang có lượt chờ 30s (`pending`) thì hủy lượt chờ đó ngay và chuyển sang KTV kế tiếp. | Lưu (`upsert`) cấu hình `is_eligible`, `is_available`, `updated_by` vào `TechnicianAvailability` và trả về danh sách nhân viên nhận đơn kèm trạng thái trực + tín hiệu GPS hiện tại. |
| **`FDD-02`** | **Bật tắt trạng thái trực nhận đơn** | Nhận trạng thái công tắc (`is_available: true / false`) từ KTV trên App/WebView nội bộ (xác thực qua `UserToken`). | 1. Xác định `employee_id` từ `UserToken` và kiểm tra bản ghi trong `TechnicianAvailability`.<br>2. **Chặn nhân sự ngoài danh sách:** Nếu chưa có bản ghi hoặc `is_eligible == false` ➔ từ chối (`403 Forbidden`) với thông báo chưa được cấp quyền nhận đơn sửa tại nhà. | Cập nhật `is_available` và `updated_by` vào `TechnicianAvailability`; trả trạng thái trực mới cho giao diện của KTV. |
| **`FDD-03`** | **Tiếp nhận yêu cầu chia đơn** | Nhận `schedule_id` qua API từ Hệ thống 24h khi đơn sửa tại nhà được tạo mới (Web/App) hoặc vừa được CSKH xác nhận xong. | 1. Xác thực `x-api-key`, đọc bản ghi `Schedule` và kiểm tra đủ 4 điều kiện: đơn tồn tại, là lịch sửa tại nhà (`Type == 1` hoặc `type == 1`), **`Status == "Đặt lịch thành công"`** *(từ chối nếu còn `"Chờ xác nhận"`)*, `ID_Employee` đang rỗng (`[]`) và chưa tạo `DispatchSession` trùng.<br>2. Đọc `Schedule.PositionUser`, tra `AddressGeoCache`; nếu chưa có thì gọi **Geocoding API** (chuẩn hóa địa chỉ ➔ Nominatim ➔ Photon) để lấy `(latitude, longitude)` và lưu cache. | 1. Tạo bản ghi phiên chia đơn `DispatchSession` gắn với `schedule_id`.<br>2. Nếu có tọa độ hợp lệ ➔ kích hoạt tiến trình `FDD-04`.<br>3. Nếu không phân giải được tọa độ ➔ đóng phiên `kept_at_branch`, `$push` ghi chú vào `Schedule.HistoryAction` và giữ nguyên `ID_Branch` + `Status = "Đặt lịch thành công"`. |
| **`FDD-04`** | **Điều phối bắn đơn xoay vòng 30s** *(Tự động `AUTO-01`)* | Đọc `DispatchSession`, tham số từ `ConfigService` (`DISPATCH_RADIUS_KM`, `DISPATCH_TIMEOUT_SECONDS = 30`, `GPS_ONLINE_MINUTES = 15`), cùng dữ liệu `TechnicianAvailability`, `EmployeeLatestLocation` và `Employee`. | 1. Lọc danh sách KTV thỏa đồng thời **4 điều kiện**: `TechnicianAvailability.is_eligible == true`, `TechnicianAvailability.is_available == true`, `EmployeeLatestLocation.last_updated <= 15 phút`, và không đang giữ lượt chờ 30s (`pending`) của đơn khác.<br>2. Tính khoảng cách **Haversine** (`R = 6371km`) tới tọa độ khách, lọc `<= DISPATCH_RADIUS_KM` và xếp **từ gần đến xa** (`[KTV_A, KTV_B, ...]`).<br>3. Bắn thông báo cho `KTV_A` kèm Timer **30 giây**; hết 30s không nhận ➔ đánh dấu lượt `expired` và tự động bắn sang `KTV_B`. | 1. Lưu từng lượt bắn vào `DispatchAttempt` và đẩy thông báo 30s qua **Firebase FCM** (`topic = employee_id`) + **Socket** tới KTV.<br>2. Nếu danh sách rỗng hoặc hết KTV không ai nhận ➔ đóng phiên `kept_at_branch`, `$push` dòng log vào `Schedule.HistoryAction`, giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu. |
| **`FDD-05`** | **Phản hồi thông báo nhận đơn 30s** | Nhận thao tác của KTV trên màn hình/popup đếm ngược 30s: `attempt_id` và `action` (`accept` hoặc `reject`). | 1. Kiểm tra lượt bắn `attempt_id` thuộc đúng `employee_id` của KTV đang đăng nhập (`403` nếu sai) và còn trong hạn **30 giây** (`now <= expired_at`).<br>2. Nếu `accept`: thực hiện khóa nguyên tử (`atomic findOneAndUpdate`) trên `DispatchSession` và kiểm tra lại `Schedule.ID_Employee` vẫn đang rỗng (chống nhận trùng nếu cơ sở vừa gán tay), đồng thời đọc `Employee` + `GroupUser` (`WorkPlace = GroupUser.Name`). | • **Nếu `accept` hợp lệ:** Đóng phiên `assigned_employee`, hủy Timer 30s, cập nhật vào **`Schedule`**: `ID_Employee: [{ Id, Name, Phone, Image, WorkPlace }]`, đổi `Status: "Nhân viên kiểm tra"`, `$push` `HistoryAction` (`"HH:mm DD/MM/YYYY Nhân viên <FullName> nhận đơn điều phối tự động"`) và cập nhật `CountSchedule`.<br>• **Nếu `reject`:** Đánh dấu lượt `rejected`, hủy chờ 30s hiện tại và kích hoạt ngay `FDD-04` bắn sang KTV kế tiếp. |
| **`FDD-06`** | **Theo dõi trạng thái chia đơn** | Nhận bộ lọc trên màn hình Theo dõi: `keyword` (tên/SĐT khách, địa chỉ), `status` (`searching` / `assigned_employee` / `kept_at_branch`), `from_date`, `to_date`, `page`, `limit`. | Truy vấn `DispatchSession` kết hợp danh sách các lượt bắn `DispatchAttempt` theo thứ tự thời gian và populate tên KTV (`Employee`), tên Cơ sở (`Branch`). | Trả về danh sách phân trang các phiên chia đơn và timeline chi tiết từng lượt 30s (`KTV nào`, `cách bao nhiêu km`, `nhận / bỏ qua / hết 30s`). |

---

## 4. Ma trận Truy vết RBAC & Phân tách Trách nhiệm (SoD)

### 4.1. Cơ chế Xác thực Kế thừa (`UserToken`) & Phân quyền RBAC
- **Xác thực phiên (`Auth Guard`):** Đọc trực tiếp `token` từ Header/Cookie đối chiếu với bảng **`UserToken`** (`status = 'active'`) trên DB **`group24h`** của `24hgroup_noibo` để lấy `employee_id`.
- **Phân tách trách nhiệm (`SoD`):**
  - **`admin` (Quản trị viên / Giám sát):** Quản trị danh sách nguồn nhân viên được phép nhận đơn tại nhà & điều chỉnh trạng thái trực toàn hệ thống (`FDD-01`), đồng thời giám sát tiến trình & lịch sử chia đơn (`FDD-06`).
  - **`technician` (Kỹ thuật viên nội bộ):** Khi nằm trong danh sách (`is_eligible = true`), chỉ được tự bật/tắt `is_available` của chính mình (`FDD-02` — `Own Scope`) và phản hồi lượt đơn 30s đang bắn cho chính mình (`FDD-05` — `Own Scope`).
  - **`system_24h` (Tích hợp nội bộ):** Gọi API kích hoạt chia đơn (`FDD-03`) xác thực qua Header `x-api-key`.

### 4.2. Bảng Ma trận Truy vết Chức năng ➔ Database ➔ Phân quyền RBAC

| STT | Mã FDD | Tên chức năng Cấp 2 | Nguồn Hành động / Tác vụ (Bước 2 & 3) | Bảng DB dự kiến (Bước 5) | Quyền theo từng Role (`technician` \| `admin` \| `system_24h`) |
|:---:|:---:|---|---|---|---|
| **1** | **`FDD-01`** | Thiết lập danh sách nhân viên nhận đơn | `[Quản trị viên - 01]` | `TechnicianAvailability` + *Read:* `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` | • `admin`: `technician_availabilities.read`, `technician_availabilities.manage` *(All Scope)*<br>• `technician`: Không |
| **2** | **`FDD-02`** | Bật tắt trạng thái trực nhận đơn | `[Kỹ thuật viên - 01]` | `TechnicianAvailability` + *Read:* `UserToken`, `Employee` | • `technician`: `technician_availabilities.read`, `technician_availabilities.toggle_self` *(Own Scope, khi `is_eligible = true`)*<br>• `admin`: *(Đã bao hàm qua `FDD-01`)* |
| **3** | **`FDD-03`** | Tiếp nhận yêu cầu chia đơn | `[Hệ thống 24h - 01]`, `[Dịch vụ Bản đồ/Push - 01]` | `DispatchSession`, `AddressGeoCache` + *Read/Update:* `Schedule` | • `system_24h`: `dispatch_sessions.trigger` *(API Key)*<br>• `technician`, `admin`: Không |
| **4** | **`FDD-04`** | Điều phối bắn đơn xoay vòng 30s | `AUTO-01`, `[Dịch vụ Bản đồ/Push - 02]`, `[Hệ thống 24h - 02]` | `DispatchSession`, `DispatchAttempt`, `TechnicianAvailability` + *24h DB:* `EmployeeLatestLocation`, `Employee`, `Schedule` | *Tiến trình tự động chạy ngầm trên Server (`System Worker`)* |
| **5** | **`FDD-05`** | Phản hồi thông báo nhận đơn 30s | `[Kỹ thuật viên - 02]` | `DispatchAttempt`, `DispatchSession` + *Read:* `Employee`, `GroupUser` + *Update:* `Schedule`, `CountSchedule` | • `technician`: `dispatch_attempts.read`, `dispatch_attempts.respond` *(Own Scope)*<br>• `admin`: Không |
| **6** | **`FDD-06`** | Theo dõi trạng thái chia đơn | `[Quản trị viên - 02]` | `DispatchSession`, `DispatchAttempt` + *Read:* `Employee`, `Branch`, `Schedule` | • `admin`: `dispatch_sessions.read` *(All Scope)*<br>• `technician`: Không |

---

> **Đầu ra chuyển tiếp sang Bước 5:** Hệ thống giữ nguyên đúng **4 Collection mới siêu gọn** (`TechnicianAvailability`, `DispatchSession`, `DispatchAttempt`, `AddressGeoCache`) kết nối trực tiếp với các Collection sẵn có (`Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule` trên DB `suachualaptop24h` và `UserToken` trên DB `group24h`) tại **Bước 5: Thiết kế & Lập Bảng Đặc tả Database 4 Cột (`md/analysis/db/5-database-design.md`)**.
