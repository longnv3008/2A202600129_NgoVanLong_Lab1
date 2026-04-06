# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Một sự thật thú vị về Việt Nam là đất nước này là nơi sản xuất hạt tiêu lớn nhất thế giới. Mặc dù diện tích canh tác không lớn so với các nước khác, nhưng nhờ vào điều kiện khí hậu và thổ nhưỡng thuận lợi, Việt Nam đã vươn lên chiếm lĩnh thị trường và trở thành quốc gia xuất khẩu hạt tiêu hàng đầu, đóng góp khoảng 40-50% sản lượng hạt tiêu toàn cầu. Hạt tiêu từ Việt Nam nổi tiếng với chất lượng cao và được xuất khẩu đi khắp thế giới.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Khi cấu hình mô hình ngôn ngữ cho một chatbot hỗ trợ khách hàng, việc đặt giá trị temperature là rất quan trọng để điều chỉnh mức độ sáng tạo và đa dạng của các câu trả lời. Thông thường, temperature được đặt ở mức thấp, khoảng 0.2 đến 0.5, vì những lý do sau:

1. **Độ chính xác và nhất quán**: Một giá trị temperature thấp giúp tạo ra các câu trả lời chính xác và nhất quán hơn, điều này rất quan trọng trong việc cung cấp thông tin rõ ràng và tránh gây nhầm lẫn cho khách hàng.

2. **Tính chuyên nghiệp**: Khi phục vụ khách hàng, cần đảm bảo rằng các phản hồi phải chuyên nghiệp và đáng tin cậy, nhất là trong các lĩnh vực cần độ tin cậy cao như y tế, pháp lý, hoặc kỹ thuật.

3. **Giảm thiểu rủi ro**: Với temperature thấp, mô hình ít có khả năng tạo ra các phản hồi bất ngờ hoặc không phù hợp, giúp giảm thiểu rủi ro gây ra những tình huống khó xử với khách hàng.

Tuy nhiên, nếu chatbot cần giải quyết các câu hỏi mở hoặc sáng tạo, có thể cân nhắc tăng temperature chút ít để mang lại trải nghiệm phong phú hơn.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Để đưa ra ước tính về chi phí giữa GPT-4o và GPT-4o-mini cho một workload cụ thể, cần xem xét một số yếu tố cơ bản:

1. **Kích thước mô hình**: GPT-4o, nếu hiểu là một biến thể đầy đủ của GPT-4, có thể có nhiều tham số hơn so với GPT-4o-mini. Nhiều tham số hơn thường dẫn đến chi phí tính toán cao hơn.

2. **Hiệu suất tính toán**: Mô hình lớn hơn thường yêu cầu nhiều tài nguyên tính toán (CPU/GPU) hơn. Điều này có thể làm tăng chi phí vận hành do nhu cầu về phần cứng hoặc thời gian xử lý.

3. **Tốc độ và thời gian thực thi**: Với cùng một workload, GPT-4o có thể chậm hơn do khối lượng tính toán cao hơn, dẫn đến chi phí cao do thời gian chạy lâu hơn.

4. **Chi phí tiêu thụ năng lượng**: Mô hình lớn hơn có xu hướng tiêu thụ nhiều năng lượng hơn, dẫn đến chi phí vận hành cao hơn.

Nếu không có thông tin chi tiết cụ thể về số lượng và độ phức tạp của các tham số hay cấu hình hệ thống, rất khó để đưa ra một con số chính xác. Tuy nhiên, có thể dự đoán rằng GPT-4o có thể đắt hơn GPT-4o-mini từ 2 đến 10 lần, tùy thuộc vào sự chênh lệch về kích thước và tối ưu hóa của hai mô hình này. Điều này chỉ là một ước tính sơ bộ và chi tiết cụ thể nên được tham khảo từ tài liệu kỹ thuật hoặc nhà cung cấp dịch vụ cụ thể để có số liệu chính xác hơn.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> **Trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng:**

Trong một ứng dụng yêu cầu đầu ra có độ chính xác và chất lượng tối đa, như dịch thuật ngữ pháp quan trọng hoặc tạo ra nội dung sáng tạo cao cấp cho các chiến dịch quảng cáo, GPT-4o có thể là lựa chọn tốt hơn. Trong các tình huống này, khả năng xử lý ngôn ngữ tự nhiên của mô hình lớn, với khả năng hiểu ngữ cảnh và tạo ra văn bản phức tạp hơn, có thể tạo ra sự khác biệt lớn về mặt chất lượng và tác động. Chẳng hạn, trong một công ty quảng cáo quản lý chiến dịch cho một thương hiệu lớn, nội dung cần phải không những chính xác mà còn cần mang lại sự hấp dẫn và thuyết phục tối ưu, điều mà mô hình lớn hơn có thể hỗ trợ tốt hơn.

**Trường hợp mà GPT-4o-mini là lựa chọn tốt hơn:**

Khi xung quanh những nhiệm vụ đơn giản, yêu cầu xử lý những tác vụ có độ phức tạp thấp như trả lời câu hỏi thường gặp (FAQ) trên trang web hoặc trong ứng dụng chăm sóc khách hàng, GPT-4o-mini có thể là lựa chọn hiệu quả hơn. Chi phí và thời gian xử lý thấp hơn mô hình nhỏ hơn giúp doanh nghiệp tối ưu hóa chi phí và xử lý khối lượng lớn câu hỏi mà không cần độ chính xác hoặc sáng tạo cao. Trong môi trường ứng dụng như dịch vụ khách hàng cho một doanh nghiệp nhỏ hay trung bình, nơi phần lớn các yêu cầu liên quan đến thông tin cơ bản, sử dụng GPT-4o-mini có thể đủ tốt và tiết kiệm chi phí.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming và non-streaming đều có những ưu và nhược điểm riêng, tùy thuộc vào ngữ cảnh và mục đích sử dụng. Dưới đây là các trường hợp cụ thể mà mỗi phương pháp có thể phù hợp nhất:

**Streaming:**

1. **Trải nghiệm thời gian thực**: Streaming rất quan trọng cho các ứng dụng cần cung cấp dữ liệu gần như ngay lập tức sau khi nhận được yêu cầu, chẳng hạn như:

   - **Chatbots**: Khách hàng khi giao tiếp với chatbot mong muốn có phản hồi ngay lập tức. Streaming giúp cung cấp phản hồi một cách liên tục, làm cho trải nghiệm trò chuyện trở nên tự nhiên hơn.

   - **Truyền hình trực tiếp và trò chuyện video**: Các sự kiện phát sóng trực tiếp hoặc các platform video call cần streaming để đảm bảo rằng các khung hình và âm thanh được truyền tải gần như đồng thời với sự kiện đang diễn ra.

   - **Phân tích dữ liệu trực tuyến (real-time analytics)**: Các hệ thống theo dõi gian lận hoặc phân tích tài chính yêu cầu phân tích và phản hồi nhanh chóng.

2. **Khả năng xử lý dữ liệu liên tục**: Trong các hệ thống cần xử lý một lượng lớn dữ liệu theo dòng chảy không ngừng, streaming cho phép xử lý dữ liệu ngay khi chúng đến, giảm thiểu sự trì hoãn.

**Non-streaming:**

1. **Xử lý hàng loạt (batch processing)**: Non-streaming phù hợp cho các tác vụ không yêu cầu phản hồi tức thì và có thể xử lý theo lô, chẳng hạn như:

   - **Báo cáo cuối ngày**: Các công ty thường tổng hợp và phân tích dữ liệu vào cuối ngày cho báo cáo tài chính hoặc quản lý, nơi mà độ trễ không phải vấn đề.
   
   - **Xử lý dữ liệu lớn**: Trong nhiều trường hợp, xử lý dữ liệu khối lượng lớn theo lô có thể hiệu quả và tiết kiệm tài nguyên hơn so với xử lý luồng.

2. **Độ phức tạp tính toán cao**: Đối với các tác vụ yêu cầu nhiều thời gian xử lý, như huấn luyện mô hình machine learning hoặc phân tích dữ liệu phức tạp, non-streaming thường phù hợp hơn vì hệ thống có thể tập trung tài nguyên xử lý toàn bộ dữ liệu trong một đợt.

Trong thực tế, lựa chọn giữa streaming và non-streaming sẽ phụ thuộc nhiều vào yêu cầu đặc thù của ứng dụng và hạ tầng kỹ thuật sẵn có. Việc xem xét cẩn thận đâu là ưu tiên và yêu cầu của hệ thống sẽ giúp định hình chiến lược phù hợp nhất.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
