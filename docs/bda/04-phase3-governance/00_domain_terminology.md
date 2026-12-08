# Domain Terminology & Locked Governance Contracts (Phase 3: Governance & Traceability — v2.0 Multi-Archetype Edition)

**Mô tả:** Tài liệu này chuẩn hóa toàn bộ thuật ngữ nghiệp vụ (Domain Terminology), kiến trúc **5 Hồ sơ Quản trị Đa Loại hình Dự án (`Governance_Profile`)**, công thức toán học khóa cứng (Locked Governance & Escalation Contracts), danh mục 7 cổng kiểm soát (`G0` → `G6`) với 18 hiện vật chuẩn, ma trận leo thang CCB lai (`% Tương đối` + `Trần/Sàn Tuyệt đối` + `Story Points`), và ranh giới phân quyền RBAC cho phân hệ **Phase 3: Governance & Traceability**. Tài liệu đồng bộ 100% với [Từ điển Phase 1](../02-phase1-omniproject/omniproject_core/00_domain_terminology.md), [Kho Tài sản FR-DOC-001](../02-phase1-omniproject/asset_governance/01_SRS_ASSET_GOVERNANCE_AND_PLANNING_HANDOVER.md) và [Từ điển Phase 2](../03-phase2-control-analytics/00_domain_terminology.md).

---

## 1. Kiến trúc Đa Loại Hình Dự Án (`Governance_Profile`) & Ngữ cảnh Kế thừa

### 1.1 Hồ sơ Quản trị Dự án (`Governance_Profile` — Tích hợp `FR-PRJ-018` Templates)
Để tránh bẫy áp một khuôn Waterfall cứng nhắc lên mọi loại dự án trong doanh nghiệp, mỗi `Project` (không phải `Personal Space`) và `Project Template` (`FR-PRJ-018`) được gắn một **`governance_profile`** thuộc 5 hồ sơ chuẩn hệ thống:

| Mã Hồ Sơ (`governance_profile`) | Loại Hình Dự Án Mục Tiêu | Chiều Sâu Truy Vết (`FR-TRC-001`) | Cổng & Hiện Vật Bắt Buộc (`FR-GOV-001`) | Chế Độ Baseline & CCB (`FR-GOV-002`) |
|---|---|---|---|---|
| **`ENTERPRISE_SOFTWARE`** *(Mặc định IT chuẩn)* | Phần mềm Enterprise, Hệ thống lõi, Hợp đồng Gia công Fixed-Price | **4 tầng** (`OBJ -> BR -> FR/NFR -> US -> Task`) | **7 cổng (`G0..G6`) — đủ 18 tài liệu** (`5` trụ cột `is_waivable = false`) | Khóa **Budget (`BAC`) + Working Days + Scope (`FR/SP`)** sau `G1` |
| **`AGILE_PRODUCT`** | Sản phẩm SaaS nội bộ, phát triển cuốn chiếu liên tục theo Release | **2–4 tầng linh hoạt** (cho phép `OBJ -> FR/NFR/US -> Task`) | **4 cổng gọn** (`G0`, `G1`, `G4`, `G6` — `10` tài liệu sống tiến hóa theo Release) | Hỗ trợ CCB qua **`% Working Days` & `% Story Points`** ngay cả khi không đặt `BAC` tiền tệ |
| **`RND_POC`** | Nghiên cứu thử nghiệm AI/Tech PoC ngắn hạn (2–6 tuần) | **2 tầng gọn** (`OBJ -> US/NFR -> Task`) | **2 cổng** (`G0 Initiation`, `G6 PoC Findings & Archive` — `4` tài liệu: `DOC-01, 06, 11, 18`) | Kiểm soát trần ngân sách PoC (`Budget Cap`) |
| **`BUSINESS_CAMPAIGN`** | Marketing, Sự kiện, Tuyển dụng, Tư vấn Nghiệp vụ (Non-IT) | **2 tầng gọn** (`OBJ -> BR/Deliverable -> Task`) | **3 cổng Nghiệp vụ** (`G0`, `G3`, `G6` — `5` tài liệu: `DOC-01, 02, 03, 10, 18`; **không có ERD/Pentest**) | Khóa **Budget (`BAC`) + Working Days chiến dịch** qua CCB |
| **`BAU_OPERATIONS`** | Bảo trì hệ thống (AMS), Vận hành Hỗ trợ khách hàng theo SLA | **Ticket/NFR Mode** (`OBJ/SLA -> NFR/BR -> Ticket/Task`) | Kiểm soát theo từng **Gói Phát hành (`Release Gate G4`)** thay vì cổng đóng dự án | Ngân sách định kỳ theo kỳ Retainer tháng/quý |

* **Quy tắc Khóa Hạ cấp Hồ sơ (`Profile Downgrade Lock`):** Sau khi dự án vượt cổng `G0_INITIATION`, `Project Manager` bị khóa không được tự ý đổi hoặc hạ cấp `governance_profile` (`HTTP 403 GOVERNANCE_PROFILE_LOCKED`); chỉ `Workspace Admin / PMO` hoặc `Delivery Director` mới có quyền phê duyệt chuyển đổi hồ sơ kèm lý do lưu vào Org Audit Log.
* **Personal Space (`project.isPersonal = true`, `FR-PRJ-015`):** Không gian cá nhân riêng tư được miễn trừ 100% khỏi `FR-TRC-001`, `FR-GOV-001` và `FR-GOV-002` (bảo toàn Invariant Guard 3).

### 1.2 Mã Định danh Ngắn của Dự án & Tác vụ (`<PROJECT_KEY>-<TASK_NUMBER>`)
* **`project_key`:** Mã viết tắt từ `2–10` chữ cái in hoa của Project, duy nhất trong phạm vi một `workspace_id` (ví dụ: `OMNI`, `PAY`, `MKT`).
* **`display_code` (`<PROJECT_KEY>-<TASK_NUMBER>`):** Mã ngắn tăng tuần tự nguyên tử theo từng Project trên bảng `Task` (ví dụ: `OMNI-101`, `OMNI-102`). Giúp lập trình viên gắn mã ngắn gọn trong Git Commit / Branch / Pull Request và giúp bộ phân tích Git Webhook định tuyến chính xác 100% trên cả kiến trúc **Git Monorepo đa dự án** mà không bao giờ đụng độ ID.

---

## 2. Thuật ngữ Truy vết Toàn trình & Chống "Vibe Coding" (`FR-TRC-001`)

### 2.1 Cây Truy vết Đa Tầng, Nút `NFR` & Nút Yêu cầu Lá (`Leaf Requirement`)
* **Đồ thị Truy vết Tổng quát (6 Cấp):**
  $$\text{Strategic Objective (OBJ)} \rightarrow \text{Business Requirement (BR)} \rightarrow \{\text{FR},\; \text{NFR}\} \rightarrow \text{User Story (US)} \rightarrow \text{Root Task (OMNI-xxx)} \rightarrow \{\text{Git Commit / MR},\; \text{Test Case (TC)}\}$$
* **Nút Phi Chức năng / Nợ Kỹ thuật (`node_type = NFR`):** Nằm ngang hàng với `FR` (trỏ lên `BR` hoặc trực tiếp lên `OBJ`), đại diện cho các yêu cầu bảo mật (vá CVE), hạ tầng CI/CD, tối ưu hiệu năng DB, và nâng cấp kiến trúc để Dev gắn Task kỹ thuật chính danh mà không phải bịa `User Story` giả.
* **Nút Yêu cầu Lá (`Leaf Requirement — Leaf_Req`):** Đơn vị nhỏ nhất trên nhánh cây yêu cầu dùng để đo độ phủ thực chất:
  * Là nút **`US`** (nếu một `FR`/`NFR` đã được phân rã thành các `US` con đang `ACTIVE`).
  * Là chính nút **`FR` / `NFR` / `BR`** (nếu nút đó không phân rã thêm cấp con, hoặc dự án vận hành ở các Profile 2 tầng gọn như `AGILE_PRODUCT`, `RND_POC`, `BUSINESS_CAMPAIGN`).

### 2.2 Chặn Orphan Task 2 Lớp & Cửa Khẩn cấp Có Hậu kiểm (`HOTFIX_FAST_TRACK`)
* **Lớp 1 (`POST /tasks` Direct Creation Guard):** Chặn `HTTP 400 ORPHAN_TASK_NOT_PERMITTED` đối với mọi Root Task tạo thủ công bình thường trên dự án không phải Personal Space nếu thiếu `linked_requirements[]` đang `ACTIVE`. Miễn trừ cho `Personal Space` (`NOT_REQUIRED`), `Subtask` (`INHERITED_FROM_PARENT`), và Ticket tự động từ OmniChannel/Public Form/OPAgent vào cột `TODO` (`UNLINKED_TRIAGE`).
* **Lớp 2 (`IN_PROGRESS` & `ACTIVE` Sprint Gate — `BR-001`):** Chặn `HTTP 409 TRACEABILITY_LINK_REQUIRED` khi kéo bất kỳ Task `UNLINKED_TRIAGE` nào sang `IN_PROGRESS` hoặc đưa vào Sprint `ACTIVE`.
* **Cửa Khẩn cấp P0 (`is_emergency_hotfix = true` — `HOTFIX_PENDING_LINK`):** Cho phép kỹ sư trực ca ứng cứu sự cố Production tạo Task Hotfix (bắt buộc nhập `incident_summary >= 20` ký tự) vào thẳng `IN_PROGRESS` để vá lỗi ngay (không cản trở `MTTR`), bắn cảnh báo tức thì cho `PM` & `Tech Lead`, nhưng **khóa cứng không cho chuyển sang `DONE`, không cho đóng Sprint và không cho vượt cổng `G4`** (`HTTP 409 HOTFIX_RETRO_LINK_REQUIRED`) cho tới khi được gắn hậu kiểm (`retro-link`) vào `FR`/`NFR` bị ảnh hưởng trong vòng **SLA 24 giờ**.

### 2.3 Bộ 3 Chỉ số Độ phủ Thực chất & Cascade Invalidation (`EC-01`)
1. **`Leaf_Task_Coverage (%)`:** Tỷ lệ `ACTIVE Leaf_Req` đã có $\ge 1$ Root Task hợp lệ (`meta_category != CANCELED`).
2. **`Test_Design_Coverage (%)`:** Tỷ lệ `ACTIVE Leaf_Req` cần kiểm thử đã được thiết kế $\ge 1$ Test Case trong `TEST_PLAN` (kiểm định tại cổng `G3`).
3. **`Effective_Test_Pass_Coverage (%)`:** Tỷ lệ `ACTIVE Leaf_Req` cần kiểm thử có $\ge 1$ Test Case **và `0` Test Case đang `FAIL` hoặc `UNEXECUTED`** trong bản `TEST_PLAN` mới nhất (kiểm định khóa phát hành tại cổng `G4`).
4. **Cascade Invalidation (`EC-01`):** Đóng `BR`/`FR`/`NFR`/`US` tự động đánh cờ Đỏ `INVALIDATED` cho toàn bộ Root Task chưa `DONE` mất hết nhánh cha `ACTIVE`, khóa tiến độ tiếp cho đến khi PM `RE_LINK` hoặc `CANCEL_TASK`; bảo toàn bất biến các Task đã `DONE`.

---

## 3. Thuật ngữ Cổng Kiểm soát Bàn giao Bắt buộc (`FR-GOV-001`)

### 3.1 Vòng đời 7 Cổng (`G0 -> G6`) & Khóa Vận hành Tiệm tiến (`Progressive Operational Locks`)
Để vừa ngăn chặn nạn *"nộp dồn 15 tài liệu đối phó vào ngày cuối dự án"*, vừa không trói tay quy trình Agile cuốn chiếu, mỗi cổng gắn với một chốt chặn vận hành thực tế:

| Mã Cổng | Pha Chuyển Giao | Hiện Vật Chuẩn (`ENTERPRISE_SOFTWARE`) | Hành Động Vận Hành Bị Khóa Khi Chưa Qua Cổng |
|---|---|---|---|
| **`G0_INITIATION`** | `DRAFT` $\rightarrow$ `INITIATED` | `DOC-01`, `DOC-02` *(2 docs)* | Khóa **`Start Sprint 1`** (`FR-PRJ-009.3`) & khóa đổi `governance_profile` bởi PM. |
| **`G1_REQUIREMENTS_BASELINE`** | `INITIATED` $\rightarrow$ `BASELINED` | `DOC-03`, `DOC-04`, `DOC-05` *(3 docs)* | Kích hoạt **`is_baseline_locked = true`** (`v1`); với Enterprise khóa **`Start Sprint 2+`**. |
| **`G2_ARCHITECTURE_DESIGN`** | `BASELINED` $\rightarrow$ `DESIGN_APPROVED` | `DOC-06`, `DOC-07`, `DOC-08`, `DOC-09` *(4 docs)* | Với `ENTERPRISE_SOFTWARE`: cho chạy Sprint 1 dựng khung, nhưng khóa **`Start Sprint 2+`** nếu chưa duyệt xong khung Kiến trúc & ERD. |
| **`G3_EXECUTION_READINESS`** | `DESIGN_APPROVED` $\rightarrow$ `EXECUTION` | `DOC-10`, `DOC-11` *(2 docs)* | Yêu cầu `Test_Design_Coverage == 100%` trước khi cho phép mở đợt kiểm thử nghiệm thu UAT/Staging. |
| **`G4_HANDOVER_RELEASE`** | `EXECUTION` $\rightarrow$ `HANDOVER_STAGING` | `DOC-12`, `DOC-13`, `DOC-14`, `DOC-15` *(4 docs)* | Khóa **Xuất Gói Bàn Giao Phát Hành (`HandoverPackage`: `PHASE_SIGN_OFF` / `OPS_HANDOVER`)**; yêu cầu `Effective_Test_Pass_Coverage == 100%` & `0` Hotfix nợ link. |
| **`G5_OPERATIONS_ACCEPTANCE`** | `HANDOVER_STAGING` $\rightarrow$ `OPERATIONS_LIVE` | `DOC-16`, `DOC-17` *(2 docs)* | Khóa xác nhận hoàn tất nghiệm thu khách hàng / đưa vào vận hành chính thức. |
| **`G6_PROJECT_CLOSURE`** | `OPERATIONS_LIVE` $\rightarrow$ `CLOSED / ARCHIVED` | `DOC-18` *(Lũy kế đủ **18/18 docs**)* | Khóa cứng API **`Archive / Đóng Dự Án` (`PATCH /projects/{id}/archive` của `FR-PRJ-018.4`)**. |

### 3.2 Cặp Chỉ số Tách bạch (`Gate_Readiness_Score` vs `Waiver_Ratio`) & Fallback Chống Deadlock Team Nhỏ
* **Cặp Chỉ số Minh bạch:**
  $$\text{Gate\_Readiness\_Score (\%)} = \left(\frac{N_{\text{APPROVED}} + N_{\text{WAIVED\_APPROVED}}}{N_{\text{PROFILE\_MANDATORY}}}\right) \times 100\%, \qquad \text{Substantive\_Doc\_Score (\%)} = \left(\frac{N_{\text{APPROVED}}}{N_{\text{PROFILE\_MANDATORY}}}\right) \times 100\%$$
  $$\text{Waiver\_Ratio (\%)} = \left(\frac{N_{\text{WAIVED\_APPROVED}}}{N_{\text{PROFILE\_MANDATORY}}}\right) \times 100\%$$
  * Cổng mở khi `Gate_Readiness_Score == 100.0%` và `0` lỗi `CRITICAL`/`HIGH` tồn đọng. Nếu `Waiver_Ratio > 30.0%`, hệ thống tự động bật cảnh báo Vàng **`HIGH_WAIVER_GOVERNANCE_RISK`** lên Dashboard PMO.
* **5 Tài liệu Trụ cột Bất biến trong `ENTERPRISE_SOFTWARE` (`is_waivable = false`):** Thống nhất chính xác 5 mã **`DOC-01` (BRD/Charter), `DOC-04` (SRS/FRD), `DOC-07` (`DOC-ERD`), `DOC-11` (`TEST_PLAN`), và `DOC-18` (`Handover Manifest`)**. Đơn Waiver cho các tài liệu ngữ cảnh còn lại do **1 cấp độc lập (`Delivery Director / Sponsor / PMO`)** phê duyệt (`decided_by != requested_by`).
* **Single-Specialist Fallback Rule (Gỡ Deadlock cho Team 5–8 người):** Giữ nguyên lệnh cấm người upload tự duyệt (`approver_id != submitted_by`), nhưng khi hệ thống kiểm tra trong Project **không có thành viên `ACTIVE` thứ hai** sở hữu `required_approver_role` (ví dụ cả dự án chỉ có đúng 1 `Tech Lead / Architect` vừa tự viết `DOC-07`, hoặc không có `SecOps Lead` riêng), hệ thống tự động mở quyền ký duyệt chéo thay thế cho **`Delivery Director` hoặc `Workspace Admin / CTO`** (khác người upload) và ghi nhãn `[FALLBACK_AUTHORITY_SIGNOFF]` vào Audit Log.

---

## 4. Thuật ngữ Hội đồng Kiểm soát Thay đổi Đa Mô Hình — CCB (`FR-GOV-002`)

### 4.1 Công thức Tác động 3 Trục trên Đường cơ sở Gốc `v1` & Ma trận Lai (`Relative % + Absolute Caps + Noise Floor`)
1. **Định lượng 3 Trục trên Mẫu số Cam kết Gốc `v1` (Chống Pha loãng Mẫu số & Hỗ trợ Agile không có `BAC`):**
   Gọi $\text{BAC}_{v1}$ là ngân sách gốc tại `G1` (có thể `NULL` ở dự án `AGILE_PRODUCT` không quản lý tiền tệ), $D_{\text{work}, v1}$ là tổng **ngày làm việc Thứ 2–Thứ 6** gốc tại `G1`, và $\text{SP}_{v1}$ là tổng Story Points gốc tại `G1`:
   $$\text{Impact}_{\text{budget}, v1}(\%) = \begin{cases} 0\%, & \text{BAC}_{v1} \text{ chưa cấu hình hoặc } \Delta \text{Budget} \le 0 \\ \left(\dfrac{\Delta \text{Budget}}{\text{BAC}_{v1}}\right) \times 100\%, & \Delta \text{Budget} > 0 \end{cases}$$
   $$\text{Impact}_{\text{schedule}, v1}(\%) = \begin{cases} 0\%, & \Delta \text{WorkingDays} \le 0 \\ \left(\dfrac{\Delta \text{WorkingDays}}{\max(1,\; D_{\text{work}, v1})}\right) \times 100\%, & \Delta \text{WorkingDays} > 0 \end{cases}$$
   $$\text{Impact}_{\text{scope\_sp}, v1}(\%) = \begin{cases} 0\%, & \text{SP}_{v1} = 0 \\ \left(\dfrac{|\Delta \text{Scope\_SP}|}{\text{SP}_{v1}}\right) \times 100\%, & \text{SP}_{v1} > 0 \end{cases}$$
   $$X_{\%} = \max\left(\text{Impact}_{\text{budget}, v1}(\%),\; \text{Impact}_{\text{schedule}, v1}(\%),\; \text{Impact}_{\text{scope\_sp}, v1}(\%)\right)$$

2. **Bất đối xứng Dấu $\Delta$ (Cải tiến Hiệu suất vs. Cắt giảm Phạm vi):**
   * **Cải tiến Hiệu suất (`EFFICIENCY_GAIN`):** Khi $\Delta \text{Budget} \le 0$ và $\Delta \text{WorkingDays} \le 0$ **và `0` nút `FR`/`BR` bị đóng/loại bỏ** $\rightarrow$ định tuyến cố định ở cấp **`E2_PROJECT_MANAGER`** (hoặc `E3` nếu PM là người tạo) để xác nhận rút ngắn kế hoạch mà không làm phiền Hội đồng `E4`.
   * **Cắt giảm Phạm vi Cam kết (`SCOPE_REDUCTION`):** Khi CR có đóng/loại bỏ bất kỳ `FR`/`BR` nào đã khóa trong Baseline $\rightarrow$ áp cấp phê duyệt tối thiểu là **`E3_DELIVERY_DIRECTOR / Sponsor`** để chủ đầu tư/khách hàng xác nhận bỏ tính năng.

3. **Ma trận Lai Kết hợp Ngưỡng `%` Tương đối, Trần Tuyệt đối (`Absolute Cap`) & Sàn Chống Nhiễu (`Noise Floor`):**
   * **Hàm cơ sở theo `%` (`Tier_pct`):** `E1` ($0\% \le X_{\%} < 5.0\%$), `E2` ($5.0\% \le X_{\%} \le 10.0\%$), `E3` ($10.0\% < X_{\%} \le 20.0\%$), `E4` ($X_{\%} > 20.0\%$).
   * **Sàn chống nhiễu cho dự án nhỏ (`Small-Project Noise Floor`):** Nếu $\Delta^{+}\text{Budget} \le 1,000\text{ USD}$ (hoặc ngưỡng quy đổi theo tiền tệ Workspace) **VÀ** $\Delta^{+}\text{WorkingDays} \le 2\text{ ngày làm việc}$ **VÀ** `0` FR bị cắt giảm **VÀ** tổng trượt lũy kế Salami-Slicing $\le 10.0\%$ $\rightarrow$ kẹp trần tối đa ở **`E2_PROJECT_MANAGER`**.
   * **Trần tuyệt đối cho dự án lớn (`Large-Project Absolute Cap`):** Bất kể `%` nhỏ đến đâu, nếu $\Delta^{+}\text{Budget} > 10,000\text{ USD}$ hoặc $\Delta^{+}\text{WorkingDays} > 10\text{ ngày làm việc}$ $\rightarrow$ nâng tối thiểu lên **`E3`**; nếu $\Delta^{+}\text{Budget} > 50,000\text{ USD}$ hoặc $\Delta^{+}\text{WorkingDays} > 20\text{ ngày làm việc}$ $\rightarrow$ bắt buộc **`E4_PORTFOLIO_BOARD`**.

### 4.2 Tái Phân bổ Đường `PV` Chỉ Hướng Tương Lai (`Forward-Only PV Re-Allocation`) & SLA Xét duyệt CCB
* **Forward-Only PV Re-Allocation (Đồng bộ `FinancialEvmEngine.ts` Phase 2):** Khi Re-Baseline trên dự án dùng `CUSTOM_CURVE` hoặc `SPRINT_MILESTONE`, toàn bộ các điểm mốc `pvSchedule` có `date <= decided_at_date` được **giữ nguyên bất biến 100%** (không làm sai lệch biểu đồ Burn Rate quá khứ); phần `delta_budget_amount` chỉ được áp dụng lên các mốc tương lai (`date > decided_at_date`) thông qua mảng `proposed_future_pv_schedule[]` hợp lệ hoặc thuật toán tự động **Pro-rata Forward Scaling** hội tụ chính xác về `(EndDate_new, BAC_new)`.
* **CCB Approval SLA & Higher-Tier Escalation:** Áp ngưỡng SLA phản hồi theo ngày làm việc (`E1/E2: 24h`, `E3: 48h`, `E4: 72h`). Khi quá hạn SLA mà chưa có quyết định, hệ thống tự động phát cảnh báo `CCB_SLA_BREACHED` và đẩy phiếu lên hàng đợi phê duyệt thay thế của cấp cao hơn trực tiếp (`E3 -> E4`).
