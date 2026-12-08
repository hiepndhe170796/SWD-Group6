# SWD-Group6 — SWD392 (FPT University)

## Chủ đề 6
Thiết kế kiến trúc và chi tiết cho sản phẩm **Hệ thống ghi nhận kết quả của các thực tập sinh trên các báo cáo thành tích cá nhân và đánh giá chéo giữa các sinh viên theo kỳ** (*Intern Performance Recording System*), với số lượng sinh viên tham gia mỗi đợt đánh giá từ **100 – 500 SV**.

---

## Cấu trúc thư mục

```text
SWD-Group6/
├── README.md
└── docs/
    ├── 07-dynamic-analysis.md           # Phân tích động (Dynamic Analysis)
    ├── 13-use-case-specifications.docx  # Đặc tả chi tiết 13 Use-Case (UC-01 – UC-13)
    └── diagrams/
        └── puml/                        # Mã nguồn PlantUML (.puml)
```

---

## Tiến độ & Danh sách tài liệu

### 1. Phân tích yêu cầu, Use-Case & Business Workflow
- [x] Đặc tả chi tiết các Use-Case (`UC-01` – `UC-13`) — [13-use-case-specifications.docx](docs/13-use-case-specifications.docx)
- [x] Business Workflow Diagram

### 2. Phân tích tĩnh (Static Analysis)
- [x] **7.a.1.** Contextual Diagram & External and Boundary Class Diagram
- [x] **7.a.2.** Entity Class Diagram (mô tả quan hệ giữa các thực thể lưu trữ dữ liệu)
- [x] **7.a.3.** Object-Class Classification & Control Hierarchy (phân loại các lớp đối tượng và cây phân cấp lớp điều khiển)

### 3. Phân tích động (Dynamic Analysis)
- [x] **7.b.1.** Dynamic Interactions & **7.b.2.** State-Dependent Control Objects — [07-dynamic-analysis.md](docs/07-dynamic-analysis.md)

---

## Tài liệu phân tích & đặc tả

| # | Tên tài liệu | Mục | Tập tin |
|---|--------------|-----|---------|
| 07 | Dynamic Analysis (Dynamic Interactions & State-Dependent Control Objects) | 7.b | [07-dynamic-analysis.md](docs/07-dynamic-analysis.md) |
| 13 | Use Case Specifications (UC-01 – UC-13) | 1 | [13-use-case-specifications.docx](docs/13-use-case-specifications.docx) |

---

## Danh mục sơ đồ (PlantUML)

| # | Tên sơ đồ | Mục | PlantUML Source |
|---|-----------|-----|-----------------|
| 02 | Business Workflow — Semester Evaluation Round | 1 | [02-business-workflow.puml](docs/diagrams/puml/02-business-workflow.puml) |
| 03 | Contextual Diagram — Intern Performance Recording System | 7.a.1 | [03-contextual-diagram.puml](docs/diagrams/puml/03-contextual-diagram.puml) |
| 04 | External and Boundary Class Diagram | 7.a.1 | [04-external-boundary-class-diagram.puml](docs/diagrams/puml/04-external-boundary-class-diagram.puml) |
| 05 | Entity Class Diagram — Logical Data Model | 7.a.2 | [05-entity-class-diagram.puml](docs/diagrams/puml/05-entity-class-diagram.puml) |
| 06 | Object-Class Classification and Control Hierarchy | 7.a.3 | [06-object-classification-hierarchy.puml](docs/diagrams/puml/06-object-classification-hierarchy.puml) |
