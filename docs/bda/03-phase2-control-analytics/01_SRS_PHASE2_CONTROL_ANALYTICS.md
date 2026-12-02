<!--
  name: 01_SRS_PHASE2_CONTROL_ANALYTICS.md
  description: Master Software Requirements Specification (SRS) for OmniMer Phase 2: Control & Analytics (FR-KPI-001, FR-RES-001, FR-FIN-001, FR-ANA-001).
-->

# Software Requirements Specification (SRS) — Phase 2: Control & Analytics

> **Document Name:** `01_SRS_PHASE2_CONTROL_ANALYTICS` (Phase 2 Master Specification)  
> **Description:** Tài liệu Đặc tả Yêu cầu Phần mềm toàn diện cho phân hệ **Phase 2: Control & Analytics** của **OmniMer Enterprise PMIS**, bao gồm: Động cơ Chấm điểm KPI Chống Gian lận & Đồng bộ HRM (`FR-KPI-001` / Global Ref `FR-KPI-002`), Kiểm soát Quá tải Nguồn lực 2 Tầng & Cảnh báo `Bus Factor = 1` (`FR-RES-001`), Quản trị Tài chính Earned Value Management & Phát hiện Thiếu Timesheet `EC-01` (`FR-FIN-001`), và Ma trận Rủi ro Lãnh đạo RAG Heatmap (`FR-ANA-001`).  
> **Reference Standard:** IEEE Std 830-1998 · INVEST · ISO/IEC 25010 · RFC 7807 · RFC 4180  
> **Project:** OmniMer Enterprise PMIS (`omnimer_team`) · **Phase:** 2 (Control & Analytics)  
> **Prerequisites (Phase 1 Baselines ✅):** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-010`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-010_portfolio_multi_project.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) · [`FR-PRJ-012`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) · [`FR-PRJ-014`](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-014_time_tracking.md)  
> **RTM Companion:** [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv) *(25 atomic trace rows: `OBJ -> BR -> FR -> US -> TC`)*  
> **Trạng thái:** `PRODUCTION SPEC` *(Khóa 100% công thức, trọng số, ngưỡng BVA và mã truy vết theo phiên `/grill-me`)*

---

## 1. Giới Thiệu & Phạm Vi (Introduction & Scope)

### 1.1 Mục Đích (Purpose)
Tài liệu SRS này là hợp đồng đặc tả kỹ thuật và nghiệp vụ thống nhất giữa đội ngũ BA/PO, Backend (`backend_otm/project_core`), Frontend (`frontend_otm/website_otm`), DevOps và QA/QC cho **Phase 2: Control & Analytics**.

Nếu Phase 1 (`OmniProject Core`) xây dựng hạ tầng thực thi công việc (Organization/Workspace, Multi-tenancy, Kanban/WIP Limit, Scrum Sprint, Time Tracking, Capacity/Leave và Portfolio), thì Phase 2 nâng cấp hệ thống lên **tầng kiểm soát điều hành doanh nghiệp (Enterprise Governance & Control Layer)** với 4 trụ cột:
1. **Minh bạch hóa Hiệu suất Nhân sự (`FR-KPI-001`):** Tự động tính điểm KPI Task ($S_{task}$) theo Metric Contract khóa cứng, bảo vệ bất biến lịch sử điểm đã chốt (`BL-KPI-001.1`), áp dụng quy trình bù trừ **Maker-Checker** và đồng bộ mã hóa **AES-256-GCM** sang hệ thống HRM/Payroll.
2. **Bảo vệ Nguồn lực & Tri thức (`FR-RES-001`):** Kết hợp kiểm soát quá tải **2 tầng** (WIP Limit tức thời từ Phase 1 + Workload `> 1.1x` Velocity trung bình 3 Sprint) và cảnh báo sớm điểm nghẽn kỹ năng đơn lẻ (`Bus Factor = 1`).
3. **Kiểm soát Tài chính Thời gian thực (`FR-FIN-001`):** Đo lường giá trị thu được (`EV`), chi phí nhân công thực tế (`AC` theo `Hourly Rate` hiệu lực ngày), các chỉ số `SPI`/`CPI`/`EAC`, bảo vệ ranh giới bảo mật lương và cảnh báo thiếu timesheet (`EC-01`).
4. **Quản trị theo Ngoại lệ (`FR-ANA-001`):** Tổng hợp **Composite Risk Score (`CRS` 0–100)** thành bản đồ nhiệt **RAG Heatmap** (`RED` / `AMBER` / `GREEN`) để Ban Lãnh đạo can thiệp đúng các dự án chạm ngưỡng nguy hiểm (`CRS >= 60`).

### 1.2 Bảng Đối Soát 4 Phân Hệ FR (Alignment Table)

| Phân Hệ Chức Năng | Mã FR Chính | Global RTM / BRD Alignment | Các Tính Năng Con (16 Sub-FRs) | User Stories (`9 US`) | Tài Liệu Đặc Tả Chi Tiết | Ưu Tiên |
|---|---|---|---|---|---|---|
| **Scoring Engine & HRM Sync** | `FR-KPI-001` *(gồm Global RTM Ref `FR-KPI-002` tại `001.4`)* | `OBJ-03/OBJ-PERFORMANCE` · `BR-005` | `FR-KPI-001.1` (`S_task`), `FR-KPI-001.2` (Scorecard & `audit_hash`), `FR-KPI-001.3` (Immutable Log & Maker-Checker Offset), `FR-KPI-001.4` (Outbound HRM Sync) | `US-KPI-001`, `US-KPI-002`, `US-KPI-003` | [`FR-KPI-001_scoring_engine_hrm_sync.md`](./FR-KPI-001_scoring_engine_hrm_sync.md) | **Must-have** (`001.1..001.3`)<br/>**Should-have** (`001.4`) |
| **Capacity & Bus Factor Alert** | `FR-RES-001` | `OBJ-03/OBJ-RESOURCING` · `BR-003` | `FR-RES-001.1` (Tier 1 WIP), `FR-RES-001.2` (Tier 2 Sprint Overload), `FR-RES-001.3` (Skill Tag & `Bus Factor = 1`), `FR-RES-001.4` (Risk Feed & Resolution) | `US-RES-001`, `US-RES-002` | [`FR-RES-001_capacity_bus_factor_alert.md`](./FR-RES-001_capacity_bus_factor_alert.md) | **Must-have** (`001.1..001.3`)<br/>**Should-have** (`001.4`) |
| **Financial EVM** | `FR-FIN-001` | `OBJ-03/OBJ-FINANCIAL` · `BR-005` | `FR-FIN-001.1` (`BAC`/`PV` & Effective-Dated `Hourly Rate`), `FR-FIN-001.2` (`EV`/`AC`/`SPI`/`CPI`/`EAC`), `FR-FIN-001.3` (Burn Rate & Red `CPI < 1.0`), `FR-FIN-001.4` (`EC-01` Warning) | `US-FIN-001`, `US-FIN-002` | [`FR-FIN-001_financial_evm.md`](./FR-FIN-001_financial_evm.md) | **Must-have** (`001.1..001.4`) |
| **Leadership RAG Heatmap** | `FR-ANA-001` | `OBJ-03/OBJ-GOVERNANCE` · `BR-003`, `BR-005` | `FR-ANA-001.1` (`CRS` 0–100 & `WIP Violation Rate`), `FR-ANA-001.2` (RAG Classification), `FR-ANA-001.3` (Heatmap Matrix & RBAC), `FR-ANA-001.4` (`RED` Escalation & Drill-down) | `US-ANA-001`, `US-ANA-002` | [`FR-ANA-001_leadership_rag_heatmap.md`](./FR-ANA-001_leadership_rag_heatmap.md) | **Must-have** (`001.1..001.3`)<br/>**Should-have** (`001.3b/001.4`) |

### 1.3 Định Nghĩa & Thuật Ngữ (Definitions Summary)

Toàn bộ định nghĩa chuẩn hóa được duy trì tập trung tại [**00_domain_terminology.md**](./00_domain_terminology.md). Tóm tắt các khái niệm nền tảng dùng xuyên suốt SRS:

| Thuật Ngữ | Định Nghĩa Chuẩn Hóa |
|---|---|
| **Root Task** | Task cấp cao nhất có `parent_task_id IS NULL`. Để chống đếm trùng Subtasks (`parent_task_id IS NOT NULL`), mọi phép tính `S_task`, `Workload`, `Velocity_TB_3_Sprint`, `EV`, và `wip_violation_count` **chỉ tính trên Root Tasks**. |
| **Metric Contract (`BR-005`)** | Công thức toán học khóa cứng (hardcoded) ở tầng hệ thống; team dự án không được tự ý thay đổi hệ số/trọng số để làm đẹp báo cáo. |
| **$S_{task}$ & $C_{wip}$** | Điểm KPI của một Root Task hoàn thành (`DONE`), kết hợp $W_{size}$ với $C_{ontime}$ ($0.5$), $C_{quality}$ ($0.3$), và hệ số tuân thủ WIP từ Phase 1 $C_{wip}$ ($0.2$). |
| **`Adjustment_Request` & `Offset Record`** | Yêu cầu điều chỉnh điểm sau khi kỳ KPI đã khóa (`LOCKED`/`APPROVED`/`SYNCED`), bắt buộc đi qua kiểm duyệt chéo **Maker-Checker** (`requester_id != approver_id`) để sinh bản ghi bù trừ `KPI_Adjustment_Offset` (append-only) thay vì sửa bản ghi gốc. |
| **Two-Tier Capacity Overload** | Mô hình kiểm soát tải 2 tầng: **Tầng 1** (Real-time WIP Limit từ `FR-PRJ-002`) và **Tầng 2** (Sprint `Workload > Velocity_TB_3_Sprint * 1.1` $\rightarrow$ Red Alert). |
| **`Bus Factor = 1`** | Cảnh báo rủi ro màu Vàng (`AMBER`) khi một Task yêu cầu Skill Tag mà Project chỉ có đúng **1** thành viên `ACTIVE` sở hữu Skill Tag đó. |
| **EVM (`BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC`)** | Bộ chỉ số Quản trị Giá trị Đạt được đo tiến độ (`SPI = EV/PV`), chi phí (`CPI = EV/AC`) và dự báo tổng chi phí (`EAC = BAC/CPI`). |
| **Edge Case `EC-01`** | Cảnh báo màu Vàng (`AMBER/YELLOW`) khi `Logged hours < 80% Expected hours của Sprint` để chặn bẫy `CPI` cao ảo do quên log timesheet. |
| **`CRS` & RAG Heatmap** | Điểm Rủi ro Tổng hợp (`0–100`) từ 4 tín hiệu (`SPI < 0.8` `+35`, `CPI < 0.85` `+35`, `Bus Factor = 1` `+15`, `WIP Violation Rate > 20%` `+15`), phân loại thành `RED` ($\ge 60$), `AMBER` ($30\text{–}59$), `GREEN` ($< 30$). |

### 1.4 Tích Hợp Phase 1 & Quyết Định Thiết Kế (`DD-P2-*`)

Các quyết định thiết kế dưới đây chốt thống nhất các điểm giao thoa giữa Phase 1 (`02-phase1-omniproject`) và đặc tả hợp nhất gốc [`PHASE2_CONTROL_ANALYTICS_MERGED.md`](./PHASE2_CONTROL_ANALYTICS_MERGED.md):

| Mã Quyết Định | Vấn Đề Đối Soát | Quyết Định Thiết Kế Chuẩn Hóa (`DD-P2`) | Nguồn Kế Thừa / Tác Động |
|---|---|---|---|
| **`DD-P2-01`** | Tài liệu gốc `PHASE2_CONTROL_ANALYTICS_MERGED.md` (dòng 197) ghi chú `Phạt Overdue Penalty = -10%` trong Sequence Diagram, mâu thuẫn với công thức tuyến tính `-0.1 mỗi ngày trễ, min là 0` ở dòng 18. | **Khóa công thức tuyến tính có chặn sàn:** $C_{ontime} = \max(0.0,\; 1.0 - 0.1 \times \text{days\_late})$. Loại bỏ hoàn toàn mức phạt cố định `-10%` ở mọi biểu đồ trình tự và test case. VD: Trễ `2` ngày $\Rightarrow C_{ontime} = 0.8$. | `FR-KPI-001` · `TC-KPI-001.1a`, `TC-KPI-001.1b` |
| **`DD-P2-02`** | Gherkin `US-RES-001` gốc nhắc `"vượt 120% capacity"` trong khi thuật toán Tầng 2 chốt ngưỡng Red Alert là `> Velocity_TB_3_Sprint * 1.1` (`> 110%`). | **Giữ nguyên ngưỡng kích hoạt Red Alert là `> 1.1x` (`> 110%`) `Velocity_TB_3_Sprint`** và cụ thể hóa kịch bản `120%` là một ví dụ vượt ngưỡng: Dev A có `Velocity_TB_3_Sprint = 20 SP` (ngưỡng `1.1x = 22 SP`), đang giữ `19 SP` (`95%`), khi nhận thêm `5 SP` đạt `24 SP` (`120% > 22 SP`) $\rightarrow$ Red Alert. BVA tại `22.0 SP` (`SAFE`) vs `23.0 SP` (`RED_ALERT`). Nếu nhân sự có `1–2` Sprint `CLOSED`, chia TB theo số Sprint có; nếu `0` Sprint `CLOSED`, dùng `default_sprint_velocity_sp` (`BASELINE_ESTIMATED`), cấm chia cho `0`. | `FR-PRJ-009`, `FR-PRJ-012.2` $\rightarrow$ `FR-RES-001` · `TC-RES-001.2a`, `TC-RES-001.2b` |
| **`DD-P2-03`** | Định nghĩa thống nhất `wip_violation_count` (cho $C_{wip}$) và `WIP Violation Rate` (cho `CRS`), tránh phạt oan thao tác bị chặn hoặc chia `0` ở dự án chưa bật WIP. | (a) `wip_violation_count` chỉ tăng `+1` (idempotent theo `transition_event_id`) trên Root Task khi lưu thành công **WIP Override** (`FR-PRJ-002.4` / `BL-PRJ-002.2`) hoặc gán/kéo vượt Tier 1 WIP cá nhân; thao tác bị chặn `HTTP 403` (`BL-PRJ-002.1`) **không** tăng bộ đếm. (b) `WIP Violation Rate (%) = (N_wip_violations / N_transitions) * 100%` trên cột có `wip_limit != NULL`; nếu `N_transitions = 0` trả về `0%` (`+0 pts`). | `FR-PRJ-002` $\rightarrow$ `FR-KPI-001`, `FR-ANA-001` · `TC-KPI-001.1b`, `TC-ANA-001.1b` |
| **`DD-P2-04`** | Nguy cơ đổi lương (`Hourly Rate`) làm sai lệch hồi tố `AC` quá khứ và rò rỉ dữ liệu lương cho `PM`. | (a) **Effective-Dated `Hourly Rate`:** Mỗi bản ghi `Member_Hourly_Rate` gắn `effective_from <= time_log.logged_date`; cập nhật rate mới chỉ áp dụng từ `effective_from` trở đi, **không hồi tố** `AC` các kỳ đã qua. (b) **PM `Hourly Rate` Boundary:** `PM` xem được `BAC`/`PV`/`EV`/`AC`/`SPI`/`CPI`/`EAC` tổng hợp của dự án được giao, nhưng `hourly_rate` và chi phí cá nhân bị che (`null` / masked) trừ khi được cấp scope `FINANCE_RATE_VIEW`. | `FR-PRJ-000`, `FR-PRJ-014` $\rightarrow$ `FR-FIN-001` · `TC-FIN-001.1a`, `TC-FIN-001.4a` |
| **`DD-P2-05`** | Chống đếm trùng Subtasks và xử lý Task `Done -> Reopen -> Done`. | (a) **Root-Task-Only:** Chỉ Root Tasks (`parent_task_id IS NULL`) tham gia tính `S_task`, `Workload`, `Velocity_TB_3_Sprint`, `EV`, `wip_violation_count`. (b) **Open-Cycle Upsert Idempotency:** Trong `KPI_Metric_Contract.status = OPEN`, mỗi `(contract_id, task_id)` chỉ có **1** bản ghi `Task_KPI_Score`; khi `Done -> Reopen -> Done`, hệ thống cập nhật ghi đè với `reopen_count + 1`. (c) Khi Task `Done` bị `Reopen`, `completed_at` reset `NULL` (`FR-PRJ-012`) nên `EV` tự động loại trừ Task đó. | `FR-PRJ-006`, `FR-PRJ-008`, `FR-PRJ-012` $\rightarrow$ `FR-KPI-001`, `FR-RES-001`, `FR-FIN-001` |
| **`DD-P2-06`** | Chuẩn hóa cách tính `Expected hours` cho Edge Case `EC-01`. | Dẫn xuất `Expected hours` từ Phase 1 `FR-PRJ-011`: tổng `Member_Capacity.daily_capacity_hours` (mặc định `8.0h/ngày`) trên các ngày làm việc Thứ 2–Thứ 6 trong `[sprint_start, min(t, sprint_end)]`, trừ đi `Member_Leave` đã `APPROVED` (`FULL_DAY` trừ `100%`, `HALF_DAY` trừ `50%`). Kích hoạt Amber/Yellow Warning khi `Logged hours < 80% Expected hours`. | `FR-PRJ-011`, `FR-PRJ-014` $\rightarrow$ `FR-FIN-001` · `TC-FIN-001.3a` |
| **`DD-P2-07`** | Đối soát mã `FR-KPI-002` trong Global RTM (`05-traceability/RTM.csv`) với bộ 4 FRDs Phase 2. | Giữ `FR-KPI-001_scoring_engine_hrm_sync.md` là tài liệu sở hữu cả `FR-KPI-001.1..001.3` (Scoring & Immutable Offset) và `FR-KPI-001.4` (Outbound HRM Sync — ghi chú tường minh `Global RTM Ref: FR-KPI-002`) để bảo toàn tính toàn vẹn 1-Feature-1-FRD và truy vết 100% với Global RTM. | `05-traceability/RTM.csv` $\leftrightarrow$ `FR-KPI-001` |

### 1.5 Ngoài Phạm Vi (Out of Scope)
- Tính toán chi tiết bảng lương (thuế TNCN, bảo hiểm xã hội, phụ cấp, ngày công OT ngoài scope EVM); OmniMer chỉ xuất dữ liệu `total_score` & `grade` đã chốt sang hệ thống HRM/Payroll bên ngoài.
- Đồng bộ hai chiều từ HRM trả ngược thay đổi điểm KPI vào OmniMer (Inbound HRM Sync chỉ giới hạn ở danh mục mapping `employee_id` nếu cần).
- Dự báo tài chính Monte Carlo hoặc phân bổ chi phí hạ tầng/mua sắm phần cứng ngoài chi phí giờ công nhân sự (`Hourly Rate * Logged Hours`).
- Lịch nghỉ lễ quốc gia tự động theo từng quốc gia ngoài `Member_Leave` đã duyệt trong `FR-PRJ-011`.
- Giao dịch Traceability & Governance Scope thuộc Phase 3 (`FR-TRC-001`, `FR-GOV-001`, `FR-GOV-002`).

---

## 2. Kiến Trúc Hệ Thống & Mô Hình Dữ Liệu (System Architecture & Data Model)

### 2.1 Sơ Đồ Kiến Trúc Tổng Thể (System Topology)

Kiến trúc Phase 2 vận hành theo mô hình **Event-Driven Read-Model + Hardcoded Metric Engines** đặt trên nền tảng Multi-tenant PostgreSQL (`workspace_id`), Redis Cache và WebSocket Gateway từ Phase 1:

```mermaid
flowchart LR
    subgraph Client["Web Client - website_otm (Next.js / Cloudflare Workers)"]
        UI_KPI["KPI Scorecard & Adjustment Center"]
        UI_RES["Resource Risk Feed & Assignment Guard"]
        UI_FIN["Financial EVM & Burn Rate Dashboard"]
        UI_ANA["Executive RAG Heatmap & Drill-down"]
    end

    subgraph CoreP1["Phase 1: OmniProject Core Event & Data Producers"]
        P1_AUTH["FR-PRJ-000 / FR-ORG-001<br/>Multi-tenant workspace_id, RBAC, OCC"]
        P1_WIP["FR-PRJ-002<br/>WIP Limit & WIP Override Events"]
        P1_TASK["FR-PRJ-008 / FR-PRJ-009 / FR-PRJ-012<br/>Root Tasks, DoD Done/Reopen, Velocity_TB_3"]
        P1_TIME["FR-PRJ-011 / FR-PRJ-014<br/>Member_Capacity, Leave, Time_Log"]
    end

    subgraph EnginesP2["Phase 2: Control & Analytics API & Engines (project_core)"]
        ENG_KPI["KPI Scoring Engine & Maker-Checker<br/>(S_task, Immutable Offset, Outbox)"]
        ENG_RES["Resource Risk Engine<br/>(2-Tier Overload & Bus Factor = 1)"]
        ENG_FIN["Financial EVM Engine<br/>(EV, Effective-Dated AC, SPI/CPI/EAC, EC-01)"]
        ENG_ANA["Analytics CRS Aggregator<br/>(CRS 0-100, RAG & Escalation)"]
        WS_GW["WebSocket PubSub Gateway"]
    end

    subgraph DataLayer["Data & Security Layer"]
        PG[("PostgreSQL Primary<br/>Append-Only Audit & Snapshots")]
        RD[("Redis Cache<br/>Read-Model p95 <= 300ms")]
        KMS["Secret Manager / KMS<br/>AES-256-GCM Keys"]
    end

    EXT_HRM["External HRM / Payroll API<br/>(POST JSON AES-256-GCM + SHA-256)"]

    UI_KPI --> P1_AUTH
    UI_RES --> P1_AUTH
    UI_FIN --> P1_AUTH
    UI_ANA --> P1_AUTH

    P1_AUTH --> ENG_KPI
    P1_AUTH --> ENG_RES
    P1_AUTH --> ENG_FIN
    P1_AUTH --> ENG_ANA

    P1_WIP -->|"wip_violation_count & Tier 1 WIP"| ENG_KPI
    P1_WIP -->|"Tier 1 WIP Check"| ENG_RES
    P1_WIP -->|"WIP Violation Rate (%)"| ENG_ANA

    P1_TASK -->|"Done/Reopen & Root SP"| ENG_KPI
    P1_TASK -->|"Active SP & Velocity_TB_3"| ENG_RES
    P1_TASK -->|"Done Root SP -> EV"| ENG_FIN

    P1_TIME -->|"Capacity & Leave -> Expected hrs"| ENG_RES
    P1_TIME -->|"Time_Log & Expected hrs -> AC & EC-01"| ENG_FIN

    ENG_RES -->|"Bus Factor = 1 (+15 pts)"| ENG_ANA
    ENG_FIN -->|"SPI < 0.8 (+35) & CPI < 0.85 (+35)"| ENG_ANA

    ENG_KPI --> PG
    ENG_KPI --> KMS
    ENG_KPI -->|"TLS 1.2+/1.3 + Idempotency-Key"| EXT_HRM

    ENG_RES --> PG
    ENG_FIN --> PG
    ENG_ANA --> PG
    ENG_ANA --> RD

    ENG_RES -->|"RESOURCE_RISK_ALERT_TRIGGERED"| WS_GW
    ENG_ANA -->|"RAG_RED_ESCALATION"| WS_GW
    WS_GW --> UI_RES
    WS_GW --> UI_ANA
```

**Nguyên tắc Kiến trúc Cốt lõi:**
- **Cô lập Multi-tenant Tuyệt đối:** 100% truy vấn DB và cache key bắt buộc phân tách theo `workspace_id` lấy từ JWT Session (`FR-PRJ-000`).
- **Tách luồng Tính toán vs. Đọc Dashboard (`p95 <= 300ms`):** Dữ liệu tổng hợp (`EVM_Snapshot`, `Project_Risk_Snapshot`, `Employee_KPI_Scorecard`) được lưu thành Read-Model cập nhật theo sự kiện và cache trên Redis (với fallback đọc PostgreSQL khi Redis miss).
- **Bảo toàn Bất biến & Chống Sửa Lịch Sử:** Bảng `Task_KPI_Score` (sau khi kỳ rời `OPEN`) và `KPI_Adjustment_Offset` thực thi khóa `UPDATE`/`DELETE` ở cả tầng Application và Database Role/Trigger; bảng `Member_Hourly_Rate` áp dụng append theo `effective_from` để không làm sai lệch hồi tố `AC`.

### 2.2 Mô Hình Dữ Liệu Hợp Nhất (Consolidated Phase 2 ERD)

Sơ đồ ERD dưới đây hợp nhất toàn bộ thực thể mới của Phase 2 và các thực thể neo từ Phase 1 (`WORKSPACE`, `USER`, `PROJECT`, `SPRINT`, `TASK`, `TIME_LOG`) với đầy đủ Khóa chính (`PK`), Khóa ngoại (`FK`) và lực lượng quan hệ (Cardinality):

```mermaid
erDiagram
    WORKSPACE ||--o{ PROJECT : "contains"
    WORKSPACE ||--o{ KPI_METRIC_CONTRACT : "defines_cycles"
    WORKSPACE ||--o{ SKILL_TAG : "catalogs"
    WORKSPACE ||--o{ MEMBER_HOURLY_RATE : "scopes_rates"

    PROJECT ||--|| PROJECT_BUDGET_CONFIG : "has_budget"
    PROJECT ||--o{ SPRINT : "runs"
    PROJECT ||--o{ TASK : "contains"
    PROJECT ||--o{ RESOURCE_RISK_ALERT : "monitors_resource_risks"
    PROJECT ||--o{ EVM_SNAPSHOT : "tracks_evm"
    PROJECT ||--o{ PROJECT_RISK_SNAPSHOT : "snapshots_crs"
    PROJECT ||--o{ RISK_ESCALATION_ALERT : "escalates_red"

    USER ||--o{ TASK_KPI_SCORE : "earns_task_kpi"
    USER ||--o{ EMPLOYEE_KPI_SCORECARD : "receives_scorecard"
    USER ||--o{ KPI_ADJUSTMENT_REQUEST : "requests_or_approves"
    USER ||--o{ MEMBER_SKILL : "possesses_skills"
    USER ||--|| RESOURCE_CAPACITY_PROFILE : "has_capacity_profile"
    USER ||--o{ MEMBER_HOURLY_RATE : "has_effective_rates"
    USER ||--o{ TIME_LOG : "logs_hours"

    KPI_METRIC_CONTRACT ||--o{ TASK_KPI_SCORE : "governs"
    KPI_METRIC_CONTRACT ||--o{ EMPLOYEE_KPI_SCORECARD : "aggregates_into"
    KPI_METRIC_CONTRACT ||--o{ KPI_ADJUSTMENT_OFFSET : "applies_to_cycle"
    KPI_METRIC_CONTRACT ||--o{ HRM_SYNC_BATCH_LOG : "tracks_sync"
    TASK ||--o{ TASK_KPI_SCORE : "scored_as"
    EMPLOYEE_KPI_SCORECARD ||--o{ KPI_ADJUSTMENT_REQUEST : "targets_scorecard"
    TASK_KPI_SCORE ||--o{ KPI_ADJUSTMENT_REQUEST : "references_task_score"
    KPI_ADJUSTMENT_REQUEST ||--|| KPI_ADJUSTMENT_OFFSET : "generates_offset"

    SKILL_TAG ||--o{ MEMBER_SKILL : "assigned_to_member"
    SKILL_TAG ||--o{ TASK_REQUIRED_SKILL : "required_by_task"
    SKILL_TAG ||--o{ RESOURCE_RISK_ALERT : "triggers_bus_factor"
    TASK ||--o{ TASK_REQUIRED_SKILL : "requires"
    TASK ||--o{ TIME_LOG : "records_time"
    RESOURCE_CAPACITY_PROFILE ||--o{ RESOURCE_RISK_ALERT : "monitored_for_overload"

    PROJECT_RISK_SNAPSHOT ||--o{ RISK_ESCALATION_ALERT : "triggers_escalation"

    KPI_METRIC_CONTRACT {
        uuid contract_id PK
        uuid workspace_id FK
        string cycle_code
        jsonb w_size_mapping
        jsonb grade_thresholds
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
        char audit_hash
    }
    KPI_ADJUSTMENT_REQUEST {
        uuid adjustment_request_id PK
        uuid workspace_id FK
        uuid target_scorecard_id FK
        uuid target_task_score_id FK
        uuid requester_id FK
        uuid approver_id FK
        decimal delta_score
        text reason
        enum status
        int version
    }
    KPI_ADJUSTMENT_OFFSET {
        uuid offset_id PK
        uuid workspace_id FK
        uuid adjustment_request_id FK
        uuid applied_contract_id FK
        decimal delta_score
        char audit_hash
    }
    HRM_SYNC_BATCH_LOG {
        uuid batch_id PK
        uuid workspace_id FK
        uuid contract_id FK
        string idempotency_key
        int http_status
        enum status
    }
    SKILL_TAG {
        uuid skill_tag_id PK
        uuid workspace_id FK
        string name
        string category
        boolean is_active
    }
    MEMBER_SKILL {
        uuid member_skill_id PK
        uuid workspace_id FK
        uuid user_id FK
        uuid skill_tag_id FK
        enum proficiency_level
    }
    TASK_REQUIRED_SKILL {
        uuid task_skill_id PK
        uuid workspace_id FK
        uuid task_id FK
        uuid skill_tag_id FK
    }
    RESOURCE_CAPACITY_PROFILE {
        uuid profile_id PK
        uuid workspace_id FK
        uuid user_id FK
        decimal default_sprint_velocity_sp
        decimal rolling_3_sprint_velocity_sp
        int closed_sprints_sampled
        int max_concurrent_wip_tasks
        int version
    }
    RESOURCE_RISK_ALERT {
        uuid alert_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid sprint_id FK
        uuid target_user_id FK
        uuid skill_tag_id FK
        enum alert_type
        enum severity
        enum status
        int version
    }
    PROJECT_BUDGET_CONFIG {
        uuid budget_config_id PK
        uuid workspace_id FK
        uuid project_id FK
        decimal bac_amount
        char currency
        enum pv_mode
        int version
    }
    MEMBER_HOURLY_RATE {
        uuid rate_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid user_id FK
        decimal hourly_rate
        date effective_from
        int version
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
        boolean ec01_warning_triggered
    }
    PROJECT_RISK_SNAPSHOT {
        uuid risk_snapshot_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid sprint_id FK
        decimal spi_value
        decimal cpi_value
        int bus_factor_one_count
        decimal wip_violation_rate_pct
        smallint crs_score
        enum rag_status
        int version
    }
    RISK_ESCALATION_ALERT {
        uuid alert_id PK
        uuid workspace_id FK
        uuid project_id FK
        uuid risk_snapshot_id FK
        enum previous_rag
        enum new_rag
        smallint crs_score
        enum status
        int version
    }
```

### 2.3 Từ Điển Dữ Liệu Hợp Nhất (Consolidated Data Dictionary)

> Chi tiết danh sách từng cột và kiểu dữ liệu chuẩn hóa của từng thực thể được định nghĩa đầy đủ tại Mục 4 của 4 tài liệu FRD tương ứng. Bảng dưới đây tổng hợp khóa, ràng buộc toàn vẹn, cô lập `workspace_id`, kiểm soát đồng thời OCC (`version`), và tính bất biến trên toàn bộ **16 thực thể Phase 2**:

| Phân Hệ | Thực Thể (`Table / Entity`) | Primary Key | Foreign Keys & Unique Constraints | Cô Lập & Kiểm Soát Ghi (`Multi-tenant / OCC / Immutability`) |
|---|---|---|---|---|
| `FR-KPI-001` | `KPI_Metric_Contract` | `contract_id` (`UUID`) | FK `workspace_id`, `approved_by`; Unique `(workspace_id, cycle_code)` | `workspace_id` filter · OCC `version` · `status` ∈ `{OPEN, LOCKED, APPROVED, SYNCED}` |
| `FR-KPI-001` | `Task_KPI_Score` | `task_score_id` (`UUID`) | FK `workspace_id`, `contract_id`, `task_id` (Root Task), `assignee_id`; Unique `(contract_id, task_id)` | `workspace_id` filter · Upsert idempotent khi kỳ `OPEN`; **Frozen/Immutable** khi rời `OPEN` (`BL-KPI-001.1`) |
| `FR-KPI-001` | `Employee_KPI_Scorecard` | `scorecard_id` (`UUID`) | FK `workspace_id`, `contract_id`, `user_id`; Unique `(contract_id, employee_id)` | `workspace_id` filter · Chứa `base_task_score`, `offset_score`, `total_score`, `grade`, `audit_hash` (SHA-256) |
| `FR-KPI-001` | `KPI_Adjustment_Request` | `adjustment_request_id` (`UUID`) | FK `workspace_id`, `target_scorecard_id`, `target_task_score_id`, `requester_id`, `approver_id` | `workspace_id` filter · OCC `version` · Ràng buộc `approver_id != requester_id` (Maker-Checker) |
| `FR-KPI-001` | `KPI_Adjustment_Offset` | `offset_id` (`UUID`) | FK `workspace_id`, `adjustment_request_id` (1:1 Unique), `applied_contract_id` | `workspace_id` filter · **100% Append-only** (DB trigger/role chặn `UPDATE`/`DELETE`) + `audit_hash` |
| `FR-KPI-001` | `HRM_Sync_Batch_Log` | `batch_id` (`UUID`) | FK `workspace_id`, `contract_id`, `triggered_by`; Unique `(workspace_id, idempotency_key)` | `workspace_id` filter · `payload_sha256`, `http_status`, `attempt_count`, `status` ∈ `{PENDING, SUCCESS, FAILED}` |
| `FR-RES-001` | `Skill_Tag` | `skill_tag_id` (`UUID`) | FK `workspace_id`; Unique case-insensitive `(workspace_id, name)` | `workspace_id` filter · `is_active` boolean |
| `FR-RES-001` | `Member_Skill` | `member_skill_id` (`UUID`) | FK `workspace_id`, `user_id`, `skill_tag_id`, `verified_by`; Unique `(workspace_id, user_id, skill_tag_id)` | `workspace_id` filter · `proficiency_level` ∈ `{JUNIOR, MIDDLE, SENIOR, EXPERT}` |
| `FR-RES-001` | `Task_Required_Skill` | `task_skill_id` (`UUID`) | FK `workspace_id`, `task_id`, `skill_tag_id`; Unique `(task_id, skill_tag_id)` | `workspace_id` filter |
| `FR-RES-001` | `Resource_Capacity_Profile` | `profile_id` (`UUID`) | FK `workspace_id`, `user_id`; Unique `(workspace_id, user_id)` | `workspace_id` filter · OCC `version` · `default_sprint_velocity_sp > 0`, `rolling_3_sprint_velocity_sp` (0..3 Sprint) |
| `FR-RES-001` | `Resource_Risk_Alert` | `alert_id` (`UUID`) | FK `workspace_id`, `project_id`, `sprint_id`, `target_user_id`, `skill_tag_id`, `acknowledged_by` | `workspace_id` filter · OCC `version` · Tối đa 1 alert `OPEN`/`ACKNOWLEDGED` per `(project_id, alert_type, target_entity_id)` |
| `FR-FIN-001` | `Project_Budget_Config` | `budget_config_id` (`UUID`) | FK `workspace_id`, `project_id`, `updated_by`; Unique `(workspace_id, project_id)` | `workspace_id` filter · OCC `version` (`HTTP 412` nếu xung đột) · `bac_amount > 0` |
| `FR-FIN-001` | `Member_Hourly_Rate` | `rate_id` (`UUID`) | FK `workspace_id`, `project_id` (nullable), `user_id`, `created_by`; Unique `(workspace_id, project_id, user_id, effective_from)` | `workspace_id` filter · OCC `version` · **Effective-dated append** (`effective_from`), mã hóa at-rest, không hồi tố |
| `FR-FIN-001` | `EVM_Snapshot` | `evm_snapshot_id` (`UUID`) | FK `workspace_id`, `project_id`, `sprint_id`; Unique `(project_id, snapshot_date)` | `workspace_id` filter · Lưu `bac`, `pv`, `ev`, `ac`, `spi`, `cpi`, `eac`, `ec01_warning_triggered`, `rate_warning_count` |
| `FR-ANA-001` | `Project_Risk_Snapshot` | `risk_snapshot_id` (`UUID`) | FK `workspace_id`, `project_id`, `sprint_id` | `workspace_id` filter · OCC/Cache `version` · Lưu 4 trọng số `w_spi/w_cpi/w_bus_factor/w_wip`, `crs_score`, `rag_status` |
| `FR-ANA-001` | `Risk_Escalation_Alert` | `alert_id` (`UUID`) | FK `workspace_id`, `project_id`, `risk_snapshot_id`, `acknowledged_by` | `workspace_id` filter · OCC `version` · Chỉ tạo khi `prev_rag != RED` và `new_rag == RED` |

### 2.4 Phân Nhóm Người Dùng & Ma Trận Phân Quyền Hợp Nhất (User Classes & Consolidated RBAC Matrix)

Phase 2 kế thừa 4 vai trò gốc từ Phase 1 ([`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md)) và chuẩn hóa các phạm vi năng lực (capability scopes) chuyên trách cho KPI, Nguồn lực, Tài chính và Ban Lãnh đạo:

| Nhóm Người Dùng / Scope | Nguồn Gốc | Quyền Hạn Tổng Hợp Trong Phase 2 | Ranh Giới Bảo Mật & Chặn Bắt Buộc (`HTTP 403`) |
|---|---|---|---|
| **`Workspace Admin`** | Phase 1 | Cấu hình `KPI_Metric_Contract` ($W_{size}$, `grade`), HRM Endpoint/Key, `Skill_Tag`, `BAC`/`PV`, `Hourly Rate`; xem toàn bộ Dashboard & RAG Heatmap Workspace; tạo `Adjustment_Request`; nhận/xác nhận escalation `RED`. | **Cấm** `UPDATE`/`DELETE` trực tiếp `Task_KPI_Score`/`KPI_Adjustment_Offset` đã chốt (`BL-KPI-001.1`); **cấm** tự duyệt `Adjustment_Request` của chính mình (`SELF_APPROVAL_PROHIBITED`). |
| **`Portfolio Manager / CEO`** | Phase 2 Scope *(Executive)* | Xem toàn bộ Workspace (Read-only): Executive RAG Heatmap (`FR-ANA-001`), Risk Drill-down, Financial EVM & `Hourly Rate` (`FR-FIN-001`), Cross-project Workload & `Bus Factor = 1` (`FR-RES-001`), Scorecard KPI tổng hợp; nhận/acknowledge escalation `RED`. | Không được phá vỡ tính bất biến KPI (`BL-KPI-001.1`) hoặc tự ý thay đổi trọng số Metric Contract (`BR-005`). |
| **`HR Manager`** | Phase 2 Scope *(HR)* | Xem toàn Workspace KPI Scorecard; duyệt `Adjustment_Request` (`Checker`) sinh `Offset Record`; chốt duyệt kỳ KPI (`APPROVED`) và kích hoạt **"Sync to HRM"** (`FR-KPI-001.4`). | Bắt buộc tuân thủ **Maker-Checker** (`requester_id != approver_id`); tự duyệt trả `HTTP 403 SELF_APPROVAL_PROHIBITED`; bị chặn truy cập cấu hình EVM/`Hourly Rate`/RAG Heatmap (`HTTP 403`). |
| **`HR Specialist`** | Phase 2 Scope *(HR)* | Chạy batch tính điểm KPI (`FR-KPI-001.1`, `FR-KPI-001.2`), xem Scorecard nhân sự trong Workspace, tạo `Adjustment_Request` kèm `reason` (`FR-KPI-001.3`). | Không có quyền duyệt `Adjustment_Request`, không có quyền bấm duyệt chốt kỳ hoặc đẩy Sync sang HRM; bị chặn EVM/RAG (`HTTP 403`). |
| **`Resource Manager`** | Phase 2 Scope *(Resource)* | Cấu hình `Skill_Tag` & `default_sprint_velocity_sp`; xem Cross-project Workload 2 tầng và `Resource_Risk_Alert` (`OVERLOAD_TIER2`, `BUS_FACTOR_1`, `SKILL_GAP`); xác nhận giao việc có cảnh báo. | Không xem được `Hourly Rate` cá nhân hay dữ liệu EVM (`HTTP 403`), không có quyền truy cập KPI/RAG tài chính. |
| **`Finance`** | Phase 2 Scope *(Finance)* | Cấu hình `BAC`, `PV`, và `Member_Hourly_Rate` (effective-dated); xem `Hourly Rate` thô, EVM Dashboard và xuất báo cáo chi phí nhân sự chi tiết (`FINANCE_RATE_VIEW`). | Không có quyền sửa trực tiếp điểm KPI hay thay đổi cấu hình quy trình WIP. |
| **`Project Manager (PM)`** | Phase 1 | Trong phạm vi **Project được giao**: thực hiện `WIP Override` (`FR-PRJ-002.4`), xem Overload & `Bus Factor`, quản lý `BAC`/`PV` và xem tổng hợp `EV`/`AC`/`SPI`/`CPI`/`EAC` + `EC-01`, xem RAG Heatmap & Drill-down các Project được giao, tạo `Adjustment_Request` cho Task thuộc Project mình. | **PM `Hourly Rate` Boundary (`BL-FIN-001.4`):** Toàn bộ `hourly_rate` và chi phí cá nhân bị **masked (`null`)** đối với PM trừ khi được cấp tường minh scope `FINANCE_RATE_VIEW`. Truy cập Project ngoài phạm vi $\rightarrow$ `HTTP 403`. |
| **`Team Member`** | Phase 1 | Chỉ xem Scorecard KPI (`S_task`) của **chính bản thân** và nhận cảnh báo WIP/Skill trên Task được giao cho mình. | Trả về **`HTTP 403 Forbidden`** khi truy cập KPI người khác, `WIP Override`, `Adjustment_Request`, `Hourly Rate`, EVM Dashboard (`AC`/`EAC`), hoặc Executive RAG Heatmap. |
| **`Guest / Client`** | Phase 1 | Không có quyền truy cập nội bộ tầng kiểm soát quản trị Phase 2. | Trả về **`HTTP 403 Forbidden`** trên **100%** API và màn hình của Phase 2 Control & Analytics. |

---

## 3. Đặc Tả Yêu Cầu Chức Năng & Metric Contracts

Toàn bộ công thức toán học và quy tắc nghiệp vụ dưới đây tuân thủ khóa cứng từ phiên `/grill-me` (`BR-005` & `BR-003`), đảm bảo **0% sai lệch** giữa SRS, 4 FRDs và bộ kiểm thử RTM:

### 3.1 `FR-KPI-001`: Scoring Engine & HRM Sync *(Global RTM Ref: `FR-KPI-002` tại `001.4`)*

* **Tài liệu FRD chi tiết:** [`FR-KPI-001_scoring_engine_hrm_sync.md`](./FR-KPI-001_scoring_engine_hrm_sync.md)
* **Công thức Khóa cứng ($S_{task}$ — `BL-KPI-001.2`):**
  $$S_{task} = W_{size} \times (0.5 \times C_{ontime} + 0.3 \times C_{quality} + 0.2 \times C_{wip})$$
  * **$W_{size}$:** Ánh xạ từ `task.story_points` theo dãy Fibonacci $\{1, 2, 3, 5, 8, 13\}$ trong `KPI_Metric_Contract`; nếu Task không có `story_points`, dùng mặc định chuẩn hóa `1.0` và ghi log `[CONTRACT-DEFAULT]`.
  * **$C_{ontime}$ (trọng số `0.5`):** Bằng `1.0` nếu `actual_completed_at <= due_date`; trừ `0.1` cho mỗi ngày trễ (`days_late`), tối thiểu `0.0`:
    $$C_{ontime} = \max(0.0,\; 1.0 - 0.1 \times \text{days\_late})$$
    *(Ví dụ chuẩn: Trễ 2 ngày $\Rightarrow C_{ontime} = 0.8$; trễ $\ge 10$ ngày $\Rightarrow C_{ontime} = 0.0$).*
  * **$C_{quality}$ (trọng số `0.3`):** Bằng `1.0` nếu pass QA lần 1 (`reopen_count = 0`); trừ `0.2` cho mỗi vòng reopen, tối thiểu `0.0`:
    $$C_{quality} = \max(0.0,\; 1.0 - 0.2 \times \text{reopen\_count})$$
  * **$C_{wip}$ (trọng số `0.2`):** Kế thừa Phase 1 (`FR-PRJ-002`); bằng `1.0` nếu không vi phạm WIP trong lúc làm Task, trừ `0.2` cho mỗi lần vi phạm, tối thiểu `0.0`:
    $$C_{wip} = \max(0.0,\; 1.0 - 0.2 \times \text{wip\_violation\_count})$$
    * **`wip_violation_count` Semantics:** Chỉ tính trên Root Task (`parent_task_id IS NULL`), tăng `+1` (idempotent theo `transition_event_id`) khi lưu thành công `WIP Override` (`FR-PRJ-002.4`) hoặc gán/kéo vượt Tier 1 WIP cá nhân; kéo thả bị chặn (`HTTP 403`) **không** làm tăng bộ đếm.
* **Tổng hợp Scorecard & `audit_hash` (`BL-KPI-001.3`):**
  $$\text{total\_score} = \sum S_{task} + \sum \Delta_{offset}, \quad \text{audit\_hash} = \text{SHA256}(\text{workspace\_id} \;\|\; \text{cycle} \;\|\; \text{employee\_id} \;\|\; \text{total\_score} \;\|\; \text{grade} \;\|\; \text{ids})$$
* **Quy tắc Bất biến, Open-Cycle Idempotency & Edge Cases (`BL-KPI-001.1`..`BL-KPI-001.4`):**
  * **Open-Cycle Reopen (`BL-KPI-001.2`, `EC-KPI-06`):** Khi `KPI_Metric_Contract.status = OPEN`, mỗi `(contract_id, task_id)` chỉ có **1** bản ghi `Task_KPI_Score` (upsert idempotent); `Done -> Reopen -> Done` tăng `reopen_count + 1` và tính lại $S_{task}$ trên cùng bản ghi.
  * **Immutable Audit Log & Offset (`BL-KPI-001.1`, `EC-KPI-07`, `EC-KPI-08`):** Khi kỳ ở trạng thái `LOCKED`/`APPROVED`/`SYNCED`, chặn 100% lệnh `UPDATE`/`DELETE` trực tiếp kể cả `Workspace Admin` (`HTTP 403 KPI_IMMUTABLE_RECORD`). Điều chỉnh bắt buộc tạo `KPI_Adjustment_Request` có `reason` ($\ge 20$ ký tự) và qua **Maker-Checker** (`requester_id != approver_id`, tự duyệt trả `HTTP 403 SELF_APPROVAL_PROHIBITED`) để sinh `KPI_Adjustment_Offset`.
  * **Approval Gate & Sync Retry (`BL-KPI-001.3`, `BL-KPI-001.4`, `EC-KPI-09`):** Chỉ kỳ `APPROVED` mới được sync HRM (chưa duyệt trả `HTTP 409 CYCLE_NOT_APPROVED`); payload mã hóa **AES-256-GCM** qua TLS 1.2+/1.3 và lỗi 5xx/timeout retry tối đa 3 lần (backoff `5s, 15s, 45s`) giữ nguyên `Idempotency-Key`.

### 3.2 `FR-RES-001`: Capacity Overload & Bus Factor Alert

* **Tài liệu FRD chi tiết:** [`FR-RES-001_capacity_bus_factor_alert.md`](./FR-RES-001_capacity_bus_factor_alert.md)
* **Thuật toán Capacity Overload 2 Tầng (`BL-RES-001.1`, `BL-RES-001.3`):**
  * **Tầng 1 (Real-time / Task-level — `BL-RES-001.1`):** Kiểm tra tức thì `Workflow_Status.wip_limit` của cột (`FR-PRJ-002`) và số Root Task song song (`IN_PROGRESS`/`IN_REVIEW`) của `assignee_id` so với `max_concurrent_wip_tasks`. Chặn `Team Member` với `HTTP 403 WIP_LIMIT_EXCEEDED`, cho phép `PM`/`Admin` thực hiện `WIP Override`.
  * **Tầng 2 (Sprint / Resource-level — `BL-RES-001.1`):**
    $$\text{Workload} = \sum (\text{Story points of active Root Tasks in Sprint})$$
    $$\text{Nếu } \text{Workload} > \text{Velocity\_Trung\_Bình\_3\_Sprint\_Gần\_Nhất} \times 1.1 \longrightarrow \textbf{Báo đỏ (Red Alert)}$$
    * **Root-Task-Only & Velocity Derivation (`BL-RES-001.3`):** Chỉ cộng `story_points` của Root Tasks (`parent_task_id IS NULL`). `Velocity_TB_3_Sprint` của từng nhân sự lấy trung bình cộng `story_points` Root Tasks đã `DONE` qua tối đa `3` Sprint `CLOSED` gần nhất có tham gia (`FR-PRJ-009` + `FR-PRJ-012.2`). Nếu có `1–2` Sprint `CLOSED`, chia trung bình trên `1–2` Sprint đó; nếu có `0` Sprint `CLOSED`, dùng `default_sprint_velocity_sp` (`BASELINE_ESTIMATED`), cấm chia `0`.
* **Thuật toán `Bus Factor = 1` & Vòng đời Cảnh báo (`BL-RES-001.2`, `BL-RES-001.4`):**
  * **Active Member Scope (`BL-RES-001.2`):** Chỉ đếm các thành viên có trạng thái `ACTIVE` trong Project hiện tại (`Project_Member.status = ACTIVE`). Nếu Task yêu cầu Skill Tag (VD: `"DevOps"`) mà Project chỉ có đúng **`1`** thành viên `ACTIVE` sở hữu Skill Tag đó $\rightarrow$ Gắn rủi ro **`Bus Factor = 1` (Cảnh báo màu Vàng / Amber Warning)** và đóng góp `+15 pts` vào `CRS`. Nếu `0` thành viên `ACTIVE` $\rightarrow$ **`SKILL_GAP`**.
  * **Alert Lifecycle & Idempotency (`BL-RES-001.4`):** Mỗi cặp `(project_id, alert_type, target_entity_id)` chỉ duy trì tối đa `1` cảnh báo đang mở (`OPEN`/`ACKNOWLEDGED`) và tự động chuyển sang `RESOLVED` khi thêm thành viên `ACTIVE` thứ 2 hoặc giảm tải thành công.
* **Edge Cases Bắt buộc:**
  * **BVA Ngưỡng 110% (`EC-RES-01`):** Với `Velocity_TB_3_Sprint = 20 SP` (ngưỡng `22.0 SP`), `Workload = 22 SP` (`110%`) **không** kích hoạt Red Alert; `Workload = 23 SP` (`115% > 22 SP`) kích hoạt **Red Alert** (tương tự kịch bản `19 + 5 = 24 SP = 120% > 22 SP`).
  * **Kanban thuần (`EC-RES-05`):** Tầng 1 WIP và `Bus Factor = 1` hoạt động bình thường; Tầng 2 trả `TIER2_NOT_APPLICABLE`.
  * **Xung đột Lịch nghỉ (`EC-RES-07`):** Đối chiếu thêm `Member_Leave` đã `APPROVED` từ `FR-PRJ-011`.

### 3.3 `FR-FIN-001`: Financial EVM

* **Tài liệu FRD chi tiết:** [`FR-FIN-001_financial_evm.md`](./FR-FIN-001_financial_evm.md)
* **Các Công thức Khóa cứng (`BL-FIN-001.1`, `BL-FIN-001.2`):**
  * **BAC (Budget at Completion):** Tổng ngân sách dự toán phê duyệt ($\text{BAC} > 0$).
  * **PV (Planned Value):** Giá trị kế hoạch lũy kế đến thời điểm đánh giá $t$.
  * **EV (Earned Value — `BL-FIN-001.1`):** Chỉ tính trên Root Tasks (`parent_task_id IS NULL`) có trạng thái `DONE` và `completed_at != NULL` (Task `Done` bị `Reopen` có `completed_at = NULL` bị loại trừ ngay):
    $$\text{EV} = \left(\frac{\sum \text{Story Points của các Root Task đã Done}}{\sum \text{Tổng Story Points kế hoạch (Root Tasks)}}\right) \times \text{BAC} = (\%\text{ Story Points đã Done}) \times \text{BAC}$$
  * **AC (Actual Cost — `BL-FIN-001.1`):** Dùng `Member_Hourly_Rate` hiệu lực tại `effective_from <= time_log.logged_date` (không hồi tố log cũ):
    $$\text{AC} = \sum \left(\text{Hourly Rate nhân sự tại logged\_date} \times \text{Logged Hours từ FR-PRJ-014}\right)$$
  * **SPI, CPI, EAC & Zero-Division Guards (`BL-FIN-001.1`, `BL-FIN-001.2`):**
    $$\text{SPI} = \begin{cases} \text{N/A}, & \text{PV} = 0 \\ \frac{\text{EV}}{\text{PV}}, & \text{PV} > 0 \end{cases} \qquad \text{CPI} = \begin{cases} \text{N/A}, & \text{AC} = 0 \\ \frac{\text{EV}}{\text{AC}}, & \text{AC} > 0 \end{cases} \qquad \text{EAC} = \begin{cases} \text{N/A}, & \text{CPI} = \text{N/A} \text{ hoặc } 0 \\ \frac{\text{BAC}}{\text{CPI}}, & \text{CPI} > 0 \end{cases}$$
    * $\text{SPI} < 1.0$: Trễ tiến độ (`BEHIND_SCHEDULE`); $\text{CPI} < 1.0$: Vượt ngân sách (`OVER_BUDGET` — hiển thị badge màu **Đỏ** theo `BL-FIN-001.2`).
* **Locked Edge Case `EC-01`, Bảo mật Tài chính & Ngoại lệ (`BL-FIN-001.3`, `BL-FIN-001.4`):**
  * **`EC-01` (`BL-FIN-001.3`):** Kích hoạt **Cảnh báo màu Vàng (Amber/Yellow Warning)** khi $\text{Logged hours} < 80\% \times \text{Expected hours của Sprint}$ (tại `80.0%` không bật; tại `79.9%` bật). `Expected hours` dẫn xuất từ `FR-PRJ-011` (`Member_Capacity.daily_capacity_hours` mặc định `8.0h` trên Thứ 2–Thứ 6, trừ `Member_Leave` đã `APPROVED`: `FULL_DAY` `-100%`, `HALF_DAY` `-50%`).
  * **Bảo mật `Hourly Rate` (`BL-FIN-001.4`):** Đơn giá cá nhân chỉ hiển thị cho `Workspace Admin`, `Portfolio Manager / CEO`, và `Finance` (`FINANCE_RATE_VIEW`); bị che (`masked = null`) với `PM` và chặn `HTTP 403` với `Team Member` / `Guest`.
  * **Thiếu `Hourly Rate` (`EC-FIN-07`):** Phát cờ `RATE_NOT_CONFIGURED` (`AC_INCOMPLETE`), cấm tính ẩn `$0`.
  * **Planned SP = 0 (`EC-FIN-06`):** Đặt `EV = 0`, gắn cờ `NO_PLANNED_STORY_POINTS`, tránh lỗi `0/0`.

### 3.4 `FR-ANA-001`: Leadership RAG Heatmap

* **Tài liệu FRD chi tiết:** [`FR-ANA-001_leadership_rag_heatmap.md`](./FR-ANA-001_leadership_rag_heatmap.md)
* **Công thức Composite Risk Score (`CRS`, thang điểm `0–100` — `BL-ANA-001.1`):**
  $$\text{CRS} = w_{\text{SPI}} + w_{\text{CPI}} + w_{\text{BF}} + w_{\text{WIP}}$$
  * $\text{SPI} < 0.8 \rightarrow \mathbf{+35\text{ pts}}$ *(nếu `SPI = N/A`: cộng `+0`, gắn cờ `INSUFFICIENT_DATA`)*
  * $\text{CPI} < 0.85 \rightarrow \mathbf{+35\text{ pts}}$ *(nếu `CPI = N/A`: cộng `+0`, gắn cờ `INSUFFICIENT_DATA`)*
  * $\text{Bus Factor} = 1\text{ phát sinh} \rightarrow \mathbf{+15\text{ pts}}$
  * $\text{WIP Violation Rate (từ Phase 1 FR-PRJ-002)} > 20\% \rightarrow \mathbf{+15\text{ pts}}$
* **Công thức `WIP Violation Rate (%)` & Zero-Denominator Guard (`BL-ANA-001.3`):**
  * Xác định trong cửa sổ đánh giá (Sprint đang `ACTIVE` hoặc `30` ngày gần nhất đối với Kanban thuần), giới hạn trong biên **`[0.00, 100.00]%`** (`Decimal(6,2)`):
  $$\text{WIP Violation Rate (\%)} = \begin{cases} 0\%, & \text{nếu } N_{\text{transitions}} = 0\text{ (không có cột cấu hình } \text{wip\_limit} \text{ hoặc chưa có chuyển trạng thái)} \\ \left(\dfrac{N_{\text{wip\_violations}}}{N_{\text{transitions}}}\right) \times 100\%, & \text{ngược lại} \end{cases}$$
  * Trong đó $N_{\text{wip\_violations}}$ là số lượt chuyển trạng thái/gán việc hợp lệ đã lưu phát sinh **WIP Override (`FR-PRJ-002.4` / `BL-PRJ-002.2`)** hoặc vượt ngưỡng Tier 1 WIP cá nhân trên các cột cấu hình `wip_limit != NULL` (không tính các lần kéo thả bị chặn `HTTP 403`), và $N_{\text{transitions}}$ là tổng số lượt chuyển trạng thái hợp lệ đi vào các cột có cấu hình `wip_limit != NULL`.
* **Ngưỡng Phân loại RAG & Phạm vi Hiển thị (`BL-ANA-001.2`, `BL-ANA-001.4`):**
  * **RED ($\text{CRS} \ge 60$):** Nguy hiểm — Kích hoạt *Management by Exception*, tự động leo thang lên `Portfolio Manager / CEO` & `Workspace Admin`.
  * **AMBER ($30 \le \text{CRS} < 60$):** Cảnh báo — Giao `PM` tự xử lý, không làm nhiễu Lãnh đạo.
  * **GREEN ($\text{CRS} < 30$):** An toàn.
  * **Role-Scoped Visibility (`BL-ANA-001.4`):** `CEO` / `Portfolio Manager` / `Workspace Admin` xem toàn Workspace; `PM` chỉ xem các Project được giao (`scoped_to_assigned_projects = true`); `Team Member` / `Guest` bị chặn `HTTP 403`.
* **Edge Cases Bắt buộc:** BVA chính xác tại `SPI = 0.80` (`+0`) vs `0.79` (`+35`), `CPI = 0.85` (`+0`) vs `0.84` (`+35`), `WIP Violation Rate = 20.0%` (`+0`) vs `20.1%` (`+15`), `CRS = 29` (`GREEN`) vs `30` (`AMBER`) vs `59` (`AMBER`) vs `60` (`RED`), và chống spam lặp alert khi Project giữ nguyên trạng thái `RED` (`EC-ANA-08`).

---

## 4. Giao Tiếp Hệ Thống & API Contracts

### 4.1 Danh Mục REST API Endpoints Hợp Nhất

Mọi API đều yêu cầu JWT Bearer Token (`FR-PRJ-000`), kiểm tra cô lập `workspace_id`, và trả lỗi chuẩn **RFC 7807 (`application/problem+json`)**.

| Phân Hệ | Method & Endpoint | Vai Trò Cho Phép | Mô Tả Hợp Đồng |
|---|---|---|---|
| `FR-KPI-001` | `POST /api/v2/workspaces/{workspace_id}/kpi/cycles/{cycle_code}/score-batch` | `Workspace Admin`, `HR Specialist`, `HR Manager` | Chạy batch tính `S_task` & tổng hợp `Employee_KPI_Scorecard` (`<= 5.0s` / 1,000 tasks) |
| `FR-KPI-001` | `GET /api/v2/workspaces/{workspace_id}/kpi/scorecards?cycle={YYYY-MM}` | `Workspace Admin`, `CEO`, `HR`, `PM` *(chỉ thành viên trong Project phụ trách nếu bật `PM_KPI_VIEW`)*, `Team Member` *(chỉ của mình)* | Đọc Scorecard; `Member` truy cập người khác $\rightarrow$ `HTTP 403` |
| `FR-KPI-001` | `PUT` / `DELETE /api/v2/workspaces/{workspace_id}/kpi/task-scores/{id}` | *(Bị khóa khi kỳ rời `OPEN`)* | Trả về **`HTTP 403 KPI_IMMUTABLE_RECORD`** cho mọi vai trò kể cả Admin (`BL-KPI-001.1`) |
| `FR-KPI-001` | `POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests` | `Workspace Admin`, `HR Manager`, `HR Specialist`, `PM` | Tạo yêu cầu điều chỉnh kèm `reason` ($\ge 20$ ký tự) & `delta_score` |
| `FR-KPI-001` | `POST /api/v2/workspaces/{workspace_id}/kpi/adjustment-requests/{id}/approve` | `Workspace Admin`, `HR Manager` | Duyệt Maker-Checker (`requester_id != approver_id`; tự duyệt $\rightarrow$ `403 SELF_APPROVAL_PROHIBITED`), sinh `KPI_Adjustment_Offset` |
| `FR-KPI-001` | `POST /api/v2/workspaces/{workspace_id}/kpi/cycles/{cycle_code}/sync-hrm` | `HR Manager` | Kích hoạt Outbound HRM Sync cho kỳ `APPROVED` (chưa duyệt $\rightarrow$ `409 CYCLE_NOT_APPROVED`) |
| `FR-RES-001` | `POST /api/v2/workspaces/{workspace_id}/resources/evaluate-assignment` | `Workspace Admin`, `Resource Manager`, `PM` | Preflight kiểm tra Tầng 1 WIP, Tầng 2 Overload (`> 1.1x`), `Bus Factor = 1`, `Member_Leave` và trả gợi ý |
| `FR-RES-001` | `GET /api/v2/workspaces/{workspace_id}/resources/risk-feed?severity={RED,AMBER}` | `Workspace Admin`, `CEO`, `Resource Manager`, `PM` *(project mình)* | Đọc danh sách `Resource_Risk_Alert` (`OPEN`, `ACKNOWLEDGED`, `RESOLVED`) |
| `FR-RES-001` | `PATCH /api/v2/workspaces/{workspace_id}/resources/risk-feed/{alert_id}` | `Workspace Admin`, `Resource Manager`, `PM` | Cập nhật `ACKNOWLEDGE` / `RESOLVED` có OCC `version` (`412` nếu xung đột) |
| `FR-FIN-001` | `PUT /api/v2/projects/{project_id}/evm/budget-config` | `Workspace Admin`, `Finance`, `PM` *(assigned)* | Cấu hình `BAC`, `pv_mode`, `pv_schedule` với OCC `version` |
| `FR-FIN-001` | `POST /api/v2/workspaces/{workspace_id}/finance/hourly-rates` | `Workspace Admin`, `Finance` | Thêm `Member_Hourly_Rate` gắn `effective_from` (non-retroactive) |
| `FR-FIN-001` | `GET /api/v2/projects/{project_id}/evm/dashboard?sprint_id=&as_of_date=` | `Workspace Admin`, `CEO`, `Finance`, `PM` *(assigned)* | Trả chỉ số `BAC/PV/EV/AC/SPI/CPI/EAC`, Burn Rate, cờ `EC-01` & `RATE_NOT_CONFIGURED` (`p95 <= 300ms`) |
| `FR-FIN-001` | `GET /api/v2/projects/{project_id}/evm/cost-breakdown` | `Workspace Admin`, `CEO`, `Finance`, `PM` *(masked)* | Chi tiết giờ & chi phí; `PM` không có `FINANCE_RATE_VIEW` nhận `hourly_rate: null` |
| `FR-ANA-001` | `GET /api/v2/analytics/rag-heatmap?workspace_id=&rag_filter=` | `Workspace Admin`, `CEO`, `PM` *(chỉ project được giao)* | Ma trận RAG Heatmap & `CRS` 4 chiều qua Read-Model/Redis Cache (`p95 <= 300ms`) |
| `FR-ANA-001` | `GET /api/v2/analytics/projects/{project_id}/risk-breakdown` | `Workspace Admin`, `CEO`, `PM` *(assigned)* | Drill-down nguyên nhân cộng điểm `CRS` & danh sách `Risk_Escalation_Alert` |

### 4.2 Hợp Đồng Outbound HRM Sync (`POST` JSON + Mã hóa AES-256-GCM)

Khi `HR Manager` kích hoạt `Sync to HRM` cho kỳ `APPROVED` (`FR-KPI-001.4` / `Global RTM Ref: FR-KPI-002`):
- **Canonical Plaintext Record (trước khi mã hóa):**
  ```json
  {
    "cycle": "2026-09",
    "employee_id": "HRM-EMP-001",
    "total_score": 95.5,
    "grade": "A",
    "audit_hash": "sha256_hash_to_prevent_tampering"
  }
  ```
- **Outbound Transport & Encrypted Envelope (`POST /api/v1/payroll-sync` tới External HRM Endpoint):**
  - **Transport:** `TLS 1.2+ / 1.3`
  - **Headers:** `Content-Type: application/json`, `Idempotency-Key: <workspace_id>:<cycle>:<batch_seq>`, `X-OmniMer-Key-Version: v1`
  - **Body:** Bao bọc bằng mã hóa đối xứng **AES-256-GCM** (khóa lưu trên KMS/Secret Manager) gồm các trường `workspace_id`, `cycle`, `algorithm: "AES-256-GCM"`, `key_version`, `iv` (96-bit nonce), `auth_tag` (128-bit GCM tag), `ciphertext`, và `batch_audit_hash` (SHA-256).

### 4.3 Sự Kiện WebSocket & Escalation Alerts

Kế thừa khung thông điệp chuẩn `FR-PRJ-000` (`event_type`, `room_id`, `actor_id`, `payload`, `timestamp`, `sequence_id`):
1. **`RESOURCE_RISK_ALERT_TRIGGERED` (`FR-RES-001`):** Phát tới room `project:{project_id}` và `workspace:{workspace_id}:resource-feed` khi phát sinh `OVERLOAD_TIER2` (`RED`) hoặc `BUS_FACTOR_1` / `SKILL_GAP` (`AMBER`).
2. **`RAG_RED_ESCALATION` (`FR-ANA-001`):** Phát tới room `workspace:{workspace_id}:executive-radar` (chỉ nhận bởi `Portfolio Manager / CEO` và `Workspace Admin`) và gửi In-app/Email notification khi `prev_rag != RED && new_rag == RED` (`CRS >= 60`).
3. **`KPI_BATCH_COMPLETED` (`FR-KPI-001`):** Phát tới `HR Specialist` / `HR Manager` khi batch chấm điểm `>= 1,000` tasks hoàn tất.

---

## 5. Yêu Cầu Phi Chức Năng (NFRs — ISO/IEC 25010)

Mọi yêu cầu phi chức năng của Phase 2 gắn với chỉ tiêu định lượng đo kiểm được và liên kết trực tiếp với bộ test trong `02_RTM_PHASE2_CONTROL_ANALYTICS.csv`:

| NFR ID | Nhóm ISO/IEC 25010 | Chỉ Tiêu Định Lượng Bắt Buộc (Measurable Target) | Cơ Chế Kỹ Thuật & Kiểm Chứng |
|---|---|---|---|
| **`NFR-P2-PERF-01`** | **Performance Efficiency** | 1) Động cơ Batch KPI (`FR-KPI-001.2`) xử lý hoàn tất **`<= 5.0 giây`** cho **`1,000` Root Tasks / 1 kỳ**.<br/>2) Các API đọc Dashboard (`FR-FIN-001` EVM, `FR-RES-001` Risk Feed, `FR-ANA-001` RAG Heatmap) đạt độ trễ **`p95 <= 300ms`**. | Batch vectorized SQL upsert trong transaction, read-model `EVM_Snapshot` & `Project_Risk_Snapshot` kết hợp Redis Cache (event-driven invalidation + TTL ngắn). Kiểm chứng bởi `TC-KPI-001.2b` và `TC-ANA-001.3b`. |
| **`NFR-P2-SEC-01`** | **Security (Cryptography & Integrity)** | 100% payload Outbound HRM Sync (`FR-KPI-001.4`) được mã hóa **AES-256-GCM** (nonce 96-bit, auth tag 128-bit), truyền tải trên **TLS 1.2+ / 1.3**, kèm chữ ký toàn vẹn **SHA-256** (`audit_hash`) trên từng bản ghi Scorecard và Offset. | Khóa mã hóa quản lý qua Secret Manager/KMS có `key_version`; không lưu plaintext payload ra log ứng dụng. Kiểm chứng bởi `TC-KPI-002.1a`. |
| **`NFR-P2-SEC-02`** | **Security (Multi-Tenancy, RBAC & Maker-Checker)** | 1) **100%** truy vấn DB và cache lọc theo `workspace_id` (`0%` rò rỉ chéo Tenant).<br/>2) **0%** rò rỉ `Hourly Rate` cá nhân cho `PM` (trừ khi có `FINANCE_RATE_VIEW`) và **0%** rò rỉ dữ liệu KPI/EVM/RAG cho `Team Member` (ngoài KPI bản thân) & `Guest` (**`HTTP 403`**).<br/>3) **100%** `Adjustment_Request` thực thi Maker-Checker (`requester_id != approver_id`; Self-Approval trả **`HTTP 403 SELF_APPROVAL_PROHIBITED`**). | Authorization Middleware + Query-level Scope Filtering (`allowed_project_ids`), field-level masking cho `PM`, và DB/API check `requester_id != approver_id`. Kiểm chứng bởi `TC-KPI-001.3b`, `TC-FIN-001.4a`, `TC-ANA-001.3a`. |
| **`NFR-P2-AUD-01`** | **Auditability & Immutability** | **100%** bản ghi điểm KPI khi kỳ ở trạng thái `LOCKED`/`APPROVED`/`SYNCED` và **100%** `KPI_Adjustment_Offset` là **Append-only bất biến** (chặn tuyệt đối `UPDATE`/`DELETE` kể cả `Workspace Admin`); thời gian lưu trữ Audit Log tối thiểu **`>= 7` năm** (hoặc **vĩnh viễn** đối với gói Enterprise). | Phân tách DB role/trigger chặn `UPDATE`/`DELETE` trên bảng khóa + ghi `audit_hash` SHA-256 + đẩy bản sao sang Immutable Audit Archive. Kiểm chứng bởi `TC-KPI-001.3a`. |
| **`NFR-P2-REL-01`** | **Reliability & Availability** | 1) Độ sẵn sàng hệ thống đạt **`>= 99.9%` uptime SLA** (~43.8 phút downtime/tháng tối đa).<br/>2) **100%** tác vụ nền (Open-cycle Reopen upsert, Outbound HRM Sync, tính lại `EVM_Snapshot` / `CRS`, sinh `Risk_Escalation_Alert`) phải **idempotent** (`0` chi trả trùng bảng lương, `0` bão alert trùng lặp). | Unique index `(contract_id, task_id)`, `Idempotency-Key` + retry backoff (`5s, 15s, 45s`) cho HRM Sync, OCC `version` (`HTTP 412`), và transition-guarded alert deduplication. Kiểm chứng bởi `TC-KPI-001.1b`, `TC-KPI-002.1b`, `TC-ANA-001.4a`. |

---

## 6. Tổng Hợp User Stories & Acceptance Criteria

Toàn bộ **9 User Stories (`US-*`)** của Phase 2 dưới đây đồng bộ 100% với 4 tài liệu FRD và 25 dòng kiểm thử trong [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv):

### 6.1 `US-KPI-001`: Động cơ tính KPI tự động & Chống gian lận (`FR-KPI-001.1`, `FR-KPI-001.2`)
**Là** HR Specialist, **Tôi muốn** hệ thống tự động tính điểm KPI cuối tháng dựa trên dữ liệu hoàn thành Task thực tế theo công thức cố định, **Để** đảm bảo tính công bằng, minh bạch và loại bỏ thao túng điểm số (Anti-Gaming).  
*(Ref Test Cases: `TC-KPI-001.1a`, `TC-KPI-001.1b`, `TC-KPI-001.2a`, `TC-KPI-001.2b`)*

```gherkin
Scenario: TC-KPI-001.1a — Tính S_task Happy Path và phạt đúng hạn -0.1 mỗi ngày trễ
  Given Root Task T-101 có story_points = 5 (W_size = 5.0), reopen_count = 0, wip_violation_count = 0
  And kỳ đánh giá "2026-09" đang ở trạng thái "OPEN"
  When Developer hoàn thành Task T-101 trễ đúng 2 ngày so với due_date
  Then hệ thống tính C_ontime = max(0.0, 1.0 - 0.1 * 2) = 0.8, C_quality = 1.0, C_wip = 1.0
  And lưu Task_KPI_Score với S_task = 5.0 * (0.5 * 0.8 + 0.3 * 1.0 + 0.2 * 1.0) = 4.50

Scenario: TC-KPI-001.1b — Phạt Reopen, WIP Override, chặn sàn 0.0 và Open-Cycle Reopen Idempotency
  Given Root Task T-102 (W_size = 3.0) đã hoàn thành lần 1 trong kỳ "OPEN" và từng có 1 lần WIP Override (wip_violation_count = 1)
  When Task T-102 bị Reopen rồi hoàn thành lại (Done -> Reopen -> Done) trễ 12 ngày (và từng có 1 lần kéo vượt WIP bị chặn HTTP 403 không tính)
  Then hệ thống chỉ upsert duy nhất 1 bản ghi Task_KPI_Score cho cặp (cycle_id, T-102)
  And C_ontime = 0.0 (floor), C_quality = 0.8, C_wip = 0.8, S_task = 3.0 * (0.5 * 0.0 + 0.3 * 0.8 + 0.2 * 0.8) = 1.20

Scenario: TC-KPI-001.2a & TC-KPI-001.2b — Tổng hợp Scorecard tháng, audit_hash và Batch SLA <= 5.0s
  Given kỳ đánh giá "2026-09" có 1,000 Root Tasks đã Done trong Workspace
  When HR Specialist kích hoạt batch tổng hợp Scorecard tháng
  Then batch hoàn thành trong thời gian <= 5.0 giây (NFR-P2-PERF-01)
  And mỗi Employee_KPI_Scorecard đều có total_score, grade và audit_hash SHA-256 hợp lệ
```

### 6.2 `US-KPI-002`: Xuất dữ liệu KPI sang HRM (`FR-KPI-001.4` / `Global RTM Ref: FR-KPI-002`)
**Là** HR Manager, **Tôi muốn** nhấn nút "Chốt kỳ lương & Sync to HRM" sau khi kỳ KPI đã được duyệt, **Để** hệ thống tự động đẩy dữ liệu điểm năng suất đã mã hóa sang phần mềm HRM/Payroll một cách an toàn và không trùng lặp.  
*(Ref Test Cases: `TC-KPI-002.1a`, `TC-KPI-002.1b`)*

```gherkin
Scenario: TC-KPI-002.1a — Đồng bộ thành công sang HRM với Payload mã hóa AES-256-GCM
  Given kỳ đánh giá "2026-09" đã chuyển sang trạng thái "APPROVED"
  When tôi nhấn nút "Sync to HRM"
  Then hệ thống gửi POST request mã hóa AES-256-GCM qua TLS 1.2+/1.3 gồm (cycle, employee_id, total_score, grade, audit_hash) kèm Idempotency-Key
  And khi HRM trả về HTTP 200 OK, trạng thái kỳ cập nhật thành "SYNCED"

Scenario: TC-KPI-002.1b — Chặn Sync khi kỳ chưa duyệt & Retry idempotent khi HRM lỗi 503
  Given kỳ đánh giá "2026-10" đang ở trạng thái "OPEN" hoặc "LOCKED"
  When HR Manager gọi Sync to HRM cho kỳ "2026-10"
  Then hệ thống chặn với HTTP 409 (CYCLE_NOT_APPROVED)
  When kỳ "2026-09" đã "APPROVED" gặp lỗi HTTP 503 từ HRM Endpoint
  Then worker retry với cùng Idempotency-Key và ghi log FAILED để tránh tạo trùng bảng lương
```

### 6.3 `US-KPI-003`: Bảo vệ Bất biến Audit Log & Điều chỉnh Bù trừ Maker-Checker (`FR-KPI-001.3`)
**Là** Workspace Admin / HR Manager, **Tôi muốn** mọi điểm KPI đã chốt không thể bị chỉnh sửa trực tiếp và mọi ngoại lệ đều phải đi qua quy trình yêu cầu bù trừ có kiểm duyệt chéo, **Để** bảo toàn tính liêm chính dữ liệu phục vụ thanh tra nội bộ và tính lương.  
*(Ref Test Cases: `TC-KPI-001.3a`, `TC-KPI-001.3b`)*

```gherkin
Scenario: TC-KPI-001.3a — Chặn sửa/xóa trực tiếp điểm số đã chốt (kể cả Admin)
  Given kỳ đánh giá "2026-09" đã ở trạng thái "LOCKED"
  When Workspace Admin hoặc HR Manager gửi lệnh UPDATE/DELETE trực tiếp lên Task_KPI_Score
  Then hệ thống từ chối với HTTP 403 (KPI_IMMUTABLE_RECORD) và giữ nguyên bản ghi gốc

Scenario: TC-KPI-001.3b — Quy trình Adjustment_Request, Maker-Checker và sinh Offset Record
  Given kỳ đánh giá "2026-09" đã "LOCKED"
  When HR Specialist (Maker) tạo Adjustment_Request với delta_score = +0.50 và reason hợp lệ
  And chính HR Specialist đó cố gắng tự phê duyệt yêu cầu của mình
  Then hệ thống chặn với HTTP 403 (SELF_APPROVAL_PROHIBITED)
  When HR Manager khác (Checker, approver_id != requester_id) phê duyệt Adjustment_Request
  Then hệ thống giữ nguyên bản ghi gốc và sinh mới 1 KPI_Adjustment_Offset (+0.50) kèm audit_hash
```

### 6.4 `US-RES-001`: Cảnh báo Quá tải 2 Tầng & Bus Factor = 1 (`FR-RES-001.1`, `FR-RES-001.2`, `FR-RES-001.3`)
**Là** Resource Manager, **Tôi muốn** hệ thống cảnh báo tức thì khi một nhân sự bị giao việc vượt giới hạn WIP Tầng 1, vượt ngưỡng Overload Tầng 2 (`> 110%` Velocity TB 3 Sprint), hoặc là điểm nghẽn kỹ năng duy nhất (`Bus Factor = 1`), **Để** kịp thời điều phối san sẻ nguồn lực, tránh cháy tiến độ và giảm rủi ro phụ thuộc cá nhân.  
*(Ref Test Cases: `TC-RES-001.1a`, `TC-RES-001.2a`, `TC-RES-001.2b`, `TC-RES-001.3a`)*

```gherkin
Scenario: TC-RES-001.1a — Kiểm tra Tầng 1 (WIP Limit thời gian thực từ Phase 1 FR-PRJ-002)
  Given cột "In Progress" có Workflow_Status.wip_limit = 3 và đang có sẵn 3 Root Tasks
  When Team Member kéo thêm Root Task thứ 4 vào cột "In Progress"
  Then hệ thống chặn ở Tầng 1 với HTTP 403 (WIP_LIMIT_EXCEEDED) và rollback UI
  When PM thực hiện kéo Task thứ 4 kèm "WIP Override"
  Then Task được chuyển thành công kèm cảnh báo Tầng 1 và ghi nhận sự kiện override

Scenario: TC-RES-001.2a & TC-RES-001.3a — Cảnh báo Đỏ Tier 2 Overload (> 110%) và Vàng Bus Factor = 1
  Given Developer A có Velocity_TB_3_Sprint = 20 SP (ngưỡng 1.1x = 22 SP), đang giữ 19 SP (95% baseline)
  And trong Project chỉ có duy nhất 1 thành viên ACTIVE (Developer A) sở hữu Skill Tag "DevOps"
  When tôi assign thêm 1 Root Task 5 SP yêu cầu Skill Tag "DevOps" cho Developer A
  Then tổng Workload Tầng 2 = 24 SP (120% > 22 SP)
  And hệ thống hiển thị Red Alert "Cảnh báo Overload: Workload 24 SP vượt ngưỡng 110% Velocity TB 3 Sprint (22 SP)"
  And đồng thời hiển thị Amber Warning "Bus Factor = 1: Chỉ có 1 thành viên ACTIVE sở hữu kỹ năng DevOps"

Scenario: TC-RES-001.2b — BVA ngưỡng 110% (22 SP vs 23 SP), Root-Task-Only & Fallback 0 Sprint CLOSED
  Given Developer A có Velocity_TB_3_Sprint = 20 SP (ngưỡng 22.0 SP) và đang giữ 17 SP
  When assign thêm Root Task 5 SP (tổng = 22 SP đúng bằng 110%) -> hệ thống KHÔNG bật Red Alert
  When đổi sang Root Task 6 SP có kèm 2 Subtasks (tổng Subtasks = 4 SP) -> hệ thống chỉ cộng 6 SP (tổng = 23 SP > 22 SP) và bật Red Alert
  Given Developer B có 0 Sprint CLOSED với default_sprint_velocity_sp = 15 SP
  When assign 16 SP Root Tasks (16 <= 16.5 SP) -> không chia cho 0, gắn nhãn BASELINE_ESTIMATED và chưa bật Red Alert
```

### 6.5 `US-RES-002`: Theo dõi Risk Feed & Xử lý Rủi ro Nguồn lực (`FR-RES-001.4`)
**Là** Project Manager / Resource Manager, **Tôi muốn** xem danh sách tập trung các cảnh báo quá tải và `Bus Factor = 1`, kèm gợi ý thành viên thay thế hoặc ghi nhận xử lý, **Để** chủ động giảm tải trước khi rủi ro ảnh hưởng tới chỉ số sức khỏe tổng thể (`CRS`) của dự án.  
*(Ref Test Case: `TC-RES-001.3b`)*

```gherkin
Scenario: TC-RES-001.3b — Hiển thị Risk Feed và tự động Resolve cảnh báo Bus Factor = 1
  Given Project P đang có cảnh báo AMBER "Bus Factor = 1" cho Skill Tag "DevOps"
  When Resource Manager mở "Resource Risk Feed" và lọc mức AMBER/RED
  Then hệ thống trả về danh sách Resource_Risk_Alert thuộc đúng workspace_id hiện tại
  When PM thêm thành viên ACTIVE thứ 2 sở hữu Skill Tag "DevOps" vào Project P
  Then hệ thống tự động chuyển alert BUS_FACTOR_1 sang RESOLVED và gỡ cờ +15 pts khỏi CRS
```

### 6.6 `US-FIN-001`: Earned Value Management (EVM) Dashboard & RBAC Protection (`FR-FIN-001.1`, `FR-FIN-001.2`, `FR-FIN-001.3`)
**Là** Portfolio Manager / CEO (hoặc Project Manager được phân công), **Tôi muốn** xem biểu đồ Burn Rate và các chỉ số tài chính `BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC` của dự án theo thời gian thực, **Để** biết dự án đang chi tiêu đúng kế hoạch hay bị thâm hụt ngân sách (`CPI < 1.0`) và dự báo tổng chi phí cuối kỳ (`EAC`), đồng thời bảo mật đơn giá lương cá nhân.  
*(Ref Test Cases: `TC-FIN-001.1a`, `TC-FIN-001.2a`, `TC-FIN-001.2b`, `TC-FIN-001.3b`, `TC-FIN-001.4a`)*

```gherkin
Scenario: TC-FIN-001.2a & TC-FIN-001.2b — Hiển thị CPI màu Đỏ và biểu đồ Burn Rate khi CPI < 1.0
  Given dự án có BAC = 100,000 USD, PV = 50,000 USD, 45/100 Root Task SP đã Done (EV = 45,000 USD), AC = 54,000 USD
  When Portfolio Manager / CEO mở tab "Financial EVM"
  Then hệ thống hiển thị EV = 45,000 USD, AC = 54,000 USD, SPI = 0.90, CPI = 0.8333 (màu Đỏ "OVER_BUDGET"), EAC = 120,000.00 USD (tính từ CPI chưa làm tròn 45,000/54,000)
  And biểu đồ Burn Rate vẽ đường AC vượt lên trên đường EV và đường PV

Scenario: TC-FIN-001.1a & TC-FIN-001.3b — Effective-Dated Hourly Rate, Reopen EV & Zero-Division Guards
  Given Dev A có Time_Log tháng 9/2026 tính theo 40 USD/h (effective 2026-09-01) và Root Task T1 (10 SP) có 2 Subtasks đã Done
  When Admin thêm Hourly Rate 50 USD/h (effective 2026-10-01) và QA Reopen Task T1 (completed_at = NULL)
  Then AC tháng 9/2026 giữ nguyên theo 40 USD/h (không hồi tố) và EV tự động trừ 10 SP (không đếm trùng Subtasks)
  Given dự án mới có PV = 0 và AC = 0
  When mở tab "Financial EVM" -> trả HTTP 200 với SPI = "N/A", CPI = "N/A", EAC = "N/A" (không lỗi chia 0)

Scenario: TC-FIN-001.4a — Bảo mật Hourly Rate giữa PM, Team Member và Portfolio Manager
  Given hệ thống đang lưu Member_Hourly_Rate
  When PM không có FINANCE_RATE_VIEW mở EVM Dashboard của dự án được giao
  Then PM xem được BAC/PV/EV/AC/SPI/CPI/EAC tổng hợp nhưng hourly_rate cá nhân bị masked (null)
  When Team Member hoặc Guest gọi API EVM hoặc API Hourly Rate -> hệ thống trả HTTP 403 Forbidden
```

### 6.7 `US-FIN-002`: Cảnh báo Thiếu Timesheet (`EC-01`) Tránh `CPI` Cao Ảo (`FR-FIN-001.4`)
**Là** Project Manager / Portfolio Manager, **Tôi muốn** hệ thống tự động cảnh báo màu Vàng khi tổng giờ nhân sự đã log trong Sprint thấp hơn `80%` tổng giờ kỳ vọng, **Để** phát hiện sớm tình trạng quên log timesheet khiến `AC` thấp giả tạo và làm sai lệch chỉ số `CPI` (`CPI` cao ảo).  
*(Ref Test Case: `TC-FIN-001.3a`)*

```gherkin
Scenario: TC-FIN-001.3a — Kích hoạt cảnh báo màu Vàng EC-01 và kiểm tra biên 80.0% vs 79.9%
  Given Sprint có Expected hours = 100.0h (dẫn xuất từ Member_Capacity - approved Member_Leave Thứ 2-Thứ 6 của FR-PRJ-011)
  When tổng Logged hours từ FR-PRJ-014 đạt đúng 80.0h (80.0%) -> ec01_warning_triggered = false
  When tổng Logged hours đạt 79.9h (79.9% < 80%)
  Then hệ thống hiển thị Banner cảnh báo màu Vàng (Amber/Yellow Warning) EC-01 cảnh báo CPI có thể cao ảo
```

### 6.8 `US-ANA-001`: Bảng màu Rủi ro Tổng hợp (`CRS` & Leadership RAG Heatmap) (`FR-ANA-001.1`, `FR-ANA-001.2`, `FR-ANA-001.3`)
**Là** Portfolio Manager / CEO (hoặc Workspace Admin), **Tôi muốn** xem bảng ma trận RAG Heatmap hiển thị mức độ rủi ro tổng hợp (`CRS` 0–100) của toàn bộ các dự án trong Workspace trên một màn hình duy nhất, **Để** nắm bắt tức thì sức khỏe tổng thể về tiến độ, ngân sách, nhân sự và kỷ luật WIP mà không phải kiểm tra thủ công từng dự án.  
*(Ref Test Cases: `TC-ANA-001.1a`, `TC-ANA-001.1b`, `TC-ANA-001.2a`, `TC-ANA-001.3a`, `TC-ANA-001.3b`)*

```gherkin
Scenario: TC-ANA-001.1a, TC-ANA-001.1b & TC-ANA-001.2a — Tính CRS, BVA biên, Zero-Denominator Guard & Phân loại RAG
  Given Project A (SPI=0.75, CPI=0.82, Bus Factor=1, WIP Violation=10.0%) -> CRS = 85 -> RED (>= 60)
  And Project B (SPI=0.92, CPI=0.95, Bus Factor=1, WIP Violation=25.0%) -> CRS = 30 -> AMBER (30..59)
  And Project C (SPI=0.80, CPI=0.85, không Bus Factor=1, WIP Violation=20.0%) -> CRS = 0 -> GREEN (< 30)
  And Project Z mới khởi tạo (PV=0 => SPI=N/A, AC=0 => CPI=N/A, N_transitions=0 => WIP Violation=0.0%)
  When hệ thống tính CRS cho Project Z
  Then không chia cho 0, không cộng +35 giả tạo, CRS = 0 kèm cờ "INSUFFICIENT_DATA"

Scenario: TC-ANA-001.3a & TC-ANA-001.3b — Role-Scoped Visibility & Latency p95 <= 300ms
  Given Workspace có 10 dự án, trong đó PM "An" quản lý 2 dự án
  When PM "An" gọi GET /api/v2/analytics/rag-heatmap
  Then API trả về HTTP 200 chỉ gồm đúng 2 dự án của PM "An" với độ trễ p95 <= 300ms (NFR-P2-PERF-01)
  When Team Member hoặc Guest gọi API Heatmap -> trả về HTTP 403 Forbidden
```

### 6.9 `US-ANA-002`: Cảnh báo `RED` Escalation (Management by Exception) & Risk Breakdown Drill-down (`FR-ANA-001.4`)
**Là** Portfolio Manager / CEO, **Tôi muốn** nhận cảnh báo tự động ngay khi một dự án chuyển sang vùng **Đỏ** (`CRS >= 60`) và bấm vào ô dự án trên Heatmap để xem chi tiết nguyên nhân rủi ro, **Để** can thiệp kịp thời vào đúng dự án khủng hoảng theo nguyên tắc **Management by Exception** mà không bị quá tải bởi các cảnh báo cấp `AMBER` do PM tự xử lý.  
*(Ref Test Case: `TC-ANA-001.4a`)*

```gherkin
Scenario: TC-ANA-001.4a — RED Escalation, Non-Escalation on AMBER, Deduplication & Drill-down
  Given Project "OmniMer Core" đang ở AMBER (CRS = 50)
  When CPI giảm xuống 0.83 (< 0.85) làm CRS tăng lên 85 (>= 60)
  Then Project chuyển sang RED, tạo 1 Risk_Escalation_Alert (OPEN) và phát WebSocket RAG_RED_ESCALATION tới CEO/Admin
  And click vào ô RED hiển thị chi tiết drill-down 3 nguyên nhân cộng điểm (SPI, CPI, Bus Factor = 1)
  Given Project khác chuyển sang AMBER (CRS = 45) -> KHÔNG phát escalation lên CEO
  Given Project "OmniMer Core" đã RED -> CRS tăng tiếp từ 85 lên 100 KHÔNG tạo alert trùng lặp
```

---

## 7. Ma Trận Liên Kết & Tài Liệu Tham Chiếu

### 7.1 Bộ Tài Liệu Phase 2: Control & Analytics (9 Deliverables)
- **Tổng quan Module:** [`README.md`](./README.md)
- **Từ điển Thuật ngữ & Metric Contracts:** [`00_domain_terminology.md`](./00_domain_terminology.md)
- **Lộ trình Triển khai (Phase 2.1 → 2.4):** [`00_DEVELOPMENT_PHASES_ROADMAP.md`](./00_DEVELOPMENT_PHASES_ROADMAP.md)
- **FRD 1 — Scoring Engine & HRM Sync (`FR-KPI-001` / `FR-KPI-002`):** [`FR-KPI-001_scoring_engine_hrm_sync.md`](./FR-KPI-001_scoring_engine_hrm_sync.md)
- **FRD 2 — Capacity & Bus Factor Alert (`FR-RES-001`):** [`FR-RES-001_capacity_bus_factor_alert.md`](./FR-RES-001_capacity_bus_factor_alert.md)
- **FRD 3 — Financial EVM (`FR-FIN-001`):** [`FR-FIN-001_financial_evm.md`](./FR-FIN-001_financial_evm.md)
- **FRD 4 — Leadership RAG Heatmap (`FR-ANA-001`):** [`FR-ANA-001_leadership_rag_heatmap.md`](./FR-ANA-001_leadership_rag_heatmap.md)
- **Master SRS (Tài liệu này):** [`01_SRS_PHASE2_CONTROL_ANALYTICS.md`](./01_SRS_PHASE2_CONTROL_ANALYTICS.md)
- **Ma trận Truy vết 25 dòng (`OBJ -> BR -> FR -> US -> TC`):** [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv)
- **Tài liệu Nguồn Hợp nhất (Read-only Baseline Reference):** [`PHASE2_CONTROL_ANALYTICS_MERGED.md`](./PHASE2_CONTROL_ANALYTICS_MERGED.md)

### 7.2 Tài Liệu Nghiệp Vụ & Phase 1 Nền Tảng Liên Quan
- **Business Context & Global RTM:** [`1-BRD.md`](../01-business-context/1-BRD.md) · [`2-VISION_AND_SCOPE.md`](../01-business-context/2-VISION_AND_SCOPE.md) · [`01_global_use_case_diagram.md`](../01_global_use_case_diagram.md) · [`RTM.csv`](../05-traceability/RTM.csv)
- **Phase 1 Tổng quan & Chuẩn Kiến trúc:** [`OmniProject Core README`](../02-phase1-omniproject/omniproject_core/README.md) · [`Từ điển Phase 1`](../02-phase1-omniproject/omniproject_core/00_domain_terminology.md) · [`Roadmap Phase 1`](../02-phase1-omniproject/omniproject_core/00_DEVELOPMENT_PHASES_ROADMAP.md) · [`SRS Phase 6 Reference`](../02-phase1-omniproject/omniproject_core/phase_6/10_SRS_PHASE6_PORTFOLIO_ANALYTICS_INTEGRATIONS.md)
- **Phase 1 Prerequisite FRDs:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-010`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-010_portfolio_multi_project.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) · [`FR-PRJ-012`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) · [`FR-PRJ-014`](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-014_time_tracking.md)
