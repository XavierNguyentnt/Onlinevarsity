## 13. Flowcharts nghiệp vụ (Mermaid)

### 13.1. Đăng nhập & phân quyền truy cập (RBAC/ABAC)

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Nhập tài khoản/mật khẩu]
  B --> C[Auth Service: xác thực]
  C -->|Sai| D[Trả lỗi đăng nhập]
  C -->|Đúng| E[Phát hành token/session]
  E --> F[Người dùng gọi chức năng/API]
  F --> G[AuthZ: kiểm tra role + scope\n(lớp/nhóm/tài nguyên)]
  G -->|Không đủ quyền| H[403 + ẩn menu/chức năng]
  G -->|Đủ quyền| I[Thực thi nghiệp vụ]
  I --> J[Ghi audit event (nếu là hành động quan trọng)]
  D --> K([Kết thúc])
  H --> K
  J --> K
```

### 13.2. Lập lịch Lab & phân bổ tài nguyên (máy trạm/VR/màn hình)

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Chọn học phần/lớp/nhóm]
  B --> C[Nhập thời gian ca thực hành]
  C --> D[Chọn tài nguyên cần dùng\n(số máy trạm, bộ VR, màn hình...)]
  D --> E[Kiểm tra phân quyền\n(tạo/sửa lịch)]
  E -->|Không đủ quyền| X[403]
  E -->|Đủ quyền| F[Kiểm tra xung đột\n- trùng giờ tài nguyên\n- trùng giờ giảng viên\n- vượt số lượng thiết bị]
  F -->|Có xung đột| G[Trả danh sách xung đột + gợi ý slot]
  F -->|Không xung đột| H[Tạo lịch + tạo bản ghi phân bổ]
  H --> I[Cập nhật trạng thái lịch\n(sắp diễn ra/đang/đã)]
  I --> J[Thông báo tới giảng viên/kỹ thuật viên]
  J --> K[Ghi audit event]
  G --> L([Kết thúc])
  X --> L
  K --> L
```

### 13.3. Vòng đời học liệu/mô hình: draft → review → publish → versioning

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Tạo mới hoặc cập nhật học liệu/mô hình]
  B --> C[Lưu trạng thái DRAFT + version nháp]
  C --> D{Có yêu cầu duyệt?}
  D -->|Không| E[Publish trực tiếp\n(nếu role cho phép)]
  D -->|Có| F[Gửi duyệt (SUBMITTED)]
  F --> G[Người duyệt review\n(nội dung, metadata, quyền truy cập)]
  G -->|Reject| H[Trả về DRAFT + lý do]
  G -->|Approve| I[Chuyển APPROVED]
  I --> E[Publish (PUBLISHED)]
  E --> J[Phát hành manifest\n+ signed URL policy]
  J --> K{Có cập nhật mới?}
  K -->|Có| L[Tạo version mới\n(vNext) + ghi chú thay đổi]
  L --> C
  K -->|Không| M([Kết thúc])
  H --> M
```

### 13.4. Import/Ingestion 2D/BIM/3D → bản realtime/publish

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Tải file lên (DWG/DXF/PDF/IFC/RVT/FBX/OBJ/GLB)]
  B --> C[Tạo ImportJob: CREATED]
  C --> D[VALIDATING: kiểm tra định dạng/cấu trúc]
  D -->|Fail| E[FAILED + log lỗi]
  D -->|Pass| F[NORMALIZING: chuẩn hóa naming/layers/topology]
  F -->|Fail| E
  F --> G[CONVERTING: tạo format đích\n(realtime package)]
  G -->|Fail| E
  G --> H[PUBLISHING: lưu artifact + tạo version + metadata]
  H --> I{Có bước review?}
  I -->|Có| J[Chuyển trạng thái SUBMITTED để duyệt]
  I -->|Không| K[DONE + publish ngay]
  J --> L[Approve/Reject]
  L -->|Reject| M[Quay lại chỉnh sửa/import lại]
  L -->|Approve| K
  K --> N([Kết thúc])
  E --> N
  M --> N
```

### 13.5. Chạy mô phỏng → hậu xử lý → trực quan hóa → so sánh/ xuất kết quả

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Chọn ModelAssetVersion]
  B --> C[Thiết lập tham số mô phỏng\n(ánh sáng/nhiệt/CFD/ồn...)]
  C --> D[Tạo SimulationJob: QUEUED]
  D --> E[Runner: RUNNING (HPC/ANSYS)]
  E -->|Fail| F[FAILED + log lỗi]
  E --> G[POST_PROCESSING: sinh artifact]
  G --> H[Lưu artifact\n(heatmap/airflow/metrics/ảnh/video)]
  H --> I[Hiển thị dashboard/heatmap/airflow]
  I --> J{So sánh A/B?}
  J -->|Có| K[Chọn 2+ job cùng baseline\n-> tạo compare view]
  J -->|Không| L{Xuất ảnh/video/báo cáo?}
  K --> L
  L -->|Có| M[Export theo quyền\n(signed URL + audit)]
  L -->|Không| N([Kết thúc])
  F --> N
  M --> N
```

### 13.6. Bài thực hành → thực hiện → logging → đối chiếu checklist → chấm điểm → báo cáo

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Giảng viên tạo bài thực hành]
  B --> C[Khai báo tham số được phép thay đổi]
  C --> D[Tạo checklist + tiêu chí]
  D --> E[Liên kết học liệu/mô hình/scenario]
  E --> F[Phân phối bài cho lớp/nhóm\n+ deadline + quyền truy cập]
  F --> G[Sinh viên mở bài]
  G --> H[Walkthrough workstation/VR\nvà/hoặc chạy mô phỏng]
  H --> I[Ghi log: thời gian học\n+ thao tác + mô phỏng + VR]
  I --> J[Lưu kết quả/submission]
  J --> K[Giảng viên đối chiếu checklist]
  K --> L[Tính điểm sơ bộ + nhận xét]
  L --> M[Dashboard giảng viên]
  M --> N{Xuất báo cáo?}
  N -->|Có| O[Export báo cáo/điểm\n(theo quyền) + audit]
  N -->|Không| P([Kết thúc])
  O --> P
```

### 13.7. Phiên dạy VR (Host) → join → điều khiển → kết thúc

```mermaid
flowchart TD
  A([Bắt đầu]) --> B[Teacher/Host preload nội dung]
  B --> C[Khởi chạy host session]
  C --> D[VR App quét LAN tìm host]
  D -->|Không thấy host| E[Hiển thị lỗi + retry]
  D -->|Thấy host| F[Join session]
  F --> G{Nâng quyền giảng viên bằng PIN?}
  G -->|Có| H[Nhập PIN]
  H -->|Sai| I[Giữ vai trò học viên]
  H -->|Đúng| J[Chuyển vai trò giảng viên]
  G -->|Không| I
  I --> K[Nhận manifest + tải/stream nội dung]
  J --> K
  K --> L[Trải nghiệm scene/video/3D]
  L --> M[Host điều khiển session\n(play/pause/seek/chuyển scene)]
  M --> N[Ghi log VR (thời gian/scene/tương tác)]
  N --> O[Kết thúc session]
  O --> P([Kết thúc])
  E --> P
```
