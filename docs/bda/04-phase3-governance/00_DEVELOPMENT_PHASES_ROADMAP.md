# Phase 3: Governance & Traceability — Lộ trình Phát triển theo Giai đoạn (Development Phases Roadmap — v2.0)

> **Mục tiêu:** Phân rã kiến trúc đa loại hình dự án (`Governance_Profile`) cùng 3 phân hệ quản trị cốt lõi (**12 Sub-features**, **8 User Stories**, **28 Test Cases**) của **Phase 3: Governance & Traceability** thành lộ trình triển khai tuần tự 4 tiểu giai đoạn (`Phase 3.1 → Phase 3.4`). Trình tự này khớp nối hoàn toàn với mã nguồn hiện hữu của **Phase 1 (`OmniProject Core` & `Asset Governance FR-DOC-001`)** và **Phase 2 (`FinancialEvmEngine` & `RagHeatmapService`)** mà không gây nghẽn cho các dự án Agile, R&D, BAU hay Non-IT.

---

## 🧭 Đồ thị Phụ thuộc & Trình tự Triển khai (DAG — Directed Acyclic Graph)

```mermaid
flowchart TD
    P1["✅ Phase 1 Baseline: OmniProject Core & Asset Governance<br/>FR-PRJ-000 RBAC/OCC, FR-PRJ-009 Sprint, FR-PRJ-015 Personal Space,<br/>FR-PRJ-018 Project Templates, FR-DOC-001 ProjectAsset & TEST_PLAN"]

    P2["✅ Phase 2 Baseline: Control & Analytics<br/>FR-FIN-001 FinancialEvmEngine (LINEAR / SPRINT / CUSTOM_CURVE),<br/>FR-ANA-001 ProjectRiskSnapshot & CRS RAG Heatmap"]

    P31["🔗 Phase 3.1: Multi-Profile Traceability & Project Short-Key Engine<br/>FR-TRC-001.1..001.4 — 5 Governance Profiles, PROJECT_KEY-NUMBER, NFR &<br/>HOTFIX_FAST_TRACK (24h SLA), Git HMAC Webhook, Leaf/Pass Coverage & EC-01"]

    P32["🛡️ Phase 3.2: Progressive Stage-Gates & Anti-Deadlock Sign-off<br/>FR-GOV-001.1..001.4 — Profile-Driven Gates G0-G6 & Progressive Sprint Locks,<br/>Gate_Readiness vs Waiver_Ratio (>30% Alert), Single-Specialist Fallback"]

    P33["⚖️ Phase 3.3: Hybrid 3-Axis CCB, Forward-Only PV & SLA Escalation<br/>FR-GOV-002.1..002.4 — v1 3-Axis Impact (% + Money/Day Caps + Noise Floor),<br/>Baseline Freeze, ACID Re-Baselining, Forward-Only PV Scaling & 24/48/72h SLA"]

    P34["🔒 Phase 3.4: Cross-Phase Governance Hardening & 28-Case RTM Audit<br/>Security Penetration RBAC/IDOR/Maker-Checker/Profile-Lock,<br/>Tree/Gate Read SLA p95 <= 300ms & Full 28-Case RTM Verification"]

    P1 -->|"Templates, Sprints, DoD & FR-DOC-001 TEST_PLAN"| P31
    P1 -->|"ProjectAsset SHA-256, Sprint Start & Archive Hooks"| P32
    P2 -->|"ProjectBudgetConfig pvSchedule & EVM/CRS Engines"| P33

    P31 -->|"Governance_Profile, Leaf/Test Pass Coverage -> G3/G4"| P32
    P31 -->|"Baseline Story Points SP_v1 & Scope FR/NFR Nodes"| P33
    P32 -->|"G0 locks Profile; G1 locks Baseline v1"| P33

    P31 --> P34
    P32 --> P34
    P33 --> P34

    style P1 fill:#e6f4ea,stroke:#137333,stroke-width:2px,color:#0d652d
    style P2 fill:#e6f4ea,stroke:#137333,stroke-width:2px,color:#0d652d
    style P31 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P32 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P33 fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    style P34 fill:#fce8e6,stroke:#c5221f,stroke-width:2px,color:#a50e0e
```

---

## 📌 Bảng Tổng hợp Các Giai đoạn Triển khai (Phases Breakdown)

| Tiểu Giai đoạn | Tên Giai đoạn (Phase Name) | Phân hệ (`FR_ID`) | Số Sub-features | Điều kiện Tiên quyết | Hiện vật Bàn giao Chính (Deliverables) | Tiêu chí Cổng Kiểm định (Verification Gate) |
|---|---|---|---|---|---|---|
| **Phase 3.1** | **Multi-Profile Traceability & Short-Key Engine** | **`FR-TRC-001`** | 4 (`001.1`–`001.4`) | Phase 1: `FR-PRJ-000`, `FR-PRJ-006`, `FR-PRJ-015`, `FR-PRJ-018`, `FR-DOC-001` | - Cột `governance_profile`, `project_key` trên `Project`; `task_number`, `display_code` (`OMNI-101`) trên `Task`<br/>- Schema `Requirement_Node` (gồm `NFR`), `Task_Requirement_Link`, `Task_Git_Commit_Link`<br/>- Liên kết yêu cầu tùy chọn + `HOTFIX_FAST_TRACK` (24h SLA)<br/>- Bộ tính 3 chỉ số `Leaf_Task`, `Test_Design`, `Effective_Test_Pass` & Cascade `EC-01` | - Tạo Task không link bị chặn `400`; Ticket Triage bị chặn `409` ở `IN_PROGRESS`; Hotfix vào được `IN_PROGRESS` nhưng chặn `DONE` khi chưa retro-link<br/>- Git Webhook parse chuẩn `OMNI-101` trên Monorepo<br/>- Đo chuẩn `Effective_Test_Pass_Coverage` trên Nút Lá |
| **Phase 3.2** | **Progressive Stage-Gates & Anti-Deadlock Sign-off** | **`FR-GOV-001`** | 4 (`001.1`–`001.4`) | Phase 1: `FR-PRJ-009` (Sprint), `FR-PRJ-018` (Archive), `FR-DOC-001` + Phase 3.1 | - Schema `Project_Gate_Instance`, `Gate_Checklist_Item`, `Gate_Waiver_Request`<br/>- Seed động cổng & tài liệu theo 5 `Governance_Profile`<br/>- Progressive Operational Locks (`G0 -> Sprint 1`, `G1/G2 -> Sprint 2+`, `G4 -> HandoverPackage`, `G6 -> Archive`)<br/>- Cặp chỉ số `Gate_Readiness` / `Waiver_Ratio` & `Single-Specialist Fallback` | - Khóa hạ cấp `governance_profile` sau `G0` (`403`)<br/>- Chặn đúng các hành động Sprint/Release/Archive theo từng Profile<br/>- Cảnh báo PMO khi `Waiver_Ratio > 30%`; gỡ deadlock cho team nhỏ chỉ có 1 Architect qua Director/Admin |
| **Phase 3.3** | **Hybrid 3-Axis CCB, Forward-Only PV & SLA** | **`FR-GOV-002`** | 4 (`002.1`–`002.4`) | Phase 2: `FinancialEvmEngine`, `RagHeatmapService` + Phase 3.1/3.2 (`G1` Lock) | - Schema `Workspace_CCB_Policy`, `Change_Request`, `Change_Request_Approval_Log`, `Project_Baseline_Version`<br/>- Động cơ 3 trục trên `v1` (`%Budget`, `%WorkingDays`, `%Scope_SP`) + `Absolute Caps` + `Noise Floor` + `Sign Asymmetry`<br/>- `Forward-Only PV Re-Allocator` & Cron nhắc nhở SLA `24h/48h/72h` | - Phân tuyến chính xác cả dự án `5k USD` (Noise Floor `<= E2`), dự án `5M USD` (Money Cap `E3/E4`) và dự án `AGILE_PRODUCT` không có `BAC`<br/>- Bảo toàn 100% điểm `pvSchedule` quá khứ khi Re-Baseline `CUSTOM_CURVE`<br/>- Tự động escalate khi quá hạn SLA |
| **Phase 3.4** | **Governance Hardening & 28-Case RTM Audit** | Toàn bộ Phase 3 | Hardening & QA | Phase 3.1 + 3.2 + 3.3 hoàn tất | - Kiểm thử thâm nhập Multi-tenant, `isPrivate`/`isPersonal`, Maker-Checker, Webhook HMAC<br/>- Benchmark `p95 <= 300ms` cho Tree/Gate và `<= 500ms` cho Re-Baselining | - Vượt qua **28/28 Test Cases** trong `02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`<br/>- `0` vi phạm `omnimer_defect_scanner.py` |
