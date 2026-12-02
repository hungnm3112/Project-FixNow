# BƯỚC 2: TRUY VẾT & BÓC TÁCH TÁC NHÂN (7 CÂU HỎI TRUY VẾT ACTOR)

> **Đầu vào:** [Bước 1 — Khảo sát & Hiểu bài toán (`md/analysis/1-problem-survey.md`)](./1-problem-survey.md)
> **Chuẩn áp dụng:** [2_actor_identification_7_questions.md](../../.agents/rules/2-analysis/2_actor_identification_7_questions.md) & [SystemsThinking.md](../../.agents/rules/2-analysis/SystemsThinking.md)
> **Mục đích:** Chốt danh sách Actor tối giản bám sát thực tế vận hành `suachualaptop24h` & `24hgroup_noibo`: **Bảng 1 (4 Actor ➔ Đầu vào Bước 3 DFD Level 0)** và **Bảng 2 (1 Tác vụ tự động `AUTO-01` ➔ Đầu vào Bước 4 FDD)**.

---

## 1. Bảy Câu hỏi Truy vết Actor (Từ kết quả Bước 1)

| Thứ tự | Câu hỏi truy vết Actor | Nguồn ánh xạ từ Bước 1 | Kết quả Truy vết Đã Chốt (`[Đã xác nhận]`) |
|:---:|---|---|---|
| **Câu 1** | **Ai trực tiếp đưa dữ liệu mới vào hệ thống?** *(Primary Actor)* | Câu 1, Câu 2 & `DEC-01` | **Hệ thống 24h (`EXT-01`):** Khi đơn sửa tại nhà (`Type = 1`) đạt trạng thái `Status = "Đặt lịch thành công"` và `ID_Employee: []` (từ Web/App tạo mới hoặc sau khi CSKH xác nhận), Hệ thống 24h gọi API kích hoạt chia đơn (`schedule_id`) sang `Project-FixNow`. |
| **Câu 2** | **Ai tiếp nhận, duyệt hoặc xử lý bước tiếp theo?** *(Secondary Actor)* | Câu 4 & `DEC-02`, `DEC-03` | **Kỹ thuật viên nội bộ (`ACT-01`):** Nhân viên thuộc danh sách nhận đơn tại nhà (`is_eligible = true`) chủ động bật/tắt trạng thái trực (`is_available`) của mình và bấm **Nhận đơn** hoặc **Bỏ qua** trên màn hình/popup đếm ngược **30 giây**. |
| **Câu 3** | **Ai xem báo cáo, giám sát và ra quyết định?** *(Supervisory & Setup Actor)* | Câu 3 (`OBJ-01`, `OBJ-03`) & `DEC-02`, `DEC-03` | **Quản trị viên / Giám sát (`ACT-02`):** Thực hiện **Thiết lập động danh sách nhân viên nhận đơn tại nhà** (`is_eligible` & bật/tắt hộ `is_available`) và xem màn hình **Theo dõi trạng thái chia đơn** (tiến trình đếm ngược realtime và lịch sử các lượt bắn 30s). |
| **Câu 4** | **Khách hàng / Người dùng cuối tương tác trực tiếp hay gián tiếp?** *(Self-service User vs Data Entity)* | Câu 2 & `DEC-01` | **Tương tác GIÁN TIẾP 100%:** Khách hàng đặt lịch qua App/Website hoặc qua CSKH tạo bản ghi bên bảng `Schedule` của Hệ thống 24h ➔ **Loại Khách hàng khỏi Actor**. |
| **Câu 5** | **Hệ thống có trao đổi dữ liệu tự động với bên thứ 3 nào không?** *(External System Actor)* | Câu 1 & `DEC-01`, `DEC-05` | Có **2 Hệ thống ngoài (`External Systems`)**:<br>1. **Hệ thống 24h (`EXT-01`):** Gửi `schedule_id` cần chia đơn; chia sẻ DB `group24h` (`UserToken`) & DB `suachualaptop24h` (`Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`).<br>2. **Dịch vụ Bản đồ & Thông báo đẩy (`EXT-02`):** Phân giải `PositionUser` sang tọa độ GPS (`Geocoding`) và đẩy thông báo 30s qua Firebase FCM / Socket. |
| **Câu 6** | **Có nghiệp vụ nào tự động chạy ngầm theo thời gian/hàng đợi không?** *(Automated Process / Background Job)* | Câu 3 (`OBJ-02`) & `DEC-04` | **1 Tác vụ tự động duy nhất (`AUTO-01`) — Tiến trình điều phối bắn đơn xoay vòng 30s:** Lọc KTV thỏa `is_eligible = true` + `is_available = true` + Online GPS (`<= 15p`) trong bán kính `.env` (xếp gần ➔ xa) ➔ Bắn thông báo 30s cho KTV A ➔ Hết 30s chuyển sang KTV B ➔ Không ai nhận thì giữ nguyên `Status = "Đặt lịch thành công"` và `ID_Branch` ban đầu trên `Schedule`. |
| **Câu 7** | **Ai quản trị tài khoản, phân quyền và cấu hình nền tảng?** *(System Admin)* | `DEC-02`, `DEC-03`, `DEC-05` | Tài khoản & phiên đăng nhập kế thừa từ `UserToken` (`24hgroup_noibo`); danh sách nhân viên nhận đơn tại nhà do **Quản trị viên (`ACT-02`)** thiết lập động; còn tham số hằng số (bán kính km, 30s, 15p) đặt trong `.env` nên không phát sinh Actor cấu hình riêng. |

---

## 2. Áp dụng 4 Quy tắc Chuẩn hóa & Loại trừ Sai lầm

1. **Quy tắc 1 — Loại bỏ chức năng & vai trò trùng lặp:** Bỏ `Quản lý Cơ sở` khỏi Actor nhận fallback (vì đơn `Schedule` vốn đã có `ID_Branch` và `Status = "Đặt lịch thành công"`, không KTV nào nhận thì đơn tự ở lại danh sách chờ của Cơ sở đó); gộp quyền setup danh sách KTV và giám sát phiên chia đơn vào chung **`ACT-02 (Quản trị viên / Giám sát)`**.
2. **Quy tắc 2 — Phân biệt Actor vs. Data Entity:** Loại `Khách hàng` khỏi Actor; các bảng sẵn có trong hệ sinh thái (`Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation`, `CountSchedule`, `UserToken`) là Thực thể dữ liệu tích hợp ở Bước 5.
3. **Quy tắc 3 — Kiểm soát Hệ thống ngoài:** Chỉ giữ `EXT-01 (Hệ thống 24h)` và `EXT-02 (Dịch vụ Bản đồ Geocoding & Firebase FCM)`.
4. **Quy tắc 4 — Tác vụ tự động KHÔNG phải là Actor:** `AUTO-01` nằm bên trong ranh giới hệ thống nên đặt ở **Bảng 2** (không vẽ lên DFD Level 0 ở Bước 3, đưa vào cây FDD ở Bước 4).

---

## 3. Danh sách Chuẩn hóa (Đầu vào Bước 3, Bước 4 và Bước 5)

### Bảng 1: Danh sách Actor Chuẩn hóa *(Bên ngoài Ranh giới Hệ thống ➔ Đầu vào Bước 3 DFD Level 0)*

| Mã Actor | Tên Actor chuẩn hóa | Nhóm phân loại | Vai trò & Phạm vi Tương tác Chính với Hệ thống |
|:---:|---|---|---|
| **`ACT-01`** | **Kỹ thuật viên nội bộ** | Actor Con người (`Secondary`) | Nhân sự thuộc danh sách nhận đơn tại nhà (`is_eligible = true`) tự bật/tắt trạng thái trực (`is_available`) của mình và phản hồi **Nhận đơn / Bỏ qua** trên popup đếm ngược **30 giây**. |
| **`ACT-02`** | **Quản trị viên / Giám sát** | Actor Con người (`Admin & Supervisory`) | Thiết lập động danh sách nhân viên có thể nhận đơn tại nhà (`is_eligible` & điều chỉnh `is_available`), đồng thời theo dõi trạng thái chia đơn realtime và lịch sử các lượt bắn 30s. |
| **`EXT-01`** | **Hệ thống 24h (`suachualaptop24h` & `noibo`)** | Actor Hệ thống ngoài (`Primary & External`) | Kích hoạt chia đơn (`schedule_id`) khi đơn tại nhà (`Type = 1`) đạt `"Đặt lịch thành công"`; cung cấp DB `UserToken`, `Schedule`, `Employee`, `GroupUser`, `Branch`, `EmployeeLatestLocation` và lưu cập nhật `Schedule` (`ID_Employee`, `Status = "Nhân viên kiểm tra"`, `HistoryAction`), `CountSchedule`. |
| **`EXT-02`** | **Dịch vụ Bản đồ & Thông báo đẩy** | Actor Hệ thống ngoài (`External`) | Phân giải địa chỉ `PositionUser` sang tọa độ GPS (`Geocoding`) và bắn thông báo đẩy 30s qua Firebase FCM / Socket tới KTV. |

### Bảng 2: Danh sách Tác vụ Tự động Chạy ngầm *(Bên trong Ranh giới Hệ thống ➔ Đầu vào Bước 4 FDD)*

| Mã Tác vụ | Tên Tác vụ Tự động (`Queue / Worker`) | Cơ chế Kích hoạt & Logic Xử lý Lõi |
|:---:|---|---|
| **`AUTO-01`** | **Tiến trình điều phối bắn đơn xoay vòng 30s** | Kích hoạt ngay sau khi nhận `schedule_id` hợp lệ và phân giải được tọa độ khách:<br>1. Lọc KTV thỏa đồng thời: thuộc danh sách nhận đơn (`is_eligible = true`) + đang bật trực (`is_available = true`) + đang Online GPS (`EmployeeLatestLocation.last_updated <= 15p`) trong bán kính `DISPATCH_RADIUS_KM`, xếp từ gần đến xa.<br>2. Bắn thông báo 30s tuần tự (`KTV A ➔ KTV B`); quá 30s không nhận hoặc KTV bấm bỏ qua thì chuyển ngay sang người kế tiếp.<br>3. Hết danh sách không ai nhận ➔ kết thúc phiên, ghi `HistoryAction` và giữ nguyên `ID_Employee: []`, `Status = "Đặt lịch thành công"`, `ID_Branch` ban đầu trên `Schedule`. |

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
            A1["<b>ACT-01: Kỹ thuật viên nội bộ</b><br/>(Tự bật/tắt trực & Nhận/Bỏ qua 30s)"]
            A2["<b>ACT-02: Quản trị viên / Giám sát</b><br/>(Setup danh sách KTV & Theo dõi chia đơn)"]
        end
        subgraph SYS_EXT["Actor Hệ thống ngoài (External Systems)"]
            direction LR
            E1["<b>EXT-01: Hệ thống 24h</b><br/>(Kích hoạt schedule_id, DB 24h & Lưu Schedule)"]
            E2["<b>EXT-02: Dịch vụ Bản đồ & Push</b><br/>(Geocoding địa chỉ & Gửi FCM/Socket 30s)"]
        end
    end

    subgraph K2["2. BÊN TRONG RANH GIỚI HỆ THỐNG — CÁC TÁC VỤ TỰ ĐỘNG"]
        J1["<b>AUTO-01: Điều phối bắn đơn xoay vòng 30s</b><br/>(Lọc KTV thuộc danh sách + bật trực + GPS -> Bắn 30s -> Giữ ID_Branch)"]
    end

    subgraph K3["3. ĐỐI TƯỢNG BỊ LOẠI TRỪ KHỎI ACTOR — THỰC THỂ DỮ LIỆU"]
        direction TB
        D1["<b>Bảng mới của FixNow (4 Bảng gọn nhẹ)</b><br/>(TechnicianAvailability, DispatchSession, DispatchAttempt, AddressGeoCache)"]
        D2["<b>Bảng sẵn có của Hệ thống 24h</b><br/>(Schedule, Employee, GroupUser, Branch, EmployeeLatestLocation, CountSchedule, UserToken)"]
    end

    K1 ===>|"Đầu vào Bước 3"| B3(("Bước 3:<br/>Sơ đồ DFD Level 0"))
    K2 -.->|"Đầu vào Bước 4"| B4(("Bước 4:<br/>Cây chức năng FDD"))
    K3 -.->|"Đầu vào Bước 5"| B5(("Bước 5:<br/>Bảng Database"))
```
