# Phase 3: Governance & Traceability — Business & Domain Architecture (BDA v2.0 Multi-Archetype Edition)

Chào mừng đến với bộ tài liệu Đặc tả Yêu cầu Nghiệp vụ & Kiến trúc Miền (BDA `v2.0`) cho phân hệ **Phase 3: Governance & Traceability** của hệ thống **OmniMer Enterprise PMIS**. Phân hệ này đóng vai trò là **tầng hiến pháp quản trị doanh nghiệp thích ứng đa mô hình (Multi-Archetype Constitutional Governance Layer)** đặt trực tiếp lên nền tảng thực thi của [Phase 1: OmniProject Core & Asset Governance](../02-phase1-omniproject/README.md) và tầng đo lường tài chính/rủi ro của [Phase 2: Control & Analytics](../03-phase2-control-analytics/README.md).

Bộ tài liệu bao gồm kiến trúc **5 Hồ sơ Quản trị Dự án (`Governance_Profile`)**, **3 Phân hệ Tính năng lớn (FRD)** với **12 Tính năng con (Sub-features)**, **8 User Stories (`US-*`)**, và **28 Test Cases (`TC-*`)**, đi kèm từ điển công thức khóa cứng, lộ trình 4 tiểu giai đoạn, bản đặc tả tổng thể SRS chuẩn IEEE 830 và ma trận truy vết RTM đầy đủ.

---

## 🧭 Triết lý Quản trị Thích ứng Đa Loại hình Dự án (Multi-Archetype Governance)

Thay vì áp một khuôn Waterfall cứng nhắc lên mọi đội ngũ, Phase 3 `v2.0` trang bị **5 Hồ sơ Quản trị Chuẩn (`ENTERPRISE_SOFTWARE`, `AGILE_PRODUCT`, `RND_POC`, `BUSINESS_CAMPAIGN`, `BAU_OPERATIONS`)** gắn liền với hệ thống Project Templates (`FR-PRJ-018`) dựa trên 3 trụ cột tối ưu:

1. **Zero "Vibe Coding" & Zero MTTR Friction (`FR-TRC-001`):** Liên kết yêu cầu tùy chọn (`BL-TRC-001.1`) kết hợp nút kỹ thuật **`NFR`** và cửa ứng cứu sự cố **`HOTFIX_FAST_TRACK` (SLA hậu kiểm 24h, khóa cổng `DONE`)**; định tuyến chính xác Git Commit trên cả **Monorepo đa dự án** qua mã ngắn **`<PROJECT_KEY>-<NUMBER>`** (VD: `OMNI-101`); và đo thực chất **3 chỉ số độ phủ trên Nút Yêu cầu Lá (`Leaf_Task`, `Test_Design`, `Effective_Test_Pass`)**.
2. **Progressive Stage-Gates & Anti-Deadlock Sign-off (`FR-GOV-001`):** Gắn cổng `G0..G6` với **Khóa Vận hành Tiệm tiến** (`Start Sprint 1`, `Start Sprint 2+`, `Release HandoverPackage`, `Archive Project`) để chấm dứt nạn *"nộp dồn tài liệu đối phó ngày cuối"*; tách riêng **`Gate_Readiness_Score` vs `Waiver_Ratio` (`> 30%` cảnh báo PMO)**; và tự động mở **`Single-Specialist Fallback`** lên Director/Admin khi team nhỏ chỉ có 1 chuyên gia kỹ thuật duy nhất.
3. **Hybrid 3-Axis CCB & Forward-Only PV Re-Baselining (`FR-GOV-002`):** Định lượng thay đổi trên **3 trục (`%Budget`, `%WorkingDays`, `%Scope_SP`) so với cam kết gốc `v1`**, kết hợp **Trần Tiền/Ngày Tuyệt đối** (chặn lọt khoản chi trăm ngàn USD ở siêu dự án), **Sàn Chống Nhiễu** (không làm phiền CEO vì 1–2 ngày ở dự án nhỏ) và phân biệt **Cải tiến Hiệu suất ($\Delta \le 0$)** với **Cắt giảm Scope**; đồng thời tái phân bổ **`Forward-Only PV`** bảo toàn 100% lịch sử Burn Rate quá khứ trong `FinancialEvmEngine` và tự động leo thang khi quá hạn **SLA `24h/48h/72h`**.

---

## 📚 Tài liệu Tổng hợp, Lộ trình & Truy vết (Master Index)

> - **Từ điển Thuật ngữ, 5 Governance Profiles & Hợp đồng Toán học:** [**00_domain_terminology.md**](./00_domain_terminology.md)
> - **Lộ trình Triển khai 4 Tiểu giai đoạn (Phase 3.1 → 3.4):** [**00_DEVELOPMENT_PHASES_ROADMAP.md**](./00_DEVELOPMENT_PHASES_ROADMAP.md)
> - **FRD 1 — End-to-End Traceability Engine (`FR-TRC-001`):** [**FR-TRC-001_end_to_end_traceability_engine.md**](./FR-TRC-001_end_to_end_traceability_engine.md)
> - **FRD 2 — Mandatory Handover Gates (`FR-GOV-001`):** [**FR-GOV-001_mandatory_handover_gates.md**](./FR-GOV-001_mandatory_handover_gates.md)
> - **FRD 3 — Multi-Model CCB & EVM Re-Baselining (`FR-GOV-002`):** [**FR-GOV-002_change_control_board_ccb.md**](./FR-GOV-002_change_control_board_ccb.md)
> - **Tài liệu Đặc tả Phần mềm Tổng thể (SRS v2.0 — IEEE 830 / ISO 25010):** [**01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md**](./01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md)
> - **Ma trận Truy vết Yêu cầu 28 dòng (RTM — CSV RFC 4180):** [**02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv**](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv)
> - **Tài liệu Bản thảo Gốc (Read-only Baseline Reference):** [**PHASE3_GOVERNANCE_MERGED.md**](./PHASE3_GOVERNANCE_MERGED.md)

---

## 🔗 Kiến trúc Liên kết với Phase 1 & Phase 2 (Cross-Phase Data Flow)

```mermaid
flowchart LR
    subgraph P1["Phase 1: OmniProject & Asset Governance"]
        P1_TMPL["FR-PRJ-018 Templates & Lifecycle<br/>+ FR-PRJ-009 Sprints"]
        P1_TASK["Task (OMNI-101), Subtask, Personal,<br/>OmniChannel Ticket & Public Intake"]
        P1_DOC["FR-DOC-001 ProjectAsset SHA-256,<br/>TEST_PLAN, PENTEST_PLAN & Bundles"]
    end

    subgraph P2["Phase 2: Control & Analytics"]
        P2_FIN["FR-FIN-001 FinancialEvmEngine<br/>BAC, pvSchedule & EVM_Snapshot"]
        P2_ANA["FR-ANA-001 RagHeatmapService<br/>CRS 0-100 & Executive RAG"]
    end

    subgraph P3["Phase 3: Governance & Traceability v2.0"]
        TRC["FR-TRC-001<br/>Multi-Profile Tree, NFR, 24h Hotfix,<br/>Monorepo Git & 3 Leaf Coverages"]
        GOV1["FR-GOV-001<br/>Progressive Gates G0-G6, Readiness vs<br/>Waiver Ratio & Specialist Fallback"]
        GOV2["FR-GOV-002<br/>Hybrid 3-Axis CCB (v1 + Caps/Floor),<br/>Forward-Only PV & 24/48/72h SLA"]
    end

    P1_TMPL <-->|"5 Governance Profiles & Progressive Sprint/Archive Locks"| GOV1
    P1_TASK <-->|"Optional Requirement Link, Hotfix Gate & Cascade EC-01"| TRC
    P1_DOC -->|"TEST_PLAN PASS/FAIL -> Effective Test Coverage"| TRC
    P1_DOC <-->|"SHA-256 Sign-off, 0 Critical Findings & Release Lock"| GOV1

    TRC -->|"G3 Test Design 100%, G4 Test Pass 100% & 0 Hotfix Debt"| GOV1
    GOV1 -->|"G0 Profile Lock & G1 Initial Baseline v1 Lock"| GOV2
    GOV2 -->|"Unlock / Close Baseline FR, NFR & SP"| TRC
    GOV2 -->|"Freeze direct PUT & Forward-Only PV Re-Baseline"| P2_FIN
    P2_FIN -->|"Updated SPI / CPI -> Recompute CRS"| P2_ANA
```
