# Feature: Leadership RAG Heatmap (FR-ANA-001)

**Mô tả:** Bảng điều khiển Ma trận Rủi ro tổng hợp (**Leadership RAG Heatmap**) dành cho Ban Lãnh đạo (`Portfolio Manager / CEO`, `Workspace Admin`) và quản lý dự án (`PM`), tự động tổng hợp điểm rủi ro đa chiều (**Composite Risk Score — CRS**, thang điểm `0–100`) từ tiến độ (`SPI`), ngân sách (`CPI`), điểm nghẽn nhân sự (`Bus Factor = 1`), và kỷ luật quy trình (`WIP Violation Rate` từ Phase 1 `FR-PRJ-002`) để phân loại **RED / AMBER / GREEN** và kích hoạt mô hình điều hành **Management by Exception** khi xuất hiện dự án `RED`.

**Priority:** P1 (High — Must-have)

**Traceability:**
- **BRD Objective:** `OBJ-03/OBJ-GOVERNANCE` (*Strategic Governance — Leadership RAG Heatmap*, kế thừa [`OBJ-03`](../01-business-context/1-BRD.md))
- **Parent BRD Business Rules:** `BR-003` (*Resource overload / conflict alert on Leadership Dashboard*), `BR-005` (*Metric Contracts must use locked formulas*)
- **Feature Business Rules & NFR:** `BL-ANA-001.1`, `BL-ANA-001.2`, `BL-ANA-001.3`, `BL-ANA-001.4`, `NFR-P2-PERF-01`, `NFR-P2-SEC-02`
- **User Stories:** `US-ANA-001`, `US-ANA-002`
- **Test Cases:** `TC-ANA-001.1a`, `TC-ANA-001.1b`, `TC-ANA-001.2a`, `TC-ANA-001.3a`, `TC-ANA-001.3b`, `TC-ANA-001.4a`

**Prerequisites & Liên kết Đặc tả:**
- **Phase 1 Core RBAC, Portfolio & WIP Limit:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md) · [`FR-PRJ-010`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-010_portfolio_multi_project.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md)
- **Phase 2 Upstream Signals & Companion Specs:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`FR-RES-001`](./FR-RES-001_capacity_bus_factor_alert.md) · [`FR-FIN-001`](./FR-FIN-001_financial_evm.md) · [`01_SRS_PHASE2_CONTROL_ANALYTICS.md`](./01_SRS_PHASE2_CONTROL_ANALYTICS.md) · [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-ANA-001.1** | **Composite Risk Score (`CRS` 0–100) & `WIP Violation Rate` Calculation:** Tự động tổng hợp và tính điểm `CRS` (tối đa `100` điểm) cho từng Project dựa trên 4 thành phần cố định: `SPI < 0.8` (`+35`), `CPI < 0.85` (`+35`), `Bus Factor = 1` phát sinh (`+15`), và `WIP Violation Rate > 20%` (`+15`). Hỗ trợ bảo vệ mẫu số `0` cho `WIP Violation Rate` và gắn cờ `INSUFFICIENT_DATA` khi `SPI`/`CPI = N/A`. | `SPI`, `CPI` (`FR-FIN-001`), `Bus Factor = 1` (`FR-RES-001`), WIP transitions & overrides (`FR-PRJ-002`) | `crs_score` (`0..100`), `wip_violation_rate_pct`, `component_breakdown`, `data_quality_flags` | `BL-ANA-001.1`, `BL-ANA-001.3` | Must-have |
| **FR-ANA-001.2** | **RAG Classification Engine (`RED` / `AMBER` / `GREEN`):** Phân loại mức độ rủi ro của từng Project theo ngưỡng cố định: `CRS >= 60` $\rightarrow$ **RED** (Nguy hiểm — Lãnh đạo phải can thiệp), `30 <= CRS < 60` $\rightarrow$ **AMBER** (Cảnh báo — PM tự xử lý), `CRS < 30` $\rightarrow$ **GREEN** (An toàn). | `crs_score` của Project | `rag_status` (`RED` / `AMBER` / `GREEN`), `governance_action` (`MANAGEMENT_BY_EXCEPTION` / `PM_SELF_HANDLE` / `ON_TRACK`) | `BL-ANA-001.2` | Must-have |
| **FR-ANA-001.3** | **Executive RAG Heatmap Matrix & Role-Scoped Visibility:** Hiển thị ma trận RAG Heatmap cấp Workspace/Portfolio gồm các cột Project và 4 chỉ số thành phần (`SPI`, `CPI`, `Bus Factor`, `WIP Violation Rate`) kèm tổng điểm `CRS` và màu RAG. Áp dụng phân quyền phạm vi đọc (`CEO`/`Portfolio Manager`/`Workspace Admin` xem toàn Workspace; `PM` chỉ xem các Project được giao; `Team Member`/`Guest` bị chặn `HTTP 403`) và đảm bảo độ trễ API đọc `p95 <= 300ms` (`NFR-P2-PERF-01`). | `workspace_id`, User JWT role & assigned `project_id[]`, filters (`rag_status`, `sort`) | Danh sách Project RAG Heatmap cells + summary counts (`red_count`, `amber_count`, `green_count`), `p95 <= 300ms` | `BL-ANA-001.4`, `NFR-P2-PERF-01` | Must-have (UI/RBAC) / Should-have (p95 <= 300ms Latency — TC-ANA-001.3b) |
| **FR-ANA-001.4** | **`RED` Escalation Alerting & Risk Breakdown Drill-down:** Khi Project chuyển trạng thái sang **RED** (`CRS >= 60`), hệ thống tự động phát cảnh báo **Management by Exception** (In-app Notification / WebSocket / Email) lên `Portfolio Manager / CEO` và `Workspace Admin` (có chống trùng lặp alert), đồng thời cho phép bấm vào từng ô trên Heatmap để drill-down chi tiết nguyên nhân cộng điểm (Task chậm tiến độ, chi phí vượt `BAC`, Skill Tag có `Bus Factor = 1`, hoặc danh sách sự kiện `WIP Override`). | Sự kiện `CRS` cập nhật (`prev_rag != RED` và `new_rag == RED`), click ô Project trên Heatmap | Bản ghi `Risk_Escalation_Alert`, notification tới Lãnh đạo, và JSON chi tiết `Risk Breakdown` liên kết trực tiếp sang `FR-FIN-001` / `FR-RES-001` | `BL-ANA-001.2` | Should-have |

---

## 2. Business Rules & Formulas

### 2.1 Công thức Composite Risk Score (`CRS`) & Phân loại RAG (Locked Metric Contracts)

1. **Composite Risk Score ($\text{CRS}$, thang điểm `0–100`):**
   $$\text{CRS} = w_{\text{SPI}} + w_{\text{CPI}} + w_{\text{BF}} + w_{\text{WIP}}$$
   trong đó từng thành phần trọng số cố định như sau:
   - **Tiến độ ($\text{SPI}$ từ `FR-FIN-001`):**
     $$w_{\text{SPI}} = \begin{cases} 35, & \text{nếu } \text{SPI} \neq \text{N/A} \text{ và } \text{SPI} < 0.8 \\ 0, & \text{ngược lại (bao gồm } \text{SPI} \ge 0.8 \text{ hoặc } \text{SPI} = \text{N/A)} \end{cases}$$
   - **Ngân sách ($\text{CPI}$ từ `FR-FIN-001`):**
     $$w_{\text{CPI}} = \begin{cases} 35, & \text{nếu } \text{CPI} \neq \text{N/A} \text{ và } \text{CPI} < 0.85 \\ 0, & \text{ngược lại (bao gồm } \text{CPI} \ge 0.85 \text{ hoặc } \text{CPI} = \text{N/A)} \end{cases}$$
   - **Điểm nghẽn nhân sự (`Bus Factor = 1` từ `FR-RES-001`):**
     $$w_{\text{BF}} = \begin{cases} 15, & \text{nếu Project có tối thiểu 1 Skill Tag yêu cầu bị đánh dấu } \text{Bus Factor} = 1 \\ 0, & \text{nếu không phát sinh } \text{Bus Factor} = 1 \end{cases}$$
   - **Kỷ luật quy trình (`WIP Violation Rate` từ Phase 1 `FR-PRJ-002`):**
     $$w_{\text{WIP}} = \begin{cases} 15, & \text{nếu } \text{WIP Violation Rate} > 20\% \\ 0, & \text{nếu } \text{WIP Violation Rate} \le 20\% \end{cases}$$

2. **Công thức `WIP Violation Rate (%)` & Bảo vệ Mẫu số `0`:**
   - Xác định trong cửa sổ đánh giá (Sprint đang `ACTIVE` đối với dự án Scrum, hoặc 30 ngày gần nhất đối với dự án Kanban thuần):
   $$\text{WIP Violation Rate (\%)} = \begin{cases} 0\%, & \text{nếu } N_{\text{transitions}} = 0 \text{ (không có cột cấu hình } \text{wip\_limit} \neq \text{NULL} \text{ hoặc chưa có lượt chuyển trạng thái)} \\ \min\!\left(100.00\%,\; \left(\dfrac{N_{\text{wip\_violations}}}{N_{\text{transitions}}}\right) \times 100\%\right), & \text{ngược lại} \end{cases}$$
   - Trong đó:
     - $N_{\text{wip\_violations}}$: Tổng số lượt **WIP Override (`FR-PRJ-002.4` / `BL-PRJ-002.2`)** và các lượt vi phạm Tier 1 WIP đã lưu phát sinh trên các bước chuyển trạng thái vào các cột có cấu hình `wip_limit != NULL` (các lần kéo thả bị chặn với `HTTP 403` không được cộng vào tử số). Trường hợp phát sinh đồng thời vi phạm gán việc cá nhân (concurrent personal assignment breach) trong cùng cửa sổ đánh giá, tỷ lệ `WIP Violation Rate (%)` được chặn trần ở mức `100.00%` để luôn nằm trong miền `[0.00, 100.00]`.
     - $N_{\text{transitions}}$: Tổng số lượt chuyển trạng thái hợp lệ vào các cột `Workflow_Status` có cấu hình `wip_limit != NULL`.

3. **Ngưỡng Phân loại RAG (Locked Thresholds):**
   $$\text{RAG}(\text{CRS}) = \begin{cases} \textbf{RED}, & \text{nếu } \text{CRS} \ge 60 \quad (\text{Nguy hiểm — Lãnh đạo phải can thiệp: Management by Exception}) \\ \textbf{AMBER}, & \text{nếu } 30 \le \text{CRS} < 60 \quad (\text{Cảnh báo — PM tự xử lý}) \\ \textbf{GREEN}, & \text{nếu } \text{CRS} < 30 \quad (\text{An toàn}) \end{cases}$$

### 2.2 Bảng Quy tắc Nghiệp vụ & Hiệu năng (Business Rules & NFR)

| BR / NFR ID | Rule Name & Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-ANA-001.1** | **Locked CRS Scoring Contract:** Điểm `CRS` (0–100) phải tính bằng đúng 4 trọng số khóa cứng (`SPI < 0.8 -> +35`, `CPI < 0.85 -> +35`, `Bus Factor = 1 -> +15`, `WIP Violation Rate > 20% -> +15`). Nếu `SPI` hoặc `CPI` trả về `N/A` (do `PV = 0` hoặc `AC = 0`), thành phần đó cộng `+0` và gắn cờ `INSUFFICIENT_DATA` thay vì tự ý phạt `+35`. | `FR-ANA-001.1` | `BR-005` |
| **BL-ANA-001.2** | **RAG Classification & Management by Exception:** Phân loại chính xác `RED` ($\text{CRS} \ge 60$), `AMBER` ($30 \le \text{CRS} < 60$), `GREEN` ($\text{CRS} < 30$). Chỉ khi trạng thái Project chuyển vào `RED`, hệ thống mới kích hoạt escalation alert lên `Portfolio Manager / CEO` và `Workspace Admin` (tránh nhiễu thông báo cho Lãnh đạo khi Project ở mức `AMBER` thuộc phạm vi xử lý của `PM`). | `FR-ANA-001.2`, `FR-ANA-001.4` | `BR-003` |
| **BL-ANA-001.3** | **WIP Violation Rate Zero-Denominator Guard:** `WIP Violation Rate (%)` được tính theo `N_wip_violations / N_transitions * 100%` trên các cột có `wip_limit != NULL`. Khi `N_transitions = 0` (dự án chưa cấu hình WIP Limit trên cột nào hoặc chưa có lượt chuyển trạng thái), hệ thống trả về `0%` (an toàn, `+0 pts`), tuyệt đối không gây lỗi chia cho `0`. | `FR-ANA-001.1` | `BR-003` |
| **BL-ANA-001.4** | **Role-Scoped Heatmap Visibility:** `Portfolio Manager / CEO` và `Workspace Admin` nhìn thấy toàn bộ Projects thuộc Workspace hiện hành trên RAG Heatmap. `Project Manager (PM)` chỉ nhìn thấy các Projects mà họ được phân công quản lý/tham gia (theo chuẩn `BL-PRJ-010.4`); không được phép đọc `CRS` của Project ngoài phạm vi. `Team Member` và `Guest / Client` bị chặn hoàn toàn (`HTTP 403`). | `FR-ANA-001.3` | `BR-003` |
| **NFR-P2-PERF-01** | **Read API Latency Target:** API đọc Executive RAG Heatmap (`GET /api/v2/analytics/rag-heatmap`) và Risk Breakdown phải sử dụng Read-Model / Redis Cache cập nhật theo sự kiện để đạt độ trễ **$\text{p95} \le 300\text{ms}$** ngay cả khi Workspace có nhiều dự án hoạt động song song. | `FR-ANA-001.3` | `BR-003` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Scenario / Condition | System Behavior & Handling | Expected Output / HTTP Status |
|---|---|---|---|
| **EC-ANA-01** | **BVA Ngưỡng `SPI` (`0.80` vs `0.79`):** So sánh giá trị biên chính xác tại `SPI = 0.80` và `SPI = 0.79` (các chỉ số khác an toàn). | Quy tắc là `SPI < 0.8`: Tại `SPI = 0.80` $\rightarrow$ không cộng (`+0 pts`, `CRS = 0`, `GREEN`). Tại `SPI = 0.79` $\rightarrow$ cộng `+35 pts` (`CRS = 35`, `AMBER`). | `0.80 -> +0 (GREEN)`; `0.79 -> +35 (AMBER)` |
| **EC-ANA-02** | **BVA Ngưỡng `CPI` (`0.85` vs `0.84`):** So sánh giá trị biên chính xác tại `CPI = 0.85` và `CPI = 0.84` (các chỉ số khác an toàn). | Quy tắc là `CPI < 0.85`: Tại `CPI = 0.85` $\rightarrow$ không cộng (`+0 pts`, `CRS = 0`, `GREEN`). Tại `CPI = 0.84` $\rightarrow$ cộng `+35 pts` (`CRS = 35`, `AMBER`). | `0.85 -> +0 (GREEN)`; `0.84 -> +35 (AMBER)` |
| **EC-ANA-03** | **BVA Ngưỡng `WIP Violation Rate` (`20.0%` vs `20.1%`):** VD: `2 / 10` transitions (`20.0%`) so với `201 / 1000` (`20.1%`). | Quy tắc là `> 20%`: Tại `20.0%` $\rightarrow$ không cộng (`+0 pts`). Tại `20.1%` $\rightarrow$ cộng `+15 pts`. | `20.0% -> +0`; `20.1% -> +15` |
| **EC-ANA-04** | **BVA Ngưỡng Phân loại RAG (`CRS` = `29`, `30`, `59`, `60`):** Kiểm tra chuyển màu tại các điểm ranh giới. | - `CRS = 15` hoặc `29` (`< 30`): **GREEN**<br/>- `CRS = 30` (VD: `Bus Factor = 1` `+15` + `WIP > 20%` `+15` = `30`) hoặc `50` (`SPI < 0.8` `+35` + `Bus Factor = 1` `+15` = `50`) hoặc `59` (`30 <= CRS < 60`): **AMBER**<br/>- `CRS = 60` (`>= 60`) trở lên (VD: `SPI < 0.8` `+35` + `CPI < 0.85` `+35` = `70`, `RED`): **RED** | `29 -> GREEN`; `30, 50, 59 -> AMBER`; `60, 70 -> RED` |
| **EC-ANA-05** | **Dự án mới chưa có dữ liệu tài chính (`SPI = N/A` hoặc `CPI = N/A`):** `PV = 0` hoặc `AC = 0` từ `FR-FIN-001`. | Không ép `N/A` thành `0.0` và **không** cộng `+35` giả tạo. Thành phần tương ứng nhận `+0 pts`, đồng thời ô Project trên Heatmap hiển thị badge `INSUFFICIENT_DATA` (`Chưa đủ dữ liệu EVM`) để Lãnh đạo không hiểu nhầm là `GREEN` hoàn hảo. | `HTTP 200`, `data_quality_flags: ["INSUFFICIENT_DATA"]`, `w_spi = 0`, `w_cpi = 0` |
| **EC-ANA-06** | **Dự án chưa cấu hình WIP Limit hoặc `N_transitions = 0`:** Board không có cột nào đặt `wip_limit != NULL` hoặc Sprint mới mở chưa có chuyển trạng thái. | Zero-Denominator Guard: đặt `WIP Violation Rate = 0.0%`, cộng `+0 pts`, gắn metadata `wip_tracking_active = false` nếu chưa có cột nào bật WIP Limit. | `HTTP 200`, `wip_violation_rate_pct: 0.0`, `w_wip: 0` |
| **EC-ANA-07** | **Phạm vi hiển thị theo Role (`PM` vs `CEO/Admin` vs `Member/Guest`):** `PM` quản lý 2/10 Projects trong Workspace mở Heatmap; `Member` hoặc `Guest` gọi API Heatmap. | `PM` chỉ nhận mảng 2 Projects được giao (`scoped_to_assigned_projects = true`), các Project khác bị lọc bỏ hoàn toàn ở query layer. `PM` cố truy cập drill-down của Project không tham gia $\rightarrow$ `HTTP 403`. `Team Member` / `Guest` gọi API Heatmap $\rightarrow$ `HTTP 403`. | `PM (assigned): 200 (2 items)`; `PM (unassigned drill-down) / Member / Guest: HTTP 403` |
| **EC-ANA-08** | **Chống bão thông báo `RED` Escalation (Alert Deduplication):** Project đã ở trạng thái `RED` (`CRS = 70`), sau đó một Task mới làm `CRS` tăng lên `85` trong cùng Sprint. | Chỉ bắn escalation alert mới khi chuyển trạng thái (`prev_rag != RED && new_rag == RED`) hoặc khi mức rủi ro duy trì `RED` vượt quá cửa sổ cooldown (`24h`) chưa được acknowledge, tránh spam hộp thư của `CEO`. | Idempotent escalation (`1 active alert per transition`) |

---

## 4. Data Contract & Data Structure

### 4.1 Database Entities

#### Entity 1: `Project_Risk_Snapshot` (Cached Read-Model + History)
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `risk_snapshot_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` (Multi-tenant isolation per `FR-PRJ-000`) |
| `project_id` | UUID | Yes | Foreign Key $\rightarrow$ `Project` |
| `sprint_id` | UUID | No | Foreign Key $\rightarrow$ `Sprint` (Nullable cho Kanban thuần) |
| `spi_value` | Decimal(8,4) | No | Giá trị `SPI` từ `FR-FIN-001` (`NULL` nếu `N/A`) |
| `cpi_value` | Decimal(8,4) | No | Giá trị `CPI` từ `FR-FIN-001` (`NULL` nếu `N/A`) |
| `bus_factor_one_count` | Integer | Yes | Số Skill Tags có `Bus Factor = 1` từ `FR-RES-001` (`>= 0`) |
| `wip_violations_count` | Integer | Yes | Tử số $N_{\text{wip\_violations}}$ trong cửa sổ đánh giá (`>= 0`) |
| `wip_transitions_count` | Integer | Yes | Mẫu số $N_{\text{transitions}}$ trong cửa sổ đánh giá (`>= 0`) |
| `wip_violation_rate_pct` | Decimal(6,2) | Yes | Bounded `0.00..100.00` (`0.00` nếu `wip_transitions_count = 0`; capped `100.00` nếu kèm concurrent personal WIP breaches) |
| `w_spi` | SmallInt | Yes | `0` hoặc `35` |
| `w_cpi` | SmallInt | Yes | `0` hoặc `35` |
| `w_bus_factor` | SmallInt | Yes | `0` hoặc `15` |
| `w_wip` | SmallInt | Yes | `0` hoặc `15` |
| `crs_score` | SmallInt | Yes | Tổng `0..100` (`w_spi + w_cpi + w_bus_factor + w_wip`) |
| `rag_status` | Enum | Yes | `RED`, `AMBER`, `GREEN` |
| `data_quality_flags` | JSONB | Yes | Mảng cờ (VD: `["INSUFFICIENT_DATA"]`, `[]`) |
| `computed_at` | Timestamp | Yes | UTC timestamp |
| `version` | Integer | Yes | OCC / Cache Sequence Version (`>= 1`) |

#### Entity 2: `Risk_Escalation_Alert`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `alert_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` |
| `project_id` | UUID | Yes | Foreign Key $\rightarrow$ `Project` |
| `risk_snapshot_id` | UUID | Yes | Foreign Key $\rightarrow$ `Project_Risk_Snapshot` |
| `previous_rag` | Enum | No | `GREEN`, `AMBER`, `RED`, `NULL` |
| `new_rag` | Enum | Yes | `RED` (Chỉ escalate khi chạm `RED`) |
| `crs_score` | SmallInt | Yes | `>= 60` |
| `trigger_reasons` | JSONB | Yes | Danh sách yếu tố cộng điểm (`["SPI < 0.8 (+35)", "CPI < 0.85 (+35)"]`) |
| `status` | Enum | Yes | `OPEN`, `ACKNOWLEDGED`, `RESOLVED` |
| `acknowledged_by` | UUID | No | Foreign Key $\rightarrow$ `User` |
| `created_at` | Timestamp | Yes | UTC timestamp |
| `version` | Integer | Yes | OCC Version (`>= 1`) |

### 4.2 API & Event Payload Contracts

#### Contract 1: `GET /api/v2/analytics/rag-heatmap?workspace_id={uuid}&rag_filter={ALL|RED|AMBER|GREEN}`
Response Payload (`HTTP 200 OK`, served via Cache `p95 <= 300ms`):
```json
{
  "workspace_id": "ws-001",
  "scope": "WORKSPACE_WIDE",
  "generated_at": "2026-09-20T10:15:00Z",
  "summary": {
    "total_projects": 3,
    "red_count": 1,
    "amber_count": 1,
    "green_count": 1
  },
  "projects": [
    {
      "project_id": "prj-alpha-01",
      "project_name": "OmniMer Core Platform",
      "crs_score": 85,
      "rag_status": "RED",
      "governance_action": "MANAGEMENT_BY_EXCEPTION",
      "data_quality_flags": [],
      "dimensions": {
        "spi": { "value": 0.75, "threshold": 0.80, "points": 35, "breached": true },
        "cpi": { "value": 0.82, "threshold": 0.85, "points": 35, "breached": true },
        "bus_factor": { "bus_factor_one_count": 1, "points": 15, "breached": true },
        "wip_violation_rate": { "value_pct": 10.0, "threshold_pct": 20.0, "points": 0, "breached": false }
      }
    },
    {
      "project_id": "prj-beta-02",
      "project_name": "Mobile Sync Gateway",
      "crs_score": 30,
      "rag_status": "AMBER",
      "governance_action": "PM_SELF_HANDLE",
      "data_quality_flags": [],
      "dimensions": {
        "spi": { "value": 0.92, "threshold": 0.80, "points": 0, "breached": false },
        "cpi": { "value": 0.95, "threshold": 0.85, "points": 0, "breached": false },
        "bus_factor": { "bus_factor_one_count": 1, "points": 15, "breached": true },
        "wip_violation_rate": { "value_pct": 25.0, "threshold_pct": 20.0, "points": 15, "breached": true }
      }
    },
    {
      "project_id": "prj-gamma-03",
      "project_name": "Portal Onboarding",
      "crs_score": 0,
      "rag_status": "GREEN",
      "governance_action": "ON_TRACK",
      "data_quality_flags": ["INSUFFICIENT_DATA"],
      "dimensions": {
        "spi": { "value": null, "display": "N/A", "threshold": 0.80, "points": 0, "breached": false },
        "cpi": { "value": null, "display": "N/A", "threshold": 0.85, "points": 0, "breached": false },
        "bus_factor": { "bus_factor_one_count": 0, "points": 0, "breached": false },
        "wip_violation_rate": { "value_pct": 0.0, "threshold_pct": 20.0, "points": 0, "breached": false }
      }
    }
  ]
}
```

#### Contract 2: `GET /api/v2/analytics/projects/{project_id}/risk-breakdown` (Drill-down)
Response Payload (`HTTP 200 OK`):
```json
{
  "project_id": "prj-alpha-01",
  "crs_score": 85,
  "rag_status": "RED",
  "breakdown_links": {
    "evm_dashboard_url": "/api/v2/projects/prj-alpha-01/evm/dashboard",
    "resource_risk_url": "/api/v2/workspaces/ws-001/resources/risk-feed?project_id=prj-alpha-01",
    "wip_audit_url": "/api/v2/projects/prj-alpha-01/workflow/wip-overrides"
  },
  "active_escalations": [
    {
      "alert_id": "alt-9001",
      "status": "OPEN",
      "trigger_reasons": [
        "SPI = 0.75 (< 0.80) [+35 pts]",
        "CPI = 0.82 (< 0.85) [+35 pts]",
        "Bus Factor = 1 on Skill 'DevOps' [+15 pts]"
      ],
      "created_at": "2026-09-20T10:14:55Z"
    }
  ]
}
```

#### Contract 3: WebSocket Event `RAG_RED_ESCALATION` (`FR-PRJ-000` Message Frame)
```json
{
  "event_type": "RAG_RED_ESCALATION",
  "room_id": "ws-001:executive-radar",
  "actor_id": "system-analytics-engine",
  "payload": {
    "alert_id": "alt-9001",
    "project_id": "prj-alpha-01",
    "previous_rag": "AMBER",
    "new_rag": "RED",
    "crs_score": 85
  },
  "timestamp": "2026-09-20T10:14:55Z",
  "sequence_id": 2048
}
```

---

## 5. RBAC & Permissions Matrix

Kế thừa phân quyền chuẩn Phase 1 (`FR-PRJ-000`, `BL-PRJ-010.4`) và phân quyền điều hành Phase 2:

| Thao Tác / Quyền Truy Cập (`FR-ANA-001`) | Workspace Admin | Portfolio Manager / CEO | Project Manager (PM) | Resource Manager | HR Manager / HR Specialist | Team Member | Guest / Client |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Xem Executive RAG Heatmap toàn Workspace | ✅ | ✅ *(Read-only)* | ❌ *(Chỉ thấy Project được giao)* | ❌ *(Chỉ xem Risk nguồn lực qua `FR-RES-001`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Xem RAG Heatmap & `CRS` của Project được giao | ✅ | ✅ | ✅ *(Assigned projects only)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Drill-down chi tiết Risk Breakdown (`SPI`, `CPI`, `Bus Factor`, `WIP`) | ✅ *(All)* | ✅ *(All)* | ✅ *(Assigned projects; `Hourly Rate` vẫn masked theo `BL-FIN-001.4`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Nhận thông báo Escalation `RED` (`CRS >= 60`) | ✅ | ✅ | ❌ *(Nhận push Escalation RED chỉ gửi tới CEO & Workspace Admin; PM tự xử lý AMBER và xem trạng thái RED trên Dashboard dự án phụ trách)* | ❌ | ❌ | ❌ | ❌ |
| Acknowledge `Risk_Escalation_Alert` (`RED`) | ✅ | ✅ | ❌ *(Chỉ Lãnh đạo / Admin xác nhận can thiệp)* | ❌ | ❌ | ❌ | ❌ |
| Tự ý thay đổi trọng số `CRS` (`35/35/15/15`) hoặc ngưỡng RAG | ❌ *(Hardcoded Metric Contract)* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1 Sequence Diagram: Tải Executive RAG Heatmap (`p95 <= 300ms`) & `RED` Escalation

```mermaid
sequenceDiagram
    autonumber
    actor Leader as "Portfolio Manager / CEO hoặc PM"
    participant Client as "Web Client"
    participant API as "Analytics API"
    participant Auth as "RBAC & Scope Filter"
    participant Cache as "Redis Read-Model Cache"
    participant DB as "Analytics DB"
    participant WS as "WebSocket / Notification"

    Leader->>Client: "Mở màn hình Leadership RAG Heatmap"
    Client->>API: "GET /api/v2/analytics/rag-heatmap"
    API->>Auth: "Xác thực workspace_id & RBAC Role"

    alt "User là Team Member hoặc Guest"
        Auth-->>API: "403 Forbidden (ACCESS_DENIED)"
        API-->>Client: "HTTP 403 Forbidden"
        Client-->>Leader: "Từ chối truy cập Leadership Dashboard"
    else "Có quyền (CEO/Admin = All Projects; PM = Assigned Projects)"
        Auth-->>API: "Authorized (allowed_project_ids)"
        API->>Cache: "Đọc Project_Risk_Snapshot theo workspace_id"

        alt "Cache Hit (đáp ứng p95 <= 300ms)"
            Cache-->>API: "Cached Risk Snapshots"
        else "Cache Miss (làm mới snapshot)"
            Cache-->>API: "Miss"
            API->>DB: "Truy vấn Project_Risk_Snapshot lọc theo workspace_id & allowed_project_ids"
            DB-->>API: "Danh sách Snapshots"
            API->>Cache: "Nạp lại Redis Cache (TTL ngắn + Event Invalidation)"
        end

        API-->>Client: "HTTP 200 OK (Heatmap Matrix + CRS + RAG Colors)"
        Client-->>Leader: "Hiển thị Heatmap RED / AMBER / GREEN"
    end

    Note over API,WS: "Luồng cập nhật bất đồng bộ khi có sự kiện EVM / Bus Factor / WIP Override"
    API->>API: "Tính lại CRS (SPI<0.8:+35, CPI<0.85:+35, BF=1:+15, WIP>20%:+15)"
    alt "prev_rag != RED và CRS >= 60 (Chuyển sang RED)"
        API->>DB: "Tạo Risk_Escalation_Alert (status = OPEN)"
        API->>WS: "Publish RAG_RED_ESCALATION tới CEO / Workspace Admin"
    else "CRS < 60 hoặc đã RED từ trước"
        API->>Cache: "Cập nhật Snapshot Cache (không spam alert)"
    end
```

### 6.2 Flowchart: Logic Tính `CRS`, Bảo vệ Biên & Phân loại RAG

```mermaid
flowchart TD
    A["Start: Thu thập tín hiệu Project"] --> B{"Kiểm tra SPI từ FR-FIN-001"}
    B -- "SPI == N/A (PV = 0)" --> B1["Cộng +0 pts & gắn cờ INSUFFICIENT_DATA"]
    B -- "SPI < 0.8" --> B2["Cộng +35 pts"]
    B -- "SPI >= 0.8" --> B3["Cộng +0 pts"]

    B1 --> C{"Kiểm tra CPI từ FR-FIN-001"}
    B2 --> C
    B3 --> C

    C -- "CPI == N/A (AC = 0)" --> C1["Cộng +0 pts & gắn cờ INSUFFICIENT_DATA"]
    C -- "CPI < 0.85" --> C2["Cộng +35 pts"]
    C -- "CPI >= 0.85" --> C3["Cộng +0 pts"]

    C1 --> D{"Kiểm tra Bus Factor = 1 (FR-RES-001)"}
    C2 --> D
    C3 --> D

    D -- "Phát sinh >= 1 Skill Tag có Bus Factor = 1" --> D1["Cộng +15 pts"]
    D -- "Không phát sinh" --> D2["Cộng +0 pts"]

    D1 --> E{"Kiểm tra N_transitions (FR-PRJ-002)"}
    D2 --> E

    E -- "N_transitions == 0" --> E1["WIP Violation Rate = 0%, cộng +0 pts"]
    E -- "N_transitions > 0" --> E2{"WIP Violation Rate > 20%?"}
    E2 -- "Đúng (> 20.0%)" --> E3["Cộng +15 pts"]
    E2 -- "Sai (<= 20.0%)" --> E4["Cộng +0 pts"]

    E1 --> F["Tổng hợp CRS = w_SPI + w_CPI + w_BF + w_WIP (0..100)"]
    E3 --> F
    E4 --> F

    F --> G{"Phân loại RAG theo CRS"}
    G -- "CRS >= 60" --> R["RED: Nguy hiểm (Management by Exception -> Escalate Lãnh đạo)"]
    G -- "30 <= CRS < 60" --> AM["AMBER: Cảnh báo (PM tự xử lý)"]
    G -- "CRS < 30" --> GR["GREEN: An toàn"]
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### US-ANA-001: Bảng màu Rủi ro Tổng hợp (`CRS` & Leadership RAG Heatmap)
**Là** Portfolio Manager / CEO (hoặc Workspace Admin),
**Tôi muốn** xem bảng ma trận RAG Heatmap hiển thị mức độ rủi ro tổng hợp (`CRS` 0–100) của toàn bộ các dự án trong Workspace trên một màn hình duy nhất,
**Để** nắm bắt tức thì sức khỏe tổng thể về tiến độ, ngân sách, nhân sự và kỷ luật WIP mà không phải kiểm tra thủ công từng dự án.

**Acceptance Criteria (Gherkin):**
```gherkin
# Happy Path — CRS Calculation & RED/AMBER/GREEN Classification (TC-ANA-001.1a, TC-ANA-001.2a)
Scenario: Tính chính xác CRS và phân loại RED, AMBER, GREEN cho nhiều dự án
  Given Workspace "OmniMer" có 3 dự án đang hoạt động:
    | Project | SPI | CPI | Bus Factor = 1 | WIP Violation Rate |
    | Project A | 0.75 | 0.82 | Có (1 skill) | 10.0% |
    | Project B | 0.92 | 0.95 | Có (1 skill) | 25.0% |
    | Project C | 1.05 | 1.02 | Không | 15.0% |
  When Portfolio Manager / CEO mở màn hình "Leadership RAG Heatmap"
  Then Project A có CRS = 85 (35 + 35 + 15 + 0) và hiển thị trạng thái RED (>= 60)
  And Project B có CRS = 30 (0 + 0 + 15 + 15) và hiển thị trạng thái AMBER (30..59)
  And Project C có CRS = 0 và hiển thị trạng thái GREEN (< 30)

# BVA Thresholds Check (TC-ANA-001.1a, TC-ANA-001.1b)
Scenario: Kiểm tra chính xác các giá trị biên của SPI, CPI, WIP Violation Rate và ngưỡng CRS
  Given Project X có SPI = 0.80, CPI = 0.85, không có Bus Factor = 1, và WIP Violation Rate = 20.0% (2/10 transitions)
  When hệ thống tính điểm CRS cho Project X
  Then CRS = 0 (không có thành phần nào bị phạt) và trạng thái là GREEN
  When SPI giảm xuống 0.79 (các chỉ số khác giữ nguyên)
  Then CRS = 35 (+35 pts từ SPI < 0.8) và trạng thái chuyển sang AMBER
  When CPI giảm tiếp xuống 0.84 (với SPI = 0.79)
  Then CRS = 70 (+35 pts từ CPI < 0.85) và trạng thái chuyển sang RED
  Given Project Y có SPI = 1.0, CPI = 1.0, không có Bus Factor = 1, và WIP Violation Rate = 20.1% (201/1000 transitions)
  When hệ thống tính điểm CRS cho Project Y
  Then w_wip = 15 (CRS = 15, GREEN)

# Zero-Denominator & INSUFFICIENT_DATA Guard (TC-ANA-001.1b)
Scenario: Dự án mới có SPI/CPI = N/A và không có WIP transitions không bị phạt sai và không lỗi chia 0
  Given Project Z mới khởi tạo có PV = 0 (SPI = N/A), AC = 0 (CPI = N/A), không có Bus Factor = 1, và N_transitions = 0 (chưa cấu hình wip_limit)
  When hệ thống tính CRS cho Project Z
  Then WIP Violation Rate = 0.0% (không lỗi chia 0)
  And SPI/CPI = N/A đóng góp +0 pts (không bị phạt +35 pts giả tạo)
  And Project Z hiển thị CRS = 0 kèm cờ "INSUFFICIENT_DATA"

# Role-Scoped Visibility & Performance NFR-P2-PERF-01 (TC-ANA-001.3a, TC-ANA-001.3b)
Scenario: Kiểm soát phạm vi hiển thị theo vai trò và đảm bảo hiệu năng đọc p95 <= 300ms
  Given Workspace có 10 dự án, trong đó PM "An" chỉ được phân công quản lý 2 dự án
  When PM "An" gọi API GET /api/v2/analytics/rag-heatmap
  Then API trả về HTTP 200 chỉ chứa đúng 2 dự án của PM "An" với thời gian phản hồi p95 <= 300ms
  When Team Member hoặc Guest gọi API GET /api/v2/analytics/rag-heatmap
  Then hệ thống từ chối và trả về HTTP 403 Forbidden
```

---

### US-ANA-002: Cảnh báo `RED` Escalation (Management by Exception) & Risk Breakdown Drill-down
**Là** Portfolio Manager / CEO,
**Tôi muốn** nhận cảnh báo tự động ngay khi một dự án chuyển sang vùng **Đỏ** (`CRS >= 60`) và bấm vào ô dự án trên Heatmap để xem chi tiết nguyên nhân rủi ro,
**Để** can thiệp kịp thời vào đúng dự án khủng hoảng theo nguyên tắc **Management by Exception** mà không bị quá tải bởi các cảnh báo cấp `AMBER` do PM tự xử lý.

**Acceptance Criteria (Gherkin):**
```gherkin
# RED Escalation & Drill-down (TC-ANA-001.4a)
Scenario: Kích hoạt Escalation khi Project chạm ngưỡng RED (CRS >= 60) và hỗ trợ Drill-down
  Given Project "OmniMer Core" đang ở trạng thái AMBER (CRS = 50: SPI = 0.78 [+35], Bus Factor = 1 [+15])
  When cập nhật mới từ FR-FIN-001 làm CPI giảm xuống 0.83 (< 0.85, cộng thêm +35 pts -> tổng CRS = 85 >= 60)
  Then trạng thái RAG của Project chuyển sang RED
  And hệ thống tạo 1 bản ghi Risk_Escalation_Alert (status = OPEN) và gửi thông báo tới Portfolio Manager / CEO và Workspace Admin
  When Portfolio Manager / CEO click vào ô RED của Project "OmniMer Core" trên Heatmap
  Then màn hình Drill-down hiển thị đầy đủ 3 nguyên nhân cộng điểm (SPI = 0.78, CPI = 0.83, Bus Factor = 1) và link điều hướng nhanh sang Financial EVM và Resource Risk

# Non-Escalation on AMBER & Alert Deduplication (TC-ANA-001.4a)
Scenario: Không escalate lên CEO khi Project ở mức AMBER và không gửi trùng alert khi đã RED
  Given Project "Mobile Sync" chuyển từ GREEN (CRS = 15) sang AMBER (CRS = 45)
  Then hệ thống cập nhật màu AMBER trên Heatmap cho PM tự xử lý và KHÔNG phát sự kiện RAG_RED_ESCALATION lên CEO
  Given Project "OmniMer Core" đã ở trạng thái RED với Risk_Escalation_Alert đang OPEN
  When WIP Violation Rate vượt 20% làm CRS tăng từ 85 lên 100 trong cùng trạng thái RED
  Then hệ thống cập nhật CRS = 100 trên Heatmap nhưng KHÔNG tạo bản ghi alert trùng lặp
```
