# Tài liệu BA (Business Analysis) — Dự án 3DArt / Onlinevarsity (5 Phòng Lab)

## 1. Mục tiêu
- Xây dựng hệ thống quản trị học liệu số và mô phỏng 3D/VR phục vụ đào tạo và vận hành thực hành tại mô hình 5 phòng Lab.
- Hỗ trợ vòng đời học liệu/mô hình: nhập liệu, chuẩn hóa, quản lý metadata & phiên bản, phân quyền, phân phối cho lớp/nhóm.
- Hỗ trợ thực hành/mô phỏng: thiết lập tham số, chạy mô phỏng, trực quan hóa kết quả, walkthrough workstation/VR, lưu kết quả, đánh giá theo checklist và xuất báo cáo.
- Sẵn sàng tích hợp với LMS/Kho học liệu số thông qua API, sẵn sàng vận hành mạng nội bộ và mở rộng Internet khi được cho phép.

## 2. Tài liệu nguồn
- `d:\3DArt\Onlinevarsity\1.Dự toán phần mềm 26.04.09.xlsx` (38 use case theo 3 phân hệ: quản trị, giảng dạy, VR học tập).
- `d:\3DArt\Onlinevarsity\BCNCKT_5PhongLab_HAU(0642026)_3Dart v1.docx` (42 use case UC‑S1..UC‑S6 + yêu cầu hạ tầng + yêu cầu phi chức năng).

## 3. Phạm vi hệ thống (System Scope)
Hệ thống được bóc theo 4 phân hệ triển khai:
- Admin Web: quản trị hệ thống, người dùng, học phần/lớp/lịch lab, tài nguyên, học liệu/mô hình, log/backup, cấu hình.
- Teacher App: công cụ nghiệp vụ giảng viên để tạo bài thực hành, checklist/template, phân phối bài cho lớp/nhóm, xem dashboard/báo cáo, điều khiển buổi học VR (host).
- Learner Portal (Workstation/Web): giao diện cho sinh viên/học viên để tra cứu học liệu, chạy mô phỏng, walkthrough trên máy trạm, xem trực quan hóa kết quả, theo dõi tiến độ.
- VR App (Unity): ứng dụng VR để walkthrough VR, xem video VR/mô hình 3D, tương tác theo bài thực hành, nhận điều khiển từ host.

## 4. Actors & Vai trò
- Quản trị hệ thống (Super Admin/Admin): tạo/quản lý tài khoản, phân quyền, cấu hình hệ thống, log/backup.
- Giảng viên: tạo học phần/lớp/nhóm, tạo bài thực hành, thiết lập tham số cho phép, checklist, phân phối bài, đánh giá và báo cáo.
- Sinh viên/Học viên: tra cứu học liệu, thực hiện mô phỏng/bài thực hành, walkthrough workstation/VR.
- Kỹ thuật viên Lab: điều phối ca thực hành, tài nguyên lab, nhập liệu 2D/BIM/3D, chuẩn hóa mô hình.
- Nhóm nghiên cứu: khai thác dữ liệu, quản lý phiên bản mô hình, chuyên đề nghiên cứu.
- Hệ thống LMS/Kho học liệu số (external): trao đổi metadata & học liệu qua API.
- Thiết bị IoT (external, mở rộng): cung cấp dữ liệu tham chiếu môi trường.

## 5. Danh mục Use Case (tổng hợp)

### 5.1. Use case theo file Excel (38 UC)
Admin Web (UC1–UC23):
- UC1 Đăng nhập hệ thống quản trị
- UC2 Phân quyền theo vai trò
- UC3 Tạo mới tài khoản người dùng
- UC4 Cập nhật thông tin tài khoản
- UC5 Khóa/mở khóa tài khoản
- UC6 Đặt lại mật khẩu tài khoản
- UC7 Quản lý nhật ký thao tác quản trị (Log)
- UC8 Kiểm soát quyền truy cập theo phân quyền
- UC9 Sao lưu CSDL
- UC10–UC13 Quản lý môn học (xem/thêm/sửa/xóa)
- UC14–UC17 Quản lý bài giảng (xem/thêm/sửa/xóa)
- UC18–UC23 Quản lý lịch giảng dạy (xem/thêm/sửa/xóa/cập nhật trạng thái/lọc)

Teacher App (UC24–UC30):
- UC24–UC25 Đăng nhập & xác thực
- UC26 Xem danh sách bài giảng trong ngày
- UC27 Tải nội dung bài giảng (preload) về máy
- UC28–UC30 Khởi chạy host, bắt đầu bài giảng, kết thúc/ngắt kết nối

VR App (UC31–UC38):
- UC31 Kết nối bài giảng (quét LAN tìm host)
- UC32 Chọn vai trò giảng viên bằng PIN
- UC33–UC35 Nhận multimedia / xem video VR / trải nghiệm mô hình 3D
- UC36–UC38 Menu điều khiển / điều khiển video / chuyển video

### 5.2. Use case theo file DOCX (42 UC‑S)
Nhóm UC‑S1 (Nền tảng & quản trị):
- UC‑S1‑01 Quản lý người dùng
- UC‑S1‑02 Quản lý học phần/lớp học
- UC‑S1‑03 Quản lý lịch sử dụng Lab
- UC‑S1‑04 Phân quyền tài nguyên
- UC‑S1‑05 Quản lý học liệu số
- UC‑S1‑06 Tìm kiếm & tra cứu học liệu
- UC‑S1‑07 Nhật ký hệ thống & sao lưu

Nhóm UC‑S2 (Dữ liệu 2D/3D/BIM):
- UC‑S2‑01 Nhập dữ liệu 2D (DWG/DXF/PDF)
- UC‑S2‑02 Nhập mô hình BIM/3D (IFC/RVT/FBX/OBJ/GLB)
- UC‑S2‑03 Chuẩn hóa mô hình (lớp dữ liệu, tên đối tượng, topology)
- UC‑S2‑04 Gán vật liệu & thuộc tính kỹ thuật
- UC‑S2‑05 Tạo mô hình phục vụ mô phỏng & realtime
- UC‑S2‑06 Quản lý metadata mô hình
- UC‑S2‑07 Quản lý phiên bản mô hình

Nhóm UC‑S3 (Mô phỏng):
- UC‑S3‑01 Mô phỏng ánh sáng tự nhiên
- UC‑S3‑02 Mô phỏng ánh sáng nhân tạo
- UC‑S3‑03 Mô phỏng nhiệt & bức xạ
- UC‑S3‑04 Mô phỏng thông gió
- UC‑S3‑05 Mô phỏng tiếng ồn
- UC‑S3‑06 So sánh phương án A/B
- UC‑S3‑07 Lưu & gọi lại kết quả mô phỏng

Nhóm UC‑S4 (Trực quan hóa & trải nghiệm):
- UC‑S4‑01 Hiển thị heatmap
- UC‑S4‑02 Hiển thị airflow
- UC‑S4‑03 Dashboard trực quan
- UC‑S4‑04 Walkthrough trên máy trạm
- UC‑S4‑05 Walkthrough trên VR
- UC‑S4‑06 Xuất ảnh & video

Nhóm UC‑S5 (Bài thực hành):
- UC‑S5‑01 Tạo bài thực hành
- UC‑S5‑02 Khai báo tham số được phép thay đổi
- UC‑S5‑03 Thiết lập checklist thực hành
- UC‑S5‑04 Tạo template bài học
- UC‑S5‑05 Liên kết bài học với học liệu
- UC‑S5‑06 Phân phối bài thực hành cho lớp

Nhóm UC‑S6 (Logging & đánh giá):
- UC‑S6‑01 Ghi log đăng nhập & thời gian học
- UC‑S6‑02 Ghi log thao tác người dùng
- UC‑S6‑03 Ghi log mô phỏng
- UC‑S6‑04 Ghi log trải nghiệm VR
- UC‑S6‑05 Đối chiếu checklist thực hành
- UC‑S6‑06 Tính điểm sơ bộ
- UC‑S6‑07 Dashboard giảng viên
- UC‑S6‑08 Xuất báo cáo đánh giá

## 6. Luồng nghiệp vụ chính (Business Flows)

### 6.1. Luồng A — Quản trị vận hành nền tảng
- Quản trị hệ thống đăng nhập (UC1), phân quyền theo vai trò (UC2/UC8).
- Quản trị người dùng (UC3–UC6, UC‑S1‑01).
- Thiết lập lịch lab và điều phối tài nguyên (UC18–UC23, UC‑S1‑02/03).
- Thiết lập phân quyền tài nguyên theo lớp/role (UC‑S1‑04).
- Vận hành log/audit và sao lưu (UC7/UC9, UC‑S1‑07, UC‑S6‑01..04).

### 6.2. Luồng B — Chuẩn bị học liệu/mô hình
- Giảng viên/kỹ thuật viên tải lên học liệu số (UC15, UC‑S1‑05).
- Kỹ thuật viên nhập dữ liệu 2D/BIM/3D và chuẩn hóa (UC‑S2‑01..03).
- Quản trị/giảng viên quản lý metadata + phiên bản (UC‑S2‑06/07) và publish tài nguyên theo phân quyền (UC‑S1‑04).

### 6.3. Luồng C — Thực hành/mô phỏng & đánh giá
- Giảng viên tạo bài thực hành (UC‑S5‑01), cấu hình tham số được phép (UC‑S5‑02), checklist (UC‑S5‑03), liên kết học liệu (UC‑S5‑05), phân phối bài (UC‑S5‑06).
- Người học thực hiện walkthrough workstation/VR (UC‑S4‑04/05, UC33–UC35) và/hoặc chạy mô phỏng (UC‑S3‑01..05).
- Hệ thống lưu kết quả mô phỏng (UC‑S3‑07), cho phép so sánh A/B (UC‑S3‑06), hiển thị heatmap/airflow/dashboard (UC‑S4‑01..03).
- Hệ thống ghi log học tập/mô phỏng/VR (UC‑S6‑01..04).
- Giảng viên đối chiếu checklist (UC‑S6‑05), tính điểm sơ bộ (UC‑S6‑06), xem dashboard & xuất báo cáo (UC‑S6‑07/08).

## 7. Yêu cầu chức năng (Functional Requirements) theo module

### 7.1. Identity & Access
- FR-IA-01: Đăng nhập bằng tài khoản/mật khẩu cho Admin Web (UC1) và Teacher App (UC24).
- FR-IA-02: Phân quyền theo vai trò, kiểm soát quyền truy cập theo chức năng/màn hình/API (UC2/UC8).
- FR-IA-03: Quản lý vòng đời tài khoản: tạo/sửa/khóa/reset (UC3–UC6).
- FR-IA-04: Ghi audit cho các hành động quan trọng (UC7, UC‑S6‑01..04).

### 7.2. Quản lý Học phần/Lớp/Lab Scheduling
- FR-CL-01: Tạo học phần, lớp học, nhóm thực hành, gán sinh viên (UC‑S1‑02).
- FR-CL-02: Đăng ký ca học, điều phối máy trạm/VR/màn hình, theo dõi trạng thái ca (UC‑S1‑03, UC18–UC23).
- FR-CL-03: Bộ quy tắc kiểm tra xung đột (tài nguyên/giảng viên/nhóm) khi tạo/sửa lịch.

### 7.3. Học liệu số & tài nguyên
- FR-AS-01: Quản lý học liệu số: tải lên/cập nhật/ẩn-hiện, quản lý phiên bản (UC‑S1‑05, UC15–UC17).
- FR-AS-02: Phân quyền học liệu/mô hình/scenario theo role và lớp (UC‑S1‑04).
- FR-AS-03: Tìm kiếm theo chủ đề/học phần/từ khóa/loại dữ liệu (UC‑S1‑06).

### 7.4. Dữ liệu 2D/BIM/3D & mô hình
- FR-MD-01: Nhập dữ liệu 2D (DWG/DXF/PDF) và khởi tạo hồ sơ dữ liệu (UC‑S2‑01).
- FR-MD-02: Nhập BIM/3D (IFC/RVT/FBX/OBJ/GLB) và kiểm tra cấu trúc (UC‑S2‑02).
- FR-MD-03: Chuẩn hóa mô hình (naming/layers/topology) (UC‑S2‑03).
- FR-MD-04: Gán vật liệu & thuộc tính kỹ thuật (UC‑S2‑04).
- FR-MD-05: Chuyển mô hình sang bản phục vụ mô phỏng và realtime (UC‑S2‑05).
- FR-MD-06: Quản lý metadata & phiên bản mô hình (UC‑S2‑06/07).

### 7.5. Mô phỏng & trực quan hóa
- FR-SIM-01: Thiết lập tham số theo từng loại mô phỏng (UC‑S3‑01..05).
- FR-SIM-02: Lưu cấu hình/kết quả/ảnh/video/bảng tham số và gọi lại (UC‑S3‑07).
- FR-SIM-03: So sánh 2+ phương án với cùng bộ tham số (UC‑S3‑06).
- FR-VIS-01: Hiển thị heatmap/airflow/dashboard (UC‑S4‑01..03).
- FR-VIS-02: Walkthrough workstation/VR (UC‑S4‑04/05) và xuất ảnh/video (UC‑S4‑06).

### 7.6. Bài thực hành & đánh giá
- FR-PR-01: Tạo bài thực hành, mục tiêu, mô hình, dữ liệu, lịch thực hiện (UC‑S5‑01).
- FR-PR-02: Khai báo tham số được phép thay đổi (UC‑S5‑02).
- FR-PR-03: Checklist thực hành (UC‑S5‑03) và đối chiếu checklist (UC‑S6‑05).
- FR-PR-04: Template bài học và tái sử dụng (UC‑S5‑04).
- FR-PR-05: Liên kết bài học với học liệu/case study/đồ án mẫu (UC‑S5‑05).
- FR-PR-06: Phân phối bài cho lớp/nhóm, thời hạn và quyền truy cập (UC‑S5‑06).
- FR-PR-07: Tính điểm sơ bộ + dashboard giảng viên + xuất báo cáo (UC‑S6‑06..08).

## 8. Quy tắc nghiệp vụ (Business Rules)
- BR-01 (Phân quyền): Người dùng chỉ xem/ tải/ chạy mô phỏng đối với tài nguyên thuộc phạm vi role + lớp/nhóm được gán.
- BR-02 (Điều phối tài nguyên): Một tài nguyên (máy trạm/VR/màn hình) không được phân bổ đồng thời cho hai ca trùng thời gian (theo quy tắc xung đột).
- BR-03 (Phiên bản mô hình): Mọi kết quả mô phỏng/bài thực hành phải tham chiếu rõ phiên bản mô hình và cấu hình tham số.
- BR-04 (Audit): Các hành động quan trọng phải ghi nhận người thực hiện, thời điểm, đối tượng tác động và kết quả.
- BR-05 (Xuất dữ liệu): Xuất báo cáo/log phải tuân thủ phân quyền và hạn chế lộ dữ liệu nhạy cảm.

## 9. Yêu cầu dữ liệu (High-level Data)
- User, Role, Permission, Session, AuditEvent
- Course/Học phần, Class/Lớp, Group/Nhóm, Enrollment/Gán sinh viên
- LabResource (máy trạm/VR/màn hình), LabSchedule/Ca học, Allocation/Phân bổ
- DigitalAsset (video/tài liệu), ModelAsset (3D/BIM), Metadata, Version
- PracticeLab (bài thực hành), Template, Checklist, Assignment (giao bài), Submission/Result
- SimulationJob, SimulationConfig, SimulationArtifact (heatmap/airflow/images/video/tables)
- Device (VR/Workstation), VRSession, VRInteractionLog

## 10. Yêu cầu phi chức năng (NFR)
Tổng hợp theo DOCX:
- NFR-SEC: Xác thực, phân quyền chặt chẽ; ghi nhật ký truy cập; bảo vệ dữ liệu; sao lưu/phục hồi; hạn chế truy cập trái phép.
- NFR-PERF: Tra cứu/mở học liệu/gọi bài thực hành trong thời gian phù hợp; phiên mô phỏng ổn định trong giờ lab.
- NFR-UX: Giao diện tiếng Việt, rõ ràng, quy trình thao tác ngắn gọn; có trợ giúp cơ bản.
- NFR-INTEGRATION: Cho phép tích hợp với LMS/kho học liệu qua API.
- NFR-AVAIL: Vận hành ổn định; backup định kỳ; có phương án khôi phục khi lỗi.
- NFR-SCALE: Mở rộng học phần, người dùng, thiết bị, thư viện dữ liệu, nguồn IoT mà không thay đổi kiến trúc tổng thể.
- NFR-IPV6: Thành phần có kết nối Internet phải có lộ trình sẵn sàng IPv6.
- NFR-TRACE: Lưu vết các hoạt động quan trọng (đăng nhập, cập nhật học liệu, tạo kịch bản mô phỏng, giao bài, kết xuất dữ liệu, sao lưu).

## 11. Tiêu chí nghiệm thu (Acceptance)
- AC-01: Hoàn thành các use case B (Bắt buộc) trong Excel và DOCX.
- AC-02: Phân quyền & audit hoạt động đúng trên toàn hệ thống.
- AC-03: Lịch lab và điều phối tài nguyên phát hiện xung đột chính xác theo quy tắc đã chốt.
- AC-04: Quản lý học liệu/mô hình có metadata + phiên bản; truy xuất tài nguyên đúng phân quyền.
- AC-05: Ít nhất một kịch bản thực hành end‑to‑end: giao bài → thực hiện → lưu log → đối chiếu checklist → tính điểm → xuất báo cáo.

## 12. Ngoài phạm vi (Out of Scope) ở giai đoạn nền
- Thương mại hóa (thanh toán, bán khóa học) nếu không có yêu cầu chính thức.
- Mạng VR realtime nhiều người qua Internet nếu chưa có yêu cầu kỹ thuật/chính sách cho phép.
- AI nâng cao (tự động tạo bài/auto‑grading hoàn toàn) nếu chưa có yêu cầu chính thức.

## 13. Rủi ro & biện pháp
- RISK-01: Độ phức tạp import BIM/3D và chuẩn hóa dữ liệu không đồng nhất → chuẩn hóa quy trình ingestion + định nghĩa format đích + bộ test dữ liệu mẫu.
- RISK-02: Tích hợp mô phỏng (ANSYS/HPC) phụ thuộc license và môi trường → tách thành job runner độc lập + giao thức artifact chuẩn.
- RISK-03: Tải tài nguyên lớn (VR/3D) gây nghẽn mạng nội bộ → dùng storage tập trung + caching + quy hoạch VLAN/Wi‑Fi + giới hạn đồng thời theo ca.
- RISK-04: Yêu cầu an toàn thông tin/audit bị thiếu sót → chuẩn event schema ngay từ đầu + kiểm thử phân quyền bắt buộc.
