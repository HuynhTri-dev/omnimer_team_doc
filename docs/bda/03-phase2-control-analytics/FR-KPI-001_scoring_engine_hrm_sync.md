# Feature: Scoring Engine & HRM Sync (FR-KPI-001)

**Mô tả:** Động cơ tính điểm KPI tự động theo chu kỳ (Cycle) dựa trên dữ liệu thực thi Task thực tế nhằm loại bỏ cảm tính và chống thao túng điểm số (Anti-Gaming), kết hợp cơ chế **Immutable Audit Log**, quy trình điều chỉnh bù trừ **Maker-Checker (`Adjustment_Request` / `Offset Record`)**, và cổng đồng bộ dữ liệu sang hệ thống HRM/Payroll bên ngoài (**Outbound HRM Sync** mã hóa **AES-256-GCM** kèm chữ ký **SHA-256**).  
**Priority:** P0 (Must-have — `FR-KPI-001.1..001.3`; Should-have — `FR-KPI-001.4`)  
**Traceability:**
- **BRD Objectives & Rules:** `OBJ-03/OBJ-PERFORMANCE` ([`1-BRD.md`](../01-business-context/1-BRD.md)) · `BR-005` (Metric Contracts cố định)
- **Business Logic & NFRs:** `BL-KPI-001.1`, `BL-KPI-001.2`, `BL-KPI-001.3`, `BL-KPI-001.4`, `NFR-P2-PERF-01`, `NFR-P2-SEC-01`, `NFR-P2-AUD-01`
- **User Stories & Test Cases:** `US-KPI-001`, `US-KPI-002`, `US-KPI-003` · `TC-KPI-001.1a`, `TC-KPI-001.1b`, `TC-KPI-001.2a`, `TC-KPI-001.2b`, `TC-KPI-001.3a`, `TC-KPI-001.3b`, `TC-KPI-002.1a`, `TC-KPI-002.1b`
- **Global RTM Note:** Trong [`RTM.csv`](../05-traceability/RTM.csv), `US-KPI-001` ánh xạ `FR-KPI-001` và `US-KPI-002` ánh xạ `FR-KPI-002`. Tại tài liệu Phase 2 này, `FR-KPI-001.1..001.3` đặc tả Scoring Engine & Immutable Offset, còn `FR-KPI-001.4` đặc tả Outbound HRM Sync (`Global RTM Ref: FR-KPI-002`).

**Prerequisites & Phase 1 / Phase 2 Links:**
- **Phase 1 Core & Multi-tenant:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) (RBAC, OCC, API/WS) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) (`workspace_id` Multi-tenant & Audit Retention)
- **Phase 1 WIP & DoD Gates:** [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md) (WIP Limit & `WIP Override` — nguồn sự kiện cho `C_wip`) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) (Cổng nghiệm thu `Done`) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) (`story_points`) · [`FR-PRJ-012`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) (`completed_at`)
- **Phase 2 Companions:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`00_DEVELOPMENT_PHASES_ROADMAP.md`](./00_DEVELOPMENT_PHASES_ROADMAP.md) · [`01_SRS_PHASE2_CONTROL_ANALYTICS.md`](./01_SRS_PHASE2_CONTROL_ANALYTICS.md) · [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-KPI-001.1** | **Task KPI Auto-Scoring Engine (`S_task`):** Tự động tính điểm KPI cho từng Root Task (`parent_task_id IS NULL`) khi Task đạt trạng thái `DONE` (hoặc chạy batch cuối kỳ) dựa trên Metric Contract cố định gồm `W_size`, `C_ontime`, `C_quality`, và `C_wip` (tích hợp sự kiện vi phạm WIP từ Phase 1 `FR-PRJ-002`). Hỗ trợ upsert idempotent theo `(cycle_id, task_id)` khi kỳ đang `OPEN`. | `task_id`, `assignee_id`, `story_points`, `due_date`, `actual_completed_at`, `reopen_count`, `wip_violation_count`, `cycle_id` | Bản ghi `Task_KPI_Score` chứa `S_task` và các thành phần `W_size`, `C_ontime`, `C_quality`, `C_wip` | `BL-KPI-001.2` | Must-have |
| **FR-KPI-001.2** | **Monthly Scorecard Aggregation, Grading & `audit_hash`:** Tổng hợp toàn bộ `Task_KPI_Score` và các bản ghi bù trừ (`KPI_Adjustment_Offset`) của từng nhân sự trong kỳ (`YYYY-MM`), quy đổi xếp loại `grade` (`A/B/C/D/F`) theo thang cấu hình của Workspace và sinh mã băm toàn vẹn `audit_hash` (SHA-256). Đáp ứng hiệu năng batch `<= 5.0s` cho `1,000 tasks/cycle` (`NFR-P2-PERF-01`). | Danh sách `Task_KPI_Score` + `KPI_Adjustment_Offset` trong `cycle_id`, bảng ngưỡng `grade` | `Employee_KPI_Scorecard` (`total_score`, `grade`, `audit_hash`, `status`) | `BL-KPI-001.3`, `NFR-P2-PERF-01` | Must-have |
| **FR-KPI-001.3** | **Immutable Audit Log Protection & `Adjustment_Request` Offset Workflow:** Khóa bất biến toàn bộ bản ghi điểm đã chốt (`LOCKED` / `APPROVED` / `SYNCED`), chặn mọi thao tác `UPDATE` / `DELETE` trực tiếp ở cả tầng API và DB (kể cả `Workspace Admin`). Mọi điều chỉnh hợp lệ phải đi qua `Adjustment_Request` có lý do bắt buộc và phê duyệt **Maker-Checker** (`requester_id != approver_id`) để sinh `Offset Record` (`KPI_Adjustment_Offset`). | `scorecard_id` / `task_score_id`, `delta_score`, `reason`, `requester_id`, `approver_id` | Chặn CRUD trực tiếp (`HTTP 403`) hoặc sinh `KPI_Adjustment_Offset` (append-only) + Audit Log | `BL-KPI-001.1` | Must-have |
| **FR-KPI-001.4** | **Outbound HRM Sync (`Global RTM Ref: FR-KPI-002`):** Sau khi kỳ đánh giá đạt trạng thái `APPROVED`, cho phép `HR Manager` kích hoạt **"Sync to HRM"** để đẩy JSON payload (`cycle`, `employee_id`, `total_score`, `grade`, `audit_hash`) mã hóa **AES-256-GCM** qua TLS 1.2+/1.3 tới External HRM Endpoint bằng `POST` request có `Idempotency-Key` và cơ chế retry an toàn khi lỗi mạng/5xx. | Lệnh `Sync to HRM` từ `HR Manager`, `cycle_id` đã `APPROVED`, cấu hình HRM Endpoint & Key | Payload JSON mã hóa gửi `POST`, `HRM_Sync_Batch_Log`, cập nhật trạng thái kỳ `SYNCED` hoặc `SYNC_FAILED` | `BL-KPI-001.3`, `BL-KPI-001.4` | Should-have |

---

## 2. Business Rules & Formulas

### 2.1. Công thức Metric Contract Tính điểm KPI Task (`S_task`)

Công thức chuẩn hóa đã chốt trong phiên `/grill-me` (bất biến ở cấp dự án theo `BR-005`):

$$S_{task} = W_{size} \times (0.5 \times C_{ontime} + 0.3 \times C_{quality} + 0.2 \times C_{wip})$$

Trong đó các thành phần được định nghĩa chính xác như sau:

1. **$W_{size}$ (Trọng số độ phức tạp / Complexity Weight):**
   - Ánh xạ trực tiếp từ `task.story_points` theo thang Fibonacci `{1, 2, 3, 5, 8, 13}` trong `KPI_Metric_Contract` (mặc định chuẩn hóa 1:1 nếu không cấu hình hệ số quy đổi riêng: `1 -> 1.0`, `2 -> 2.0`, `3 -> 3.0`, `5 -> 5.0`, `8 -> 8.0`, `13 -> 13.0`, hoặc hệ số nhân `weight_map` được `Workspace Admin` cấu hình trước khi mở kỳ).
   - Nếu Task không gắn `story_points` (`NULL`), áp dụng fallback chuẩn hóa `W_size = 1.0` và gắn cờ log `[CONTRACT-DEFAULT]`.
2. **$C_{ontime}$ (Hệ số đúng hạn — Trọng số `0.5`):**
   - Bằng `1.0` nếu hoàn thành đúng hoặc trước hạn (`actual_completed_at <= due_date`).
   - Trễ hạn: trừ `0.1` cho mỗi ngày trễ (`days_late = ceil_days(actual_completed_at - due_date)` theo múi giờ Workspace), tối thiểu bằng `0.0`:
     $$C_{ontime} = \max(0.0,\; 1.0 - 0.1 \times \text{days\_late})$$
   - *Ví dụ chuẩn:* Hoàn thành trễ 2 ngày $\Rightarrow \text{days\_late} = 2 \Rightarrow C_{ontime} = \max(0.0,\; 1.0 - 0.1 \times 2) = 0.8$.
3. **$C_{quality}$ (Hệ số chất lượng — Trọng số `0.3`):**
   - Bằng `1.0` nếu Task pass QA ngay lần đầu (`reopen_count = 0`).
   - Trừ `0.2` cho mỗi lần bị chuyển ngược từ `DONE`/`IN_REVIEW` về trạng thái sửa lỗi (`reopen_count`), tối thiểu bằng `0.0`:
     $$C_{quality} = \max(0.0,\; 1.0 - 0.2 \times \text{reopen\_count})$$
4. **$C_{wip}$ (Hệ số tuân thủ WIP Limit từ Phase 1 `FR-PRJ-002` — Trọng số `0.2`):**
   - Bằng `1.0` nếu trong suốt vòng đời thực thi Task không phát sinh vi phạm WIP limit (`wip_violation_count = 0`).
   - Trừ `0.2` cho mỗi lần vi phạm WIP limit đã ghi nhận, tối thiểu bằng `0.0`:
     $$C_{wip} = \max(0.0,\; 1.0 - 0.2 \times \text{wip\_violation\_count})$$
   - **Ngữ nghĩa sự kiện `wip_violation_count` (WIP Violation Event Semantics):**
     - Chỉ áp dụng cho **Root Task** (`parent_task_id IS NULL`) trong vòng đời từ lúc vào `TODO`/`IN_PROGRESS` đến `DONE`.
     - `wip_violation_count` tăng `+1` (**idempotent theo `transition_event_id`**) trên Task được chuyển/gán khi xảy ra một trong hai sự kiện đã lưu xuống DB (persisted):
       1. Chuyển trạng thái vào cột có `Workflow_Status.wip_limit != NULL` bằng **WIP Override (`FR-PRJ-002.4` / `BL-PRJ-002.2`)**.
       2. Gán hoặc kéo Task vào trạng thái thực thi (`IN_PROGRESS` / `IN_REVIEW`) khi số Root Task song song của assignee vượt ngưỡng Tier 1 WIP cá nhân.
     - Các thao tác kéo thả bị hệ thống chặn lại (`HTTP 403 Forbidden` theo `BL-PRJ-002.1`) **không** ghi nhận chuyển trạng thái và **không** làm tăng `wip_violation_count`.

### 2.2. Tổng hợp Scorecard Tháng (`total_score`), Xếp loại (`grade`) & `audit_hash`

- **Tổng điểm kỳ (`total_score`):**
  $$\text{total\_score} = \sum_{i \in \text{Tasks}_{OPEN/DONE}} S_{task, i} + \sum_{j \in \text{Approved Offsets}} \Delta_{offset, j}$$
  *(Làm tròn 2 chữ số thập phân theo chuẩn `HALF_UP`; giá trị `total_score` thô hoặc điểm quy đổi thang 100 tùy theo `scoring_mode` của `KPI_Metric_Contract`, mặc định trong ví dụ HRM payload là điểm tổng hợp kỳ).*
- **Xếp loại (`grade`):** Ánh xạ từ `total_score` theo bảng ngưỡng Workspace (`A`, `B`, `C`, `D`, `F`) đóng băng trong `KPI_Metric_Contract` tại thời điểm mở kỳ.
- **Chữ ký toàn vẹn (`audit_hash`):**
  $$\text{audit\_hash} = \text{SHA256}\big(\text{workspace\_id} \;\|\; \text{cycle} \;\|\; \text{employee\_id} \;\|\; \text{total\_score} \;\|\; \text{grade} \;\|\; \text{sorted\_task\_score\_ids} \;\|\; \text{sorted\_offset\_ids}\big)$$

### 2.3. Bảng Quy tắc Nghiệp vụ (Business Rules Table)

| BR ID | Rule Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-KPI-001.1** | **Immutable Audit Log & Offset-Only Adjustment:** Điểm số KPI khi kỳ đã chuyển sang trạng thái `LOCKED`, `APPROVED`, hoặc `SYNCED` là **bất biến (Append-only)**. Hệ thống chặn tuyệt đối mọi thao tác `UPDATE` / `DELETE` trực tiếp ở cả API và Database (bao gồm cả `Workspace Admin` và `HR Manager` — trả về `HTTP 403 KPI_IMMUTABLE_RECORD`). Mọi điều chỉnh hợp lệ bắt buộc tạo `Adjustment_Request` có `reason` không rỗng để sinh bản ghi bù trừ (**Offset Record** / `KPI_Adjustment_Offset`), giữ nguyên bản ghi gốc và tuân thủ chặt chẽ **Maker-Checker** (`requester_id != approver_id`; tự duyệt trả về `HTTP 403 SELF_APPROVAL_PROHIBITED`). | `FR-KPI-001.3` | `BR-005` |
| **BL-KPI-001.2** | **Hardcoded Metric Contract & Open-Cycle Reopen Idempotency:** Công thức $S_{task} = W_{size} \times (0.5 \times C_{ontime} + 0.3 \times C_{quality} + 0.2 \times C_{wip})$ và các trọng số `(0.5, 0.3, 0.2)` cùng mức phạt `(-0.1/ngày, -0.2/reopen, -0.2/wip_violation, floor 0.0)` được khóa cứng (hardcoded) trong Scoring Engine, không cho phép team dự án tự sửa (`BR-005`). Khi kỳ đang `OPEN`, mỗi cặp `(cycle_id, task_id)` chỉ tồn tại **1 bản ghi `Task_KPI_Score` duy nhất** (upsert idempotent): nếu Task đi qua `Done -> Reopen -> Done` trong kỳ `OPEN`, bản ghi hiện hành được cập nhật lại với `reopen_count` tăng `+1` và $S_{task}$ tính lại, không sinh dòng trùng lặp. | `FR-KPI-001.1` | `BR-005` |
| **BL-KPI-001.3** | **Approval Gate & Cycle Snapshot Integrity:** Chỉ các kỳ đánh giá có trạng thái `APPROVED` (đã qua bước Review/Lock của `HR Manager`) mới được phép kích hoạt Outbound HRM Sync. Mọi kỳ ở trạng thái `OPEN` hoặc `LOCKED` (chưa duyệt) bị chặn đẩy sang HRM với `HTTP 409 CYCLE_NOT_APPROVED`. Khi chuyển sang `APPROVED`, hệ thống đóng băng `audit_hash` cho từng `Employee_KPI_Scorecard`. | `FR-KPI-001.2`, `FR-KPI-001.4` | `BR-005` |
| **BL-KPI-001.4** | **Encrypted Outbound HRM Payload & Retry Idempotency:** Toàn bộ payload JSON đồng bộ sang External HRM Endpoint bắt buộc phải mã hóa **AES-256-GCM** (sử dụng khóa đối xứng quản lý qua Secret Manager/KMS, kèm `iv` và `auth_tag`), truyền qua kênh **TLS 1.2+/1.3**, mang `audit_hash` (SHA-256) và header `Idempotency-Key` theo `(workspace_id, cycle_id, batch_seq)` để chống ghi trùng bảng lương khi retry lỗi 5xx/timeout. | `FR-KPI-001.4` | `BR-005` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Tình huống Biên / Ngoại lệ | Điều kiện Kích hoạt | Hành vi Hệ thống & Mã lỗi Chuẩn |
|---|---|---|---|
| **EC-KPI-01** | **Task không có `due_date`** | `task.due_date IS NULL` khi Task chuyển sang `DONE` | Nếu Workspace không bật chính sách bắt buộc `due_date`, mặc định `days_late = 0` $\Rightarrow C_{ontime} = 1.0$ và ghi cảnh báo `[MISSING_DUE_DATE]` vào metadata của `Task_KPI_Score`. Nếu Workspace bật `require_due_date_for_kpi = true`, chặn kéo vào `DONE` tương tự DoD gate (`HTTP 422 DUE_DATE_REQUIRED`). |
| **EC-KPI-02** | **Task không có `story_points`** | `task.story_points IS NULL` hoặc `= 0` | Áp dụng giá trị chuẩn hóa mặc định `W_size = 1.0` và ghi nhãn `[CONTRACT-DEFAULT]` vào `calculation_notes` để Audit có thể truy vết. Không để `W_size = 0` làm triệt tiêu hoàn toàn lịch sử tuân thủ của Task. |
| **EC-KPI-03** | **Trễ hạn quá lớn (`days_late >= 10`)** | `days_late >= 10` (VD: trễ 10 ngày hoặc 15 ngày) | Áp dụng chặn sàn (floor): $C_{ontime} = \max(0.0, 1.0 - 0.1 \times 15) = 0.0$ (không bao giờ âm). Task vẫn có thể nhận điểm từ $C_{quality}$ và $C_{wip}$ nếu pass QA và tuân thủ WIP. |
| **EC-KPI-04** | **Reopen hoặc vi phạm WIP nhiều lần (`>= 5`)** | `reopen_count >= 5` hoặc `wip_violation_count >= 5` | Chặn sàn: $C_{quality} = \max(0.0, 1.0 - 0.2 \times 5) = 0.0$ và $C_{wip} = \max(0.0, 1.0 - 0.2 \times 5) = 0.0$. Không phát sinh giá trị âm trong công thức $S_{task}$. |
| **EC-KPI-05** | **Kéo Task vượt WIP bị chặn (`HTTP 403`)** | User không có quyền Override kéo Task vào cột đạt `wip_limit` (`BL-PRJ-002.1`) | Thao tác bị từ chối trước khi lưu DB; `wip_violation_count` của Task **không** tăng. Chỉ tăng `+1` khi `WIP Override` (`FR-PRJ-002.4`) được lưu thành công hoặc gán việc vượt Tier 1 WIP được ghi nhận. |
| **EC-KPI-06** | **Reopen Task trong khi kỳ đang `OPEN`** | Task chuyển `DONE -> IN_PROGRESS/REOPENED -> DONE` khi `cycle.status = OPEN` | Hệ thống thực hiện **idempotent upsert** theo khóa duy nhất `(cycle_id, task_id)`: tăng `reopen_count` thêm `+1`, giữ nguyên lịch sử `wip_violation_count`, tính lại $C_{quality}$ và $S_{task}$ trên **cùng 1 bản ghi**, tuyệt đối không tạo bản ghi trùng lặp. |
| **EC-KPI-07** | **Reopen Task hoặc sửa điểm sau khi kỳ đã `LOCKED`/`APPROVED`/`SYNCED`** | Task đã tính vào kỳ đã chốt bị mở lại hoặc Admin gọi API sửa điểm trực tiếp | Bản ghi `Task_KPI_Score` ở kỳ cũ giữ nguyên bất biến (`HTTP 403 KPI_IMMUTABLE_RECORD` cho mọi nỗ lực CRUD trực tiếp). Lần hoàn thành mới ghi nhận vào kỳ `OPEN` hiện tại hoặc xử lý qua `Adjustment_Request` (sinh `Offset Record` vào kỳ bù trừ). |
| **EC-KPI-08** | **Tự duyệt `Adjustment_Request` (Self-Approval)** | `requester_id == approver_id` (kể cả `Workspace Admin` hoặc `HR Manager`) | Backend từ chối ngay lập tức với `HTTP 403 SELF_APPROVAL_PROHIBITED`, ghi nhận sự kiện vi phạm Maker-Checker vào Audit Log. |
| **EC-KPI-09** | **External HRM Endpoint Timeout / HTTP 5xx** | Lỗi mạng, timeout (`> 10s`), hoặc HRM trả về `500`/`502`/`503` | Worker thực hiện retry tối đa 3 lần với Exponential Backoff (`5s`, `15s`, `45s`) giữ nguyên `Idempotency-Key` và `batch_id`. Nếu vẫn thất bại, giữ nguyên trạng thái `APPROVED` của kỳ, ghi `HRM_Sync_Batch_Log.status = FAILED`, và cho phép `HR Manager` bấm "Retry Sync" an toàn không trùng bảng lương. |
| **EC-KPI-10** | **Khối lượng Task lớn trong kỳ (`>= 1,000 tasks`)** | Chốt kỳ tháng có từ `1,000` Root Tasks trở lên | Engine xử lý theo batch/vectorized query bất đồng bộ (`NFR-P2-PERF-01`: hoàn thành `<= 5.0s` cho `1,000 tasks/cycle`), trả về `job_id` nếu vượt ngưỡng đồng bộ và thông báo qua WebSocket khi hoàn tất. |

---

## 4. Data Contract & Data Structure

### 4.1. Entities & Database Schema

> Tất cả bảng tuân thủ cô lập đa thuê bao (**Multi-tenant Isolation**) bằng trường `workspace_id` theo chuẩn [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) và [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md). Các bảng cấu hình và phiếu yêu cầu có thể thay đổi trạng thái sử dụng `version` để kiểm soát xung đột ghi đồng thời (**OCC**).

#### Entity 1: `KPI_Metric_Contract`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `contract_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `cycle_code` | String(7) | Yes | Định dạng `YYYY-MM`, Unique theo `(workspace_id, cycle_code)` |
| `w_size_mapping` | JSONB | Yes | Ánh xạ Story Points `{1,2,3,5,8,13}` -> trọng số `W_size` (mặc định 1:1) |
| `grade_thresholds` | JSONB | Yes | Ngưỡng xếp loại `A/B/C/D/F` theo `total_score` |
| `require_due_date_for_kpi` | Boolean | Yes | Default `false` |
| `status` | Enum | Yes | `OPEN`, `LOCKED`, `APPROVED`, `SYNCED` |
| `locked_at` | Timestamp | No | Thời điểm đóng băng kỳ tính KPI |
| `approved_by` | UUID | No | Foreign Key -> `User.user_id` (`HR Manager`) |
| `version` | Integer | Yes | OCC Version (bắt đầu từ `1`) |

#### Entity 2: `Task_KPI_Score` *(Append-only / Frozen sau khi kỳ rời `OPEN`)*
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `task_score_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `contract_id` | UUID | Yes | Foreign Key -> `KPI_Metric_Contract.contract_id` |
| `task_id` | UUID | Yes | Foreign Key -> `Task.task_id` (chỉ Root Task `parent_task_id IS NULL`); Unique `(contract_id, task_id)` |
| `assignee_id` | UUID | Yes | Foreign Key -> `User.user_id` |
| `w_size` | Decimal(8,2) | Yes | `> 0`; mặc định `1.0` nếu thiếu `story_points` |
| `days_late` | Integer | Yes | `>= 0` |
| `c_ontime` | Decimal(4,2) | Yes | `[0.00, 1.00]`: `max(0.0, 1.0 - 0.1 * days_late)` |
| `reopen_count` | Integer | Yes | `>= 0` |
| `c_quality` | Decimal(4,2) | Yes | `[0.00, 1.00]`: `max(0.0, 1.0 - 0.2 * reopen_count)` |
| `wip_violation_count` | Integer | Yes | `>= 0` |
| `c_wip` | Decimal(4,2) | Yes | `[0.00, 1.00]`: `max(0.0, 1.0 - 0.2 * wip_violation_count)` |
| `s_task` | Decimal(10,4) | Yes | `W_size * (0.5*C_ontime + 0.3*C_quality + 0.2*C_wip)` |
| `calculation_notes` | String(255) | No | Ghi chú `[CONTRACT-DEFAULT]`, `[MISSING_DUE_DATE]`, `last_transition_event_id` |
| `computed_at` | Timestamp | Yes | Thời điểm tính toán gần nhất trong kỳ `OPEN` |

#### Entity 3: `Employee_KPI_Scorecard`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `scorecard_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `contract_id` | UUID | Yes | Foreign Key -> `KPI_Metric_Contract.contract_id`; Unique `(contract_id, employee_id)` |
| `employee_id` | String(64) | Yes | Mã nhân sự đồng bộ HRM (VD: `HRM-EMP-001`), map với `user_id` |
| `user_id` | UUID | Yes | Foreign Key -> `User.user_id` |
| `base_task_score` | Decimal(10,2) | Yes | Tổng `S_task` của nhân sự trong kỳ |
| `offset_score` | Decimal(10,2) | Yes | Tổng `delta_score` từ các `KPI_Adjustment_Offset` đã duyệt |
| `total_score` | Decimal(10,2) | Yes | `base_task_score + offset_score` |
| `grade` | Enum | Yes | `A`, `B`, `C`, `D`, `F` |
| `audit_hash` | Char(64) | Yes | SHA-256 hex digest chống giả mạo |
| `generated_at` | Timestamp | Yes | Thời điểm tổng hợp |

#### Entity 4: `KPI_Adjustment_Request` *(`Adjustment_Request` — Maker-Checker Workflow)*
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `adjustment_request_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `target_scorecard_id` | UUID | Yes | Foreign Key -> `Employee_KPI_Scorecard.scorecard_id` |
| `target_task_score_id` | UUID | No | Foreign Key -> `Task_KPI_Score.task_score_id` (nếu điều chỉnh gắn với Task cụ thể) |
| `delta_score` | Decimal(10,2) | Yes | Khác `0.00` (âm hoặc dương) |
| `reason` | Text | Yes | Bắt buộc, tối thiểu 20 ký tự giải trình lý do |
| `evidence_url` | String(512) | No | Link/ID tài liệu đính kèm minh chứng |
| `requester_id` | UUID | Yes | Foreign Key -> `User.user_id` (Maker) |
| `approver_id` | UUID | No | Foreign Key -> `User.user_id` (Checker); bắt buộc `approver_id != requester_id` |
| `status` | Enum | Yes | `PENDING`, `APPROVED`, `REJECTED` |
| `reviewed_at` | Timestamp | No | Thời điểm phê duyệt/từ chối |
| `version` | Integer | Yes | OCC Version |

#### Entity 5: `KPI_Adjustment_Offset` *(Append-only Offset Record)*
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `offset_id` | UUID | Yes | Primary Key (Immutable — DB trigger/role chặn `UPDATE`/`DELETE`) |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `adjustment_request_id` | UUID | Yes | Foreign Key -> `KPI_Adjustment_Request.adjustment_request_id` (Unique 1:1) |
| `applied_contract_id` | UUID | Yes | Foreign Key -> `KPI_Metric_Contract.contract_id` (kỳ áp dụng bù trừ) |
| `employee_id` | String(64) | Yes | Mã nhân sự nhận bù trừ |
| `delta_score` | Decimal(10,2) | Yes | Giá trị cộng/trừ bù trừ |
| `audit_hash` | Char(64) | Yes | SHA-256 của bản ghi bù trừ |
| `created_at` | Timestamp | Yes | Thời điểm sinh Offset Record |

#### Entity 6: `HRM_Sync_Batch_Log`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `batch_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `contract_id` | UUID | Yes | Foreign Key -> `KPI_Metric_Contract.contract_id` |
| `idempotency_key` | String(128) | Yes | Unique theo `workspace_id` |
| `triggered_by` | UUID | Yes | Foreign Key -> `User.user_id` (`HR Manager`) |
| `record_count` | Integer | Yes | Số lượng nhân sự trong batch |
| `payload_sha256` | Char(64) | Yes | Hash kiểm chứng payload trước mã hóa |
| `http_status` | Integer | No | HTTP status code trả về từ HRM Endpoint |
| `attempt_count` | Integer | Yes | Số lần đã thử gửi (`1..4`) |
| `status` | Enum | Yes | `PENDING`, `SUCCESS`, `FAILED` |
| `synced_at` | Timestamp | No | Thời điểm nhận `HTTP 200` từ HRM |

### 4.2. JSON Payload Contracts

#### A. Outbound HRM Sync Payload (Plaintext Canonical Schema trước khi mã hóa AES-256-GCM)
Dữ liệu đẩy sang HRM cuối tháng qua `POST` Request (`FR-KPI-001.4` / `Global RTM Ref: FR-KPI-002`):

```json
{
  "cycle": "2026-09",
  "employee_id": "HRM-EMP-001",
  "total_score": 95.5,
  "grade": "A",
  "audit_hash": "sha256_hash_to_prevent_tampering"
}
```

#### B. Encrypted Transport Envelope (`POST /api/v1/payroll-sync` tới External HRM)
- **Transport:** `TLS 1.2+ / 1.3`
- **Headers:** `Content-Type: application/json`, `Idempotency-Key: <workspace_id>:<cycle>:<batch_seq>`, `X-OmniMer-Key-Version: v1`
- **Body (AES-256-GCM Encrypted Envelope):**
```json
{
  "workspace_id": "ws-uuid-001",
  "cycle": "2026-09",
  "algorithm": "AES-256-GCM",
  "key_version": "v1",
  "iv": "base64_96bit_nonce",
  "auth_tag": "base64_128bit_gcm_tag",
  "ciphertext": "base64_encrypted_json_array_of_employee_records",
  "batch_audit_hash": "sha256_of_canonical_plaintext_batch"
}
```

#### C. `Adjustment_Request` Creation & Maker-Checker Approval API
- **Endpoint:** `POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests`
- **Request Body:**
```json
{
  "target_scorecard_id": "sc-uuid-202609-001",
  "target_task_score_id": "ts-uuid-1042",
  "delta_score": 0.50,
  "reason": "Khách hàng đổi deadline bằng văn bản trước hạn cũ 3 ngày nhưng chưa cập nhật kịp trên hệ thống.",
  "evidence_url": "https://storage.omnimer.internal/docs/cr-2026-09-18.pdf"
}
```

---

## 5. RBAC & Permissions Matrix

Áp dụng mô hình RBAC của [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) kết hợp các vai trò chuyên trách Phase 2:

| Hành động / Endpoint | `Workspace Admin` | `Portfolio Manager / CEO` | `HR Manager` | `HR Specialist` | `Resource Manager` | `Project Manager (PM)` | `Team Member` | `Guest / Client` |
|---|---|---|---|---|---|---|---|---|
| Cấu hình `KPI_Metric_Contract` (`W_size` mapping, `grade`, HRM Endpoint & Key) | ✅ | ❌ | ⚙️ *(Xem & Đề xuất)* | ❌ | ❌ | ❌ | ❌ | ❌ |
| Kích hoạt / Xem kết quả Batch Scoring (`FR-KPI-001.1`, `FR-KPI-001.2`) | ✅ | ✅ *(Read-only)* | ✅ | ✅ | ❌ | ❌ | ❌ *(Chỉ xem Scorecard của bản thân)* | ❌ |
| Xem KPI Scorecard cá nhân của nhân sự khác | ✅ | ✅ *(Read-only)* | ✅ | ✅ | ❌ | 🟡 *(Chỉ xem thành viên trong Project phụ trách nếu bật `PM_KPI_VIEW`)* | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |
| Sửa / Xóa trực tiếp `Task_KPI_Score` hoặc `KPI_Adjustment_Offset` trên DB/API | ❌ **CẤM (`HTTP 403`)** | ❌ **CẤM (`HTTP 403`)** | ❌ **CẤM (`HTTP 403`)** | ❌ **CẤM (`HTTP 403`)** | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |
| Tạo `Adjustment_Request` kèm `reason` (`FR-KPI-001.3`) | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ *(Cho Task thuộc Project mình)* | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |
| Phê duyệt / Từ chối `Adjustment_Request` (`Maker-Checker`) | ✅ *(Bắt buộc `requester_id != approver_id`)* | ❌ | ✅ *(Bắt buộc `requester_id != approver_id`)* | ❌ | ❌ | ❌ | ❌ | ❌ |
| Chốt kỳ (`Approve Cycle`) & bấm **"Sync to HRM"** (`FR-KPI-001.4`) | 🟡 *(Xem trạng thái; không tự chốt thay HR Manager nếu bật tách quyền)* | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

> **Chống tự duyệt (`SELF_APPROVAL_PROHIBITED`):** Nếu `requester_id == approver_id`, Backend trả về `HTTP 403 Forbidden` bất kể người gọi là `Workspace Admin` hay `HR Manager`.

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1. Biểu đồ Trình tự: Tự động Tính điểm `S_task`, Ghi Immutable Log & Outbound HRM Sync

> Tuân thủ 100% công thức khóa cứng: trễ 2 ngày $\Rightarrow C_{ontime} = \max(0.0, 1.0 - 2 \times 0.1) = 0.8$ (không áp dụng mức phạt cố định một lần), kèm luồng xử lý lỗi `alt/else` cho kỳ đã khóa và lỗi retry HRM.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Team Member
    participant Proj as OmniProject Core
    participant Engine as KPI Scoring Engine
    participant DB as Audit & KPI DB
    actor HR as HR Manager
    participant HRM as External HRM System

    Dev->>Proj: Kéo Root Task sang cột "Done" (trễ 2 ngày, 0 reopen, 0 WIP violation)
    Proj->>Engine: Publish TaskCompletedEvent (task_id, cycle_id, due_date, actual_end, wip_violation_count)
    Engine->>DB: Kiểm tra trạng thái KPI_Metric_Contract (cycle_id)

    alt Kỳ đang OPEN
        Engine->>Engine: Tính W_size, C_ontime = max(0.0, 1.0 - 2*0.1) = 0.8, C_quality = 1.0, C_wip = 1.0
        Engine->>Engine: Tính S_task = W_size * (0.5*0.8 + 0.3*1.0 + 0.2*1.0)
        Engine->>DB: Upsert idempotent Task_KPI_Score theo (cycle_id, task_id)
        DB-->>Engine: Lưu thành công
        Engine-->>Dev: Cập nhật Scorecard cá nhân thời gian thực
    else Kỳ đã LOCKED hoặc APPROVED hoặc SYNCED
        Engine->>DB: Ghi Task_KPI_Score mới vào kỳ OPEN hiện tại (giữ nguyên kỳ cũ bất biến)
        Engine-->>Proj: Giữ nguyên log kỳ cũ (BL-KPI-001.1)
    end

    Note over HR,HRM: Cuối tháng — Chốt kỳ & Đồng bộ HRM (FR-KPI-001.4)
    HR->>Engine: Bấm "Chốt kỳ lương & Sync to HRM" (cycle: 2026-09)
    Engine->>DB: Tổng hợp Employee_KPI_Scorecard + Offset Records + sinh audit_hash (SHA-256)
    Engine->>Engine: Mã hóa payload JSON bằng AES-256-GCM
    Engine->>HRM: POST /api/v1/payroll-sync (Encrypted Envelope + Idempotency-Key)

    alt HRM trả về HTTP 200 OK
        HRM-->>Engine: 200 OK (Batch Accepted)
        Engine->>DB: Cập nhật HRM_Sync_Batch_Log = SUCCESS, cycle = SYNCED
        Engine-->>HR: Hiển thị trạng thái "Đồng bộ Thành công"
    else HRM Timeout hoặc HTTP 5xx
        HRM-->>Engine: 503 Service Unavailable / Timeout
        Engine->>Engine: Retry tối đa 3 lần (Backoff 5s, 15s, 45s) giữ nguyên Idempotency-Key
        Engine->>DB: Ghi HRM_Sync_Batch_Log = FAILED (giữ cycle = APPROVED)
        Engine-->>HR: Cảnh báo lỗi đồng bộ và cho phép bấm "Retry Sync"
    end
```

### 6.2. Biểu đồ Trình tự: Bảo vệ Bất biến & Điều chỉnh Bù trừ Maker-Checker (`Adjustment_Request`)

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Workspace Admin / HR Specialist
    actor Checker as HR Manager (Approver)
    participant API as KPI Governance API
    participant DB as Audit & KPI DB

    Admin->>API: PUT / DELETE /api/v2/workspaces/{workspace_id}/kpi/task-scores/{id} (Cố sửa/xóa trực tiếp S_task kỳ đã LOCKED)
    API->>DB: Kiểm tra trạng thái chu kỳ & Immutable Trigger
    DB-->>API: Cycle status = LOCKED (Immutable)
    API-->>Admin: HTTP 403 Forbidden (KPI_IMMUTABLE_RECORD)

    Admin->>API: POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests (target_scorecard_id, delta_score, reason)
    API->>DB: Tạo KPI_Adjustment_Request (status = PENDING, requester_id = Admin)
    DB-->>API: Created (adjustment_request_id)
    API-->>Admin: HTTP 201 Created (Chờ Checker duyệt)

    alt Người duyệt trùng người tạo (approver_id == requester_id)
        Admin->>API: POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests/{id}/approve
        API-->>Admin: HTTP 403 Forbidden (SELF_APPROVAL_PROHIBITED)
    else Checker hợp lệ (approver_id != requester_id)
        Checker->>API: POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests/{id}/approve
        API->>DB: Cập nhật Request = APPROVED (OCC version check)
        API->>DB: INSERT KPI_Adjustment_Offset (Append-only Offset Record + audit_hash)
        API->>DB: Tính lại total_score và audit_hash trên Scorecard kỳ áp dụng
        API-->>Checker: HTTP 200 OK (Đã sinh Offset Record)
    end
```

### 6.3. Mô hình Dữ liệu Quan hệ (Entity Relationship Diagram)

```mermaid
erDiagram
    KPI_METRIC_CONTRACT ||--o{ TASK_KPI_SCORE : "governs"
    KPI_METRIC_CONTRACT ||--o{ EMPLOYEE_KPI_SCORECARD : "aggregates_into"
    KPI_METRIC_CONTRACT ||--o{ KPI_ADJUSTMENT_OFFSET : "applies_to_cycle"
    KPI_METRIC_CONTRACT ||--o{ HRM_SYNC_BATCH_LOG : "tracks_sync"
    EMPLOYEE_KPI_SCORECARD ||--o{ KPI_ADJUSTMENT_REQUEST : "targets_scorecard"
    TASK_KPI_SCORE ||--o{ KPI_ADJUSTMENT_REQUEST : "references_task_score"
    KPI_ADJUSTMENT_REQUEST ||--|| KPI_ADJUSTMENT_OFFSET : "generates_offset"

    KPI_METRIC_CONTRACT {
        uuid contract_id PK
        uuid workspace_id FK
        string cycle_code
        enum status
        int version
    }
    TASK_KPI_SCORE {
        uuid task_score_id PK
        uuid workspace_id FK
        uuid contract_id FK
        uuid task_id FK
        uuid assignee_id FK
        decimal w_size
        decimal c_ontime
        decimal c_quality
        decimal c_wip
        decimal s_task
    }
    EMPLOYEE_KPI_SCORECARD {
        uuid scorecard_id PK
        uuid workspace_id FK
        uuid contract_id FK
        uuid user_id FK
        string employee_id
        decimal base_task_score
        decimal offset_score
        decimal total_score
        enum grade
        string audit_hash
    }
    KPI_ADJUSTMENT_REQUEST {
        uuid adjustment_request_id PK
        uuid workspace_id FK
        uuid target_scorecard_id FK
        uuid target_task_score_id FK
        uuid requester_id FK
        uuid approver_id FK
        decimal delta_score
        string reason
        enum status
        int version
    }
    KPI_ADJUSTMENT_OFFSET {
        uuid offset_id PK
        uuid workspace_id FK
        uuid adjustment_request_id FK
        uuid applied_contract_id FK
        decimal delta_score
        string audit_hash
    }
    HRM_SYNC_BATCH_LOG {
        uuid batch_id PK
        uuid workspace_id FK
        uuid contract_id FK
        string idempotency_key
        int http_status
        enum status
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### `US-KPI-001`: Động cơ tính KPI tự động & Chống gian lận (`FR-KPI-001.1`, `FR-KPI-001.2`)
**Là** HR Specialist,  
**Tôi muốn** hệ thống tự động tính điểm KPI cuối tháng dựa trên dữ liệu hoàn thành Task thực tế theo công thức cố định,  
**Để** đảm bảo tính công bằng, minh bạch và loại bỏ thao túng điểm số (Anti-Gaming).

**Acceptance Criteria (Gherkin — Ref: `TC-KPI-001.1a`, `TC-KPI-001.1b`, `TC-KPI-001.2a`, `TC-KPI-001.2b`):**

```gherkin
Scenario: TC-KPI-001.1a — Tính S_task Happy Path và phạt đúng hạn -0.1 mỗi ngày trễ
  Given Root Task T-101 có story_points = 5 (W_size = 5.0), đã pass QA lần 1 (reopen_count = 0) và không vi phạm WIP (wip_violation_count = 0)
  And kỳ đánh giá tháng 09/2026 đang ở trạng thái "OPEN"
  When Developer hoàn thành Task T-101 trễ đúng 2 ngày so với due_date
  Then hệ thống tính C_ontime = max(0.0, 1.0 - 0.1 * 2) = 0.8
  And tính C_quality = 1.0 và C_wip = 1.0
  And lưu Task_KPI_Score với S_task = 5.0 * (0.5 * 0.8 + 0.3 * 1.0 + 0.2 * 1.0) = 4.50

Scenario: TC-KPI-001.1b — Phạt Reopen, WIP Override, chặn sàn 0.0 và Reopen Idempotency trong kỳ OPEN
  Given Root Task T-102 có W_size = 3.0 đã hoàn thành lần 1 trong kỳ OPEN (S_task ban đầu đã ghi)
  And trong vòng đời thực thi, Task T-102 từng bị kéo vào cột vượt WIP qua "WIP Override" 1 lần (wip_violation_count = 1)
  When Task T-102 bị Reopen về "IN_PROGRESS" rồi hoàn thành lại (Done -> Reopen -> Done) trễ 12 ngày so với due_date
  Then hệ thống chỉ cập nhật trên duy nhất 1 bản ghi Task_KPI_Score của cặp (cycle_id, T-102)
  And C_ontime bị chặn sàn bằng 0.0 (max(0.0, 1.0 - 0.1 * 12) = 0.0)
  And C_quality = 0.8 (reopen_count = 1), C_wip = 0.8 (wip_violation_count = 1)
  And S_task = 3.0 * (0.5 * 0.0 + 0.3 * 0.8 + 0.2 * 0.8) = 1.20

Scenario: TC-KPI-001.2a & TC-KPI-001.2b — Tổng hợp Scorecard tháng, Audit Hash và SLA <= 5.0s
  Given kỳ đánh giá "2026-09" có 1,000 Root Tasks đã Done của các nhân sự trong Workspace
  When HR Specialist kích hoạt chạy batch tổng hợp Scorecard tháng
  Then batch hoàn thành tính toán và lưu toàn bộ Employee_KPI_Scorecard trong thời gian <= 5.0 giây (NFR-P2-PERF-01)
  And mỗi Scorecard đều có total_score, grade (A/B/C/D/F) và audit_hash SHA-256 hợp lệ
```

### `US-KPI-002`: Xuất dữ liệu KPI sang HRM (`FR-KPI-001.4` / `Global RTM Ref: FR-KPI-002`)
**Là** HR Manager,  
**Tôi muốn** nhấn nút "Chốt kỳ lương & Sync to HRM" sau khi kỳ KPI đã được duyệt,  
**Để** hệ thống tự động đẩy dữ liệu điểm năng suất đã mã hóa sang phần mềm HRM/Payroll một cách an toàn và không trùng lặp.

**Acceptance Criteria (Gherkin — Ref: `TC-KPI-002.1a`, `TC-KPI-002.1b`):**

```gherkin
Scenario: TC-KPI-002.1a — Đồng bộ thành công sang HRM với Payload mã hóa AES-256-GCM
  Given kỳ đánh giá "2026-09" đã chuyển sang trạng thái "APPROVED"
  When tôi nhấn nút "Sync to HRM"
  Then hệ thống đóng gói JSON gồm các trường (cycle, employee_id, total_score, grade, audit_hash) và mã hóa AES-256-GCM
  And gửi POST request tới External HRM Endpoint kèm header Idempotency-Key
  And khi HRM trả về HTTP 200 OK, hệ thống cập nhật trạng thái kỳ thành "SYNCED" và hiển thị "Đồng bộ Thành công"

Scenario: TC-KPI-002.1b — Chặn Sync khi kỳ chưa duyệt & Retry an toàn khi HRM lỗi 503
  Given kỳ đánh giá "2026-10" đang ở trạng thái "OPEN" hoặc "LOCKED" (chưa "APPROVED")
  When tôi gọi API hoặc bấm "Sync to HRM" cho kỳ "2026-10"
  Then hệ thống chặn lại và trả về HTTP 409 (CYCLE_NOT_APPROVED)
  When kỳ "2026-09" đã "APPROVED" được đồng bộ nhưng External HRM trả về HTTP 503 Service Unavailable
  Then hệ thống tự động retry theo chính sách backoff với cùng Idempotency-Key và ghi log FAILED để tránh tạo trùng bảng lương
```

### `US-KPI-003`: Bảo vệ Bất biến Audit Log & Điều chỉnh Bù trừ Maker-Checker (`FR-KPI-001.3`)
**Là** Workspace Admin / HR Manager,  
**Tôi muốn** mọi điểm KPI đã chốt không thể bị chỉnh sửa trực tiếp và mọi ngoại lệ đều phải đi qua quy trình yêu cầu bù trừ có kiểm duyệt chéo,  
**Để** bảo toàn tính liêm chính dữ liệu phục vụ thanh tra nội bộ và tính lương.

**Acceptance Criteria (Gherkin — Ref: `TC-KPI-001.3a`, `TC-KPI-001.3b`):**

```gherkin
Scenario: TC-KPI-001.3a — Chặn sửa/xóa trực tiếp điểm số đã chốt (kể cả Admin)
  Given kỳ đánh giá "2026-09" đã ở trạng thái "LOCKED"
  When Workspace Admin hoặc HR Manager cố gắng gửi lệnh UPDATE hoặc DELETE trực tiếp lên Task_KPI_Score
  Then hệ thống từ chối thao tác với mã lỗi HTTP 403 (KPI_IMMUTABLE_RECORD)
  And giá trị S_task gốc cùng audit_hash không thay đổi

Scenario: TC-KPI-001.3b — Quy trình Adjustment_Request, Maker-Checker và sinh Offset Record
  Given kỳ đánh giá "2026-09" đã ở trạng thái "LOCKED"
  When HR Specialist (Maker) tạo Adjustment_Request với delta_score = +0.50 và reason hợp lệ
  And chính HR Specialist đó cố gắng tự gọi API phê duyệt yêu cầu của mình
  Then hệ thống chặn lại với HTTP 403 (SELF_APPROVAL_PROHIBITED)
  When HR Manager khác (Checker, approver_id != requester_id) phê duyệt Adjustment_Request
  Then hệ thống giữ nguyên bản ghi gốc và sinh mới 1 bản ghi bù trừ (KPI_Adjustment_Offset) +0.50 kèm audit_hash
```
