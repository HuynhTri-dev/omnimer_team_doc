# Feature: End-to-End Traceability Engine (FR-TRC-001 — v2.0 Multi-Archetype Edition)

**Mô tả:** Phân hệ **Động cơ Truy vết Toàn trình (End-to-End Traceability Engine)** thiết lập và cưỡng chế chuỗi liên kết khép kín từ Mục tiêu Chiến lược (`Strategic Objective — OBJ`) $\rightarrow$ Yêu cầu Nghiệp vụ (`Business Requirement — BR`) $\rightarrow$ Yêu cầu Chức năng / Phi Chức năng (`FR` / `NFR`) $\rightarrow$ Câu chuyện Người dùng (`User Story — US`) $\rightarrow$ Tác vụ Thực thi (`Root Task` mang mã chuẩn `<PROJECT_KEY>-<TASK_NUMBER>`) $\rightarrow$ Bằng chứng Mã nguồn & Kiểm thử (`Git Commit / Merge Request` & `Test Case`). Hệ thống thích ứng độ sâu cây truy vết theo **5 Hồ sơ Quản trị (`Governance_Profile`)**, triệt tiêu **"Vibe Coding"** qua cơ chế chặn Orphan Task 2 lớp kết hợp cửa ứng cứu sự cố có hậu kiểm (**`HOTFIX_FAST_TRACK` SLA 24h**), đo lường thực chất **3 chỉ số độ phủ trên Nút Yêu cầu Lá (`Leaf Requirement`)**, và tự động đánh cờ dây chuyền (**Cascade Invalidation `EC-01`**) khi yêu cầu cha bị đóng.

**Priority:** P0 (Critical — Must-have)

**Traceability:**
- **BRD Objective:** `OBJ-01/OBJ-TRACEABILITY` (*Eradicate "Vibe Coding" via Strict Traceability*, kế thừa [`OBJ-01`](../01-business-context/1-BRD.md) và [`RTM.csv`](../05-traceability/RTM.csv))
- **Parent BRD Business Rule:** `BR-001` (*A User Story or Task cannot transition to "In Progress" unless explicitly linked to a parent Functional / Non-Functional Requirement*)
- **Feature Business Rules & NFR:** `BL-TRC-001.1`, `BL-TRC-001.2`, `BL-TRC-001.3`, `BL-TRC-001.4`, `BL-TRC-001.5`, `NFR-P3-PERF-01`, `NFR-P3-SEC-01`, `NFR-P3-SEC-02`
- **User Stories:** `US-TRC-001`, `US-TRC-002`, `US-TRC-003`
- **Test Cases (`9 TCs`):** `TC-TRC-001.1a`, `TC-TRC-001.2a`, `TC-TRC-001.2b`, `TC-TRC-001.2c`, `TC-TRC-001.3a`, `TC-TRC-001.3b`, `TC-TRC-001.4a`, `TC-TRC-001.4b`, `TC-TRC-001.4c`

**Prerequisites & Liên kết Đặc tả:**
- **Phase 1 Core RBAC, Templates, Privacy/Personal Guards & Subtasks:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-006`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-006_subtask_management.md) · [`FR-PRJ-008`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-008_strict_dod_output.md) · [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) · [`FR-PRJ-015`](../02-phase1-omniproject/omniproject_core/phase_3/FR-PRJ-015_personal_space.md) · [`FR-PRJ-018`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-018_project_lifecycle_templates.md) · [`FR-PRJ-021`](../02-phase1-omniproject/omniproject_core/phase_5/FR-PRJ-021_public_forms_intake.md)
- **Phase 1 OmniChannel & Asset Governance (`TEST_PLAN`):** [`FR-CHN-006`](../02-phase1-omniproject/omnichannel/BRD_OMNICHANNEL_USER_STORIES.md) · [`FR-DOC-001`](../02-phase1-omniproject/asset_governance/01_SRS_ASSET_GOVERNANCE_AND_PLANNING_HANDOVER.md)
- **Phase 3 Companion Specs:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`FR-GOV-001`](./FR-GOV-001_mandatory_handover_gates.md) · [`FR-GOV-002`](./FR-GOV-002_change_control_board_ccb.md) · [`01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md`](./01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md) · [`02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-TRC-001.1** | **Profile-Adaptive Traceability Registry (`OBJ -> BR -> FR/NFR -> US`):** Cho phép BA, Product Owner, Tech Lead, PM và Workspace Admin quản lý cây yêu cầu với 5 loại nút (`OBJ`, `BR`, `FR`, **`NFR`**, `US`) theo chiều sâu thích ứng với `Project.governance_profile`:<br/>- **`ENTERPRISE_SOFTWARE`:** Yêu cầu đủ phân cấp chuẩn (`OBJ -> BR -> FR/NFR -> US`, cho phép `NFR` nối thẳng vào `BR` hoặc `OBJ` cho công việc hạ tầng/bảo mật/tech debt).<br/>- **`AGILE_PRODUCT`, `RND_POC`, `BUSINESS_CAMPAIGN`, `BAU_OPERATIONS`:** Hỗ trợ cây rút gọn 2 tầng (`OBJ -> FR/NFR/US/BR`) để loại bỏ thủ tục rườm rà mà vẫn đảm bảo 100% truy vết chiến lược. Khóa thêm/đóng nút đã vào Baseline nếu chưa có Change Request (`FR-GOV-002`). | `workspace_id`, `project_id`, `node_type` (`OBJ, BR, FR, NFR, US`), `ref_code`, `title`, `parent_node_id`, `is_testable`, `priority`, `version` | Bản ghi `Requirement_Node` cách ly theo `workspace_id`, chống vòng lặp DAG, kiểm soát OCC `version` | `BL-TRC-001.2`, `BL-GOV-002.1` | Must-have |
| **FR-TRC-001.2** | **Two-Tier Anti-Orphan Guard & `HOTFIX_FAST_TRACK` (24h SLA):** Thực thi kiểm soát chống Task mồ côi:<br/>1) **Lớp 1 (`POST /tasks`):** Trên dự án không phải Personal Space, chặn tạo trực tiếp Root Task thông thường nếu `linked_requirements[]` rỗng hoặc trỏ tới nút không `ACTIVE` (`HTTP 400 ORPHAN_TASK_NOT_PERMITTED`). Miễn trừ cho `Personal Space` (`NOT_REQUIRED`), `Subtask` (`INHERITED_FROM_PARENT`), và Ticket ngoại vi tự động từ OmniChannel/Public Form/OPAgent vào cột `TODO` (`UNLINKED_TRIAGE`).<br/>2) **Lớp 2 (`IN_PROGRESS` & `ACTIVE` Sprint Gate):** Chặn cứng `HTTP 409 TRACEABILITY_LINK_REQUIRED` khi kéo Task `UNLINKED_TRIAGE` sang `IN_PROGRESS` hoặc gán vào Sprint `ACTIVE`.<br/>3) **Cửa Khẩn cấp P0 (`is_emergency_hotfix = true`):** Cho phép vào thẳng `IN_PROGRESS` với `traceability_status = HOTFIX_PENDING_LINK` (bắt buộc `incident_summary >= 20` ký tự, bắn cảnh báo cho PM & Tech Lead), nhưng **chặn cứng chuyển sang `DONE`, chặn đóng Sprint và chặn cổng `G4` (`HTTP 409 HOTFIX_RETRO_LINK_REQUIRED`)** cho tới khi gắn hậu kiểm vào `FR`/`NFR` trong SLA 24h. | Payload `POST /api/v1/tasks` (`linked_requirements[]`, `is_emergency_hotfix`, `incident_summary`), `PATCH /api/v1/tasks/{id}/status` | Task có mã chuẩn `<PROJECT_KEY>-<TASK_NUMBER>` và `traceability_status` hợp lệ (hoặc `HTTP 400` / `HTTP 409` chuẩn RFC 7807) | `BL-TRC-001.1`, `BL-TRC-001.5` (`BR-001`) | Must-have |
| **FR-TRC-001.3** | **Project-Key Git Webhook Parser (`<PROJECT_KEY>-<NUMBER>`) & Test Case Linkage:** Cấp mã ngắn duy nhất theo Project cho từng Task (`display_code`, VD: `OMNI-101`). Thu thập tự động Git Commit & Pull/Merge Request từ GitHub/GitLab Webhook (xác thực `HMAC-SHA256` hằng số thời gian) bằng bộ parser nhận diện chính xác `<PROJECT_KEY>-<NUMBER>` trên cả kiến trúc **Monorepo đa dự án** (kèm gắn thủ công từ cổng DoD `FR-PRJ-008`); đồng thời đồng bộ kết quả thực thi Test Case (`PASS`/`FAIL`/`UNEXECUTED`) từ `TEST_PLAN` (`FR-DOC-001`) về từng Nút Yêu cầu Lá. | GitHub/GitLab Webhook + HMAC Header, `Project.project_key`, `Task.display_code`, dữ liệu `parsedSheetSummary` của `TEST_PLAN` | Bản ghi `Task_Git_Commit_Link` idempotent và trạng thái kiểm thử chi tiết trên từng Nút Yêu cầu Lá | `BL-TRC-001.2`, `BL-TRC-001.4` | Must-have (`Git Link`) / Should-have (`Webhook Auto-Parse`) |
| **FR-TRC-001.4** | **6-Level Traceability Tree, 3-Metric Leaf Coverage & Cascade Invalidation (`EC-01`):** Xuất đồ thị JSON phân cấp (`p95 <= 300ms`, bảo vệ `isPrivate` Task) kèm **3 chỉ số độ phủ thực chất trên Nút Yêu cầu Lá (`Leaf_Task_Coverage`, `Test_Design_Coverage`, `Effective_Test_Pass_Coverage`)**. Khi một `BR`/`FR`/`NFR`/`US` bị chuyển sang `CLOSED`/`DEPRECATED`, kích hoạt **Cascade Invalidation (`EC-01`)**: gắn cờ Đỏ `INVALIDATED` cho mọi Root Task chưa `DONE` mất toàn bộ nhánh cha `ACTIVE`, khóa chuyển tiến độ tiếp và bắn WebSocket cảnh báo cho PM xử lý (`RE_LINK` hoặc `CANCEL_TASK`). | `GET /api/v3/projects/{id}/traceability-tree`, sự kiện `PATCH /api/v3/requirements/{node_id}/status` | Đồ thị DAG JSON + 3 chỉ số độ phủ Nút Lá; sự kiện `TRACEABILITY_CASCADE_INVALIDATED` | `BL-TRC-001.2`, `BL-TRC-001.3` (`EC-01`) | Must-have |

---

## 2. Business Rules & Formulas

### 2.1 Công thức Truy vết Nút Lá, Mã Ngắn Monorepo & Cảnh báo Dây chuyền

1. **Định nghĩa Tập Nút Yêu cầu Lá (`Active Leaf Requirements Set` — $\mathcal{L}_{\text{active}}$):**
   Thích ứng tự động cho cả 5 `Governance_Profile` (từ cây 4 tầng Enterprise đến cây 2 tầng Agile/PoC/Marketing):
   $$\mathcal{L}_{\text{active}}(P) = \left\{ R \in \text{Nodes}(P) \;\middle|\; R.\text{node\_type} \neq \text{'OBJ'} \;\land\; \text{IsValidAncestryChain}(R) \;\land\; \left(\nexists C \in \text{Children}(R):\; C.\text{status} = \text{'ACTIVE'}\right) \right\}$$
   - Ví dụ: Nếu `FR-01` có 5 `User Stories` con (`US-01..US-05`), thì $\mathcal{L}_{\text{active}}$ chứa cả **5 nút `US-01..US-05`** (không đếm gộp ở `FR-01` để chống ảo giác độ phủ bề mặt). Nếu `NFR-01` (vá bảo mật CVE) không chia nhỏ `US`, chính `NFR-01` là một phần tử của $\mathcal{L}_{\text{active}}$.

2. **Bộ 3 Công thức Độ phủ Thực chất trên Nút Yêu cầu Lá (`Substantive Leaf Coverage Metrics`):**
   Gọi $\mathcal{L}_{\text{testable}}(P) = \{ R \in \mathcal{L}_{\text{active}}(P) \mid R.\text{is\_testable} = \text{true} \}$ (mặc định `true` cho mọi `FR`/`US`/`NFR` kỹ thuật; có thể đặt `false` ở Profile `BUSINESS_CAMPAIGN`):
   - **Độ phủ Triển khai Công việc (`Leaf_Task_Coverage`):**
     $$\text{Leaf\_Task\_Coverage (\%)} = \begin{cases} 100.0\%, & |\mathcal{L}_{\text{active}}| = 0 \\ \left(\dfrac{\left|\{ R \in \mathcal{L}_{\text{active}} \mid \exists T \in \text{LinkedRootTasks}(R):\; T.\text{meta\_category} \neq \text{'CANCELED'} \}\right|}{|\mathcal{L}_{\text{active}}|}\right) \times 100\%, & |\mathcal{L}_{\text{active}}| > 0 \end{cases}$$
   - **Độ phủ Thiết kế Kiểm thử (`Test_Design_Coverage` — Cổng `G3`):**
     $$\text{Test\_Design\_Coverage (\%)} = \begin{cases} 100.0\%, & |\mathcal{L}_{\text{testable}}| = 0 \\ \left(\dfrac{\left|\{ R \in \mathcal{L}_{\text{testable}} \mid |\text{LinkedTC}(R)| \ge 1 \}\right|}{|\mathcal{L}_{\text{testable}}|}\right) \times 100\%, & |\mathcal{L}_{\text{testable}}| > 0 \end{cases}$$
   - **Độ phủ Kiểm thử Thực chất Đạt Chuẩn (`Effective_Test_Pass_Coverage` — Khóa Cổng Phát hành `G4`):**
     $$\text{Effective\_Test\_Pass\_Coverage (\%)} = \begin{cases} 100.0\%, & |\mathcal{L}_{\text{testable}}| = 0 \\ \left(\dfrac{\left|\{ R \in \mathcal{L}_{\text{testable}} \mid |\text{LinkedTC}(R)| \ge 1 \;\land\; \forall tc \in \text{LinkedTC}(R):\; tc.\text{status} = \text{'PASS'} \}\right|}{|\mathcal{L}_{\text{testable}}|}\right) \times 100\%, & |\mathcal{L}_{\text{testable}}| > 0 \end{cases}$$
   - **Tỷ lệ Thực thi Mồ côi Vĩnh viễn (`Permanent_Orphan_Done_Rate`):**
     $$\text{Permanent\_Orphan\_Done\_Rate (\%)} = \left(\frac{N_{\text{Non-Personal Root Tasks in DONE without VALID\_LINKED}}}{N_{\text{Total Non-Personal Root Tasks in DONE}}}\right) \times 100\% \equiv 0.0\%$$

3. **Biểu thức Định tuyến Git Commit trên Monorepo (`Project-Key Git Parser`):**
   - Mỗi Project không phải Personal Space có `project_key` $\in \texttt{/[A-Z]\{2,10\}/}$ duy nhất trong `workspace_id` (VD: `OMNI`, `CORE`, `BILL`). Mỗi Task khi sinh ra được cấp nguyên tử `task_number` (`1, 2, ...`) qua bộ đếm khóa dòng cấp Project, tạo `display_code = project_key || '-' || task_number` (VD: `OMNI-101`).
   - Khi nhận Push / PR / MR event đã qua `HMAC-SHA256`, bộ parser quét:
     $$\text{TaskKeyPattern} = \texttt{/\textbackslash b([A-Z]\{2,10\})-(\textbackslash d+)\textbackslash b/g}, \qquad \text{ReqPattern} = \texttt{/\textbackslash b(?:US|FR|NFR)-[A-Z0-9-]+\textbackslash b/gi}$$
   - Tra cứu trực tiếp `(workspace_id, project_key, task_number)` $\rightarrow$ xác định chính xác duy nhất `Task` dù 1 Repository Monorepo chứa commit của 10 Project khác nhau trong cùng Workspace!

4. **Thuật toán Cảnh báo Dây chuyền khi Đóng Yêu cầu (`Cascade Invalidation` — `EC-01`):**
   - Duyệt cây con $\text{Descendants}^*(R_0)$ chuyển các nút con sang `DEPRECATED_BY_PARENT`.
   - Mọi Root Task đang mở (`meta_category != DONE`) mất toàn bộ liên kết `ACTIVE` lập tức chuyển sang `traceability_status = INVALIDATED` (Cờ Đỏ, chặn chuyển tiến độ sang `DONE`), bắn WebSocket `TRACEABILITY_CASCADE_INVALIDATED`; giữ nguyên 100% các Task đã `DONE` để bảo toàn `EV` (`FR-FIN-001`) và điểm `KPI` (`FR-KPI-001`).

### 2.2 Bảng Quy tắc Nghiệp vụ (Business Rules)

| BR ID | Rule Name & Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-TRC-001.1** | **Two-Tier Orphan Task Block Rule:** (a) Trên dự án chuẩn (`isPersonal = false`), tạo trực tiếp Root Task thông thường (`is_emergency_hotfix = false`) qua `POST /api/v1/tasks` bắt buộc có `linked_requirements[]` trỏ tới nút lá/nút yêu cầu `ACTIVE` đúng quy định của `governance_profile`; nếu thiếu ném `HTTP 400 ORPHAN_TASK_NOT_PERMITTED`. (b) Miễn trừ lúc tạo cho `Personal Space` (`NOT_REQUIRED`), `Subtask` (`INHERITED_FROM_PARENT`), và Ticket tự động từ OmniChannel/Public Form/OPAgent vào cột `TODO` (`UNLINKED_TRIAGE`). (c) Chặn cứng `HTTP 409 TRACEABILITY_LINK_REQUIRED` khi kéo bất kỳ Task `UNLINKED_TRIAGE` nào sang `IN_PROGRESS`/`IN_REVIEW`/`DONE` hoặc đưa vào Sprint `ACTIVE`. | `FR-TRC-001.2` | `BR-001` |
| **BL-TRC-001.2** | **Profile-Adaptive DAG, Leaf Coverage & `isPrivate` Invariant:** Cây truy vết hỗ trợ nút `NFR` cho công việc kỹ thuật và kiểm tra độ sâu theo `governance_profile` (4 tầng cho `ENTERPRISE_SOFTWARE`, 2+ tầng linh hoạt cho các Profile khác). Mọi chỉ số độ phủ tính trên tập Nút Yêu cầu Lá ($\mathcal{L}_{\text{active}}$). Khi xuất cây truy vết, bắt buộc lọc `workspace_id` và thực thi **Guard 2 (`isPrivate` Fail-Closed)**: ẩn toàn bộ định danh/nội dung Private Task đối với mọi user khác `creatorId`. | `FR-TRC-001.1`, `FR-TRC-001.3`, `FR-TRC-001.4` | `BR-001` |
| **BL-TRC-001.3** | **Cascade Invalidation on Closed Requirement (`EC-01`):** Đóng `BR`/`FR`/`NFR`/`US` tự động đánh cờ Đỏ `traceability_status = INVALIDATED` cho mọi Root Task chưa `DONE` không còn nhánh `ACTIVE` nào khác, khóa chuyển tiến độ cho tới khi PM thực hiện `RE_LINK` hoặc `CANCEL_TASK`; bảo toàn bất biến các Task đã `DONE`. | `FR-TRC-001.4` | `BR-001` |
| **BL-TRC-001.4** | **Monorepo-Safe Git Webhook HMAC & Idempotency:** Xác thực chữ ký `HMAC-SHA256` hằng số thời gian (`timingSafeEqual`, sai trả `HTTP 401`); phân giải mã `<PROJECT_KEY>-<TASK_NUMBER>` duy nhất trong `workspace_id` và xử lý idempotent theo `(workspace_id, provider, repository_name, commit_sha, task_id)`. | `FR-TRC-001.3` | `BR-001` |
| **BL-TRC-001.5** | **Emergency Hotfix Fast-Track & 24h Retro-Link Debt Gate:** Khi `is_emergency_hotfix = true` (kèm `incident_summary >= 20` ký tự, chỉ dành cho `Team Member` nội bộ trở lên, cấm `Guest`), Task được phép vào thẳng `IN_PROGRESS` với `traceability_status = HOTFIX_PENDING_LINK` và hạn `hotfix_link_due_at = created_at + 24h`. Hệ thống **chặn cứng `HTTP 409 HOTFIX_RETRO_LINK_REQUIRED`** nếu cố chuyển Task Hotfix sang `DONE`, cố đóng Sprint chứa Task này, hoặc cố vượt cổng `G4` khi chưa gắn hậu kiểm vào `FR`/`NFR` `ACTIVE`. Quá 24h chưa link sẽ phát cảnh báo Đỏ `HOTFIX_LINK_SLA_BREACHED`. | `FR-TRC-001.2` | `BR-001` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Scenario / Condition | System Behavior & Handling | Expected Output / HTTP Status |
|---|---|---|---|
| **EC-TRC-01 (`EC-01`)** | **Đóng `BR-010` khi đang có Task `T1` (`IN_PROGRESS`), `T2` (`TODO`) và `T3` (`DONE`):** | Chuyển `BR-010 -> CLOSED`; đánh cờ Đỏ `INVALIDATED` và khóa chuyển tiếp tiến độ trên `T1, T2`; bắn WebSocket `TRACEABILITY_CASCADE_INVALIDATED`; giữ nguyên `T3` (`DONE`) bất biến không ảnh hưởng `EV` và `KPI`. | `HTTP 200`, `invalidated_task_count: 2`, `preserved_done_task_count: 1` |
| **EC-TRC-02** | **Ứng cứu sự cố Production lúc 2h sáng (`P0 Hotfix`) khi chưa kịp tạo `FR`/`NFR`:** Kỹ sư trực ca tạo Task `OMNI-405` với `is_emergency_hotfix = true` và `incident_summary = "Sập kết nối Redis Cluster trên Prod"`. | Cho phép `OMNI-405` tạo và vào thẳng `IN_PROGRESS` (`traceability_status = HOTFIX_PENDING_LINK`), nhận commit Git `[OMNI-405]` ngay lập tức, đồng thời gửi cảnh báo cho PM & Tech Lead. Khi vá xong, Dev bấm chuyển `DONE` khi chưa gắn `NFR`/`FR` $\rightarrow$ hệ thống chặn lại yêu cầu gắn link hậu kiểm trước khi đóng `DONE`. | Lúc tạo/vào `IN_PROGRESS`: `HTTP 201`; lúc chuyển `DONE` chưa retro-link: `HTTP 409 HOTFIX_RETRO_LINK_REQUIRED` |
| **EC-TRC-03** | **Tạo Task nâng cấp bảo mật / tối ưu DB (`Tech Debt / CVE Patch`):** Không có `User Story` nghiệp vụ của khách hàng. | Tech Lead/PM tạo nút `node_type = NFR` (VD: `NFR-SEC-01: Nâng cấp OpenSSL vá CVE`) nối vào `OBJ` hoặc `BR`, và Dev gắn Task thẳng vào `NFR-SEC-01` hợp lệ `VALID_LINKED`. | `HTTP 201 Created`, `traceability_status = "VALID_LINKED"` |
| **EC-TRC-04** | **Dự án Marketing (`BUSINESS_CAMPAIGN`) hoặc AI PoC (`RND_POC`):** Team không dùng cấu trúc 4 tầng `OBJ -> BR -> FR -> US`. | Động cơ đọc `project.governance_profile`, cho phép tạo cây 2 tầng (`OBJ-MKT-01 -> BR-DELIVERABLE-01`) và gắn trực tiếp Task `MKT-12` vào `BR-DELIVERABLE-01` mà không ép tạo `FR`/`US` giả. | `HTTP 201 Created`, `Leaf_Task_Coverage` tính chuẩn trên `BR-DELIVERABLE-01` |
| **EC-TRC-05** | **Ảo giác Độ phủ Bề mặt trên `FR` lớn & Test Case bị `FAIL`:** `FR-PAY-01` chia thành `4 US` (`US-1..US-4`), mới tạo Task cho `US-1` (bỏ trống `US-2..4`); hoặc `US-1` có 2 Test Case trong đó 1 Test Case đang `FAIL`. | Tập Nút Lá $\mathcal{L}_{\text{active}}$ gồm 4 nút `US-1..4` $\Rightarrow$ `Leaf_Task_Coverage` báo trung thực **`25.0%`** (chứ không báo ảo `100%`). Do `US-1` còn 1 Test Case `FAIL` $\Rightarrow$ `Test_Design_Coverage` tính cho `US-1` nhưng `Effective_Test_Pass_Coverage` ghi nhận **`0.0%`** cho `US-1` và chặn cổng `G4`. | Số liệu phản ánh trung thực 100% chất lượng thực tế |
| **EC-TRC-06** | **Một Git Monorepo chứa commit `[OMNI-101] [PAY-101]` của 2 Project khác nhau trong cùng Workspace:** | Bộ parser tách được 2 cặp `(OMNI, 101)` và `(PAY, 101)`, tra cứu theo `(workspace_id, project_key, task_number)` và gắn cùng commit hash đó cho đúng cả Task số 101 của dự án `OMNI` lẫn Task số 101 của dự án `PAY`, không bao giờ ghi nhầm dự án. | Liên kết chính xác đa dự án trên Monorepo |
| **EC-TRC-07** | **Personal Space (`isPersonal = true`), Subtasks (`parent_task_id != null`), và Ticket OmniChannel/Public Form:** | Personal Space nhận `NOT_REQUIRED` (và trả `404` cho non-owner theo Guard 3); Subtask nhận `INHERITED_FROM_PARENT`; Ticket ngoại vi nhận `UNLINKED_TRIAGE` ở cột `TODO` nhưng bị chặn `HTTP 409 TRACEABILITY_LINK_REQUIRED` khi kéo sang `IN_PROGRESS` hoặc đưa vào Sprint `ACTIVE`. | Đúng hành vi bảo vệ 2 lớp |
| **EC-TRC-08** | **Xóa/Đóng `FR`/`BR`/`NFR` sau khi Dự án đã Khóa Baseline tại cổng `G1` (`is_baseline_locked = true`):** | Chặn mọi thao tác thêm mới `ACTIVE` hoặc đóng `FR`/`BR`/`NFR` nếu không truyền kèm `approved_cr_id` đã được Hội đồng CCB phê duyệt (`FR-GOV-002`). | `HTTP 403 Forbidden (BASELINE_FROZEN_CCB_REQUIRED)` |
| **EC-TRC-09** | **GitHub/GitLab Webhook sai chữ ký HMAC hoặc gửi lặp; hoặc Cây truy vết chứa `isPrivate = true` Task:** | Sai HMAC trả `HTTP 401`; gửi lặp xử lý `ON CONFLICT DO NOTHING` trả `HTTP 200`; Private Task bị loại bỏ chi tiết khỏi payload Cây truy vết đối với mọi user khác `creatorId` (Guard 2). | `HTTP 401` / `HTTP 200` idempotent / Bảo mật `isPrivate` |

---

## 4. Data Contract & Data Structure

### 4.1 Database Entities & Schema Extensions

#### Mở rộng Thực thể Hiện hữu (`Project` & `Task` từ Phase 1)
| Entity | New Field | Data Type | Required | Constraints & Semantics |
|---|---|---|---|---|
| `Project` | `project_key` | VarChar(10) | Yes *(trừ Personal)* | `[A-Z]{2,10}` (VD: `OMNI`); Unique `(workspace_id, project_key)` |
| `Project` | `governance_profile` | Enum | Yes | `ENTERPRISE_SOFTWARE`, `AGILE_PRODUCT`, `RND_POC`, `BUSINESS_CAMPAIGN`, `BAU_OPERATIONS` (khóa đổi bởi PM sau `G0`) |
| `Project` | `last_task_number` | Integer | Yes | Mặc định `0`; dùng cấp phát nguyên tử `task_number` (`UPDATE ... SET last_task_number = last_task_number + 1 RETURNING`) |
| `Task` | `task_number` | Integer | Yes | Số thứ tự Task trong Project; Unique `(project_id, task_number)` |
| `Task` | `display_code` | VarChar(24) | Yes | `<PROJECT_KEY>-<TASK_NUMBER>` (VD: `OMNI-101`); Indexed `(workspace_id, display_code)` |
| `Task` | `traceability_status` | Enum | Yes | `NOT_REQUIRED`, `INHERITED_FROM_PARENT`, `UNLINKED_TRIAGE`, `HOTFIX_PENDING_LINK`, `VALID_LINKED`, `INVALIDATED` |
| `Task` | `is_emergency_hotfix` | Boolean | Yes | Mặc định `false`; nếu `true` bắt buộc có `incident_summary` & `hotfix_link_due_at` (`+24h`) |

#### Entity 1: `Requirement_Node` (Bảng phân cấp 5 loại nút `OBJ / BR / FR / NFR / US`)
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `node_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key $\rightarrow$ `Workspace` (Multi-tenant isolation) |
| `project_id` | UUID | No | Foreign Key $\rightarrow$ `Project` (`NULL` cho `OBJ`/`BR` cấp Chiến lược toàn Workspace) |
| `node_type` | Enum | Yes | `OBJ`, `BR`, `FR`, **`NFR`**, `US` |
| `ref_code` | VarChar(50) | Yes | Mã định danh nghiệp vụ (VD: `OBJ-01`, `FR-TRC-001`, `NFR-SEC-01`, `US-TRC-001`); Unique `(workspace_id, project_id, ref_code)` |
| `parent_node_id` | UUID | No | Self-FK $\rightarrow$ `Requirement_Node(node_id)` (kiểm tra phi chu trình DAG và chiều sâu theo `governance_profile`) |
| `title` | VarChar(255) | Yes | Tiêu đề yêu cầu |
| `description` | Text | No | Mô tả chi tiết / Gherkin AC |
| `story_points_estimate` | SmallInt | No | Điểm ước lượng cấp yêu cầu (phục vụ trục `%Scope_SP` của CCB cho dự án `AGILE_PRODUCT`) |
| `is_testable` | Boolean | Yes | Mặc định `true` (nếu `false` ở dự án Non-IT thì không đưa vào mẫu số `Test_Coverage`) |
| `priority` | Enum | Yes | `MUST_HAVE`, `SHOULD_HAVE`, `COULD_HAVE`, `WONT_HAVE` |
| `status` | Enum | Yes | `DRAFT`, `ACTIVE`, `DEPRECATED`, `DEPRECATED_BY_PARENT`, `CLOSED` |
| `approved_cr_id` | UUID | No | FK $\rightarrow$ `Change_Request` (bắt buộc khi thêm/đóng nút sau khi khóa Baseline tại `G1`) |
| `version` | Integer | Yes | OCC Version (`>= 1`) |

#### Entity 2: `Task_Requirement_Link` & Entity 3: `Task_Git_Commit_Link`
- **`Task_Requirement_Link`:** `link_id (PK)`, `workspace_id`, `project_id`, `task_id` (Root Task), `requirement_node_id`, `is_retro_hotfix_link (Boolean)`, `link_status` (`ACTIVE_LINK`, `INACTIVE_LINK`), `linked_by`, `linked_at`; Unique `(task_id, requirement_node_id)`.
- **`Task_Git_Commit_Link`:** `git_link_id (PK)`, `workspace_id`, `project_id`, `task_id`, `parsed_display_code` (`VarChar(24)`), `requirement_node_id`, `provider` (`GITHUB`, `GITLAB`, `MANUAL_DOD`), `repository_name`, `branch_name`, `commit_sha`, `commit_message`, `pr_mr_url`, `author_email`, `committed_at`; Unique `(workspace_id, provider, repository_name, commit_sha, task_id)`.

### 4.2 API & Payload Contracts

#### Contract 1: `GET /api/v3/projects/{project_id}/traceability-tree?include_commits=true&include_tests=true`
Response Payload (`HTTP 200 OK`):
```json
{
  "workspace_id": "ws-001",
  "project_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "project_key": "OMNI",
  "governance_profile": "ENTERPRISE_SOFTWARE",
  "summary": {
    "active_leaf_requirement_count": 20,
    "leaf_task_coverage_pct": 100.0,
    "test_design_coverage_pct": 100.0,
    "effective_test_pass_coverage_pct": 95.0,
    "permanent_orphan_done_rate_pct": 0.0,
    "unlinked_triage_count": 2,
    "hotfix_pending_link_count": 1,
    "hotfix_sla_breached_count": 0,
    "invalidated_task_count": 0
  },
  "tree": [
    {
      "node_id": "obj-uuid-01",
      "node_type": "OBJ",
      "ref_code": "OBJ-01",
      "title": "Eradicate Vibe Coding via Strict Traceability",
      "status": "ACTIVE",
      "children": [
        {
          "node_id": "br-uuid-01",
          "node_type": "BR",
          "ref_code": "BR-001",
          "status": "ACTIVE",
          "children": [
            {
              "node_id": "nfr-uuid-01",
              "node_type": "NFR",
              "ref_code": "NFR-SEC-01",
              "title": "Timing-safe HMAC-SHA256 Git Webhook Verification",
              "is_leaf": true,
              "linked_test_cases": [
                { "tc_code": "TC-TRC-001.3b", "last_status": "PASS" }
              ],
              "tasks": [
                {
                  "task_id": "task-uuid-101",
                  "display_code": "OMNI-101",
                  "title": "Implement HMAC-SHA256 verifier for GitHub/GitLab Webhooks",
                  "meta_category": "DONE",
                  "traceability_status": "VALID_LINKED",
                  "git_commits": [
                    {
                      "provider": "GITHUB",
                      "repository_name": "omnimer-org/backend_otm",
                      "commit_sha": "a3f9c2e81b4d7091e2c3a4b5d6e7f8091a2b3c4d",
                      "pr_mr_url": "https://github.com/omnimer-org/backend_otm/pull/142"
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 5. RBAC & Permissions Matrix

| Thao Tác / Quyền Truy Cập (`FR-TRC-001`) | Workspace Admin / PMO | Portfolio Board / CEO | Delivery Director / Sponsor | Project Manager (PM) *(Assigned)* | Tech Lead / QA Lead / BA | Team Member (Dev / QA) | Guest / Client |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Chọn `governance_profile` lúc tạo Project; Đổi Profile sau cổng `G0` | ✅ *(Có Audit Log)* | ❌ | ✅ *(Có Audit Log)* | ❌ (`403` sau `G0`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Tạo / Sửa `OBJ` & `BR` cấp Chiến lược / Portfolio | ✅ | ✅ | ✅ | 🟡 *(Chỉ `BR` nội bộ Project trước `G1`)* | ❌ | ❌ | ❌ (`403`) |
| Tạo / Sửa `FR`, `NFR`, `US` trong Project (khi `is_baseline_locked = false`) | ✅ | ❌ *(Read-only)* | ✅ | ✅ *(Project mình)* | ✅ *(Lead / BA trong Project)* | ❌ | ❌ (`403`) |
| Đóng / Thêm `BR`, `FR`, `NFR` sau khi khóa Baseline (`G1`) | 🟡 *(Bắt buộc kèm `approved_cr_id`)* | 🟡 *(Bắt buộc kèm `approved_cr_id`)* | 🟡 *(Bắt buộc kèm `approved_cr_id`)* | 🟡 *(Bắt buộc kèm `approved_cr_id`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Tạo Root Task có `linked_requirements` hoặc bật `is_emergency_hotfix` | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ *(On-call Dev)* | ❌ (`403`) |
| Gắn Retro-link cho Hotfix, phân loại `UNLINKED_TRIAGE` & xử lý `INVALIDATED` | ✅ | ❌ | ❌ | ✅ *(Project mình)* | ✅ *(Lead / BA)* | ❌ | ❌ (`403`) |
| Xem Cây Truy vết & 3 Chỉ số Độ phủ Nút Lá | ✅ *(Ẩn `isPrivate` người khác)* | ✅ *(Ẩn `isPrivate` người khác)* | ✅ *(Portfolio)* | ✅ *(Project mình)* | ✅ *(Project mình)* | ✅ *(Project mình)* | ❌ (`403`) |

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1 Sequence Diagram: Chặn Orphan 2 Lớp, Cửa Khẩn cấp `HOTFIX_FAST_TRACK` & Cascade Invalidation (`EC-01`)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as "Developer / On-Call Engineer"
    actor PM as "Project Manager / Tech Lead"
    participant API as "Traceability & Task API"
    participant DB as "PostgreSQL (Requirements & Tasks)"
    participant WS as "WebSocket PubSub Gateway"

    Note over Dev,WS: "Luồng 1: Tạo Dev Task thường thiếu link -> Chặn HTTP 400"
    Dev->>API: "POST /api/v1/tasks {project_id, title, linked_requirements: [], is_emergency_hotfix: false}"
    API-->>Dev: "HTTP 400 Bad Request (ORPHAN_TASK_NOT_PERMITTED)"

    Note over Dev,WS: "Luồng 2: Sự cố Production P0 lúc 2h sáng -> HOTFIX_FAST_TRACK (SLA 24h)"
    Dev->>API: "POST /api/v1/tasks {project_id, is_emergency_hotfix: true, incident_summary: 'Redis Prod timeout'}"
    API->>DB: "Cấp mã nguyên tử OMNI-405, lưu traceability_status = HOTFIX_PENDING_LINK (due +24h)"
    API->>WS: "Bắn cảnh báo khẩn HOTFIX_CREATED_AWAITING_LINK cho PM & Tech Lead"
    API-->>Dev: "HTTP 201 Created (Cho phép vào thẳng IN_PROGRESS & nhận Git Commit [OMNI-405])"

    Dev->>API: "PATCH /api/v1/tasks/OMNI-405/status {meta_category: DONE} (khi chưa retro-link)"
    API-->>Dev: "HTTP 409 Conflict (HOTFIX_RETRO_LINK_REQUIRED: Phải gắn FR/NFR trước khi đóng DONE)"
    PM->>API: "PUT /api/v3/tasks/OMNI-405/requirements {linked_requirements: ['nfr-redis-ha-01']}"
    API->>DB: "Cập nhật OMNI-405 -> VALID_LINKED (Mở khóa cho phép chuyển DONE)"

    Note over PM,WS: "Luồng 3: Đóng BR kích hoạt Cascade Invalidation (EC-01)"
    PM->>API: "PATCH /api/v3/requirements/{br_id}/status {status: CLOSED, approved_cr_id}"
    API->>DB: "Đánh cờ INVALIDATED cho các Root Task chưa DONE mất nhánh ACTIVE; giữ nguyên Task đã DONE"
    API->>WS: "Broadcast TRACEABILITY_CASCADE_INVALIDATED"
```

### 6.2 Entity Relationship Diagram (ERD): Mô hình Truy vết Đa Hồ sơ & Mã ngắn Monorepo

```mermaid
erDiagram
    WORKSPACE ||--o{ PROJECT : "isolates_unique_project_key"
    PROJECT ||--o{ REQUIREMENT_NODE : "adapts_to_governance_profile"
    REQUIREMENT_NODE ||--o{ REQUIREMENT_NODE : "parent_to_child_dag"
    REQUIREMENT_NODE ||--o{ TASK_REQUIREMENT_LINK : "traced_by_leaf_or_node"
    PROJECT ||--o{ TASK : "mints_sequential_display_code"
    TASK ||--o{ TASK_REQUIREMENT_LINK : "links_or_retro_links"
    TASK ||--o{ TASK_GIT_COMMIT_LINK : "matched_by_display_code"

    PROJECT {
        uuid id PK
        uuid workspace_id FK
        varchar project_key
        enum governance_profile
        int last_task_number
        boolean is_baseline_locked
    }

    REQUIREMENT_NODE {
        uuid node_id PK
        uuid workspace_id FK
        uuid project_id FK
        enum node_type
        varchar ref_code
        uuid parent_node_id FK
        smallint story_points_estimate
        boolean is_testable
        enum status
        uuid approved_cr_id FK
        int version
    }

    TASK {
        uuid id PK
        uuid project_id FK
        int task_number
        varchar display_code
        enum traceability_status
        boolean is_emergency_hotfix
        timestamptz hotfix_link_due_at
        boolean is_private
    }

    TASK_REQUIREMENT_LINK {
        uuid link_id PK
        uuid task_id FK
        uuid requirement_node_id FK
        boolean is_retro_hotfix_link
        enum link_status
    }

    TASK_GIT_COMMIT_LINK {
        uuid git_link_id PK
        uuid workspace_id FK
        uuid task_id FK
        varchar parsed_display_code
        varchar repository_name
        varchar commit_sha
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### US-TRC-001: Chặn Task Mồ côi 2 Lớp, Hỗ trợ Nút `NFR` & Cửa Khẩn cấp `HOTFIX_FAST_TRACK`
**Là** Project Manager / Tech Lead,
**Tôi muốn** hệ thống chặn mọi Dev Task thông thường không gắn `FR`/`NFR`/`US` hợp lệ theo từng `Governance_Profile`, đồng thời mở cửa ứng cứu tức thì có khóa hậu kiểm 24h cho các sự cố `P0 Hotfix`,
**Để** triệt tiêu 100% nạn "Vibe Coding" trên mọi loại dự án mà không bao giờ làm chậm tốc độ khắc phục sự cố Production hay ép đội kỹ thuật bịa User Story cho việc hạ tầng.

**Acceptance Criteria (Gherkin):**
```gherkin
# Lớp 1: Chặn tạo trực tiếp Orphan Task & Hỗ trợ linh hoạt theo Governance_Profile (TC-TRC-001.2a)
Scenario: Chặn lưu Task không link và thích ứng chiều sâu cây truy vết theo Governance Profile
  Given dự án "OmniMer Core" có governance_profile = "ENTERPRISE_SOFTWARE" (project_key = "OMNI")
  When Developer gửi POST /api/v1/tasks (is_emergency_hotfix = false) với mảng linked_requirements rỗng []
  Then hệ thống từ chối tạo Task với HTTP 400 Bad Request ("ORPHAN_TASK_NOT_PERMITTED")
  Given dự án "Q4 Launch" có governance_profile = "BUSINESS_CAMPAIGN" (cây 2 tầng OBJ -> BR)
  When Marketing Specialist tạo Task gắn thẳng vào nút lá "BR-CAMP-01" (đang ACTIVE)
  Then hệ thống cấp mã "MKT-1" và lưu thành công HTTP 201 với traceability_status = "VALID_LINKED"

# Lớp 2: Personal Space, Subtask và Ticket Triage bị chặn ở In Progress (TC-TRC-001.2b)
Scenario: Miễn trừ Personal Space & Subtask nhưng chặn cứng Ticket Triage khi kéo sang In Progress
  Given Task trong Personal Space (isPersonal = true) nhận "NOT_REQUIRED" và Subtask nhận "INHERITED_FROM_PARENT"
  And Ticket khách hàng từ OmniChannel/Public Form vào cột Backlog nhận traceability_status = "UNLINKED_TRIAGE"
  When Developer kéo Ticket "UNLINKED_TRIAGE" sang cột "In Progress" hoặc gán vào Sprint "ACTIVE"
  Then hệ thống chặn thao tác với HTTP 409 Conflict ("TRACEABILITY_LINK_REQUIRED")

# Nút NFR & Cửa Khẩn cấp P0 Hotfix Fast-Track SLA 24h (TC-TRC-001.2c)
Scenario: Cho phép P0 Hotfix vào thẳng In Progress để cứu hệ thống nhưng chặn đóng Done khi chưa retro-link vào FR/NFR
  Given hệ thống Production gặp sự cố khẩn cấp lúc 2h sáng
  When On-Call Engineer tạo Task với is_emergency_hotfix = true và incident_summary = "Sập kết nối Redis Cluster trên Production"
  Then Task "OMNI-405" được vào thẳng "In Progress" với traceability_status = "HOTFIX_PENDING_LINK" (SLA 24h) và bắn cảnh báo cho PM & Tech Lead
  When Engineer vá xong và cố bấm chuyển "OMNI-405" sang "DONE" (hoặc PM cố đóng Sprint) khi chưa gắn link yêu cầu
  Then hệ thống chặn cứng với HTTP 409 Conflict ("HOTFIX_RETRO_LINK_REQUIRED")
  When Tech Lead gắn retro-link "OMNI-405" vào nút kỹ thuật "NFR-INFRA-02" (đang ACTIVE)
  Then "OMNI-405" chuyển sang "VALID_LINKED" và được phép chuyển sang "DONE" hợp lệ
```

---

### US-TRC-002: Cây Truy vết Đa Cấp, Mã ngắn Monorepo `<PROJECT_KEY>-<NUMBER>` & 3 Chỉ số Độ phủ Nút Lá
**Là** Tech Lead / QA Lead / Portfolio Manager,
**Tôi muốn** hệ thống tự động định tuyến Git Commit qua mã ngắn `<PROJECT_KEY>-<NUMBER>` trên Monorepo và đo chính xác 3 chỉ số độ phủ trên từng **Nút Yêu cầu Lá** (`Leaf_Task_Coverage`, `Test_Design_Coverage`, `Effective_Test_Pass_Coverage`),
**Để** không bị đánh lừa bởi các chỉ số độ phủ bề mặt khi một `FR` lớn mới làm dở dang vài `User Story` hoặc còn Test Case bị `FAIL`.

**Acceptance Criteria (Gherkin):**
```gherkin
# Monorepo Git Webhook bằng PROJECT_KEY-NUMBER & Chặn sai HMAC (TC-TRC-001.1a, TC-TRC-001.3a, TC-TRC-001.3b)
Scenario: Phân giải chính xác mã OMNI-101 và PAY-101 trên cùng một Git Monorepo và từ chối chữ ký HMAC giả
  Given cùng một Workspace có 2 dự án "OMNI" và "PAY" dùng chung Git Monorepo "omnimer-org/platform"
  When GitHub gửi Push Webhook chứa commit message "feat: shared auth guard [OMNI-101] [PAY-101]" kèm X-Hub-Signature-256 hợp lệ
  Then hệ thống liên kết chính xác commit đó vào cả Task số 101 của dự án "OMNI" lẫn Task số 101 của dự án "PAY" (idempotent khi gửi lặp)
  When request Webhook có chữ ký HMAC sai -> hệ thống từ chối ngay với HTTP 401 Unauthorized ("INVALID_WEBHOOK_SIGNATURE")

# 3 Chỉ số Độ phủ Nút Lá Thực chất, SLA <= 300ms & Bảo mật Private Task (TC-TRC-001.4a, TC-TRC-001.4c)
Scenario: Đo trung thực độ phủ Nút Lá khi FR mới làm 1/4 User Story hoặc còn Test Case FAIL và ẩn Private Task
  Given "FR-PAY-01" được tách thành 4 User Stories ACTIVE (US-1..US-4), trong đó chỉ US-1 có Task và 1 Test Case đang "FAIL"
  When User A (PM) gọi GET /api/v3/projects/{id}/traceability-tree
  Then API phản hồi trong p95 <= 300ms với leaf_task_coverage_pct = 25.0% và effective_test_pass_coverage_pct = 0.0% (không báo ảo 100%)
  And mọi chi tiết của Task có isPrivate = true do User B tạo bị ẩn hoàn toàn khỏi kết quả trả về cho User A
```

---

### US-TRC-003: Cảnh báo Dây chuyền & Khắc phục khi Yêu cầu Nghiệp vụ bị Đóng (`EC-01`)
**Là** Project Manager,
**Tôi muốn** hệ thống tự động đánh cờ Đỏ `INVALIDATED` và khóa chuyển tiến độ đối với mọi Task chưa hoàn thành khi `BR`/`FR`/`NFR` cha bị đóng,
**Để** dừng ngay việc code các hạng mục không còn giá trị mà vẫn bảo toàn số liệu lịch sử của các Task đã hoàn thành.

**Acceptance Criteria (Gherkin):**
```gherkin
# Cascade Invalidation EC-01 & Historical Done Preservation (TC-TRC-001.4b)
Scenario: Đóng Business Requirement đánh cờ INVALIDATED cho Task đang mở nhưng giữ nguyên Task đã Done
  Given "BR-010" đang liên kết với Task "OMNI-201" (đang "IN_PROGRESS") và Task "OMNI-202" (đã "DONE")
  When Product Owner / PM đóng "BR-010" sang trạng thái "CLOSED" (kèm approved_cr_id hợp lệ sau G1)
  Then "OMNI-201" chuyển sang traceability_status = "INVALIDATED", bị chặn chuyển sang "DONE" (HTTP 409) và phát WebSocket cảnh báo
  And "OMNI-202" (đã "DONE") giữ nguyên bất biến không làm sai lệch EV hay điểm KPI; khi PM "RE_LINK" OMNI-201 sang US ACTIVE mới thì Task mở khóa trở lại
```
