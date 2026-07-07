# Bài 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)
## 1. Đáp án Lựa chọn
**Đáp án chính xác là: Phương án B.**
> *"Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."*
---
## 2. Giải thích lý do chọn Phương án B
Phương án B là minh chứng xuất sắc cho kỹ thuật **Iterative Prompting (Prompt lặp)** chất lượng cao vì nó hội tụ đủ các yếu tố cực kỳ cụ thể và có tính điều hướng AI rất mạnh:
- **Phản hồi lỗi chính xác (Error Tracing):** Chỉ đích danh vấn đề là độ phức tạp thời gian $O(2^N)$ khiến hệ thống bị treo khi $N = 50$. Điều này giúp AI hiểu ngay điểm thắt nút cổ chai (bottleneck) nằm ở đâu.
- **Định hướng giải pháp (Directing Solution):** Không bắt AI phải tự mò mẫm cách sửa (dễ dẫn đến sai lầm), mà chỉ định rõ ràng kỹ thuật tối ưu cần dùng là **Quy hoạch động (Dynamic Programming)**.
- **Ràng buộc hiệu năng chặt chẽ (Performance Constraints):** Đặt ra mục tiêu KPI toán học rõ ràng mà đoạn code sinh ra phải đạt được: Giảm độ phức tạp thời gian xuống mức tuyến tính $O(N)$, và không gian là $O(1)$ hoặc $O(N)$.
- **Ràng buộc tương thích (Design Constraints):** Câu lệnh *giữ nguyên kiểu trả về long* đảm bảo tính "Plug-and-play". Mã nguồn mới sẽ thay thế hoàn hảo mã nguồn cũ mà không làm vỡ các module khác đang gọi hàm `fib()` trong dự án.
---
## 3. Phân tích nhược điểm của các phương án còn lại
### Phương án A:
> *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*
- **Nhược điểm:** Đây là một cấu trúc Prompt quá hời hợt (Garbage In). Lời phàn nàn "chạy chậm quá" không cung cấp độ đo lường (chậm ở input nào?) và không chỉ ra nguyên nhân.
- **Hậu quả:** AI có thể đoán mò và trả về thuật toán tính công thức Binet (sử dụng kiểu thập phân `double`). Tuy thuật toán này cực nhanh ($O(1)$), nhưng nó sẽ gây ra sai số làm tròn số (Floating-point precision loss) từ $N = 71$ trở đi, dẫn tới sai lệch dữ liệu toàn hệ thống. Sự lười biếng trong việc viết prompt này sinh ra lỗi ngầm nguy hiểm hơn cả treo máy.
### Phương án C:
> *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."*
- **Nhược điểm:** Lỗi chỉ định sai công nghệ / sai hướng tiếp cận thuật toán.
- **Hậu quả:** Bản chất của dãy Fibonacci là bài toán có sự phụ thuộc lẫn nhau một cách tuần tự (trạng thái $N$ bắt buộc phải đợi kết quả từ $N-1$ và $N-2$). Việc ép buộc dùng xử lý song song (Parallel Streams) là hoàn toàn vô nghĩa và sai nguyên lý cấu trúc dữ liệu. Hơn nữa, việc cố tạo ra nhiều luồng đa nhiệm sẽ sinh ra chi phí khởi tạo luồng (Thread Overhead), khiến chương trình hao tổn tài nguyên vô ích và chạy chậm hơn so với xử lý tuần tự. AI khi nhận prompt này sẽ bị rơi vào thế bí, cố gắng gượng ép sinh ra một đoạn code vô cùng cồng kềnh.