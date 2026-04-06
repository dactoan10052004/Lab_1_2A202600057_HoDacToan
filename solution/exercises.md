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
> Khi giá trị temperature tăng dần, tính ngẫu nhiên và sự đa dạng trong câu trả lời của mô hình cũng tăng theo. Ở mức nhiệt độ thấp (0.0 và 0.5), mô hình đưa ra câu trả lời mang tính an toàn, xác suất cao và tập trung vào một chủ đề nhất định (ví dụ hang Sơn Đoòng). Tuy nhiên, khi tăng lên mức cao hơn (1.0 và 1.5), mô hình bắt đầu có sự linh hoạt, đổi mới sang các chủ đề khác biệt (ví dụ như văn hóa xuất khẩu cà phê) hoặc thay đổi hoàn toàn cấu trúc diễn đạt.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Nên đặt temperature trong khoảng 0 và 0.2 vì dịch vụ khách hàng đòi hỏi tính chính xác, nhất quán và tuân thủ đầy đủ chính sách và dữ liệu của công ty; việc giữ temp thấp sẽ giúp câu trả lời mang tính thực tiễn, ổn định và hạn chế rủi ro bịa hoặc sinh dữ liệu bên ngoài khiến khách hàng hiểu lầm

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Dựa trên mức giá tính theo 1K token (GPT-4o là $0.0025/1K token đầu vào và $0.010/1K token đầu ra; GPT-4o-mini là $0.00015/1K đầu vào và $0.0006/1K đầu ra), GPT-4o đắt hơn khoảng 16,67 lần so với bản mini. Với tổng khối lượng 10,5 triệu token mỗi ngày (10.000 người * 3 lần * 350 token), việc sử dụng GPT-4o-mini chỉ tốn khoảng gần 3 đô la mỗi ngày, trong khi GPT-4o có thể tiêu tốn xấp xỉ 50 đô la, tạo ra một sự chênh lệch chi phí rất đáng kể (lên tới hàng ngàn đô la mỗi tháng) khi vận hành ở quy mô lớn. Với vì tỉ lệ chênh lệch ở cả token đầu vào và đầu ra đều là 16,67, nên bất kể 350 token mỗi lần gọi được chia tỷ lệ thế nào, GPT-4o luôn đắt gấp khoảng 16,7 lần so với bản mini cho cùng một workload.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi: Ứng dụng giải quyết các bài toán khó yêu cầu khả năng suy luận logic sâu sắc, code phức tạp, hoặc phân tích chi tiết dữ liệu/hình ảnh (ví dụ: trợ lý y tế, phân tích hợp đồng pháp lý, trích xuất html sang json có cấu trúc,...).

> GPT-4o-mini tốt hơn khi: Xử lý khối lượng yêu cầu lớn với các tác vụ đơn giản, lặp đi lặp lại như tóm tắt văn bản, phân loại cơ bản như cảm xúc, dịch thuật cơ bản, hoặc chatbot FAQ nội bộ, nơi cần tối ưu chi phí và tốc độ phản hồi nhanh.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các ứng dụng chatbot, trợ lý ảo. Vì việc hiển thị streaming sẽ giúp giảm đáng kể thời gian chờ đợi của user, mang tính liên tục, tạo cảm giác hệ thống phản hồi tức thì và tương tác sẽ tự nhiên hơn và giữ chân được sự chú ý của user. Non-streaming thì phù hợp với các tác vụ liên quan xử lý big data như cào dữ liệu và phân tích dữ liệu(như trích xuất dữ liệu html sang json có cấu trúc bằng LLM), hoặc các tác vụ xử lí ngầm mà không cần tương tác với user, API to API. Bởi vì trong các trường hợp này, việc xử lí dữ liệu thường tốn nhiều thời gian và yêu cầu tài nguyên tính toán lớn, nên việc sử dụng non-streaming sẽ giúp tối ưu hóa tài nguyên và giảm chi phí.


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
