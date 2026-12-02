# Feature: Capacity Overload & Bus Factor Alert (FR-RES-001)

**Mô tả:** Hệ thống kiểm soát rủi ro và cân bằng tải nguồn lực kết hợp **2 tầng (Two-Tier Capacity Overload)** — kết nối cơ chế **WIP Limit** thời gian thực từ Phase 1 với đánh giá tải **Sprint Velocity** — đồng thời phát hiện điểm nghẽn chuyên môn đơn nhất (**`Bus Factor = 1` Amber Warning**) dựa trên Skill Tag của thành viên `ACTIVE` và lịch nghỉ phép đã duyệt.  
**Priority:** P0 (Must-have — `FR-RES-001.1..001.3`; Should-have — `FR-RES-001.4`)  
**Traceability:**
- **BRD Objectives & Rules:** `OBJ-03/OBJ-RESOURCING` ([`1-BRD.md`](../01-business-context/1-BRD.md)) · `BR-003` (Cảnh báo xung đột nguồn lực & overload)
- **Business Logic:** `BL-RES-001.1`, `BL-RES-001.2`, `BL-RES-001.3`, `BL-RES-001.4`
- **User Stories & Test Cases:** `US-RES-001`, `US-RES-002` · `TC-RES-001.1a`, `TC-RES-001.2a`, `TC-RES-001.2b`, `TC-RES-001.3a`, `TC-RES-001.3b`

**Prerequisites & Phase 1 / Phase 2 Links:**
- **Phase 1 Core & WIP:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) (RBAC, OCC, WebSocket) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) (`workspace_id` Multi-tenant) · [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md) (WIP Limit & `WIP Override` — Tầng 1)
- **Phase 1 Sprint, Capacity & Analytics:** [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) (Sprint lifecycle & `story_points`) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) (`Member_Capacity`, `Member_Leave`, Cross-project context) · [`FR-PRJ-012`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) (Rolling 3-Sprint Velocity)
- **Phase 2 Companions:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`00_DEVELOPMENT_PHASES_ROADMAP.md`](./00_DEVELOPMENT_PHASES_ROADMAP.md) · [`FR-ANA-001`](./FR-ANA-001_leadership_rag_heatmap.md) (`Bus Factor = 1` đóng góp `+15 pts` vào `CRS`) · [`01_SRS_PHASE2_CONTROL_ANALYTICS.md`](./01_SRS_PHASE2_CONTROL_ANALYTICS.md) · [`02_RTM_PHASE2_CONTROL_ANALYTICS.csv`](./02_RTM_PHASE2_CONTROL_ANALYTICS.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-RES-001.1** | **Tier 1 Real-Time Task-Level WIP Limit Check:** Khi giao việc (`assign`) hoặc kéo thả Root Task vào cột thực thi (`IN_PROGRESS` / `IN_REVIEW`), kiểm tra đồng thời `Workflow_Status.wip_limit` của cột (Phase 1 `FR-PRJ-002`) và ngưỡng số lượng Root Task đang thực thi song song của nhân sự để cảnh báo hoặc chặn tức thì (`HTTP 403` nếu không có quyền `WIP Override`). | `task_id`, `target_status_id`, `assignee_id`, `workspace_id` | Kết quả kiểm tra Tier 1 (`PASS`, `WIP_BLOCKED`, hoặc `WIP_OVERRIDE_WARNING`) + WebSocket notification | `BL-RES-001.1` | Must-have |
| **FR-RES-001.2** | **Tier 2 Sprint Capacity Overload Alert (`> 1.1x` Rolling 3-Sprint Velocity):** Tính tổng Story Points các Root Task active trong Sprint của nhân sự và so sánh với ngưỡng `Velocity_Trung_Bình_3_Sprint_Gần_Nhất * 1.1`. Khi `Workload > Velocity_TB_3_Sprint * 1.1`, kích hoạt **Báo đỏ (Red Alert)** và ghi nhận cảnh báo quá tải. Hỗ trợ fallback cho nhân sự/dự án có 0, 1 hoặc 2 Sprint `CLOSED`. | `assignee_id`, `sprint_id`, `task.story_points` (chỉ Root Tasks `parent_task_id IS NULL`), lịch sử `CLOSED` Sprints / `Member_Capacity` | Trạng thái `SAFE` hoặc `RED_ALERT` (`OVERLOAD_TIER2`) kèm tỷ lệ `%` và danh sách gợi ý nhân sự thay thế | `BL-RES-001.1`, `BL-RES-001.3` | Must-have |
| **FR-RES-001.3** | **Skill Tag & `Bus Factor = 1` Amber Risk Detection:** Đối chiếu danh sách `Skill_Tag` yêu cầu của Task với tập thành viên `ACTIVE` thuộc Project sở hữu Skill Tag đó. Nếu một Task yêu cầu Skill Tag (VD: `"DevOps"`) mà Project chỉ có đúng **1** thành viên `ACTIVE` sở hữu Skill đó, hệ thống đánh dấu rủi ro **`Bus Factor = 1` (Cảnh báo màu Vàng / Amber Warning)** và đẩy tín hiệu sang `FR-ANA-001` (`CRS +15 pts`). | `task_id`, `required_skill_tags[]`, `project_id`, danh sách `Member_Skill` của thành viên `ACTIVE` | Cờ cảnh báo `BUS_FACTOR_1` (Amber) hoặc `SKILL_GAP` (nếu có `0` thành viên `ACTIVE`) | `BL-RES-001.2` | Must-have |
| **FR-RES-001.4** | **Project Resource Risk Feed & Bus Factor Resolution:** Tổng hợp bảng tin rủi ro nguồn lực (`Resource_Risk_Alert`) theo Project và Cross-project cho `Resource Manager` / `PM`, cho phép lọc theo mức độ (`RED`, `AMBER`), xem gợi ý đào tạo chéo (Cross-training) / phân bổ lại Task, xác nhận (`ACKNOWLEDGE`) hoặc đánh dấu xử lý (`RESOLVED`) với OCC `version`. | `workspace_id`, `project_id` (optional), bộ lọc `severity`, `alert_type` | Danh sách `Resource_Risk_Alert`, trạng thái xử lý (`OPEN`, `ACKNOWLEDGED`, `RESOLVED`) | `BL-RES-001.4` | Should-have |

---

## 2. Business Rules & Formulas

### 2.1. Thuật toán Capacity Overload Kết hợp 2 Tầng (Two-Tier Capacity Overload)

1. **Tầng 1 (Real-time / Task-level — WIP Limit từ Phase 1 `FR-PRJ-002`):**
   - Kiểm tra hai giới hạn thời gian thực mỗi khi người dùng kéo Task sang cột mới hoặc đổi `assignee_id`:
     - **Column WIP Limit (`FR-PRJ-002`):** Số lượng Task trong cột đích so với `Workflow_Status.wip_limit`. Nếu vượt ngưỡng: chặn thao tác với `HTTP 403` cho `Team Member` (`BL-PRJ-002.1`), hoặc yêu cầu xác nhận **WIP Override** cho `PM` / `Workspace Admin` (`BL-PRJ-002.2`, đồng thời tính là sự kiện `C_wip` trong `FR-KPI-001`).
     - **Assignee Concurrent WIP Limit:** Số lượng Root Task (`parent_task_id IS NULL`) của `assignee_id` đang ở Meta-Status `IN_PROGRESS` hoặc `IN_REVIEW` (xuyên suốt Project/Workspace) so với ngưỡng `max_concurrent_wip_tasks` (mặc định cấu hình trong `Resource_Capacity_Profile`, VD: `3` tasks). Nếu vượt ngưỡng, hiển thị cảnh báo tức thì trên UI gán việc.
2. **Tầng 2 (Sprint / Resource-level — Story Points vs. Rolling 3-Sprint Velocity):**
   - **Công thức tính `Workload` (chỉ tính Root Tasks):**
     $$\text{Workload} = \sum (\text{Story points of active Root Tasks in Sprint})$$
     *(Trong đó `active Root Tasks in Sprint` là các Task thỏa mãn `parent_task_id IS NULL`, thuộc `sprint_id` hiện hành, có Meta-Status khác `CANCELED`, bao gồm cả Task mới dự kiến assign nếu đang chạy pre-assignment check).*
   - **Ngưỡng kích hoạt Báo đỏ (Red Alert):**
     $$\text{Nếu } \text{Workload} > \text{Velocity\_Trung\_Bình\_3\_Sprint\_Gần\_Nhất} \times 1.1 \longrightarrow \textbf{Báo đỏ (Red Alert)}$$
     *(Tức vượt quá `110%` năng lực Velocity trung bình 3 Sprint gần nhất; nếu $\text{Workload} \le \text{Velocity\_TB\_3\_Sprint} \times 1.1$ thì không kích hoạt Red Alert Tầng 2).*
   - **Quy tắc dẫn xuất `Velocity_Trung_Bình_3_Sprint_Gần_Nhất` theo từng nhân sự:**
     - Dẫn xuất từ Phase 1 [`FR-PRJ-009`](../02-phase1-omniproject/omniproject_core/phase_4/FR-PRJ-009_scrum_sprint_management.md) và [`FR-PRJ-012.2`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-012_reporting_analytics.md) bằng trung bình cộng `story_points` của các **Root Tasks (`parent_task_id IS NULL`)** do nhân sự đó phụ trách đã ở trạng thái `DONE` tại thời điểm đóng Sprint, lấy tối đa **3 Sprint `CLOSED` gần nhất** mà nhân sự có tham gia (`assignee_id` có ít nhất 1 task trong Sprint).
     - Nếu nhân sự mới có **1 hoặc 2 Sprint `CLOSED`**: tính trung bình cộng trên đúng `1` hoặc `2` Sprint hiện có.
     - Nếu nhân sự hoặc dự án có **0 Sprint `CLOSED`**: sử dụng `default_sprint_velocity_sp` cấu hình từ baseline năng lực (`Member_Capacity` / `Resource_Capacity_Profile`, đánh dấu cờ `BASELINE_ESTIMATED`), tuyệt đối **không** chia hoặc so sánh với `0`.

### 2.2. Thuật toán Phát hiện Rủi ro `Bus Factor = 1`

- Mỗi Task có thể gắn danh sách `Skill_Tag` yêu cầu (VD: `"DevOps"`, `"Payment-Gateway"`, `"Security-Audit"`).
- Với mỗi `skill_tag_id` yêu cầu bởi các Task chưa `DONE`/`CANCELED` trong Project:
  $$N_{\text{qualified}}(P, S) = \left|\{\, u \in \text{Project\_Members}(P) \mid u.\text{status} = \text{ACTIVE} \;\land\; S \in u.\text{skills} \,\}\right|$$
- **Quy tắc phân loại:**
  - Nếu $N_{\text{qualified}}(P, S) = 1$: Đánh dấu rủi ro **`Bus Factor = 1`** (**Cảnh báo màu Vàng / Amber Warning**), ghi nhận `Resource_Risk_Alert` với `severity = AMBER`, đồng thời kích hoạt cờ `bus_factor_1_active = true` để `FR-ANA-001` cộng `+15 pts` vào `CRS`.
  - Nếu $N_{\text{qualified}}(P, S) = 0$: Đánh dấu **`SKILL_GAP`** (cảnh báo thiếu nhân sự có kỹ năng yêu cầu trong Project để `PM`/`Resource Manager` bổ sung nhân sự).
  - Nếu $N_{\text{qualified}}(P, S) \ge 2$: An toàn về dự phòng kỹ năng (không phát sinh cảnh báo `Bus Factor = 1`).

### 2.3. Bảng Quy tắc Nghiệp vụ (Business Rules Table)

| BR ID | Rule Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-RES-001.1** | **Two-Tier Capacity Overload Guard:** Hệ thống bắt buộc đánh giá song song Tầng 1 (WIP Limit thời gian thực từ Phase 1 `FR-PRJ-002`) và Tầng 2 (`Workload > Velocity_TB_3_Sprint * 1.1` ở cấp Sprint). Mọi vi phạm Tầng 2 kích hoạt **Red Alert** tức thì trên giao diện gán việc và Resource Risk Feed, đồng thời đối chiếu thêm lịch nghỉ `Member_Leave` đã `APPROVED` từ `FR-PRJ-011`. | `FR-RES-001.1`, `FR-RES-001.2` | `BR-003` |
| **BL-RES-001.2** | **Bus Factor = 1 Amber Alert & Active Member Scope:** Chỉ đếm các thành viên có trạng thái `ACTIVE` trong Project hiện tại (`Project_Member.status = ACTIVE`). Nếu một Task yêu cầu Skill Tag (VD: `"DevOps"`) mà toàn Project chỉ có đúng `1` thành viên `ACTIVE` sở hữu Skill Tag đó, hệ thống bắt buộc phát cảnh báo màu Vàng **`Bus Factor = 1`**. Thành viên đang `INACTIVE` / `OFFBOARDED` không được tính là người dự phòng. | `FR-RES-001.3` | `BR-003` |
| **BL-RES-001.3** | **Root-Task-Only & Insufficient Closed Sprint Fallback:** Mọi phép tổng `Workload` và tính `Velocity_TB_3_Sprint` chỉ tính trên **Root Tasks (`parent_task_id IS NULL`)** để tránh cộng trùng Subtasks theo chuẩn Phase 1. Với nhân sự có `1–2` Sprint `CLOSED`, chia trung bình trên số Sprint hiện có; với `0` Sprint `CLOSED`, dùng `default_sprint_velocity_sp` (gắn cờ `BASELINE_ESTIMATED`), cấm chia cho `0`. | `FR-RES-001.2` | `BR-003` |
| **BL-RES-001.4** | **Alert Lifecycle, Idempotency & Auditability:** Mỗi cặp rủi ro đang hiệu lực `(project_id, alert_type, target_entity_id)` chỉ duy trì **1 cảnh báo đang mở (`OPEN` / `ACKNOWLEDGED`)** để tránh spam trùng lặp. Khi PM/Resource Manager phân bổ lại Task hoặc thêm thành viên thứ 2 có Skill Tag đó, hệ thống tự động đóng cảnh báo về `RESOLVED` (hoặc cập nhật qua OCC `version`). | `FR-RES-001.4` | `BR-003` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Tình huống Biên / Ngoại lệ | Điều kiện Kích hoạt | Hành vi Hệ thống & Mã lỗi Chuẩn |
|---|---|---|---|
| **EC-RES-01** | **Giá trị biên chính xác Tầng 2 (`110%` vs `> 110%`)** | `Velocity_TB_3_Sprint = 20 SP` (Ngưỡng `1.1x = 22.0 SP`): Workload đạt `22 SP` so với `23 SP` | Tại `Workload = 22 SP` (`110.0%`), điều kiện `> 22.0` là **false** $\Rightarrow$ **KHÔNG** kích hoạt Red Alert (`SAFE / NEAR_LIMIT`). Tại `Workload = 23 SP` (`115.0% > 22.0 SP`), kích hoạt ngay **Red Alert**. |
| **EC-RES-02** | **Nhân sự có `0`, `1`, hoặc `2` Sprint `CLOSED`** | Nhân sự mới gia nhập hoặc dự án mới chưa đủ 3 Sprint `CLOSED` | Với `1` hoặc `2` Sprint `CLOSED`: lấy trung bình cộng `1` hoặc `2` Sprint tương ứng. Với `0` Sprint `CLOSED`: đọc `default_sprint_velocity_sp` từ `Resource_Capacity_Profile` / `Member_Capacity` (VD: `15 SP`), gắn nhãn `BASELINE_ESTIMATED` trên UI cảnh báo. |
| **EC-RES-03** | **Task cha có nhiều Subtasks (`parent_task_id IS NOT NULL`)** | Root Task `5 SP` chứa 3 Subtasks (`2 SP + 2 SP + 1 SP`) cùng giao cho 1 người | Chỉ cộng `5 SP` của **Root Task** (`parent_task_id IS NULL`) vào `Workload`; bỏ qua `story_points` của Subtasks để tránh đếm trùng (`10 SP`). |
| **EC-RES-04** | **Task không gắn `story_points` (`NULL`)** | Kéo hoặc gán Task chưa ước tính `story_points` vào Sprint | Coi đóng góp Tầng 2 của Task đó là `0 SP` kèm thông báo nhắc nhở `[UNESTIMATED_SP]` (vẫn kiểm tra bình thường Tầng 1 WIP Limit và `Bus Factor = 1`). Không làm sai lệch công thức chia/so sánh Velocity. |
| **EC-RES-05** | **Dự án chạy Kanban thuần (Tắt Scrum Mode theo `FR-PRJ-009`)** | `project.scrum_enabled = false` hoặc Task không thuộc Sprint | Tầng 1 (WIP Limit thời gian thực) và kiểm tra `Bus Factor = 1` vẫn hoạt động đầy đủ 100%; Tầng 2 Sprint Overload trả trạng thái `TIER2_NOT_APPLICABLE`. |
| **EC-RES-06** | **Không có thành viên `ACTIVE` nào có Skill Tag (`0` người)** | `N_qualified(P, S) = 0` (hoặc người duy nhất vừa bị chuyển sang `INACTIVE`) | Hệ thống phát cảnh báo mức cao **`SKILL_GAP`** (khác với `Bus Factor = 1` Amber Warning khi `= 1` người), yêu cầu PM điều chỉnh nhân sự vào Project. |
| **EC-RES-07** | **Nhân sự có ngày nghỉ `Member_Leave` (`FR-PRJ-011`)** | Nhân sự có `Member_Leave` đã `APPROVED` trùng ngày thực hiện hoặc deadline Task | Kết hợp cảnh báo xung đột lịch nghỉ từ Phase 1 `FR-PRJ-011` (`LEAVE_CONFLICT_WARNING`) song song với kết quả Tier 1 WIP và Tier 2 Overload để PM cân nhắc dời lịch hoặc đổi người. |
| **EC-RES-08** | **Gán Task ở Tầng 1 bị chặn WIP Limit (`HTTP 403`)** | `Team Member` tự kéo Task vào cột đạt `wip_limit` | Từ chối thao tác ở Tầng 1 (`HTTP 403 WIP_LIMIT_EXCEEDED`), rollback UI về cột cũ; không kích hoạt ghi nhận vi phạm WIP cho `C_wip`. |

---

## 4. Data Contract & Data Structure

### 4.1. Entities & Database Schema

> Tuân thủ cô lập đa thuê bao (`workspace_id`) theo [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) và tái sử dụng `Member_Capacity`, `Member_Leave` từ [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md), `Workflow_Status` từ [`FR-PRJ-002`](../02-phase1-omniproject/omniproject_core/phase_2/FR-PRJ-002_dynamic_workflows_wip.md).

#### Entity 1: `Skill_Tag`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `skill_tag_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `name` | String(64) | Yes | Tên chuẩn hóa (VD: `"DevOps"`, `"PostgreSQL"`), Unique case-insensitive theo `workspace_id` |
| `category` | String(64) | No | Nhóm kỹ năng (`INFRA`, `BACKEND`, `FRONTEND`, `QA`, `SECURITY`) |
| `is_active` | Boolean | Yes | Default `true` |

#### Entity 2: `Member_Skill`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `member_skill_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `user_id` | UUID | Yes | Foreign Key -> `User.user_id` |
| `skill_tag_id` | UUID | Yes | Foreign Key -> `Skill_Tag.skill_tag_id`; Unique `(workspace_id, user_id, skill_tag_id)` |
| `proficiency_level` | Enum | Yes | `JUNIOR`, `MIDDLE`, `SENIOR`, `EXPERT` |
| `verified_by` | UUID | No | Foreign Key -> `User.user_id` (`PM` / `Resource Manager`) |

#### Entity 3: `Task_Required_Skill`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `task_skill_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `task_id` | UUID | Yes | Foreign Key -> `Task.task_id` |
| `skill_tag_id` | UUID | Yes | Foreign Key -> `Skill_Tag.skill_tag_id`; Unique `(task_id, skill_tag_id)` |

#### Entity 4: `Resource_Capacity_Profile` *(Mở rộng ngữ cảnh Sprint từ `Member_Capacity` Phase 1)*
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `profile_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `user_id` | UUID | Yes | Foreign Key -> `User.user_id`; Unique `(workspace_id, user_id)` |
| `default_sprint_velocity_sp` | Decimal(6,2) | Yes | `> 0`; fallback khi có `0` Sprint `CLOSED` |
| `rolling_3_sprint_velocity_sp` | Decimal(6,2) | No | Giá trị dẫn xuất từ `FR-PRJ-009` + `FR-PRJ-012.2` (`NULL` nếu chưa có Sprint `CLOSED`) |
| `closed_sprints_sampled` | Integer | Yes | `0..3` |
| `max_concurrent_wip_tasks` | Integer | Yes | `>= 1` (ngưỡng Tầng 1 cá nhân mặc định `3`) |
| `updated_at` | Timestamp | Yes | Thời điểm tính lại gần nhất |
| `version` | Integer | Yes | OCC Version |

#### Entity 5: `Resource_Risk_Alert`
| Field | Data Type | Required | Constraints |
|---|---|---|---|
| `alert_id` | UUID | Yes | Primary Key |
| `workspace_id` | UUID | Yes | Foreign Key -> `Workspace.workspace_id` |
| `project_id` | UUID | Yes | Foreign Key -> `Project.project_id` |
| `sprint_id` | UUID | No | Foreign Key -> `Sprint.sprint_id` (với cảnh báo Tầng 2) |
| `target_user_id` | UUID | No | Foreign Key -> `User.user_id` (người bị Overload hoặc người giữ kỹ năng độc tôn) |
| `skill_tag_id` | UUID | No | Foreign Key -> `Skill_Tag.skill_tag_id` (với `BUS_FACTOR_1` / `SKILL_GAP`) |
| `alert_type` | Enum | Yes | `WIP_TIER1_BREACH`, `OVERLOAD_TIER2`, `BUS_FACTOR_1`, `SKILL_GAP`, `LEAVE_CONFLICT` |
| `severity` | Enum | Yes | `RED`, `AMBER` |
| `metric_snapshot` | JSONB | Yes | VD: `{"workload_sp": 24, "velocity_avg_3": 20, "threshold_sp": 22, "utilization_pct": 120.0}` |
| `status` | Enum | Yes | `OPEN`, `ACKNOWLEDGED`, `RESOLVED` |
| `acknowledged_by` | UUID | No | Foreign Key -> `User.user_id` |
| `created_at` | Timestamp | Yes | Thời điểm phát sinh |
| `resolved_at` | Timestamp | No | Thời điểm xử lý xong |
| `version` | Integer | Yes | OCC Version |

### 4.2. JSON Payload Contracts

#### A. Pre-Assignment Capacity & Bus Factor Evaluation Response (`POST /api/v2/workspaces/{workspace_id}/resources/evaluate-assignment`)
```json
{
  "task_id": "task-uuid-501",
  "assignee_id": "user-uuid-dev-a",
  "tier1_wip": {
    "column_wip_limit": 3,
    "column_current_count": 2,
    "assignee_concurrent_wip": 2,
    "assignee_max_wip": 3,
    "status": "PASS"
  },
  "tier2_sprint_capacity": {
    "sprint_id": "sprint-uuid-04",
    "current_workload_sp": 19.0,
    "task_sp": 5.0,
    "projected_workload_sp": 24.0,
    "velocity_avg_3_sprints_sp": 20.0,
    "velocity_source": "ROLLING_3_SPRINTS",
    "overload_threshold_sp": 22.0,
    "utilization_pct": 120.0,
    "severity": "RED",
    "message": "Cảnh báo Overload: Workload 24 SP vượt ngưỡng 110% Velocity TB 3 Sprint (22 SP)"
  },
  "bus_factor": {
    "required_skills": ["DevOps"],
    "active_qualified_members_in_project": 1,
    "bus_factor_value": 1,
    "severity": "AMBER",
    "message": "Bus Factor = 1: Dự án chỉ có 1 thành viên ACTIVE sở hữu kỹ năng DevOps"
  },
  "leave_conflict": {
    "has_approved_leave": false
  },
  "suggested_alternatives": [
    {
      "user_id": "user-uuid-dev-b",
      "projected_utilization_pct": 75.0,
      "matching_skills": []
    }
  ]
}
```

#### B. WebSocket Real-time Resource Risk Event (Kế thừa Message Frame `FR-PRJ-000`)
```json
{
  "event_type": "RESOURCE_RISK_ALERT_TRIGGERED",
  "room_id": "project-uuid-01",
  "actor_id": "user-uuid-rm",
  "payload": {
    "alert_id": "alert-uuid-901",
    "alert_type": "OVERLOAD_TIER2",
    "severity": "RED",
    "target_user_id": "user-uuid-dev-a",
    "projected_workload_sp": 24.0,
    "overload_threshold_sp": 22.0
  },
  "timestamp": "2026-09-20T09:15:00Z",
  "sequence_id": 2048
}
```

---

## 5. RBAC & Permissions Matrix

Áp dụng mô hình RBAC của [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) mở rộng cho vai trò quản trị nguồn lực Phase 2:

| Hành động / Endpoint | `Workspace Admin` | `Portfolio Manager / CEO` | `HR Manager` | `HR Specialist` | `Resource Manager` | `Project Manager (PM)` | `Team Member` | `Guest / Client` |
|---|---|---|---|---|---|---|---|---|
| Cấu hình danh mục `Skill_Tag`, `default_sprint_velocity_sp`, ngưỡng Tầng 1 cá nhân | ✅ | ❌ | ❌ | ❌ | ✅ | 🟡 *(Gán Skill Tag cho thành viên Project mình)* | ❌ | ❌ |
| Xem Cross-Project Workload & `Bus Factor = 1` toàn Workspace (`FR-RES-001.4`) | ✅ | ✅ *(Read-only)* | ❌ | ❌ | ✅ | 🟡 *(Chỉ Project mình quản lý)* | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |
| Nhận cảnh báo Tầng 1 WIP & Tầng 2 Overload khi Assign Task (`FR-RES-001.1`, `FR-RES-001.2`) | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ *(Trong Project phụ trách)* | 🟡 *(Chỉ thấy cảnh báo WIP trên Task của bản thân)* | ❌ (`HTTP 403`) |
| Thực hiện **WIP Override** vượt Tầng 1 (`FR-PRJ-002.4`) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ *(Trong Project phụ trách)* | ❌ **CẤM (`HTTP 403`)** | ❌ (`HTTP 403`) |
| Xác nhận giao việc bất chấp Red Alert Tầng 2 (`Acknowledge Overload`) | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ *(Ghi Audit Log)* | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |
| Cập nhật trạng thái `Resource_Risk_Alert` (`ACKNOWLEDGE` / `RESOLVED`) | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ *(Trong Project phụ trách)* | ❌ (`HTTP 403`) | ❌ (`HTTP 403`) |

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1. Biểu đồ Trình tự: Kiểm tra Overload 2 Tầng & `Bus Factor = 1` khi Giao Task

```mermaid
sequenceDiagram
    autonumber
    actor RM as Resource Manager / PM
    participant Client as Web Client
    participant API as Resource Control API
    participant DB as Core & Capacity DB
    participant WS as WebSocket PubSub

    RM->>Client: Kéo / Assign Root Task (5 SP, Skill "DevOps") cho Developer A
    Client->>API: POST /api/v2/workspaces/{workspace_id}/resources/evaluate-assignment (task_id, assignee_id: DevA)
    API->>DB: Kiểm tra Tier 1 (Column WIP Limit & Active WIP của DevA)
    API->>DB: Truy vấn Workload Root Tasks trong Sprint của DevA (= 19 SP)
    API->>DB: Lấy Velocity_TB_3_Sprint của DevA (= 20 SP -> Threshold = 22 SP)
    API->>DB: Đếm thành viên ACTIVE có Skill "DevOps" trong Project (= 1)
    API->>DB: Kiểm tra Member_Leave đã APPROVED của DevA

    alt Vi phạm Tier 1 WIP và User không có quyền WIP Override
        API-->>Client: HTTP 403 Forbidden (WIP_LIMIT_EXCEEDED)
        Client->>Client: Rollback thẻ Task về vị trí cũ
        Client-->>RM: Toast lỗi "Vượt giới hạn WIP Limit Tầng 1"
    else Tier 2 Overload (24 SP > 22 SP) hoặc Bus Factor = 1
        API->>DB: Upsert Resource_Risk_Alert (RED: OVERLOAD_TIER2, AMBER: BUS_FACTOR_1)
        API-->>Client: HTTP 200 (Kèm Red Alert 24 SP > 22 SP & Amber Bus Factor = 1 + gợi ý Reassign)
        API->>WS: Publish RESOURCE_RISK_ALERT_TRIGGERED tới Leadership / Risk Feed
        Client-->>RM: Hiển thị Cảnh báo Đỏ Overload (120%) và Cảnh báo Vàng Bus Factor = 1

        alt RM chọn Reassign cho nhân sự khác đủ capacity
            RM->>Client: Chọn Developer B (75% capacity)
            Client->>API: PATCH /tasks/{id} (assignee_id: DevB)
            API->>DB: Lưu assignment mới & cập nhật trạng thái Alert
            API-->>Client: HTTP 200 OK
        else RM xác nhận Acknowledge Overload và tiếp tục giao cho DevA
            RM->>Client: Bấm "Xác nhận giao & Ghi nhận rủi ro"
            Client->>API: PATCH /tasks/{id} (assignee_id: DevA, acknowledge_risk: true)
            API->>DB: Lưu assignment + ghi nhận Alert ACKNOWLEDGED vào Audit Log
            API-->>Client: HTTP 200 OK
        end
    else An toàn (Tier 1 PASS, Workload <= 22 SP, Bus Factor >= 2)
        API->>DB: Lưu assignment mới
        API-->>Client: HTTP 200 OK (SAFE)
        Client-->>RM: Cập nhật Assignee thành công
    end
```

### 6.2. Lưu đồ Đánh giá Nguồn lực 2 Tầng & Bus Factor (Flowchart)

```mermaid
flowchart TD
    A["Bắt đầu: Assign hoặc Di chuyển Task"] --> B{"Kiểm tra Tier 1: WIP Limit?"}
    B -- "Vượt WIP & Không quyền Override" --> C["Chặn HTTP 403 WIP_LIMIT_EXCEEDED"]
    B -- "Đạt hoặc PM WIP Override" --> D{"Task có parent_task_id IS NULL?"}
    D -- "Không (Subtask)" --> E["Bỏ qua cộng SP Tier 2; giữ check Skill"]
    D -- "Có (Root Task)" --> F{"Dự án có Sprint ACTIVE?"}
    F -- "Không (Kanban thuần)" --> G["Tier 2 = N/A"]
    F -- "Có" --> H["Tính Workload = Tổng SP Root Tasks active"]
    H --> I{"Có >= 1 Sprint CLOSED?"}
    I -- "Có (1..3 Sprint)" --> J["Velocity_TB = TB cộng SP Done tối đa 3 Sprint gần nhất"]
    I -- "0 Sprint CLOSED" --> K["Dùng default_sprint_velocity_sp (BASELINE_ESTIMATED)"]
    J --> L{"Workload > Velocity_TB * 1.1?"}
    K --> L
    L -- "Có (> 110%)" --> M["Phát Cảnh báo Đỏ (OVERLOAD_TIER2)"]
    L -- "Không (<= 110%)" --> N["Tier 2 An toàn (SAFE)"]
    E --> O{"Kiểm tra Skill Tag yêu cầu trên Project"}
    G --> O
    M --> O
    N --> O
    O -- "Số member ACTIVE có Skill == 1" --> P["Phát Cảnh báo Vàng (Bus Factor = 1 -> CRS +15 pts)"]
    O -- "Số member ACTIVE có Skill == 0" --> Q["Phát Cảnh báo SKILL_GAP"]
    O -- "Số member ACTIVE có Skill >= 2" --> R["Bus Factor An toàn"]
```

### 6.3. Mô hình Dữ liệu Quan hệ (Entity Relationship Diagram)

```mermaid
erDiagram
    SKILL_TAG ||--o{ MEMBER_SKILL : "assigned_to_member"
    SKILL_TAG ||--o{ TASK_REQUIRED_SKILL : "required_by_task"
    SKILL_TAG ||--o{ RESOURCE_RISK_ALERT : "triggers_bus_factor"
    RESOURCE_CAPACITY_PROFILE ||--o{ RESOURCE_RISK_ALERT : "monitored_for_overload"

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
        jsonb metric_snapshot
        enum status
        int version
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### `US-RES-001`: Cảnh báo Quá tải 2 Tầng & Bus Factor = 1 (`FR-RES-001.1`, `FR-RES-001.2`, `FR-RES-001.3`)
**Là** Resource Manager,  
**Tôi muốn** hệ thống cảnh báo tức thì khi một nhân sự bị giao việc vượt giới hạn WIP Tầng 1, vượt ngưỡng Overload Tầng 2 (`> 110%` Velocity TB 3 Sprint), hoặc là điểm nghẽn kỹ năng duy nhất (`Bus Factor = 1`),  
**Để** kịp thời điều phối san sẻ nguồn lực, tránh cháy tiến độ và giảm rủi ro phụ thuộc cá nhân.

**Acceptance Criteria (Gherkin — Ref: `TC-RES-001.1a`, `TC-RES-001.2a`, `TC-RES-001.2b`, `TC-RES-001.3a`):**

```gherkin
Scenario: TC-RES-001.1a — Kiểm tra Tầng 1 (WIP Limit thời gian thực từ Phase 1 FR-PRJ-002)
  Given cột "In Progress" có Workflow_Status.wip_limit = 3 và đang có sẵn 3 Root Tasks
  When Team Member không có quyền Override kéo thêm Root Task thứ 4 vào cột "In Progress"
  Then hệ thống chặn thao tác ở Tầng 1 với HTTP 403 (WIP_LIMIT_EXCEEDED) và đẩy thẻ Task về cột cũ
  When Project Manager thực hiện kéo Task thứ 4 kèm xác nhận "WIP Override"
  Then Task được chuyển vào cột thành công kèm cảnh báo đỏ Tầng 1 lưu trên bảng và ghi nhận sự kiện WIP Override

Scenario: TC-RES-001.2a & TC-RES-001.3a — Cảnh báo Đỏ Tier 2 Overload (> 110% Velocity) và Vàng Bus Factor = 1
  Given Developer A có Velocity_TB_3_Sprint = 20 SP (ngưỡng Red Alert 110% = 22 SP)
  And Developer A đang nắm giữ 19 SP các Root Tasks active trong Sprint (95% Velocity baseline)
  And trong Project chỉ có duy nhất 1 thành viên ACTIVE (Developer A) sở hữu Skill Tag "DevOps"
  When tôi assign thêm 1 Root Task 5 SP yêu cầu Skill Tag "DevOps" cho Developer A
  Then tổng Workload Tầng 2 của Developer A được tính bằng 24 SP (120% > ngưỡng 22 SP)
  And hệ thống hiển thị cảnh báo đỏ "Cảnh báo Overload: Workload 24 SP vượt ngưỡng 110% Velocity TB 3 Sprint (22 SP)"
  And đồng thời hiển thị cảnh báo màu vàng "Bus Factor = 1: Chỉ có 1 thành viên ACTIVE sở hữu kỹ năng DevOps"

Scenario: TC-RES-001.2b — Kiểm tra giá trị biên chính xác (22 SP vs 23 SP), Root-Task-Only & Fallback 0 Sprint CLOSED
  Given Developer A có Velocity_TB_3_Sprint = 20 SP (ngưỡng = 22.0 SP) và đang giữ 17 SP Root Tasks
  When tôi assign thêm 1 Root Task 5 SP (tổng Workload = 22 SP đúng bằng 110%)
  Then hệ thống KHÔNG kích hoạt Red Alert Tầng 2
  When tôi đổi sang assign thêm 1 Root Task 6 SP (tổng Workload = 23 SP > 22 SP) và Task này có 2 Subtasks (tổng 4 SP)
  Then hệ thống chỉ cộng 6 SP của Root Task (tổng = 23 SP) và kích hoạt Red Alert
  Given Developer B là nhân sự mới có 0 Sprint CLOSED với default_sprint_velocity_sp = 15 SP
  When tôi assign cho Developer B tổng 16 SP Root Tasks (16 <= 15 * 1.1 = 16.5 SP)
  Then hệ thống không chia cho 0, gắn nhãn BASELINE_ESTIMATED và chưa kích hoạt Red Alert
```

### `US-RES-002`: Theo dõi Risk Feed & Xử lý Rủi ro Nguồn lực (`FR-RES-001.4`)
**Là** Project Manager / Resource Manager,  
**Tôi muốn** xem danh sách tập trung các cảnh báo quá tải và `Bus Factor = 1`, kèm gợi ý thành viên thay thế hoặc ghi nhận xử lý,  
**Để** chủ động giảm tải trước khi rủi ro ảnh hưởng tới chỉ số sức khỏe tổng thể (`CRS`) của dự án.

**Acceptance Criteria (Gherkin — Ref: `TC-RES-001.3b`):**

```gherkin
Scenario: TC-RES-001.3b — Hiển thị Risk Feed và tự động Resolve cảnh báo Bus Factor = 1
  Given Project P đang có cảnh báo AMBER "Bus Factor = 1" cho Skill Tag "DevOps"
  When Resource Manager mở màn hình "Resource Risk Feed" và lọc mức độ AMBER/RED
  Then hệ thống hiển thị danh sách Resource_Risk_Alert thuộc Workspace hiện tại (cô lập đa thuê bao)
  When PM thêm thành viên ACTIVE thứ 2 sở hữu Skill Tag "DevOps" vào Project P
  Then hệ thống tự động cập nhật trạng thái cảnh báo BUS_FACTOR_1 sang RESOLVED và gỡ cờ +15 pts khỏi CRS
```
