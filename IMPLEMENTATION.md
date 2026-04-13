# Tài liệu triển khai (Implementation Guide) — Dành cho Dev

## 1. Mục tiêu tài liệu
- Chuẩn hóa cách triển khai hệ thống theo phạm vi trong [BA.md](file:///d:/3DArt/Onlinevarsity/BA.md).
- Đưa ra kiến trúc logic, module, luồng dữ liệu, hợp đồng API mức high-level, kế hoạch môi trường triển khai và tiêu chuẩn chất lượng.

## 2. Kiến trúc triển khai tổng thể

### 2.1. Mô hình triển khai khuyến nghị (On‑prem + sẵn sàng mở rộng)
- On‑prem tại trường/lab:
  - Compute: GPU server/HPC + máy trạm GPU.
  - Storage: NAS/Storage tập trung (khuyến nghị kèm gateway S3‑compatible để app/Unity truy cập theo API thống nhất).
  - Network: VLAN, Wi‑Fi 6/6E, firewall, UPS.
- Tùy chọn mở rộng (khi cần Internet/remote):
  - Reverse proxy/WAF, VPN/Zero Trust, triển khai thêm node dịch vụ ngoài lab.

### 2.2. Thành phần hệ thống (logical components)
- Admin Web
- Teacher App
- Learner Portal (Workstation/Web)
- VR App (Unity)
- Backend API (Core Platform)
- Job Runner (Import + Simulation)
- Database (PostgreSQL)
- Cache (Redis)
- Object Storage (S3‑compatible / NAS gateway)
- Queue/Event (để chạy job nền)
- Observability (logs/metrics/traces)

## 3. Phân rã module Backend (Modular Monolith, sẵn sàng tách dịch vụ)
Khuyến nghị bắt đầu với 1 backend, chia module rõ ràng (tách dần khi scale):
- Identity & Access
  - RBAC/ABAC, session/token, account lifecycle, permission matrix.
- Audit & Logging
  - AuditEvent, truy vấn log, export, retention.
- Course/Class/Enrollment
  - Học phần, lớp, nhóm, gán sinh viên, liên kết LMS.
- Lab Scheduling & Resource Allocation
  - Ca học, trạng thái, tài nguyên lab, kiểm tra xung đột, báo cáo sử dụng.
- Asset Library
  - Học liệu số, mô hình 2D/3D/BIM, metadata, versioning, phân quyền tài nguyên.
- Import/Ingestion
  - Nhận file, validate cấu trúc, chuẩn hóa, tạo bản publish/realtime.
- Simulation
  - SimulationConfig, SimulationJob, artifact, so sánh phương án.
- Practice & Assessment
  - PracticeLab, template, checklist, assignment, submission, scoring, reports.
- VR Session (giai đoạn phù hợp)
  - VRSession, device registry, sync state (nếu có host control).

## 4. Chuẩn dữ liệu & entity chính (định hướng schema)
Các entity mức high-level (chi tiết schema sẽ được thiết kế ở giai đoạn DB design):
- User, Role, Permission, UserRole
- AuditEvent
- Course, Class, Group, Enrollment
- LabResource, LabSchedule, Allocation
- DigitalAsset, ModelAsset, AssetVersion, AssetMetadata, AssetAcl
- ImportJob, ImportArtifact
- SimulationJob, SimulationConfig, SimulationArtifact
- PracticeLab, PracticeTemplate, Checklist, ChecklistItem, Assignment, Submission, Score, Report
- Device, VRSession, VRInteractionLog

## 5. Hợp đồng API (high-level)

### 5.1. Nguyên tắc
- API theo module (REST/JSON) hoặc GraphQL; cần thống nhất 1 chuẩn.
- Tất cả endpoint yêu cầu auth; phân quyền theo role + scope (class/group/asset).
- Mọi thay đổi quan trọng phải ghi AuditEvent.
- Tải file qua signed URL/temporary token (không để public URL tĩnh).

### 5.2. Nhóm endpoint tối thiểu
- `/auth/*`: login/logout/refresh, profile
- `/roles`, `/permissions`: quản lý vai trò/quyền
- `/users`: CRUD user, lock/unlock, reset password
- `/courses`, `/classes`, `/groups`, `/enrollments`
- `/lab-resources`, `/lab-schedules`, `/allocations`, `/conflicts/check`
- `/assets` (digital/model), `/assets/{id}/versions`, `/assets/{id}/metadata`, `/assets/{id}/acl`
- `/imports`: tạo job import, trạng thái, artifact
- `/simulations`: tạo job mô phỏng, trạng thái, artifact, compare
- `/practices`: bài thực hành, templates, checklists, assignments, submissions, scoring, reports
- `/audit-events`: truy vấn, export

## 6. Import/Ingestion pipeline (2D/BIM/3D)

### 6.1. Mục tiêu pipeline
- Chuẩn hóa dữ liệu đầu vào đa định dạng về 1 hoặc vài “định dạng đích” để:
  - Viewer workstation hiển thị ổn định.
  - VR App load nhanh, có LOD/texture tối ưu.
  - Mô phỏng có đủ topology/material metadata.

### 6.2. Trạng thái job (gợi ý)
- `CREATED` → `VALIDATING` → `NORMALIZING` → `CONVERTING` → `PUBLISHING` → `DONE` hoặc `FAILED`

### 6.3. Artifact chuẩn
- Input file (bản gốc)
- Normalized metadata (layer/object map)
- Realtime package (ví dụ: GLB/optimized mesh + textures + manifest)
- Logs + warnings + checksum

## 7. Simulation pipeline (ANSYS/HPC hoặc tương đương)

### 7.1. Nguyên tắc
- Simulation chạy dạng job nền, tách khỏi request/response.
- Mỗi SimulationJob tham chiếu:
  - ModelAssetVersion + SimulationConfig + user/class context.
- Kết quả xuất thành artifact chuẩn để UI/VR hiển thị:
  - Heatmap textures/meshes, airflow particle/field, bảng chỉ số, ảnh/video.

### 7.2. Trạng thái job (gợi ý)
- `QUEUED` → `RUNNING` → `POST_PROCESSING` → `DONE` hoặc `FAILED`

### 7.3. So sánh A/B
- Compare service đọc artifact của nhiều job theo cùng “baseline config”, trả về:
  - Delta metrics + bộ ảnh/heatmap so sánh + phiên bản mô hình.

## 8. VR App / Teacher host

### 8.1. Chế độ kết nối
- Giai đoạn đầu: LAN discovery + connect host (theo Excel UC31).
- Mở rộng: nếu cần Internet, bổ sung relay/STUN/TURN hoặc dịch vụ networking riêng.

### 8.2. Điều khiển phiên học
- Teacher App tạo/điều khiển session (start/end).
- VR App join session, nhận resource manifest và state (scene, playback).
- Log VR (UC‑S6‑04): thời gian vào VR, scene, tương tác chính.

## 9. Security & Compliance
- RBAC/ABAC: phân quyền theo role + phạm vi lớp/nhóm/tài nguyên.
- Audit: bắt buộc trên các hành động quản trị và nghiệp vụ quan trọng.
- Storage: không public bucket; signed URL; hạn dùng; watermark nếu cần.
- Network: phân vùng VLAN cho thiết bị; hạn chế lateral movement.
- IPv6 readiness: kiểm tra thành phần có kết nối Internet, đảm bảo lộ trình IPv6.

## 10. Môi trường triển khai (Environments)
- DEV: phục vụ dev nội bộ.
- UAT: nghiệm thu nghiệp vụ với dữ liệu mẫu.
- PROD: vận hành thật tại lab.

Thiết lập tối thiểu:
- Database riêng theo môi trường.
- Storage namespace/bucket riêng theo môi trường.
- Logging/monitoring theo môi trường.

## 11. Kiểm thử & chất lượng (Definition of Done)
- Unit test cho logic quan trọng (xung đột lịch, phân quyền, scoring).
- Integration test cho API chính (auth, assets, scheduling, simulations, practices).
- E2E (web): luồng quản trị & luồng learner (tối thiểu).
- Test dữ liệu mẫu cho ingestion (bộ file chuẩn).
- Test job simulation (happy path + fail path + retry).
- Kiểm thử phân quyền bắt buộc (ma trận role × action).
- Tài liệu API và checklist triển khai cập nhật theo phiên bản.

## 12. Kế hoạch triển khai theo mốc (deliverables)
Tương ứng BA:
- Mốc 1: Identity/RBAC + Audit + Backup + Admin Web nền.
- Mốc 2: Course/Class/Group + Lab scheduling + phân bổ tài nguyên.
- Mốc 3: Asset library + metadata/version + search.
- Mốc 4: Ingestion 2D/BIM/3D + publish realtime package.
- Mốc 5: Walkthrough workstation/VR + export media.
- Mốc 6: Simulation + visualization.
- Mốc 7: Practice + checklist + scoring + dashboard/report.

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
