# Constitution — Project Schedule Study

> Luật chung (bất di bất dịch) của dự án. Mọi file `spec.md`, `plan.md`, `tasks.md` và mã nguồn đều phải tuân theo các nguyên tắc này.

---

## 1. Mục tiêu dự án (Mission)
- Xây dựng ứng dụng lập lịch học cá nhân giúp cân bằng giữa **Ôn thi** và **Bài tập lớn / Project**, đồng thời tôn trọng các lịch cố định (đi học, đi dạy thêm, nghỉ ngơi, thời gian cá nhân).
- Ưu tiên **dùng được thật, dễ hiểu, bền sức** — phù hợp để dùng cho chính học kỳ mới và hoàn thiện làm project chính cho CV thực tập Software Engineering.

---

## 2. Nhịp độ & Kỷ luật phạm vi (Pace & Scope)
- **Nhịp độ bền sức:** ~3–4 tiếng/tuần trong học kỳ; ưu tiên điểm số và cuộc sống, được phép tạm dừng (*pause*) vào tuần cao điểm thi cử rồi quay lại nối tiếp dựa trên `spec.md` và `tasks.md`.
- **Làm từng phiên bản hoàn chỉnh (Iterative):**
  - **v0.5:** Bản siêu gọn chạy trên máy (lõi xếp lịch Greedy cơ bản) để kiểm chứng ý tưởng trên chính lịch thật của bạn.
  - **v1:** Web app hoàn chỉnh (FastAPI + SQLite + giao diện web cơ bản) chạy thông suốt từ đầu tới cuối.
  - **v2 (trong học kỳ SE / Lập trình nâng cao / OS):** Refactor với Strategy Pattern, nâng cấp lõi sang Google OR-Tools, chống *starvation*, giảm *context switching*, thêm nút xếp lại lịch (*Re-schedule*) + khoảng đệm dự phòng.
  - **v3 (cuối kỳ — Xác suất Thống kê & chuẩn CV):** Thống kê độ tin cậy từ lịch sử học, Export `.ics` (Google Calendar), Docker, CI chạy test tự động, và **Deploy** live.
- **Không phình phạm vi:** Chỉ làm đúng những gì đã chốt trong `spec.md` của phiên bản hiện tại.

---

## 3. Môi trường & Tech Stack
- **Python:** `3.13.5` (sử dụng môi trường ảo `.venv` riêng cho dự án).
- **Lõi xếp lịch (`scheduler/`):** Python thuần (v0.5–v1 dùng Greedy; v2 nâng cấp Google OR-Tools).
- **Backend (`backend/`):** FastAPI + SQLAlchemy + SQLite (dễ chuyển sang PostgreSQL khi deploy).
- **Frontend (`frontend/`):** React (Vite hoặc Next.js) + Tailwind CSS *(bắt đầu từ v1)*.
- **Testing:** `pytest`.

---

## 4. Quy ước ngôn ngữ, đặt tên & giải thích (Naming & Readability)
- **Ngôn ngữ:**
  - **Trong code** (tên file, biến, hàm, class, API): **100% Tiếng Anh**.
  - **Trong tài liệu làm việc** (`constitution.md`, `spec.md`, `tasks.md`) và **comment giải thích học tập**: **Tiếng Việt** (kèm thuật ngữ Tiếng Anh trong ngoặc khi cần).
  - **`README.md` bản nộp CV:** Tiếng Anh (hoặc song ngữ Anh–Việt).
- **Quy chuẩn đặt tên biến & hàm:**
  - Python dùng `snake_case` cho biến/hàm (`exam_deadline`, `available_hours`), `PascalCase` cho class (`StudyTask`, `ScheduleBlock`), `UPPER_CASE` cho hằng số (`MAX_DAILY_HOURS`).
  - JavaScript/TypeScript dùng `camelCase` cho biến/hàm, `PascalCase` cho component.
  - **Cấm đặt tên vô nghĩa** (`a`, `b`, `x1`, `temp`, `data2`). Tên biến phải tự nói lên ý nghĩa và đơn vị nếu có (vd: `estimated_hours`, `duration_minutes`).
- **Bắt buộc giải thích ý nghĩa:** Mọi class, cấu trúc dữ liệu, hàm lõi và biến quan trọng trong `scheduler/` và `backend/` phải có docstring/comment ngắn giải thích ý nghĩa bằng tiếng Việt dễ hiểu để chủ dự án luôn nắm 100% luồng chạy.

---

## 5. Ranh giới kiến trúc (Architecture Boundaries)
- **Tách bạch 3 lớp:**
  1. `scheduler/` — Python thuần, **tuyệt đối không** import FastAPI hay Database.
  2. `backend/` — Quản lý API, kiểm tra dữ liệu đầu vào (Pydantic), lưu/đọc Database và gọi `scheduler/`.
  3. `frontend/` — Chỉ hiển thị giao diện và gọi API, không chứa logic xếp lịch.

---

## 6. Chất lượng, Xử lý lỗi & Kiểm thử (Quality & Testing)
- Mọi tính năng mới ở `scheduler/` và `backend/` đều phải có test tự động gồm cả **trường hợp bình thường** và **trường hợp biên/lỗi** (*edge cases*).
- Khi lịch quá tải không thể xếp kịp deadline, hệ thống **không bao giờ crash**, mà phải trả về thông báo rõ ràng (thiếu bao nhiêu giờ, việc nào đang xung đột).

---

## 7. Quy tắc phối hợp Bạn ↔ AI (Human-in-the-Loop)
- **Spec trước, Code sau:** Chưa duyệt `spec.md` và `tasks.md` thì chưa viết code.
- **Chia nhỏ từng bước:** Mỗi lần chỉ làm **1 task nhỏ (1–2 file)**; luôn giải thích rõ thay đổi để bạn đọc hiểu 100%.
- **Không dùng từ ngữ hàn lâm khi không cần thiết:** Mọi logic/công thức phải diễn đạt được bằng tiếng Việt đời thường.
