## BÀI 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

### 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất để thực hiện nhiệm vụ tài liệu hóa luồng nghiệp vụ phức tạp này.

---

### 2. Phân tích lý do Phương án B tối ưu nhất
Phương án B tận dụng triệt để sức mạnh của mô hình làm việc theo Không gian làm việc (Workspace-based) và khả năng hiểu ngữ cảnh toàn cục (Global Context) của các công cụ AI chuyên dụng thế hệ mới:

*   **Tư duy Hệ thống toàn cục (Global Context Awareness):** Thay vì nhìn nhận mã nguồn dưới dạng các file văn bản rời rạc, AI được cấp quyền truy cập toàn bộ Workspace để tự động xây dựng cây phụ thuộc (Dependency Tree). Nó có khả năng tự động "đi theo" luồng dữ liệu (Data Flow) từ lúc Request đi vào Security Filter, qua Controller, Service và tương tác hạ tầng tại Repository.
*   **Prompting chuẩn cấu trúc (Role & Constraint):** Prompt cung cấp vai trò rõ ràng (*System Analyst*) và ép cấu trúc đầu ra chuẩn hóa của tài liệu kỹ thuật (*SRS format: Pre-conditions, Main flow, Exceptions*). Việc chỉ định Endpoint cụ thể (`/api/v1/checkout`) giúp AI khoanh vùng chính xác điểm đầu vào của luồng nghiệp vụ mà không bị lạc lối trong các logic không liên quan.
*   **Tối ưu hóa năng suất xử lý (Productivity):** Tiết kiệm thời gian đọc code thủ công của lập trình viên. Bộ tài liệu sinh ra có tính liên kết logic cao do AI nhìn thấy được bức tranh tổng thể của kiến trúc phần mềm (từ bảo mật đến tầng lưu trữ dữ liệu).

---

### 3. Phân tích lỗ hổng logic và rủi ro của các phương án còn lại

#### Phương án A (Thất thoát ngữ cảnh & Tăng tải thủ công):
*   **Rủi ro mất ngữ cảnh (Context Loss):** Khi bôi đen từng đoạn code riêng lẻ, Github Copilot Chat chỉ hiểu được logic cục bộ của hàm/lớp đó. Công cụ hoàn toàn không biết được dữ liệu trước đó đã bị Filter bảo mật thay đổi thế nào, hay thực thể dưới Repository được mapping ra sao.
*   **Lỗ hổng logic:** Việc tổng hợp thủ công từ hàng chục đoạn giải thích vụn vặt phụ thuộc hoàn toàn vào trí nhớ và góc nhìn chủ quan của lập trình viên. Điều này cực kỳ dễ dẫn đến việc viết sai Đặc tả nghiệp vụ (SRS), bỏ sót các trường hợp ngoại lệ (Exceptions) lồng chéo giữa các tầng kiến trúc.

#### Phương án C (Giới hạn Context Window & Rủi ro bảo mật dữ liệu):
*   **Vượt ngưỡng Context Window cục bộ:** Dù các Web UI hiện tại có cửa sổ ngữ cảnh lớn, việc copy-paste thủ công mã nguồn rất dễ làm mất các mối liên kết import, cấu hình ngầm định (như Annotation của Spring) hoặc cấu trúc thư mục thực tế của dự án. AI dễ bị "ảo giác" (Hallucination) khi cố nối các file rời rạc này lại với nhau.
*   **Hiệu suất kém & Thiếu linh hoạt:** Việc copy thủ công 5 file chỉ giải quyết được phần ngọn. Nếu luồng thanh toán gọi thêm file thứ 6, thứ 7 (ví dụ: các class Utility, Constants, DTO bổ trợ), lập trình viên lại phải làm lại thao tác thủ công, rất dễ gây thiếu sót.
*   **Rủi ro an toàn thông tin (Data Leakage):** Việc paste mã nguồn thô của dự án doanh nghiệp lên các công cụ Web UI công cộng mà không có bộ lọc dữ liệu nhạy cảm là hành vi vi phạm nghiêm trọng chính sách bảo mật thông tin của tổ chức.