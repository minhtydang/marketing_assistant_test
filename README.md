 Marketing Assistant
Tính năng chính
Xử lý dữ liệu: Tải và làm sạch dữ liệu thô (từ CSV, DB,...) để chuẩn bị cho mô hình.

Phân tích cảm xúc: Tự động đánh giá các bình luận, review của khách hàng (tích cực, tiêu cực, trung tính).

Phân cụm khách hàng: Tự động nhóm khách hàng thành các phân khúc dựa trên hành vi hoặc đặc điểm.

Giao diện Web: Cung cấp dashboard tương tác (Streamlit) để xem kết quả phân tích và dự đoán.

Huấn luyện mô hình: Cung cấp script để huấn luyện (hoặc huấn luyện lại) các mô hình AI với dữ liệu mới.

Clone repository:

Bash:
git clone https://github.com/your-username/ai-marketing-assistant.git
cd ai-marketing-assistant
Tạo môi trường ảo:

Bash
# Dành cho macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Dành cho Windows
python -m venv venv
venv\Scripts\activate
Cài đặt các thư viện cần thiết:

Bash

pip install -r requirements.txt
Cách sử dụng
1. Chạy ứng dụng Web (Streamlit)
Để khởi chạy giao diện dashboard, chạy lệnh sau từ thư mục gốc của dự án:

Bash

streamlit run src/webapp/app.py
Sau đó, mở trình duyệt và truy cập vào địa chỉ http://localhost:8501.

2. Huấn luyện lại mô hình
Để huấn luyện lại các mô hình (ví dụ: mô hình sentiment hoặc clustering) với dữ liệu mới, bạn có thể chạy script:

Bash

python src/modeling/train.py
3. Chạy kiểm thử (Tests)
Để đảm bảo các module xử lý dữ liệu và dự đoán hoạt động chính xác, chạy unit tests:

Bash

pytest tests/
Cấu hình
Các cấu hình quan trọng như đường dẫn tới file dữ liệu, tham số mô hình, hoặc API keys được quản lý tập trung tại config/settings.py.
