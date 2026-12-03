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
> **Mục đích:** Chuyển đổi trực tiếp 5 chức năng Cấp 2 (`FDD-01` ➔ `FDD-05`) sang thiết kế Database tối giản chỉ gồm **2 Collection mới** trên DB `suachualaptop24h` cùng hợp đồng tích hợp với các Collection sẵn có, đảm bảo khóa kép nguyên tử chống đụng độ khi nhiều đơn và nhiều kỹ thuật viên hoạt động cùng khu vực.

---

## 1. Kiến trúc Kết nối Database & Ánh xạ từ Sơ đồ FDD (Bước 4)

### 1.1. Mô hình Kết nối 2 Database Vật lý
Hệ thống `Project-FixNow` kết nối vào cụm MongoDB hiện hữu của 24h Group theo đúng mô hình đang chạy trên `24hgroup_noibo`:
1. **Kết nối chính (`MONGODB_URI_HETHONG24H` ➔ Database vật lý `suachualaptop24h`):**
   - Đặt **2 Collection mới** của `Project-FixNow`: `'EmployeesAvailability'` và `'DispatchSession'`.
   - Truy cập trực tiếp trên cùng kết nối (hỗ trợ `$lookup` / Aggregation nhanh) tới các Collection sẵn có: `'Schedule'`, `'CountSchedule'`, `'Employee'`, `'GroupUser'`, `'Branch'`, `'EmployeeLatestLocation'`.
2. **Kết nối phụ xác thực & phân quyền (`MONGODB_URI` ➔ Database vật lý `group24h` — `Read-only`):**
   - Đọc bảng `'UserToken'` để xác thực phiên đăng nhập của nhân viên.
   - Đọc bảng `'Permission'` (`groupUserId` + `functionCode`) để kiểm tra quyền Quản trị viên (`FIXNOW_MANAGE_TECHNICIANS`).

### 1.2. Bảng Ánh xạ từ Nhánh Cấp 2 FDD sang Danh sách Collection

| Mã FDD | Tên Chức năng Cấp 2 | Loại Ánh xạ (theo `1_fdd_to_database_mapping.md`) | Collection Mới (`suachualaptop24h`) | Collection Sẵn có Liên đới |
|:---:|---|---|---|---|
| **`FDD-01`** | Thiết lập danh sách nhân viên nhận đơn | Thực thể cấu hình trạng thái nhân sự độc lập (`1–1` với `Employee`) | **`EmployeesAvailability`** | *Read:* `Permission`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` |
| **`FDD-02`** | Bật tắt trạng thái trực nhận đơn | Cập nhật thuộc tính `is_available` trên cùng thực thể `EmployeesAvailability` *(không tách bảng mới)* | **`EmployeesAvailability`** | *Read:* `UserToken`, `Employee` |
| **`FDD-03`** | Tiếp nhận yêu cầu chia đơn | Phiên điều phối & lưu vết chia đơn (`1–1` với `Schedule`) | **`DispatchSession`** | *Read/Update:* `Schedule` |
| **`FDD-04`** | Điều phối bắn đơn xoay vòng 30s | Đọc/cập nhật hàng đợi phiên & khóa nguyên tử 30s trên KTV | **`DispatchSession`**, **`EmployeesAvailability`** | *Read:* `EmployeeLatestLocation`, `Employee`<br>*Update:* `Schedule` |
| **`FDD-05`** | Phản hồi thông báo nhận đơn 30s | Mở khóa 30s KTV, chốt phiên & ghi kết quả thẳng vào `Schedule` | **`DispatchSession`**, **`EmployeesAvailability`** | *Read:* `UserToken`, `Employee`, `GroupUser`<br>*Update:* `Schedule`, `CountSchedule` |

> **Giải thích không dùng trường `ID` (mã nghiệp vụ chữ-số):** Theo quy tắc tại `3_db_field_conventions.md`, cả `EmployeesAvailability` (bảng cấu hình gắn `1–1` qua `employee_id` unique) và `DispatchSession` (bảng phiên điều phối gắn `1–1` qua `schedule_id` unique) đều không phải chứng từ in ấn/đối soát kế toán nên **không sinh trường `ID` dư thừa**.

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
        Date createdAt
        Date updatedAt
    }

    DispatchSession {
        ObjectId _id PK
        ObjectId schedule_id UK
        GeoJSON customer_location
        Array candidate_ids
        Array tried_employee_ids
        ObjectId current_employee_id
        Date current_expired_at
        String dispatch_status
        ObjectId assigned_employee_id
        Date createdAt
        Date updatedAt
    }
```

---

## 3. Bảng Đặc tả 4 Cột cho 2 Collection Mới (DB `suachualaptop24h`)

### 3.1. Collection 1: `EmployeesAvailability` *(Danh sách động KTV nhận đơn tại nhà)*
- **Khai báo Mongoose:** `{ collection: 'EmployeesAvailability', timestamps: true }`
- **Mục đích:** Lưu danh sách nhân viên thuộc đội nhận đơn sửa tại nhà (có mặt trong bảng = được phép nhận đơn, xóa khỏi bảng = gỡ khỏi đội) và trạng thái đang bật nhận đơn (`is_available`). Không lưu trùng thông tin khóa 30s với `DispatchSession`.

| field | type | required | des |
|---|---|---|---|
| _id | ObjectId | true | _id hệ thống tự sinh |
| employee_id | ObjectId, unique, Index | true | Khóa ngoại tham chiếu `Employee._id` (mỗi nhân viên trong đội nhận đơn chỉ có 1 bản ghi) |
| is_available | Boolean, Index | true, default: false | Trạng thái đang bật nhận đơn thực tế (`true`: Đang bật sẵn sàng nhận đơn, `false`: Tạm tắt nghỉ/bận) |
| createdAt | Date | true, default: Date.now | Thời điểm khởi tạo bản ghi (`timestamps: true`) |
| updatedAt | Date | true, default: Date.now | Thời điểm cập nhật bản ghi gần nhất (`timestamps: true`) |

**Cấu hình Index cho `EmployeesAvailability`:**
1. `{ employee_id: 1 }` — `unique: true` (Đảm bảo quan hệ `1–1` với `Employee`).
2. `{ is_available: 1 }` — Tối ưu lọc các KTV đang bật nhận đơn ở `FDD-04`.

---

### 3.2. Collection 2: `DispatchSession` *(Phiên điều phối & Lưu vết chia đơn)*
- **Khai báo Mongoose:** `{ collection: 'DispatchSession', timestamps: true }`
- **Mục đích:** Giữ trạng thái phiên xoay vòng 30 giây cho từng đơn `Schedule`, chặn tuyệt đối 1 đơn tạo 2 phiên trùng hoặc gửi cho 2 KTV cùng lúc, và lưu vết lâu dài lịch sử điều phối (`candidate_ids`, `tried_employee_ids`, `assigned_employee_id`, `dispatch_status`) để tra cứu/đối soát log khi cần.

| field | type | required | des |
|---|---|---|---|
| _id | ObjectId | true | _id hệ thống tự sinh |
| schedule_id | ObjectId, unique, Index | true | Khóa ngoại tham chiếu `Schedule._id` (`unique` chặn cứng việc kích hoạt trùng 2 luồng bắn cho cùng 1 đơn lịch) |
| customer_location | GeoJSON Point, 2dsphere Index | default: null | Tọa độ GPS khách hàng sau Geocoding từ `Schedule.PositionUser` theo chuẩn MongoDB: `{ type: 'Point', coordinates: [longitude, latitude] }` *(lưu ý: Kinh độ trước, Vĩ độ sau)* |
| candidate_ids | Array\<ObjectId\> | true, default : [ ] | Danh sách `Employee._id` các KTV thỏa điều kiện trong bán kính tại thời điểm quét, đã sắp xếp theo khoảng cách Haversine từ gần đến xa |
| tried_employee_ids | Array\<ObjectId\> | true, default : [ ] | Danh sách `Employee._id` các KTV đã được bắn thông báo trong phiên này (dùng để lấy ứng viên kế tiếp, chống bắn lặp) |
| current_employee_id | ObjectId, Partial Unique Index | true, default: null | Mã `Employee._id` duy nhất đang giữ lượt đếm ngược 30 giây hiện tại của đơn (`null` khi chưa bắn hoặc phiên đã kết thúc) |
| current_expired_at | Date, Index | true, default: null | Thời điểm hết hạn 30 giây của lượt bắn hiện tại (`current_employee_id`) |
| dispatch_status | Enum (String), Index | true, enum: ['SEARCHING', 'ASSIGNED_EMPLOYEE', 'KEPT_AT_BRANCH'], default: 'SEARCHING' | Trạng thái điều phối của phiên (`'SEARCHING'`: Đang xoay vòng tìm KTV, `'ASSIGNED_EMPLOYEE'`: Đã có KTV bấm nhận thành công, `'KEPT_AT_BRANCH'`: Lỗi Geocoding hoặc hết danh sách không ai nhận — giữ đơn tại cơ sở) |
| assigned_employee_id | ObjectId | true, default: null | Mã `Employee._id` của KTV đã bấm Nhận đơn thành công (`null` nếu chưa ai nhận) |
| createdAt | Date | true, default: Date.now | Thời điểm khởi tạo phiên chia đơn (`timestamps: true`) |
| updatedAt | Date | true, default: Date.now | Thời điểm cập nhật phiên gần nhất (`timestamps: true`) |

**Cấu hình Index cho `DispatchSession`:**
1. `{ schedule_id: 1 }` — `unique: true` (Chặn tuyệt đối 1 đơn chạy 2 phiên song song).
2. `{ current_employee_id: 1 }` — **`Partial Unique Index`** (`unique: true`, `partialFilterExpression: { dispatch_status: 'SEARCHING', current_employee_id: { $type: 'objectId' } }`) ➔ Đảm bảo ở cùng 1 thời điểm, 1 KTV chỉ có thể giữ lượt đếm ngược 30s của **tối đa 1 đơn**.
3. `{ customer_location: '2dsphere' }` — **`2dsphere Index`** (hỗ trợ truy vấn không gian `$geoNear` / `$nearSphere` trên MongoDB; lưu ý chỉ gán `customer_location` khi Geocoding thành công, bỏ trống `null` hoặc `undefined` nếu lỗi Geocoding để không lỗi `2dsphere` index).
4. `{ dispatch_status: 1, current_expired_at: 1 }` — Compound Index phục vụ quét thu hồi các lượt quá hạn 30s (khi Timer nổ hoặc Server vừa khởi động lại).

---

## 4. Cơ chế Khóa Nguyên tử (`Partial Unique Index`) & Toàn vẹn Tham chiếu

### 4.1. Giải quyết bài toán Nhiều đơn & Nhiều KTV cùng khu vực (Thuần MongoDB, Không lưu trùng 2 bảng)
1. **Khóa 1 — Chặn 1 KTV bị bắn 2 đơn cùng lúc bằng `Partial Unique Index` (`FDD-04`):**
   - Trước khi chọn KTV `empId`, hệ thống lọc KTV đang bật `is_available: true` trong `EmployeesAvailability` và loại trừ những `current_employee_id` đang bận giữ phiên `SEARCHING` (`current_expired_at > now`) trong `DispatchSession`.
   - Khi gán lượt 30s cho `empId`, thực hiện ghi thẳng vào `DispatchSession`:
   ```javascript
   const now = new Date();
   const lockUntil = new Date(now.getTime() + timeoutSeconds * 1000);

   try {
     await DispatchSession.findOneAndUpdate(
       { schedule_id: scheduleId, dispatch_status: 'SEARCHING' },
       {
         $set: { current_employee_id: empId, current_expired_at: lockUntil },
         $addToSet: { tried_employee_ids: empId }
       },
       { new: true }
     ).lean();
   } catch (err) {
     if (err.code === 11000) {
       // KTV empId vừa bị 1 đơn khác ở cùng khu vực chiếm trước 1 mili-giây
       // -> Bỏ qua empId và thử ứng viên kế tiếp trong candidate_ids ngay!
     }
   }
   ```
   - MongoDB Engine đảm bảo **100% không Race Condition** mà không cần Redis và không cần lưu trùng khóa sang `EmployeesAvailability`.
2. **Khóa 2 — Chặn 2 người nhận trùng 1 đơn & Giải phóng ngay sau phản hồi (`FDD-05`):**
   - Khi KTV bấm **Nhận đơn (`accept`)**:
     1. Chốt phiên nguyên tử trên `DispatchSession` với điều kiện `{ schedule_id, dispatch_status: 'SEARCHING', current_employee_id: empId, current_expired_at: { $gt: now } }` ➔ `$set: { dispatch_status: 'ASSIGNED_EMPLOYEE', assigned_employee_id: empId, current_employee_id: null, current_expired_at: null }`.
     2. Cập nhật nguyên tử bảng gốc `Schedule` với điều kiện `{ _id: scheduleId, Status: 'Đặt lịch thành công', ID_Employee: { $size: 0 } }` (chống xung đột nếu đúng giây đó Quản lý cơ sở vừa gán tay trên web cũ).
     3. Vì `dispatch_status` đã chuyển sang `'ASSIGNED_EMPLOYEE'` và `current_employee_id = null`, **Partial Unique Index tự động nhả khóa `empId` ngay lập tức**, cho phép KTV tiếp tục nhận đơn mới nếu không tự tắt `is_available`.
   - Khi KTV bấm **Bỏ qua (`reject`)** hoặc **Hết 30 giây (`timeout`)**:
     - Gán `{ current_employee_id: null, current_expired_at: null }` trên `DispatchSession` (nhả khóa KTV cũ) và xoay sang ứng viên tiếp theo trong `candidate_ids`.

### 4.2. Quy tắc Toàn vẹn Tham chiếu & Thao tác Xóa trên `EmployeesAvailability` (`4_db_referential_integrity.md`)
- **Trên `EmployeesAvailability`:** Không có bảng nào giữ khóa ngoại trỏ tới `EmployeesAvailability._id` (`DispatchSession` chỉ tham chiếu tới `Employee._id`). Do đó khi Quản trị viên muốn gỡ 1 KTV khỏi đội nhận đơn tại nhà thì **xóa thẳng (`DELETE`) bản ghi đó khỏi `EmployeesAvailability`**; đồng thời kiểm tra `DispatchSession` xem KTV vừa xóa có đang giữ `current_employee_id` của đơn `SEARCHING` nào không — nếu có thì nhả `current_employee_id = null` và chuyển đơn đó sang KTV kế tiếp ngay.
- **Kiểm tra khóa ngoại khi `POST / PUT`:** Mọi `employee_id` truyền vào `FDD-01` phải kiểm tra tồn tại trong bảng `Employee` (`Status !== 'deleted'`); nếu không tồn tại trả `404 NOT_FOUND`.

---

## 5. Đặc tả Hợp đồng Tích hợp với các Collection Sẵn có (Không sửa Schema gốc)

### 5.1. Trên Database `suachualaptop24h`

| Collection sẵn có | Chế độ truy cập | Các trường sử dụng & Quy tắc tích hợp bắt buộc |
|---|:---:|---|
| **`Schedule`** | `Read` & `Update` | • **Điều kiện đọc để kích hoạt (`FDD-03`):** `_id`, `Type` (hoặc `type` == `1`), `Status == "Đặt lịch thành công"`, `ID_Employee` rỗng (`[]`), `PositionUser` (địa chỉ khách), `ID_Branch`, `Name`, `Phone`.<br>• **Cập nhật khi KTV bấm Nhận (`FDD-05`):** Ghi đúng cấu trúc legacy:<br>  - `ID_Employee`: `[{ Id: String(emp._id), Name: emp.FullName, Phone: emp.Phone, Image: emp.Image, WorkPlace: groupUser?.Name \|\| "" }]`<br>  - `Status`: `"Nhân viên kiểm tra"`<br>  - `$push` `HistoryAction`: `"HH:mm DD/MM/YYYY Nhân viên <FullName> nhận đơn điều phối tự động"`<br>• **Cập nhật khi không ai nhận / lỗi Geocoding:** Giữ nguyên `ID_Employee: []`, `Status: "Đặt lịch thành công"`, `ID_Branch` ban đầu; chỉ `$push` 1 dòng ghi chú vào `HistoryAction`. |
| **`CountSchedule`** | `Update` | Khi gán KTV thành công vào `Schedule`, tăng bộ đếm lịch của nhân viên tương ứng với logic `ModelCountSchedule.updateCount` hiện hữu để đồng bộ badge trên App/Web cũ. |
| **`Employee`** | `Read-only` | Đọc `_id`, `FullName`, `Phone`, `Image`, `ID_Branch`, `ID_GroupUser`, `Status`, `unsign_search` để hiển thị danh sách setup KTV (`FDD-01`) và đóng gói object `Schedule.ID_Employee` (`FDD-05`). |
| **`GroupUser`** | `Read-only` | Đọc `_id`, `Name` theo `Employee.ID_GroupUser` để điền trường `WorkPlace` vào `Schedule.ID_Employee` và lọc theo nhóm chức danh ở màn hình `FDD-01`. |
| **`Branch`** | `Read-only` | Đọc `_id`, `Name`, `Active` để lọc nhân viên theo cơ sở trên màn hình `FDD-01`. |
| **`EmployeeLatestLocation`** | `Read-only` | Đọc `employee_id`, `latitude`, `longitude`, `last_updated`. Chỉ coi là **Online GPS** khi `Date.now() - new Date(last_updated).getTime() <= GPS_ONLINE_MINUTES * 60 * 1000` (mặc định `15 phút`). |

### 5.2. Trên Database `group24h`

| Collection sẵn có | Chế độ truy cập | Các trường sử dụng & Quy tắc tích hợp bắt buộc |
|---|:---:|---|
| **`UserToken`** | `Read-only` | Đọc `_id`, `token`, `employee_id`, `status: 'active'` để xác thực Header `token` / `Authorization: Bearer <token>` / Cookie `token` giống hệt `24hgroup_noibo`. |
| **`Permission`** | `Read-only` | Đọc `groupUserId` (khớp `Employee.ID_GroupUser`), `functionCode: 'FIXNOW_MANAGE_TECHNICIANS'`, `active`, `isDeny` theo đúng logic middleware `authorization` của `24hgroup_noibo` để phân quyền cho `FDD-01`. |
