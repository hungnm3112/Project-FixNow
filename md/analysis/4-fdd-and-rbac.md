# BƯỚC 4: SƠ ĐỒ PHÂN RÃ CHỨC NĂNG (FDD 3 CẤP) & MA TRẬN RBAC

> **Đầu vào:**
> - [Bước 1 — Khảo sát & Hiểu bài toán (`md/analysis/1-problem-survey.md`)](./1-problem-survey.md)
> - [Bước 2 — Truy vết & Bóc tách Tác nhân (`md/analysis/2-actor-identification.md`)](./2-actor-identification.md)
> - [Bước 3 — Sơ đồ Ngữ cảnh DFD Level 0 (`md/analysis/3-dfd-context-diagram.md`)](./3-dfd-context-diagram.md)
>
> **Chuẩn áp dụng:** [4_fdd_and_rbac_standard.md](../../.agents/rules/2-analysis/4_fdd_and_rbac_standard.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Phân rã hộp đen hệ thống theo Miền nghiệp vụ & Phân tách trách nhiệm (`SoD`) thành cây chức năng tối giản **2 Phân hệ — 5 Chức năng Cấp 2**, ánh xạ sang đúng **2 Collection mới** tại **Bước 5 (Database Design)**.

---

## 1. Nguyên tắc MECE, Phân tách Trách nhiệm (SoD) & Công thức Bảo toàn

1. **Chia nhánh theo 2 Miền nghiệp vụ cốt lõi (Core Entity) & Tách bạch SoD:**
   - **Phân hệ 1 — Quản lý danh sách nhân viên nhận đơn (`TechnicianAvailability`):** Tách rõ quyền **Quản trị danh sách nguồn (`FDD-01` — Admin setup ai thuộc diện đi sửa tại nhà `is_eligible` & điều chỉnh hộ `is_available`)** và quyền **Vận hành cá nhân (`FDD-02` — KTV thuộc danh sách tự bật/tắt `is_available`)**.
   - **Phân hệ 2 — Quản lý điều phối và nhận đơn 30s (`DispatchSession` + `Schedule`):** Tiếp nhận `schedule_id`, khóa kép nguyên tử chống trùng 30s, bắn thông báo xoay vòng cho KTV gần nhất và cập nhật thẳng kết quả vào bảng `Schedule`.
2. **Loại bỏ 100% tính năng dư thừa / trùng lặp:**
   - Không làm lại Đăng nhập & Phân quyền (`UserToken` & `Permission` trên DB `group24h`); không làm màn hình Theo dõi chia đơn (lịch sử đã ghi trong `Schedule.HistoryAction`); không làm danh sách đơn đã nhận cho KTV (xem trực tiếp bên Lịch sửa chữa sẵn có); không làm UI cấu hình hằng số (đọc từ `.env`); không làm màn hình Cơ sở nhận fallback.
3. **Tuân thủ 100% cú pháp `Động từ + Danh từ`** ở mọi cấp và **Kiểm chứng Công thức Bảo toàn Chức năng Cấp 2:**
   > **Tổng Chức năng Cấp 2 = Tổng Hành động Actor (Bước 3) − Số Hành động nhúng + Số Tác vụ tự động (Bước 2)**
   > **`5 = 7 − 3 + 1`** *(Khớp chính xác 100% từ `FDD-01` đến `FDD-05`)*.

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

    %% Cấp 1: 2 Phân hệ cốt lõi theo Miền nghiệp vụ
    M1["<b>PHÂN HỆ 1</b><br/>Quản lý danh sách nhân viên nhận đơn"]
    M2["<b>PHÂN HỆ 2</b><br/>Quản lý điều phối và nhận đơn 30s"]

    ROOT --> M1 & M2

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

    F03 --> IPO03["• <b>Input:</b> Nhận schedule_id đơn tại nhà hợp lệ<br/>• <b>Process:</b> Kiểm tra trạng thái & Geocoding địa chỉ<br/>• <b>Output:</b> Khởi tạo phiên tạm & kích hoạt bắn 30s"]
    F04 --> IPO04["• <b>Input:</b> Đọc tọa độ khách & KTV đủ điều kiện<br/>• <b>Process:</b> Khóa 30s KTV gần nhất & đếm ngược<br/>• <b>Output:</b> Bắn thông báo KTV hoặc giữ tại ID_Branch"]
    F05 --> IPO05["• <b>Input:</b> Bấm Nhận đơn hoặc Bỏ qua trong 30s<br/>• <b>Process:</b> Kiểm tra hạn 30s, khóa đơn & mở khóa KTV<br/>• <b>Output:</b> Ghi nhân viên vào Schedule hoặc chuyển kế"]

    %% Định dạng khung chuẩn 4 cột (không đặt dấu ; ngay sau mã màu hex)
    classDef rootNode fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#ffffff,width:220px
    classDef moduleNode fill:#312e81,stroke:#6366f1,stroke-width:1.5px,color:#ffffff,width:260px
    classDef funcNode fill:#1f2937,stroke:#10b981,stroke-width:1.5px,color:#f4f4f5,width:250px
    classDef ipoNode fill:#27272a,stroke:#52525b,stroke-width:1px,color:#e4e4e7,text-align:left

    class ROOT rootNode
    class M1,M2 moduleNode
    class F01,F02,F03,F04,F05 funcNode
    class IPO01,IPO02,IPO03,IPO04,IPO05 ipoNode
```

---

## 3. Đặc tả Chi tiết Tác vụ Cấp 3 theo Nhịp IPO (`FDD-01` ➔ `FDD-05`)

| Mã FDD | Tên Chức năng Cấp 2 | Nhịp 1 — Input *(Tiếp nhận đầu vào)* | Nhịp 2 — Process *(Ràng buộc & Xử lý lõi)* | Nhịp 3 — Output *(Lưu trữ & Phát sinh kết quả)* |
|:---:|---|---|---|---|
| **`FDD-01`** | **Thiết lập danh sách nhân viên nhận đơn** | Nhận bộ lọc tra cứu nhân sự (`keyword`, `branch_id`, `group_user_id`, `is_eligible`) hoặc yêu cầu cập nhật từ Quản trị viên (`employee_id`, `is_eligible`, `is_available`). | 1. Kiểm tra quyền Admin qua bảng `Permission` (`group24h`) và kiểm tra nhân viên tồn tại trong bảng `Employee` (kèm đọc `Branch`, `GroupUser`, `EmployeeLatestLocation`).<br>2. **Quy tắc khóa 2 lớp:** Nếu Admin gỡ nhân viên khỏi danh sách (`is_eligible = false`) ➔ tự động ép `is_available = false` và xóa khóa `locking_schedule_id = null` (nếu nhân viên đó đang giữ lượt 30s của đơn nào thì chuyển đơn đó sang KTV kế tiếp). | Lưu (`upsert`) cấu hình `is_eligible`, `is_available`, `updated_by` vào `TechnicianAvailability` và trả về danh sách nhân viên nhận đơn kèm trạng thái trực + tín hiệu GPS hiện tại. |
| **`FDD-02`** | **Bật tắt trạng thái trực nhận đơn** | Nhận trạng thái công tắc (`is_available: true / false`) từ KTV trên App/WebView nội bộ (xác thực qua `UserToken`). | 1. Xác định `employee_id` từ `UserToken` và đọc bản ghi `TechnicianAvailability`.<br>2. **Chặn nhân sự ngoài danh sách:** Nếu chưa có bản ghi hoặc `is_eligible == false` ➔ từ chối (`403 Forbidden`) với thông báo chưa được cấp quyền nhận đơn sửa tại nhà. | Cập nhật `is_available` và `updated_by` vào `TechnicianAvailability`; trả trạng thái trực mới cho giao diện của KTV. |
| **`FDD-03`** | **Tiếp nhận yêu cầu chia đơn** | Nhận `schedule_id` qua API từ Hệ thống 24h khi đơn sửa tại nhà được tạo mới (Web/App) hoặc vừa được CSKH xác nhận xong. | 1. Xác thực `x-api-key`, đọc `Schedule` và kiểm tra: đơn tồn tại, là lịch sửa tại nhà (`Type == 1` hoặc `type == 1`), **`Status == "Đặt lịch thành công"`** *(từ chối nếu còn `"Chờ xác nhận"`)*, `ID_Employee` đang rỗng (`[]`) và chưa tồn tại `DispatchSession` (`schedule_id` unique).<br>2. Đọc `Schedule.PositionUser` và gọi **Geocoding API** (chuẩn hóa địa chỉ ➔ Nominatim ➔ Photon) để lấy `(customer_lat, customer_lng)`. | 1. Tạo bản ghi hàng đợi tạm `DispatchSession` (tự xóa sau 24h).<br>2. Nếu có tọa độ hợp lệ ➔ kích hoạt tiến trình `FDD-04`.<br>3. Nếu không phân giải được tọa độ ➔ đóng phiên `kept_at_branch`, `$push` ghi chú vào `Schedule.HistoryAction` và giữ nguyên `ID_Branch` + `Status = "Đặt lịch thành công"`. |
| **`FDD-04`** | **Điều phối bắn đơn xoay vòng 30s** *(Tự động `AUTO-01`)* | Đọc `DispatchSession`, tham số từ `ConfigService` (`DISPATCH_RADIUS_KM`, `DISPATCH_TIMEOUT_SECONDS = 30`, `GPS_ONLINE_MINUTES = 15`), cùng dữ liệu `TechnicianAvailability` và `EmployeeLatestLocation`. | 1. Quét danh sách ứng viên `candidate_ids` thỏa `is_eligible = true`, `is_available = true`, `EmployeeLatestLocation.last_updated <= 15 phút`, khoảng cách **Haversine** `<= DISPATCH_RADIUS_KM` và xếp **từ gần đến xa**.<br>2. Duyệt ứng viên kế tiếp chưa có trong `tried_employee_ids`, chạy lệnh **khóa nguyên tử 30s** trên `TechnicianAvailability` (`locking_schedule_id == null || lock_expired_at <= now` ➔ gán `locking_schedule_id = schedule_id`, `lock_expired_at = now + 30s`); nếu KTV đang bận giữ popup đơn khác thì bỏ qua sang KTV kế tiếp ngay.<br>3. Ghi `current_employee_id` vào `DispatchSession` và đặt Timer **30 giây**; hết 30s không nhận ➔ mở khóa KTV cũ và tự động lặp sang KTV kế tiếp. | 1. Đẩy thông báo 30s qua **Firebase FCM** (`topic = employee_id`) + **Socket** tới đúng `current_employee_id`.<br>2. Nếu không có KTV khả dụng hoặc hết danh sách không ai nhận ➔ đóng phiên `kept_at_branch`, `$push` dòng log vào `Schedule.HistoryAction`, giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu. |
| **`FDD-05`** | **Phản hồi thông báo nhận đơn 30s** | Nhận thao tác của KTV trên màn hình/popup đếm ngược 30s: `schedule_id` và `action` (`accept` hoặc `reject`). | 1. Kiểm tra `DispatchSession` đang ở trạng thái `searching`, `current_employee_id == employee_id` của KTV đang đăng nhập và còn trong hạn **30 giây** (`now <= current_expired_at`).<br>2. Giải phóng khóa 30s trên `TechnicianAvailability` (`locking_schedule_id = null`, `lock_expired_at = null`) để sau đó KTV vẫn nhận được đơn mới nếu không tắt trực.<br>3. Nếu `accept`: khóa nguyên tử `DispatchSession` sang `assigned_employee` đồng thời cập nhật nguyên tử `Schedule` (chỉ khi `ID_Employee` vẫn rỗng), đọc `Employee` + `GroupUser` (`WorkPlace = GroupUser.Name`). | • **Nếu `accept` hợp lệ:** Hủy Timer 30s, cập nhật vào **`Schedule`**: `ID_Employee: [{ Id, Name, Phone, Image, WorkPlace }]`, đổi `Status: "Nhân viên kiểm tra"`, `$push` `HistoryAction` (`"HH:mm DD/MM/YYYY Nhân viên <FullName> nhận đơn điều phối tự động"`) và cập nhật `CountSchedule`.<br>• **Nếu `reject`:** Hủy chờ 30s hiện tại và kích hoạt ngay `FDD-04` bắn sang KTV kế tiếp. |

---

## 4. Ma trận Truy vết RBAC & Phân tách Trách nhiệm (SoD)

### 4.1. Cơ chế Xác thực (`UserToken`) & Phân quyền Kế thừa (`Permission`)
- **Xác thực phiên (`Auth Guard`):** Đọc trực tiếp `token` từ Header/Cookie đối chiếu với bảng **`UserToken`** (`status = 'active'`) trên DB **`group24h`** để lấy `employee_id`, sau đó lấy `ID_GroupUser` từ bảng `Employee`.
- **Phân quyền & Tách bạch trách nhiệm (`SoD`):**
  - **`admin` (Quản trị viên):** Kiểm tra `ID_GroupUser` qua bảng **`Permission`** sẵn có trên DB `group24h` (`functionCode = 'FIXNOW_MANAGE_TECHNICIANS'`), có quyền quản trị danh sách nhân viên nhận đơn toàn hệ thống (`FDD-01`).
  - **`technician` (Kỹ thuật viên nội bộ):** Khi nằm trong danh sách (`is_eligible = true`), chỉ được tự bật/tắt `is_available` của chính mình (`FDD-02` — `Own Scope`) và phản hồi lượt đơn 30s đang giữ khóa cho chính mình (`FDD-05` — `Own Scope`).
  - **`system_24h` (Tích hợp nội bộ):** Gọi API kích hoạt chia đơn (`FDD-03`) xác thực qua Header `x-api-key`.

### 4.2. Bảng Ma trận Truy vết Chức năng ➔ Database ➔ Phân quyền RBAC

| STT | Mã FDD | Tên chức năng Cấp 2 | Nguồn Hành động / Tác vụ (Bước 2 & 3) | Bảng DB ánh xạ (Bước 5) | Quyền theo từng Role (`technician` \| `admin` \| `system_24h`) |
|:---:|:---:|---|---|---|---|
| **1** | **`FDD-01`** | Thiết lập danh sách nhân viên nhận đơn | `[Quản trị viên - 01]` | `TechnicianAvailability` + *Read:* `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` | • `admin`: `FIXNOW_MANAGE_TECHNICIANS` *(All Scope)*<br>• `technician`: Không |
| **2** | **`FDD-02`** | Bật tắt trạng thái trực nhận đơn | `[Kỹ thuật viên - 01]` | `TechnicianAvailability` + *Read:* `UserToken`, `Employee` | • `technician`: `toggle_self` *(Own Scope, khi `is_eligible = true`)*<br>• `admin`: *(Đã bao hàm qua `FDD-01`)* |
| **3** | **`FDD-03`** | Tiếp nhận yêu cầu chia đơn | `[Hệ thống 24h - 01]`, `[Dịch vụ Bản đồ/Push - 01]` | `DispatchSession` + *Read/Update:* `Schedule` | • `system_24h`: `trigger_dispatch` *(API Key)*<br>• `technician`, `admin`: Không |
| **4** | **`FDD-04`** | Điều phối bắn đơn xoay vòng 30s | `AUTO-01`, `[Dịch vụ Bản đồ/Push - 02]`, `[Hệ thống 24h - 02]` | `DispatchSession`, `TechnicianAvailability` + *24h DB:* `EmployeeLatestLocation`, `Employee`, `Schedule` | *Tiến trình tự động chạy ngầm trên Server (`System Worker`)* |
| **5** | **`FDD-05`** | Phản hồi thông báo nhận đơn 30s | `[Kỹ thuật viên - 02]` | `DispatchSession`, `TechnicianAvailability` + *Read:* `Employee`, `GroupUser` + *Update:* `Schedule`, `CountSchedule` | • `technician`: `respond_dispatch` *(Own Scope)*<br>• `admin`: Không |

---

> **Đầu ra chuyển tiếp sang Bước 5:** Toàn bộ hệ thống chỉ phát sinh đúng **2 Collection mới siêu gọn** (`TechnicianAvailability` và bảng hàng đợi tạm `DispatchSession` tự xóa sau 24h) đặt trên DB `suachualaptop24h`, đặc tả chi tiết tại [5-database-design.md](./db/5-database-design.md).
