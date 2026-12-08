# StudyWell (PaceWell)

> **Hệ thống quản lý sức khỏe và tiến độ học tập cho sinh viên**  
> Dự án **GDG on Campus IU · Project 2026–2027 · Nhóm 6**

## 1. Giới thiệu dự án

Sinh viên thường quản lý việc học (lịch học, deadline) và sức khỏe (giờ ngủ, mức độ căng thẳng, thể chất) rời rạc, dễ dẫn đến học dồn, thiếu ngủ và kiệt sức (burnout).

**StudyWell** kết hợp dữ liệu học tập và check-in sức khỏe hằng ngày để:
- Tính toán **Điểm sẵn sàng học tập (Readiness Score)** theo thang 0–100.
- Cảnh báo sớm nguy cơ quá tải.
- Gợi ý điều chỉnh / dời lịch học hợp lý khi sức khỏe xuống thấp.

## 2. Tính năng cốt lõi

1. **Quản lý học tập & Mục tiêu (Goals):** Quản lý môn học, lịch học dạng lịch (Calendar), deadline theo độ khó/ưu tiên và mục tiêu điểm số/GPA.
2. **Theo dõi sức khỏe hằng ngày:** Check-in nhanh (giờ ngủ so với mục tiêu, mức độ stress, mệt mỏi thể chất) và thói quen rèn luyện.
3. **Đánh giá & Đề xuất thông minh:** Tính điểm sẵn sàng học tập, hiển thị biểu đồ tương quan và dùng thuật toán + AI (Gemini API / Qwen) gợi ý phân bổ lại phiên học.

## 3. Công nghệ dự kiến

| Mảng | Công nghệ |
| :--- | :--- |
| **Front-end** | React (HTML, CSS, JavaScript) |
| **Back-end & Logic** | Python (FastAPI) |
| **Database & Auth** | PostgreSQL / Supabase |
| **AI Assistant** | Gemini API (hoặc Qwen 2.5 3B) |
| **Quản lý mã nguồn** | Git & GitHub |

## 4. Thành viên Nhóm 6

| STT | Họ và tên | MSSV | Vai trò |
| :---: | :--- | :--- | :--- |
| 1 | Tạ Nguyễn Thiết Đính | MAMAIU25006 | Trưởng nhóm (`@Cod4Robo3`) |
| 2 | Trần Thị Hồng Nhung | ITCSIU26035 | Thành viên |
| 3 | Nguyễn Vũ Thanh Trúc | ITITIU25037 | Thành viên |
| 4 | Nguyễn Đức Anh | ITITIU26002 | Thành viên |

## 5. Quy trình làm việc với Git & GitHub

Nhóm sử dụng mô hình **2 nhánh chính + nhánh tính năng**:
- `main`: Nhánh ổn định nhất (dùng cho bản demo/chạy chính thức). **Không commit trực tiếp lên `main`.**
- `dev`: Nhánh tích hợp code hằng ngày của cả nhóm.
- Nhánh cá nhân: Tạo từ `dev` theo quy tắc `feat/<ten-tinh-nang>`, `fix/<ten-loi>`, `docs/<noi-dung>`.

Xem hướng dẫn từng bước tại [CONTRIBUTING.md](CONTRIBUTING.md).
