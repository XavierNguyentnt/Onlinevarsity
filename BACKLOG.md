# Backlog tổng hợp (Epics/Stories) — Theo Use Case Excel + DOCX

## 1. Quy ước
- UC (Excel): UC1..UC38.
- UC‑S (DOCX): UC‑S1‑01..UC‑S6‑08.
- BMT: B (Bắt buộc), M (Mong muốn), T (Tùy chọn) theo DOCX.

## 2. Epics theo phân hệ

### 2.1. Admin Web

#### Epic AW-01 — Identity/RBAC/Audit nền
- Story AW-01.1: UC1 Đăng nhập Admin Web
- Story AW-01.2: UC2 Quản lý role/quyền
- Story AW-01.3: UC8 Kiểm soát truy cập theo phân quyền
- Story AW-01.4: UC7 Tra cứu/xuất audit log
- Story AW-01.5: UC‑S6‑01..UC‑S6‑04 Thu thập log học tập/mô phỏng/VR (phần xem/tra cứu)

#### Epic AW-02 — Quản lý người dùng (Excel + UC‑S1‑01)
- Story AW-02.1: UC3 Tạo user
- Story AW-02.2: UC4 Cập nhật user
- Story AW-02.3: UC5 Khóa/mở user
- Story AW-02.4: UC6 Reset mật khẩu
- Story AW-02.5: UC‑S1‑01 Quản lý người dùng (gộp điều kiện theo role + audit)

#### Epic AW-03 — Học phần/Lớp/Nhóm (UC‑S1‑02)
- Story AW-03.1: Tạo học phần
- Story AW-03.2: Tạo lớp/nhóm thực hành
- Story AW-03.3: Gán sinh viên vào lớp/nhóm
- Story AW-03.4: Đồng bộ/lấy dữ liệu từ LMS (nếu có)

#### Epic AW-04 — Lịch giảng dạy/Lịch Lab & điều phối tài nguyên (UC18–UC23, UC‑S1‑03)
- Story AW-04.1: UC18 Xem danh sách lịch
- Story AW-04.2: UC19 Thêm lịch
- Story AW-04.3: UC20 Sửa lịch
- Story AW-04.4: UC21 Xóa lịch
- Story AW-04.5: UC22 Tự cập nhật trạng thái lịch
- Story AW-04.6: UC23 Lọc lịch theo tiêu chí + export
- Story AW-04.7: UC‑S1‑03 Đăng ký ca học + phân bổ máy trạm/VR/màn hình + kiểm tra xung đột

#### Epic AW-05 — Học liệu số (UC14–UC17, UC‑S1‑05/06)
- Story AW-05.1: UC14 Danh sách bài giảng/học liệu
- Story AW-05.2: UC15 Tạo học liệu (upload multimedia + thumbnail + type + gán môn)
- Story AW-05.3: UC16 Sửa học liệu
- Story AW-05.4: UC17 Xóa học liệu
- Story AW-05.5: UC‑S1‑05 Quản lý phiên bản học liệu số (version, ẩn/hiện)
- Story AW-05.6: UC‑S1‑06 Tìm kiếm theo chủ đề/học phần/từ khóa/loại

#### Epic AW-06 — Tài nguyên mô hình 2D/BIM/3D (UC‑S2)
- Story AW-06.1 (B): UC‑S2‑01 Nhập dữ liệu 2D
- Story AW-06.2 (M): UC‑S2‑02 Nhập BIM/3D
- Story AW-06.3 (M): UC‑S2‑03 Chuẩn hóa mô hình
- Story AW-06.4 (M): UC‑S2‑04 Gán vật liệu & thuộc tính kỹ thuật
- Story AW-06.5 (T): UC‑S2‑05 Tạo bản mô phỏng & realtime
- Story AW-06.6 (B): UC‑S2‑06 Metadata mô hình
- Story AW-06.7 (M): UC‑S2‑07 Version mô hình

#### Epic AW-07 — Sao lưu/Phục hồi (UC9, UC‑S1‑07)
- Story AW-07.1: UC9 Sao lưu CSDL thủ công
- Story AW-07.2: UC‑S1‑07 Sao lưu định kỳ + phục hồi + log kết quả

---

### 2.2. Teacher App

#### Epic TA-01 — Đăng nhập & phiên làm việc (UC24–UC25)
- Story TA-01.1: UC24 Đăng nhập
- Story TA-01.2: UC25 Xác thực trước truy cập dữ liệu

#### Epic TA-02 — Vận hành buổi dạy VR (UC26–UC30)
- Story TA-02.1: UC26 Xem bài giảng trong ngày
- Story TA-02.2: UC27 Preload nội dung
- Story TA-02.3: UC28 Khởi chạy host
- Story TA-02.4: UC29 Bắt đầu bài giảng
- Story TA-02.5: UC30 Kết thúc/ngắt kết nối

#### Epic TA-03 — Bài thực hành & phân phối (UC‑S5)
- Story TA-03.1 (B): UC‑S5‑01 Tạo bài thực hành
- Story TA-03.2 (M): UC‑S5‑02 Tham số được phép thay đổi
- Story TA-03.3 (B): UC‑S5‑03 Checklist thực hành
- Story TA-03.4 (B): UC‑S5‑04 Template bài học
- Story TA-03.5 (B): UC‑S5‑05 Liên kết học liệu/case study
- Story TA-03.6 (B): UC‑S5‑06 Phân phối bài cho lớp/nhóm

#### Epic TA-04 — Mô phỏng & kết quả (UC‑S3, UC‑S4‑03/06)
- Story TA-04.1 (M): UC‑S3‑06 So sánh phương án A/B
- Story TA-04.2 (B): UC‑S3‑07 Lưu & gọi lại kết quả
- Story TA-04.3 (B): UC‑S4‑03 Dashboard trực quan
- Story TA-04.4 (M): UC‑S4‑06 Xuất ảnh/video

#### Epic TA-05 — Đánh giá & báo cáo (UC‑S6‑05..08)
- Story TA-05.1 (M): UC‑S6‑05 Đối chiếu checklist
- Story TA-05.2 (M): UC‑S6‑06 Tính điểm sơ bộ
- Story TA-05.3 (T): UC‑S6‑07 Dashboard giảng viên
- Story TA-05.4 (B): UC‑S6‑08 Xuất báo cáo đánh giá

---

### 2.3. VR App

#### Epic VR-01 — Kết nối & vai trò (UC31–UC32)
- Story VR-01.1: UC31 Quét LAN tìm host và kết nối
- Story VR-01.2: UC32 Chọn vai trò giảng viên bằng PIN

#### Epic VR-02 — Trải nghiệm nội dung (UC33–UC35, UC‑S4‑05)
- Story VR-02.1: UC33 Nhận multimedia
- Story VR-02.2: UC34 Xem video VR
- Story VR-02.3: UC35 Trải nghiệm mô hình 3D
- Story VR-02.4: UC‑S4‑05 Walkthrough trên VR

#### Epic VR-03 — Điều khiển playback (UC36–UC38)
- Story VR-03.1: UC36 Menu điều khiển
- Story VR-03.2: UC37 Play/Pause/Replay/Seek
- Story VR-03.3: UC38 Chuyển video

---

### 2.4. Learner Portal (Workstation/Web)

#### Epic LP-01 — Tra cứu học liệu (UC‑S1‑06)
- Story LP-01.1: Tìm kiếm theo chủ đề/học phần/từ khóa/loại
- Story LP-01.2: Trang chi tiết tài nguyên + quyền truy cập

#### Epic LP-02 — Mô phỏng (UC‑S3‑01..05)
- Story LP-02.1 (T): UC‑S3‑01 Mô phỏng ánh sáng tự nhiên
- Story LP-02.2 (M): UC‑S3‑02 Mô phỏng ánh sáng nhân tạo
- Story LP-02.3 (T): UC‑S3‑03 Mô phỏng nhiệt & bức xạ
- Story LP-02.4 (T): UC‑S3‑04 Mô phỏng thông gió
- Story LP-02.5 (M): UC‑S3‑05 Mô phỏng tiếng ồn

#### Epic LP-03 — Trực quan hóa & walkthrough (UC‑S4‑01/02/04)
- Story LP-03.1 (M): UC‑S4‑01 Heatmap
- Story LP-03.2 (T): UC‑S4‑02 Airflow
- Story LP-03.3 (M): UC‑S4‑04 Walkthrough workstation

## 3. Ưu tiên triển khai gợi ý (theo BMT)
- P0 (bắt buộc): toàn bộ UC‑S B + Excel core admin (UC1–UC9) + lịch (UC18–UC23) + upload nội dung (UC15) + VR connect tối thiểu (UC31).
- P1: nhóm M (import BIM/3D, chuẩn hóa nâng cao, vật liệu, heatmap cơ bản, so sánh A/B, log nâng cao).
- P2: nhóm T (mô phỏng nâng cao, airflow phức tạp, dashboard phân tích sâu, mở rộng internet/IoT).
