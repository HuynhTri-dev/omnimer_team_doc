# Phase 2: Control & Analytics — Business & Domain Architecture (BDA)

Chào mừng đến với bộ tài liệu Đặc tả Yêu cầu Nghiệp vụ & Kiến trúc Miền (BDA) cho phân hệ **Phase 2: Control & Analytics** của hệ thống **OmniMer Enterprise PMIS**. Phân hệ này đóng vai trò là **tầng kiểm soát điều hành (Governance & Control Layer)** được xây dựng trực tiếp trên nền tảng dữ liệu thực thi thời gian thực của [Phase 1: OmniProject Core](../02-phase1-omniproject/omniproject_core/README.md), tuân thủ chuẩn Enterprise SaaS (Multi-tenant `workspace_id`, RBAC phân lớp, Optimistic Concurrency Control, Immutable Audit Trail và mã hóa AES-256).

Bộ tài liệu bao gồm **4 Phân hệ Tính năng lớn (FRD)** với **16 Tính năng con (Sub-features)**, **9 User Stories (`US-*`)**, và **25 Test Cases (`TC-*`)**, đi kèm bộ từ điển thuật ngữ, lộ trình triển khai 4 tiểu giai đoạn, bản đặc tả SRS chuẩn IEEE 830 và ma trận truy vết RTM đầy đủ từ mục tiêu chiến lược đến kịch bản kiểm thử.

---

## 🧭 Triết lý Quản trị Cốt lõi (Governance Philosophy)

Phase 2 chuyển hóa dữ liệu vận hành thô từ Phase 1 (trạng thái Kanban, Story Points, WIP Override, Time Logs, lịch nghỉ phép) thành tín hiệu điều hành khách quan dựa trên 3 trụ cột:

1. **Anti-Gaming KPI (Metric Contracts & Audit Immutability):** Mọi điểm số KPI nhân sự (`S_task`) được tính tự động bằng công thức toán học khóa cứng (hardcoded Metric Contract theo `BR-005`), kết hợp đúng hạn ($0.5$), chất lượng QA ($0.3$), và kỷ luật luồng WIP ($0.2$). Điểm đã chốt được bảo vệ bất biến (`BL-KPI-001.1`), cấm tuyệt đối chỉnh sửa CRUD trực tiếp kể cả Workspace Admin; mọi điều chỉnh bắt buộc đi qua `Adjustment_Request` với cơ chế **Maker-Checker** và sinh **bản ghi bù trừ (`Offset Record`)**.
2. **Management by Exception (Quản trị theo Ngoại lệ):** Ban Lãnh đạo không cần vi mô quản lý (micromanagement) từng Task. Hệ thống tổng hợp **Composite Risk Score (`CRS`, thang 0–100)** để phân loại sức khỏe dự án theo ma trận **RAG (Red / Amber / Green)**: các dự án `GREEN` (< 30) vận hành tự chủ, `AMBER` (30–59) được PM chủ động xử lý, và chỉ các dự án `RED` ($\ge 60$) mới tự động leo thang (escalation) lên Lãnh đạo can thiệp.
3. **Earned Value & Capacity Control (Kiểm soát Giá trị Đạt được & Năng lực):** Kết hợp **Capacity Overload 2 tầng** (WIP Limit tức thì ở tầng Task + ngưỡng `> 1.1x` Velocity trung bình 3 Sprint ở tầng Resource) cùng cảnh báo **Bus Factor = 1** và bộ chỉ số **Financial EVM** (`BAC`, `PV`, `EV`, `AC`, `SPI`, `CPI`, `EAC`) có cơ chế chống mù dữ liệu timesheet (`EC-01`).

---

## 📚 Tài liệu Tổng hợp, Lộ trình & Truy vết (Master Index)

> - **Từ điển Thuật ngữ & Công thức Chuẩn hóa:** Xem định nghĩa đầy đủ về `S_task`, `C_wip`, `Adjustment_Request`, `Bus Factor`, `EVM`, `EC-01`, `CRS` và RBAC tại [**00_domain_terminology.md**](./00_domain_terminology.md).
> - **Lộ trình Triển khai 4 Tiểu giai đoạn (Phase 2.1 → 2.4):** Xem đồ thị phụ thuộc DAG, điều kiện tiên quyết từ Phase 1 và cổng kiểm định tại [**00_DEVELOPMENT_PHASES_ROADMAP.md**](./00_DEVELOPMENT_PHASES_ROADMAP.md).
> - **Tài liệu Đặc tả Phần mềm (SRS — IEEE 830 / ISO 25010):** Xem kiến trúc tổng thể, Data Dictionary, API Contracts và các mục tiêu phi chức năng (NFRs) tại [**01_SRS_PHASE2_CONTROL_ANALYTICS.md**](./01_SRS_PHASE2_CONTROL_ANALYTICS.md).
> - **Ma trận Truy vết Yêu cầu (RTM — CSV RFC 4180):** Xem liên kết 25 dòng chuẩn `OBJ -> BR -> FR -> US -> TC` tại [**02_RTM_PHASE2_CONTROL_ANALYTICS.csv**](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv).
> - **Tài liệu Nguồn Hợp nhất (Baseline Reference — Chỉ đọc):** Đối chiếu bản đặc tả hợp nhất gốc tại [**PHASE2_CONTROL_ANALYTICS_MERGED.md**](./PHASE2_CONTROL_ANALYTICS_MERGED.md).

---

## 🎯 Mục tiêu Kinh doanh & Liên kết BRD (BRD Summary)

Theo tài liệu [Business Requirements Document (1-BRD.md)](../01-business-context/1-BRD.md) và [Product Vision & Scope (2-VISION_AND_SCOPE.md)](../01-business-context/2-VISION_AND_SCOPE.md), toàn bộ Phase 2 được thiết kế để hiện thực hóa trực tiếp mục tiêu chiến lược **`OBJ-03`** (*Provide Strategic Governance & Clear Workflow for Leadership*) cùng hai luật nghiệp vụ nền tảng **`BR-003`** và **`BR-005`**, đồng bộ với ma trận truy vết tổng thể [RTM.csv](../05-traceability/RTM.csv):

| Mã Mục tiêu (`OBJ_ID`) | Luật BRD Cha | Phân hệ Phase 2 Đáp ứng | Giá trị Kinh doanh & Thước đo Thành công |
|---|---|---|---|
| **`OBJ-03/OBJ-PERFORMANCE`** | `BR-005` | [**FR-KPI-001**](./FR-KPI-001_scoring_engine_hrm_sync.md) *(gồm ref `FR-KPI-002`)* | Loại bỏ đánh giá cảm tính và thao túng điểm KPI thông qua công thức `S_task` khóa cứng, nhật ký bất biến `BL-KPI-001.1`, luồng bù trừ Maker-Checker và đồng bộ mã hóa AES-256 sang HRM/Payroll. |
| **`OBJ-03/OBJ-RESOURCING`** | `BR-003` | [**FR-RES-001**](./FR-RES-001_capacity_bus_factor_alert.md) | Ngăn ngừa kiệt sức nhân sự và điểm nghẽn tri thức đơn lẻ bằng cơ chế cảnh báo Overload 2 tầng (`WIP Limit` + `> 110%` Rolling 3-Sprint Velocity) và phát hiện rủi ro `Bus Factor = 1`. |
| **`OBJ-03/OBJ-FINANCIAL`** | `BR-005` | [**FR-FIN-001**](./FR-FIN-001_financial_evm.md) | Minh bạch hóa tốc độ tiêu thụ ngân sách và tiến độ thực tế qua bộ chỉ số EVM thời gian thực (`EV`, `AC`, `SPI`, `CPI`, `EAC`) cùng cơ chế phát hiện thiếu log công (`EC-01`). |
| **`OBJ-03/OBJ-GOVERNANCE`** | `BR-003`, `BR-005` | [**FR-ANA-001**](./FR-ANA-001_leadership_rag_heatmap.md) | Cung cấp bảng nhiệt RAG (`CRS` 0–100) hợp nhất tín hiệu tiến độ, chi phí, nguồn lực và kỷ luật WIP để Ban Lãnh đạo can thiệp đúng điểm nóng (*Management by Exception*). |

---

## 🔗 Kiến trúc Liên kết với Phase 1 (Cross-Phase Data Flow)

Phase 2 không tồn tại độc lập mà tiêu thụ trực tiếp luồng sự kiện và thực thể chuẩn hóa từ **Phase 1 (OmniProject Core)** dưới sự bảo vệ của ranh giới Multi-tenant (`workspace_id`) và phân quyền RBAC ([FR-PRJ-000](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md), [FR-ORG-001](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md)).

```mermaid
flowchart LR
    subgraph P1["Phase 1: OmniProject Core (Data Producers)"]
        PRJ000["FR-PRJ-000 / FR-ORG-001<br/>RBAC, Multi-tenant workspace_id, Audit"]
        PRJ002["FR-PRJ-002<br/>Dynamic Workflow, WIP Limit & Override"]
        PRJ008["FR-PRJ-008 & FR-PRJ-009<br/>Strict DoD Gate, Sprint & Story Points"]
        PRJ011["FR-PRJ-011<br/>Member_Capacity & Member_Leave"]
        PRJ012["FR-PRJ-012<br/>Velocity_TB_3_Sprint (CLOSED Sprints)"]
        PRJ014["FR-PRJ-014<br/>Time_Log (Timer & Manual Hours)"]
    end

    subgraph P2["Phase 2: Control & Analytics (Metric & Risk Engines)"]
        KPI["FR-KPI-001<br/>Scoring Engine (S_task), Immutable Offset & HRM Sync"]
        RES["FR-RES-001<br/>2-Tier Capacity Overload & Bus Factor = 1"]
        FIN["FR-FIN-001<br/>Financial EVM (EV, AC, SPI, CPI, EAC) & EC-01"]
        ANA["FR-ANA-001<br/>Leadership RAG Heatmap (CRS 0-100)"]
    end

    subgraph EXT["Consumers & External Systems"]
        HRM["External HRM / Payroll API<br/>(POST JSON AES-256-GCM + SHA-256)"]
        EXEC["Executive / Leadership Radar<br/>(Management by Exception)"]
    end

    PRJ000 -->|"Tenant isolation & RBAC gates"| KPI
    PRJ000 -->|"Tenant isolation & RBAC gates"| RES
    PRJ000 -->|"Tenant isolation & Rate masking"| FIN
    PRJ000 -->|"Role-scoped visibility"| ANA

    PRJ002 -->|"wip_violation_count -> C_wip"| KPI
    PRJ002 -->|"Tier 1 WIP Limit check"| RES
    PRJ002 -->|"WIP Violation Rate (%)"| ANA

    PRJ008 -->|"Done/Reopen events & Root Task SP"| KPI
    PRJ008 -->|"Active & Done Root Task Story Points"| FIN
    PRJ009 -->|"Active Sprint Root Task SP"| RES

    PRJ012 -->|"Velocity_TB_3_Sprint baseline"| RES
    PRJ011 -->|"Leave & daily_capacity_hours -> Expected hours"| FIN
    PRJ014 -->|"Logged Hours -> AC & EC-01"| FIN

    RES -->|"Bus Factor = 1 (+15 pts)"| ANA
    FIN -->|"SPI < 0.8 (+35) & CPI < 0.85 (+35)"| ANA

    KPI -->|"Approved cycle encrypted sync"| HRM
    ANA -->|"RED (CRS >= 60) Escalation"| EXEC
```

### Chi tiết Luồng Dữ liệu Tích hợp từ Phase 1

| Nguồn Phase 1 | Thực thể / Sự kiện Cung cấp | Đích tiêu thụ ở Phase 2 | Vai trò Nghiệp vụ Chính xác |
|---|---|---|---|
| **[FR-PRJ-002](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md)** | `Workflow_Status.wip_limit`, sự kiện `WIP Override` (`FR-PRJ-002.4` / `BL-PRJ-002.2`), tổng lượt chuyển vào cột có `wip_limit != NULL` | `FR-KPI-001`, `FR-RES-001`, `FR-ANA-001` | 1) Tính `wip_violation_count` cho hệ số $C_{wip}$ (không tính lượt bị chặn `HTTP 403` theo `BL-PRJ-002.1`).<br/>2) Làm **Tầng 1 (Real-time / Task-level)** của Capacity Overload.<br/>3) Tính `WIP Violation Rate` ($N_{\text{wip\_violations}} / N_{\text{transitions}} \times 100\%$) cho điểm `CRS` (`+15 pts` nếu `> 20%`). |
| **[FR-PRJ-014](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-014_time_tracking.md)** | `Time_Log` (`duration_minutes`, `logged_date`, `user_id`, `task_id`) | `FR-FIN-001` | Tính `Logged Hours` để nhân với `Hourly Rate` hiệu lực theo `logged_date` ra chi phí thực tế **`AC`**; đồng thời đối chiếu với `Expected hours` để kích hoạt cảnh báo **`EC-01`**. |
| **[FR-PRJ-009](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) & [FR-PRJ-012](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md)** | `Sprint` (`ACTIVE` / `CLOSED`), `Task.story_points` (chỉ **Root Tasks** `parent_task_id IS NULL`), `completed_at` | `FR-KPI-001`, `FR-RES-001`, `FR-FIN-001` | 1) Cung cấp `Velocity_TB_3_Sprint` (trung bình Story Points Root Task `DONE` qua tối đa 3 Sprint `CLOSED` gần nhất của từng nhân sự) làm ngưỡng **Tầng 2** (`> 1.1x`).<br/>2) Cung cấp `% Story Points Root Task đã Done` để tính **`EV`**. |
| **[FR-PRJ-011](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md)** | `Member_Capacity` (`daily_capacity_hours`, mặc định `8.0h/ngày`), `Member_Leave` (`FULL_DAY`, `HALF_DAY` đã `APPROVED`) | `FR-RES-001`, `FR-FIN-001` | Dẫn xuất **`Expected hours`** của Sprint trên các ngày làm việc (Thứ 2–Thứ 6) thuộc `[sprint_start, min(t, sprint_end)]` phục vụ phát hiện **`EC-01`** (`Logged < 80% Expected`) và ngữ cảnh nghỉ phép khi cảnh báo overload. |
| **[FR-PRJ-008](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md)** | Cổng hoàn thành `Done` (`Output Contract`) & sự kiện `completed_at` | `FR-KPI-001`, `FR-FIN-001` | Đảm bảo Task chỉ kích hoạt tính $S_{task}$ và ghi nhận `EV` khi vượt qua cổng DoD hợp lệ; khi Task `Done` bị mở lại (`Reopen`), `completed_at` reset `NULL` khiến `EV` tự động loại trừ Task đó. |
| **[FR-PRJ-000](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) & [FR-ORG-001](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md)** | Multi-tenant `workspace_id`, RBAC nền tảng, OCC (`version`), Org Audit Log | Toàn bộ Phase 2 | Cách ly dữ liệu giữa các Workspace trên 100% truy vấn, mở rộng ma trận phân quyền sang các scope Phase 2 (`HR`, `Resource Manager`, `Portfolio Manager / CEO`) và bảo vệ giới hạn xem `Hourly Rate` của PM. |

---

## 📋 Mục lục 4 Phân hệ Đặc tả Chức năng (FRDs — 16 Sub-features)

### 📊 1. [FR-KPI-001: Scoring Engine & HRM Sync](./FR-KPI-001_scoring_engine_hrm_sync.md) — *(4 tính năng con)*
* **Mục tiêu (`OBJ-03/OBJ-PERFORMANCE` · `BR-005`):** Tự động hóa chấm điểm KPI theo từng Task (`S_task`), chốt Scorecard tháng, bảo vệ lịch sử bất biến bằng Offset Record và đồng bộ an toàn sang hệ thống HRM/Payroll.
  - **FR-KPI-001.1 - Động cơ Chấm điểm Task Tự động (`S_task` Engine):** Áp dụng công thức khóa cứng $S_{task} = W_{size} \times (0.5 \times C_{ontime} + 0.3 \times C_{quality} + 0.2 \times C_{wip})$ trên Root Task hoàn thành, xử lý idempotent khi Task `Done -> Reopen -> Done` trong kỳ `OPEN`.
  - **FR-KPI-001.2 - Tổng hợp Scorecard Tháng, Xếp loại & `audit_hash`:** Gom điểm theo nhân sự và chu kỳ (`cycle`), quy đổi `total_score` & `grade` (`A/B/C/D/F`), sinh chữ ký toàn vẹn SHA-256 `audit_hash`.
  - **FR-KPI-001.3 - Nhật ký Bất biến & Luồng Bù trừ Maker-Checker (`BL-KPI-001.1`):** Khóa mọi thao tác CRUD `UPDATE`/`DELETE` trực tiếp trên điểm đã chốt (kể cả Workspace Admin); bắt buộc tạo `Adjustment_Request` có lý do, kiểm soát `requester_id != approver_id` để sinh `KPI_Adjustment_Offset`.
  - **FR-KPI-001.4 - Xuất Dữ liệu KPI sang HRM (`Outbound HRM Sync` — *Global RTM Ref: `FR-KPI-002`*):** Gửi `POST` JSON payload mã hóa **AES-256-GCM** qua TLS 1.2+/1.3 kèm `audit_hash` sang External HRM Endpoint sau khi kỳ được duyệt (`APPROVED`), hỗ trợ retry idempotent.

### 👥 2. [FR-RES-001: Capacity & Bus Factor Alert](./FR-RES-001_capacity_bus_factor_alert.md) — *(4 tính năng con)*
* **Mục tiêu (`OBJ-03/OBJ-RESOURCING` · `BR-003`):** Kiểm soát quá tải nguồn lực ở cả cấp độ luồng tức thời lẫn cấp độ Sprint và phát hiện sớm rủi ro tập trung tri thức vào một cá nhân duy nhất.
  - **FR-RES-001.1 - Kiểm soát Quá tải Tầng 1 (Real-time / Task-level WIP Check):** Kế thừa `FR-PRJ-002` kiểm tra `Workflow_Status.wip_limit` và số Root Task thực thi song song (`IN_PROGRESS`/`IN_REVIEW`) của assignee ngay tại thời điểm kéo/gán việc.
  - **FR-RES-001.2 - Cảnh báo Quá tải Tầng 2 (Sprint / Resource-level Overload):** Cộng dồn Story Points các Root Task đang active của nhân sự trong Sprint (`Workload`); kích hoạt **Red Alert** khi $\text{Workload} > \text{Velocity\_TB\_3\_Sprint} \times 1.1$, kèm cơ chế fallback an toàn khi dự án/nhân sự có `< 3` Sprint `CLOSED`.
  - **FR-RES-001.3 - Quản trị Skill Tag & Phát hiện `Bus Factor = 1`:** Gắn Skill Tag yêu cầu cho Task (VD: `"DevOps"`) và đối chiếu ma trận kỹ năng thành viên `ACTIVE`; tự động gắn **Cảnh báo màu Vàng (`Amber Warning`)** khi chỉ có đúng `1` người sở hữu kỹ năng đó (hoặc `Skill Gap` nếu `0` người).
  - **FR-RES-001.4 - Bảng Tin Rủi ro Nguồn lực & Điều phối San sẻ:** Tổng hợp danh sách cảnh báo Overload & `Bus Factor = 1` theo Project/Cross-Project cho Resource Manager và PM lên phương án đào tạo chéo (cross-training) hoặc phân bổ lại.

### 💰 3. [FR-FIN-001: Financial Earned Value Management (EVM)](./FR-FIN-001_financial_evm.md) — *(4 tính năng con)*
* **Mục tiêu (`OBJ-03/OBJ-FINANCIAL` · `BR-005`):** Đo lường chính xác sức khỏe tài chính và tiến độ dự án dựa trên giá trị thu được (`EV`) và chi phí nhân công thực tế (`AC`).
  - **FR-FIN-001.1 - Cấu hình Ngân sách (`BAC`, `PV`) & `Hourly Rate` Hiệu lực theo Ngày:** Thiết lập tổng dự toán `BAC`, đường kế hoạch `PV` theo tiến độ thời gian, và đơn giá nhân sự `Hourly Rate` theo ngày hiệu lực (`effective_from`), có kiểm soát phân quyền nghiêm ngặt (PM chỉ xem `AC`/`EAC` tổng hợp, ẩn đơn giá cá nhân trừ khi có quyền `FINANCE_RATE_VIEW`).
  - **FR-FIN-001.2 - Động cơ Tính Chỉ số EVM Thời gian thực (`EV`, `AC`, `SPI`, `CPI`, `EAC`):** Tính `EV` theo `% Story Points Root Task đã Done * BAC`, `AC` từ `Time_Log` (`FR-PRJ-014`) nhân `Hourly Rate`, suy ra `SPI = EV/PV`, `CPI = EV/AC`, `EAC = BAC/CPI` cùng các guard chia cho `0` và xử lý Task reopen.
  - **FR-FIN-001.3 - Biểu đồ Burn Rate & Cảnh báo `CPI < 1.0` / `SPI < 1.0`:** Trực quan hóa đường kế hoạch `PV`, giá trị đạt được `EV`, chi phí thực `AC` và làm nổi bật trạng thái vượt ngân sách (`CPI < 1.0` màu Đỏ) hoặc trễ tiến độ (`SPI < 1.0`).
  - **FR-FIN-001.4 - Phát hiện Gian lận / Quên Log Công (`EC-01`):** Đối chiếu tổng `Logged Hours` thực tế với `Expected hours` dẫn xuất từ `FR-PRJ-011` (`Member_Capacity - Member_Leave`); kích hoạt **Cảnh báo màu Vàng (`Amber/Yellow Warning`)** khi `Logged hours < 80% Expected hours của Sprint` để chặn bẫy `CPI` cao ảo.

### 🚦 4. [FR-ANA-001: Leadership RAG Heatmap](./FR-ANA-001_leadership_rag_heatmap.md) — *(4 tính năng con)*
* **Mục tiêu (`OBJ-03/OBJ-GOVERNANCE` · `BR-003`, `BR-005`):** Hợp nhất toàn bộ chỉ số hiệu suất, tài chính, nguồn lực và kỷ luật quy trình thành bản đồ nhiệt RAG cho Ban Lãnh đạo.
  - **FR-ANA-001.1 - Động cơ Tính Điểm Rủi ro Tổng hợp (`CRS` 0–100) & `WIP Violation Rate`:** Tổng hợp 4 thành phần trọng số cố định (`SPI < 0.8` +35, `CPI < 0.85` +35, `Bus Factor = 1` +15, `WIP Violation Rate > 20%` +15) với công thức `WIP Violation Rate` có bảo vệ mẫu số bằng `0`.
  - **FR-ANA-001.2 - Bộ Phân loại Ngưỡng RAG (`RED` / `AMBER` / `GREEN`):** Áp dụng chuẩn $\text{CRS} \ge 60 \rightarrow \text{RED}$, $30 \le \text{CRS} < 60 \rightarrow \text{AMBER}$, $\text{CRS} < 30 \rightarrow \text{GREEN}$ và cờ `INSUFFICIENT_DATA` cho dự án mới chưa có `SPI`/`CPI`.
  - **FR-ANA-001.3 - Ma trận RAG Heatmap Điều hành (Role-Scoped Visibility):** Hiển thị ma trận đa dự án theo Portfolio/Workspace với độ trễ đọc API `p95 <= 300ms` và kiểm soát phạm vi hiển thị theo vai trò RBAC.
  - **FR-ANA-001.4 - Cơ chế Leo thang `RED` (Management by Exception) & Risk Drill-down:** Gửi cảnh báo leo thang tức thì khi dự án chạm ngưỡng `RED` ($\text{CRS} \ge 60$) và cho phép Lãnh đạo/PM bóc tách chi tiết từng chỉ số đóng góp vào điểm rủi ro.
