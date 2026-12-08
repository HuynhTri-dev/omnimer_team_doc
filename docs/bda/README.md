# OmniMer Enterprise PMIS - Business Data Analysis (BDA)

Chào mừng bạn đến với tài liệu phân tích nghiệp vụ (BDA) của dự án **OmniMer Enterprise PMIS**. Hệ thống tài liệu ở đây được tổ chức theo từng giai đoạn (Phase) để giúp team dễ dàng theo dõi từ yêu cầu nghiệp vụ tổng quan đến đặc tả chức năng chi tiết.

## 🧭 Triết lý cốt lõi
Hệ thống OmniMer được xây dựng dựa trên nguyên tắc **Chống "Vibe Coding"**, quản trị bằng truy vết (Traceability) và Quản lý bằng ngoại lệ (Management by Exception). Mục tiêu là mọi thành viên từ Dev, QA đến Lãnh đạo đều hiểu rõ mục đích của từng dòng code và tình trạng sức khỏe của dự án.

---

## 📂 Cấu trúc Tài liệu

Tài liệu được chia thành các thư mục sau để bạn dễ dàng tìm kiếm:

### [01. Bối cảnh Kinh doanh & Tầm nhìn](./01-business-context/)
Bắt đầu đọc ở đây nếu bạn mới tham gia dự án.
- **[BRD (Business Requirements Document)](./01-business-context/1-BRD.md)**: Định nghĩa các vấn đề kinh doanh và mục tiêu chiến lược.
- **[Vision & Scope](./01-business-context/2-VISION_AND_SCOPE.md)**: Tầm nhìn sản phẩm và phạm vi của từng Phase.
- **[Sơ đồ Use Case Tổng quan](./01_global_use_case_diagram.md)**: Bức tranh toàn cảnh về cách các Actor tương tác với hệ thống.

---

### [02. Phase 1: OmniProject & OmniChannel](./02-phase1-omniproject/README.md)
*Giai đoạn nền tảng: Thực thi dự án và hợp nhất giao tiếp.*
- Quản lý Board linh hoạt (Kanban, Scrum, Gantt).
- Dependency & Critical Path.
- Tích hợp Zalo/Telegram (Unified Inbox).
- Trợ lý AI OPAgent (Text/Voice-to-Task).
- **Tài liệu gộp**: Chứa Đặc tả Yêu cầu Chức năng (FRD), Tiêu chí Chấp nhận (AC), và Sơ đồ Trình tự (Sequence Diagram).

---

### [03. Phase 2: Control & Analytics](./03-phase2-control-analytics/README.md)
*Giai đoạn kiểm soát: Nguồn lực, KPI và Tài chính.*
- Động cơ chấm điểm KPI tự động, chống gian lận ([FR-KPI-001](./03-phase2-control-analytics/FR-KPI-001_scoring_engine_hrm_sync.md)).
- Cảnh báo quá tải (Overload) và điểm nghẽn (Bus Factor) ([FR-RES-001](./03-phase2-control-analytics/FR-RES-001_capacity_bus_factor_alert.md)).
- Dashboard EVM (Earned Value Management) ([FR-FIN-001](./03-phase2-control-analytics/FR-FIN-001_financial_evm.md)) & Leadership RAG Heatmap ([FR-ANA-001](./03-phase2-control-analytics/FR-ANA-001_leadership_rag_heatmap.md)).
- **Đặc tả & Truy vết**: [Master SRS Phase 2](./03-phase2-control-analytics/01_SRS_PHASE2_CONTROL_ANALYTICS.md) · [RTM Phase 2 (CSV)](./03-phase2-control-analytics/02_RTM_PHASE2_CONTROL_ANALYTICS.csv) · [Bản gộp gốc](./03-phase2-control-analytics/PHASE2_CONTROL_ANALYTICS_MERGED.md).

---

### [04. Phase 3: Governance & Traceability](./04-phase3-governance/README.md)
*Giai đoạn quản trị: Chống lạm phát phạm vi (Scope Creep) và kiểm soát chất lượng.*
- Hệ thống truy vết vạn vật 6 cấp & Chặn Orphan Task 2 lớp ([FR-TRC-001](./04-phase3-governance/FR-TRC-001_end_to_end_traceability_engine.md)).
- Cổng bàn giao bắt buộc `G0 -> G6` & 18 tài liệu chuẩn ([FR-GOV-001](./04-phase3-governance/FR-GOV-001_mandatory_handover_gates.md)).
- Hội đồng Kiểm soát Thay đổi CCB `E1 -> E4` & Atomic EVM Re-Baselining ([FR-GOV-002](./04-phase3-governance/FR-GOV-002_change_control_board_ccb.md)).
- **Đặc tả & Truy vết**: [Master SRS Phase 3](./04-phase3-governance/01_SRS_PHASE3_GOVERNANCE_TRACEABILITY.md) · [RTM Phase 3 (CSV)](./04-phase3-governance/02_RTM_PHASE3_GOVERNANCE_TRACEABILITY.csv) · [Từ điển & Hợp đồng Quản trị](./04-phase3-governance/00_domain_terminology.md) · [Lộ trình Phase 3](./04-phase3-governance/00_DEVELOPMENT_PHASES_ROADMAP.md) · [Bản gộp gốc](./04-phase3-governance/PHASE3_GOVERNANCE_MERGED.md).

---

### 05. Phase 4: Enterprise Security & Admin (Quy hoạch)
*Giai đoạn nền tảng doanh nghiệp (Đang trong lộ trình).*
- Phân tách dữ liệu đa không gian (Multi-Tenancy).
- Phân quyền nâng cao (Advanced RBAC / ABAC).
- Nhật ký truy vết bảo mật (Comprehensive Audit Log).
- Đăng nhập một lần (SSO) và Quản trị dữ liệu (Data Archiving).

---

### [05. Ma trận Truy vết (Traceability)](./05-traceability/)
- **[RTM.csv](./05-traceability/RTM.csv)**: File theo dõi sự liên kết từ Mục tiêu kinh doanh (Objective) xuống tận Use Story và Test Case.

---

## 🛠 Hướng dẫn cho Developer & QA
1. **Tuyệt đối tuân thủ**: Các file FRD là hợp đồng bắt buộc. Nếu phát hiện thiếu sót (Edge Cases), hãy yêu cầu BA cập nhật tài liệu trước, không tự ý code theo cảm tính.
2. **Cách đọc**: Khi được giao làm một tính năng thuộc Phase 1, bạn chỉ cần vào thư mục `02-phase1-omniproject/` và đọc file duy nhất trong đó. Mọi logic, luật business, và tiêu chí nghiệm thu (AC) đều nằm chung một chỗ.
