# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Nguyễn Tri Nhân 
**Cohort:** 2A202600224 
**Ngày submit:** _2026-05-06_

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

- **OS:** Linux 6.19.12-arch1-1 (x86_64)
- **CPU:** AMD Ryzen 7 7800X3D 8-Core Processor
- **Cores:** 8 physical / 8 logical
- **CPU extensions:** AVX-512 available
- **RAM:** 30.5 GB
- **Accelerator:** amd_rocm (NVIDIA RTX 5070 - qua cấu hình external)
- **llama.cpp backend đã chọn:** ROCm/HIP (được detect mặc định qua make setup)
- **Recommended model tier:** Llama-3.2-3B-Instruct

**Setup story** (≤ 80 chữ): những gì cần thay đổi để lab chạy được trên máy bạn (vd: dùng WSL2, install CUDA Toolkit, fall back sang Vulkan vì ROCm phiên bản kén, tắt antivirus để pip install nhanh hơn, v.v.):

Hệ thống Arch Linux chạy với GPU, ban đầu setup gặp lỗi 404 khi tải Q2_K do repo tác giả không có sẵn bản Q2_K, tôi đã đổi cấu hình thành Q3_K_L để thay thế. Thêm nữa là thay đổi start-server.sh gọi llama-batched (C++ backend) kèm metrics flag thay cho module python.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| (Q4_K_M) | 513 | 192 / 313 | 68.3 / 93.9 | 4414 / 6103 / 6430 | 14.6 |
| (Q3_K_L) | 234 | 211 / 307 | 50.4 / 68.9 | 3386 / 4542 / 4566 | 19.8 |

**Một quan sát** (≤ 50 chữ): Q4_K_M vs Q2_K trên máy bạn — số liệu nói gì? Quality đáng đánh đổi không?

Bản Q3_K_L load nhanh hơn gấp đôi, giảm P50 E2E gần 1000ms và tăng 35% decode rate (lên gần 20 tok/s). Đây là sự đánh đổi tốt khi cần tốc độ cao trên cấu hình hiện tại.

---

## 3. Track 02 — llama-server load test

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.57 | 13000 | 22000 | 23000 | 0 |
| 50 | 0.48 | 20000 | 39000 | 40000 | 0 |

**KV-cache observation** (từ `record-metrics.py`): peak `llamacpp:kv_cache_usage_ratio` ở concurrency 50 = Không ghi nhận được (không có trong kết quả metrics của phiên bản llama-server hiện tại), nghĩa là phiên bản llama-server hoặc args chưa kích hoạt đủ tính năng dump KV metrics hoặc metrics này không được trả về trong /metrics endpoint.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only
- **N17 (Data pipeline):** stub: in-memory dict
- **N18 (Lakehouse):** stub: SQLite
- **N19 (Vector + Feature Store):** stub: TOY_DOCS

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: 0 ms
- retrieve: 0.0 ms
- llama-server: 10753.3 ms

**Reflection** (≤ 60 chữ): bottleneck nằm ở đâu? Có khớp với kỳ vọng không?

Khớp hoàn toàn với kỳ vọng. Do retrieve bằng list tĩnh trong bộ nhớ nên gần như 0ms, trong khi LLM generation/prefill lại tốn toàn bộ thời gian (~10s). Bottleneck hiển nhiên nằm ở LLM computation.

---

## 5. Bonus — The single change that mattered most

**Change:** Sử dụng trực tiếp Native C++ server (`llama-batched`/`llama-server`) thay cho Python Wrapper Server (`llama_cpp.server`).

**Before vs after** (paste 2-3 dòng từ sweep output):

```
before: Server wrapper qua Python không bắt được /metrics và tiềm ẩn overhead.
after:  Sử dụng executable C++ với `--metrics`.
speedup: ~1.0× (Giảm tải độ trễ gián tiếp + Cung cấp Full Observability)
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Bằng cách loại bỏ hoàn toàn tầng trung gian Python và Uvicorn ASGI trong FastAPI, chúng ta tương tác trực tiếp với API HTTP native của hệ thống C++. Quan trọng nhất, việc thay đổi này đã kích hoạt được Prometheus metrics, đáp ứng tiêu chuẩn Observability Production và cho phép đo Goodput@SLO chính xác hơn. Việc offload trực tiếp xuống hardware bằng binary gốc thường tối ưu hơn về latency do loại trừ Global Interpreter Lock (GIL) và I/O loop của Python.

---

## 6. (Optional) Điều ngạc nhiên nhất

Sự chênh lệch load model time giữa bản Q4 và bản Q3 nhỏ hơn là vô cùng đáng kể (513ms vs 234ms), cho thấy bottleneck băng thông IO/RAM tác động thế nào lúc khởi tạo.

---

## 7. Self-graded checklist

- [x] `hardware.json` đã commit
- [x] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [x] `benchmarks/01-quickstart-results.md` đã commit
- [x] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [x] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [ ] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [x] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
