### BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

**1. Đáp án lựa chọn:**

- Phương án tối ưu nhất là **Phương án C**.

**2. Phân tích chi tiết tại sao phương án C thể hiện đúng tư duy Iterative Prompting:**
Kỹ thuật Iterative Prompting (Prompt lặp và tối ưu) là một quy trình tương tác tuần hoàn dựa trên nền tảng: **Đánh giá -> Nhận diện lỗi -> Tinh chỉnh**. Phương án C tuân thủ chính xác tiến trình khoa học này:

- **Giữ nguyên phiên chat (Context Retention):** AI có khả năng ghi nhớ bối cảnh (Memory/Context Window). Việc giữ nguyên phiên chat giúp AI liên kết được đoạn code cũ nó vừa sinh ra với những yêu cầu tinh chỉnh mới của bạn mà không cần khởi tạo lại bối cảnh từ số 0.
- **Đánh giá và Nhận diện lỗi (Evaluate & Identify):** Bạn đã chỉ rõ được điểm nghẽn hiệu năng của luồng code ở lượt đầu tiên (vòng lặp tới `n-1` là quá chậm). Điều này giúp AI "nhận thức" được khuyết điểm trong giải pháp sơ khởi.
- **Tinh chỉnh (Refine/Instruct):** Cung cấp một chỉ dẫn định hướng rõ ràng và mang tính chuyên môn cao _"chỉ duyệt đến căn bậc hai của n, tối ưu độ phức tạp từ O(n) xuống O(sqrt(n))"_. Đóng vai trò như một người Lead review code, bạn hướng dẫn AI thay đổi thuật toán, tạo ra phiên bản giải pháp hoàn hảo hơn ở lượt phản hồi kế tiếp.

**3. Phân tích nguyên nhân các phương án còn lại (A và B) thất bại:**

- **Phương án A (Bỏ cuộc và tự viết):**
  - Hành động này đi ngược lại cốt lõi của việc ứng dụng AI làm trợ lý (Augmented Developer). Phản hồi đầu tiên của AI hiếm khi hoàn hảo, nó chỉ đóng vai trò là "bản nháp" (Draft) có tính chất khởi điểm. Nếu từ bỏ ngay khi bản nháp có khiếm khuyết, bạn sẽ lãng phí công cụ và tự mua việc vào người.

- **Phương án B (Mở phiên mới, dùng lại prompt cũ nhưng viết hoa):**
  - **Mất bối cảnh:** Mở phiên mới làm mất đi toàn bộ lịch sử tư duy từ phiên chat cũ (AI bị reset trí nhớ).
  - **Lặp lại sai lầm (Garbage In, Garbage Out):** Việc bạn chỉ viết hoa chữ mà không thay đổi bản chất luồng dữ kiện đầu vào (thiếu các ràng buộc về thuật toán hay độ phức tạp) thì AI vẫn sẽ duy trì cách suy luận cũ và trả ra kết quả kém tối ưu y hệt lần 1. Đổi kiểu chữ không phải là cách cấp thêm dữ liệu huấn luyện cho mô hình ngôn ngữ.
