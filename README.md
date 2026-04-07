# 2A202600129_NgoVanLong_Lab1

**Họ và tên:** Ngô Văn Long  
**MSSV:** 2A202600129  
**Môn học:** AICB-P1 — AI Practical Competency Program, Phase 1  
**Bài:** Day 1 — LLM API Foundation

---

## Mô tả

Bài thực hành này xây dựng nền tảng làm việc với OpenAI API thông qua việc triển khai các hàm gọi API, so sánh mô hình, streaming chatbot, và xử lý lỗi với exponential backoff.

---

## Cấu trúc thư mục

```
2A202600129_NgoVanLong_Lab1/
├── README.md        # File này
├── exercises.md     # Câu trả lời cho các bài tập mở rộng
└── solution.py      # Code triển khai các task
```

---

## Các Task đã hoàn thành

### Phần 1 — Lập trình cốt lõi

| Task | Hàm | Mô tả |
|------|-----|-------|
| Task 1 | `call_openai()` | Gọi GPT-4o qua Chat Completions API, trả về nội dung phản hồi và latency |
| Task 2 | `call_openai_mini()` | Gọi GPT-4o-mini bằng cách tái sử dụng `call_openai()` với model khác |
| Task 3 | `compare_models()` | Gọi cả hai mô hình với cùng prompt, trả về dict so sánh kết quả và ước tính chi phí |
| Task 4 | `streaming_chatbot()` | Chatbot terminal có streaming token và lưu lịch sử 3 lượt gần nhất |

### Phần 2 — Bonus

| Task | Hàm | Mô tả |
|------|-----|-------|
| Bonus A | `retry_with_backoff()` | Thử lại hàm tối đa N lần với delay tăng theo cấp số nhân |
| Bonus B | `batch_compare()` | Chạy `compare_models()` trên danh sách nhiều prompt |
| Bonus C | `format_comparison_table()` | Định dạng kết quả batch thành bảng văn bản có thể đọc được |

---

## Yêu cầu

- Python 3.10+
- Thư viện: `openai`
- Biến môi trường: `OPENAI_API_KEY`

```bash
pip install openai
export OPENAI_API_KEY="your-api-key-here"
```

---

## Cách chạy

```bash
# Chạy thử nghiệm thủ công
python solution.py

# Chạy toàn bộ test
pytest tests/ -v
```

---

## Kết quả bài tập mở rộng (tóm tắt)

- **Bài 2.1 — Temperature:** Temperature thấp (0.0–0.5) cho phản hồi nhất quán, chính xác, phù hợp chatbot hỗ trợ khách hàng. Temperature cao (1.0–1.5) tạo ra nội dung đa dạng hơn nhưng kém ổn định.
- **Bài 2.2 — Chi phí:** GPT-4o đắt hơn GPT-4o-mini khoảng 16–17 lần (theo bảng giá token output). GPT-4o phù hợp tác vụ phức tạp, yêu cầu chất lượng cao; GPT-4o-mini phù hợp xử lý khối lượng lớn, tác vụ đơn giản.
- **Bài 2.3 — Streaming:** Streaming quan trọng cho chatbot và ứng dụng real-time; non-streaming phù hợp batch processing và tác vụ không cần phản hồi tức thì.
