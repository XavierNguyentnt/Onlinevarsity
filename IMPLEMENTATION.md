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

