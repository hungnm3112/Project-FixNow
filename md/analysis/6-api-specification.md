# BƯỚC 6: ĐẶC TẢ RESTFUL API — PHÂN HỆ 2: QUẢN LÝ ĐIỀU PHỐI VÀ NHẬN ĐƠN TẠI NHÀ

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
> **Phạm vi tài liệu:** Đặc tả chi tiết **5 RESTful API cốt lõi của Phân hệ 2 (`FDD-03`, `FDD-04`, `FDD-05`, `FDD-06`)** thuộc microservice `services/schedule_dispatch` trong `24hgroup_noibo` (kèm API Public đặt lịch từ Website `/sessions/order-website`). *(Phân hệ 1 thuộc nhánh `/api/v1/schedule-dispatches/employees` do thành viên khác trong nhóm phụ trách).*

---

## Phần 0 — Kịch bản Luồng gọi API Thực tế (System Sequence Scenarios)

### Kịch bản 1: Khởi tạo Phiên (`API 1`) ➔ Bắn đồng thời 3 đợt mở rộng bán kính `3km -> 7km -> 10km` (`API 3`)
```mermaid
sequenceDiagram
    autonumber
    participant POLLER as SchedulePoller / Hệ thống 24h
    participant API as Microservice schedule_dispatch
    participant DB as MongoDB (suachualaptop24h)
    participant GEO as Geocoding (Nominatim/Photon)
    participant PUSH as Socket.IO / FCM / WebPush

    Note over POLLER,API: BƯỚC A — KHỞI TẠO PHIÊN TRONG CA KTV (08:00 - 19:00 VN) & GEOCODING
    POLLER->>API: POST /api/v1/schedule-dispatches/sessions { schedule_id }
    API->>DB: Kiểm tra Type=1, Status='Đặt lịch thành công', ID_Employee=[], DateScheduled thuộc [19h hôm qua .. min(now+60p, 19h hôm nay))
    API->>GEO: Chuẩn hóa PositionUser & lấy tọa độ [lng, lat]
    alt Geocoding thành công
        API->>DB: Tạo DispatchSession (customer_location, current_round=0, dispatch_status='SEARCHING')
        API-->>POLLER: 201 Created { data: DispatchSession }
    else Không phân giải được tọa độ
        API->>DB: Tạo DispatchSession (dispatch_status='KEPT_AT_BRANCH') + $push Schedule.HistoryAction
        API-->>POLLER: 201 Created { data: DispatchSession (KEPT_AT_BRANCH) }
    end

    Note over POLLER,PUSH: BƯỚC B — BẮN ĐỒNG THỜI 3 ĐỢT BÁN KÍNH (3KM -> 7KM -> 10KM)
    POLLER->>API: POST /api/v1/schedule-dispatches/sessions/:schedule_id/rounds
    API-->>POLLER: 202 Accepted { data: { status: "ROUND_STARTED", radius_tiers_km: [3,7,10], offer_timeout_ms } }
    API->>DB: Lọc KTV is_available=true, GPS còn hạn, loại KTV đang bận đơn Type=1 hôm nay ('Nhân viên kiểm tra' / 'Đang sửa')
    loop Đợt 1 (3km) -> Đợt 2 (7km) -> Đợt 3 (10km)
        alt Đợt hiện tại có 0 KTV đủ điều kiện
            Note over API: Nhảy thẳng ngay sang đợt bán kính kế tiếp (không chờ timeout)
        else Đợt hiện tại có >= 1 KTV đủ điều kiện
            API->>DB: Ghi current_round, current_radius_km, current_offer_employee_ids, current_expired_at = now + OFFER_TIMEOUT_MS
            API->>PUSH: Bắn đồng thời Socket 'dispatch:new_offer' + FCM + WebPush cho toàn bộ KTV trong đợt
        end
    end
    Note over API,DB: Nếu hết cả 3 đợt không ai nhận -> Chuyển DispatchSession sang KEPT_AT_BRANCH (đơn về cơ sở)
```

### Kịch bản 2: Nhiều KTV cùng phản hồi Nhận / Bỏ qua (`API 2` & `API 4`) & KTV Hủy đơn bắn lại (`API 5`)
```mermaid
sequenceDiagram
    autonumber
    participant KTV1 as KTV 1 (Web/App)
    participant KTV2 as KTV 2 (Web/App)
    participant API as Microservice schedule_dispatch
    participant DB as MongoDB (suachualaptop24h)
    participant PUSH as Socket.IO

    KTV1->>API: GET /api/v1/schedule-dispatches/sessions/current-offer
    API-->>KTV1: 200 OK { data: { schedule_id, current_round, current_radius_km, offer_timeout_seconds, remaining_seconds, ... } }

    par Hai KTV cùng bấm Nhận đơn cách nhau vài mili-giây
        KTV1->>API: PUT /sessions/:schedule_id/decision { decision: "ACCEPT" }
        KTV2->>API: PUT /sessions/:schedule_id/decision { decision: "ACCEPT" }
    end

    API->>DB: Khóa Mutex KTV1 (EmployeesAvailability) + CAS DispatchSession (SEARCHING -> ASSIGNED_EMPLOYEE)
    API->>DB: Cập nhật Schedule (ID_Employee=[KTV1], Status='Nhân viên kiểm tra') + CountSchedule
    API-->>KTV1: 200 OK { data: { dispatch_status: "ASSIGNED_EMPLOYEE", assigned_employee_id: KTV1 } }
    API-->>KTV2: 409 Conflict { error: { code: "ORDER_ALREADY_TAKEN" } }
    API->>PUSH: Phát Socket 'dispatch:offer_expired' (reason='TAKEN_BY_OTHER') đóng popup của KTV2 & các KTV còn lại

    Note over KTV1,PUSH: KTV1 GẶP SỰ CỐ BẤM HỦY ĐƠN ĐANG Ở "Nhân viên kiểm tra"
    KTV1->>API: POST /sessions/:schedule_id/cancel { reason: "Xe hỏng giữa đường" }
    API->>DB: Hoàn trả Schedule (Status='Đặt lịch thành công', ID_Employee=[]) + thêm KTV1 vào canceled_employee_ids
    alt Đang trong ca làm việc (08:00 - 19:00 VN)
        API-->>KTV1: 200 OK { data: { redispatch_mode: "IMMEDIATE" } }
        API->>PUSH: Bắn lại ngay từ Đợt 1 (3km -> 7km -> 10km), loại trừ KTV1
    else Ngoài giờ làm việc (>= 19:00 hoặc < 08:00 VN)
        API-->>KTV1: 200 OK { data: { redispatch_mode: "DEFERRED_NEXT_SHIFT" } }
        Note over API: Đúng 08:00 sáng hôm sau SchedulePoller tự động kích hoạt bắn lại
    end
```

---

## 1. Quy ước Chung, Biến Cấu hình `.env` & Ma trận Phân quyền

### 1.1. Các Biến Cấu hình Động trong `.env`
| Biến môi trường | Mặc định | Ý nghĩa |
|---|:---:|---|
| `DISPATCH_RADIUS_TIERS_KM` | `3,7,10` | Danh sách bán kính (km) quét mở rộng qua 3 đợt liên tiếp. |
| `OFFER_TIMEOUT_MS` | `120000` | Thời gian đếm ngược chờ KTV phản hồi trên mỗi đợt bắn (mili-giây; VD `120000` = 120s, `30000` = 30s). Không fix cứng trong code. |
| `GPS_ONLINE_MINUTES` | `15` | Thời gian hiệu lực tối đa của bản tin GPS gần nhất (`EmployeeLatestLocation.last_updated`). |
| `DISPATCH_LEAD_TIME_MINUTES` | `60` | Chỉ lấy đơn có giờ hẹn `DateScheduled` sắp tới trong vòng `<= N` phút. |
| `DISPATCH_WORK_START_HOUR` | `8` | Giờ bắt đầu ca làm việc của KTV theo giờ Việt Nam `UTC+7` (`08:00` sáng gom bắn cả đơn đặt hẹn ngoài giờ `19:00 -> 08:00`). |
| `DISPATCH_WORK_END_HOUR` | `19` | Giờ kết thúc ca làm việc của KTV theo giờ Việt Nam `UTC+7` (`19:00` tối). |

### 1.2. Bảng Ma trận Phân quyền Phân hệ 2

| Vai trò (Actor) | Cơ chế Xác thực | API 1 (`POST /sessions`) | API 2 (`GET /sessions/current-offer`) | API 3 (`POST /sessions/:id/rounds`) | API 4 (`PUT /sessions/:id/decision`) | API 5 (`POST /sessions/:id/cancel`) |
|---|---|:---:|:---:|:---:|:---:|:---:|
| **`system_24h` / Poller** | Header `x-api-key` | Có | Không | Có | Không | Không |
| **`admin` / Điều phối Web** | Header/Cookie `token` | Có | Không *(trả `null`)* | Có | Không | Không |
| **`technician` (KTV nội bộ)** | Header/Cookie `token` | Không khuyến khích | Có (`Own Scope`) | Không | Có (`Own Scope` — thuộc đợt đang bắn) | Có (`Own Scope` — đang đứng tên đơn `"Nhân viên kiểm tra"`) |

---

## 2. Bảng Danh sách Tổng hợp các API của Phân hệ 2

> **Quy tắc thứ tự khai báo Route trong `session_routes.js`:** Route tĩnh `GET /sessions/current-offer` đặt **phía trên** các route động chứa `:schedule_id`.

| # | Method | Endpoint Đầy đủ (Qua Gateway) | Route Nội bộ Service | Chức năng (Mã FDD) | Quyền truy cập |
|:---:|:---:|---|---|:---:|---|
| **1** | `POST` | `/api/v1/schedule-dispatches/sessions` | `POST /sessions` | Khởi tạo phiên & Geocoding tọa độ khách (`FDD-03`) | `x-api-key` **hoặc** `token` |
| **2** | `GET` | `/api/v1/schedule-dispatches/sessions/current-offer` | `GET /sessions/current-offer` | Lấy đơn đang đếm ngược hiện tại của KTV (`FDD-05`) | `token` (`require_employee_auth`) |
| **3** | `POST` | `/api/v1/schedule-dispatches/sessions/:schedule_id/rounds` | `POST /sessions/:schedule_id/rounds` | Kích hoạt chu kỳ bắn đồng thời 3 đợt `3/7/10km` (`FDD-04`) | `x-api-key` **hoặc** `token` |
| **4** | `PUT` | `/api/v1/schedule-dispatches/sessions/:schedule_id/decision` | `PUT /sessions/:schedule_id/decision` | KTV phản hồi Nhận đơn hoặc Bỏ qua (`FDD-05`) | `token` (`require_employee_auth`) |
| **5** | `POST` | `/api/v1/schedule-dispatches/sessions/:schedule_id/cancel` | `POST /sessions/:schedule_id/cancel` | KTV hủy đơn đã nhận (`"Nhân viên kiểm tra"`) & bắn lại (`FDD-06`) | `token` (`require_employee_auth`) |

---

## 3. Đặc tả Chi tiết từng API

### 3.1. API 1 — Khởi tạo Phiên Điều phối & Geocoding Địa chỉ Khách (`FDD-03`)
- **Method & Endpoint:** `POST /api/v1/schedule-dispatches/sessions`
- **Quyền truy cập:** Header `x-api-key` hợp lệ **hoặc** `token` đăng nhập hợp lệ.

#### Request Body (`application/json`)
```json
{
  "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d"
}
```

#### Logic Xử lý tại Service
1. Kiểm tra `Schedule`:
   - `Type === 1` (sửa tại nhà), `Status === "Đặt lịch thành công"`, `ID_Employee` rỗng.
   - Đang trong khung giờ làm việc `[DISPATCH_WORK_START_HOUR .. DISPATCH_WORK_END_HOUR)` (ngoài giờ trả `409 SCHEDULE_NOT_ELIGIBLE` với `reason: "OUTSIDE_WORKING_HOURS"`).
   - Xét thuần `DateScheduled` thuộc `[19:00 hôm qua .. min(now + DISPATCH_LEAD_TIME_MINUTES, 19:00 hôm nay))` (vi phạm trả `PAST_WINDOW`, `AFTER_WORK_END`, hoặc `TOO_EARLY`).
2. Kiểm tra chưa tồn tại `DispatchSession` cho `schedule_id` (trùng trả `409 SESSION_ALREADY_EXISTS`).
3. Geocoding `Schedule.PositionUser` (fallback `User.Address`): nếu có tọa độ lưu `dispatch_status: "SEARCHING"`, ngược lại lưu `dispatch_status: "KEPT_AT_BRANCH"` kèm ghi `Schedule.HistoryAction`.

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
    "current_round": 0,
    "current_radius_km": null,
    "candidate_ids": [],
    "current_offer_employee_ids": [],
    "rejected_employee_ids": [],
    "tried_employee_ids": [],
    "canceled_employee_ids": [],
    "current_expired_at": null,
    "dispatch_status": "SEARCHING",
    "assigned_employee_id": null,
    "createdAt": "2026-12-12T03:00:00.000Z",
    "updatedAt": "2026-12-12T03:00:01.120Z"
  }
}
```

---

### 3.2. API 2 — Lấy Thông tin Đơn Đang Đếm ngược Hiện tại của KTV (`FDD-05`)
- **Method & Endpoint:** `GET /api/v1/schedule-dispatches/sessions/current-offer`
- **Quyền truy cập:** `token` đăng nhập nhân viên (`require_employee_auth`).

#### Logic Xử lý tại Service
- Tìm phiên `DispatchSession` thỏa `{ dispatch_status: 'SEARCHING', current_offer_employee_ids: req.auth._id, rejected_employee_ids: { $ne: req.auth._id }, current_expired_at: { $gt: now } }`, ưu tiên đơn sắp hết hạn nhất (`sort({ current_expired_at: 1 })`).
- Trả kèm `current_round`, `current_radius_km`, `offer_timeout_seconds` (tính từ `OFFER_TIMEOUT_MS` trong `.env`) và `remaining_seconds` để Web/App hiển thị đồng hồ đếm ngược chính xác tuyệt đối.

#### Response Thành công (`200 OK`)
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
    "scheduled_at": "2026-12-12T04:00:00.000Z",
    "branch": {
      "_id": "60a1b2c3d4e5f60011223344",
      "name": "Cơ sở Thái Hà"
    },
    "distance_km": 1.8,
    "current_round": 1,
    "current_radius_km": 3,
    "offer_timeout_seconds": 120,
    "current_expired_at": "2026-12-12T03:02:00.000Z",
    "remaining_seconds": 115
  }
}
```

---

### 3.3. API 3 — Kích hoạt Chu kỳ Bắn Đồng thời 3 Đợt (`3km -> 7km -> 10km`) (`FDD-04`)
- **Method & Endpoint:** `POST /api/v1/schedule-dispatches/sessions/:schedule_id/rounds`
- **Quyền truy cập:** Header `x-api-key` hợp lệ **hoặc** `token` đăng nhập hợp lệ.

#### Logic Xử lý tại Service
1. Kiểm tra đồng bộ `DispatchSession` tồn tại, chưa `ASSIGNED_EMPLOYEE`, có `customer_location`, đơn gốc vẫn ở `"Đặt lịch thành công"` & `ID_Employee: []`, và hiện không có đợt đếm ngược nào đang chạy dở (`409 ROUND_ALREADY_ACTIVE`).
2. Reset chu kỳ 3 đợt mới (giữ nguyên `canceled_employee_ids`), phản hồi ngay `202 Accepted` và chạy ngầm `_advance_to_tier(schedule_id, 1)`:
   - Lọc KTV `is_available: true`, GPS còn hiệu lực, chưa nằm trong `tried_employee_ids` / `canceled_employee_ids`, và **không có đơn `Type = 1` nào có `DateScheduled` hôm nay đang ở trạng thái `"Nhân viên kiểm tra"` hoặc `"Đang sửa"`**.
   - Quét lần lượt Đợt 1 (`<= 3km`) ➔ Đợt 2 (`<= 7km`) ➔ Đợt 3 (`<= 10km`):
     - Nếu đợt hiện tại có `0` KTV đủ điều kiện: **nhảy thẳng ngay lập tức** sang đợt bán kính lớn hơn.
     - Nếu đợt có `>= 1` KTV: bắn thông báo đồng thời tới toàn bộ KTV trong đợt, đặt Timer theo `OFFER_TIMEOUT_MS`. Hết giờ không ai nhận ➔ đóng popup đợt cũ và tự chuyển sang đợt tiếp theo.
   - Sau cả 3 đợt không có ai nhận: chuyển `dispatch_status = "KEPT_AT_BRANCH"` và ghi `Schedule.HistoryAction` (đơn về cơ sở).

#### Response Thành công (`202 Accepted`)
```json
{
  "data": {
    "session_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "status": "ROUND_STARTED",
    "radius_tiers_km": [3, 7, 10],
    "offer_timeout_ms": 120000,
    "message": "Đã kích hoạt điều phối đồng thời theo 3 đợt bán kính (3km, 7km, 10km)"
  }
}
```

---

### 3.4. API 4 — Kỹ thuật viên Phản hồi Nhận đơn hoặc Bỏ qua (`FDD-05`)
- **Method & Endpoint:** `PUT /api/v1/schedule-dispatches/sessions/:schedule_id/decision`
- **Quyền truy cập:** `token` đăng nhập nhân viên (`require_employee_auth`).

#### Request Body (`application/json`)
```json
{
  "decision": "ACCEPT"
}
```

#### Logic Xử lý & Chống Xung đột tại Service
1. Nếu `dispatch_status === 'ASSIGNED_EMPLOYEE'` ➔ trả ngay `409 ORDER_ALREADY_TAKEN` (*"Đơn đặt lịch này vừa được kỹ thuật viên khác nhận trước bạn"*).
2. Kiểm tra KTV có mặt trong `current_offer_employee_ids`, chưa nằm trong `rejected_employee_ids` (`403 NOT_CURRENT_OFFER_OWNER`), và còn hạn `current_expired_at` (`409 OFFER_EXPIRED`).
3. **Nếu `decision === "REJECT"`:**
   - Thêm KTV vào `rejected_employee_ids`, phát Socket `dispatch:offer_expired` (`reason: 'REJECTED'`) tắt popup trên các thiết bị của KTV đó.
   - Nếu **toàn bộ** KTV trong `current_offer_employee_ids` đều đã `REJECT` ➔ hủy Timer hiện tại và nhảy sớm sang đợt bán kính kế tiếp.
4. **Nếu `decision === "ACCEPT"`:**
   - Chiếm khóa Mutex ngắn hạn trên `EmployeesAvailability` + kiểm tra KTV không bận đơn `Type = 1` hôm nay (`"Nhân viên kiểm tra"` / `"Đang sửa"` — nếu bận trả `409 TECHNICIAN_BUSY`).
   - Khóa nguyên tử CAS trên `DispatchSession` (`SEARCHING -> ASSIGNED_EMPLOYEE`). Người đầu tiên thắng đơn; những người bấm trễ vài mili-giây nhận `409 ORDER_ALREADY_TAKEN`.
   - Cập nhật nguyên tử `Schedule` (`ID_Employee`, `Status = "Nhân viên kiểm tra"`, `HistoryAction`), đồng bộ `CountSchedule`.
   - Phát Socket `dispatch:offer_expired` (`reason: 'TAKEN_BY_OTHER'`) tắt popup tức thì trên toàn bộ KTV còn lại trong đợt, đồng thời tự rút người thắng khỏi các phiên `SEARCHING` khác đang mở.

#### Response Thành công (`200 OK`)
```json
{
  "data": {
    "_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "current_round": 1,
    "dispatch_status": "ASSIGNED_EMPLOYEE",
    "assigned_employee_id": "64a99887766554433221100f",
    "schedule_status": "Nhân viên kiểm tra"
  }
}
```

---

### 3.5. API 5 — Kỹ thuật viên Hủy đơn đã nhận & Kích hoạt Bắn lại (`FDD-06`)
- **Method & Endpoint:** `POST /api/v1/schedule-dispatches/sessions/:schedule_id/cancel`
- **Quyền truy cập:** `token` đăng nhập nhân viên (`require_employee_auth` — chỉ KTV đang phụ trách đơn).

#### Request Body (`application/json`)
```json
{
  "reason": "Xe hỏng giữa đường không kịp tới nhà khách"
}
```

#### Bảng Điều kiện Validate
| Trường | Bắt buộc | Điều kiện Kiểm tra |
|---|:---:|---|
| `:schedule_id` | `true` | Chuỗi `ObjectId` 24 ký tự hex hợp lệ (`400 VALIDATION_ERROR` nếu sai). |
| `reason` | `false` | Chuỗi mô tả lý do hủy nhận đơn (tối đa 300 ký tự; nếu để trống mặc định `"Kỹ thuật viên báo bận / hủy nhận đơn"`). |

#### Logic Xử lý tại Service
1. Kiểm tra `Schedule` tồn tại (`404 SCHEDULE_NOT_FOUND`), KTV đang đăng nhập nằm trong `Schedule.ID_Employee` (`403 NOT_ASSIGNED_TECHNICIAN`), đơn là sửa tại nhà `Type === 1` (`409 SCHEDULE_NOT_ELIGIBLE`), và **`Schedule.Status === "Nhân viên kiểm tra"`** (nếu đã sang `"Đang sửa"`, `"Đã sửa xong"`... thì chặn `409 CANNOT_CANCEL_IN_CURRENT_STATUS`).
2. Hoàn trả nguyên tử `Schedule`: đặt `ID_Employee: []`, `Status: "Đặt lịch thành công"`, ghi `HistoryAction` kèm họ tên KTV & lý do hủy, đồng bộ lại `CountSchedule`.
3. Cập nhật `DispatchSession`: thêm `employee_id` vào `canceled_employee_ids` (để khi bắn lại không bắn ngược cho người vừa hủy), đặt `dispatch_status: "SEARCHING"`, `assigned_employee_id: null`, `current_round: 0`, `tried_employee_ids: []`, `current_offer_employee_ids: []`.
4. Kiểm tra khung giờ làm việc hiện tại (`08:00 - 19:00` VN):
   - **Trong giờ làm việc:** Kích hoạt bắn lại ngay từ Đợt 1 (`3km -> 7km -> 10km`) và trả `redispatch_mode: "IMMEDIATE"`.
   - **Ngoài giờ làm việc (`>= 19:00` hoặc `< 08:00`):** Không bắn ban đêm, giữ `current_round: 0` để `SchedulePoller` tự động bắn lại lúc `08:00` sáng hôm sau, trả `redispatch_mode: "DEFERRED_NEXT_SHIFT"`.

#### Response Thành công (`200 OK`)
```json
{
  "data": {
    "session_id": "67500112233445566778899a",
    "schedule_id": "674f1a2b3c4d5e6f7a8b9c0d",
    "schedule_status": "Đặt lịch thành công",
    "dispatch_status": "SEARCHING",
    "redispatch_mode": "IMMEDIATE",
    "message": "Đã hủy nhận đơn và kích hoạt bắn lại đơn hàng cho kỹ thuật viên khác"
  }
}
```

---

## 4. Bảng Danh mục Mã lỗi Chuẩn của Phân hệ 2

| HTTP Status | Mã lỗi (`error.code`) | Tình huống phát sinh |
|:---:|---|---|
| **`400`** | `VALIDATION_ERROR` | `schedule_id` sai định dạng `ObjectId` 24 ký tự, `decision` khác `ACCEPT / REJECT`, hoặc `reason` sai kiểu chuỗi. |
| **`401`** | `UNAUTHORIZED` | Thiếu hoặc sai `x-api-key` / `token` phiên đăng nhập. |
| **`403`** | `NOT_CURRENT_OFFER_OWNER` | KTV gọi `decision` nhưng không nằm trong danh sách `current_offer_employee_ids` của đợt hiện tại hoặc đã bấm `REJECT`. |
| **`403`** | `TECHNICIAN_NOT_IN_DISPATCH_LIST` | KTV bấm `ACCEPT` nhưng đã bị Quản trị viên gỡ khỏi bảng `EmployeesAvailability`. |
| **`403`** | `NOT_ASSIGNED_TECHNICIAN` | KTV gọi `POST /cancel` trên đơn không do chính mình đang phụ trách. |
| **`404`** | `SCHEDULE_NOT_FOUND` | Không tìm thấy bản ghi đơn lịch trong bảng `Schedule`. |
| **`404`** | `SESSION_NOT_FOUND` | Chưa khởi tạo phiên `DispatchSession` cho `schedule_id` này. |
| **`409`** | `ORDER_ALREADY_TAKEN` | Nhiều KTV cùng bấm `ACCEPT` và đơn vừa được một KTV khác chốt thành công trước vài mili-giây. |
| **`409`** | `TECHNICIAN_BUSY` | KTV đang có đơn sửa tại nhà (`Type = 1`) hôm nay ở trạng thái `"Nhân viên kiểm tra"` hoặc `"Đang sửa"` (hoặc đang bấm nhận đồng thời 2 đơn). |
| **`409`** | `CANNOT_CANCEL_IN_CURRENT_STATUS` | KTV gọi hủy nhận đơn khi đơn không còn ở trạng thái `"Nhân viên kiểm tra"` (VD: đã sang `"Đang sửa"`). |
| **`409`** | `SCHEDULE_NOT_ELIGIBLE` | Đơn không phải `Type = 1`, chưa `"Đặt lịch thành công"`, đã có KTV, ngoài giờ làm việc `08:00 - 19:00`, hoặc chưa tới ngưỡng hẹn `<= DISPATCH_LEAD_TIME_MINUTES`. |
| **`409`** | `SESSION_ALREADY_EXISTS` | Đơn `schedule_id` đã có `DispatchSession` trước đó. |
| **`409`** | `SESSION_ALREADY_ASSIGNED` | Gọi `/rounds` trên phiên đã được giao cho KTV (`ASSIGNED_EMPLOYEE`). |
| **`409`** | `MISSING_CUSTOMER_LOCATION` | Gọi `/rounds` trên phiên không có tọa độ khách hàng. |
| **`409`** | `ROUND_ALREADY_ACTIVE` | Gọi `/rounds` khi đang có đợt bắn đồng thời chưa hết hạn `OFFER_TIMEOUT_MS`. |
| **`409`** | `OFFER_EXPIRED` | KTV bấm `ACCEPT / REJECT` sau khi đã quá thời hạn `OFFER_TIMEOUT_MS`. |
| **`409`** | `SCHEDULE_ALREADY_HANDLED` | Đơn `Schedule` gốc vừa được cơ sở gán tay hoặc đổi trạng thái trên hệ thống cũ. |
| **`500`** | `INTERNAL_SERVER_ERROR` | Lỗi hệ thống ngoài dự kiến. |
