# Feature: Financial EVM (FR-FIN-001)

**Mô tả:** Phân hệ Quản lý Giá trị Thu được (**Earned Value Management — EVM**) đo lường hiệu quả tiến độ và chi phí tài chính của dự án theo thời gian thực dựa trên ngân sách kế hoạch (`BAC`, `PV`), giá trị hoàn thành từ Story Points Root Tasks (`EV`), và chi phí nhân sự thực tế (`AC`) tổng hợp từ Time Tracking của Phase 1 (`FR-PRJ-014`). Hệ thống cung cấp biểu đồ Burn Rate, cảnh báo vượt ngân sách (`CPI < 1.0`), và cơ chế phát hiện thiếu sót timesheet (`EC-01`) nhằm ngăn ngừa chỉ số `CPI` cao ảo.

**Priority:** P1 (High — Must-have)

**Traceability:**
- **BRD Objective:** `OBJ-03/OBJ-FINANCIAL` (*Strategic Governance — Financial EVM*, kế thừa [`OBJ-03`](../01-business-context/1-BRD.md))
- **Parent BRD Business Rule:** `BR-005` (*Metric Contracts must use locked, hardcoded formulas*)
- **Feature Business Rules & NFR:** `BL-FIN-001.1`, `BL-FIN-001.2`, `BL-FIN-001.3`, `BL-FIN-001.4`, `NFR-P2-PERF-01`, `NFR-P2-SEC-02`
- **User Stories:** `US-FIN-001`, `US-FIN-002`
- **Test Cases:** `TC-FIN-001.1a`, `TC-FIN-001.2a`, `TC-FIN-001.2b`, `TC-FIN-001.3a`, `TC-FIN-001.3b`, `TC-FIN-001.4a`

**Prerequisites & Liên kết Đặc tả:**
- **Phase 1 Core RBAC, Multi-tenancy & OCC:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md)
- **Phase 1 Task DoD, Sprint, Portfolio, Capacity & Time Tracking:** [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-010`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-010_portfolio_multi_project.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) · [`FR-PRJ-012`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) · [`FR-PRJ-014`](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-014_time_tracking.md)
- **Phase 2 Companion Specs:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`FR-ANA-001`](./FR-ANA-001_leadership_rag_heatmap.md) · [`01_SRS_PHASE2_CONTROL_ANALYTICS.md`](./01_SRS_PHASE2_CONTROL_ANALYTICS.md) · [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-FIN-001.1** | **Budget Baseline (`BAC`, `PV`) & Effective-Dated Hourly Rate Config:** Cho phép vai trò có thẩm quyền cấu hình Ngân sách tổng dự toán (`BAC`), đường kế hoạch giá trị theo thời gian (`PV` schedule), và đơn giá giờ công (`Hourly Rate`) gắn ngày hiệu lực (`effective_from`) của từng nhân sự trong Workspace. Thay đổi `Hourly Rate` chỉ áp dụng cho `Time_Log` có `logged_date >= effective_from`, bảo toàn toàn vẹn lịch sử chi phí; đồng thời khóa truy cập đơn giá thô theo RBAC bảo mật tài chính. | `project_id`, `bac`, `currency`, `pv_schedule[]`, `user_id`, `hourly_rate`, `effective_from`, `version` | Bản ghi cấu hình `Project_Budget_Config` & `Member_Hourly_Rate` (kiểm soát OCC `version`, phản hồi masked cho role không có quyền xem rate thô) | `BL-FIN-001.1`, `BL-FIN-001.4` | Must-have |
| **FR-FIN-001.2** | **Real-Time EVM Indices Calculation (`EV`, `AC`, `SPI`, `CPI`, `EAC`):** Tự động tính toán đồng bộ hoặc theo sự kiện (`Task_Done`, `Task_Reopened`, `Time_Log_Created/Updated`) các chỉ số `EV`, `AC`, `SPI`, `CPI`, `EAC` tại thời điểm đánh giá $t$. Chỉ tổng hợp Story Points trên Root Tasks (`parent_task_id IS NULL`), loại trừ Task bị Reopen (`completed_at = NULL`), và áp dụng đầy đủ cơ chế chống chia cho `0` (`PV = 0`, `AC = 0`, `CPI = 0`). | `project_id`, `as_of_date`, Root Tasks (`story_points`, `meta_category`, `completed_at`), `Time_Log` (`FR-PRJ-014`), `Member_Hourly_Rate` | Snapshot/Payload gồm `BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC`, `variance_flags`, `rate_warning_count` | `BL-FIN-001.1`, `BL-FIN-001.2` | Must-have |
| **FR-FIN-001.3** | **EVM Burn Rate Chart & Red `CPI < 1.0` Visualization:** Hiển thị tab **"Financial EVM"** với các KPI cards (`BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC`) và biểu đồ đường **Burn Rate** theo trục thời gian (Baseline `PV`, Earned Value `EV`, Actual Cost `AC`). Khi `CPI < 1.0` (chi phí thực tế vượt giá trị thu được), hiển thị badge chỉ số `CPI` màu **Đỏ** kèm trạng thái `OVER_BUDGET` và đường `AC` cắt lên trên đường `EV`/`PV`; khi `SPI < 1.0`, hiển thị cảnh báo `BEHIND_SCHEDULE`. | `GET /api/v2/projects/{project_id}/evm/dashboard?from=...&to=...` | Time-series Burn Rate (`pv`, `ev`, `ac` theo ngày/tuần), trạng thái màu của `CPI`/`SPI` (`p95 <= 300ms` theo `NFR-P2-PERF-01`) | `BL-FIN-001.2`, `NFR-P2-PERF-01` | Must-have |
| **FR-FIN-001.4** | **Edge Case `EC-01` Timesheet Compliance Warning:** Đối chiếu tổng giờ đã log (`Logged hours` từ `FR-PRJ-014`) với giờ kỳ vọng (`Expected hours` dẫn xuất từ `Member_Capacity` trừ `Member_Leave` đã `APPROVED` thuộc `FR-PRJ-011` trên các ngày làm việc Thứ 2–Thứ 6). Khi `Logged hours < 80% Expected hours của Sprint`, kích hoạt **Cảnh báo màu Vàng (Amber/Yellow Warning)** trên Dashboard EVM để cảnh báo nguy cơ `AC` thấp giả tạo (`CPI` cao ảo) và gợi ý danh sách nhân sự thiếu timesheet. | `project_id`, `sprint_id` (hoặc kỳ đánh giá), `Time_Log` (`FR-PRJ-014`), `Member_Capacity` & `Member_Leave` (`FR-PRJ-011`) | Cờ `timesheet_compliance_warning = true`, mức `AMBER_WARNING`, tỷ lệ `logged_ratio_pct`, và cảnh báo `EC-01` | `BL-FIN-001.3` | Must-have |

---

## 2. Business Rules & Formulas

### 2.1 Công thức EVM Cốt lõi (Locked Metric Contracts)

Mọi tính toán EVM trong Phase 2 phải tuân thủ chính xác tuyệt đối các công thức và quy ước dưới đây:

1. **Budget at Completion ($\text{BAC}$):**
   - Tổng ngân sách dự toán được phê duyệt cho toàn bộ phạm vi dự án ($\text{BAC} > 0$).

2. **Planned Value ($\text{PV}$):**
   - Giá trị kế hoạch lũy kế tính đến thời điểm đánh giá $t$ dựa trên đường Baseline ngân sách theo thời gian (hoặc phân bổ tuyến tính/theo Sprint milestone từ `pv_schedule` khi chưa cấu hình đường cong S-curve chi tiết):
   $$\text{PV}(t) = \text{Cumulative Planned Budget from } t_{\text{start}} \text{ to } \min(t,\; t_{\text{end}})$$

3. **Earned Value ($\text{EV}$):**
   - Giá trị thực tế đạt được dựa trên phần trăm Story Points của các **Root Task** (`parent_task_id IS NULL`) đã đạt trạng thái `DONE` (thỏa cổng DoD của `FR-PRJ-008` và có `completed_at != NULL`):
   $$\text{EV} = \left(\frac{\sum_{i \in \text{Done Root Tasks}} \text{story\_points}_i}{\sum_{j \in \text{Planned Root Tasks}} \text{story\_points}_j}\right) \times \text{BAC} = (\%\text{ Story Points đã Done}) \times \text{BAC}$$
   - **Quy tắc chống đếm trùng & Reopen:** Subtask (`parent_task_id IS NOT NULL`) **không** được cộng vào tử số hay mẫu số của $\text{EV}$. Nếu một Root Task từng `DONE` bị mở lại (`Reopen`), trường `completed_at` bị reset về `NULL` (theo `FR-PRJ-012`) và $\text{EV}$ tự động loại trừ Story Points của Task đó trong lần tính kế tiếp.

4. **Actual Cost ($\text{AC}$):**
   - Tổng chi phí nhân công thực tế phát sinh từ các bản ghi `Time_Log` (`FR-PRJ-014`) của dự án, nhân với đơn giá giờ công (`Hourly Rate`) có hiệu lực tại ngày công `logged_date`:
   $$\text{AC} = \sum_{k \in \text{Project Time\_Logs}} \left(\text{HourlyRate}(u_k,\; \text{logged\_date}_k) \times \frac{\text{duration\_minutes}_k}{60.0}\right)$$
   - Trong đó $\text{HourlyRate}(u_k,\; d)$ là bản ghi `Member_Hourly_Rate` của nhân sự $u_k$ (theo `workspace_id`, ưu tiên rate override theo `project_id` nếu có, nếu không dùng rate mặc định toàn Workspace) thỏa `effective_from <= d` với `effective_from` lớn nhất. Thay đổi `Hourly Rate` **không hồi tố** lên các log có `logged_date < effective_from`.

5. **Schedule Performance Index ($\text{SPI}$):**
   $$\text{SPI} = \begin{cases} \text{N/A (null)}, & \text{nếu } \text{PV} = 0 \\ \dfrac{\text{EV}}{\text{PV}}, & \text{nếu } \text{PV} > 0 \end{cases}$$
   - $\text{SPI} < 1.0$: **Trễ tiến độ (Behind Schedule)**; $\text{SPI} \ge 1.0$: Đúng hoặc vượt tiến độ.

6. **Cost Performance Index ($\text{CPI}$):**
   $$\text{CPI} = \begin{cases} \text{N/A (null)}, & \text{nếu } \text{AC} = 0 \\ \dfrac{\text{EV}}{\text{AC}}, & \text{nếu } \text{AC} > 0 \end{cases}$$
   - $\text{CPI} < 1.0$: **Vượt ngân sách (Over Budget — hiển thị màu Đỏ)**; $\text{CPI} \ge 1.0$: Trong hoặc tiết kiệm ngân sách.

7. **Estimate at Completion ($\text{EAC}$):**
   $$\text{EAC} = \begin{cases} \text{N/A (null)}, & \text{nếu } \text{CPI} = \text{N/A} \text{ hoặc } \text{CPI} = 0 \\ \dfrac{\text{BAC}}{\text{CPI}}, & \text{nếu } \text{CPI} > 0 \end{cases}$$
   - **Quy tắc độ chính xác (Precision Rule):** Hệ thống tính $\text{EAC} = \dfrac{\text{BAC}}{\text{CPI}}$ từ giá trị $\text{CPI} = \dfrac{\text{EV}}{\text{AC}}$ **chưa làm tròn (unrounded precision)** trước khi làm tròn tiền tệ `Decimal(18,2)`; trường `spi` và `cpi` được lưu chuẩn `Decimal(8,4)` (`4` chữ số thập phân) để tránh sai số làm tròn khi hiển thị (VD: `EV = 45,000`, `AC = 54,000` $\Rightarrow$ `CPI = 0.8333`, `EAC = 100,000 / (45,000 / 54,000) = 120,000.00`).

8. **Ngưỡng Cảnh báo Thiếu Timesheet (`EC-01`):**
   - Với Sprint đang `ACTIVE` (hoặc cửa sổ đánh giá `[sprint_start, min(t, sprint_end)]`):
     $$\text{Expected Hours}(t) = \sum_{m \in \text{Sprint Members}} \sum_{d \in \text{Mon–Fri} \cap [\text{start}, \min(t,\text{end})]} \text{daily\_capacity\_hours}_m \times \left(1 - \text{LeaveFactor}_{m,d}\right)$$
     trong đó `daily_capacity_hours` (mặc định `8.0h/ngày`) và `Member_Leave` (`APPROVED`: `FULL_DAY` $\Rightarrow \text{LeaveFactor} = 1.0$, `HALF_DAY` $\Rightarrow \text{LeaveFactor} = 0.5$, không nghỉ $\Rightarrow 0.0$) lấy từ Phase 1 (`FR-PRJ-011`).
     $$\text{Logged Ratio (\%)} = \begin{cases} 100\%, & \text{nếu } \text{Expected Hours}(t) = 0 \\ \left(\dfrac{\text{Logged Hours}(t)}{\text{Expected Hours}(t)}\right) \times 100\%, & \text{nếu } \text{Expected Hours}(t) > 0 \end{cases}$$
   - Nếu $\text{Logged Hours}(t) < 0.80 \times \text{Expected Hours}(t)$ (tức `Logged Ratio < 80%`) $\rightarrow$ Kích hoạt **Cảnh báo màu Vàng (Yellow/Amber Warning)**.

### 2.2 Bảng Quy tắc Nghiệp vụ (Business Rules)

| BR ID | Rule Name & Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-FIN-001.1** | **EVM Scope, Effective-Dated Rate & Zero-Division Integrity:** (a) Chỉ tính `EV` trên Root Tasks (`parent_task_id IS NULL`) có trạng thái `DONE` và `completed_at != NULL`; Task bị Reopen (`completed_at = NULL`) bị loại khỏi `EV`. (b) `Hourly Rate` áp dụng theo ngày hiệu lực (`effective_from <= time_log.logged_date`), không hồi tố lên log cũ. (c) Áp dụng bảo vệ chia cho `0`: `PV = 0 -> SPI = N/A`, `AC = 0 -> CPI = N/A, EAC = N/A`, `CPI = 0 -> EAC = N/A`, `Planned SP = 0 -> EV = 0`. | `FR-FIN-001.1`, `FR-FIN-001.2` | `BR-005` |
| **BL-FIN-001.2** | **Real-Time EVM Calculation & Over-Budget Highlight:** Mọi chỉ số `EV`, `AC`, `SPI`, `CPI`, `EAC` phải sử dụng công thức Metric Contract cố định (không cho phép project team tùy biến công thức). Khi `CPI < 1.0`, Dashboard EVM phải hiển thị chỉ số `CPI` màu **Đỏ** (`OVER_BUDGET`) và biểu đồ Burn Rate thể hiện rõ khoảng chênh lệch giữa `AC` và `EV`/`PV`. | `FR-FIN-001.2`, `FR-FIN-001.3` | `BR-005` |
| **BL-FIN-001.3** | **Edge Case `EC-01` Timesheet Completeness Guard:** Khi `Logged hours < 80% Expected hours` của Sprint (với `Expected hours` dẫn xuất từ `Member_Capacity - approved Member_Leave` của Phase 1 `FR-PRJ-011` trên các ngày Thứ 2–Thứ 6), hệ thống phải bật **Cảnh báo màu Vàng (Amber/Yellow Warning)** thông báo `CPI` hiện tại có thể cao ảo do nhân sự chưa log đủ timesheet. | `FR-FIN-001.4` | `BR-005` |
| **BL-FIN-001.4** | **Financial Confidentiality & Hourly Rate RBAC:** Đơn giá giờ công cá nhân (`Hourly Rate`) là dữ liệu nhạy cảm về lương/chi phí nhân sự; chỉ `Workspace Admin`, `Portfolio Manager / CEO`, và `Finance` (hoặc người được cấp scope `FINANCE_RATE_VIEW`) được phép xem/cấu hình đơn giá thô theo từng cá nhân. `Project Manager (PM)` xem được tổng hợp `BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC` của dự án được giao nhưng đơn giá cá nhân phải bị che (`masked = null`). `Team Member` và `Guest / Client` bị chặn hoàn toàn (`HTTP 403`). | `FR-FIN-001.1` | `BR-005` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Scenario / Condition | System Behavior & Handling | Expected Output / HTTP Status |
|---|---|---|---|
| **EC-FIN-01 (`EC-01`)** | **Thiếu Timesheet làm `CPI` cao ảo:** Nhân sự quên log giờ làm (`Logged hours < 80% Expected hours` của Sprint tính đến thời điểm $t$, với `Expected hours` = tổng `daily_capacity_hours` trừ `Member_Leave` đã `APPROVED` trên Thứ 2–Thứ 6). | Kích hoạt **Cảnh báo màu Vàng (Yellow/Amber Warning)** ngay trên header Dashboard EVM & cạnh chỉ số `CPI`, đính kèm cảnh báo: `"Cảnh báo EC-01: Logged hours đạt X% (< 80% Expected hours). CPI có thể cao ảo do thiếu timesheet."` Vẫn tính và trả về `AC`/`CPI` từ dữ liệu thực có, không tự ý bịa chi phí. | `HTTP 200`, `ec01_warning.triggered = true`, `severity = "AMBER_WARNING"`, `logged_ratio_pct < 80.0` |
| **EC-FIN-02** | **Biên chính xác của `EC-01` (BVA 80.0% vs 79.9%):** Sprint có `Expected hours = 100.0h`. | Tại `Logged hours = 80.0h` (`80.0%` — không thỏa `< 80%`): **Không** kích hoạt cảnh báo `EC-01`. Tại `Logged hours = 79.9h` (`79.9% < 80%`): **Kích hoạt** cảnh báo Vàng `EC-01`. | `80.0% -> triggered = false`; `79.9% -> triggered = true` |
| **EC-FIN-03** | **Dự án mới khởi tạo, chưa đến mốc kế hoạch (`PV = 0`):** Ngày đánh giá trước `pv_schedule` hoặc đầu Sprint ngày 0 (`PV = 0`). | Chặn phép chia cho `0`: không ném `500` hoặc `Infinity`/`NaN`. Đặt `SPI = null` (hiển thị `"N/A"` kèm tag `INSUFFICIENT_DATA` cho tiến độ). | `HTTP 200`, `spi: null`, `spi_display: "N/A"` |
| **EC-FIN-04** | **Chưa có Time Log (`AC = 0`):** Dự án chưa ghi nhận bất kỳ `Time_Log` nào (`AC = 0`). | Chặn phép chia cho `0`: đặt `CPI = null` (`"N/A"`) và `EAC = null` (`"N/A"`). Không gắn nhãn vượt ngân sách hay tiết kiệm ngân sách giả tạo. | `HTTP 200`, `ac: 0`, `cpi: null`, `eac: null` |
| **EC-FIN-05** | **Chưa có Root Task nào `DONE` (`EV = 0`, dẫn tới `CPI = 0` khi `AC > 0`):** Team đã log giờ (`AC > 0`) nhưng chưa hoàn thành Root Task nào (`EV = 0`). | `CPI = 0 / AC = 0.0`. Khi tính `EAC = BAC / CPI`, phát hiện `CPI = 0` $\rightarrow$ chặn chia cho `0`, đặt `EAC = null` (`"N/A"` — chưa đủ cơ sở dự báo hoàn thành), `CPI = 0.0` hiển thị **Đỏ** (`OVER_BUDGET`). | `HTTP 200`, `ev: 0`, `cpi: 0.0`, `eac: null` (`"N/A"`) |
| **EC-FIN-06** | **Tổng Story Points kế hoạch = 0 (`Planned SP = 0`):** Dự án Kanban thuần hoặc mới lập chưa gắn `story_points` cho bất kỳ Root Task nào. | Tránh chia `0 / 0`: quy ước `% Story Points đã Done = 0%`, do đó `EV = 0`, gắn cờ `NO_PLANNED_STORY_POINTS`. | `HTTP 200`, `ev: 0`, `warning_code: "NO_PLANNED_STORY_POINTS"` |
| **EC-FIN-07** | **Nhân sự có `Time_Log` nhưng chưa cấu hình `Hourly Rate`:** Tồn tại `user_id` trong `Time_Log` không có bản ghi `Member_Hourly_Rate` thỏa `effective_from <= logged_date`. | **Không** âm thầm tính thành `$0` gây sai lệch `AC`/`CPI` thầm lặng: bỏ qua phần chi phí chưa định giá trong tổng tạm thời nhưng bắt buộc phát cờ cảnh báo `RATE_NOT_CONFIGURED` kèm danh sách `affected_user_ids` (chỉ hiển thị chi tiết user cho role được phép; PM thấy số lượng nhân sự thiếu rate) và gắn trạng thái `AC_INCOMPLETE`. | `HTTP 200`, `warnings: [{ code: "RATE_NOT_CONFIGURED", missing_rate_user_count: N }]` |
| **EC-FIN-08** | **Thay đổi `Hourly Rate` giữa dự án (Effective-Dated Non-Retroactivity):** Admin tăng `Hourly Rate` của Dev A từ `$40/h` (effective `2026-09-01`) lên `$50/h` (effective `2026-10-01`). | Các `Time_Log` của Dev A có `logged_date` trong tháng 9/2026 **vẫn tính theo `$40/h`**; chỉ các `Time_Log` có `logged_date >= 2026-10-01` mới tính `$50/h`. Cấm cập nhật ghi đè `effective_from` của bản ghi rate cũ đã khóa kỳ; chỉ thêm bản ghi mới theo effective date. | Lịch sử `AC` tháng 9 không biến động hồi tố |
| **EC-FIN-09** | **Root-Task-Only & Reopened `Done` Task:** (a) Root Task `8 SP` có 2 Subtasks (`3 SP`, `5 SP`); (b) Root Task `5 SP` từng `DONE` nhưng QA/PM **Reopen** về `IN_PROGRESS`. | (a) Chỉ tính `8 SP` của Root Task (`parent_task_id IS NULL`), bỏ qua Subtasks để tránh đếm trùng thành `16 SP`. (b) Khi Task bị Reopen, `completed_at` reset về `NULL` (`FR-PRJ-012`), hệ thống tự động trừ `5 SP` khỏi tử số `EV` ngay trong lần tính tiếp theo. | `EV` phản ánh chính xác tiến độ Root Task thực sự đang `DONE` |
| **EC-FIN-10** | **Truy cập trái phép dữ liệu Tài chính / `Hourly Rate`:** `Team Member` hoặc `Guest` gọi API EVM; hoặc `PM` không có `FINANCE_RATE_VIEW` gọi endpoint cấu hình/đọc `Hourly Rate` cá nhân. | API chặn ngay ở tầng Authorization Middleware (`FR-PRJ-000`), trả `HTTP 403 Forbidden`, ghi Audit Log cảnh báo truy cập trái phép. | `HTTP 403 Forbidden (ACCESS_DENIED)` |

---

## 4. Data Contract & Data Structure

### 4.1 Database Entities

#### Entity 1: `Project_Budget_Config`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `budget_config_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` (Multi-tenant isolation per `FR-PRJ-000`) |
| `project_id` | UUID | Yes | Foreign Key $\rightarrow$ `Project`, Unique (`workspace_id`, `project_id`) |
| `bac_amount` | Decimal(18,2) | Yes | Ngân sách tổng dự toán ($\text{BAC} > 0$) |
| `currency` | Char(3) | Yes | ISO 4217 (VD: `USD`, `VND`), mặc định `USD` |
| `pv_mode` | Enum | Yes | `LINEAR_TIME`, `SPRINT_MILESTONE`, `CUSTOM_CURVE` |
| `pv_schedule` | JSONB | No | Mảng mốc kế hoạch `[{date, cumulative_pv}]` khi dùng `CUSTOM_CURVE` / `SPRINT_MILESTONE` |
| `baseline_start_date` | Date | Yes | Ngày bắt đầu đường kế hoạch `PV` |
| `baseline_end_date` | Date | Yes | Ngày kết thúc đường kế hoạch `PV` (`>= baseline_start_date`) |
| `updated_by` | UUID | Yes | Foreign Key $\rightarrow$ `User` |
| `updated_at` | Timestamp | Yes | UTC timestamp |
| `version` | Integer | Yes | OCC Version (`>= 1`, bắt buộc gửi khi `PUT`/`PATCH`, trả `HTTP 412` nếu xung đột) |

#### Entity 2: `Member_Hourly_Rate`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `rate_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` |
| `project_id` | UUID | No | Foreign Key $\rightarrow$ `Project` (`NULL` = Rate chuẩn toàn Workspace; non-null = Override theo Project) |
| `user_id` | UUID | Yes | Foreign Key $\rightarrow$ `User` |
| `hourly_rate` | Decimal(14,2) | Yes | Đơn giá giờ công (`> 0`), mã hóa at-rest trong DB |
| `currency` | Char(3) | Yes | ISO 4217 khớp với `Project_Budget_Config.currency` |
| `effective_from` | Date | Yes | Ngày bắt đầu hiệu lực (Non-retroactive); Unique (`workspace_id`, `project_id`, `user_id`, `effective_from`) |
| `created_by` | UUID | Yes | Foreign Key $\rightarrow$ `User` |
| `created_at` | Timestamp | Yes | UTC timestamp (Append-only theo `effective_from` mới, không sửa đè lịch sử) |
| `version` | Integer | Yes | OCC Version (`>= 1`) |

#### Entity 3: `EVM_Snapshot` (Read-Model / Audit Time-Series)
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `evm_snapshot_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` |
| `project_id` | UUID | Yes | Foreign Key $\rightarrow$ `Project` |
| `sprint_id` | UUID | No | Foreign Key $\rightarrow$ `Sprint` (Nullable cho dự án Kanban) |
| `snapshot_date` | Date | Yes | Ngày chốt số liệu (`Unique(project_id, snapshot_date)`) |
| `bac` | Decimal(18,2) | Yes | Ngân sách `BAC` tại ngày snapshot |
| `pv` | Decimal(18,2) | Yes | Planned Value tại `snapshot_date` |
| `ev` | Decimal(18,2) | Yes | Earned Value từ Root Tasks `DONE` |
| `ac` | Decimal(18,2) | Yes | Actual Cost từ `Time_Log` (`FR-PRJ-014`) $\times$ effective `Hourly Rate` |
| `spi` | Decimal(8,4) | No | `EV / PV` (`NULL` nếu `PV = 0`) |
| `cpi` | Decimal(8,4) | No | `EV / AC` (`NULL` nếu `AC = 0`) |
| `eac` | Decimal(18,2) | No | `BAC / CPI` (`NULL` nếu `CPI = NULL` hoặc `CPI = 0`) |
| `logged_hours` | Decimal(10,2) | Yes | Tổng giờ thực tế đã log trong Sprint/kỳ |
| `expected_hours` | Decimal(10,2) | Yes | Tổng giờ kỳ vọng (`FR-PRJ-011` `Member_Capacity - Member_Leave`) |
| `ec01_warning_triggered` | Boolean | Yes | `true` nếu `expected_hours > 0` và `logged_hours < 0.80 * expected_hours` |
| `rate_warning_count` | Integer | Yes | Số lượng nhân sự có `Time_Log` bị thiếu `Hourly Rate` (`>= 0`) |
| `computed_at` | Timestamp | Yes | UTC timestamp |

### 4.2 API & Payload Contracts

#### Contract 1: `GET /api/v2/projects/{project_id}/evm/dashboard?sprint_id={uuid}&as_of_date={YYYY-MM-DD}`
Response Payload (`HTTP 200 OK`):
```json
{
  "workspace_id": "ws-001",
  "project_id": "prj-alpha-01",
  "as_of_date": "2026-09-20",
  "currency": "USD",
  "scope": {
    "root_tasks_only": true,
    "planned_story_points": 100,
    "done_story_points": 45
  },
  "indices": {
    "bac": 100000.00,
    "pv": 50000.00,
    "ev": 45000.00,
    "ac": 54000.00,
    "spi": 0.9000,
    "cpi": 0.8333,
    "eac": 120000.00,
    "schedule_status": "BEHIND_SCHEDULE",
    "cost_status": "OVER_BUDGET",
    "cpi_badge_color": "RED"
  },
  "warnings": {
    "ec01_timesheet_compliance": {
      "triggered": true,
      "severity": "AMBER_WARNING",
      "logged_hours": 150.0,
      "expected_hours": 200.0,
      "logged_ratio_pct": 75.0,
      "threshold_pct": 80.0,
      "message": "Cảnh báo EC-01: Logged hours đạt 75.0% (< 80% Expected hours của Sprint). CPI có thể cao ảo do thiếu timesheet."
    },
    "rate_not_configured": {
      "triggered": false,
      "affected_user_count": 0
    }
  },
  "burn_rate_series": [
    { "date": "2026-09-07", "pv": 16666.67, "ev": 15000.00, "ac": 17500.00 },
    { "date": "2026-09-14", "pv": 33333.33, "ev": 30000.00, "ac": 36000.00 },
    { "date": "2026-09-20", "pv": 50000.00, "ev": 45000.00, "ac": 54000.00 }
  ]
}
```

#### Contract 2: `PUT /api/v2/projects/{project_id}/evm/budget-config` (Cấu hình `BAC` & `PV`)
Request Payload:
```json
{
  "bac_amount": 100000.00,
  "currency": "USD",
  "pv_mode": "LINEAR_TIME",
  "baseline_start_date": "2026-09-01",
  "baseline_end_date": "2026-10-31",
  "version": 1
}
```

#### Contract 3: `POST /api/v2/workspaces/{workspace_id}/finance/hourly-rates` (Effective-Dated Rate — Restricted)
Request Payload:
```json
{
  "user_id": "usr-dev-01",
  "project_id": null,
  "hourly_rate": 50.00,
  "currency": "USD",
  "effective_from": "2026-10-01"
}
```
> **Lưu ý Masking (`BL-FIN-001.4`):** Khi `PM` (không có quyền `FINANCE_RATE_VIEW`) xem chi tiết bảng đóng góp chi phí theo nhân sự trên `GET /api/v2/projects/{project_id}/evm/cost-breakdown`, API **chỉ** trả về `{ "user_id": "...", "logged_hours": 40.0 }` hoặc tổng `ac` cấp Project, tuyệt đối trả `"hourly_rate": null` và `"individual_cost": null` (masked).

---

## 5. RBAC & Permissions Matrix

Kế thừa phân quyền chuẩn Phase 1 (`FR-PRJ-000`: `Workspace Admin`, `Project Manager (PM)`, `Team Member`, `Guest / Client`) và căn chỉnh với các vai trò nghiệp vụ Phase 2 (`Portfolio Manager / CEO`, `Finance`, `HR Manager`, `HR Specialist`, `Resource Manager`):

| Thao Tác / Quyền Truy Cập (`FR-FIN-001`) | Workspace Admin | Portfolio Manager / CEO | Finance *(Scope)* | Project Manager (PM) *(Assigned)* | HR Manager / HR Specialist | Resource Manager | Team Member | Guest / Client |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Cấu hình `BAC` & `PV` Baseline của Project | ✅ | ❌ *(Read-only)* | ✅ | ✅ *(Project được giao)* | ❌ | ❌ | ❌ | ❌ |
| Tạo / Cập nhật `Member_Hourly_Rate` (Effective-dated) | ✅ | ❌ *(Read-only)* | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Xem `Hourly Rate` cá nhân thô (`raw per-person rate`) | ✅ | ✅ | ✅ | ❌ *(Masked — trừ khi có `FINANCE_RATE_VIEW`)* | ❌ | ❌ | ❌ (`403`) | ❌ (`403`) |
| Xem EVM Dashboard (`BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC`) & Burn Rate | ✅ *(All)* | ✅ *(All)* | ✅ *(All)* | ✅ *(Project được giao, aggregate `AC`/`EAC`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Xem cảnh báo `EC-01` (Timesheet < 80% Expected hours) | ✅ *(All)* | ✅ *(All)* | ✅ *(All)* | ✅ *(Project được giao)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Xuất báo cáo chi phí chi tiết theo từng nhân sự | ✅ | ✅ | ✅ | ❌ *(Chỉ tổng hợp Project trừ `FINANCE_RATE_VIEW`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |

> **Ràng buộc Multi-Tenant & Bảo mật (`NFR-P2-SEC-02`):** Mọi truy vấn API EVM bắt buộc lọc theo `workspace_id` từ JWT Session. Mọi nỗ lực truy cập API `FR-FIN-001` của `Team Member`, `Guest / Client`, hoặc `PM` truy vấn Project không tham gia đều bị chặn với `HTTP 403 Forbidden`.

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1 Sequence Diagram: Tính toán EVM Real-Time, Bảo vệ Chia 0 & Cảnh báo `EC-01`

```mermaid
sequenceDiagram
    autonumber
    actor User as "Portfolio Manager / CEO / PM"
    participant Client as "Web Client"
    participant API as "EVM Service API"
    participant Auth as "RBAC & Tenant Guard"
    participant ProjDB as "Core DB (Tasks / TimeLogs / Capacity)"
    participant FinDB as "Finance DB (Budget / Rates / Snapshots)"

    User->>Client: "Mở tab Financial EVM của Project"
    Client->>API: "GET /api/v2/projects/{id}/evm/dashboard"
    API->>Auth: "Kiểm tra workspace_id & RBAC Role"

    alt "User là Team Member, Guest, hoặc ngoài Project"
        Auth-->>API: "403 Forbidden (ACCESS_DENIED)"
        API-->>Client: "HTTP 403 Forbidden"
        Client-->>User: "Hiển thị thông báo không có quyền xem dữ liệu tài chính"
    else "Có quyền xem EVM"
        Auth-->>API: "Authorized (mask_individual_rate = PM without FINANCE_RATE_VIEW)"
        API->>FinDB: "Lấy Project_Budget_Config (BAC, PV schedule)"
        API->>ProjDB: "Lấy Root Tasks (parent_task_id IS NULL), Time_Logs (FR-PRJ-014)"
        API->>ProjDB: "Lấy Member_Capacity & Approved Member_Leave (FR-PRJ-011)"
        API->>FinDB: "Lấy Member_Hourly_Rate hiệu lực (effective_from <= logged_date)"

        Note over API: "Tính EV = (% Root Task Done SP) * BAC; loại trừ Task Reopen (completed_at = NULL)"
        Note over API: "Tính AC = sum(Effective Hourly Rate * Logged Hours)"

        alt "Tồn tại Time_Log thiếu Hourly Rate"
            API->>API: "Gắn cờ RATE_NOT_CONFIGURED (không tính ẩn $0)"
        end

        alt "PV == 0 hoặc AC == 0 hoặc CPI == 0"
            API->>API: "Zero-Division Guard: đặt SPI/CPI/EAC tương ứng = N/A (null)"
        else "PV > 0 và AC > 0"
            API->>API: "Tính SPI = EV/PV, CPI = EV/AC, EAC = BAC/CPI"
        end

        API->>API: "Tính Expected Hours (Mon-Fri: Capacity - Approved Leave)"

        alt "Logged Hours < 80% Expected Hours (EC-01)"
            API->>API: "Kích hoạt EC-01: Yellow/Amber Warning (nguy cơ CPI cao ảo)"
        else "Logged Hours >= 80% Expected Hours"
            API->>API: "EC-01 = false (Timesheet hợp lệ)"
        end

        API->>FinDB: "Lưu/Cập nhật EVM_Snapshot"
        API-->>Client: "HTTP 200 OK (EVM Indices + Burn Rate + Warnings, masked rates nếu là PM)"
        Client-->>User: "Render biểu đồ Burn Rate, CPI Đỏ nếu < 1.0, và Banner Vàng EC-01 nếu có"
    end
```

### 6.2 Entity Relationship Diagram (ERD): Mô hình Dữ liệu Financial EVM

```mermaid
erDiagram
    WORKSPACE ||--o{ PROJECT_BUDGET_CONFIG : "scopes"
    PROJECT ||--|| PROJECT_BUDGET_CONFIG : "has_budget"
    WORKSPACE ||--o{ MEMBER_HOURLY_RATE : "scopes"
    USER ||--o{ MEMBER_HOURLY_RATE : "has_effective_rates"
    PROJECT ||--o{ EVM_SNAPSHOT : "tracks_evm"
    PROJECT ||--o{ TASK : "contains"
    TASK ||--o{ TIME_LOG : "records_hours"
    USER ||--o{ TIME_LOG : "logs_work"

    PROJECT_BUDGET_CONFIG {
        uuid budget_config_id PK
        uuid workspace_id FK
        uuid project_id FK
        decimal bac_amount
        char currency
        enum pv_mode
        integer version
    }

    MEMBER_HOURLY_RATE {
        uuid rate_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid user_id FK
        decimal hourly_rate
        date effective_from
        integer version
    }

    EVM_SNAPSHOT {
        uuid evm_snapshot_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid sprint_id FK
        date snapshot_date
        decimal bac
        decimal pv
        decimal ev
        decimal ac
        decimal spi
        decimal cpi
        decimal eac
        decimal logged_hours
        decimal expected_hours
        boolean ec01_warning_triggered
    }

    TASK {
        uuid task_id PK
        uuid project_id FK
        uuid parent_task_id FK
        integer story_points
        timestamp completed_at
    }

    TIME_LOG {
        uuid log_id PK
        uuid task_id FK
        uuid user_id FK
        integer duration_minutes
        date logged_date
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### US-FIN-001: Earned Value Management (EVM) Dashboard & RBAC Protection
**Là** Portfolio Manager / CEO (hoặc Project Manager được phân công),
**Tôi muốn** xem biểu đồ Burn Rate và các chỉ số tài chính `BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC` của dự án theo thời gian thực,
**Để** biết dự án đang chi tiêu đúng kế hoạch hay bị thâm hụt ngân sách (`CPI < 1.0`) và dự báo tổng chi phí cuối kỳ (`EAC`), đồng thời bảo mật đơn giá lương cá nhân.

**Acceptance Criteria (Gherkin):**
```gherkin
# Happy Path — Burn Rate & Red CPI < 1.0 Visualization (TC-FIN-001.2a, TC-FIN-001.2b)
Scenario: Hiển thị CPI màu đỏ và biểu đồ Burn Rate khi chi phí thực tế vượt giá trị thu được
  Given dự án "OmniMer Core" có BAC = 100,000 USD, PV tại ngày hiện tại = 50,000 USD
  And tổng Story Points kế hoạch của các Root Tasks là 100 SP, trong đó 45 SP (Root Tasks) đã đạt Done (EV = 45,000 USD)
  And tổng chi phí từ Time_Log nhân với Hourly Rate hiệu lực đạt AC = 54,000 USD
  When Portfolio Manager / CEO mở tab "Financial EVM" của dự án
  Then hệ thống hiển thị EV = 45,000 USD, AC = 54,000 USD, SPI = 0.9000 (Behind Schedule)
  And chỉ số CPI = 0.8333 (< 1.0) hiển thị màu Đỏ với trạng thái "OVER_BUDGET"
  And chỉ số EAC hiển thị 120,000.00 USD (tính từ BAC / CPI chưa làm tròn: 100,000 / (45,000 / 54,000))
  And biểu đồ đường Burn Rate vẽ đường AC vượt lên trên đường EV và đường kế hoạch PV

# Root-Task-Only, Reopen Exclusion & Effective-Dated Hourly Rate (TC-FIN-001.1a, TC-FIN-001.2a)
Scenario: Không đếm trùng Subtasks, tự trừ EV khi Task Done bị Reopen và giữ nguyên AC cũ khi đổi Hourly Rate
  Given Root Task T1 (10 SP) có 2 Subtasks (4 SP, 6 SP) và đã Done, cùng với Time_Log của Dev A trong tháng 9/2026 tính theo Hourly Rate 40 USD/h (effective_from = 2026-09-01)
  When Admin thêm bản ghi Hourly Rate mới cho Dev A là 50 USD/h với effective_from = 2026-10-01
  And QA thực hiện Reopen Task T1 (completed_at reset thành NULL)
  Then tổng AC của các Time_Log trong tháng 9/2026 vẫn tính đúng theo đơn giá 40 USD/h (không bị hồi tố lên 50 USD/h)
  And giá trị EV tự động loại trừ 10 SP của T1 và không bao giờ đếm trùng 10 SP của 2 Subtasks

# Zero-Division Guards (TC-FIN-001.3b)
Scenario: Dự án mới khởi tạo hoặc chưa có Time_Log không gây lỗi chia cho 0
  Given dự án mới có BAC = 50,000 USD nhưng PV = 0 và AC = 0
  When PM mở tab "Financial EVM"
  Then hệ thống trả về HTTP 200 mà không lỗi toán học
  And hiển thị SPI = "N/A", CPI = "N/A", EAC = "N/A"

# RBAC Confidentiality Boundary (TC-FIN-001.4a)
Scenario: Phân quyền xem Hourly Rate giữa PM, Team Member và Portfolio Manager
  Given hệ thống đang lưu Hourly Rate cá nhân của các thành viên trong Workspace
  When Project Manager (không có quyền FINANCE_RATE_VIEW) xem EVM Dashboard của dự án được giao
  Then PM xem được các chỉ số tổng hợp BAC, PV, EV, AC, SPI, CPI, EAC của dự án
  And toàn bộ trường hourly_rate cá nhân trả về null (masked)
  When Team Member hoặc Guest gọi API GET /api/v2/projects/{id}/evm/dashboard hoặc API Hourly Rate
  Then hệ thống từ chối và trả về HTTP 403 Forbidden
```

---

### US-FIN-002: Cảnh báo Thiếu Timesheet (`EC-01`) Tránh `CPI` Cao Ảo
**Là** Project Manager / Portfolio Manager,
**Tôi muốn** hệ thống tự động cảnh báo màu Vàng khi tổng giờ nhân sự đã log trong Sprint thấp hơn `80%` tổng giờ kỳ vọng,
**Để** phát hiện sớm tình trạng quên log timesheet khiến `AC` thấp giả tạo và làm sai lệch chỉ số `CPI` (`CPI` cao ảo).

**Acceptance Criteria (Gherkin):**
```gherkin
# EC-01 Triggered (TC-FIN-001.3a)
Scenario: Kích hoạt cảnh báo màu Vàng EC-01 khi Logged hours < 80% Expected hours
  Given Sprint hiện tại có 5 nhân sự, mỗi người có daily_capacity_hours = 8.0h/ngày từ FR-PRJ-011
  And trong 5 ngày làm việc (Thứ 2 đến Thứ 6), 1 nhân sự có 1 ngày FULL_DAY Member_Leave đã APPROVED (Expected hours = 5 * 5 * 8 - 8 = 192.0h)
  And tổng Logged hours ghi nhận từ FR-PRJ-014 mới đạt 144.0h (tương đương 75.0% Expected hours < 80%)
  When PM hoặc Portfolio Manager mở tab "Financial EVM"
  Then hệ thống hiển thị Banner cảnh báo màu Vàng (Amber/Yellow Warning) cho EC-01
  And thông điệp nêu rõ tỷ lệ log đạt 75.0% (< 80% Expected hours) nên CPI hiện tại có thể cao ảo

# EC-01 Exact Boundary Check (80.0% vs 79.9%) (TC-FIN-001.3a)
Scenario: Kiểm tra biên chính xác tại ngưỡng 80.0% Expected hours
  Given Sprint có Expected hours = 100.0h
  When tổng Logged hours đạt đúng 80.0h (80.0%)
  Then cảnh báo EC-01 không kích hoạt (ec01_warning_triggered = false)
  When tổng Logged hours là 79.9h (79.9%)
  Then cảnh báo EC-01 kích hoạt màu Vàng (ec01_warning_triggered = true)
```
