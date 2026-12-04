# BƯỚC 6: ĐẶC TẢ RESTFUL API — PHÂN HỆ 2: QUẢN LÝ ĐIỀU PHỐI VÀ NHẬN ĐƠN 30S

> **Đầu vào:**
> - [Bước 4 — Sơ đồ Phân rã Chức năng FDD & Ma trận RBAC (`md/analysis/4-fdd-and-rbac.md`)](./4-fdd-and-rbac.md)
> - [Bước 5 — Thiết kế Database & Bảng Đặc tả 4 Cột (`md/analysis/db/5-database-design.md`)](./db/5-database-design.md)
>
> **Chuẩn áp dụng:**
> - [api_doc_and_postman_standard.md](../../.agents/rules/4-api/api_doc_and_postman_standard.md)
> - [restful_uri_and_methods.md](../../.agents/rules/4-api/restful_uri_and_methods.md)
> - [request_payload_and_query.md](../../.agents/rules/4-api/request_payload_and_query.md)
> - [response_success_rules.md](../../.agents/rules/4-api/response_success_rules.md)
> - [error_codes_and_flow.md](../../.agents/rules/4-api/error_codes_and_flow.md)
>
> **Phạm vi tài liệu:** Đặc tả chi tiết **4 RESTful API của Phân hệ 2 (`FDD-03`, `FDD-04`, `FDD-05`)** thuộc microservice `services/schedule_dispatch` trong `24hgroup_noibo`, giữ nguyên 100% cấu trúc Database & Enum từ Bước 5. *(Phân hệ 1 thuộc nhánh `/api/v1/schedule-dispatches/employees` do thành viên khác trong nhóm phụ trách).*

---

## Phần 0 — Kịch bản Luồng gọi API Thực tế (FE-First & System Sequence Scenarios)

### Kịch bản 1: Tách 2 bước Khởi tạo Phiên (`API 1`) ➔ Kích hoạt Vòng bắn 30s & Bắn lại 5p/10p (`API 2`)
```mermaid
sequenceDiagram
    autonumber
    participant SYS24H as Hệ thống 24h / Cron / Web
    participant API as Microservice schedule_dispatch
    participant DB as MongoDB (suachualaptop24h)
    participant GEO as Geocoding (Nominatim/Photon)
    participant PUSH as Firebase FCM & Socket.IO

    Note over SYS24H,API: BƯỚC A — KHỞI TẠO PHIÊN & GEOCODING (ĐỨNG CHỜ)
    SYS24H->>API: POST /api/v1/schedule-dispatches/sessions { schedule_id }
    API->>DB: Kiểm tra Schedule (Type=1, Status='Đặt lịch thành công', ID_Employee=[])
    API->>GEO: Chuẩn hóa PositionUser & lấy tọa độ [lng, lat]
    alt Geocoding thành công
        API->>DB: Tạo DispatchSession (customer_location, dispatch_status='SEARCHING')
        API-->>SYS24H: 201 Created { data: DispatchSession }
    else Địa chỉ mơ hồ không phân giải được tọa độ
        API->>DB: Tạo DispatchSession (dispatch_status='KEPT_AT_BRANCH') + $push Schedule.HistoryAction
        API-->>SYS24H: 201 Created { data: DispatchSession (KEPT_AT_BRANCH) }
    end

    Note over SYS24H,PUSH: BƯỚC B — KÍCH HOẠT VÒNG BẮN 30S (LẦN ĐẦU HOẶC BẮN LẠI SAU 5P, 10P / ĐƠN KẸT)
    SYS24H->>API: POST /api/v1/schedule-dispatches/sessions/:schedule_id/rounds
    API->>DB: Kiểm tra Schedule chưa có KTV nhận & phiên không đang đếm ngược dở
    API-->>SYS24H: 202 Accepted { data: { schedule_id, status: "ROUND_STARTED" } }
    API->>DB: Quét mới EmployeesAvailability (is_available=true) + EmployeeLatestLocation (<=15p)
    API->>DB: Xếp gần -> xa vào candidate_ids, reset tried_employee_ids=[], khóa KTV gần nhất (Partial Unique Index)
    API->>PUSH: Bắn FCM (topic = employee_id) + Socket event 'dispatch:new_offer' (hạn 30s)
```

### Kịch bản 2: Kỹ thuật viên Mở App (từ FCM / Reload) & Phản hồi Nhận / Bỏ qua (`API 3` & `API 4`)
```mermaid
sequenceDiagram
    autonumber
    participant KTV as App / WebView Kỹ thuật viên
    participant API as Microservice schedule_dispatch
    participant DB as MongoDB (suachualaptop24h)
    participant PUSH as Firebase FCM & Socket.IO

    Note over KTV,DB: KTV BẤM THÔNG BÁO FCM MỞ APP HOẶC F5 TRANG GIỮA CHỪNG 30S
    KTV->>API: GET /api/v1/schedule-dispatches/sessions/current-offer (Header: token)
    API->>DB: Tìm DispatchSession (SEARCHING, current_employee_id = req.auth._id, current_expired_at > now)
    API->>DB: Đọc chi tiết khách & địa chỉ từ Schedule + Branch
    API-->>KTV: 200 OK { data: { schedule_id, customer_name, address, remaining_seconds, ... } }
    Note over KTV: Hiển thị Popup đếm ngược khớp số giây còn lại

    alt KTV bấm "Nhận đơn" (decision = ACCEPT)
        KTV->>API: PUT /api/v1/schedule-dispatches/sessions/:schedule_id/decision { decision: "ACCEPT" }
        API->>DB: Hủy Timer 30s, chốt DispatchSession -> ASSIGNED_EMPLOYEE, nhả current_employee_id = null
        API->>DB: Atomic Update Schedule (ID_Employee object 5 trường, Status='Nhân viên kiểm tra', HistoryAction) + CountSchedule
        API-->>KTV: 200 OK { data: { schedule_id, dispatch_status: "ASSIGNED_EMPLOYEE", assigned_employee_id } }
    else KTV bấm "Bỏ qua" (decision = REJECT)
        KTV->>API: PUT /api/v1/schedule-dispatches/sessions/:schedule_id/decision { decision: "REJECT" }
        API->>DB: Hủy Timer 30s, nhả current_employee_id = null
        API-->>KTV: 200 OK { data: { schedule_id, decision: "REJECT", message: "Đã bỏ qua lượt nhận đơn" } }
        API->>DB: Xoay ngay sang ứng viên kế tiếp trong candidate_ids \ tried_employee_ids
        API->>PUSH: Bắn FCM + Socket 30s cho KTV kế tiếp
    end
```

---

## 1. Quy ước Chung, Định tuyến Gateway & Ma trận Phân quyền (RBAC)

### 1.1. Quy ước Định tuyến qua Gateway `24hgroup_noibo`
- **Gateway Mount Prefix (`index.js`):** `app.use('/api/v1/schedule-dispatches', schedule_dispatch_proxy)` với `pathRewrite: { '^/api/v1/schedule-dispatches': '' }`.
- **Phân tách không gian URI giữa 2 Phân hệ trong cùng Microservice `services/schedule_dispatch`:**
  - **Phân hệ 1 (Dev 1 phụ trách):** `/api/v1/schedule-dispatches/employees/...` *(route nội bộ: `/employees/...`)*.
  - **Phân hệ 2 (Tài liệu này):** **`/api/v1/schedule-dispatches/sessions/...`** *(route nội bộ: `/sessions/...`)*.

### 1.2. Cơ chế Xác thực & Phân quyền
1. **Xác thực Kép cho Tác vụ Điều phối (`require_internal_or_auth` — Áp dụng cho API 1 & API 2):**
   - **Cách 1 (Server-to-Server / Cron bắn lại):** Gửi Header `x-api-key: <INTERNAL_API_KEY>`.
   - **Cách 2 (Nhân sự nội bộ thao tác trên Web):** Gửi `token` qua `req.headers.token`, `Authorization: Bearer <token>` hoặc `req.cookies.token` — xác thực qua `requireAuthAPI` của core `24hgroup_noibo` (`UserToken` trên DB `group24h`).
2. **Xác thực Nhân viên cho Tác vụ Nhận đơn (`requireAuthAPI` — Áp dụng cho API 3 & API 4):**
   - Bắt buộc đăng nhập bằng tài khoản nhân viên (`req.auth._id`) và kiểm tra phạm vi sở hữu lượt đơn (`Own Scope`: `DispatchSession.current_employee_id == req.auth._id`).
   - *(Lưu ý kỹ thuật: Bọc middleware `requireAuthAPI` của core qua adapter/interceptor trong `schedule_dispatch` để mọi phản hồi lỗi `401 / 403` đều trả về đúng cấu trúc chuẩn `{ "error": { ... } }` dưới đây).*

### 1.3. Quy chuẩn Định dạng Request & Response
- **Request Body & Query Params:** 100% dùng `snake_case`. Không dùng method `PATCH` (toàn bộ cập nhật dùng `PUT`).
- **Response Thành công (`200 OK`, `201 Created`, `202 Accepted`):** HTTP Status nằm ở Header, Body chỉ bọc `{ "data": ... }`, ẩn trường `__v`.
- **Response Thất bại (`400`, `401`, `403`, `404`, `409`, `500`):**
  ```json
  {
    "error": {
      "code": "ERROR_CODE_UPPER_SNAKE_CASE",
      "message": "Thông báo lỗi tiếng Việt rõ nghĩa",
      "details": []
    }
  }
  ```

### 1.4. Bảng Ma trận Phân quyền Phân hệ 2

| Vai trò (Actor) | Cơ chế Xác thực | API 1 (`POST /sessions`) | API 2 (`POST /sessions/:schedule_id/rounds`) | API 3 (`GET /sessions/current-offer`) | API 4 (`PUT /sessions/:schedule_id/decision`) |
|---|---|:---:|:---:|:---:|:---:|
| **`system_24h` / Cron** | Header `x-api-key` | Có | Có | Không | Không |
| **`admin` / Điều phối Web** | Header/Cookie `token` | Có | Có | Không *(trả `null`)* | Không |
| **`technician` (KTV nội bộ)** | Header/Cookie `token` | Không khuyến khích *(chỉ đọc/nhận đơn)* | Không | Có (`Own Scope`) | Có (`Own Scope` + còn trong `EmployeesAvailability`) |

---

## 2. Bảng Danh sách Tổng hợp 4 API của Phân hệ 2

> **Quy tắc thứ tự khai báo Route trong `src/routes/index.js`:** Bắt buộc đặt route tĩnh `GET /sessions/current-offer` **phía trên** các route động chứa `:schedule_id`.

| # | Method | Endpoint Đầy đủ (Qua Gateway) | Route Nội bộ Service | Chức năng (Mã FDD) | Quyền truy cập |
|:---:|:---:|---|---|:---:|---|
| **1** | `POST` | `/api/v1/schedule-dispatches/sessions` | `POST /sessions` | Khởi tạo phiên & Geocoding tọa độ khách (`FDD-03`) | `x-api-key` **hoặc** `token` (`requireAuthAPI`) |
| **2** | `GET` | `/api/v1/schedule-dispatches/sessions/current-offer` | `GET /sessions/current-offer` | Lấy đơn đang đếm ngược 30s hiện tại của KTV (`FDD-05`) | `token` (`requireAuthAPI` — `Own Scope`) |
| **3** | `POST` | `/api/v1/schedule-dispatches/sessions/:schedule_id/rounds` | `POST /sessions/:schedule_id/rounds` | Quét KTV rảnh & kích hoạt vòng bắn 30s (`FDD-04`) | `x-api-key` **hoặc** `token` (`requireAuthAPI`) |
| **4** | `PUT` | `/api/v1/schedule-dispatches/sessions/:schedule_id/decision` | `PUT /sessions/:schedule_id/decision` | KTV phản hồi Nhận đơn hoặc Bỏ qua trong 30s (`FDD-05`) | `token` (`requireAuthAPI` — `Own Scope`) |

---

## 3. Đặc tả Chi tiết từng API

### 3.1. API 1 — Khởi tạo Phiên Điều phối & Geocoding Địa chỉ Khách (`FDD-03`)
- **Method & Endpoint:** `POST /api/v1/schedule-dispatches/sessions`
- **Route nội bộ:** `POST /sessions`
- **Quyền truy cập:** Header `x-api-key` hợp lệ **hoặc** `token` đăng nhập hợp lệ (`requireAuthAPI`).

#### Request Body (`application/json`)
```json
{
  "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d"
}
```

#### Bảng Điều kiện Validate
| Trường | Bắt buộc | Điều kiện Kiểm tra |
|---|:---:|---|
| `schedule_id` | `true` | Chuỗi `ObjectId` 24 ký tự hex hợp lệ (`Types.ObjectId.isValid`). Sai trả `400 VALIDATION_ERROR`. |

#### Logic Xử lý tại Service *(Chỉ tạo phiên + Geocode rồi đứng chờ, KHÔNG tự bắn)*
1. Đọc bản ghi từ bảng `Schedule` theo `schedule_id`:
   - Không tồn tại ➔ trả `404 SCHEDULE_NOT_FOUND`.
   - Kiểm tra điều kiện đơn sửa tại nhà hợp lệ: `(Type === 1 || type === 1)` **VÀ** `Status === "Đặt lịch thành công"` **VÀ** mảng `ID_Employee` đang rỗng (`!ID_Employee || ID_Employee.length === 0`). Nếu vi phạm (ví dụ đơn sửa tại cửa hàng `Type = 0`, đơn CSKH còn `"Chờ xác nhận"`, hoặc đơn đã có KTV nhận) ➔ trả `409 SCHEDULE_NOT_ELIGIBLE`.
2. Kiểm tra bảng `DispatchSession` theo `schedule_id`: nếu đã tồn tại phiên ➔ trả `409 SESSION_ALREADY_EXISTS`.
3. Đọc chuỗi địa chỉ `Schedule.PositionUser`, chuẩn hóa địa chỉ (`normalizeAddress`) và gọi **Geocoding 2 tầng** (OpenStreetMap Nominatim ➔ fallback Photon, timeout `5000ms`/tầng):
   - **Trường hợp Geocoding thành công:** Tạo `DispatchSession` với `customer_location: { type: "Point", coordinates: [lng, lat] }` *(Kinh độ trước, Vĩ độ sau)*, `dispatch_status: "SEARCHING"`, `candidate_ids: []`, `tried_employee_ids: []`, `current_employee_id: null`, `current_expired_at: null`. **Đứng chờ lệnh kích hoạt vòng bắn từ API 3 (`POST .../rounds`)**.
   - **Trường hợp `PositionUser` rỗng hoặc Geocoding không tìm được tọa độ:** Tạo `DispatchSession` với `customer_location: null` *(lưu ý: không lưu object Point rỗng để tránh lỗi `2dsphere` index)*, `dispatch_status: "KEPT_AT_BRANCH"`, đồng thời `$push` dòng log `"HH:mm DD/MM/YYYY Không phân giải được tọa độ địa chỉ khách — giữ đơn tại cơ sở"` vào `Schedule.HistoryAction`.

#### Response Thành công (`201 Created`)
```json
{
  "data": {
    "_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "customer_location": {
      "type": "Point",
      "coordinates": [105.8236945, 21.0111284]
    },
    "candidate_ids": [],
    "tried_employee_ids": [],
    "current_employee_id": null,
    "current_expired_at": null,
    "dispatch_status": "SEARCHING",
    "assigned_employee_id": null,
    "createdAt": "2026-12-04T03:00:00.000Z",
    "updatedAt": "2026-12-04T03:00:01.120Z"
  }
}
```
- **Mã lỗi có thể xảy ra:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `404 SCHEDULE_NOT_FOUND`, `409 SCHEDULE_NOT_ELIGIBLE`, `409 SESSION_ALREADY_EXISTS`.

---

### 3.2. API 2 — Lấy Thông tin Đơn Đang Đếm ngược 30s Hiện tại của KTV (`FDD-05`)
- **Method & Endpoint:** `GET /api/v1/schedule-dispatches/sessions/current-offer`
- **Route nội bộ:** `GET /sessions/current-offer` *(Khai báo tĩnh phía trên `/:schedule_id`)*
- **Quyền truy cập:** `token` đăng nhập nhân viên (`requireAuthAPI`).

#### Query Parameters
*Không yêu cầu tham số (lấy `employee_id = req.auth._id` trực tiếp từ phiên đăng nhập).*

#### Logic Xử lý tại Service
1. Lấy `now = new Date()` và truy vấn `DispatchSession.findOne({ dispatch_status: 'SEARCHING', current_employee_id: req.auth._id, current_expired_at: { $gt: now } }).lean()`.
2. Nếu không có bản ghi nào khớp: trả `200 OK` với `{ "data": null }`.
3. Nếu có bản ghi khớp:
   - Đọc thông tin đơn từ `Schedule` (`_id`, `Name`, `Phone`, `PositionUser`, `Note` / mô tả lỗi thiết bị, `DateScheduled`, `ID_Branch`), tên cơ sở từ `Branch` (`Name`), và tọa độ KTV từ `EmployeeLatestLocation` để tính `distance_km` (làm tròn 1 chữ số thập phân).
   - Tính `remaining_seconds = Math.max(0, Math.ceil((new Date(session.current_expired_at).getTime() - Date.now()) / 1000))`.

#### Response Thành công (`200 OK`)
- **Khi có lượt đơn đang đếm ngược 30s:**
```json
{
  "data": {
    "session_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "customer_name": "Nguyễn Văn Minh",
    "customer_phone": "0987654321",
    "customer_address": "Số 4 ngõ 178 Thái Hà, Đống Đa, Hà Nội",
    "customer_location": {
      "type": "Point",
      "coordinates": [105.8236945, 21.0111284]
    },
    "device_issue": "Laptop không lên nguồn, cần kiểm tra tại nhà",
    "scheduled_at": "2026-12-04T04:00:00.000Z",
    "branch": {
      "_id": "60a1b2c3d4e5f60011223344",
      "name": "Cơ sở Thái Hà"
    },
    "distance_km": 1.2,
    "current_expired_at": "2026-12-04T03:00:31.500Z",
    "remaining_seconds": 23
  }
}
```
- **Khi hiện tại KTV không có popup đơn nào đang chờ:**
```json
{
  "data": null
}
```
- **Mã lỗi có thể xảy ra:** `401 UNAUTHORIZED`.

---

### 3.3. API 3 — Kích hoạt Vòng Quét KTV & Bắn Xoay vòng 30s (`FDD-04`)
- **Method & Endpoint:** `POST /api/v1/schedule-dispatches/sessions/:schedule_id/rounds`
- **Route nội bộ:** `POST /sessions/:schedule_id/rounds`
- **Quyền truy cập:** Header `x-api-key` hợp lệ **hoặc** `token` đăng nhập hợp lệ (`requireAuthAPI`).
- **Mục đích sử dụng:** Dùng chung cho **cả lần bắn đầu tiên** (gọi ngay sau API 1) **lẫn các lần bắn lại** (sau 5 phút, 10 phút khi trước đó các KTV đều bận hoặc khi cần gỡ đơn bị kẹt).

#### Path Parameters & Request Body
- **Path Param:** `:schedule_id` (`ObjectId` của đơn lịch `Schedule`).
- **Request Body:** Không bắt buộc (`{}`).

#### Bảng Điều kiện Validate
| Trường | Bắt buộc | Điều kiện Kiểm tra |
|---|:---:|---|
| `:schedule_id` | `true` | Chuỗi `ObjectId` 24 ký tự hex hợp lệ. Sai trả `400 VALIDATION_ERROR`. |

#### Logic Xử lý Đồng bộ & Xử lý Ngầm tại Service
1. **Kiểm tra điều kiện trước khi nhận lệnh (Đồng bộ):**
   - Tìm `DispatchSession` theo `schedule_id` ➔ không có trả `404 SESSION_NOT_FOUND`.
   - Nếu `dispatch_status === 'ASSIGNED_EMPLOYEE'` ➔ trả `409 SESSION_ALREADY_ASSIGNED`.
   - Kiểm tra `customer_location` có tọa độ hợp lệ không ➔ nếu `null` (do lỗi Geocoding từ đầu) trả `409 MISSING_CUSTOMER_LOCATION`.
   - Đọc lại bản ghi gốc `Schedule`: nếu đơn đã đổi trạng thái khác `"Đặt lịch thành công"` hoặc `ID_Employee` đã có người (do Quản lý cơ sở vừa gán tay trên web cũ) ➔ đóng phiên và trả `409 SCHEDULE_ALREADY_HANDLED`.
   - Kiểm tra xem phiên có đang đếm ngược dở ở 1 KTV còn hạn không (`dispatch_status === 'SEARCHING' && current_employee_id !== null && current_expired_at > now`) ➔ nếu đang chạy dở thì trả `409 ROUND_ALREADY_ACTIVE` (chặn gọi đúp vòng bắn khi lượt 30s hiện tại chưa hết).
2. **Phản hồi ngay `202 Accepted`**, sau đó chạy bất đồng bộ vòng bắn mới (`startDispatchRound`):
   - **Bước A (Làm mới danh sách ứng viên tại thời điểm hiện tại):**
     - Đọc tất cả `employee_id` trong `EmployeesAvailability` có `is_available: true`.
     - Đọc `EmployeeLatestLocation` của các KTV đó thỏa `last_updated >= now - GPS_ONLINE_MINUTES` (mặc định `15 phút`).
     - Tính khoảng cách Haversine tới `customer_location.coordinates` `[lng, lat]`, lọc `<= DISPATCH_RADIUS_KM`, sắp xếp từ gần đến xa thành mảng `freshCandidates`.
     - Cập nhật `DispatchSession`: đặt lại `dispatch_status: 'SEARCHING'`, `candidate_ids: freshCandidates`, `tried_employee_ids: []` *(reset để các KTV lúc trước bận ở đơn khác nay đã rảnh được xét lại)*, `current_employee_id: null`, `current_expired_at: null`.
   - **Bước B (Xoay vòng 30 giây — `dispatchNextCandidate`):**
     - Nếu `freshCandidates` rỗng hoặc đã thử hết không khóa được KTV nào rảnh: chuyển `dispatch_status = 'KEPT_AT_BRANCH'`, `current_employee_id = null` (và nếu là vòng chốt cuối không bắn lại nữa thì `$push` ghi chú giữ đơn tại cơ sở vào `Schedule.HistoryAction`).
     - Duyệt từng `empId` trong `candidate_ids \ tried_employee_ids`: thử ghi `current_employee_id = empId`, `current_expired_at = now + 30s`, `$addToSet: { tried_employee_ids: empId }`.
       - Nếu dính lỗi `E11000` (`Partial Unique Index` — KTV đang giữ popup 30s của đơn khác): `continue` sang ứng viên kế tiếp ngay lập tức.
       - Nếu khóa thành công: bắn thông báo **Firebase FCM** (`topic = String(empId)`) + **Socket.IO** (`dispatch:new_offer`), đặt Timer `30s` trên RAM rồi `return`. Hết 30s không phản hồi ➔ nhả `current_employee_id = null` và gọi lại `dispatchNextCandidate`.

#### Response Thành công (`202 Accepted`)
```json
{
  "data": {
    "session_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "status": "ROUND_STARTED",
    "message": "Đã kích hoạt vòng quét và bắn thông báo điều phối 30s"
  }
}
```
- **Mã lỗi có thể xảy ra:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `404 SESSION_NOT_FOUND`, `409 SESSION_ALREADY_ASSIGNED`, `409 MISSING_CUSTOMER_LOCATION`, `409 SCHEDULE_ALREADY_HANDLED`, `409 ROUND_ALREADY_ACTIVE`.

---

### 3.4. API 4 — Kỹ thuật viên Phản hồi Nhận đơn hoặc Bỏ qua trong 30s (`FDD-05`)
- **Method & Endpoint:** `PUT /api/v1/schedule-dispatches/sessions/:schedule_id/decision`
- **Route nội bộ:** `PUT /sessions/:schedule_id/decision`
- **Quyền truy cập:** `token` đăng nhập nhân viên (`requireAuthAPI` — `Own Scope`).

#### Request Body (`application/json`)
```json
{
  "decision": "ACCEPT"
}
```

#### Bảng Điều kiện Validate
| Trường | Bắt buộc | Điều kiện Kiểm tra |
|---|:---:|---|
| `:schedule_id` | `true` | Chuỗi `ObjectId` 24 ký tự hex hợp lệ (`400 VALIDATION_ERROR` nếu sai). |
| `decision` | `true` | Chuỗi thuộc tập giá trị `["ACCEPT", "REJECT"]` (`400 VALIDATION_ERROR` nếu truyền giá trị khác). |

#### Logic Xử lý tại Service
1. Đọc `DispatchSession` theo `schedule_id` ➔ không tồn tại trả `404 SESSION_NOT_FOUND`.
2. Kiểm tra quyền sở hữu lượt & hiệu lực 30 giây:
   - Nếu `dispatch_status !== 'SEARCHING'` hoặc `!current_employee_id` hoặc `String(current_employee_id) !== String(req.auth._id)` ➔ trả `403 NOT_CURRENT_OFFER_OWNER` *(không phải lượt bắn của KTV này hoặc lượt đã chuyển sang người khác)*.
   - Nếu `Date.now() > new Date(current_expired_at).getTime()` ➔ trả `409 OFFER_EXPIRED` *(đã quá hạn 30 giây)*.
3. **Nếu `decision === 'REJECT'` (Bấm Bỏ qua):**
   - Hủy Timer 30s của `schedule_id` trên RAM.
   - Cập nhật nguyên tử `DispatchSession`: `{ schedule_id, dispatch_status: 'SEARCHING', current_employee_id: req.auth._id }` ➔ `$set: { current_employee_id: null, current_expired_at: null }` *(nhả khóa `Partial Unique Index` ngay)*.
   - Gọi bất đồng bộ `dispatchNextCandidate(schedule_id)` để bắn ngay cho ứng viên kế tiếp.
   - Trả `200 OK`.
4. **Nếu `decision === 'ACCEPT'` (Bấm Nhận đơn):**
   - Kiểm tra KTV vẫn còn nằm trong bảng `EmployeesAvailability` (`exists({ employee_id: req.auth._id })`). Nếu vừa bị Admin xóa khỏi đội nhận đơn tại nhà ➔ nhả `current_employee_id = null`, kích hoạt bắn người kế tiếp và trả `403 TECHNICIAN_NOT_IN_DISPATCH_LIST`.
   - Hủy Timer 30s của `schedule_id` trên RAM.
   - **Bước khóa nguyên tử 1 (`DispatchSession`):**
     `findOneAndUpdate({ schedule_id, dispatch_status: 'SEARCHING', current_employee_id: req.auth._id, current_expired_at: { $gt: now } }, { $set: { dispatch_status: 'ASSIGNED_EMPLOYEE', assigned_employee_id: req.auth._id, current_employee_id: null, current_expired_at: null } }, { new: true })`. Nếu trả `null` ➔ trả `409 OFFER_EXPIRED`.
   - **Bước khóa nguyên tử 2 (`Schedule`):**
     Đọc thông tin `Employee` (`FullName`, `Phone`, `Image`, `ID_GroupUser`) và `GroupUser` (`Name` làm `WorkPlace`), sau đó chạy `Schedule.findOneAndUpdate({ _id: schedule_id, Status: 'Đặt lịch thành công', ID_Employee: { $size: 0 } }, { $set: { ID_Employee: [{ Id: String(emp._id), Name: emp.FullName, Phone: emp.Phone, Image: emp.Image, WorkPlace: groupName }], Status: 'Nhân viên kiểm tra' }, $push: { HistoryAction: formattedLog } })`.
     - Nếu `Schedule` đã bị cơ sở gán tay đúng tích tắc trước đó (`null`) ➔ trả `409 SCHEDULE_ALREADY_HANDLED`.
   - Cập nhật bộ đếm lịch trên bảng `CountSchedule` cho KTV nhận đơn và trả `200 OK`.

#### Response Thành công (`200 OK`)
- **Khi `decision = "ACCEPT"`:**
```json
{
  "data": {
    "_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "dispatch_status": "ASSIGNED_EMPLOYEE",
    "assigned_employee_id": "64a99887766554433221100f",
    "schedule_status": "Nhân viên kiểm tra"
  }
}
```
- **Khi `decision = "REJECT"`:**
```json
{
  "data": {
    "_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "decision": "REJECT",
    "dispatch_status": "SEARCHING"
  }
}
```
- **Mã lỗi có thể xảy ra:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 NOT_CURRENT_OFFER_OWNER`, `403 TECHNICIAN_NOT_IN_DISPATCH_LIST`, `404 SESSION_NOT_FOUND`, `409 OFFER_EXPIRED`, `409 SCHEDULE_ALREADY_HANDLED`.

---

## 4. Bảng Tổng hợp Chính sách Chặn Nghiệp vụ (`403 / 409`) & Danh mục Mã lỗi

### 4.1. Chính sách Không Xóa Dữ liệu Lưu vết
- Phân hệ 2 **không cung cấp API `DELETE`** trên `DispatchSession`: toàn bộ các phiên điều phối được giữ lại lâu dài để đối soát lịch sử ứng viên (`candidate_ids`), lịch sử đã bắn (`tried_employee_ids`) và kết quả cuối (`dispatch_status`).

### 4.2. Bảng Danh mục Mã lỗi Chuẩn của Phân hệ 2 (Theo thứ tự ưu tiên kiểm soát Request)

| HTTP Status | Mã lỗi (`error.code`) | Tình huống phát sinh |
|:---:|---|---|
| **`401`** | `UNAUTHORIZED` | Thiếu cả `x-api-key` lẫn `token`, hoặc `x-api-key` sai / `UserToken` hết hiệu lực. |
| **`403`** | `NOT_CURRENT_OFFER_OWNER` | KTV bấm `ACCEPT / REJECT` vào đơn không đang gán `current_employee_id` cho chính mình. |
| **`403`** | `TECHNICIAN_NOT_IN_DISPATCH_LIST` | KTV bấm `ACCEPT` nhưng vừa bị Quản trị viên xóa khỏi bảng `EmployeesAvailability`. |
| **`400`** | `VALIDATION_ERROR` | `schedule_id` không đúng định dạng `ObjectId` 24 ký tự hoặc `decision` khác `ACCEPT / REJECT`. |
| **`404`** | `SCHEDULE_NOT_FOUND` | Không tìm thấy bản ghi đơn lịch trong bảng `Schedule`. |
| **`404`** | `SESSION_NOT_FOUND` | Chưa khởi tạo phiên `DispatchSession` cho `schedule_id` này. |
| **`409`** | `SCHEDULE_NOT_ELIGIBLE` | Đơn `Schedule` không phải sửa tại nhà (`Type != 1`), chưa đạt `"Đặt lịch thành công"`, hoặc đã có `ID_Employee`. |
| **`409`** | `SESSION_ALREADY_EXISTS` | Đơn `schedule_id` đã được tạo `DispatchSession` trước đó (`unique` conflict). |
| **`409`** | `SESSION_ALREADY_ASSIGNED` | Gọi kích hoạt vòng bắn `/rounds` trên phiên đã có KTV nhận (`ASSIGNED_EMPLOYEE`). |
| **`409`** | `MISSING_CUSTOMER_LOCATION` | Gọi kích hoạt vòng bắn `/rounds` trên phiên không phân giải được tọa độ khách (`customer_location = null`). |
| **`409`** | `ROUND_ALREADY_ACTIVE` | Gọi kích hoạt vòng bắn `/rounds` trong khi đang có 1 KTV giữ lượt đếm ngược 30s chưa hết hạn. |
| **`409`** | `OFFER_EXPIRED` | KTV bấm `ACCEPT / REJECT` sau khi đã quá thời hạn 30 giây (`now > current_expired_at`). |
| **`409`** | `SCHEDULE_ALREADY_HANDLED` | Đúng thời điểm chốt đơn hoặc bắn lại, đơn `Schedule` gốc đã được Cơ sở gán tay trên hệ thống cũ. |
| **`500`** | `INTERNAL_SERVER_ERROR` | Lỗi hệ thống ngoài dự kiến (ẩn stack trace trong response). |

### 4.3. Biến Môi trường Chuẩn cho Collection Postman / Thunder Client
- `{{base_url}}`: URL gốc của Gateway `24hgroup_noibo` (ví dụ: `http://localhost:3000`).
- `{{internal_api_key}}`: Giá trị khớp biến `INTERNAL_API_KEY` trong `.env` (dùng ở Header `x-api-key` cho API 1 & API 3).
- `{{token}}`: Token đăng nhập lấy từ phiên nhân viên `24hgroup_noibo` (cấu hình ở Root Collection Header `Key: token`, `Value: {{token}}`).
- `{{schedule_id}}`: Mã `_id` của bản ghi `Schedule` sửa tại nhà dùng để kiểm thử xuyên suốt từ API 1 ➔ API 4.
