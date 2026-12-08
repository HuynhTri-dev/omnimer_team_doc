<!--
  name: 01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md
  description: Master Software Requirements Specification (SRS v2.0 Multi-Archetype Edition) for OmniMer Phase 3: Governance & Traceability (FR-TRC-001, FR-GOV-001, FR-GOV-002).
-->

# Software Requirements Specification (SRS v2.0) — Phase 3: Governance & Traceability

> **Document Name:** `01_SRS_PHASE3_GOVERNANCE_TRACEABILITY` (Phase 3 Master Specification — v2.0 Multi-Archetype Edition)  
> **Description:** Tài liệu Đặc tả Yêu cầu Phần mềm toàn diện cho phân hệ **Phase 3: Governance & Traceability** của **OmniMer Enterprise PMIS**, trang bị kiến trúc **5 Hồ sơ Quản trị Đa Loại hình Dự án (`Governance_Profile`)**, bao gồm: Động cơ Truy vết Đa tầng, Mã ngắn Monorepo `<PROJECT_KEY>-<NUMBER>` & Cửa Ứng cứu Sự cố `HOTFIX_FAST_TRACK` (`FR-TRC-001`), Cổng Kiểm soát Bàn giao Tiệm tiến `G0 -> G6` với Cặp chỉ số `Gate_Readiness / Waiver_Ratio` & Fallback Gỡ Deadlock Team Nhỏ (`FR-GOV-001`), và Hội đồng Kiểm soát Thay đổi CCB Lai 3 Trục trên Đường cơ sở Gốc `v1` kèm `Forward-Only PV Re-Allocation` & SLA `24h/48h/72h` (`FR-GOV-002`).  
> **Reference Standard:** IEEE Std 830-1998 · INVEST · ISO/IEC 25010 · RFC 7807 · RFC 4180 · OWASP ASVS  
> **Project:** OmniMer Enterprise PMIS (`omnimer_team`) · **Phase:** 3 (Governance & Traceability)  
> **Prerequisites (Phase 1 & Phase 2 Baselines ✅):** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-006`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-006_subtask_management.md) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) · [`FR-PRJ-015`](../02-phase1-omniproject/omniproject_core/phase_3/FR-PRJ-015_personal_space.md) · [`FR-PRJ-018`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-018_project_lifecycle_templates.md) · [`FR-PRJ-021`](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-021_public_forms_intake.md) · [`FR-CHN-006`](../02-phase1-omniproject/omnichannel/BRD_OMNICHANNEL_USER_STORIES.md) · [`FR-DOC-001`](../02-phase1-omniproject/asset_governance/01_SRS_ASSET_GOVERNANCE_AND_PLANNING_HANDOVER.md) · [`FR-FIN-001`](../03-phase2-control-analytics/FR-FIN-001_financial_evm.md) · [`FR-ANA-001`](../03-phase2-control-analytics/FR-ANA-001_leadership_rag_heatmap.md)  
> **RTM Companion:** [`02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv) *(28 atomic trace rows: `OBJ -> BR -> FR -> US -> TC`)*  
> **Trạng thái:** `PRODUCTION SPEC v2.0` *(Khóa 100% qua 2 vòng đối soát BA & `/grill-me` `DD-P3-01` $\rightarrow$ `DD-P3-11`)*

---

## 1. Giới Thiệu & Kiến Trúc Đa Loại Hình Dự Án (Introduction & Multi-Archetype Governance)

### 1.1 Mục Đích & Bảng 5 Hồ Sơ Quản Trị Chuẩn (`Governance_Profile`)
Tài liệu SRS này đóng vai trò là hợp đồng thiết kế kỹ thuật và nghiệp vụ thống nhất giữa BA/PO, Backend (`backend_otm/project_core`), Frontend (`frontend_otm/website_otm`), SecOps và QA/QC cho **Phase 3: Governance & Traceability**.

Để vừa kiểm soát chặt chẽ các dự án phần mềm doanh nghiệp lớn, vừa đảm bảo độ linh hoạt tối ưu cho các dự án Agile Product, R&D PoC, Vận hành BAU và dự án Non-IT (Marketing/Sự kiện) từ hệ thống Template của Phase 1 (`FR-PRJ-018`), Phase 3 vận hành dựa trên **5 Hồ sơ Quản trị Chuẩn (`Governance_Profile`)**:

| Mã Hồ Sơ (`governance_profile`) | Loại Dự Án Áp Dụng | Độ Sâu Truy Vết (`FR-TRC-001`) | Bộ Cổng & Hiện Vật (`FR-GOV-001`) | Chế Độ Baseline & CCB (`FR-GOV-002`) |
|---|---|---|---|---|
| **`ENTERPRISE_SOFTWARE`** | Phần mềm Enterprise, Hệ thống lõi, Gia công Fixed-Price | **4 tầng** (`OBJ -> BR -> FR/NFR -> US -> Task`) | **7 cổng (`G0..G6`) — 18 tài liệu** (`5` trụ cột khóa Waiver) | Khóa **Budget (`BAC`) + Working Days + Scope (`FR/SP`)** sau `G1` |
| **`AGILE_PRODUCT`** | Sản phẩm SaaS nội bộ, phát triển liên tục theo Release | **2–4 tầng linh hoạt** (`OBJ -> FR/NFR/US -> Task`) | **4 cổng gọn** (`G0, G1, G4, G6` — `10` tài liệu sống) | Hỗ trợ CCB qua **`% Working Days` & `% Story Points`** (kể cả khi `BAC = NULL`) |
| **`RND_POC`** | Nghiên cứu thử nghiệm AI/Tech PoC ngắn hạn (2–6 tuần) | **2 tầng gọn** (`OBJ -> US/NFR -> Task`) | **2 cổng** (`G0, G6` — `4` tài liệu: `DOC-01, 06, 11, 18`) | Trần ngân sách PoC (`Budget Cap`) |
| **`BUSINESS_CAMPAIGN`** | Marketing, Sự kiện, Tuyển dụng, Tư vấn Nghiệp vụ (Non-IT) | **2 tầng gọn** (`OBJ -> BR/Deliverable -> Task`) | **3 cổng Nghiệp vụ** (`G0, G3, G6` — `5` tài liệu, **không có ERD/Pentest**) | Khóa **Budget (`BAC`) + Working Days chiến dịch** qua CCB |
| **`BAU_OPERATIONS`** | Bảo trì hệ thống (AMS), Hỗ trợ khách hàng theo SLA | **Ticket/NFR Mode** (`OBJ/SLA -> NFR/BR -> Task`) | Kiểm soát theo từng **Gói Phát hành (`Release Gate G4`)** | Ngân sách định kỳ Retainer tháng/quý |

### 1.2 Bảng Đối Soát 3 Phân Hệ FR (Alignment Table)

| Phân Hệ Chức Năng | Mã FR Chính | Global RTM / BRD Alignment | Các Tính Năng Con (12 Sub-FRs) | User Stories (`8 US`) | Tài Liệu Đặc Tả Chi Tiết | Số Test Cases |
|---|---|---|---|---|---|---|
| **End-to-End Traceability Engine** | `FR-TRC-001` | `OBJ-01/OBJ-TRACEABILITY` · `BR-001` | `FR-TRC-001.1` (Multi-Profile `OBJ..US` + `NFR`), `FR-TRC-001.2` (2-Tier Orphan Guard + `HOTFIX_FAST_TRACK`), `FR-TRC-001.3` (`PROJECT_KEY-NUMBER` Git Webhook & TC), `FR-TRC-001.4` (3-Metric Leaf Coverage & Cascade `EC-01`) | `US-TRC-001`, `US-TRC-002`, `US-TRC-003` | [`FR-TRC-001_end_to_end_traceability_engine.md`](./FR-TRC-001_end_to_end_traceability_engine.md) | `9 TCs` (`TC-TRC-001.1a` .. `001.4c`) |
| **Mandatory Handover Gates** | `FR-GOV-001` | `OBJ-02/OBJ-GOVERNANCE` · `BR-002` | `FR-GOV-001.1` (Profile Gates `G0..G6` & Post-`G0` Profile Lock), `FR-GOV-001.2` (Progressive Sprint/Archive Locks & Dual Metrics), `FR-GOV-001.3` (Role AuthZ & `Single-Specialist Fallback`), `FR-GOV-001.4` (5 Core Pillars & `>30%` Waiver Alert) | `US-GOV-001`, `US-GOV-003` | [`FR-GOV-001_mandatory_handover_gates.md`](./FR-GOV-001_mandatory_handover_gates.md) | `9 TCs` (`TC-GOV-001.1a` .. `001.4c`) |
| **Multi-Model CCB & Re-Baselining** | `FR-GOV-002` | `OBJ-04/OBJ-GOVERNANCE` · `BR-004` | `FR-GOV-002.1` (3-Axis `v1`-Anchored Impact & Sign Asymmetry), `FR-GOV-002.2` (Hybrid `% + Caps + Noise Floor`, Salami & SLA `24/48/72h`), `FR-GOV-002.3` (Baseline Freeze), `FR-GOV-002.4` (ACID Re-Baselining & `Forward-Only PV Scaling`) | `US-GOV-002`, `US-GOV-004`, `US-GOV-005` | [`FR-GOV-002_change_control_board_ccb.md`](./FR-GOV-002_change_control_board_ccb.md) | `10 TCs` (`TC-GOV-002.1a` .. `002.4d`) |

### 1.3 Tổng Hợp 11 Quyết Định Thiết Kế Đã Khóa (`DD-P3-01` $\rightarrow$ `DD-P3-11`)

| Mã Quyết Định | Vấn Đề Nghiệp Vụ / Kỹ Thuật | Quyết Định Kiến Trúc Khóa Cứng (`v2.0`) |
|---|---|---|
| **`DD-P3-01`** | Xung đột thời điểm chặn Orphan Task (`POST /tasks` vs `BR-001 IN_PROGRESS` vs Personal/Intake). | Chặn 2 lớp: `HTTP 400` trên `POST /tasks` trực tiếp; miễn trừ `Personal Space` & `Subtask`; cho phép Ticket ngoại vi vào `TODO` (`UNLINKED_TRIAGE`) nhưng chặn `HTTP 409` khi sang `IN_PROGRESS` hoặc vào Sprint `ACTIVE`. |
| **`DD-P3-02`** | Mâu thuẫn 4 bộ số ngưỡng CCB trong bản thảo gốc. | Chuẩn hóa 4 miền BVA không trùng biên cho thành phần `%`: `E1` ($< 5.0\%$), `E2` ($5.0\%..10.0\%$), `E3` ($> 10.0\%..20.0\%$), `E4` ($> 20.0\%$). |
| **`DD-P3-03`** | Liên kết 18 tài liệu `G0..G6` với kho `ProjectAsset` Phase 1 (`FR-DOC-001`). | Tái sử dụng trực tiếp `ProjectAssetVersion`, mã băm `SHA-256`, chữ ký `signature_sha256` và cổng kiểm tra `0 Critical Findings` của `FR-DOC-001`. |
| **`DD-P3-04`** | Thu thập bằng chứng mã nguồn & kiểm thử trong cây truy vết. | Hỗ trợ song song Inbound GitHub/GitLab Webhook (`HMAC-SHA256` `timingSafeEqual`) + gắn link DoD thủ công + đồng bộ kết quả Test Case từ `TEST_PLAN`. |
| **`DD-P3-05`** | Khuôn cứng 18 tài liệu IT gây nghẽn dự án Marketing, R&D PoC, Agile Product và BAU. | Trang bị **5 Preset `Governance_Profile`** gắn với Project & Template; khóa quyền đổi/hạ cấp Profile đối với PM sau cổng `G0` (`HTTP 403 GOVERNANCE_PROFILE_LOCKED`). |
| **`DD-P3-06`** | Việc hạ tầng/bảo mật thiếu `User Story` và sự cố Production 2h sáng bị kẹt thủ tục tạo `FR`. | Bổ sung nút **`NFR`** trên cây truy vết và mở cửa **`HOTFIX_FAST_TRACK`** (`is_emergency_hotfix = true`: cho vào `IN_PROGRESS` ngay, chặn `DONE` / đóng Sprint / cổng `G4` nếu chưa retro-link trong **SLA 24h**). |
| **`DD-P3-07`** | Ảo giác độ phủ `100%` bề mặt cấp `FR` và đụng độ ID Task trên Git Monorepo. | Đo **3 chỉ số độ phủ trên Nút Yêu cầu Lá (`Leaf_Task`, `Test_Design` cho `G3`, `Effective_Test_Pass` `0 FAIL` cho `G4`)**; cấp mã ngắn **`<PROJECT_KEY>-<TASK_NUMBER>`** (VD: `OMNI-101`) duy nhất toàn Workspace. |
| **`DD-P3-08`** | Nguy cơ "nộp dồn 15 tài liệu đối phó ngày cuối" vs. trói tay đội Agile. | **Khóa Vận hành Tiệm tiến:** Chưa qua `G0` chặn `Start Sprint 1`; Enterprise chưa qua `G1 & G2` cho chạy Sprint 1 nhưng chặn `Start Sprint 2+`; chưa qua `G4` chặn xuất gói `Release HandoverPackage`; chưa qua `G6` chặn `Archive Project`. |
| **`DD-P3-09`** | Ảo giác `100%` khi lạm dụng Waiver, lệch số 4 vs 5 trụ cột, và deadlock ở team nhỏ 1 Architect. | Tách đôi **`Gate_Readiness_Score` vs `Waiver_Ratio`** (`> 30%` bật cảnh báo PMO); thống nhất **5 trụ cột cứng (`DOC-01, 04, 07, 11, 18`)** + 1 cấp Director/PMO duyệt Waiver; bật **`Single-Specialist Fallback`** lên Director/Admin khi dự án thiếu chuyên gia thứ 2 duyệt chéo. |
| **`DD-P3-10`** | Méo mó quy mô CCB (`5k USD` vs `5M USD`), pha loãng mẫu số, phạt nhầm cải tiến âm & Agile thiếu `BAC`. | Tính **3 trục (`%Budget`, `%WorkingDays`, `%Scope_SP`) trên mẫu số gốc `v1`**, kết hợp **`Workspace_CCB_Policy`** (`Noise Floor <= E2` cho dự án nhỏ + `Absolute Money/Day Caps E3/E4` cho dự án lớn) và phân biệt `EFFICIENCY_GAIN` (`E2`) với `SCOPE_REDUCTION` ($\ge$ `E3`). |
| **`DD-P3-11`** | Lệch `SPI` trên `CUSTOM_CURVE` / `SPRINT_MILESTONE` trong `FinancialEvmEngine.ts` và kẹt CR khi lãnh đạo vắng mặt. | Thuật toán **`Forward-Only PV Re-Allocation`** (đóng băng 100% mốc `pvSchedule` quá khứ, tự động Pro-rata scale hoặc nhận mảng tương lai hội tụ về `BAC_new`) và **SLA `24h/48h/72h`** tự đẩy nhắc nhở lên cấp trên duyệt thay. |

### 1.4 Ngoài Phạm Vi (Out of Scope)
- Lưu trữ kho mã nguồn Git Server nội bộ hoặc chạy container CI/CD trực tiếp (tích hợp qua Webhook từ GitHub/GitLab).
- Trình thiết kế tự tạo `Custom Governance Profile` kéo-thả tự do từ con số 0 (Phase 3 khóa trên 5 Preset Profiles chuẩn doanh nghiệp; Custom Profile Builder có thể mở rộng ở Phase 4 Admin).
- Ký số phần cứng CA USB Token pháp lý nhà nước bên ngoài cơ chế chữ ký băm chứng thực nội bộ `signature_sha256`.

---

## 2. Kiến Trúc Hệ Thống & Mô Hình Dữ Liệu Hợp Nhất (System Architecture & Consolidated Data Model)

### 2.1 Sơ Đồ Kiến Trúc Tổng Thể Liên Giai Đoạn

```mermaid
flowchart LR
    subgraph ExtGit["External DevSecOps"]
        GH["GitHub / GitLab Monorepo<br/>HMAC-SHA256 Webhooks<br/>[OMNI-101] [PAY-101]"]
    end

    subgraph Client["Web Client - website_otm"]
        UI_TRC["Multi-Profile Traceability Tree,<br/>Leaf Coverage & Hotfix Debt Panel"]
        UI_GATE["Stage-Gate G0-G6 Stepper,<br/>Readiness vs Waiver Ratio & Fallback"]
        UI_CCB["Hybrid 3-Axis CCB Console,<br/>Forward PV Preview & SLA Queue"]
    end

    subgraph CoreP1P2["Phase 1 & Phase 2 Foundations (project_core)"]
        P1_CORE["FR-PRJ-000 / 009 / 018<br/>RBAC, OCC, Templates, Sprints,<br/>isPrivate & isPersonal Guards"]
        P1_DOC["FR-DOC-001 Asset Governance<br/>ProjectAsset SHA-256, TEST_PLAN,<br/>PENTEST_PLAN & HandoverPackage"]
        P2_EVM["FR-FIN-001 & FR-ANA-001<br/>FinancialEvmEngine (pvSchedule)<br/>& RagHeatmapService (CRS)"]
    end

    subgraph EnginesP3["Phase 3: Governance & Traceability v2.0 (project_core)"]
        ENG_TRC["Traceability & Hotfix Engine<br/>5 Profiles, NFR, 24h Hotfix SLA,<br/>Leaf/Pass Coverage & Cascade EC-01"]
        ENG_GATE["Progressive Stage-Gate Engine<br/>Sprint/Release/Archive Locks,<br/>Waiver Ratio & Specialist Fallback"]
        ENG_CCB["Hybrid 3-Axis CCB Engine<br/>v1 Anchor, Caps/Floor, Forward PV<br/>Re-Allocator & 24/48/72h SLA Cron"]
    end

    subgraph DataTier["Data & Cache Layer"]
        PG[("PostgreSQL 17 Primary<br/>ACID Re-Baselining & Append-Only<br/>Baseline / Approval Ledgers")]
        RD[("Redis 7 Cache & PubSub<br/>Tree & Gate Read-Model p95 <= 300ms")]
    end

    GH -->|"POST /webhooks/git"| ENG_TRC
    Client --> P1_CORE
    P1_CORE <-->|"Sprint/Archive Operational Locks"| ENG_GATE
    P1_DOC <-->|"Asset SHA-256, Findings & TEST_PLAN"| ENG_GATE
    P1_DOC -->|"Test Case PASS/FAIL Status"| ENG_TRC
    ENG_TRC -->|"Leaf & Test Pass Coverage + 0 Hotfix Debt"| ENG_GATE
    ENG_GATE -->|"G0 Profile Lock & G1 Baseline v1 Lock"| ENG_CCB
    ENG_CCB -->|"Forward-Only PV & ACID Re-Baseline"| P2_EVM
    ENG_CCB -->|"Unlock / Close Baseline FR & NFR"| ENG_TRC

    ENG_TRC --> PG
    ENG_TRC --> RD
    ENG_GATE --> PG
    ENG_CCB --> PG
```

### 2.2 Từ Điển Dữ Liệu Hợp Nhất (10 Thực Thể Phase 3 + Mở Rộng `Project` & `Task`)

| Phân Hệ | Thực Thể (`Table / Entity`) | Primary Key | Ràng Buộc Khóa, Cô Lập & Tính Bất Biến (`Multi-tenant / OCC / Immutability`) |
|---|---|---|---|
| `Core Ext` | `Project` *(Extended)* | `id` (`UUID`) | Thêm `project_key` (Unique theo `workspace_id`), `governance_profile` (khóa đổi bởi PM sau `G0`), `last_task_number`, `current_gate_code`, `is_baseline_locked`, `active_baseline_version` |
| `Core Ext` | `Task` *(Extended)* | `id` (`UUID`) | Thêm `task_number`, `display_code` (`<PROJECT_KEY>-<NUMBER>`), `traceability_status` (`+HOTFIX_PENDING_LINK`), `is_emergency_hotfix`, `incident_summary`, `hotfix_link_due_at` |
| `FR-TRC-001` | `Requirement_Node` | `node_id` (`UUID`) | `node_type` ∈ `{OBJ, BR, FR, NFR, US}` · `story_points_estimate`, `is_testable` · Unique `(workspace_id, project_id, ref_code)` · OCC `version` |
| `FR-TRC-001` | `Task_Requirement_Link` | `link_id` (`UUID`) | Unique `(task_id, requirement_node_id)` · `is_retro_hotfix_link`, `link_status` · Cấm gỡ sạch link trên Task đang chạy |
| `FR-TRC-001` | `Task_Git_Commit_Link` | `git_link_id` (`UUID`) | `parsed_display_code` · Unique `(workspace_id, provider, repository_name, commit_sha, task_id)` (Idempotent) |
| `FR-GOV-001` | `Project_Gate_Instance` | `gate_instance_id` (`UUID`) | Unique `(project_id, gate_code)` · Lưu `gate_readiness_score`, `substantive_doc_score`, `waiver_ratio_pct` · OCC `version` |
| `FR-GOV-001` | `Gate_Checklist_Item` | `checklist_item_id` (`UUID`) | Unique `(project_id, doc_code)` · `approved_by != submitted_by` · `is_fallback_signoff` · `signature_sha256` · OCC `version` |
| `FR-GOV-001` | `Gate_Waiver_Request` | `waiver_id` (`UUID`) | `waiver_reason >= 30 chars` · `CHECK (decided_by <> requested_by)` (1 cấp Director/Sponsor/PMO duyệt) |
| `FR-GOV-002` | `Workspace_CCB_Policy` | `policy_id` (`UUID`) | Unique `(workspace_id, currency)` · Lưu `noise_money_floor`, `noise_workdays_floor`, `e3/e4_money_cap`, `e3/e4_workdays_cap`, `sla_work_hours` |
| `FR-GOV-002` | `Change_Request` | `cr_id` (`UUID`) | Unique `(project_id, cr_code)` · `cr_intent_type`, 3 trục `%` trên `v1`, `proposed_future_pv_schedule`, `sla_due_at`, `sla_breached`, `final_decided_by != requested_by` · OCC `version` |
| `FR-GOV-002` | `Change_Request_Approval_Log` | `approval_log_id` (`UUID`) | **100% Append-only** · `is_sla_override` · `signature_sha256` |
| `FR-GOV-002` | `Project_Baseline_Version` | `baseline_version_id` (`UUID`) | Unique `(project_id, version_number)` · **100% Append-only** (DB trigger chặn `UPDATE`/`DELETE` kể cả Admin) · Lưu `bac_amount`, `baseline_working_days`, `baseline_story_points`, `pv_schedule_snapshot`, `audit_hash` |

---

## 3. Tóm Tắt Công Thức Toán Học Khóa Cứng (`v2.0` Locked Governance Formulas)

1. **Bộ 3 Chỉ số Độ phủ trên Nút Yêu cầu Lá (`FR-TRC-001`):**
   - $\text{Leaf\_Task\_Coverage (\%)} = \dfrac{|\{ R \in \mathcal{L}_{\text{active}} \mid \exists T \neq \text{CANCELED} \}|}{|\mathcal{L}_{\text{active}}|} \times 100\%$
   - $\text{Test\_Design\_Coverage (\%)} = \dfrac{|\{ R \in \mathcal{L}_{\text{testable}} \mid |\text{LinkedTC}(R)| \ge 1 \}|}{|\mathcal{L}_{\text{testable}}|} \times 100\%$ *(yêu cầu `100%` tại cổng `G3`)*
   - $\text{Effective\_Test\_Pass\_Coverage (\%)} = \dfrac{|\{ R \in \mathcal{L}_{\text{testable}} \mid |\text{LinkedTC}(R)| \ge 1 \land \forall tc:\; tc.\text{status} = \text{'PASS'} \}|}{|\mathcal{L}_{\text{testable}}|} \times 100\%$ *(yêu cầu `100%` tại cổng `G4` kèm `0` Task `HOTFIX_PENDING_LINK`)*

2. **Cặp Chỉ số Cổng Bàn giao & Tỷ lệ Miễn trừ (`FR-GOV-001`):**
   - $\text{Gate\_Readiness\_Score}(G_k) = \dfrac{N_{\text{APPROVED}}(G_k) + N_{\text{WAIVED\_APPROVED}}(G_k)}{|\mathcal{M}_P(G_k)|} \times 100\% == 100.0\%$ *(điều kiện mở cổng)*
   - $\text{Substantive\_Doc\_Score}(G_k) = \dfrac{N_{\text{APPROVED}}(G_k)}{|\mathcal{M}_P(G_k)|} \times 100\%$, $\quad \text{Waiver\_Ratio}(P) = \dfrac{N_{\text{WAIVED\_APPROVED, total}}}{|\mathcal{M}_P(\text{All})|} \times 100\%$ *(nếu `> 30.0%` $\rightarrow$ bật cảnh báo `AMBER HIGH_WAIVER_GOVERNANCE_RISK` lên PMO)*

3. **Công thức CCB Lai 3 Trục trên Đường cơ sở Gốc `v1` & `Forward-Only PV` (`FR-GOV-002`):**
   - $X_{\%} = \max\left(\dfrac{\Delta^{+}\text{Budget}}{\text{BAC}_{v1}},\; \dfrac{\Delta^{+}\text{WorkingDays}}{D_{\text{work}, v1}},\; \dfrac{|\Delta \text{Scope\_SP}|}{\text{SP}_{v1}}\right) \times 100\%$
   - **5-Step Hybrid Routing:** (1) `EFFICIENCY_GAIN` ($\Delta \le 0$ & `0` FR cut $\rightarrow$ `E2`); (2) Base `%` (`<5%` `E1`, `5..10%` `E2`, `>10..20%` `E3`, `>20%` `E4`); (3) `Small-Project Noise Floor` ($\le 1,000\text{ USD} \land \le 2\text{d} \rightarrow \le \text{E2}$); (4) `Large-Project Absolute Caps` ($> 10\text{k USD}/10\text{d}$ hoặc `SCOPE_REDUCTION` hoặc Salami $>10\% \rightarrow \ge \text{E3}$; $> 50\text{k USD}/20\text{d}$ hoặc Salami $>20\% \rightarrow \text{E4}$); (5) `Maker-Checker Promotion`.
   - **Forward-Only PV Scaling (`CUSTOM_CURVE` / `SPRINT_MILESTONE`):** Giữ nguyên 100% điểm `date <= decided_at_date`; các mốc `date > decided_at_date` co giãn tỷ lệ theo $\dfrac{\text{BAC}_{\text{new}} - PV(d^*)}{\text{BAC}_{\text{curr}} - PV(d^*)}$ hội tụ về `(EndDate_new, BAC_new)`.

---

## 4. Danh Mục Mã Lỗi Chuẩn RFC 7807 Hợp Nhất (Phase 3 v2.0 Error Catalog)

| HTTP Status | Mã Lỗi (`code`) | Điều Kiện Kích Hoạt |
| :---: | :--- | :--- |
| `400` | `ORPHAN_TASK_NOT_PERMITTED` | Tạo trực tiếp Root Task thông thường (`is_emergency_hotfix = false`) thiếu `linked_requirements[]` hợp lệ. |
| `400` | `INACTIVE_REQUIREMENT_LINK` | Gắn Task vào nút yêu cầu đã `CLOSED` hoặc `DEPRECATED`. |
| `401` | `INVALID_WEBHOOK_SIGNATURE` | Sai chữ ký `HMAC-SHA256` trên GitHub/GitLab Webhook. |
| `403` | `GOVERNANCE_PROFILE_LOCKED` | PM cố tự ý đổi hoặc hạ cấp `governance_profile` sau khi dự án đã vượt cổng `G0_INITIATION`. |
| `403` | `GATE_VALIDATION_FAILED` | Chuyển cổng khi `Gate_Readiness_Score < 100.0%`, hoặc chưa đạt `100%` độ phủ Test/Hotfix tại `G3`/`G4`. |
| `403` | `GATE_STALE_ASSET_VERSION` | `ProjectAsset` phát sinh bản nháp mới lớn hơn phiên bản đã ký duyệt nhưng chưa tái nghiệm thu. |
| `403` | `UNAUTHORIZED_GATE_APPROVER_ROLE` | Người dùng không giữ đúng `required_approver_role` và không thuộc diện `Single-Specialist Fallback`. |
| `403` | `SELF_APPROVAL_PROHIBITED` | Tự phê duyệt tài liệu Gate, đơn Waiver hoặc Change Request do chính mình nộp/tạo. |
| `403` | `BASELINE_FROZEN_CCB_REQUIRED` | Sửa trực tiếp `PUT /evm/budget-config`, `target_end_date` hoặc thêm/đóng `BR`/`FR`/`NFR` sau cổng `G1` ngoài luồng CCB. |
| `403` | `INSUFFICIENT_CCB_AUTHORITY` | Cấp thấp hơn cố duyệt Change Request yêu cầu cấp thẩm quyền cao hơn. |
| `403` | `IMMUTABLE_BASELINE_HISTORY` | Cố `UPDATE` hoặc `DELETE` trên bảng `Project_Baseline_Version` hoặc `Change_Request_Approval_Log`. |
| `409` | `TRACEABILITY_LINK_REQUIRED` | Kéo Ticket `UNLINKED_TRIAGE` sang `IN_PROGRESS` hoặc gán vào Sprint `ACTIVE` khi chưa gắn `FR`/`NFR`/`US`. |
| `409` | `HOTFIX_RETRO_LINK_REQUIRED` | Cố chuyển Task `HOTFIX_PENDING_LINK` sang `DONE`, đóng Sprint hoặc vượt cổng `G4` khi chưa gắn retro-link. |
| `409` | `TASK_TRACEABILITY_INVALIDATED` | Chuyển tiếp tiến độ trên Task đang mang cờ Đỏ `INVALIDATED` (`EC-01`). |
| `409` | `GATE_G0_REQUIRED_FOR_SPRINT` / `GATE_G2_REQUIRED_FOR_SPRINT_2` | Khóa Vận hành Tiệm tiến chặn `Start Sprint 1` (khi chưa qua `G0`) hoặc `Start Sprint 2+` (trên Enterprise khi chưa qua `G1 & G2`). |
| `409` | `UNRESOLVED_CRITICAL_FINDINGS` | Ký chốt Gate khi báo cáo `TEST_PLAN` / `PENTEST_PLAN` còn lỗi `CRITICAL`/`HIGH` chưa vá. |
| `409` | `SEQUENTIAL_GATE_ORDER_VIOLATION` | Nhảy cóc cổng hoặc gọi `Archive Project` khi chưa vượt qua cổng `G6_PROJECT_CLOSURE`. |
| `412` | `BASELINE_CONCURRENT_MODIFIED` | Xung đột OCC `version` khi hai Change Request cùng cập nhật `ProjectBudgetConfig` đồng thời. |
| `422` | `ARTIFACT_NOT_WAIVABLE` | Xin miễn trừ trên 5 tài liệu trụ cột có `is_waivable = false` (`DOC-01, 04, 07, 11, 18`). |
| `422` | `INVALID_REBASELINE_BOUNDARY` | CR giảm ngân sách làm `BAC_new <= 0`, `BAC_new < PV(d*)` đã chốt quá khứ, hoặc `EndDate_new < StartDate`. |

---

## 5. Yêu Cầu Phi Chức Năng (NFRs — ISO/IEC 25010)

| NFR ID | Nhóm ISO/IEC 25010 | Chỉ Tiêu Định Lượng Bắt Buộc | Kiểm Chứng Bởi |
|---|---|---|---|
| **`NFR-P3-PERF-01`** | **Performance Efficiency** | 1) API Cây Truy vết (`5,000` Tasks + `20,000` Commits) & API Gate Checklist đạt **`p95 <= 300ms`**.<br/>2) Giao dịch ACID Re-Baselining (gồm `Forward-Only PV` + tính lại `EVM_Snapshot` & `CRS`) hoàn tất **`<= 500ms`**. | `TC-TRC-001.4a`, `TC-GOV-002.4a` |
| **`NFR-P3-SEC-01`** | **Security (Cryptography)** | **100%** Git Webhooks kiểm tra `HMAC-SHA256` bằng `timingSafeEqual`; **100%** chữ ký Gate, CCB và `Project_Baseline_Version` gắn mã băm **`SHA-256`**. | `TC-TRC-001.3b`, `TC-GOV-001.3b` |
| **`NFR-P3-SEC-02`** | **Security (RBAC & Privacy)** | **100%** cách ly `workspace_id`, ẩn `isPrivate` Task (Guard 2), bảo vệ `isPersonal` (Guard 3), khóa hạ cấp Profile sau `G0`, và thực thi **Maker-Checker** (kể cả trong chế độ `Single-Specialist Fallback`). | `TC-TRC-001.4c`, `TC-GOV-001.2c`, `TC-GOV-001.3a`, `TC-GOV-001.3b`, `TC-GOV-002.2a` |
| **`NFR-P3-AUD-01`** | **Auditability & Immutability** | **100%** bản ghi `Project_Baseline_Version` & `Change_Request_Approval_Log` là **Append-only bất biến** lưu trữ **`>= 7` năm**. | `TC-GOV-002.4b` |
| **`NFR-P3-REL-01`** | **Reliability & Concurrency** | **`>= 99.9%` uptime SLA**; **`0%` Lost Update** nhờ OCC `HTTP 412`; **100%** Webhook retry idempotent; Cron quét SLA Hotfix (`24h`) & CCB (`24h/48h/72h`) chính xác. | `TC-TRC-001.3a`, `TC-GOV-002.4c`, `TC-GOV-002.4d` |

---

## 6. Tổng Hợp 8 User Stories & Ánh Xạ 28 Kịch Bản Kiểm Thử (`RTM Sync`)

1. **`US-TRC-001` (`FR-TRC-001.2`):** Chặn Task Mồ côi 2 Lớp theo `Governance_Profile`, hỗ trợ nút `NFR` & cửa ứng cứu `HOTFIX_FAST_TRACK` SLA 24h $\rightarrow$ `TC-TRC-001.2a`, `TC-TRC-001.2b`, `TC-TRC-001.2c`.
2. **`US-TRC-002` (`FR-TRC-001.1`, `FR-TRC-001.3`, `FR-TRC-001.4`):** Cây Truy vết Đa tầng, mã ngắn Monorepo `<PROJECT_KEY>-<NUMBER>` & 3 chỉ số độ phủ Nút Lá (`Leaf_Task`, `Test_Design`, `Effective_Test_Pass`) $\rightarrow$ `TC-TRC-001.1a`, `TC-TRC-001.3a`, `TC-TRC-001.3b`, `TC-TRC-001.4a`, `TC-TRC-001.4c`.
3. **`US-TRC-003` (`FR-TRC-001.4`):** Cảnh báo dây chuyền `Cascade Invalidation (EC-01)` & khắc phục `RE_LINK` / `CANCEL_TASK` $\rightarrow$ `TC-TRC-001.4b`.
4. **`US-GOV-001` (`FR-GOV-001.1`, `FR-GOV-001.2`):** Cổng bàn giao theo 5 `Governance_Profile`, Khóa vận hành tiệm tiến (Sprint 1/Sprint 2+/Release/Archive), khóa hạ cấp Profile sau `G0` & kích hoạt khóa Baseline tại `G1` $\rightarrow$ `TC-GOV-001.1a`, `TC-GOV-001.2a`, `TC-GOV-001.2b`, `TC-GOV-001.2c`, `TC-GOV-001.4c`.
5. **`US-GOV-003` (`FR-GOV-001.3`, `FR-GOV-001.4`):** Phân quyền ký duyệt chuyên môn, `Single-Specialist Fallback` gỡ deadlock team nhỏ, 5 trụ cột khóa Waiver & cảnh báo PMO khi `Waiver_Ratio > 30%` $\rightarrow$ `TC-GOV-001.3a`, `TC-GOV-001.3b`, `TC-GOV-001.4a`, `TC-GOV-001.4b`.
6. **`US-GOV-002` (`FR-GOV-002.1`, `FR-GOV-002.2`):** Định tuyến CCB Lai 3 trục trên `v1` (`%Budget`, `%WorkingDays`, `%Scope_SP` + `Absolute Caps` + `Noise Floor` + `Sign Asymmetry` + `Anti-Salami`) $\rightarrow$ `TC-GOV-002.1a`, `TC-GOV-002.1b`, `TC-GOV-002.2a`, `TC-GOV-002.2b`.
7. **`US-GOV-004` (`FR-GOV-002.3`, `FR-GOV-002.4`):** Baseline Freeze, Atomic Re-Baselining, `Forward-Only PV Re-Allocation` cho `CUSTOM_CURVE`/`SPRINT_MILESTONE` & SLA Escalation `24h/48h/72h` $\rightarrow$ `TC-GOV-002.3a`, `TC-GOV-002.3b`, `TC-GOV-002.4a`, `TC-GOV-002.4d`.
8. **`US-GOV-005` (`FR-GOV-002.4`):** Sổ cái lịch sử `Project_Baseline_Version` bất biến & chống Lost Update OCC `HTTP 412` $\rightarrow$ `TC-GOV-002.4b`, `TC-GOV-002.4c`.

---

## 7. Danh Mục Tài Liệu Bàn Giao Phase 3
- [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`00_DEVELOPMENT_PHASES_ROADMAP.md`](./00_DEVELOPMENT_PHASES_ROADMAP.md)
- [`FR-TRC-001_end_to_end_traceability_engine.md`](./FR-TRC-001_end_to_end_traceability_engine.md) · [`FR-GOV-001_mandatory_handover_gates.md`](./FR-GOV-001_mandatory_handover_gates.md) · [`FR-GOV-002_change_control_board_ccb.md`](./FR-GOV-002_change_control_board_ccb.md)
- [`01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md`](./01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md) · [`02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv) · [`PHASE3_GOVERNANCE_MERGED.md`](./PHASE3_GOVERNANCE_MERGED.md) *(Read-only Baseline Reference)*
