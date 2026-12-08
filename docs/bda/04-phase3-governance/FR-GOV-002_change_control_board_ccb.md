# Feature: Change Control Board & Multi-Model EVM Re-Baselining (FR-GOV-002 — v2.0 Multi-Archetype Edition)

**Mô tả:** Phân hệ **Hội đồng Kiểm soát Thay đổi Đa Mô Hình (Multi-Model Change Control Board — CCB)** ngăn chặn triệt để tình trạng trượt phạm vi âm thầm (**Silent Scope Creep**) trên mọi quy mô và loại hình dự án sau khi khóa Baseline tại cổng `G1`. Hệ thống khóa cứng chỉnh sửa trực tiếp Ngân sách, Tiến độ và Phạm vi (**Baseline Freeze — `BL-GOV-002.1`**); định lượng tác động trên **3 Trục (`% Ngân sách`, `% Ngày làm việc`, `% Story Points`) so với Đường cơ sở Gốc `v1`** kết hợp **Ma trận Lai (`Trần Tiền/Ngày Tuyệt đối` cho siêu dự án + `Sàn Chống Nhiễu` cho dự án ngắn + `Phân biệt Cải tiến Hiệu suất vs Cắt giảm Scope`)**; tự động leo thang khi quá hạn **SLA `24h/48h/72h`**; và thực thi **Atomic Re-Baselining** kèm thuật toán **Tái phân bổ Đường `PV` Chỉ Hướng Tương Lai (`Forward-Only PV Re-Allocation`)** đồng bộ trực tiếp vào `FinancialEvmEngine` (`FR-FIN-001`) và `RagHeatmapService` (`FR-ANA-001`) của Phase 2.

**Priority:** P1 (High — Must-have)

**Traceability:**
- **BRD Objective:** `OBJ-04/OBJ-GOVERNANCE` (*Enforce Controlled Change via CCB — 0% of major/critical changes bypass CCB*, kế thừa [`OBJ-04`](../01-business-context/1-BRD.md) và [`RTM.csv`](../05-traceability/RTM.csv))
- **Parent BRD Business Rule:** `BR-004` (*Change Requests impacting budget, schedule, or committed scope require proportional authority approval*)
- **Feature Business Rules & NFR:** `BL-GOV-002.1`, `BL-GOV-002.2`, `BL-GOV-002.3`, `BL-GOV-002.4`, `BL-GOV-002.5`, `NFR-P3-PERF-01`, `NFR-P3-SEC-02`, `NFR-P3-AUD-01`
- **User Stories:** `US-GOV-002`, `US-GOV-004`, `US-GOV-005`
- **Test Cases (`10 TCs`):** `TC-GOV-002.1a`, `TC-GOV-002.1b`, `TC-GOV-002.2a`, `TC-GOV-002.2b`, `TC-GOV-002.3a`, `TC-GOV-002.3b`, `TC-GOV-002.4a`, `TC-GOV-002.4b`, `TC-GOV-002.4c`, `TC-GOV-002.4d`

**Prerequisites & Liên kết Đặc tả:**
- **Phase 1 Core RBAC, Business Hours Util & Notifications:** [`FR-PRJ-000`](../02-phase1-omniproject/omniproject_core/phase_1/FR-PRJ-000_core_technical_architecture.md) · [`FR-ORG-001`](../02-phase1-omniproject/omniproject_core/phase_1/FR-ORG-001_workspace_organization_management.md) · [`FR-PRJ-011`](../02-phase1-omniproject/omniproject_core/phase_6/FR-PRJ-011_resource_capacity.md) · [`FR-PRJ-013`](../02-phase1-omniproject/omniproject_core/phase_3/FR-PRJ-013_notification_center.md)
- **Phase 2 Financial EVM (`FinancialEvmEngine`) & RAG Heatmap:** [`FR-FIN-001`](../03-phase2-control-analytics/FR-FIN-001_financial_evm.md) (`ProjectBudgetConfig`, `pvMode`, `pvSchedule`, `EVM_Snapshot`) · [`FR-ANA-001`](../03-phase2-control-analytics/FR-ANA-001_leadership_rag_heatmap.md) (`Project_Risk_Snapshot`, `CRS`)
- **Phase 3 Companion Specs:** [`README.md`](./README.md) · [`00_domain_terminology.md`](./00_domain_terminology.md) · [`FR-TRC-001`](./FR-TRC-001_end_to_end_traceability_engine.md) · [`FR-GOV-001`](./FR-GOV-001_mandatory_handover_gates.md) · [`01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md`](./01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md) · [`02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv`](./02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv)

---

## 1. Functional Requirements List

| FR ID | Requirement Description | Input | Output | Associated Business Rule | Priority |
|---|---|---|---|---|---|
| **FR-GOV-002.1** | **Multi-Model CR Intake & 3-Axis `v1`-Anchored Impact Calculation:** Cung cấp biểu mẫu và API tạo `Change_Request` hỗ trợ cả dự án có ngân sách `BAC` (`ENTERPRISE_SOFTWARE`, `BUSINESS_CAMPAIGN`) lẫn dự án Agile không dùng `BAC` tiền tệ (`AGILE_PRODUCT`). Backend tự động đối chiếu với **Đường cơ sở Cam kết Gốc `v1`** (`Project_Baseline_Version v1`) để tính 3 trục: **`% Ngân sách`**, **`% Ngày làm việc (Mon–Fri)`**, và **`% Phạm vi Story Points`**; đồng thời phân loại bản chất CR thành `SCOPE_OR_COST_EXPANSION`, `SCOPE_REDUCTION`, hoặc `EFFICIENCY_GAIN` (giảm chi phí/thời gian mà `0` FR bị cắt giảm). | `project_id`, `title`, `description`, `delta_budget_amount`, `delta_working_days`, `delta_scope_sp`, `proposed_scope_changes[]`, `proposed_future_pv_schedule[]` | Bản ghi `Change_Request` với `impact_budget_v1_pct`, `impact_working_days_v1_pct`, `impact_scope_sp_v1_pct`, `cr_intent_type` | `BL-GOV-002.3` (`BR-004`) | Must-have |
| **FR-GOV-002.2** | **Hybrid Escalation Engine (`% + Absolute Caps + Noise Floor`), Anti-Salami & SLA Escalation:** Định tuyến cấp phê duyệt `E1..E4` bằng Ma trận Lai từ `Workspace_CCB_Policy`: kết hợp ngưỡng `%` không trùng biên (`<5%`, `5..10%`, `>10..20%`, `>20%`) với **Sàn Chống Nhiễu cho dự án nhỏ** (`<= 1,000 USD` & `<= 2 ngày` kẹp tối đa ở `E2`), **Trần Tuyệt đối cho siêu dự án** (`> 10,000 USD` / `> 10 ngày` $\ge$ `E3`; `> 50,000 USD` / `> 20 ngày` $\rightarrow$ `E4`), **Maker-Checker Promotion** và **Anti-Salami-Slicing** (`> 10.0%` lũy kế `v1`). Tự động đếm giờ SLA làm việc (**`E1/E2: 24h`, `E3: 48h`, `E4: 72h`**) để bắn cảnh báo `CCB_SLA_BREACHED` và mở hàng đợi cho cấp cao hơn liền kề duyệt thay khi quá hạn. | `Change_Request`, `Workspace_CCB_Policy`, `Project_Baseline_Version (v1)`, đồng hồ SLA làm việc | `status = PENDING_E{1..4}_APPROVAL`, `sla_due_at`, thông báo RACI và tự động escalate khi quá hạn SLA | `BL-GOV-002.3`, `BL-GOV-002.4`, `BL-GOV-002.5` | Must-have |
| **FR-GOV-002.3** | **Cross-Phase Baseline Freeze Guard (`BL-GOV-002.1`):** Khi `project.is_baseline_locked = true` (sau cổng `G1`), hệ thống khóa cứng mọi API chỉnh sửa trực tiếp `ProjectBudgetConfig` (`PUT /api/v2/projects/{id}/evm/budget-config`), `Project.target_end_date`, và thao tác thêm/đóng `BR`/`FR`/`NFR` trong `FR-TRC-001` ngoài luồng CCB (`HTTP 403 BASELINE_FROZEN_CCB_REQUIRED`). Giữ nguyên 100% số liệu EVM đang chạy khi CR ở trạng thái `DRAFT` / `PENDING` / `REJECTED`. | Mọi request ghi trực tiếp lên `ProjectBudgetConfig`, `target_end_date`, hoặc `Requirement_Node` khi `is_baseline_locked = true` | Chặn `HTTP 403 BASELINE_FROZEN_CCB_REQUIRED` | `BL-GOV-002.1` | Must-have |
| **FR-GOV-002.4** | **Atomic Re-Baselining, `Forward-Only PV Re-Allocation` & Phase 2 EVM/CRS Sync:** Khi CR đạt `APPROVED`, trong 1 giao dịch ACID (có OCC `version`):<br/>1) Ghi sổ cái bất biến `Project_Baseline_Version` (append-only + `audit_hash`).<br/>2) Cập nhật `ProjectBudgetConfig` (`bacAmount`, `baselineEndDate`) và áp dụng **`Forward-Only PV Re-Allocation`** cho chế độ `CUSTOM_CURVE` / `SPRINT_MILESTONE` (đóng băng 100% điểm `pvSchedule` quá khứ `date <= decided_at_date`, chỉ phân bổ phần tăng/giảm vào các mốc tương lai hội tụ về `BAC_new`).<br/>3) Mở/đóng các nút `FR`/`NFR`/`US` đính kèm và tính lại tức thì `EVM_Snapshot` (`PV, EV, SPI, CPI, EAC`) + `Project_Risk_Snapshot` (`CRS, RAG`) trong `<= 500ms`. | `POST /api/v3/projects/{id}/change-requests/{cr_id}/decide` (`APPROVED` / `REJECTED`, `version`) | `Project_Baseline_Version` mới, `pvSchedule` tương lai khớp `BAC_new`, và snapshot `SPI`/`CPI`/`EAC`/`CRS` cập nhật tức thì | `BL-GOV-002.2`, `BL-GOV-002.5` | Must-have |

---

## 2. Business Rules & Formulas

### 2.1 Công thức Toán học CCB Lai Đa Mô Hình (Multi-Model Hybrid CCB Math)

1. **Định lượng 3 Trục trên Mẫu số Cam kết Gốc `v1` (`v1-Anchored 3-Axis Impact`):**
   Lấy từ bản ghi gốc `Project_Baseline_Version (version_number = 1)` chốt tại cổng `G1`: ngân sách gốc $\text{BAC}_{v1}$ (`NULL` nếu dự án `AGILE_PRODUCT` không quản lý tiền tệ), tổng **ngày làm việc Thứ 2–Thứ 6** gốc $D_{\text{work}, v1} \ge 1$ (tính qua `business-hours.util.ts`), và tổng Story Points gốc $\text{SP}_{v1}$:
   $$\text{Impact}_{\text{budget}, v1}(\%) = \begin{cases} 0.0\%, & \text{BAC}_{v1} = \text{NULL} \text{ hoặc } \Delta \text{Budget} \le 0 \\ \left(\dfrac{\Delta \text{Budget}}{\text{BAC}_{v1}}\right) \times 100\%, & \Delta \text{Budget} > 0 \end{cases}$$
   $$\text{Impact}_{\text{workdays}, v1}(\%) = \begin{cases} 0.0\%, & \Delta \text{WorkingDays} \le 0 \\ \left(\dfrac{\Delta \text{WorkingDays}}{D_{\text{work}, v1}}\right) \times 100\%, & \Delta \text{WorkingDays} > 0 \end{cases}$$
   $$\text{Impact}_{\text{scope\_sp}, v1}(\%) = \begin{cases} 0.0\%, & \text{SP}_{v1} \le 0 \\ \left(\dfrac{|\Delta \text{Scope\_SP}|}{\text{SP}_{v1}}\right) \times 100\%, & \text{SP}_{v1} > 0 \end{cases}$$
   $$X_{\%} = \max\left(\text{Impact}_{\text{budget}, v1}(\%),\; \text{Impact}_{\text{workdays}, v1}(\%),\; \text{Impact}_{\text{scope\_sp}, v1}(\%)\right)$$

2. **Thuật toán Phân tầng Lai 5 Bước (`5-Step Hybrid Tier Resolution`):**
   Gọi $N_{\text{removed\_FR}}$ là số nút `BR`/`FR`/`NFR` đã cam kết bị đề xuất đóng/hủy trong CR, và tham số chính sách mặc định của Workspace (`Workspace_CCB_Policy`, có thể cấu hình theo đơn vị tiền tệ):
   - `noise_money_floor = 1,000 USD`, `noise_workdays_floor = 2 ngày`
   - `e3_money_cap = 10,000 USD`, `e3_workdays_cap = 10 ngày`
   - `e4_money_cap = 50,000 USD`, `e4_workdays_cap = 20 ngày`

   - **Bước 1 — Trường hợp Cải tiến Hiệu suất Thuần túy (`EFFICIENCY_GAIN`):**
     Nếu $\Delta \text{Budget} \le 0 \;\land\; \Delta \text{WorkingDays} \le 0 \;\land\; N_{\text{removed\_FR}} == 0 \;\land\; \Delta \text{Scope\_SP} == 0$:
     $$\text{Tier} = \text{E2\_PROJECT\_MANAGER} \quad (\text{nếu PM tự tạo } \rightarrow \text{E3\_DELIVERY\_DIRECTOR})$$
   - **Bước 2 — Cấp Cơ sở theo Phần trăm Không Trùng Biên (`Tier_pct`):**
     $$\text{Tier}_{\%}(X_{\%}) = \begin{cases} \text{E1\_TEAM\_LEAD}, & 0.0\% \le X_{\%} < 5.0\% \\ \text{E2\_PROJECT\_MANAGER}, & 5.0\% \le X_{\%} \le 10.0\% \\ \text{E3\_DELIVERY\_DIRECTOR}, & 10.0\% < X_{\%} \le 20.0\% \\ \text{E4\_PORTFOLIO\_BOARD}, & X_{\%} > 20.0\% \end{cases}$$
   - **Bước 3 — Sàn Chống Nhiễu cho Dự án Nhỏ (`Small-Project Noise Floor Clamp`):**
     Nếu $0 \le \Delta \text{Budget} \le \text{noise\_money\_floor} \;\land\; 0 \le \Delta \text{WorkingDays} \le \text{noise\_workdays\_floor} \;\land\; N_{\text{removed\_FR}} == 0 \;\land\; \text{Cumulative\_LowTier\_Drift}_{v1} \le 10.0\%$:
     $$\text{Tier}_{\text{clamped}} = \min\left(\text{Tier}_{\%}(X_{\%}),\; \text{E2\_PROJECT\_MANAGER}\right)$$
     *(Ngược lại giữ $\text{Tier}_{\text{clamped}} = \text{Tier}_{\%}(X_{\%})$).*
   - **Bước 4 — Trần Tuyệt đối Siêu Dự án, Cắt giảm Scope & Chống Chia nhỏ Salami-Slicing:**
     - Nếu $N_{\text{removed\_FR}} \ge 1$ (**Cắt giảm tính năng đã cam kết**) hoặc $\text{Cumulative\_LowTier\_Drift}_{v1} > 10.0\%$ hoặc $\Delta \text{Budget} > \text{e3\_money\_cap}$ hoặc $\Delta \text{WorkingDays} > \text{e3\_workdays\_cap}$ $\Longrightarrow$ Nâng tối thiểu lên **`E3_DELIVERY_DIRECTOR`**.
     - Nếu $\Delta \text{Budget} > \text{e4\_money\_cap}$ hoặc $\Delta \text{WorkingDays} > \text{e4\_workdays\_cap}$ hoặc $\text{Cumulative\_LowTier\_Drift}_{v1} > 20.0\%$ $\Longrightarrow$ Bắt buộc nâng lên **`E4_PORTFOLIO_BOARD`**.
   - **Bước 5 — Maker-Checker Promotion:**
     Nếu người tạo CR (`requested_by`) trùng vai trò phê duyệt ở cấp vừa tính (VD: `PM` tự tạo CR mức `E2`), tự động nâng lên cấp kế tiếp (`E3`).

3. **Thuật toán Tái phân bổ Đường `PV` Chỉ Hướng Tương Lai (`Forward-Only PV Re-Allocation` cho `CUSTOM_CURVE` & `SPRINT_MILESTONE`):**
   Khi CR được phê duyệt tại ngày $d^* = \text{toUtcDateKey}(\text{final\_decided\_at})$ trên dự án có `pvMode IN ('CUSTOM_CURVE', 'SPRINT_MILESTONE')`:
   - Tách mảng `pvSchedule` cũ thành 2 nửa:
     - **Nửa quá khứ bất biến:** $\mathcal{P}_{\text{past}} = \{ e \in \text{pvSchedule}_{\text{old}} \mid e.\text{date} \le d^* \}$ (**giữ nguyên 100%** mọi tọa độ `(date, cumulativePv)` để không bóp méo biểu đồ Burn Rate quá khứ).
     - Gọi $PV(d^*)$ là giá trị `cumulativePv` cuối cùng trong $\mathcal{P}_{\text{past}}$ (hoặc `0` nếu $\mathcal{P}_{\text{past}} = \emptyset$). Phần ngân sách còn lại phải giải ngân từ sau $d^*$ là $\text{Remaining}_{\text{new}} = \text{BAC}_{\text{new}} - PV(d^*)$ (ràng buộc bắt buộc $\text{BAC}_{\text{new}} \ge PV(d^*)$, vi phạm trả `HTTP 422`).
   - **Nửa tương lai ($\mathcal{P}_{\text{future}}$, `date > d*`):**
     - *Chế độ Tường minh:* Nếu CR truyền `proposed_future_pv_schedule[]`, kiểm tra mọi phần tử có `date > d*`, `cumulativePv` đơn điệu không giảm từ $PV(d^*)$ và phần tử cuối cùng khớp `(EndDate_new, BAC_new)`.
     - *Chế độ Tự động (`Pro-rata Forward Scaling` — Mặc định):* Với mỗi mốc tương lai cũ $e_i \in \{ e \in \text{pvSchedule}_{\text{old}} \mid d^* < e.\text{date} \le \text{EndDate}_{\text{new}} \}$:
       $$e_i.\text{cumulativePv}_{\text{new}} = \begin{cases} PV(d^*) + \left(\dfrac{e_i.\text{cumulativePv}_{\text{old}} - PV(d^*)}{\text{BAC}_{\text{curr}} - PV(d^*)}\right) \times \left(\text{BAC}_{\text{new}} - PV(d^*)\right), & \text{BAC}_{\text{curr}} > PV(d^*) \\ \text{BAC}_{\text{new}}, & \text{ngược lại} \end{cases}$$
       và cập nhật/thêm mốc chốt cuối cùng tại `date = EndDate_new` với `cumulativePv = BAC_new`.

### 2.2 Bảng Quy tắc Nghiệp vụ (Business Rules)

| BR ID | Rule Name & Description | Applies to FR | Parent BRD BR |
|---|---|---|---|
| **BL-GOV-002.1** | **Baseline Freeze Guard:** Sau cổng `G1` (`is_baseline_locked = true`), chặn `HTTP 403 BASELINE_FROZEN_CCB_REQUIRED` với mọi lệnh sửa trực tiếp `ProjectBudgetConfig`, `target_end_date` hoặc thêm/đóng `BR`/`FR`/`NFR` ngoài luồng CCB. Giữ nguyên EVM khi CR chưa `APPROVED`. | `FR-GOV-002.3` | `BR-004` |
| **BL-GOV-002.2** | **Atomic Re-Baselining, Forward-Only PV & Immutable Ledger:** Phê duyệt CR phải thực thi trong 1 giao dịch ACID (khóa OCC `version`): ghi sổ cái append-only `Project_Baseline_Version` $\rightarrow$ cập nhật `ProjectBudgetConfig` (kèm `Forward-Only PV Re-Allocation` bảo toàn lịch sử `PV` quá khứ) $\rightarrow$ cập nhật `Requirement_Node` $\rightarrow$ tính lại tức thì `EVM_Snapshot` & `Project_Risk_Snapshot`. | `FR-GOV-002.4` | `BR-004`, `BR-005` |
| **BL-GOV-002.3** | **3-Axis `v1`-Anchored Hybrid Escalation Matrix:** Tính `%` trên mẫu số gốc `v1` qua 3 trục (`Budget`, `Working Days`, `Story Points`), kết hợp Sàn chống nhiễu dự án nhỏ (`<= 1,000 USD` & `<= 2 ngày` $\le$ `E2`), Trần tuyệt đối siêu dự án (`> 10k USD`/`10d` $\ge$ `E3`; `> 50k USD`/`20d` $\rightarrow$ `E4`), và phân biệt `EFFICIENCY_GAIN` (`E2`) với `SCOPE_REDUCTION` ($\ge$ `E3`). | `FR-GOV-002.1`, `FR-GOV-002.2` | `BR-004` |
| **BL-GOV-002.4** | **Maker-Checker & Anti-Salami-Slicing Guard:** Cấm người tạo tự duyệt CR của chính mình (`HTTP 403 SELF_APPROVAL_PROHIBITED`, tự đẩy cấp nếu trùng); nâng tối thiểu lên `E3` nếu tổng độ trượt lũy kế của các CR nhỏ vượt `10.0%` so với Baseline `v1`. | `FR-GOV-002.2` | `BR-004` |
| **BL-GOV-002.5** | **Working-Hours SLA & Higher-Tier Escalation (`24h / 48h / 72h`):** Mỗi CR ở trạng thái `PENDING` được gán hạn phản hồi theo giờ làm việc (`E1/E2: 24h`, `E3: 48h`, `E4: 72h`). Quá hạn SLA chưa có quyết định, worker tự động bật `sla_breached = true`, bắn thông báo khẩn `CCB_SLA_BREACHED` và mở hàng đợi ưu tiên cho cấp cao hơn liền kề (`E3 -> E4`) phê duyệt thay để chống tắc nghẽn dự án. | `FR-GOV-002.2`, `FR-GOV-002.4` | `BR-004` |

---

## 3. Edge Cases & Boundary Handling

| Case ID | Scenario / Condition | System Behavior & Handling | Expected Output / HTTP Status |
|---|---|---|---|
| **EC-GOV2-01** | **Siêu dự án `5,000,000 USD` tạo CR tăng `+240,000 USD` (`4.8% < 5.0%`):** Nếu chỉ tính `%`, CR sẽ lọt xuống `E1` cho Team Lead tự duyệt! | Nhờ quy tắc **Large-Project Absolute Cap** (`240,000 USD > e4_money_cap 50,000 USD`), hệ thống ghi đè mức `%` và khóa bắt buộc ở **`PENDING_E4_APPROVAL` (`Portfolio Board / CEO`)** kèm cờ `absolute_cap_escalated = true`. | `required_escalation_level = "E4_PORTFOLIO_BOARD"` |
| **EC-GOV2-02** | **Dự án nhỏ `5,000 USD / 8 ngày làm việc` xin lùi `+2 ngày làm việc` và tăng `+400 USD` (`25% > 20%`):** Nếu chỉ tính `%`, CEO (`E4`) sẽ bị kéo vào duyệt 2 ngày làm việc. | Nhờ **Small-Project Noise Floor** (`400 USD <= 1,000 USD`, `2d <= 2d`, `0` FR bị cắt, lũy kế chưa vượt `10%` ở các lần trước hoặc lần đầu trong ngưỡng sàn), hệ thống kẹp trần ở **`PENDING_E2_APPROVAL` (`Project Manager / Delivery Manager`)**. | `required_escalation_level = "E2_PROJECT_MANAGER"`, không làm nhiễu CEO |
| **EC-GOV2-03** | **Dự án `AGILE_PRODUCT` không cấu hình `BAC` tiền tệ (`BAC = NULL`):** Release Baseline `v1` có `SP_v1 = 200 SP` và `40 ngày làm việc`. PO muốn nhét thêm `30 SP` tính năng mới vào giữa Release (`15.0%` Scope SP). | Trục tài chính trả `0%` an toàn (không chia cho `0`), trục `Impact_scope_sp_v1 = 30 / 200 = 15.0%` $\rightarrow$ phân loại chuẩn xác vào **`PENDING_E3_APPROVAL`**. | Hỗ trợ hoàn hảo cho Agile Product không dùng `BAC` |
| **EC-GOV2-04** | **Cải tiến kỹ thuật giúp rút ngắn `15 ngày làm việc` (`-15%`) và giữ nguyên 100% tính năng (`0` FR bị đóng) vs. Cắt bớt 1 FR để rút ngắn 15 ngày:** | - Trường hợp 1 (`0` FR bị cắt): Phân loại `EFFICIENCY_GAIN` $\rightarrow$ chỉ cần `E2` (hoặc `E3` nếu PM tự tạo) xác nhận cập nhật lịch sớm.<br/>- Trường hợp 2 (có đóng `FR-08` đã cam kết): Phân loại `SCOPE_REDUCTION` $\rightarrow$ bắt buộc tối thiểu **`E3 (Sponsor / Delivery Director)`** duyệt. | Không bao giờ phạt nhầm đội dự án tối ưu tiến độ |
| **EC-GOV2-05** | **Re-Baseline dự án đang dùng `pvMode = CUSTOM_CURVE`:** Tại ngày `2026-10-15` (`PV` đã chạy qua 2 mốc `Sep 30: 30k` và `Oct 15: 50k`), E4 duyệt CR cộng thêm `+25,000 USD` (`BAC` từ `100k` lên `125k`) và lùi ngày kết thúc tới `Nov 30`. | Hệ thống **giữ nguyên tuyệt đối** 2 mốc quá khứ (`Sep 30: 30k`, `Oct 15: 50k`), tự động scale các mốc sau `Oct 15` theo hệ số `(125k - 50k) / (100k - 50k) = 1.5x` và chốt mốc `Nov 30: 125,000.00`. `FinancialEvmEngine` tính ra `PV` và `SPI` chính xác tức thì. | Lịch sử Burn Rate quá khứ không biến dạng; `SPI` mới chính xác 100% |
| **EC-GOV2-06** | **CR cắt giảm ngân sách xuống thấp hơn mức `PV(d*)` hoặc `AC` đã tiêu thụ thực tế (`BAC_new < PV(d*)`):** | Chặn ngay với `HTTP 422 INVALID_REBASELINE_BOUNDARY` để không tạo đường cong `PV` đi lùi âm vô nghĩa trong `FinancialEvmEngine`. | `HTTP 422 Unprocessable Entity` |
| **EC-GOV2-07** | **`Delivery Director (E3)` đi công tác quá `48 giờ làm việc` chưa duyệt CR khẩn:** | Cron SLA đánh dấu `sla_breached = true`, gửi thông báo khẩn `CCB_SLA_BREACHED` lên `Portfolio Board / CEO (E4)` và đẩy CR lên đầu hàng đợi duyệt thay của `E4`. | Chống đình trệ dự án khi lãnh đạo vắng mặt |
| **EC-GOV2-08** | **Xung đột duyệt 2 CR đồng thời (OCC Race Condition) & Cố sửa bảng `Project_Baseline_Version`:** | Giao dịch duyệt thứ hai nhận `HTTP 412 BASELINE_CONCURRENT_MODIFIED` (chống Lost Update); mọi lệnh `UPDATE`/`DELETE` trên `Project_Baseline_Version` bị chặn `HTTP 403 IMMUTABLE_BASELINE_HISTORY`. | Toàn vẹn tài chính tuyệt đối |

---

## 4. Data Contract & Data Structure

### 4.1 Database Entities

#### Entity 0: `Workspace_CCB_Policy` (Chính sách Ngưỡng Tuyệt đối & SLA theo Workspace)
| Field | Data Type | Required | Default & Constraints |
|---|---|---|---|
| `policy_id` | UUID | Yes | Primary Key; Unique `(workspace_id, currency)` |
| `workspace_id` | UUID | Yes | FK $\rightarrow$ `Workspace` |
| `currency` | Char(3) | Yes | ISO 4217 (`USD`, `VND`...) |
| `noise_money_floor` | Decimal(18,2) | Yes | Mặc định `1000.00` (USD) |
| `noise_workdays_floor` | SmallInt | Yes | Mặc định `2` ngày làm việc |
| `e3_money_cap` / `e4_money_cap` | Decimal(18,2) | Yes | Mặc định `10000.00` (`E3`) / `50000.00` (`E4`) |
| `e3_workdays_cap` / `e4_workdays_cap` | SmallInt | Yes | Mặc định `10` ngày (`E3`) / `20` ngày (`E4`) |
| `sla_work_hours_e1_e2` / `e3` / `e4` | SmallInt | Yes | Mặc định `24` / `48` / `72` giờ làm việc |

#### Entity 1: `Change_Request`, Entity 2: `Change_Request_Approval_Log` & Entity 3: `Project_Baseline_Version`
- **`Change_Request`:** `cr_id (PK)`, `workspace_id`, `project_id`, `cr_code`, `requested_by`, `cr_intent_type` (`EXPANSION`, `SCOPE_REDUCTION`, `EFFICIENCY_GAIN`), `delta_budget_amount`, `delta_working_days`, `delta_scope_sp`, `impact_budget_v1_pct`, `impact_workdays_v1_pct`, `impact_scope_sp_v1_pct`, `effective_max_impact_pct`, `required_escalation_level` (`E1..E4`), `escalation_reason_flags` (`JSONB`: `PERCENT_THRESHOLD`, `ABSOLUTE_CAP`, `NOISE_FLOOR_CLAMP`, `SALAMI_GUARD`, `SCOPE_REDUCTION`, `MAKER_CHECKER_PROMOTED`), `proposed_scope_changes` (`JSONB`), `proposed_future_pv_schedule` (`JSONB?`), `status`, `sla_due_at` (`Timestamptz`), `sla_breached` (`Boolean`), `final_decided_by` (`!= requested_by`), `final_decided_at`, `version` (`OCC >= 1`).
- **`Change_Request_Approval_Log`:** Append-only (`approval_log_id`, `workspace_id`, `cr_id`, `actor_id`, `actor_governance_role`, `is_sla_override`, `action`, `comment`, `signature_sha256`, `created_at`).
- **`Project_Baseline_Version`:** Append-only (`baseline_version_id`, `workspace_id`, `project_id`, `version_number` [`1` tại `G1`, `2, 3...`], `source_type`, `approved_cr_id`, `bac_amount` [nullable cho Agile non-BAC], `baseline_working_days`, `baseline_story_points`, `baseline_start_date`, `baseline_end_date`, `pv_schedule_snapshot`, `active_req_codes_snapshot`, `audit_hash` SHA-256, `created_by`, `created_at`).

---

## 5. RBAC & Permissions Matrix

| Thao Tác / Quyền Truy Cập (`FR-GOV-002`) | Portfolio Board / CEO (`E4`) | Delivery Director / Sponsor (`E3`) | Project Manager (PM) (`E2`) | Team Lead / Tech Lead (`E1`) | Workspace Admin / PMO | Finance *(Phase 2 Scope)* | Team Member | Guest / Client |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Cấu hình `Workspace_CCB_Policy` (Trần/Sàn tiền tệ & SLA) | ✅ | ❌ | ❌ | ❌ | ✅ *(Audit Log)* | 🟡 *(Đề xuất)* | ❌ (`403`) | ❌ (`403`) |
| Tạo mới / Gửi `Change_Request` cho Dự án | ❌ | ✅ | ✅ *(Project mình)* | ✅ *(Project mình)* | ✅ | ❌ | ❌ (`403`) | ❌ (`403`) |
| Duyệt CR cấp **`E1`** ($< 5.0\%$ trong trần tuyệt đối) | ✅ *(Khác Requester)* | ✅ *(Khác Requester)* | ✅ *(Khác Requester)* | ✅ *(Khác Requester)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Duyệt CR cấp **`E2`** ($5..10\%$, Noise Floor, hoặc `EFFICIENCY_GAIN`) | ✅ *(Khác Requester)* | ✅ *(Khác Requester)* | ✅ *(Khác Requester; tự tạo $\rightarrow$ `E3`)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Duyệt CR cấp **`E3`** ($> 10..20\%$, `>10k USD`, hoặc `SCOPE_REDUCTION`) | ✅ *(Duyệt trực tiếp hoặc khi `E3` quá SLA `48h`)* | ✅ *(Khác Requester)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Duyệt CR cấp **`E4`** ($> 20\%$ hoặc `> 50k USD` / `> 20 ngày`) | ✅ *(Khác Requester)* | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Sửa trực tiếp `ProjectBudgetConfig` sau `G1` (`is_baseline_locked = true`) | ❌ (`403` — Phải qua CR) | ❌ (`403` — Phải qua CR) | ❌ (`403` — Phải qua CR) | ❌ (`403`) | ❌ (`403` — Phải qua CR) | ❌ (`403` — Phải qua CR) | ❌ (`403`) | ❌ (`403`) |

---

## 6. Sơ đồ Kiến trúc & Trình tự (Mermaid Diagrams)

### 6.1 Sequence Diagram: Ma trận CCB Lai 3 Trục, SLA Escalation & Forward-Only PV Re-Baselining

```mermaid
sequenceDiagram
    autonumber
    actor PM as "Project Manager (Requester)"
    participant CCB as "Multi-Model CCB Engine"
    participant FinSvc as "FinancialEvmEngine & CRS (Phase 2)"
    participant DB as "PostgreSQL (ACID + Policy)"
    actor E3 as "Delivery Director (E3)"
    actor E4 as "Portfolio Board / CEO (E4)"

    PM->>CCB: "POST /change-requests {delta_budget: +15000, delta_working_days: +8, delta_scope_sp: +20}"
    CCB->>DB: "Đọc Baseline Gốc v1 (BAC_v1 = 400k, WorkDays_v1 = 100d, SP_v1 = 500) & Workspace_CCB_Policy"
    CCB->>CCB: "Tính % trên v1: max(3.75%, 8.0%, 4.0%) = 8.0% (E2), NHƯNG 15k USD > e3_money_cap (10k USD) => Nâng lên E3!"
    CCB->>DB: "INSERT Change_Request (status = PENDING_E3_APPROVAL, sla_due_at = +48h working hours)"
    CCB-->>E3: "Thông báo [APPROVER] (SLA 48h)"

    opt "Quá 48h giờ làm việc mà E3 chưa phản hồi (SLA Breach)"
        CCB->>DB: "UPDATE Change_Request SET sla_breached = true"
        CCB-->>E4: "Cảnh báo khẩn CCB_SLA_BREACHED -> Đẩy vào hàng đợi duyệt thay của E4"
    end

    E4->>CCB: "POST /change-requests/{cr_id}/decide {decision: APPROVED, version: 1}"
    CCB->>DB: "BEGIN ACID TRANSACTION (Lock ProjectBudgetConfig version)"
    CCB->>DB: "1. INSERT Project_Baseline_Version (append-only + audit_hash)"
    CCB->>FinSvc: "2. Forward-Only PV Re-Allocation (giữ 100% mốc pvSchedule <= today, Pro-rata scale mốc > today về BAC_new = 415k)"
    CCB->>DB: "3. UPDATE ProjectBudgetConfig & Requirement_Node"
    FinSvc->>DB: "4. Recompute tức thì EVM_Snapshot (PV, EV, SPI, CPI, EAC) & ProjectRiskSnapshot (CRS)"
    CCB->>DB: "COMMIT TRANSACTION"
    CCB-->>PM: "HTTP 200 OK (Re-Baselined trong <= 500ms)"
```

### 6.2 Entity Relationship Diagram (ERD): Mô hình Dữ liệu CCB Đa Mô Hình

```mermaid
erDiagram
    WORKSPACE ||--o{ WORKSPACE_CCB_POLICY : "configures_caps_and_sla"
    PROJECT ||--|| PROJECT_BUDGET_CONFIG : "active_phase2_evm_config"
    PROJECT ||--o{ PROJECT_BASELINE_VERSION : "anchors_v1_and_history"
    PROJECT ||--o{ CHANGE_REQUEST : "evaluates_3_axis_impact"
    CHANGE_REQUEST ||--o{ CHANGE_REQUEST_APPROVAL_LOG : "records_immutable_signoff"
    CHANGE_REQUEST ||--o| PROJECT_BASELINE_VERSION : "mints_version_n_plus_1"

    WORKSPACE_CCB_POLICY {
        uuid policy_id PK
        uuid workspace_id FK
        char currency
        decimal noise_money_floor
        smallint noise_workdays_floor
        decimal e3_money_cap
        decimal e4_money_cap
        smallint sla_work_hours_e3
    }

    CHANGE_REQUEST {
        uuid cr_id PK
        uuid project_id FK
        enum cr_intent_type
        decimal delta_budget_amount
        int delta_working_days
        int delta_scope_sp
        decimal effective_max_impact_pct
        enum required_escalation_level
        timestamptz sla_due_at
        boolean sla_breached
        enum status
        int version
    }

    PROJECT_BASELINE_VERSION {
        uuid baseline_version_id PK
        uuid project_id FK
        int version_number
        decimal bac_amount
        int baseline_working_days
        int baseline_story_points
        jsonb pv_schedule_snapshot
        char audit_hash
    }
```

---

## 7. User Stories & Acceptance Criteria (Gherkin)

### US-GOV-002: Định tuyến CCB Đa Mô Hình (3 Trục trên `v1` + Trần Tuyệt đối + Sàn Chống Nhiễu)
**Là** Project Sponsor / Portfolio Manager,
**Tôi muốn** hệ thống định lượng Change Request trên cả 3 trục (`% Ngân sách`, `% Ngày làm việc`, `% Story Points`) so với cam kết gốc `v1`, kết hợp Trần tiền/ngày tuyệt đối cho dự án lớn và Sàn chống nhiễu cho dự án nhỏ,
**Để** không để lọt khoản chi hàng trăm ngàn USD ở siêu dự án xuống cấp Team Lead, không làm phiền CEO vì thay đổi 1–2 ngày ở dự án nhỏ, và vận hành trơn tru cả trên dự án Agile Product không dùng `BAC`.

**Acceptance Criteria (Gherkin):**
```gherkin
# Tác động Lịch trình 15% ngày làm việc trên v1 đẩy lên E3 & Chặn cấp thấp duyệt thay (TC-GOV-002.1a, TC-GOV-002.2a)
Scenario: Tăng 15% ngày làm việc tự động khóa ở cấp E3 và chặn PM tự duyệt
  Given dự án có Baseline gốc v1 với BAC_v1 = 100,000 USD và D_work_v1 = 100 ngày làm việc (Thứ 2-Thứ 6)
  When PM gửi Change Request với delta_budget = 0 USD và delta_working_days = +15 ngày (+15.0% > 10 ngày)
  Then hệ thống phân loại vào "PENDING_E3_APPROVAL" và chặn PM tự gọi API duyệt với HTTP 403 ("INSUFFICIENT_CCB_AUTHORITY")

# Trần Tuyệt đối Siêu dự án, Sàn Chống nhiễu Dự án nhỏ, Cải tiến Hiệu suất & Agile không có BAC (TC-GOV-002.1b)
Scenario: Xử lý thông minh Siêu dự án 5 triệu USD, Dự án nhỏ 5 ngàn USD, Cải tiến tiến độ âm và Dự án Agile không có BAC
  Given Workspace_CCB_Policy có noise_floor = (1,000 USD, 2 ngày), e3_cap = 10,000 USD, e4_cap = 50,000 USD
  When Siêu dự án (BAC_v1 = 5,000,000 USD) tạo CR tăng +240,000 USD (chỉ 4.8% < 5.0% nhưng > 50,000 USD) -> hệ thống ép khóa ở "PENDING_E4_APPROVAL"
  When Dự án nhỏ (BAC_v1 = 5,000 USD, 8 ngày) tạo CR đầu tiên tăng +400 USD và +2 ngày (25% nhưng nằm trong Noise Floor) -> hệ thống kẹp trần ở "PENDING_E2_APPROVAL"
  When Đội dự án tối ưu kỹ thuật rút ngắn -10 ngày làm việc và 0 FR bị đóng -> phân loại "EFFICIENCY_GAIN" ở mức "E2" (không đẩy lên E4)
  When Dự án AGILE_PRODUCT (BAC_v1 = NULL, SP_v1 = 200 SP) tạo CR thêm +30 SP (+15.0% Scope SP) -> không lỗi thiếu BAC và phân chuẩn vào "PENDING_E3_APPROVAL"

# Kiểm tra BVA biên 5.0%, 10.0%, 20.0% & Chống chia nhỏ Salami-Slicing (TC-GOV-002.2b)
Scenario: Kiểm tra chính xác BVA 4 cấp và chặn chia nhỏ CR lách hội đồng
  Given dự án chuẩn có BAC_v1 = 100,000 USD và D_work_v1 = 100 ngày
  Then mức 4.99% (4,990 USD) -> E1; 5.00% và 10.00% -> E2; 10.01% và 20.00% -> E3; 20.01% -> E4
  And khi chuỗi CR nhỏ cấp E1/E2 cộng dồn vượt 10.0% so với Baseline v1, CR tiếp theo tự động bị đẩy lên cấp E3
```

---

### US-GOV-004: Đóng băng Đường cơ sở, `Forward-Only PV Re-Allocation` & Cảnh báo SLA CCB
**Là** CEO / Finance Controller,
**Tôi muốn** cấu hình EVM bị khóa cứng khi chưa có CR được duyệt, tự động cảnh báo vượt cấp nếu CR quá hạn SLA `24h/48h/72h`, và bảo toàn 100% đường cong `PV` quá khứ khi Re-Baseline các dự án dùng `CUSTOM_CURVE` / `SPRINT_MILESTONE`,
**Để** biểu đồ Burn Rate lịch sử không bao giờ bị bóp méo hồi tố và chỉ số `SPI`, `CPI`, `EAC`, `CRS` sau Re-Baseline luôn khớp chính xác 100%.

**Acceptance Criteria (Gherkin):**
```gherkin
# Baseline Freeze chặn sửa trực tiếp API EVM & giữ nguyên số liệu khi CR chờ duyệt (TC-GOV-002.3a, TC-GOV-002.3b)
Scenario: Chặn PUT trực tiếp cấu hình EVM sau cổng G1 và bảo toàn số liệu khi CR đang chờ hoặc bị từ chối
  Given dự án có is_baseline_locked = true (BAC = 100,000 USD)
  When PM hoặc Finance gọi trực tiếp PUT /api/v2/projects/{id}/evm/budget-config -> bị chặn HTTP 403 ("BASELINE_FROZEN_CCB_REQUIRED")
  And khi CR đang PENDING hoặc bị REJECTED, Dashboard EVM giữ nguyên BAC = 100,000 USD và đóng các FR DRAFT của CR bị từ chối

# Atomic Re-Baselining, Forward-Only PV Scaling cho CUSTOM_CURVE & Leo thang SLA 48h (TC-GOV-002.4a, TC-GOV-002.4d)
Scenario: Quá hạn SLA 48h đẩy lên E4 duyệt thay và tái phân bổ Forward-Only PV bảo toàn lịch sử quá khứ
  Given dự án dùng pvMode = "CUSTOM_CURVE" đã đi qua mốc quá khứ "2026-10-15: cumulativePv = 50,000 USD" (trên BAC = 100,000 USD)
  And CR tăng +25,000 USD đang ở "PENDING_E3_APPROVAL" bị quá hạn 48 giờ làm việc chưa được E3 xử lý
  Then hệ thống tự động đặt sla_breached = true, bắn cảnh báo "CCB_SLA_BREACHED" và mở hàng đợi cho E4 (Portfolio Board / CEO) duyệt thay
  When E4 nhấn "Approve" trên CR vào ngày "2026-10-20"
  Then trong 1 giao dịch ACID (<= 500ms), hệ thống lưu Project_Baseline_Version cũ, giữ nguyên 100% mốc quá khứ "2026-10-15: 50,000 USD"
  And tự động Pro-rata scale các mốc tương lai (> 2026-10-20) hội tụ đúng về BAC_new = 125,000 USD và tính lại tức thì SPI, CPI, EAC, CRS
```

---

### US-GOV-005: Sổ cái Lịch sử Baseline Bất biến & Bảo vệ Đồng thời OCC (`HTTP 412`)
**Là** PMO / Internal Auditor,
**Tôi muốn** bảng `Project_Baseline_Version` và `Change_Request_Approval_Log` là bất biến tuyệt đối và chặn xung đột khi hai CR được duyệt cùng lúc,
**Để** phục vụ kiểm toán tài chính minh bạch và không bao giờ xảy ra lỗi Lost Update mất dữ liệu ngân sách.

**Acceptance Criteria (Gherkin):**
```gherkin
# Bất biến Sổ cái Baseline & Chống Race Condition OCC 412 (TC-GOV-002.4b, TC-GOV-002.4c)
Scenario: Chặn Admin sửa/xóa lịch sử Baseline và trả HTTP 412 khi hai CR cập nhật đồng thời
  When Workspace Admin gửi lệnh UPDATE/DELETE lên Project_Baseline_Version -> bị chặn HTTP 403 ("IMMUTABLE_BASELINE_HISTORY")
  When hai CR hợp lệ cùng thực thi approve đồng thời trên cùng version của ProjectBudgetConfig -> giao dịch đến sau trả HTTP 412 ("BASELINE_CONCURRENT_MODIFIED")
```
