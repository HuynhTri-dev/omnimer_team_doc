# Domain Terminology & Locked Metric Contracts (Phase 2: Control & Analytics)

**Mô tả:** Tài liệu này chuẩn hóa toàn bộ thuật ngữ nghiệp vụ (Domain Terminology), công thức toán học khóa cứng (Locked Metric Contracts), ngưỡng cảnh báo và ranh giới phân quyền cho phân hệ **Phase 2: Control & Analytics**. Tài liệu đóng vai trò là "nguồn chân lý duy nhất" về ngữ nghĩa giúp Product, Dev, QA và Ban Lãnh đạo hiểu đồng nhất với nền tảng [Từ điển Phase 1](../02-phase1-omniproject/omniproject_core/00_domain_terminology.md).

---

## 1. Hệ thống Phân cấp & Ngữ cảnh Kế thừa từ Phase 1

Phase 2 vận hành trên cấu trúc phân cấp đa tầng (Multi-tenant Hierarchy) đã định nghĩa tại [FR-PRJ-000](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) và [FR-ORG-001](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md):

* **Organization & Workspace (`workspace_id`):** Ranh giới cách ly dữ liệu tuyệt đối (Multi-tenant Isolation). Mọi bản ghi KPI, Capacity/Skill, cấu hình `BAC`/`Hourly Rate`, và điểm `CRS` bắt buộc gắn `workspace_id` và lọc theo `workspace_id` trên 100% truy vấn.
* **Portfolio & Project (`project_id`):** Tập hợp dự án cấp chiến lược (Portfolio) và không gian thực thi cụ thể (Project). Là đơn vị tính toán EVM (`BAC`, `PV`, `EV`, `AC`) và phân loại rủi ro RAG (`CRS`).
* **Root Task vs. Subtask (`parent_task_id`):**
  * **Root Task (`parent_task_id IS NULL`):** Đơn vị công việc cấp cao nhất trong Project. Để tránh đếm trùng (double-counting) nỗ lực và giá trị, mọi thuật toán Phase 2 gồm **`S_task`**, **Tier 2 Sprint `Workload`**, **`Velocity_TB_3_Sprint`**, **`EV`**, và **`wip_violation_count`** đều chỉ tính trên **Root Tasks**.
  * **Subtask (`parent_task_id IS NOT NULL`):** Tác vụ con hỗ trợ chia nhỏ thực thi (`FR-PRJ-006`), không cộng lặp `story_points` vào `Workload` hay `EV` của Root Task cha.
* **Metric Contract (`BR-005`):** Bộ quy tắc toán học khóa cứng (hardcoded formulas) do hệ thống quản lý ở tầng nền tảng; các đội dự án không thể tự ý sửa hệ số/trọng số để làm đẹp báo cáo.
* **Evaluation Cycle (`KPI_Metric_Contract`):** Chu kỳ đánh giá KPI (thường theo tháng, ví dụ `cycle_code = "2026-09"`) đóng băng cấu hình trọng số/ngưỡng xếp loại và gồm 4 trạng thái vòng đời: `OPEN` (đang mở, cho phép upsert khi reopen) $\rightarrow$ `LOCKED` (chốt số liệu, đóng băng CRUD) $\rightarrow$ `APPROVED` (HR Manager đã duyệt) $\rightarrow$ `SYNCED` (đã đẩy thành công sang HRM).

---

## 2. Thuật ngữ Quản trị Hiệu suất & KPI Anti-Gaming (`FR-KPI-001`)

### 2.1 Điểm KPI của Task ($S_{task}$)
* **Định nghĩa:** Điểm hiệu suất chuẩn hóa của một Root Task hoàn thành (`DONE`), được tính tự động bởi Scoring Engine theo công thức khóa cứng:
  $$S_{task} = W_{size} \times (0.5 \times C_{ontime} + 0.3 \times C_{quality} + 0.2 \times C_{wip})$$
* **Các thành phần khóa cứng:**
  * **$W_{size}$ (Size Weight — Trọng số độ phức tạp):** Ánh xạ từ `task.story_points` theo dãy Fibonacci $\{1, 2, 3, 5, 8, 13\}$ hoặc bảng ánh xạ cấu hình trong Metric Contract của Workspace. Nếu Task không gắn `story_points`, hệ thống áp dụng giá trị mặc định chuẩn hóa `1.0` và ghi nhãn `[CONTRACT-DEFAULT]` vào nhật ký tính điểm.
  * **$C_{ontime}$ (On-time Coefficient — Hệ số đúng hạn, trọng số $0.5$):** Bằng $1.0$ nếu hoàn thành đúng hoặc trước hạn (`actual_completed_at <= due_date`), trừ $0.1$ cho mỗi ngày trễ, tối thiểu là $0.0$:
    $$C_{ontime} = \max(0.0,\; 1.0 - 0.1 \times \text{days\_late})$$
    *(Ví dụ chuẩn: Trễ $2$ ngày $\Rightarrow C_{ontime} = \max(0.0,\; 1.0 - 2 \times 0.1) = 0.8$; trễ $\ge 10$ ngày $\Rightarrow C_{ontime} = 0.0$).*
  * **$C_{quality}$ (Quality Coefficient — Hệ số chất lượng, trọng số $0.3$):** Bằng $1.0$ nếu Task đạt QA ngay lần đầu (`reopen_count = 0`), trừ $0.2$ cho mỗi vòng bị mở lại (`Reopen`), tối thiểu là $0.0$:
    $$C_{quality} = \max(0.0,\; 1.0 - 0.2 \times \text{reopen\_count})$$
    *(Ví dụ: Reopen $\ge 5$ lần $\Rightarrow C_{quality} = 0.0$).*
  * **$C_{wip}$ (WIP Compliance Coefficient — Hệ số tuân thủ WIP Limit, trọng số $0.2$):** Kế thừa trực tiếp từ Phase 1 ([FR-PRJ-002](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md)). Bằng $1.0$ nếu trong suốt vòng đời thực thi Task không vi phạm giới hạn WIP, trừ $0.2$ cho mỗi lần vi phạm WIP, tối thiểu là $0.0$:
    $$C_{wip} = \max(0.0,\; 1.0 - 0.2 \times \text{wip\_violation\_count})$$
    *(Ví dụ: Vi phạm $\ge 5$ lần $\Rightarrow C_{wip} = 0.0$).*

### 2.2 Ngữ nghĩa Sự kiện Vi phạm WIP (`wip_violation_count`)
* **Định nghĩa:** Bộ đếm số lần vi phạm WIP được lưu vết (persisted) gắn với một Root Task trong vòng đời thực thi (từ lúc vào `TODO`/`IN_PROGRESS` đến `DONE`).
* **Quy tắc ghi nhận (Idempotent theo `transition_event_id`):** `wip_violation_count` tăng `+1` khi xảy ra một trong hai sự kiện đã lưu thành công vào Database:
  1. Chuyển trạng thái Task vào cột có cấu hình `Workflow_Status.wip_limit != NULL` thông qua thao tác **WIP Override (`FR-PRJ-002.4` / `BL-PRJ-002.2`)** khi cột đã đạt/vượt ngưỡng.
  2. Gán hoặc kéo Task vào trạng thái thực thi (`IN_PROGRESS`/`IN_REVIEW`) khiến số Root Task song song của assignee vượt ngưỡng Tier 1 WIP cá nhân (trạng thái override được lưu).
* **Ngoại lệ quan trọng:** Các thao tác kéo thả bị hệ thống chặn ngay (`HTTP 403 Forbidden` theo `BL-PRJ-002.1`) và không làm thay đổi trạng thái trong Database **không** làm tăng `wip_violation_count`.

### 2.3 Idempotency khi Reopen trong Kỳ Mở (Open-Cycle Reopen Idempotency)
* Khi `KPI_Metric_Contract.status = OPEN`, mỗi cặp `(contract_id / cycle_id, task_id)` chỉ tồn tại **duy nhất 1 bản ghi điểm (`Task_KPI_Score`)**.
* Nếu Task trải qua chuỗi `Done -> Reopen -> Done` trong cùng kỳ `OPEN`, hệ thống thực hiện **upsert ghi đè** bản ghi hiện hành với `reopen_count` tăng `+1` và tính lại $S_{task}$, tuyệt đối không tạo bản ghi trùng lặp.
* Khi kỳ đánh giá đã chuyển sang `LOCKED` / `APPROVED` / `SYNCED`, bản ghi bị đóng băng hoàn toàn theo `BL-KPI-001.1`.

### 2.4 Nhật ký Bất biến, Yêu cầu Điều chỉnh & Bản ghi Bù trừ
* **Immutable Audit Log (`BL-KPI-001.1`):** Nguyên tắc bất biến của dữ liệu KPI đã chốt. Mọi câu lệnh `UPDATE` hoặc `DELETE` trực tiếp lên bản ghi điểm đã khóa trong Database đều bị chặn ở tầng ứng dụng lẫn phân quyền DB — **kể cả Workspace Admin**.
* **`Adjustment_Request` (Thực thể `KPI_Adjustment_Request` — Yêu cầu Điều chỉnh KPI):** Phiếu yêu cầu chính thức do `HR Specialist` hoặc `Workspace Admin` khởi tạo khi cần hiệu chỉnh điểm sau khi kỳ đã chốt (ví dụ: sự cố hạ tầng bất khả kháng hoặc Task bị reopen sau khi chốt kỳ). Bắt buộc ghi rõ lý do (`reason`), số điểm điều chỉnh (`delta_score`), và tham chiếu bản ghi gốc.
* **Maker-Checker Rule:** Cơ chế kiểm soát chéo bắt buộc **`requester_id != approver_id`**. Hệ thống cấm tuyệt đối hành vi tự phê duyệt yêu cầu do chính mình tạo (**Self-Approval** trả về `HTTP 403 SELF_APPROVAL_PROHIBITED`, áp dụng cho mọi vai trò kể cả `Workspace Admin` và `HR Manager`).
* **Offset Record (`KPI_Adjustment_Offset` — Bản ghi Bù trừ):** Bản ghi tài chính/điểm số sinh ra sau khi `KPI_Adjustment_Request (Adjustment_Request)` được phê duyệt hợp lệ, ghi nhận giá trị cộng/trừ (`+` hoặc `-`) áp dụng vào kỳ bù trừ/hiện hành mà vẫn giữ nguyên bản ghi gốc bất biến trong lịch sử.

### 2.5 Outbound HRM Sync & `audit_hash`
* **Outbound HRM Sync (`FR-KPI-001.4` / Global RTM Ref: `FR-KPI-002`):** Cơ chế đẩy dữ liệu tổng hợp Scorecard cuối tháng sang hệ thống HRM/Payroll bên ngoài qua giao thức `POST` JSON khi kỳ đánh giá ở trạng thái `APPROVED`, hỗ trợ khóa `idempotency_key` khi retry.
* **Mã hóa & Toàn vẹn:** Payload đồng bộ bắt buộc được mã hóa **AES-256 (AES-256-GCM)** trên kênh truyền **TLS 1.2+/1.3** và đính kèm trường **`audit_hash`** (chuỗi băm **SHA-256** tính từ dữ liệu chuẩn hóa của bản ghi Scorecard) để phát hiện mọi hành vi can thiệp/sửa đổi trái phép (tampering) giữa OmniMer và HRM.

---

## 3. Thuật ngữ Quản trị Nguồn lực & Điểm nghẽn (`FR-RES-001`)

### 3.1 Capacity Overload (Cảnh báo Quá tải 2 Tầng)
Hệ thống đánh giá quá tải nhân sự qua mô hình 2 tầng bổ trợ lẫn nhau:
* **Tầng 1 (Real-time / Task-level):** Kiểm tra tức thì giới hạn **WIP Limit** kế thừa từ Phase 1 ([FR-PRJ-002](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md)) — bao gồm `Workflow_Status.wip_limit` của cột và ngưỡng số lượng Root Task đang thực thi song song (`IN_PROGRESS`/`IN_REVIEW`) của một nhân sự — ngay tại thời điểm kéo thẻ hoặc gán `assignee_id`.
* **Tầng 2 (Sprint / Resource-level):** Kiểm tra tổng khối lượng Story Points cam kết trong Sprint so với năng lực thực tế lịch sử của từng nhân sự:
  $$\text{Workload} = \sum (\text{Story points of active Root Tasks in Sprint})$$
  * **Ngưỡng Báo Đỏ (Red Alert):** Kích hoạt khi $\text{Workload} > \text{Velocity\_Trung\_Bình\_3\_Sprint\_Gần\_Nhất} \times 1.1$ (tức vượt quá **$110\%$** năng lực trung bình). Nếu $\text{Workload} \le \text{Velocity\_TB\_3\_Sprint} \times 1.1$, trạng thái vẫn trong vùng cho phép (không bật Red Alert).
  * **Quy tắc Dẫn xuất `Velocity_TB_3_Sprint` & Root-Task-Only:**
    * Chỉ cộng `story_points` của **Root Tasks (`parent_task_id IS NULL`)**.
    * `Velocity_Trung_Bình_3_Sprint_Gần_Nhất` của từng nhân sự được dẫn xuất từ [FR-PRJ-009](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) và [FR-PRJ-012.2](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) bằng trung bình cộng Story Points các Root Task ở trạng thái `DONE` của nhân sự đó qua tối đa `3` Sprint `CLOSED` gần nhất có tham gia.
    * **Fallback khi thiếu lịch sử:** Nếu nhân sự/dự án mới có `1` hoặc `2` Sprint `CLOSED`, chia trung bình trên đúng số Sprint hiện có (`1` hoặc `2`). Nếu có `0` Sprint `CLOSED`, sử dụng tham số `default_sprint_velocity_sp` cấu hình từ `Member_Capacity` (gắn cờ `BASELINE_ESTIMATED`), tuyệt đối không chia hoặc so sánh với `0`.

### 3.2 Skill Tag & `Bus Factor = 1`
* **Skill Tag:** Nhãn năng lực chuyên môn gắn cho thành viên dự án và yêu cầu đầu vào của Task (ví dụ: `"DevOps"`, `"Payment-Gateway"`, `"Security-Audit"`).
* **`Bus Factor` (Hệ số Rủi ro Tập trung Tri thức):** Số lượng thành viên đang ở trạng thái `ACTIVE` trong Project sở hữu Skill Tag cần thiết để gánh vác công việc đó.
  * **`Bus Factor = 1` (Cảnh báo màu Vàng / Amber Warning):** Kích hoạt khi một Task yêu cầu một Skill Tag (ví dụ `"DevOps"`) mà toàn Project chỉ có **đúng $1$** thành viên `ACTIVE` sở hữu Skill Tag đó. Nếu người này nghỉ phép hoặc rời dự án, tiến độ công việc sẽ bị tê liệt.
  * **`Skill Gap` (`Bus Factor = 0`):** Trạng thái không có thành viên `ACTIVE` nào trong Project sở hữu Skill Tag mà Task yêu cầu (cảnh báo thiếu hụt năng lực nghiêm trọng để tuyển mới/điều chuyển).

---

## 4. Thuật ngữ Tài chính Dự án — Earned Value Management (`FR-FIN-001`)

### 4.1 Bộ Chỉ số Nền tảng EVM
* **BAC (Budget at Completion):** Tổng ngân sách dự toán được phê duyệt cho toàn bộ phạm vi dự án.
* **PV (Planned Value):** Giá trị kế hoạch theo đường cơ sở tiến độ thời gian tại thời điểm đánh giá $t$ (ví dụ: phân bổ tuyến tính hoặc theo milestone từ `project_start` đến `project_end`).
* **EV (Earned Value — Giá trị Đạt được):** Giá trị ngân sách tương ứng với khối lượng công việc thực tế đã hoàn thành chuẩn DoD tại thời điểm $t$ (chỉ tính **Root Tasks** `parent_task_id IS NULL`; nếu Task `Done` bị `Reopen`, `completed_at` bị reset về `NULL` theo `FR-PRJ-012` và `EV` tự động loại trừ Task đó):
  $$\text{EV} = \left(\frac{\sum \text{Story Points của các Root Task đã Done}}{\sum \text{Tổng Story Points kế hoạch (Root Tasks)}}\right) \times \text{BAC} = (\%\text{ Story Points đã Done}) \times \text{BAC}$$
* **AC (Actual Cost — Chi phí Thực tế):** Tổng chi phí nhân công thực tế phát sinh từ giờ công ghi nhận trong Phase 1 ([FR-PRJ-014](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-014_time_tracking.md)):
  $$\text{AC} = \sum (\text{Hourly Rate nhân sự tại logged\_date} \times \text{Logged Hours từ FR-PRJ-014})$$
  * **Effective-Dated `Hourly Rate`:** Đơn giá giờ công của mỗi nhân sự gắn ngày hiệu lực `effective_from <= time_log.logged_date`. Mọi cập nhật tăng/giảm `Hourly Rate` mới chỉ áp dụng cho các `Time_Log` từ ngày `effective_from` trở đi, **không** làm sai lệch hồi tố `AC` của các kỳ/log đã phát sinh trước đó.

### 4.2 Bộ Chỉ số Đo lường Hiệu quả & Dự báo EVM
* **SPI (Schedule Performance Index — Chỉ số Hiệu suất Tiến độ):**
  $$\text{SPI} = \frac{\text{EV}}{\text{PV}}$$
  * $\text{SPI} < 1.0$: Dự án đang **Trễ tiến độ (Behind Schedule)**; $\text{SPI} \ge 1.0$: Đúng hoặc vượt tiến độ. Nếu $\text{PV} = 0$, hiển thị `N/A` (tránh chia cho `0`).
* **CPI (Cost Performance Index — Chỉ số Hiệu suất Chi phí):**
  $$\text{CPI} = \frac{\text{EV}}{\text{AC}}$$
  * $\text{CPI} < 1.0$: Dự án đang **Vượt ngân sách / Thâm hụt chi phí (Over Budget)** — hiển thị cảnh báo Đỏ trên EVM Dashboard; $\text{CPI} \ge 1.0$: Trong ngân sách. Nếu $\text{AC} = 0$, hiển thị `N/A`.
* **EAC (Estimate at Completion — Dự báo Tổng Chi phí Hoàn thành):**
  $$\text{EAC} = \frac{\text{BAC}}{\text{CPI}}$$
  * Dự báo tổng số tiền cuối cùng sẽ tiêu tốn nếu hiệu suất chi phí giữ nguyên ở mức `CPI` hiện tại. Nếu `CPI = 0` (`EV = 0`) hoặc `CPI = N/A`, hiển thị `N/A`.

### 4.3 Edge Case `EC-01` (Cảnh báo Thiếu Log Timesheet)
* **Hiện tượng:** Nhân sự quên hoặc chậm ghi nhận timesheet (`Time_Log`), dẫn đến `AC` thấp giả tạo và làm chỉ số `CPI = EV / AC` bị **cao ảo**, che giấu tình trạng vượt chi phí thực tế.
* **Quy tắc Xử lý (`EC-01`):** Hệ thống kích hoạt **Cảnh báo màu Vàng (`Amber/Yellow Warning`)** khi:
  $$\text{Logged hours} < 80\% \times \text{Expected hours của Sprint}$$
* **Dẫn xuất `Expected hours`:** Tính đến thời điểm đánh giá $t$, `Expected hours` được dẫn xuất từ dữ liệu Phase 1 ([FR-PRJ-011](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md)): lấy tổng `Member_Capacity.daily_capacity_hours` (mặc định `8.0h/ngày`) của các thành viên thuộc Sprint trên các ngày làm việc (Thứ 2–Thứ 6) trong khoảng `[sprint_start, min(t, sprint_end)]`, trừ đi các ngày nghỉ `Member_Leave` đã `APPROVED` (`FULL_DAY` trừ `100%`, `HALF_DAY` trừ `50%`).

---

## 5. Thuật ngữ Phân tích Lãnh đạo & Ma trận Rủi ro (`FR-ANA-001`)

### 5.1 Tỷ lệ Vi phạm WIP (`WIP Violation Rate`)
* **Định nghĩa:** Thước đo kỷ luật luồng công việc kế thừa từ Phase 1 ([FR-PRJ-002](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md)) trong cửa sổ đánh giá (Sprint đang `ACTIVE`, hoặc `30` ngày gần nhất đối với bảng Kanban thuần).
* **Công thức Chuẩn & Bảo vệ Mẫu số Bằng 0 (Zero-Denominator Guard):**
  $$\text{WIP Violation Rate (\%)} = \begin{cases} 0\%, & \text{nếu } N_{\text{transitions}} = 0\text{ (không có cột cấu hình } \text{wip\_limit} \text{ hoặc chưa có chuyển trạng thái)} \\ \left(\frac{N_{\text{wip\_violations}}}{N_{\text{transitions}}}\right) \times 100\%, & \text{ngược lại} \end{cases}$$
  * $N_{\text{wip\_violations}}$: Số lượt chuyển trạng thái/gán việc phát sinh `WIP Override` (`FR-PRJ-002.4`) hoặc vượt Tier 1 WIP được ghi nhận trong cửa sổ đánh giá.
  * $N_{\text{transitions}}$: Tổng số lượt chuyển trạng thái hợp lệ đi vào các cột có cấu hình `Workflow_Status.wip_limit != NULL`.

### 5.2 Điểm Rủi ro Tổng hợp (`CRS` — Composite Risk Score)
* **Định nghĩa:** Chỉ số rủi ro tổng hợp của một Project trên thang điểm từ **`0` đến `100`**, kết hợp 4 tín hiệu định lượng từ tiến độ, chi phí, nguồn lực và kỷ luật quy trình:

| Thành phần Tín hiệu | Nguồn Dữ liệu | Điều kiện Kích hoạt | Điểm Cộng (`CRS`) |
|---|---|---|---|
| **Rủi ro Tiến độ (`SPI`)** | `FR-FIN-001` | $\text{SPI} < 0.8$ *(nếu `N/A` không cộng, gắn cờ `INSUFFICIENT_DATA`)* | **`+35 pts`** |
| **Rủi ro Chi phí (`CPI`)** | `FR-FIN-001` | $\text{CPI} < 0.85$ *(nếu `N/A` không cộng, gắn cờ `INSUFFICIENT_DATA`)* | **`+35 pts`** |
| **Rủi ro Điểm nghẽn Tri thức** | `FR-RES-001` | Phát sinh $\text{Bus Factor} = 1$ trong Project | **`+15 pts`** |
| **Rủi ro Kỷ luật Luồng WIP** | Phase 1 `FR-PRJ-002` | $\text{WIP Violation Rate} > 20\%$ | **`+15 pts`** |
| **Tổng Thang điểm Tối đa** | — | Cả 4 điều kiện kích hoạt | **`100 pts`** |

### 5.3 Phân loại Ngưỡng RAG (Red–Amber–Green Classification)
* **🔴 RED ($\text{CRS} \ge 60$):** **Nguy hiểm** — Kích hoạt cơ chế *Management by Exception*, tự động leo thang cảnh báo lên Ban Lãnh đạo (`Portfolio Manager / CEO` & `Workspace Admin`) để can thiệp trực tiếp.
* **🟠 AMBER ($30 \le \text{CRS} < 60$):** **Cảnh báo** — Giao cho `Project Manager (PM)` chủ động xử lý, điều phối lại tiến độ/chi phí/nguồn lực trước khi trượt sang ngưỡng Đỏ.
* **🟢 GREEN ($\text{CRS} < 30$):** **An toàn** — Dự án vận hành ổn định trong ngưỡng kiểm soát, không làm nhiễu bảng điều hành Lãnh đạo.

---

## 6. Thuật ngữ Vai trò & Phân quyền (RBAC — Phase 1 + Phase 2 Scopes)

Phase 2 kế thừa 4 vai trò nền tảng từ Phase 1 ([FR-PRJ-000](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md)) và bổ sung các phạm vi năng lực (capability scopes) chuyên biệt cho kiểm soát KPI, Nhân sự, Tài chính và Danh mục điều hành:

| Vai trò / Scope | Nguồn Gốc | Phạm vi Quyền hạn Chính trong Phase 2 | Ranh giới Bảo mật & Hạn chế Bắt buộc |
|---|---|---|---|
| **`Workspace Admin`** | Phase 1 | Cấu hình Metric Contract ($W_{size}$), Endpoint HRM, `BAC`, `Hourly Rate`; xem toàn bộ Dashboard; tạo `Adjustment_Request`. | **Bị chặn** sửa/xóa trực tiếp điểm KPI đã chốt (`BL-KPI-001.1`); **bị chặn** tự duyệt `Adjustment_Request` do mình tạo (`requester_id != approver_id`). |
| **`Portfolio Manager / CEO`** | Phase 2 Scope *(Executive)* | Xem toàn bộ Workspace: `FR-ANA-001` RAG Heatmap, `FR-FIN-001` EVM & `Hourly Rate`, `FR-RES-001` Cross-project Overload & `Bus Factor`. | Read-only trên dữ liệu KPI đã chốt; không thể phá vỡ tính bất biến `BL-KPI-001.1`. |
| **`HR Manager`** | Phase 2 Scope *(HR)* | Phê duyệt chốt kỳ KPI (`APPROVED`), phê duyệt `Adjustment_Request` tạo `Offset Record`, kích hoạt `Sync to HRM`. | Bắt buộc tuân thủ **Maker-Checker** (`requester_id != approver_id`); tự duyệt trả `HTTP 403 SELF_APPROVAL_PROHIBITED`. |
| **`HR Specialist`** | Phase 2 Scope *(HR)* | Chạy batch tính điểm KPI tháng (`S_task`), xem Scorecard toàn Workspace, tạo `Adjustment_Request` kèm lý do. | Không có quyền tự duyệt `Adjustment_Request` hoặc bấm chốt/đẩy dữ liệu sang HRM nếu chưa được `HR Manager` duyệt. |
| **`Resource Manager`** | Phase 2 Scope *(Resource)* | Xem Workload 2 tầng liên dự án (Cross-project) và danh sách cảnh báo `Bus Factor = 1` / `Skill Gap` để điều phối nhân sự. | Không xem được chi tiết bảng lương/`Hourly Rate` cá nhân hay cấu hình tài chính nếu không có quyền Tài chính. |
| **`Project Manager (PM)`** | Phase 1 | Quản lý dự án được gán: cấu hình `BAC`/`PV`, xem `EV`/`AC`/`SPI`/`CPI`/`EAC` tổng hợp, xử lý Overload, `Bus Factor`, và RAG mức `AMBER`/`RED` của dự án mình. | **PM `Hourly Rate` Boundary:** Đơn giá `Hourly Rate` và mức lương theo giờ của từng cá nhân bị **ẩn/che (masked)** với PM, chỉ mở nếu được cấp tường minh scope `FINANCE_RATE_VIEW`. |
| **`Team Member`** | Phase 1 | Chỉ xem Scorecard KPI (`S_task`) cá nhân và cảnh báo WIP/Skill trên Task của chính mình. | Trả về **`HTTP 403 Forbidden`** khi truy cập KPI người khác, `Hourly Rate`, `AC`/`EAC`, hoặc Executive RAG Heatmap. |
| **`Guest / Client`** | Phase 1 | Không có quyền truy cập nội bộ tầng kiểm soát quản trị. | Trả về **`HTTP 403 Forbidden`** trên **100%** endpoint và giao diện của Phase 2 Control & Analytics. |
