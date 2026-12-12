# BƯỚC 2: TRUY VẾT & BÓC TÁCH TÁC NHÂN (7 CÂU HỎI TRUY VẾT ACTOR)

> **Đầu vào:** [Bước 1 — Khảo sát & Hiểu bài toán (`md/analysis/1-problem-survey.md`)](./1-problem-survey.md)
> **Chuẩn áp dụng:** [2_actor_identification_7_questions.md](../../.agents/rules/2-analysis/2_actor_identification_7_questions.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Chốt danh sách Actor tối giản bám sát thực tế vận hành `suachualaptop24h` & `24hgroup_noibo`: **Bảng 1 (4 Actor ➔ Đầu vào Bước 3 DFD Level 0)** và **Bảng 2 (1 Tác vụ tự động `AUTO-01` ➔ Đầu vào Bước 4 FDD)**.

---

## 1. Bảy Câu hỏi Truy vết Actor (Từ kết quả Bước 1)

| Thứ tự | Câu hỏi truy vết Actor | Nguồn ánh xạ từ Bước 1 | Kết quả Truy vết Đã Chốt (`[Đã xác nhận]`) |
|:---:|---|---|---|
| **Câu 1** | **Ai trực tiếp đưa dữ liệu mới vào hệ thống?** *(Primary Actor)* | Câu 1, Câu 2 & `DEC-01` | **Hệ thống 24h (`EXT-01`):** Cung cấp các đơn sửa tại nhà (`Type = 1`) đạt trạng thái `Status = "Đặt lịch thành công"`, `ID_Employee: []` trên bảng `Schedule` (hoặc gọi API kích hoạt theo `schedule_id`). |
| **Câu 2** | **Ai tiếp nhận, duyệt hoặc xử lý bước tiếp theo?** *(Secondary Actor)* | Câu 4 & `DEC-02`, `DEC-04`, `DEC-05` | **Kỹ thuật viên nội bộ (`ACT-01`):** Nhân viên có mặt trong `EmployeesAvailability` chủ động bật/tắt trạng thái trực (`is_available`), bấm **Nhận đơn / Bỏ qua** trên popup đếm ngược (thời gian chờ đọc từ `OFFER_TIMEOUT_MS`), và bấm **Hủy nhận đơn** (khi đơn đang ở `"Nhân viên kiểm tra"`) để hệ thống bắn lại. |
| **Câu 3** | **Ai xem báo cáo, giám sát và ra quyết định?** *(Supervisory Actor)* | `DEC-03` | **Không phát sinh màn hình giám sát riêng:** Lịch sử kết quả chia đơn, hủy nhận đơn và chuyển về cơ sở đều ghi trực tiếp vào `Schedule.HistoryAction` sẵn có của Hệ thống 24h. |
| **Câu 4** | **Khách hàng / Người dùng cuối tương tác trực tiếp hay gián tiếp?** *(Self-service User vs Data Entity)* | Câu 2 & `DEC-01` | **Tương tác GIÁN TIẾP 100%:** Khách hàng đặt lịch qua App/Website hoặc qua CSKH tạo bản ghi trên bảng `Schedule` ➔ **Loại Khách hàng khỏi Actor**. |
| **Câu 5** | **Hệ thống có trao đổi dữ liệu tự động với bên thứ 3 nào không?** *(External System Actor)* | Câu 1 & `DEC-01`, `DEC-06` | Có **2 Hệ thống ngoài (`External Systems`)**:<br>1. **Hệ thống 24h (`EXT-01`):** Chia sẻ DB `group24h` (`UserToken`, `Permission`) & DB `suachualaptop24h` (`Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`).<br>2. **Dịch vụ Bản đồ & Thông báo đẩy (`EXT-02`):** Phân giải `PositionUser` sang tọa độ GPS (`Geocoding`) và đẩy thông báo đồng thời qua Firebase FCM / WebPush / Socket.IO. |
| **Câu 6** | **Có nghiệp vụ nào tự động chạy ngầm theo thời gian/hàng đợi không?** *(Automated Process / Background Job)* | Câu 3 (`OBJ-02`) & `DEC-01`, `DEC-04` | **1 Tác vụ tự động hợp nhất (`AUTO-01`) — Tiến trình quét lịch hẹn theo ca & bắn đơn đồng thời 3 đợt (`3km -> 7km -> 10km`):**<br>• Trong ca `08:00 - 19:00` (gồm quét mở ca `08:00` gom đơn ngoài giờ `19:00 -> 08:00` và đơn KTV hủy ban đêm), tự động bắt các đơn có `DateScheduled` sắp tới `<= DISPATCH_LEAD_TIME_MINUTES`.<br>• Quét 3 đợt bán kính `3km -> 7km -> 10km` (đợt trống nhảy ngay), loại trừ KTV đang có đơn tại nhà (`Type = 1`) hôm nay ở `"Nhân viên kiểm tra"` / `"Đang sửa"`, bắn đồng thời với hạn `OFFER_TIMEOUT_MS`; hết 3 đợt không ai nhận thì chuyển về cơ sở (`KEPT_AT_BRANCH`). |
| **Câu 7** | **Ai quản trị tài khoản, phân quyền và cấu hình nền tảng?** *(System Admin)* | Câu 3 (`OBJ-01`) & `DEC-02`, `DEC-06` | **Quản trị viên (`ACT-02`):** Được phân quyền qua bảng `Permission` (`group24h`), thực hiện **Thiết lập động danh sách nhân viên nhận đơn tại nhà** (thêm/xóa khỏi `EmployeesAvailability` & bật/tắt hộ `is_available`). Tham số vận hành đặt trong `.env`. |

---

## 2. Áp dụng 4 Quy tắc Chuẩn hóa & Loại trừ Sai lầm

1. **Quy tắc 1 — Loại bỏ chức năng & vai trò trùng lặp:** Bỏ `Quản lý Cơ sở` khỏi Actor nhận fallback (hết 3 đợt không ai nhận thì đơn tự ở lại danh sách chờ của Cơ sở trên `Schedule`) và bỏ màn hình Theo dõi chia đơn riêng.
2. **Quy tắc 2 — Phân biệt Actor vs. Data Entity:** Loại `Khách hàng` khỏi Actor; các bảng sẵn có (`Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`, `UserToken`, `Permission`) là Thực thể dữ liệu tích hợp ở Bước 5.
3. **Quy tắc 3 — Kiểm soát Hệ thống ngoài:** Chỉ giữ `EXT-01 (Hệ thống 24h)` và `EXT-02 (Dịch vụ Bản đồ Geocoding & Firebase FCM / WebPush / Socket.IO)`.
4. **Quy tắc 4 — Tác vụ tự động KHÔNG phải là Actor:** `AUTO-01` nằm bên trong ranh giới hệ thống nên đặt ở **Bảng 2** (không vẽ lên DFD Level 0 ở Bước 3, đưa vào cây FDD ở Bước 4).

---

## 3. Danh sách Chuẩn hóa (Đầu vào Bước 3, Bước 4 và Bước 5)

### Bảng 1: Danh sách Actor Chuẩn hóa *(Bên ngoài Ranh giới Hệ thống ➔ Đầu vào Bước 3 DFD Level 0)*

| Mã Actor | Tên Actor chuẩn hóa | Nhóm phân loại | Vai trò & Phạm vi Tương tác Chính với Hệ thống |
|:---:|---|---|---|
| **`ACT-01`** | **Kỹ thuật viên nội bộ** | Actor Con người (`Secondary`) | Nhân sự có mặt trong bảng `EmployeesAvailability` tự bật/tắt trạng thái trực (`is_available`), phản hồi **Nhận đơn / Bỏ qua** trên popup đếm ngược (`OFFER_TIMEOUT_MS`), và **Hủy nhận đơn** (khi đang `"Nhân viên kiểm tra"`) để bắn lại đơn. |
| **`ACT-02`** | **Quản trị viên** | Actor Con người (`Admin`) | Thiết lập động danh sách nhân viên có thể nhận đơn tại nhà (thêm/xóa khỏi `EmployeesAvailability`) và điều chỉnh trạng thái trực (`is_available`) cho từng nhân viên. |
| **`EXT-01`** | **Hệ thống 24h (`suachualaptop24h` & `noibo`)** | Actor Hệ thống ngoài (`Primary & External`) | Cung cấp đơn tại nhà (`Type = 1`, `"Đặt lịch thành công"`) và các DB `UserToken`, `Permission`, `Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`; lưu kết quả cập nhật `Schedule`, `CountSchedule`. |
| **`EXT-02`** | **Dịch vụ Bản đồ & Thông báo đẩy** | Actor Hệ thống ngoài (`External`) | Phân giải địa chỉ `PositionUser` sang tọa độ GPS (`Geocoding`) và đẩy thông báo đồng thời + tín hiệu đóng popup qua Firebase FCM / WebPush / Socket.IO tới KTV. |

### Bảng 2: Danh sách Tác vụ Tự động Chạy ngầm *(Bên trong Ranh giới Hệ thống ➔ Đầu vào Bước 4 FDD)*

| Mã Tác vụ | Tên Tác vụ Tự động (`Queue / Worker`) | Cơ chế Kích hoạt & Logic Xử lý Lõi |
|:---:|---|---|
| **`AUTO-01`** | **Tiến trình quét lịch hẹn theo ca & bắn đơn đồng thời 3 đợt (`3/7/10km`)** | 1. **Quét đơn theo `DateScheduled` & Ca `08:00 - 19:00`:** Ngoài giờ tạm dừng; đúng `08:00` sáng gom toàn bộ đơn hẹn `[19:00 hôm qua .. 09:00 hôm nay]` + đơn KTV hủy ngoài giờ; trong ca bắt tức thì đơn có `DateScheduled <= now + DISPATCH_LEAD_TIME_MINUTES` và `< 19:00` hôm nay.<br>2. **Quét 3 đợt bán kính `DISPATCH_RADIUS_TIERS_KM` (`3km -> 7km -> 10km`):** Lọc KTV `is_available = true`, Online GPS (`<= GPS_ONLINE_MINUTES`), chưa nằm trong `tried_employee_ids` / `canceled_employee_ids`, và không có đơn `Type = 1` hôm nay đang `"Nhân viên kiểm tra"` / `"Đang sửa"`. Đợt nào `0` KTV thì nhảy thẳng ngay sang đợt kế tiếp.<br>3. **Bắn đồng thời & Thu hồi:** Bắn cùng lúc cho toàn bộ KTV đủ điều kiện trong đợt, đếm ngược theo `OFFER_TIMEOUT_MS`; hết giờ hoặc tất cả bấm Bỏ qua thì chuyển sang đợt kế tiếp; hết cả 3 đợt không ai nhận thì chuyển `KEPT_AT_BRANCH` (đơn về cơ sở). |

---

## 4. Sơ đồ Phân loại Actor & Ranh giới Hệ thống

```mermaid
%%{init: {
  'theme': 'dark',
  'themeVariables': {
    'fontSize': '14px'
  },
  'flowchart': {
    'subGraphTitleMargin': { 'top': 25, 'bottom': 45 },
    'nodeSpacing': 25,
    'rankSpacing': 50,
    'padding': 20
  }
}}%%
flowchart LR
    subgraph K1["1. BÊN NGOÀI RANH GIỚI HỆ THỐNG — CÁC ACTOR CHUẨN HÓA"]
        direction TB
        subgraph HUM["Actor Con người (Human Actors)"]
            direction LR
            A1["<b>ACT-01: Kỹ thuật viên nội bộ</b><br/>(Bật/tắt trực, Nhận/Bỏ qua & Hủy đơn bắn lại)"]
            A2["<b>ACT-02: Quản trị viên</b><br/>(Setup động danh sách KTV nhận đơn)"]
        end
        subgraph SYS_EXT["Actor Hệ thống ngoài (External Systems)"]
            direction LR
            E1["<b>EXT-01: Hệ thống 24h</b><br/>(Đơn Schedule, DB 24h & Lưu kết quả)"]
            E2["<b>EXT-02: Dịch vụ Bản đồ & Push</b><br/>(Geocoding địa chỉ & FCM/WebPush/Socket)"]
        end
    end

    subgraph K2["2. BÊN TRONG RANH GIỚI HỆ THỐNG — CÁC TÁC VỤ TỰ ĐỘNG"]
        J1["<b>AUTO-01: Quét lịch theo ca & Bắn đồng thời 3 đợt (3/7/10km)</b><br/>(Gom đơn 08h, lọc KTV bận, bắn đồng thời theo OFFER_TIMEOUT_MS -> Chốt hoặc Về cơ sở)"]
    end

    subgraph K3["3. ĐỐI TƯỢNG BỊ LOẠI TRỪ KHỎI ACTOR — THỰC THỂ DỮ LIỆU"]
        direction TB
        D1["<b>Bảng mới của FixNow (Đúng 2 Bảng gọn nhẹ)</b><br/>(EmployeesAvailability, DispatchSession)"]
        D2["<b>Bảng sẵn có của Hệ thống 24h</b><br/>(Schedule, Employee, GroupUser, Branch, EmployeeLatestLocation, CountSchedule, UserToken, Permission)"]
    end

    K1 ===>|"Đầu vào Bước 3"| B3(("Bước 3:<br/>Sơ đồ DFD Level 0"))
    K2 -.->|"Đầu vào Bước 4"| B4(("Bước 4:<br/>Cây chức năng FDD"))
    K3 -.->|"Đầu vào Bước 5"| B5(("Bước 5:<br/>Bảng Database"))
```
