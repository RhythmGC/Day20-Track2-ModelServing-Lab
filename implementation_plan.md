# Kế hoạch hoàn thành Lab Day 20 — Model Serving & Inference Optimization

Mục tiêu của bài lab là build và tune một inference stack sử dụng `llama.cpp` trên máy tính cá nhân, đo lường các metric (TTFT, TPOT, P50/P95/P99) và viết report (`REFLECTION.md`).

Bài lab gồm 4 phần (Track) chính cần hoàn thành để đạt 100 điểm, cùng với các track Bonus (tối đa 20 điểm). Dưới đây là kế hoạch chi tiết từng bước.

## User Review Required

> [!IMPORTANT]
> Bài lab này yêu cầu đo lường trên phần cứng thực tế của bạn (laptop/máy tính cá nhân). Do đó, trong quá trình thực hiện:
> 1. Một số command (ví dụ: load test, benchmark) có thể mất vài phút để chạy và sẽ tiêu tốn tài nguyên hệ thống (CPU/RAM/GPU).
> 2. Chúng ta sẽ cần tạo các ảnh chụp màn hình (screenshots) để lưu làm bằng chứng chấm điểm. Tôi có thể hỗ trợ chạy lệnh, nhưng bạn sẽ cần chụp màn hình console hoặc trình duyệt theo yêu cầu.

## Open Questions

> [!WARNING]
> Từ lịch sử trò chuyện gần đây, tôi thấy bạn đang dùng Linux và có GPU NVIDIA RTX 5070. Bạn có muốn cấu hình để lab này sử dụng GPU thông qua CUDA (offload) không, hay chỉ muốn chạy bằng CPU? Điều này sẽ ảnh hưởng đến kết quả `make setup` và phần bonus build từ source.

---

## Proposed Changes / Các bước thực hiện

### 1. Track 00-setup (Khởi tạo & Tải Model)
- **Mục tiêu**: Nhận diện phần cứng, cài đặt dependencies và tải LLM model phù hợp.
- **Hành động**:
  - Chạy lệnh `make probe` để tạo file `hardware.json`.
  - Chạy `make setup` để cài đặt thư viện (`llama-cpp-python` v.v.) và tải model về thư mục `models/`.
  - Kiểm tra xem file `models/active.json` đã được tạo và chứa đường dẫn model hợp lệ chưa.
- **Evidence cần lưu**:
  - Screenshot `submission/screenshots/01-hardware-probe.png` (hiển thị output của `make probe` và `hardware.json`).

### 2. Track 01-llama-cpp-quickstart (Benchmark Python)
- **Mục tiêu**: Chạy benchmark qua Python API để lấy baseline TTFT / TPOT.
- **Hành động**:
  - Chạy `make bench`. Lệnh này sẽ test 2 phiên bản quantization của model (Q4_K_M và Q2_K).
  - Thu thập kết quả gồm P50/P95/P99, TTFT và TPOT.
- **Evidence cần lưu**:
  - Kết quả được ghi vào file `benchmarks/01-quickstart-results.md`.

### 3. Track 02-llama-cpp-server (OpenAI-compat Server & Load Test)
- **Mục tiêu**: Chạy HTTP Server `llama-server` tương thích với API của OpenAI, xuất Prometheus metrics và chạy Load Test bằng Locust.
- **Hành động**:
  - Chạy server: `make serve &` (chạy ngầm).
  - Test server bằng lệnh curl: `make smoke`.
  - Chạy Load Test với 10 users: `make load-10`.
  - Chạy Load Test với 50 users: `make load-50`.
  - Thu thập metrics về KV Cache usage qua endpoint `/metrics`.
- **Evidence cần lưu**:
  - Screenshot `submission/screenshots/03-server-running.png` (log server + curl success).
  - Screenshot `submission/screenshots/04-locust-10.png` (Locust test 10 users).
  - Screenshot `submission/screenshots/05-locust-50.png` (Locust test 50 users).
  - File kết quả metric và báo cáo trong phần 3 của `REFLECTION.md`.

### 4. Track 03-milestone-integration (RAG Pipeline)
- **Mục tiêu**: Kết nối RAG pipeline vào llama-server.
- **Hành động**:
  - Chạy `make pipeline`. Script này sẽ chạy 3 example queries từ user qua mô hình Retrieval-Augmented Generation.
- **Evidence cần lưu**:
  - Copy/paste log output hoặc chụp ảnh màn hình terminal đưa vào phần 4 của `REFLECTION.md`.

### 5. Viết Báo Cáo (`REFLECTION.md`) & Xác nhận Submission
- **Mục tiêu**: Hoàn thiện báo cáo, đảm bảo toàn bộ repo hợp lệ.
- **Hành động**:
  - Điền đầy đủ thông tin vào file `submission/REFLECTION.md`.
  - Đặc biệt lưu ý trả lời kỹ Section 5: "The single change that mattered most" giải thích rõ tại sao sự thay đổi đó lại hiệu quả.
  - Chạy `make verify` để kiểm tra lần cuối, đảm bảo trả về `exit code 0`.

### 6. Track Bonus (Tùy chọn - Tối đa 20 điểm)
Vì bạn có GPU RTX, tôi đề xuất chúng ta làm phần Bonus **Build llama.cpp từ source** với backend CUDA và chạy một sweep test (ví dụ: `make sweep-gpu` hoặc `make sweep-batch`) để so sánh hiệu năng và đưa vào `REFLECTION.md`.

---

## Verification Plan

### Automated Tests
- Chạy `make smoke` để đảm bảo API hoạt động.
- Cuối cùng, chạy `make verify` tại root directory. Nếu log báo `[PASS]` tất cả các mục (exit code 0), bài lab đã sẵn sàng để push.

### Manual Verification
- Kiểm tra thủ công file `submission/REFLECTION.md` đảm bảo không còn placeholder template nào chưa được điền.
- Kiểm tra thư mục `submission/screenshots/` đã có đủ 4 file ảnh yêu cầu.
