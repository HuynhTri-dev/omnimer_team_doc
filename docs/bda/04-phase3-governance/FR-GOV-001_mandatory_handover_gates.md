# Feature: Mandatory Handover Gates (FR-GOV-001 — v2.0 Multi-Archetype Edition)

**Mô tả:** Phân hệ **Cổng Kiểm soát Bàn giao Bắt buộc (Mandatory Handover Quality Gates)** chuẩn hóa và cưỡng chế kỷ luật hồ sơ dự án qua hệ thống cổng kiểm soát thích ứng theo **5 Hồ sơ Quản trị (`Governance_Profile`)** — từ đầy đủ **7 cổng (`G0` $\rightarrow$ `G6`) & 18 hiện vật chuẩn (`DOC-01` $\rightarrow$ `DOC-18`)** cho dự án phần mềm Enterprise, đến bộ cổng tinh gọn cho Agile Product, R&D PoC, BAU Operations và dự án Non-IT (Marketing/Vận hành). Hệ thống gắn từng cổng với **Chốt chặn Vận hành Tiệm tiến (`Progressive Operational Locks`)** trên Sprint/Release/Archive để xóa bỏ nạn *"làm tài liệu đối phó ngày cuối"*, tách bạch cặp chỉ số **`Gate_Readiness_Score` vs `Waiver_Ratio` (`> 30%` cảnh báo PMO)**, và trang bị cơ chế **Leo thang Thay thế cho Team Nhỏ (`Single-Specialist Fallback`)** để không bao giờ bị deadlock khi dự án chỉ có 1 chuyên gia kỹ thuật duy nhất.

**Priority:** P0 (Critical — Must-have)

**Traceability:**
- **BRD Objective:** `OBJ-02/OBJ-GOVERNANCE` (*Mandate Documentation for Handovers — 100% compliance with profile-mandated Handover Checklist*, kế thừa [`OBJ-02`](../01-business-context/1-BRD.md) và [`RTM.csv`](../05-traceability/RTM.csv))
- **Parent BRD Business Rule:** `BR-002` (*The system must block Gate G4 Handover / Release if Gate Readiness Score is less than 100%*)
- **Feature Business Rules & NFR:** `BL-GOV-001.1`, `BL-GOV-001.2`, `BL-GOV-001.3`, `BL-GOV-001.4`, `BL-GOV-001.5`, `NFR-P3-PERF-01`, `NFR-P3-SEC-02`, `NFR-P3-AUD-01`
- **User Stories:** `US-GOV-001`, `US-GOV-003`
- **Test Cases (`9 TCs`):** `TC-GOV-001.1a`, `TC-GOV-001.2a`, `TC-GOV-001.2b`, `TC-GOV-001.2c`, `TC-GOV-001.3a`, `TC-GOV-001.3b`, `TC-GOV-001.4a`, `TC-GOV-001.4b`, `TC-GOV-001.4c`

**Prerequisites & Liên kết Đặc tả:**
- **Phase 1 Core RBAC, Sprint, Lifecycle/Templates & Asset Governance:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-018`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-018_project_lifecycle_templates.md) · [`FR-DOC-001`](../02-phase1-omniproject/asset_governance/01_SRS_ASSET_GOVERNANCE_AND_PLANNING_HANDOVER.md)
- **Phase 3 Companion Specs:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`FR-TRC-001`](./FR-TRC-001_end_to_end_traceability_engine.md) · [`FR-GOV-002`](./FR-GOV-002_change_control_board_ccb.md) · [`01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md`](./01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md) · [`02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-GOV-001.1** | **Profile-Driven Gate Lifecycle (`G0 -> G6`) & 18-Artifact Blueprint Initialization:** Khi khởi tạo Project từ Template (`FR-PRJ-018`) hoặc tạo mới theo 1 trong 5 `governance_profile` (`ENTERPRISE_SOFTWARE`, `AGILE_PRODUCT`, `RND_POC`, `BUSINESS_CAMPAIGN`, `BAU_OPERATIONS`), hệ thống tự động sinh tập cổng và danh mục hiện vật tương ứng (với `ENTERPRISE_SOFTWARE`: đủ **7 cổng `G0..G6` & 18 tài liệu `DOC-01..DOC-18`**, hỗ trợ alias `DOC-ERD` $\leftrightarrow$ `DOC-07`, `DOC-USER_MANUAL` $\leftrightarrow$ `DOC-15`). Ngay sau khi vượt cổng `G0_INITIATION`, hệ thống khóa quyền đổi/hạ cấp `governance_profile` đối với PM (`HTTP 403 GOVERNANCE_PROFILE_LOCKED`). | Sự kiện tạo `Project`, `governance_profile`, `workspace_id`, `project_id` | Các bản ghi `Project_Gate_Instance` & `Gate_Checklist_Item` khớp đúng Profile; khóa hạ cấp Profile sau `G0` | `BL-GOV-001.1`, `BL-GOV-001.5` | Must-have |
| **FR-GOV-001.2** | **Gate Lock Engine, Progressive Operational Locks & Dual Quality/Waiver Metrics:** Tính toán đồng thời **`Gate_Readiness_Score (%)`**, **`Substantive_Doc_Score (%)`** và **`Waiver_Ratio (%)`**. Chặn chuyển cổng với **`HTTP 403 GATE_VALIDATION_FAILED`** nếu `Gate_Readiness_Score < 100.0%`, tài liệu bị `STALE_VERSION`, còn lỗi `CRITICAL`/`HIGH` trong `FR-DOC-001`, còn Task `HOTFIX_PENDING_LINK` chưa gắn link hoặc `Effective_Test_Pass_Coverage < 100%` tại `G4`. Đồng thời thực thi **Khóa Vận hành Tiệm tiến**: chưa qua `G0` chặn `Start Sprint 1`; `ENTERPRISE_SOFTWARE` chưa qua `G1 & G2` chặn `Start Sprint 2+`; chưa qua `G4` chặn xuất gói `PHASE_SIGN_OFF` / `OPS_HANDOVER`; chưa qua `G6` chặn `Archive Project`. | `POST /api/v3/projects/{id}/gates/{gate_code}/advance`, hooks trên `Start Sprint`, `Create HandoverPackage`, `Archive Project` | Mở khóa cổng/thao tác vận hành (tại `G1` bật `is_baseline_locked = true`), hoặc chặn `HTTP 403 / 409` kèm danh sách lỗi chi tiết | `BL-GOV-001.1` (`BR-002`), `BL-GOV-001.3`, `BL-GOV-001.5` | Must-have |
| **FR-GOV-001.3** | **Role-Based Approval Authority, Single-Specialist Fallback & SHA-256 Sign-off:** Thực thi kiểm tra đúng vai trò chuyên môn khi ký duyệt (`Tech Lead / Architect` cho `DOC-07/ERD`, `SecOps Lead` cho `DOC-12`, `QA Lead` cho `DOC-11`) và cấm tuyệt đối người upload tự duyệt (`HTTP 403 SELF_APPROVAL_PROHIBITED`). **Chống Deadlock Team Nhỏ:** Khi Project không có thành viên `ACTIVE` thứ hai mang `required_approver_role` (khác người upload), hệ thống tự động mở quyền ký duyệt chéo thay thế cho `Delivery Director` hoặc `Workspace Admin` (ghi nhãn `[FALLBACK_AUTHORITY_SIGNOFF]` vào Audit Log). | `POST /api/v3/projects/{id}/gates/items/{doc_code}/approve`, `linked_asset_id`, `asset_version` | Trạng thái `APPROVED`, lưu `approved_by`, `is_fallback_signoff`, `approved_file_sha256`, `signature_sha256` | `BL-GOV-001.2`, `BL-GOV-001.3` | Must-have |
| **FR-GOV-001.4** | **Controlled Waiver Workflow & `> 30%` High-Waiver PMO Alert:** Khóa cứng không cho phép xin miễn trừ trên **5 tài liệu trụ cột của `ENTERPRISE_SOFTWARE` (`DOC-01, DOC-04, DOC-07, DOC-11, DOC-18` có `is_waivable = false` $\rightarrow$ `HTTP 422 ARTIFACT_NOT_WAIVABLE`)**. Với các tài liệu ngữ cảnh có `is_waivable = true`, PM gửi `Gate_Waiver_Request` (`waiver_reason >= 30` ký tự) để **1 cấp độc lập (`Delivery Director / Sponsor / PMO`, khác người xin)** phê duyệt thành `WAIVED_APPROVED`. Nếu tổng `Waiver_Ratio > 30.0%`, tự động phát cảnh báo Vàng `HIGH_WAIVER_GOVERNANCE_RISK` lên Dashboard PMO. | `POST /api/v3/projects/{id}/gates/items/{doc_code}/waiver-requests`, `POST .../waivers/{id}/decide` | Bản ghi `Gate_Waiver_Request`, trạng thái `WAIVED_APPROVED`, và cờ cảnh báo `high_waiver_risk` nếu `> 30.0%` | `BL-GOV-001.4` | Should-have |

---

## 2. Business Rules & Formulas

### 2.1 Cặp Công thức Sẵn sàng Cổng & Tỷ lệ Miễn trừ (Dual Gate Metrics)

Gọi $\mathcal{M}_P(G_k)$ là tập hiện vật bắt buộc lũy kế từ cổng khởi đầu đến cổng $G_k$ theo `governance_profile` của dự án $P$:

1. **Chỉ số Sẵn sàng Vượt Cổng (`Gate_Readiness_Score` — Điều kiện Khóa Cổng `BR-002`):**
   $$\text{Gate\_Readiness\_Score}(G_k) = \left(\frac{N_{\text{APPROVED}}(G_k) + N_{\text{WAIVED\_APPROVED}}(G_k)}{\left|\mathcal{M}_P(G_k)\right|}\right) \times 100\%$$

2. **Chỉ số Tài liệu Thực chất & Tỷ lệ Miễn trừ (`Substantive_Doc_Score` & `Waiver_Ratio` — Chống Lạm dụng Waiver):**
   $$\text{Substantive\_Doc\_Score}(G_k) = \left(\frac{N_{\text{APPROVED}}(G_k)}{\left|\mathcal{M}_P(G_k)\right|}\right) \times 100\%, \qquad \text{Waiver\_Ratio}(P) = \left(\frac{N_{\text{WAIVED\_APPROVED, total}}}{\left|\mathcal{M}_P(\text{All})\right|}\right) \times 100\%$$
   - Nếu $\text{Waiver\_Ratio}(P) > 30.0\%$: Hệ thống vẫn cho phép mở cổng khi đã được Director ký miễn trừ hợp lệ, nhưng tự động bật cờ **`HIGH_WAIVER_GOVERNANCE_RISK` (`AMBER`)** trên bảng giám sát PMO / Portfolio để lãnh đạo kiểm tra tránh lạm dụng miễn trừ.

3. **Điều kiện Tổng hợp Mở Khóa Cổng $G_k$ (`Composite Gate Pass Predicate`):**
   $$\text{CanAdvance}(G_k) \iff \begin{cases}
   \text{Gate\_Readiness\_Score}(G_k) == 100.0\% \\
   \land\; \forall d \in \mathcal{M}_P(G_k):\; d.\text{open\_critical\_high\_findings} == 0 \;\land\; d.\text{status} \neq \text{'STALE\_VERSION'} \\
   \land\; \text{PreviousActiveGate}(G_{k-1}).\text{status} == \text{'PASSED'} \\
   \land\; \left(G_k \neq G_3 \lor \text{Test\_Design\_Coverage} == 100.0\%\right) \\
   \land\; \left(G_k \neq G_4 \lor \left(\text{Effective\_Test\_Pass\_Coverage} == 100.0\% \;\land\; N_{\text{HOTFIX\_PENDING\_LINK}} == 0\right)\right)
   \end{cases}$$

### 2.2 Ma trận Ánh xạ 18 Hiện vật Chuẩn theo 5 `Governance_Profile`

| Cổng | Mã Chuẩn (`Alias`) | Tên Hiện Vật | Vai Trò Duyệt (`required_approver_role`) | `ENTERPRISE_SOFTWARE` *(18 docs / 7 gates)* | `AGILE_PRODUCT` *(10 docs / 4 gates)* | `RND_POC` *(4 docs / 2 gates)* | `BUSINESS_CAMPAIGN` *(5 docs / 3 gates)* | `BAU_OPERATIONS` *(4 docs / Release)* |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **G0** | **`DOC-01`** | Project Charter / Business Brief (BRD) | `SPONSOR_DIRECTOR` | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | — |
| **G0** | **`DOC-02`** | Stakeholder Register & RACI Matrix | `SPONSOR_DIRECTOR` / `PMO` | Bắt buộc *(Waivable)* | — | — | Bắt buộc *(Waivable)* | — |
| **G1** | **`DOC-03`** | Product Vision & Scope Document | `SPONSOR_DIRECTOR` | Bắt buộc *(Waivable)* | Bắt buộc *(Waivable)* | — | Bắt buộc *(Tại G0)* | — |
| **G1** | **`DOC-04`** | SRS / Functional Requirements Spec | `TECH_LEAD_ARCHITECT` | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | — | — | — |
| **G1** | **`DOC-05`** | RTM Traceability Baseline (`FR-TRC-001`) | `QA_LEAD` | Bắt buộc *(Waivable)* | — *(Auto-live)* | — | — | — |
| **G2** | **`DOC-06`** | Architecture Blueprint / Technical Note | `TECH_LEAD_ARCHITECT` | Bắt buộc *(Waivable)* | Bắt buộc *(Kiểm tại G4)* | Bắt buộc *(Tại G6)* | — | — |
| **G2** | **`DOC-07`** (`DOC-ERD`) | Database Schema, ERD & Data Dictionary | `TECH_LEAD_ARCHITECT` | **Bắt buộc (Khóa Waiver)** | Bắt buộc *(Waivable nếu No-DB)* | — | — *(Không áp dụng)* | — |
| **G2** | **`DOC-08`** | API & Integration Contract Spec | `TECH_LEAD_ARCHITECT` | Bắt buộc *(Waivable)* | Bắt buộc *(Kiểm tại G4)* | — | — | — |
| **G2** | **`DOC-09`** | UX/UI Design System & Wireframes | `SPONSOR_DIRECTOR` / `PO` | Bắt buộc *(Waivable)* | — | — | — | — |
| **G3** | **`DOC-10`** | Master Sprint / Campaign Execution Plan | `SPONSOR_DIRECTOR` / `PM` | Bắt buộc *(Waivable)* | — | — | **Bắt buộc (Khóa Waiver)** | — |
| **G3** | **`DOC-11`** | Master QA Test Plan (`TEST_PLAN`) | `QA_LEAD` | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Tại G4, Khóa Waiver)** | Bắt buộc *(Tại G6)* | — | **Bắt buộc / Release** |
| **G4** | **`DOC-12`** | Security & Pentest Report (`PENTEST_PLAN`) | `SECOPS_LEAD` | Bắt buộc *(Waivable)* | Bắt buộc *(Waivable)* | — | — | Bắt buộc *(Waivable)* |
| **G4** | **`DOC-13`** | Data Migration & Rollback Plan | `TECH_LEAD_ARCHITECT` | Bắt buộc *(Waivable)* | — | — | — | — |
| **G4** | **`DOC-14`** | Release Notes & Deployment Runbook | `TECH_LEAD_ARCHITECT` | Bắt buộc *(Waivable)* | Bắt buộc *(Waivable)* | — | — | **Bắt buộc / Release** |
| **G4** | **`DOC-15`** (`DOC-USER_MANUAL`) | End-User & Admin Guide | `QA_LEAD` / `PO` | Bắt buộc *(Waivable)* | — | — | — | — |
| **G5** | **`DOC-16`** | Incident Response & SLA Playbook | `SECOPS_LEAD` | Bắt buộc *(Waivable)* | — | — | — | Bắt buộc *(Living)* |
| **G5** | **`DOC-17`** | Formal UAT Acceptance Certificate | `SPONSOR_DIRECTOR` / `CLIENT` | Bắt buộc *(Waivable)* | — | — | — | — |
| **G6** | **`DOC-18`** | Post-Mortem & Final Handover Manifest | `SPONSOR_DIRECTOR` / `PMO` | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | **Bắt buộc (Khóa Waiver)** | — |

### 2.3 Bảng Quy tắc Nghiệp vụ (Business Rules)

| BR ID | Rule Name & Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-GOV-001.1** | **Profile-Scoped Cumulative Gate Lock:** Hệ thống khóa cứng thao tác chuyển cổng $G_k$ nếu `Gate_Readiness_Score(Gk) < 100.0%` hoặc cổng liền trước trong Profile chưa `PASSED`. Tài liệu ở trạng thái `UPLOADED_UNAPPROVED`, `CHANGES_REQUESTED` hoặc `STALE_VERSION` đều tính là chưa đạt (`HTTP 403 GATE_VALIDATION_FAILED`). | `FR-GOV-001.1`, `FR-GOV-001.2` | `BR-002` |
| **BL-GOV-001.2** | **Role Authority, Maker-Checker & Single-Specialist Fallback:** (a) Mỗi `doc_code` phải do đúng `required_approver_role` ký duyệt (`PM` không có quyền Architect tự duyệt `DOC-07/DOC-ERD` $\rightarrow$ `HTTP 403 UNAUTHORIZED_GATE_APPROVER_ROLE`). (b) Cấm tuyệt đối người upload tự duyệt bài của mình (`approver_id != submitted_by` $\rightarrow$ `HTTP 403 SELF_APPROVAL_PROHIBITED`). (c) **Fallback Team Nhỏ:** Khi trong Project không có thành viên `ACTIVE` thứ hai nào giữ `required_approver_role` (khác `submitted_by`), hệ thống tự động cho phép `Delivery Director` hoặc `Workspace Admin` (khác `submitted_by`) ký duyệt chéo kèm cờ `is_fallback_signoff = true` trong Audit Log. | `FR-GOV-001.3` | `BR-002` |
| **BL-GOV-001.3** | **Asset SHA-256 Integrity, Critical Finding Blocker & G1 Baseline Trigger:** Mục Gate phải liên kết tới `ProjectAssetVersion` hợp lệ (`FR-DOC-001`) không còn lỗi `CRITICAL`/`HIGH` mở (`HTTP 409 UNRESOLVED_CRITICAL_FINDINGS`). Tại `G4`, bắt buộc `Effective_Test_Pass_Coverage == 100.0%` và `0` Task `HOTFIX_PENDING_LINK`. Ngay khi vượt cổng `G1`, hệ thống tự động bật `project.is_baseline_locked = true` và chụp `Project_Baseline_Version (v1)`. | `FR-GOV-001.2`, `FR-GOV-001.3` | `BR-002`, `BR-004` |
| **BL-GOV-001.4** | **Unified 5 Core Pillars Inviolability & `> 30%` Waiver Risk Alert:** Trong `ENTERPRISE_SOFTWARE`, chính xác **5 tài liệu trụ cột (`DOC-01, DOC-04, DOC-07, DOC-11, DOC-18`)** có `is_waivable = false` (`HTTP 422 ARTIFACT_NOT_WAIVABLE`). Các tài liệu `is_waivable = true` được miễn trừ qua **1 cấp phê duyệt độc lập** (`Delivery Director / Sponsor / PMO`, `decided_by != requested_by`, `waiver_reason >= 30` ký tự). Nếu `Waiver_Ratio > 30.0%`, tự động kích hoạt cảnh báo `HIGH_WAIVER_GOVERNANCE_RISK` (`AMBER`) lên Dashboard PMO. | `FR-GOV-001.4` | `BR-002` |
| **BL-GOV-001.5** | **Progressive Operational Locks & Post-G0 Profile Lock:** (a) Sau khi `G0_INITIATION` đạt `PASSED`, chặn PM đổi/hạ cấp `governance_profile` (`HTTP 403 GOVERNANCE_PROFILE_LOCKED`; chỉ `PMO / Admin / Delivery Director` được đổi kèm lý do Audit). (b) Chưa qua `G0` $\rightarrow$ chặn `Start Sprint 1` (`HTTP 409 GATE_G0_REQUIRED_FOR_SPRINT`); trên `ENTERPRISE_SOFTWARE` chưa qua `G1 & G2` $\rightarrow$ cho chạy Sprint 1 nhưng chặn `Start Sprint 2+` (`HTTP 409 GATE_G2_REQUIRED_FOR_SPRINT_2`); chưa qua `G4` $\rightarrow$ chặn xuất `HandoverPackage` loại `PHASE_SIGN_OFF` / `OPS_HANDOVER`; chưa qua `G6` $\rightarrow$ chặn `Archive Project` (`FR-PRJ-018.4`). | `FR-GOV-001.1`, `FR-GOV-001.2` | `BR-002` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Scenario / Condition | System Behavior & Handling | Expected Output / HTTP Status |
|---|---|---|---|
| **EC-GOV-01** | **Team chỉ có duy nhất 1 Tech Lead (người trực tiếp viết & upload `DOC-07 ERD`) trong dự án 6 người:** Tech Lead không thể tự duyệt (`SELF_APPROVAL_PROHIBITED`), PM cũng không có role Architect. | Hệ thống truy vấn `ProjectMember` thấy số thành viên `ACTIVE` khác `submitted_by` có role `TECH_LEAD_ARCHITECT` bằng `0` $\rightarrow$ tự động kích hoạt `Single-Specialist Fallback`, mở quyền cho `Delivery Director` hoặc `Workspace Admin` ký nghiệm thu chéo với cờ `is_fallback_signoff = true`. | Duyệt chéo thành công `HTTP 200`, không bị deadlock |
| **EC-GOV-02** | **Dự án Marketing (`BUSINESS_CAMPAIGN`) hoặc AI PoC (`RND_POC`) đi tới cổng đóng dự án:** Không có Database ERD hay Pentest Report. | Do dự án khởi tạo theo Profile `BUSINESS_CAMPAIGN` (5 docs nghiệp vụ) hoặc `RND_POC` (4 docs), hệ thống không sinh `DOC-07` hay `DOC-12`, giúp dự án vận hành và đóng `G6` mượt mà 100% đúng bản chất nghiệp vụ. | Không bị kẹt bởi tài liệu kỹ thuật không liên quan |
| **EC-GOV-03** | **PM cố tình xin hạ `governance_profile` từ `ENTERPRISE_SOFTWARE` xuống `RND_POC` ở giữa dự án (sau `G0`) để trốn 14 tài liệu:** | Chặn ngay tại API cập nhật Project đối với vai trò `PM` và ghi cảnh báo vào Org Audit Log. Chỉ `Workspace Admin / PMO` hoặc `Delivery Director` mới có quyền chuyển đổi Profile. | `HTTP 403 Forbidden (GOVERNANCE_PROFILE_LOCKED)` |
| **EC-GOV-04** | **Đội dự án `ENTERPRISE_SOFTWARE` định bỏ mặc tài liệu để code liền mạch tới cuối dự án rồi mới nộp đối phó:** PM bấm `Start Sprint 2` khi vẫn đang ở `G0`/`G1` (chưa qua `G2_ARCHITECTURE_DESIGN`). | Hệ thống cho phép hoàn thành Sprint 1 (Foundation/Design), nhưng chặn cứng lệnh `Start Sprint 2` cho tới khi `G1` và `G2` đạt `PASSED`. | `HTTP 409 Conflict (GATE_G2_REQUIRED_FOR_SPRINT_2)` |
| **EC-GOV-05** | **Lạm dụng xin miễn trừ Waiver tràn lan (`Waiver_Ratio > 30.0%`):** Dự án Enterprise xin miễn trừ 6/18 tài liệu (`33.33% > 30.0%`). | Nếu được Director duyệt hợp lệ thì `Gate_Readiness_Score` vẫn đạt `100.0%` để không làm tắc dự án, nhưng `Substantive_Doc_Score` hiển thị rõ **`66.67%`** và hệ thống bắn cảnh báo Vàng `HIGH_WAIVER_GOVERNANCE_RISK` lên Dashboard PMO. | `waiver_ratio_pct: 33.33`, `high_waiver_risk: true` |
| **EC-GOV-06** | **Xin miễn trừ cho 1 trong 5 tài liệu trụ cột (`DOC-01, 04, 07, 11, 18`) trên dự án `ENTERPRISE_SOFTWARE`:** | Bác bỏ ngay lập tức vì `is_waivable == false`. | `HTTP 422 Unprocessable Entity (ARTIFACT_NOT_WAIVABLE)` |
| **EC-GOV-07** | **Tài liệu `DOC-07` đã duyệt ở `v1` nhưng sau đó upload bản nháp `v2` chưa duyệt lại, hoặc `DOC-12` còn lỗi `CRITICAL`, hoặc còn Task `HOTFIX_PENDING_LINK` khi bấm qua `G4`:** | Tự động hạ trạng thái mục `DOC-07` về `STALE_VERSION` và chặn vượt cổng `G4` cho đến khi duyệt lại `v2`, vá xong lỗi `CRITICAL`, đạt `Effective_Test_Pass_Coverage == 100%` và gắn xong retro-link cho mọi Hotfix. | `HTTP 403` / `HTTP 409` kèm lý do chặn chính xác |

---

## 4. Data Contract & Data Structure

### 4.1 Database Entities
- **`Project_Gate_Instance`:** `gate_instance_id (PK)`, `workspace_id`, `project_id`, `governance_profile_snapshot`, `gate_code` (`G0..G6`), `sequence_order`, `is_applicable` (`Boolean`), `status` (`LOCKED, IN_REVIEW, PASSED`), `gate_readiness_score` (`Decimal(5,2)`), `substantive_doc_score` (`Decimal(5,2)`), `waiver_ratio_pct` (`Decimal(5,2)`), `passed_by`, `passed_at`, `version` (`OCC >= 1`).
- **`Gate_Checklist_Item`:** `checklist_item_id (PK)`, `workspace_id`, `project_id`, `gate_instance_id`, `doc_code` (`DOC-01..DOC-18`), `legacy_alias_code` (`DOC-ERD`, `DOC-USER_MANUAL`), `title`, `required_approver_role`, `is_waivable` (`Boolean`), `status` (`PENDING, UPLOADED_UNAPPROVED, CHANGES_REQUESTED, APPROVED, STALE_VERSION, WAIVED_PENDING, WAIVED_APPROVED`), `linked_asset_id`, `approved_version_number`, `approved_file_sha256`, `submitted_by`, `approved_by` (`!= submitted_by`), `is_fallback_signoff` (`Boolean`, mặc định `false`), `signature_sha256`, `approved_at`, `version`.
- **`Gate_Waiver_Request`:** `waiver_id (PK)`, `workspace_id`, `project_id`, `checklist_item_id`, `requested_by`, `waiver_reason` (`>= 30 chars`), `status` (`PENDING, APPROVED, REJECTED`), `decided_by` (`Delivery Director / Sponsor / PMO`, `CHECK (decided_by <> requested_by)`), `decision_comment`, `decided_at`.

### 4.2 API & Payload Contracts

#### Contract 1: `GET /api/v3/projects/{project_id}/gates/G4_HANDOVER_RELEASE`
```json
{
  "workspace_id": "ws-001",
  "project_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "governance_profile": "ENTERPRISE_SOFTWARE",
  "target_gate": "G4_HANDOVER_RELEASE",
  "metrics": {
    "cumulative_mandatory_count": 15,
    "approved_count": 13,
    "waived_approved_count": 1,
    "gate_readiness_score": 93.33,
    "substantive_doc_score": 86.67,
    "waiver_ratio_pct": 6.67,
    "high_waiver_risk": false,
    "effective_test_pass_coverage_pct": 100.0,
    "open_hotfix_debt_count": 0
  },
  "operational_locks": {
    "can_start_next_sprint": true,
    "can_export_release_handover_package": false,
    "can_archive_project": false
  },
  "can_advance": false
}
```

---

## 5. RBAC & Permissions Matrix

| Thao Tác / Quyền Truy Cập (`FR-GOV-001`) | Workspace Admin / PMO | Portfolio Board / CEO | Delivery Director / Sponsor | Tech Lead / Architect | QA Lead | SecOps Lead | Project Manager (PM) *(Assigned)* | Team Member | Guest / Client |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Đổi `governance_profile` sau khi đã vượt cổng `G0` | ✅ *(Audit Log)* | ❌ | ✅ *(Audit Log)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Nộp / Đính kèm `ProjectAsset` vào mục Gate Checklist | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ *(Tài liệu mình làm)* | ❌ (`403`) |
| Ký duyệt nhóm Kiến trúc / Kỹ thuật (`DOC-04, 06, 07/ERD, 08, 13, 14`) | 🟡 *(Chỉ khi bật `Single-Specialist Fallback` & khác Uploader)* | ❌ | 🟡 *(Chỉ khi bật `Single-Specialist Fallback` & khác Uploader)* | ✅ *(Khác Uploader)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Ký duyệt nhóm Chất lượng (`DOC-05, 11, 15/USER_MANUAL`) | 🟡 *(Fallback)* | ❌ | 🟡 *(Fallback)* | ❌ (`403`) | ✅ *(Khác Uploader)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Ký duyệt nhóm Bảo mật (`DOC-12, 16`) | 🟡 *(Fallback)* | ❌ | 🟡 *(Fallback)* | ❌ (`403`) | ❌ (`403`) | ✅ *(Khác Uploader)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Ký duyệt nhóm Chiến lược / Nghiệm thu (`DOC-01, 02, 03, 17, 18`) | 🟡 *(PMO cho `DOC-02, 18`)* | ✅ | ✅ *(Khác Uploader)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | 🟡 *(Chỉ `DOC-17` UAT)* |
| Tạo đơn xin Miễn trừ (`Gate_Waiver_Request` cho mục `is_waivable = true`) | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ (`403`) | ❌ (`403`) |
| Phê duyệt đơn Miễn trừ (`WAIVED_APPROVED` — 1 cấp độc lập) | ✅ *(PMO, khác Requester)* | ✅ *(Khác Requester)* | ✅ *(Khác Requester)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Bấm nút Chuyển Cổng (`Advance Gate`) | ✅ | ❌ | ✅ | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ✅ *(Khi `Readiness == 100%`)* | ❌ (`403`) | ❌ (`403`) |

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1 Sequence Diagram: Khóa Vận hành Tiệm tiến, Fallback Team Nhỏ & Kiểm định Cổng `G4`

```mermaid
sequenceDiagram
    autonumber
    actor PM as "Project Manager"
    actor Arch as "Sole Tech Lead (Author)"
    actor Dir as "Delivery Director"
    participant API as "Gate & Sprint Governance API"
    participant DB as "PostgreSQL (Gates & Assets)"

    Note over PM,DB: "1. Khóa Vận hành Tiệm tiến: Cố Start Sprint 2 khi chưa qua G2_ARCHITECTURE_DESIGN"
    PM->>API: "POST /api/v1/sprints/{sprint_2_id}/start (Project Profile = ENTERPRISE_SOFTWARE)"
    API->>DB: "Kiểm tra trạng thái G1 & G2 -> G2 vẫn đang IN_REVIEW"
    API-->>PM: "HTTP 409 Conflict (GATE_G2_REQUIRED_FOR_SPRINT_2: Phải hoàn tất duyệt Kiến trúc & ERD trước Sprint 2)"

    Note over Arch,DB: "2. Gỡ Deadlock Team Nhỏ: Dự án chỉ có 1 Tech Lead duy nhất vừa upload DOC-07 (DOC-ERD)"
    Arch->>API: "POST /api/v3/projects/{id}/gates/items/DOC-07/approve (Tự bấm duyệt bài mình)"
    API-->>Arch: "HTTP 403 Forbidden (SELF_APPROVAL_PROHIBITED)"
    Dir->>API: "POST /api/v3/projects/{id}/gates/items/DOC-07/approve"
    API->>DB: "Xác nhận Project có 0 Tech Lead thứ 2 -> Cho phép Director duyệt Fallback (is_fallback_signoff = true)"
    API-->>Dir: "HTTP 200 OK (DOC-07 = APPROVED + signature_sha256 + Audit Log [FALLBACK_AUTHORITY_SIGNOFF])"

    Note over PM,DB: "3. Tách chỉ số Gate_Readiness_Score vs Waiver_Ratio tại G4"
    PM->>API: "POST /api/v3/projects/{id}/gates/G4_HANDOVER_RELEASE/advance"
    API->>DB: "Kiểm tra Gate_Readiness == 100%, Effective_Test_Pass == 100%, 0 Critical Findings, 0 Hotfix nợ link"
    API-->>PM: "HTTP 200 OK (G4 = PASSED, mở khóa xuất gói Release HandoverPackage)"
```

### 6.2 Entity Relationship Diagram (ERD): Mô hình Mandatory Gates Đa Hồ sơ

```mermaid
erDiagram
    PROJECT ||--o{ PROJECT_GATE_INSTANCE : "seeds_by_governance_profile"
    PROJECT_GATE_INSTANCE ||--o{ GATE_CHECKLIST_ITEM : "mandates_profile_docs"
    PROJECT_ASSET ||--o{ GATE_CHECKLIST_ITEM : "binds_sha256_version"
    GATE_CHECKLIST_ITEM ||--o{ GATE_WAIVER_REQUEST : "tracks_waivers"

    PROJECT_GATE_INSTANCE {
        uuid gate_instance_id PK
        uuid workspace_id FK
        uuid project_id FK
        enum gate_code
        enum status
        decimal gate_readiness_score
        decimal substantive_doc_score
        decimal waiver_ratio_pct
        int version
    }

    GATE_CHECKLIST_ITEM {
        uuid checklist_item_id PK
        uuid gate_instance_id FK
        varchar doc_code
        varchar legacy_alias_code
        enum required_approver_role
        boolean is_waivable
        enum status
        uuid linked_asset_id FK
        int approved_version_number
        uuid submitted_by FK
        uuid approved_by FK
        boolean is_fallback_signoff
        char signature_sha256
        int version
    }

    GATE_WAIVER_REQUEST {
        uuid waiver_id PK
        uuid checklist_item_id FK
        uuid requested_by FK
        text waiver_reason
        enum status
        uuid decided_by FK
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### US-GOV-001: Cổng Bàn giao Thích ứng Đa Loại hình Dự án & Khóa Vận hành Tiệm tiến
**Là** PMO / QA Lead / Project Manager,
**Tôi muốn** hệ thống tự động sinh đúng bộ cổng kiểm soát theo `Governance_Profile` của từng loại dự án và gắn khóa vận hành tiệm tiến vào thao tác Start Sprint, Xuất Gói Release và Archive Project,
**Để** dự án phần mềm lớn không thể code đối phó đến ngày cuối mới làm tài liệu, trong khi các dự án Agile, R&D PoC hay Marketing vẫn chạy mượt mà không bị kẹt bởi các tài liệu không phù hợp.

**Acceptance Criteria (Gherkin):**
```gherkin
# Khởi tạo theo 5 Governance_Profile & Chặn cổng G4 khi Readiness < 100% (TC-GOV-001.1a, TC-GOV-001.2a)
Scenario: Sinh đúng bộ tài liệu theo Governance Profile và chặn cổng G4 khi thiếu tài liệu hoặc chưa đạt Test Pass 100%
  Given dự án "OmniMer Banking" tạo với governance_profile = "ENTERPRISE_SOFTWARE" được sinh đủ 7 cổng G0..G6 và 18 tài liệu chuẩn
  And dự án "Summer Marketing" tạo với governance_profile = "BUSINESS_CAMPAIGN" chỉ sinh 3 cổng nghiệp vụ (không có DOC-07 ERD hay DOC-12 Pentest)
  When tại cổng G4 của "OmniMer Banking", mục "DOC-15 (DOC-USER_MANUAL)" đang PENDING (Gate_Readiness_Score = 93.33% < 100%)
  Then gọi POST /gates/G4_HANDOVER_RELEASE/advance bị chặn với HTTP 403 Forbidden ("GATE_VALIDATION_FAILED")

# Khóa Vận hành Tiệm tiến & Khóa hạ cấp Governance Profile sau G0 (TC-GOV-001.2c)
Scenario: Chặn PM tự hạ cấp Profile sau G0, chặn Start Sprint 2 khi chưa qua G2 và chặn Archive khi chưa qua G6
  Given dự án "OmniMer Banking" (ENTERPRISE_SOFTWARE) đã vượt cổng G0_INITIATION và đang chạy Sprint 1
  When PM cố đổi governance_profile sang "RND_POC" -> bị chặn HTTP 403 ("GOVERNANCE_PROFILE_LOCKED")
  When PM cố bấm "Start Sprint 2" trong khi cổng G2_ARCHITECTURE_DESIGN chưa đạt PASSED -> bị chặn HTTP 409 ("GATE_G2_REQUIRED_FOR_SPRINT_2")
  When PM cố gọi Archive Project trước khi vượt cổng G6_PROJECT_CLOSURE -> bị chặn HTTP 409 ("SEQUENTIAL_GATE_ORDER_VIOLATION")

# Chặn khi còn lỗi Critical / Stale Version & Mở khóa Baseline tại G1 (TC-GOV-001.2b, TC-GOV-001.4c)
Scenario: Mở khóa Baseline Freeze khi qua G1 và chặn G4 nếu còn lỗi Pentest Critical hoặc Stale Asset Version
  Given vượt cổng G1_REQUIREMENTS_BASELINE tự động đặt project.is_baseline_locked = true và tạo Project_Baseline_Version v1
  When tại G4, DOC-12 còn Finding CRITICAL đang OPEN hoặc DOC-07 có bản nháp v2 mới chưa tái ký duyệt
  Then hệ thống chặn vượt cổng G4 với HTTP 409 ("UNRESOLVED_CRITICAL_FINDINGS") / HTTP 403 ("GATE_STALE_ASSET_VERSION")
```

---

### US-GOV-003: Phân quyền Ký duyệt Chuyên môn, Fallback Team Nhỏ & Quản trị Minh bạch Tỷ lệ Miễn trừ (`Waiver_Ratio`)
**Là** Tech Lead / Delivery Director / PMO,
**Tôi muốn** mỗi tài liệu được ký duyệt bởi đúng vai trò chuyên môn (có cơ chế Fallback lên Director/Admin khi team nhỏ chỉ có 1 chuyên gia duy nhất) và tách riêng `Waiver_Ratio` để cảnh báo khi miễn trừ vượt `30%`,
**Để** vừa giữ vững tính liêm chính Maker-Checker không gây deadlock cho team nhỏ, vừa phát hiện ngay các dự án lạm dụng xin miễn trừ tài liệu.

**Acceptance Criteria (Gherkin):**
```gherkin
# Chặn PM duyệt sai vai trò, chặn tự duyệt & Fallback gỡ Deadlock Team Nhỏ (TC-GOV-001.3a, TC-GOV-001.3b)
Scenario: Chặn PM tự duyệt ERD, chặn Author tự duyệt và mở Fallback cho Director khi dự án chỉ có 1 Tech Lead duy nhất
  Given dự án nhỏ 6 người chỉ có duy nhất 1 Tech Lead A, và chính Tech Lead A là người upload "DOC-07 (DOC-ERD)" v1
  When PM gọi API duyệt "DOC-07" -> bị chặn HTTP 403 ("UNAUTHORIZED_GATE_APPROVER_ROLE")
  When chính Tech Lead A gọi API tự duyệt "DOC-07" -> bị chặn HTTP 403 ("SELF_APPROVAL_PROHIBITED")
  When Delivery Director (khác Tech Lead A) gọi API duyệt "DOC-07"
  Then hệ thống xác nhận dự án không có Tech Lead thứ 2, lưu APPROVED với is_fallback_signoff = true kèm signature_sha256 và Audit Log

# Thống nhất 5 Trụ cột Khóa Waiver & Cảnh báo PMO khi Waiver_Ratio > 30% (TC-GOV-001.4a, TC-GOV-001.4b)
Scenario: Cấm miễn trừ 5 tài liệu trụ cột và phát cảnh báo Vàng lên PMO khi tỷ lệ miễn trừ vượt quá 30%
  Given dự án ENTERPRISE_SOFTWARE có 5 tài liệu trụ cột không cho miễn trừ (DOC-01, DOC-04, DOC-07, DOC-11, DOC-18)
  When PM gửi Gate_Waiver_Request cho bất kỳ mã nào trong 5 mã trên -> bị từ chối HTTP 422 ("ARTIFACT_NOT_WAIVABLE")
  When PM xin miễn trừ 6 tài liệu ngữ cảnh (is_waivable = true, chiếm 6/18 = 33.33% > 30.0%) và được Delivery Director độc lập phê duyệt
  Then các mục chuyển sang "WAIVED_APPROVED", Gate_Readiness_Score vẫn đạt 100%, nhưng Substantive_Doc_Score hiển thị 66.67% kèm cảnh báo AMBER "HIGH_WAIVER_GOVERNANCE_RISK" trên Dashboard PMO
```
