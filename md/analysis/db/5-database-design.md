# BƯỚC 5: ÁNH XẠ FDD SANG DATABASE & BẢNG ĐẶC TẢ 4 CỘT

> **Đầu vào:**
> - [Bước 3 — Sơ đồ Ngữ cảnh DFD Level 0 (`md/analysis/3-dfd-context-diagram.md`)](../3-dfd-context-diagram.md)
> - [Bước 4 — Sơ đồ Phân rã Chức năng FDD & Ma trận RBAC (`md/analysis/4-fdd-and-rbac.md`)](../4-fdd-and-rbac.md)
>
> **Chuẩn áp dụng:**
> - [1_fdd_to_database_mapping.md](../../../.agents/rules/3-database/1_fdd_to_database_mapping.md)
> - [2_db_spec_table_format.md](../../../.agents/rules/3-database/2_db_spec_table_format.md)
> - [3_db_field_conventions.md](../../../.agents/rules/3-database/3_db_field_conventions.md)
> - [4_db_referential_integrity.md](../../../.agents/rules/3-database/4_db_referential_integrity.md)
> - [6_mongoose_and_query_rules.md](../../../.agents/rules/3-database/6_mongoose_and_query_rules.md)
>
> **Mục đích:** Chuyển đổi trực tiếp 6 chức năng Cấp 2 (`FDD-01` ➔ `FDD-06`) sang thiết kế Database tối giản chỉ gồm **2 Collection mới** trên DB `suachualaptop24h` cùng hợp đồng tích hợp với các Collection sẵn có, đảm bảo cơ chế bắn đồng thời 3 đợt (`3km -> 7km -> 10km`) và chống xung đột nguyên tử 100% trên MongoDB Standalone.

---

## 1. Kiến trúc Kết nối Database & Ánh xạ từ Sơ đồ FDD (Bước 4)

### 1.1. Mô hình Kết nối 2 Database Vật lý
Hệ thống `Project-FixNow` kết nối vào cụm MongoDB hiện hữu của 24h Group theo đúng mô hình đang chạy trên `24hgroup_noibo`:
1. **Kết nối chính (`MONGODB_URI_HETHONG24H` ➔ Database vật lý `suachualaptop24h`):**
   - Đặt **2 Collection mới**: `'EmployeesAvailability'` và `'DispatchSession'`.
   - Truy cập trực tiếp trên cùng kết nối tới các Collection sẵn có: `'Schedule'`, `'CountSchedule'`, `'Employee'`, `'GroupUser'`, `'Branch'`, `'EmployeeLatestLocation'`, `'User'`.
2. **Kết nối phụ xác thực & phân quyền (`MONGODB_URI` ➔ Database vật lý `group24h` — `Read-only`):**
   - Đọc bảng `'UserToken'` để xác thực phiên đăng nhập của nhân viên.
   - Đọc bảng `'Permission'` / `'Function'` để kiểm tra quyền Quản trị viên.

### 1.2. Bảng Ánh xạ từ Nhánh Cấp 2 FDD sang Danh sách Collection

| Mã FDD | Tên Chức năng Cấp 2 | Loại Ánh xạ | Collection Mới (`suachualaptop24h`) | Collection Sẵn có Liên đới |
|:---:|---|---|---|---|
| **`FDD-01`** | Thiết lập danh sách nhân viên nhận đơn | Thực thể cấu hình trạng thái nhân sự độc lập (`1–1` với `Employee`) | **`EmployeesAvailability`** | *Read:* `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` |
| **`FDD-02`** | Bật tắt trạng thái trực nhận đơn | Cập nhật thuộc tính `is_available` trên cùng thực thể `EmployeesAvailability` | **`EmployeesAvailability`** | *Read:* `UserToken`, `Employee` |
| **`FDD-03`** | Tiếp nhận đơn tại nhà hợp lệ | Phiên điều phối & lưu vết chia đơn (`1–1` với `Schedule`) | **`DispatchSession`** | *Read/Update:* `Schedule`, `Branch`, `User` |
| **`FDD-04`** | Điều phối bắn đơn đồng thời 3 đợt | Quét 3 đợt bán kính (`3/7/10km`), lọc KTV bận & bắn đồng thời theo `OFFER_TIMEOUT_MS` | **`DispatchSession`**, **`EmployeesAvailability`** | *Read:* `EmployeeLatestLocation`, `Schedule`<br>*Update:* `Schedule` |
| **`FDD-05`** | Phản hồi thông báo nhận đơn | Khóa Mutex KTV + CAS `DispatchSession` chống xung đột & ghi kết quả vào `Schedule` | **`DispatchSession`**, **`EmployeesAvailability`** | *Read:* `UserToken`, `Employee`, `GroupUser`<br>*Update:* `Schedule`, `CountSchedule` |
| **`FDD-06`** | Hủy nhận đơn và bắn lại | Hoàn trả `Schedule`, ghi `canceled_employee_ids` & bắn lại ngay / chờ mở ca `08:00` | **`DispatchSession`** | *Read:* `UserToken`, `Employee`<br>*Update:* `Schedule`, `CountSchedule` |

---

## 2. Sơ đồ Quan hệ Thực thể (ERD — Mới & Tích hợp Sẵn có)

```mermaid
%%{init: { 'theme': 'dark', 'themeVariables': { 'fontSize': '13px' } }}%%
erDiagram
    Employee ||--o| EmployeesAvailability : "1-1 employee_id"
    Employee ||--o| EmployeeLatestLocation : "1-1 employee_id"
    GroupUser ||--o{ Employee : "1-N ID_GroupUser"
    Branch ||--o{ Employee : "1-N ID_Branch"
    Branch ||--o{ Schedule : "1-N ID_Branch"
    Schedule ||--o| DispatchSession : "1-1 schedule_id"
    Employee ||--o{ UserToken : "1-N employee_id (DB group24h)"
    GroupUser ||--o{ Permission : "1-N groupUserId (DB group24h)"

    EmployeesAvailability {
        ObjectId _id PK
        ObjectId employee_id UK
        Boolean is_available
        ObjectId claiming_schedule_id
        Date claiming_until
        Date createdAt
        Date updatedAt
    }

    DispatchSession {
        ObjectId _id PK
        ObjectId schedule_id UK
        GeoJSON customer_location
        Number current_round
        Number current_radius_km
        Array candidate_ids
        Array current_offer_employee_ids
        Array rejected_employee_ids
        Array tried_employee_ids
        Array canceled_employee_ids
        Date current_expired_at
        String dispatch_status
        ObjectId assigned_employee_id
        Date createdAt
        Date updatedAt
    }
```

---

## 3. Bảng Đặc tả 4 Cột cho 2 Collection Mới (DB `suachualaptop24h`)

### 3.1. Collection 1: `EmployeesAvailability` *(Danh sách động KTV nhận đơn tại nhà & Khóa Mutex nhận đơn)*
- **Khai báo Mongoose:** `{ collection: 'EmployeesAvailability', timestamps: true }`
- **Mục đích:** Lưu danh sách nhân viên thuộc đội nhận đơn sửa tại nhà, trạng thái sẵn sàng (`is_available`) và khóa Mutex ngắn hạn (`10s` TTL) để chống tuyệt đối trường hợp 1 KTV bấm nhận 2 đơn đồng thời ở cùng một mili-giây.

| field | type | required | des |
|---|---|---|---|
| _id | ObjectId | true | `_id` hệ thống tự sinh |
| employee_id | ObjectId, unique, Index | true | Khóa ngoại tham chiếu `Employee._id` (mỗi nhân viên trong đội nhận đơn chỉ có duy nhất 1 bản ghi) |
| is_available | Boolean, Index | true, default: false | Trạng thái đang bật nhận đơn thực tế (`true`: Đang bật sẵn sàng nhận đơn, `false`: Tạm tắt nghỉ/bận) |
| claiming_schedule_id | ObjectId | default: null | Mã `Schedule._id` đang được KTV này thực hiện thao tác chốt nhận nguyên tử (tự giải phóng về `null` ngay trong khối `finally`) |
| claiming_until | Date | default: null | Mốc hết hạn tự động (TTL `10s`) của khóa Mutex `claiming_schedule_id`, phòng hờ tiến trình tắt đột ngột giữa chừng |
| createdAt | Date | true, default: Date.now | Thời điểm khởi tạo bản ghi (`timestamps: true`) |
| updatedAt | Date | true, default: Date.now | Thời điểm cập nhật bản ghi gần nhất (`timestamps: true`) |

**Cấu hình Index cho `EmployeesAvailability`:**
1. `{ employee_id: 1 }` — `unique: true` (Đảm bảo quan hệ `1–1` với `Employee` và làm nền cho khóa Mutex theo từng KTV).
2. `{ is_available: 1 }` — Tối ưu lọc nhanh danh sách KTV đang bật nhận đơn ở `FDD-04`.

---

### 3.2. Collection 2: `DispatchSession` *(Phiên điều phối bắn đồng thời 3 đợt & Lưu vết chia đơn)*
- **Khai báo Mongoose:** `{ collection: 'DispatchSession', timestamps: true }`
- **Mục đích:** Quản lý trạng thái bắn đơn đồng thời (Broadcast) theo 3 đợt bán kính mở rộng (`3km -> 7km -> 10km`), khóa nguyên tử người nhận đầu tiên, lưu vết các KTV đã từ chối / đã hủy đơn để bắn lại không trùng lặp.

| field | type | required | des |
|---|---|---|---|
| _id | ObjectId | true | `_id` hệ thống tự sinh |
| schedule_id | ObjectId, unique, Index | true | Khóa ngoại tham chiếu `Schedule._id` (`unique` chặn cứng việc khởi tạo trùng 2 phiên điều phối cho cùng 1 đơn lịch) |
| customer_location | GeoJSON Point, 2dsphere Index | default: undefined | Tọa độ GPS khách hàng sau Geocoding từ `Schedule.PositionUser`: `{ type: 'Point', coordinates: [longitude, latitude] }` *(Kinh độ trước, Vĩ độ sau)* |
| current_round | Number, Index | default: 0 | Số thứ tự đợt bắn hiện tại (`0`: Chưa bắn hoặc đơn hủy ngoài giờ đang chờ mở ca `08:00` sáng bắn lại; `1`: Đợt 1 `3km`; `2`: Đợt 2 `7km`; `3`: Đợt 3 `10km`) |
| current_radius_km | Number | default: null | Bán kính quét (km) của đợt hiện tại (VD: `3`, `7`, `10`) |
| candidate_ids | Array\<ObjectId\> | true, default: [ ] | Danh sách `Employee._id` các KTV đủ điều kiện tìm được ở đợt hiện tại, sắp xếp theo khoảng cách Haversine từ gần đến xa |
| current_offer_employee_ids | Array\<ObjectId\>, Index | true, default: [ ] | Danh sách toàn bộ KTV đang cùng nhận popup đếm ngược đồng thời ở đợt hiện tại (`[]` khi chưa bắn hoặc phiên đã kết thúc) |
| rejected_employee_ids | Array\<ObjectId\> | true, default: [ ] | Danh sách KTV đã bấm *Bỏ qua (`REJECT`)* trong đợt hiện tại (khi tất cả `current_offer_employee_ids` đều nằm trong mảng này, hệ thống chuyển sớm sang đợt kế tiếp) |
| tried_employee_ids | Array\<ObjectId\> | true, default: [ ] | Tích lũy các KTV đã từng được bắn qua các đợt của chu kỳ hiện tại (để Đợt 2 `7km`, Đợt 3 `10km` không bắn lặp người đã bỏ qua/hết giờ ở Đợt 1) |
| canceled_employee_ids | Array\<ObjectId\> | true, default: [ ] | Danh sách các KTV đã nhận đơn này nhưng sau đó bấm **Hủy nhận đơn** (`FDD-06`), dùng để loại trừ không bắn ngược lại cho chính người vừa hủy |
| current_expired_at | Date, Index | default: null | Thời điểm hết hạn đếm ngược (`now + OFFER_TIMEOUT_MS`) của đợt bắn đồng thời hiện tại |
| dispatch_status | Enum (String), Index | true, enum: ['SEARCHING', 'ASSIGNED_EMPLOYEE', 'KEPT_AT_BRANCH'], default: 'SEARCHING' | Trạng thái điều phối của phiên (`'SEARCHING'`: Đang quét/chờ KTV nhận, `'ASSIGNED_EMPLOYEE'`: Đã có KTV nhận đơn, `'KEPT_AT_BRANCH'`: Lỗi Geocoding hoặc hết 3 đợt không ai nhận — đơn về cơ sở) |
| assigned_employee_id | ObjectId | default: null | Mã `Employee._id` của KTV đang phụ trách đơn (`null` khi chưa có ai nhận hoặc vừa hủy đơn để bắn lại) |
| createdAt | Date | true, default: Date.now | Thời điểm khởi tạo phiên chia đơn (`timestamps: true`) |
| updatedAt | Date | true, default: Date.now | Thời điểm cập nhật phiên gần nhất (`timestamps: true`) |

**Cấu hình Index cho `DispatchSession`:**
1. `{ schedule_id: 1 }` — `unique: true` (Chặn tuyệt đối 1 đơn chạy 2 phiên song song).
2. `{ customer_location: '2dsphere' }` — `sparse: true` (Hỗ trợ truy vấn không gian MongoDB mà không lỗi khi `customer_location` rỗng).
3. `{ dispatch_status: 1, current_offer_employee_ids: 1, current_expired_at: 1 }` — Compound Multikey Index phục vụ `GET /current-offer` và rút KTV vừa nhận đơn khỏi các phiên `SEARCHING` khác trong `< 1ms`.
4. `{ dispatch_status: 1, current_round: 1, current_expired_at: 1 }` — Compound Index phục vụ thu hồi đợt hết hạn và vớt các phiên hủy ngoài giờ (`current_round = 0`) lúc mở ca `08:00` sáng.

---

## 4. Cơ chế Chống Xung đột 3 Lớp trên MongoDB Standalone (Không cần Replica Set Transaction)

1. **Lớp 1 — Chặn 1 KTV nhận 2 đơn cùng lúc (Mutex trên `EmployeesAvailability` + Kiểm tra đơn bận trong ngày):**
   - Trước khi xử lý `ACCEPT`, hệ thống chiếm khóa nguyên tử trên `EmployeesAvailability` (`employee_id` unique) với `claiming_until = now + 10s`. Nếu cùng mili-giây đó KTV bấm nhận ở 1 đơn thứ 2, request thứ 2 không lấy được khóa và bị chặn ngay bằng `409 TECHNICIAN_BUSY`.
   - Ngay bên trong khóa, hệ thống kiểm tra trên bảng `Schedule` (tận dụng index có sẵn `ID_Employee.Id_1_Status_1`): nếu KTV đã có đơn sửa tại nhà (`Type = 1`) với `DateScheduled` trong ngày hôm nay (giờ VN) đang ở trạng thái `"Nhân viên kiểm tra"` hoặc `"Đang sửa"` ➔ từ chối `409 TECHNICIAN_BUSY`.
2. **Lớp 2 — Chặn nhiều KTV cùng nhận 1 đơn (CAS Winner-Takes-All trên `DispatchSession`):**
   - Trong đợt bắn đồng thời, khi `N` KTV cùng bấm `ACCEPT` cách nhau vài mili-giây, lệnh `DispatchSession.findOneAndUpdate` khớp đồng thời:
     `{ _id: sessionId, dispatch_status: 'SEARCHING', current_round, current_offer_employee_ids: empId, rejected_employee_ids: { $ne: empId }, current_expired_at: { $gt: now } }`
     và cập nhật ngay sang `{ dispatch_status: 'ASSIGNED_EMPLOYEE', assigned_employee_id: empId, current_offer_employee_ids: [], current_expired_at: null }`.
   - Nhờ khóa cấp độ document của WiredTiger, **chỉ duy nhất 1 KTV đầu tiên thắng đơn**; tất cả các KTV bấm sau nhận `409 ORDER_ALREADY_TAKEN` và nhận Socket `dispatch:offer_expired` (`reason: 'TAKEN_BY_OTHER'`) để tự đóng popup tức thì.
3. **Lớp 3 — Chặn xung đột với Lễ tân cơ sở gán tay trên hệ thống cũ (`Schedule`):**
   - Cập nhật `Schedule` với điều kiện `{ _id: scheduleId, Status: 'Đặt lịch thành công', ID_Employee: [] }`. Nếu đúng tích tắc đó cơ sở vừa gán tay trên Web cũ, hệ thống hoàn trả phiên về `KEPT_AT_BRANCH` và đóng toàn bộ popup của đợt.

---

## 5. Đặc tả Hợp đồng Tích hợp với các Collection Sẵn có (Không sửa Schema gốc)

### 5.1. Trên Database `suachualaptop24h`

| Collection sẵn có | Chế độ truy cập | Các trường sử dụng & Quy tắc tích hợp bắt buộc |
|---|:---:|---|
| **`Schedule`** | `Read` & `Update` | • **Điều kiện lấy đơn (`FDD-03`):** `Type == 1`, `Status == "Đặt lịch thành công"`, `ID_Employee` rỗng, đang trong ca `08:00 - 19:00` VN và `DateScheduled` thuộc `[19:00 hôm qua .. min(now + DISPATCH_LEAD_TIME_MINUTES, 19:00 hôm nay))`.<br>• **Điều kiện lọc KTV đang bận (`FDD-04`, `FDD-05`):** Sử dụng index `ID_Employee.Id_1_Status_1` để tìm KTV có đơn `Type == 1`, `DateScheduled` trong ngày hôm nay và `Status` thuộc `["Nhân viên kiểm tra", "Đang sửa"]`.<br>• **Cập nhật khi KTV nhận đơn (`FDD-05`):** Ghi `ID_Employee: [{ Id, Name, Phone, Image, WorkPlace }]`, đổi `Status: "Nhân viên kiểm tra"`, `$push` `HistoryAction`.<br>• **Cập nhật khi KTV hủy nhận đơn (`FDD-06`):** Chỉ khi `Status == "Nhân viên kiểm tra"` và đúng KTV đứng tên ➔ đặt `ID_Employee: []`, trả `Status: "Đặt lịch thành công"`, `$push` `HistoryAction` kèm lý do hủy. |
| **`CountSchedule`** | `Update` | Đồng bộ lại bộ đếm đơn theo trạng thái trong ngày của KTV cả khi KTV **Nhận đơn** lẫn khi KTV **Hủy nhận đơn**. |
| **`Employee`** | `Read-only` | Đọc `_id`, `FullName`, `Phone`, `Image`, `ID_Branch`, `ID_GroupUser`, `Status`, `unsign_search`. |
| **`GroupUser`** | `Read-only` | Đọc `_id`, `Name` theo `Employee.ID_GroupUser` để điền trường `WorkPlace` vào `Schedule.ID_Employee`. |
| **`Branch`** | `Read-only` | Đọc `_id`, `Name`, `Map_Address`, `Active` để suy ra tỉnh/thành hỗ trợ Geocoding và hiển thị tên cơ sở trên popup đơn. |
| **`EmployeeLatestLocation`** | `Read-only` | Đọc `employee_id`, `latitude`, `longitude`, `last_updated` (`last_updated >= now - GPS_ONLINE_MINUTES`). |

### 5.2. Trên Database `group24h`

| Collection sẵn có | Chế độ truy cập | Các trường sử dụng & Quy tắc tích hợp bắt buộc |
|---|:---:|---|
| **`UserToken`** | `Read-only` | Đọc `_id`, `token`, `employee_id`, `status: 'active'` để xác thực Header `token` / `Authorization: Bearer <token>` / Cookie `token`. |
| **`Permission`** | `Read-only` | Đọc `groupUserId`, `functionId` / `functionCode`, `active`, `isDeny` theo middleware phân quyền của `24hgroup_noibo`. |
