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
gpt4o_response: Temperature controls the randomness of AI-generated responses by adjusting the probability distribution of possible outputs, while top_p (nucleus sampling) limits the output to a subset of the most probable tokens whose cumulative probability meets a specified threshold, ensuring more coherent and contextually relevant results.
mini_response: Temperature controls the randomness of predictions in a model by adjusting the likelihood of selecting less probable options, while top_p (nucleus sampling) limits the selection to the smallest set of options whose cumulative probability meets a specified threshold, ensuring a balance between creativity and coherence in the generated output.
gpt4o_latency: 2.0758473873138428
mini_latency: 2.238246202468872
gpt4o_cost_estimate: 0.0005866666666666667

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Câu trả lời của bạn*
Assistant: Một sự thật thú vị về Việt Nam là đất nước này có hang động tự nhiên lớn nhất thế giới, hang Sơn Đoòng. Hang động này nằm trong Vườn quốc gia Phong Nha-Kẻ Bàng, tỉnh Quảng Bình. Hang Sơn Đoòng được phát hiện lần đầu tiên vào năm 1991 bởi một người dân địa phương tên là Hồ Khanh, nhưng mãi đến năm 2009, khi đoàn thám hiểm của Hiệp hội nghiên cứu hang động Hoàng gia Anh đến khảo sát, hang mới được xác nhận kích thước và độ hoành tráng của nó. Hang Sơn Đoòng có kích thước khổng lồ, với chiều cao có nơi lên đến 200 mét và rộng đến 150 mét, đủ lớn để chứa một tòa nhà 40 tầng. Hang còn sở hữu một hệ sinh thái phong phú, bao gồm cả rừng cây và các loài động vật đặc hữu.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
Assistant: Khi thiết lập chatbot hỗ trợ khách hàng, nhiệt độ (temperature) thường được giữ ở mức thấp, chẳng hạn như 0.2 hoặc 0.3. Temperature càng thấp thì các phản hồi của chatbot càng có tính quyết định, dự đoán và nhất quán hơn, điều này rất quan trọng trong bối cảnh hỗ trợ khách hàng, nơi cần sự chính xác và đáng tin cậy.

Một nhiệt độ thấp giúp đảm bảo rằng chatbot sẽ đưa ra các phản hồi rõ ràng, chính xác và phù hợp với ngữ cảnh dựa trên kiến thức và hướng dẫn đã được lập trình. Điều này giúp giảm thiểu sai sót và nhầm lẫn, đồng thời cung cấp trải nghiệm ổn định và chuyên nghiệp cho khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*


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
