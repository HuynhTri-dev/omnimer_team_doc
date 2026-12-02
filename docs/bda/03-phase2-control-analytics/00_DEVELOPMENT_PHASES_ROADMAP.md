# Phase 2: Control & Analytics — Lộ trình Phát triển theo Giai đoạn (Development Phases Roadmap)

> **Mục tiêu:** Phân rã 4 phân hệ tính năng cốt lõi (**16 Sub-features**, **9 User Stories**, **25 Test Cases**) của **Phase 2: Control & Analytics** thành lộ trình triển khai tuần tự 4 tiểu giai đoạn (`Phase 2.1 → Phase 2.4`). Thứ tự này đảm bảo đồ thị phụ thuộc dữ liệu từ Phase 1 và nội bộ Phase 2 luôn khép kín, không phải thiết kế lại schema, và kiểm định được độc lập từng cổng chất lượng (Verification Gate).

---

## 🧭 Đồ thị Phụ thuộc & Trình tự Triển khai (DAG — Directed Acyclic Graph)

Khác với Phase 1 xây dựng thực thể nền tảng từ dưới lên (Organization → Task → Views → Agile → Time → Portfolio), Phase 2 xây dựng các **Động cơ Kiểm soát & Phân tích (Control & Analytics Engines)** tiêu thụ dữ liệu từ các phân hệ Phase 1 đã hoàn thành (`FR-PRJ-000`, `FR-ORG-001`, `FR-PRJ-002`, `FR-PRJ-008`, `FR-PRJ-009`, `FR-PRJ-011`, `FR-PRJ-012`, `FR-PRJ-014`):

```mermaid
flowchart TD
    P1["✅ Phase 1 Prerequisite Gate: OmniProject Core<br/>(FR-PRJ-000 RBAC/Multi-tenant, FR-PRJ-002 WIP, FR-PRJ-008 DoD,<br/>FR-PRJ-009 Sprint, FR-PRJ-011 Capacity/Leave, FR-PRJ-012 Velocity, FR-PRJ-014 Time Log)<br/><b>[COMPLETED BASELINE]</b>"]

    P21["📊 Phase 2.1: Scoring Engine & HRM Sync<br/>(FR-KPI-001.1..001.4 — S_task, C_wip, Immutable Log,<br/>Adjustment_Request Maker-Checker & Encrypted HRM Sync)<br/><b>[MILESTONE 2.1]</b>"]

    P22["👥 Phase 2.2: Capacity & Bus Factor Alert<br/>(FR-RES-001.1..001.4 — 2-Tier Overload Check,<br/>Velocity_TB_3_Sprint x 1.1 & Bus Factor = 1)<br/><b>[MILESTONE 2.2]</b>"]

    P23["💰 Phase 2.3: Financial EVM<br/>(FR-FIN-001.1..001.4 — BAC, PV, EV, Effective-Dated AC,<br/>SPI/CPI/EAC & EC-01 Timesheet Guard)<br/><b>[MILESTONE 2.3]</b>"]

    P24["🚦 Phase 2.4: Leadership RAG Heatmap & QA Hardening<br/>(FR-ANA-001.1..001.4 — CRS 0-100, RAG Classification,<br/>Security/RBAC, Performance & 25-Case RTM Verification)<br/><b>[MILESTONE 2.4]</b>"]

    P1 -->|"WIP Override (C_wip), DoD Done/Reopen, RBAC"| P21
    P1 -->|"WIP Tier 1, Sprint SP, Velocity_TB_3_Sprint"| P22
    P1 -->|"Time_Log (AC), Member_Capacity/Leave (EC-01)"| P23
    P1 -->|"WIP Violation Rate (%)"| P24

    P21 -->|"Chuẩn hóa Audit Trail & Metric Contract Pattern"| P22
    P22 -->|"Bus Factor = 1 (+15 pts)"| P24
    P23 -->|"SPI < 0.8 (+35 pts) & CPI < 0.85 (+35 pts)"| P24

    style P1 fill:#e6f4ea,stroke:#137333,stroke-width:2px,color:#0d652d
    style P21 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P22 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P23 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P24 fill:#fce8e6,stroke:#c5221f,stroke-width:2px,color:#a50e0e
```

---

## 📌 Bảng Tổng hợp Các Giai đoạn Triển khai (Phases Breakdown)

| Tiểu Giai đoạn | Tên Giai đoạn (Phase Name) | Phân hệ Tính năng (`FR_ID`) | Số Sub-features | Điều kiện Tiên quyết (Prerequisites) | Hiện vật Bàn giao Chính (Deliverables) | Tiêu chí Cổng Kiểm định (Verification Gate) |
|---|---|---|---|---|---|---|
| **Phase 2.1** | **Scoring Engine & HRM Sync** | **`FR-KPI-001`** *(gồm ref `FR-KPI-002` tại `001.4`)* | 4 sub-features (`001.1`–`001.4`) | Phase 1: `FR-PRJ-000`, `FR-ORG-001`, `FR-PRJ-002` (`C_wip`), `FR-PRJ-008` (`Done`/DoD) | - `KPI_Metric_Contract`, `Task_KPI_Score`, `Employee_KPI_Scorecard`, `KPI_Adjustment_Request` (`Adjustment_Request`), `KPI_Adjustment_Offset`, `HRM_Sync_Batch_Log` schema<br/>- Batch Scoring Engine (`S_task`)<br/>- Encrypted `POST` HRM Sync Worker | - Công thức `S_task` khớp 100% (`0.5/0.3/0.2`), open-cycle upsert idempotent<br/>- Chặn 100% CRUD trực tiếp (`BL-KPI-001.1`) & Self-Approval (`HTTP 403`)<br/>- Batch 1,000 tasks $\le 5.0\text{s}$; payload AES-256-GCM + SHA-256 `audit_hash` |
| **Phase 2.2** | **Capacity & Bus Factor Alert** | **`FR-RES-001`** | 4 sub-features (`001.1`–`001.4`) | Phase 1: `FR-PRJ-002` (Tier 1 WIP), `FR-PRJ-009` (Sprint), `FR-PRJ-011` (Capacity/Leave), `FR-PRJ-012.2` (`Velocity_TB_3_Sprint`) + Phase 2.1 pattern | - `Skill_Tag`, `Member_Skill`, `Task_Required_Skill`, `Resource_Capacity_Profile`, `Resource_Risk_Alert` schema<br/>- 2-Tier Overload Calculator<br/>- `Bus Factor = 1` Detector | - Tầng 1 WIP + Tầng 2 `Workload > Velocity_TB_3_Sprint * 1.1` (chỉ Root Task)<br/>- BVA chính xác ngưỡng $110\%$ và fallback 0/1/2 Sprint `CLOSED`<br/>- Phát hiện đúng `Bus Factor = 1` (Amber Warning) |
| **Phase 2.3** | **Financial EVM** | **`FR-FIN-001`** | 4 sub-features (`001.1`–`001.4`) | Phase 1: `FR-PRJ-000` (RBAC), `FR-PRJ-008`/`009` (`Done` SP), `FR-PRJ-011` (`Expected hours`), `FR-PRJ-014` (`Time_Log`) + Phase 2.2 baseline | - `Project_Budget_Config`, `Member_Hourly_Rate` (effective-dated), `EVM_Snapshot` (`ec01_warning_triggered`)<br/>- Real-time EVM Engine & Burn Rate API<br/>- `EC-01` Timesheet Warning Job | - Chính xác `EV`, `AC` (effective-dated không hồi tố), `SPI`, `CPI`, `EAC`<br/>- Zero-division guards (`PV=0`, `AC=0`, `CPI=0`) & Reopen `EV` exclusion<br/>- `EC-01` kích hoạt Amber Warning khi `Logged < 80% Expected`<br/>- PM bị che `Hourly Rate` cá nhân nếu thiếu `FINANCE_RATE_VIEW` |
| **Phase 2.4** | **Leadership RAG Heatmap & QA Hardening** | **`FR-ANA-001`** + Hardening | 4 sub-features (`001.1`–`001.4`) | Phase 1: `FR-PRJ-002` (`WIP Violation Rate`) + Phase 2.2 (`Bus Factor = 1`) + Phase 2.3 (`SPI`, `CPI`) | - `Project_Risk_Snapshot`, `Risk_Escalation_Alert` schema<br/>- `CRS` Aggregator & RAG Matrix UI<br/>- Bộ Test Security/Perf & Audit 25-case RTM | - `CRS` khớp 100% (`+35/+35/+15/+15`), zero-denominator guard cho `WIP Violation Rate`<br/>- Phân loại chuẩn `RED >= 60`, `AMBER 30-59`, `GREEN < 30`<br/>- Read API `p95 <= 300ms`; Pass 25/25 Test Cases (`UNIT`, `INTEGRATION`, `E2E`, `SECURITY`, `PERFORMANCE`) |

---

## 🔍 Chi tiết Từng Giai đoạn Triển khai

### 📊 Phase 2.1: Scoring Engine & HRM Sync (`FR-KPI-001`)
* **Phạm vi Nghiệp vụ:** Xây dựng lõi Metric Contract bất biến đầu tiên của Phase 2, tự động chuyển đổi kết quả thực thi Task từ Phase 1 thành điểm KPI minh bạch và đồng bộ bảo mật sang hệ thống HRM/Payroll.
* **Đặc tả Chi tiết:** [FR-KPI-001_scoring_engine_hrm_sync.md](./FR-KPI-001_scoring_engine_hrm_sync.md) (`FR-KPI-001.1` → `FR-KPI-001.4`, ánh xạ `Global RTM Ref: FR-KPI-002` cho chức năng Sync HRM).
* **Phụ thuộc Kỹ thuật:**
  * Sự kiện `Task -> DONE` và `Reopen` từ Phase 1 (`FR-PRJ-008`, `FR-PRJ-002`).
  * Bộ đếm `wip_violation_count` từ các lượt `WIP Override` (`FR-PRJ-002.4` / `BL-PRJ-002.2`) hoặc vượt Tier 1 WIP (bỏ qua các lượt bị chặn `HTTP 403`).
  * Cô lập Multi-tenant `workspace_id` và hệ thống phân quyền RBAC từ `FR-PRJ-000`.
* **Hiện vật Bàn giao & Nghiệm thu:**
  * [ ] Schema DB cho `KPI_Metric_Contract`, `Task_KPI_Score` (unique index `(contract_id, task_id)` hỗ trợ idempotent upsert trong kỳ `OPEN`), `Employee_KPI_Scorecard`, `KPI_Adjustment_Request` (`Adjustment_Request`), `KPI_Adjustment_Offset`, và `HRM_Sync_Batch_Log`.
  * [ ] Động cơ tính toán `S_task` đạt hiệu năng batch $\le 5.0\text{s}$ cho `1,000` Tasks/chu kỳ (`NFR-P2-PERF-01`).
  * [ ] Lớp bảo vệ DB/API chặn `UPDATE`/`DELETE` trực tiếp trên điểm đã chốt (`BL-KPI-001.1`) và chặn Self-Approval (`requester_id != approver_id`) với `HTTP 403 SELF_APPROVAL_PROHIBITED`.
  * [ ] Tích hợp Outbound `POST` JSON mã hóa **AES-256-GCM** qua TLS 1.2+/1.3 kèm chữ ký toàn vẹn **SHA-256** (`audit_hash`) và khóa retry idempotent (`TC-KPI-001.1a` → `TC-KPI-002.1b`).

---

### 👥 Phase 2.2: Capacity & Bus Factor Alert (`FR-RES-001`)
* **Phạm vi Nghiệp vụ:** Cung cấp lá chắn bảo vệ nguồn lực 2 tầng cho Resource Manager và Project Manager, ngăn ngừa quá tải ẩn trong Sprint và cảnh báo sớm nguy cơ đứt gãy tri thức (`Bus Factor = 1`).
* **Đặc tả Chi tiết:** [FR-RES-001_capacity_bus_factor_alert.md](./FR-RES-001_capacity_bus_factor_alert.md) (`FR-RES-001.1` → `FR-RES-001.4`).
* **Phụ thuộc Kỹ thuật:**
  * Tầng 1 kế thừa trực tiếp `Workflow_Status.wip_limit` và trạng thái thực thi từ `FR-PRJ-002`.
  * Tầng 2 tiêu thụ `story_points` của **Root Tasks** trong Sprint `ACTIVE` (`FR-PRJ-009`) và tính `Velocity_TB_3_Sprint` per-assignee từ tối đa `3` Sprint `CLOSED` gần nhất (`FR-PRJ-012.2`), kết hợp ngữ cảnh `Member_Capacity`/`Member_Leave` (`FR-PRJ-011`).
* **Hiện vật Bàn giao & Nghiệm thu:**
  * [ ] Schema `Skill_Tag`, `Member_Skill`, `Task_Required_Skill`, `Resource_Capacity_Profile` và `Resource_Risk_Alert`.
  * [ ] Bộ tính Tầng 2 Overload thực thi nghiêm ngặt ngưỡng $\text{Workload} > \text{Velocity\_TB\_3\_Sprint} \times 1.1$ (không đếm trùng Subtask; xử lý chuẩn fallback `0/1/2` Sprint `CLOSED`).
  * [ ] Bộ quét `Bus Factor = 1` (Amber Warning) và `Skill Gap` (`0` thành viên `ACTIVE` sở hữu kỹ năng) phát tín hiệu đầu vào sẵn sàng cho Phase 2.4 `CRS`.
  * [ ] Kiểm thử BVA chính xác tại điểm biên `Workload == 1.1 * Velocity` (An toàn) và `> 1.1 * Velocity` (Red Alert) (`TC-RES-001.1a` → `TC-RES-001.3b`).

---

### 💰 Phase 2.3: Financial EVM (`FR-FIN-001`)
* **Phạm vi Nghiệp vụ:** Kết nối tiến độ kỹ thuật (Story Points) với chi phí nhân công thực tế (`Time_Log` × `Hourly Rate`) để cung cấp bức tranh tài chính thời gian thực và ngăn ngừa bẫy báo cáo `CPI` cao ảo khi nhân sự quên log timesheet (`EC-01`).
* **Đặc tả Chi tiết:** [FR-FIN-001_financial_evm.md](./FR-FIN-001_financial_evm.md) (`FR-FIN-001.1` → `FR-FIN-001.4`).
* **Phụ thuộc Kỹ thuật:**
  * `Task.story_points` & `completed_at` của Root Tasks (`FR-PRJ-008`, `FR-PRJ-009`, `FR-PRJ-012`) để tính `EV` (loại trừ ngay khi Task bị Reopen).
  * `Time_Log` (`duration_minutes`, `logged_date`) từ `FR-PRJ-014` để tính `AC` theo `Hourly Rate` hiệu lực tại `logged_date`.
  * `Member_Capacity` & `Member_Leave` (`FR-PRJ-011`) để tính `Expected hours` cho Edge Case `EC-01`.
* **Hiện vật Bàn giao & Nghiệm thu:**
  * [ ] Schema `Project_Budget_Config` (`BAC`, `PV` curve), `Member_Hourly_Rate` (effective-dated `effective_from`), và `EVM_Snapshot` (kèm cờ `ec01_warning_triggered`).
  * [ ] Động cơ EVM tính chính xác `EV`, `AC`, `SPI`, `CPI`, `EAC` kèm guard chia `0` (`PV=0`, `AC=0`, `CPI=0` trả `N/A`), đảm bảo thay đổi `Hourly Rate` không hồi tố `AC` quá khứ.
  * [ ] Cảnh báo Vàng `EC-01` kích hoạt chuẩn xác khi `Logged hours < 80% Expected hours của Sprint`.
  * [ ] Kiểm thử bảo mật RBAC xác nhận che hoàn toàn `Hourly Rate` cá nhân đối với `PM` (trừ khi có `FINANCE_RATE_VIEW`) và chặn `HTTP 403` đối với `Team Member` / `Guest` (`TC-FIN-001.1a` → `TC-FIN-001.4a`).

---

### 🚦 Phase 2.4: Leadership RAG Heatmap & QA Hardening (`FR-ANA-001`)
* **Phạm vi Nghiệp vụ:** Hoàn thiện tầng điều hành cấp cao (*Management by Exception*) bằng việc hợp nhất tín hiệu từ Phase 2.2 (`Bus Factor = 1`), Phase 2.3 (`SPI`, `CPI`) và Phase 1 (`WIP Violation Rate`) thành `CRS` (0–100) và ma trận RAG Heatmap, đồng thời thực hiện đợt gia cố toàn diện (Security, Performance, Traceability Hardening) trên toàn bộ Phase 2.
* **Đặc tả Chi tiết:** [FR-ANA-001_leadership_rag_heatmap.md](./FR-ANA-001_leadership_rag_heatmap.md) (`FR-ANA-001.1` → `FR-ANA-001.4`), [01_SRS_PHASE2_CONTROL_ANALYTICS.md](./01_SRS_PHASE2_CONTROL_ANALYTICS.md), và [02_RTM_PHASE2_CONTROL_ANALYTICS.csv](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv).
* **Phụ thuộc Kỹ thuật:**
  * Đầu ra `SPI`, `CPI` từ Phase 2.3 (`FR-FIN-001`).
  * Đầu ra `Bus Factor = 1` từ Phase 2.2 (`FR-RES-001`).
  * Dữ liệu `N_wip_violations` và `N_transitions` từ Phase 1 (`FR-PRJ-002`).
* **Hiện vật Bàn giao & Nghiệm thu:**
  * [ ] Động cơ tính `CRS` (`SPI < 0.8` +35, `CPI < 0.85` +35, `Bus Factor = 1` +15, `WIP Violation Rate > 20%` +15), zero-denominator guard cho `WIP Violation Rate`, và cờ `INSUFFICIENT_DATA` khi `SPI/CPI = N/A`.
  * [ ] Ma trận RAG Heatmap phân loại chuẩn `RED >= 60`, `30 <= AMBER < 60`, `GREEN < 30`, kèm luồng Escalation tự động cho dự án `RED` và drill-down nguyên nhân.
  * [ ] **Performance Hardening (`NFR-P2-PERF-01`):** Độ trễ API đọc EVM, Resource Risk Feed và RAG Heatmap đạt `p95 <= 300ms` (read-optimized snapshots / materialized views).
  * [ ] **Security & Multi-Tenant Hardening (`NFR-P2-SEC-01`, `NFR-P2-SEC-02`, `NFR-P2-AUD-01`):** Kiểm thử thâm nhập RBAC/IDOR chéo `workspace_id`, kiểm chứng bất biến KPI, mã hóa AES-256-GCM và hoàn tất **25/25 Test Cases** trong `02_RTM_PHASE2_CONTROL_ANALYTICS.csv` (`TC-ANA-001.1a` → `TC-ANA-001.4a`).

---

## 🎯 Kế hoạch Hành động Tiếp theo (Execution Sequence)

1. **Hoàn thiện Bộ Đặc tả BDA Phase 2 (9 tài liệu):**
   - [x] Khởi tạo Tài liệu Tổng quan, Thuật ngữ Chuẩn hóa và Lộ trình (`README.md`, `00_domain_terminology.md`, `00_DEVELOPMENT_PHASES_ROADMAP.md`).
   - [x] Hoàn thiện 4 FRD chi tiết (`FR-KPI-001`, `FR-RES-001`, `FR-FIN-001`, `FR-ANA-001`).
   - [x] Hoàn thiện Master SRS (`01_SRS_PHASE2_CONTROL_ANALYTICS.md`) và Ma trận Truy vết 25 dòng (`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`).
2. **Kiểm định Chéo Đặc tả (BDA Gate Review):** Đối soát 100% tính nhất quán về công thức toán học, ngưỡng BVA, RBAC Matrix, cú pháp Mermaid/Markdown/CSV trên toàn bộ 9 tài liệu mà không chỉnh sửa tài liệu gốc `PHASE2_CONTROL_ANALYTICS_MERGED.md` và `02-phase1-omniproject/`.
3. **Chuyển giao Triển khai Kỹ thuật (`Phase 2.1 → 2.4`):** Đội Backend (`project_core`), Frontend (`frontend_otm`) và QA thực thi lần lượt từng tiểu giai đoạn theo đúng các cổng kiểm định (Verification Gate) đã chốt ở bảng trên.
