# Hướng dẫn đóng góp & làm việc nhóm (Contributing Guide)

Tài liệu này giúp các thành viên Nhóm 6 phối hợp trên GitHub an toàn và không bị đụng code của nhau.

## 1. Quy ước nhánh (Branching)

- **`main`**: Code ổn định để chạy Demo. Chỉ merge từ `dev` khi cả nhóm đã kiểm tra kỹ.
- **`dev`**: Nhánh phát triển chung. Mọi tính năng mới đều tách ra từ `dev` và gộp về `dev`.
- **Nhánh cá nhân**: Đặt tên theo định dạng `<loại>/<mô-tả-ngắn>` (viết thường, nối bằng dấu `-`):
  - `feat/login-page` — làm tính năng mới
  - `fix/readiness-score-bug` — sửa lỗi
  - `docs/setup-guide` — cập nhật tài liệu

## 2. Quy trình 5 bước khi làm một task mới

```bash
# Bước 1: Chuyển về nhánh dev và kéo code mới nhất về máy
git checkout dev
git pull origin dev

# Bước 2: Tạo nhánh mới cho task của bạn
git checkout -b feat/ten-task-cua-ban

# Bước 3: Code và lưu thay đổi (commit)
git add .
git commit -m "feat: mô tả ngắn gọn việc bạn vừa làm"

# Bước 4: Đẩy nhánh của bạn lên GitHub
git push -u origin feat/ten-task-cua-ban
```

**Bước 5:** Lên GitHub mở **Pull Request (PR)**:
- Chọn **base:** `dev` <- **compare:** `feat/ten-task-cua-ban`
- Điền thông tin theo mẫu PR có sẵn và gắn Reviewer là Trưởng nhóm (`@Cod4Robo3`) hoặc thành viên liên quan.

## 3. Quy ước đặt tên Commit ngắn gọn

- `feat: ...` — thêm tính năng mới (VD: `feat: tạo form check-in sức khỏe`)
- `fix: ...` — sửa lỗi (VD: `fix: sửa lỗi tính nhầm trọng số giấc ngủ`)
- `docs: ...` — chỉnh sửa tài liệu, README
- `style: ...` — chỉnh sửa giao diện CSS, format code
- `chore: ...` — cấu hình project, cài thư viện

## 4. Lưu ý quan trọng

- **Tuyệt đối không commit file `.env`** hay API key (Gemini, Supabase...) lên GitHub. Hãy dùng file `.env.example` để chia sẻ tên biến.
- Trước khi bắt đầu task mới, luôn chạy `git pull origin dev` để tránh xung đột code (merge conflict).
